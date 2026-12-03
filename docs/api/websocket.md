---
title: WebSocket API v1
description: 核心程序的 WebSocket API v1：协议信封、会话建立、订阅主题、错误语义，以及 85 个方法的完整清单与可运行调用示例。
updated: 2026-12-03
---

# WebSocket API v1

端点：

```text
ws://127.0.0.1:25548/api/v1/ws
wss://<远程入口>/api/v1/ws
```

协议版本为 `v=1`。业务信封是 UTF-8 JSON；显式通道可使用二进制分片。

## <DocIcon name="file" /> 信封

### 请求

```json
{
  "v": 1,
  "type": "request",
  "id": "req-001",
  "method": "instances.list",
  "params": {}
}
```

| 字段 | 约束 |
| --- | --- |
| `v` | 必须为 `1` |
| `type` | `request` |
| `id` | 1–100 字符，同一会话内不能重复 |
| `method` | 已注册方法名 |
| `params` | 严格模型，禁止额外字段 |

### 成功响应

```json
{ "v": 1, "type": "response", "id": "req-001", "ok": true, "result": [] }
```

### 失败响应

```json
{
  "v": 1,
  "type": "response",
  "id": "req-001",
  "ok": false,
  "error": { "code": "INVALID_PARAMS", "message": "请求格式或参数不正确", "details": [] }
}
```

### 事件

```json
{ "v": 1, "type": "event", "topic": "overview", "data": {} }
```

## <DocIcon name="handshake" /> 会话

连接后服务器主动推送：

```json
{
  "v": 1,
  "type": "event",
  "topic": "session",
  "data": { "authRequired": true, "protocolVersion": 1 }
}
```

- `authRequired: false` 表示本机回环且未设密码，直接可调用。
- 未鉴权时读超时 30 秒，已鉴权 60 秒。

### 登录

```json
{
  "v": 1, "type": "request", "id": "a1", "method": "auth.login",
  "params": { "password": "<WebUI 密码>" }
}
```

远程配对客户端提交的是配对凭据，不是主密码。撤销配对后，下一次请求（含 15 秒心跳）会返回 `UNAUTHORIZED`。

## 操作连接、数据连接与分片

新版 WebUI 分别连接 `/api/v1/ws?channel=control` 和 `/api/v1/ws?channel=data`。启停、配置写入和更新走操作连接；报告、舰船目录、日志和截图等大响应走数据连接。两条连接单独认证、心跳和重连；数据连接拒绝写操作。没有 `channel` 的连接仍是旧的单连接协议。

显式通道的 JSON 使用 UTF-8。超过 64 KiB 时按字节发送二进制分片，单片最多 64 KiB；首字节 `0` 表示还有后续，`1` 表示末片。先按连接顺序拼接去掉首字节的负载，再解析 JSON。显式通道响应总量上限 64 MiB，普通请求和舰船导入／识别分别为 1 MiB 和 8 MiB。

反代需保留查询参数、Host、Origin 并支持文本帧和二进制帧。排障时分别检查两个连接：能启动不代表报表通道已连接；数据通道重连后要恢复日志和截图订阅。

## <DocIcon name="megaphone" /> 订阅

```json
{
  "v": 1, "type": "request", "id": "s1", "method": "events.subscribe",
  "params": { "instance": "ap", "topics": ["overview", "logs", "statistics"] }
}
```

| 主题 | 数据 | 采样 |
| --- | --- | --- |
| `instances` | 实例列表与运行状态 | 2 秒 |
| `overview` | 当前任务、资源 | 1 秒 |
| `logs` | 增量日志 | 变更即推 |
| `preview` | 截图预览 | 变更即推 |
| `statistics` | 统计报表 | 1 秒 |
| `notifications` | 通知流 | 事件 |
| `stock` | 交易所 | 事件 |

::: warning 订阅是整体替换
再次订阅会清空旧主题。Android 宿主因此只允许一个全局订阅者；外部工具不要和前端同时订阅同一实例后互相覆盖。
:::

