---
title: 更新、備份與遷移
description: 核心程式、啟動器與 Android 宿主的更新通道，配置備份位置、恢復方法與換機遷移步驟。
updated: 2026-12-04
---

# 更新、備份與遷移

三個組件的版本線互相獨立。理解這一點，才能判斷「點了更新之後到底更新了什麼」。

## <DocIcon name="refresh" /> 誰在更新什麼

| 組件 | 更新方式 | 更新內容 | 需要重新啟動什麼 |
| --- | --- | --- | --- |
| 核心程式 | WebUI 更新頁（`updater.*`） | `git pull` 原始碼 + 依賴同步 | 停止並重新啟動實例 worker |
| 啟動器 | 啟動器自更新（mTLS + 鏡像） | 啟動器二進制本身 | 啟動器 |
| Android App | 系統安裝器覆蓋安裝 | 宿主 Kotlin/C++ 程式碼 | App |
| Android Runtime | 宿主內 Runtime 更新 | rootfs 鏡像（含核心原始碼與前端 dist） | Runtime |
| Android 核心腳本 | 熱更新通道 | 上游原始碼 + 本地構建前端 | Runtime |

::: warning 更新前先備份
任何更新都可能引入不兼容的配置變更。更新前把 `config/` 整個目錄複製一份，比事後回滾省事得多。
:::

## <DocIcon name="zap" /> 核心程式

WebUI 的「更新」頁會列出上游提交、當前提交與差異。流程是：

1. <DocIcon name="search" /> 檢查更新（`updater.status` / `updater.commits`）。
2. <DocIcon name="download" /> 拉取（`updater.fetch`）。
3. <DocIcon name="zap" /> 應用（`updater.apply`）：先停止所有 worker，再切換程式碼並同步依賴，最後按需重新啟動。

更新頁支援取消（`updater.cancel`）。

### 更新後配置不兼容

配置由 `module/config/config_updater.py` 生成新模板，舊配置在加載時遷移。遇到字段缺失：

1. <DocIcon name="search" /> 對比 `config/<实例>.json` 與 `config/template.json`。
2. <DocIcon name="ban" /> 不要手改 `args.json`、`menu.json`、`config_generated.py`——它們是生成產物。
3. <DocIcon name="refresh" /> 遷移失敗時用備份回滾，再單獨疑難排解是哪個任務組出錯。

## <DocIcon name="rocket" /> 啟動器

啟動器啟動時會先更新核心倉庫（`git pull`，失敗重試至多 20 次），然後 `uv sync --frozen`。啟動器**自身**的更新走獨立通道：

- <DocIcon name="cloud" /> 預設清單地址：`https://launcher-api.azurpilot.com/updata/stable.json`。
- <DocIcon name="file-pen" /> 可用 `LAUNCHER_UPDATE_URL` 覆蓋，供測試或私有部署使用。
- <DocIcon name="lock" /> 載荷通過 mTLS 校驗，並支援多鏡像回退。

啟動參數 `--skip-update` 可以跳過倉庫更新，用於斷網或疑難排解「更新後啟動失敗」。

## <DocIcon name="smartphone" /> Android

Android 有三條獨立通道，見[更新、備份與疑難排解](/zh-TW/android/user/maintenance)。簡要區分：

- <DocIcon name="smartphone" /> **只改宿主程式碼** → 下載輕量增量 APK 覆蓋安裝，Runtime 與配置保留。
- <DocIcon name="package" /> **改了 Runtime（依賴、Python 版本、前端構建方式）** → 更新 rootfs 鏡像，停服務後替換，保留 `/config`。
- <DocIcon name="refresh" /> **只改上游腳本** → 熱更新：比較 `uv.lock`，依賴未變則拉原始碼並在本地構建前端；失敗自動回滾。

## <DocIcon name="drive" /> 備份

### 自動備份

核心程式預設開啟每日備份（`Alas.Backup.Enable`，保留 7 天）。備份寫入專案根目錄：

```text
AzurPilot_Data_Backup/
└── 2026-10-20/
    ├── azurpilot.db
    ├── ap.json
    ├── ap-2.json
    └── backup_info.json
```

備份包含 SQLite 總庫與全部實例配置。資料庫通過 SQLite 備份介面匯出，包含已提交的 WAL。

| 配置項 | 預設 | 說明 |
| --- | --- | --- |
| `Alas.Backup.Enable` | 開 | 每日首次進入排程循環時執行 |
| `Alas.Backup.KeepDays` | 7 | 超過天數的目錄會被清理 |

### 手動備份什麼

| 路徑 | 內容 | 是否必須 |
| --- | --- | --- |
| `config/*.json` | 實例配置（含任務開關與下次執行時間） | 必須 |
| `config/deploy.yaml` | 後端監聽、密碼、語言 | 建議 |
| `config/remote-access.json` | 遠端訪問設備身份與配對摘要 | 需要保留固定入口時 |
| `azurpilot.db`（數據目錄） | 統計、掉落、資源歷史 | 需要歷史數據時 |
| `log/` | 執行日誌與錯誤現場 | 疑難排解時 |
| `AzurPilot_Data_Backup/` | 自動備份 | 可選 |

::: danger 不要備份進 Git
`config/remote-access.json`、`config/deploy.yaml`、`password.txt` 含憑據。把它們提交到公開倉庫等於公開你的實例入口。
:::

## <DocIcon name="laptop" /> 遷移到另一臺機器

先停止所有實例並關閉後端，分別備份來源和目標資料夾。不要在後端執行時複製 SQLite。保留實際設定目錄（預設 `config/`）的相對路徑與原本的實例名稱。

用日期目錄中的 `backup_info.json` 確認備份內容。還原時把同一份備份的 `azurpilot.db` 與 `azurpilot.migrated` 一起保留。艦船底帳在 `config/fleet/<實例名稱>.sqlite3`；**目前的每日備份不會收集該目錄**，請另行備份。WebUI 匯出的設定也沒有艦船底帳。

在新機器上用相同方式安裝，關閉後端再還原，並重新核對 ADB、模擬器與 SSH 路徑。TPM 或本機自動解鎖依賴的外部金鑰不在每日備份內。首次啟動前先核對實例自動啟動設定，進 WebUI 檢查實例、任務開關、統計與艦船底帳，再逐個啟動。

## <DocIcon name="refresh" /> 回滾

- <DocIcon name="refresh" /> **核心程式**：`git log` 找到上一個可用提交，`git checkout <sha>`，再 `uv sync --frozen`。不要用 `git reset --hard` 清掉本地修改。
- <DocIcon name="drive" /> **配置**： 按備份清單只還原需要的檔案；還原資料庫前先關閉後端並另存現有資料。
- <DocIcon name="smartphone" /> **Android Runtime**：宿主保留上一版 rootfs 目錄，熱更新失敗會自動回滾；手動回滾見 Android 維護頁。
- <DocIcon name="medal" /> **啟動器**：重新下載上一版壓縮包，覆蓋可執行檔案即可；`.venv` 與配置不受影響。