## <DocIcon name="circle-alert" /> 限制与错误码

| 项 | 值 |
| --- | --- |
| 舰船导入／识别请求总量 | ≤ 8 MiB |
| 普通请求 | ≤ 1 MiB |
| 大请求例外 | `mind.import`、`mind.recognize`、`mind.save`、`mind.calculate` |
| 频率 | 30 请求 / 秒 |

| 错误码 | 含义 |
| --- | --- |
| `INVALID_REQUEST` | 信封/大小不合法 |
| `INVALID_PARAMS` | 参数校验失败 |
| `UNAUTHORIZED` | 未登录或配对撤销 |
| `TLS_REQUIRED` | 远程账号操作未走 WSS |
| `RATE_LIMITED` | 请求过频 |
| `DUPLICATE_REQUEST` | 请求 ID 复用 |
| `INTERNAL_ERROR` | 服务端异常，详情不返回 |

参数错误只回字段路径与类型，不回显输入值。

## <DocIcon name="zap" /> 常用流程

### 列出实例并读取总览

```json
{"v":1,"type":"request","id":"1","method":"instances.list","params":{}}
{"v":1,"type":"request","id":"2","method":"overview.get","params":{"instance":"ap"}}
```

### 启动与停止调度器

```json
{"v":1,"type":"request","id":"3","method":"scheduler.start","params":{"instance":"ap"}}
{"v":1,"type":"request","id":"4","method":"scheduler.stop","params":{"instance":"ap"}}
```

### 修改配置

```json
{
  "v": 1, "type": "request", "id": "5", "method": "config.patch",
  "params": {
    "instance": "ap",
    "revision": "<上次读取的 revision>",
    "changes": [{ "path": "Research.Scheduler.Enable", "value": true }]
  }
}
```

`revision` 是乐观并发控制：与当前不一致会返回冲突，需要重新 `config.get` 后再提交。

### 立即运行任务

```json
{"v":1,"type":"request","id":"6","method":"tasks.run","params":{"instance":"ap","task":"Research"}}
```

这是「跳过调度直接执行」，不会修改 `NextRun`。

### 读取日志

```json
{"v":1,"type":"request","id":"7","method":"logs.get","params":{"instance":"ap","after":128}}
```

`after` 是游标，返回此后的增量条目。

### 启动器登录票据与业务 WebSocket 的关系

WebUI 业务接口仍使用 `/api/v1/ws`、信封 `v:1`。在当前启动器中，本地 `/api/v2/launcher/ws` 是**另一条专用的、带 Bearer 鉴权的 WebSocket v2 通道**，不能直接发送本页的 `v:1` 请求。它可通过 `login.issue` 签发 60 秒的一次性票据；WebUI 从启动 URL 取票据并调用业务接口 `auth.launcher({ticket})`，不暴露 WebUI 密码。

新增业务方法包括 `launcher.status`、`launcher.autostart.set`、`launcher.command.get`、`fleetTraining.reset` 和 `auth.launcher`，具体参数以以下重新生成的接口表为准。完整启动器内部协议见[Launcher 架构](/launcher/developer/architecture)。


## <DocIcon name="clipboard" /> 方法清单

下表由 `frontend/src/api/contract.json` 生成。展开任一行可看参数类型与约束。

<ApiTable />

## <DocIcon name="lightbulb" /> 客户端实现建议

1. 连接后先等 `session` 事件，再决定是否登录。
2. `id` 用单调递增或 UUID，不要复用。
3. 断线后用指数退避重连，并重新订阅。
4. 订阅前先 `overview.get` 拿一次全量，再靠事件增量。
5. 写操作后不要假设成功，读回状态确认。
6. 不要把密码写进 URL（MCP 的 `?key=` 是例外，且仅限无法设 Header 的客户端）。

## <DocIcon name="shield" /> 安全

- 远程访问必须走 WSS；账号操作在非本机连接下强制 TLS。
- 不要把 WebSocket 地址与密码一起截图分享。
- 自建看板应使用只读方法，避免误触 `scheduler.stop` 之类的写操作。
