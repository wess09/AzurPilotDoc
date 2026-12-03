---
title: 設定リファレンス
description: AzurPilot の設定パス構文、スケジューラー共通フィールド、主要オプショングループ、全 174 種の引数グループ索引。
updated: 2026-12-03
---

# 設定リファレンス

設定は単なるフラグの集まりではなく、以下の3層の階層パス構造を持っています：

```text
<Task>.<Group>.<Argument>
例：Research.Research.UseCube
    └ タスク  └ オプショングループ └ フィールド
```

実行時にバインドされた後、内部コードからはアンダースコア連結プロパティとしてアクセスされます：`self.config.Research_UseCube`。

現行バージョンでは合計 **174 個のオプショングループ**、**101 個のタスク**が定義されています。データ取得元：`https://github.com/wess09/AzurPilot` @ `d5e5e60`。

::: tip 完整字段以 WebUI 为准
下表列出字段名与数量，但**不复制每个字段的默认值、取值范围与帮助文案**——那些由 `argument.yaml` 与 `i18n/*.json` 在运行时分发，手抄会过期。需要精确值时看 WebUI 的字段提示，或直接读源码。
:::

## <DocIcon name="clock" /> スケジューラー共通フィールド

すべてのタスクは共通して `Scheduler` グループを持っています：

| フィールド | 型 | デフォルト値 | 意味と機能 |
| --- | --- | --- | --- |
| `Enable` | checkbox | false | スケジューラーの自動実行対象に含めるか |
| `PushNotification` | checkbox | false | タスク完了時の通知プッシュ送信 |
| `NextRun` | datetime | 2020-01-01 | 次回実行が許可されるスケジュール時刻 |
| `Command` | text | 任务名 | 内部コマンド名（自動管理） |
| `SuccessInterval` | int | 0 | タスク成功時に次回実行を遅延させる分数 |
| `FailureInterval` | int | 120 | タスク失敗時に次回実行を遅延させる分数 |
| `ServerUpdate` | time | 00:00 | 毎日の定期スケジュール基準時刻 |
| `Sensitive` | checkbox | タスクによる | 出错停止而非重启 |

## <DocIcon name="star" /> 常用选项组

按「被多少任务引用」排序，只列引用数 ≥ 3 的组：

| オプショングループ | 項目数 | 参照タスク数 | フィールド一覧 |
| --- | --- | --- | --- |
| `Scheduler` | 8 | 80 | `Enable` `PushNotification` `NextRun` `Command` `SuccessInterval` `FailureInterval` `ServerUpdate` `Sensitive` |
| `Emotion` | 18 | 23 | `Mode` `IgnoreShipwreck` `MinReserve` `RecoveryWait` `Fleet1Value` `Fleet1Record` `Fleet1RecoveryState` `Fleet1Control` `Fleet1Recover` `Fleet1Oath` `Fleet1Onsen` `Fleet2Value` …（全 18 項目） |
| `Campaign` | 12 | 22 | `Name` `Event` `Mode` `UseClearMode` `UseFleetLock` `UseAutoSearch` `MultipleSortiesCount` `ContinueAfterRestart` `Use2xBook` `AmbushEvade` `UseRecommendFleet` `DefeatWithdraw` |
| `StopCondition` | 8 | 22 | `OilLimit` `OilLimitHardFloor` `CoinLimit` `RunCount` `MapAchievement` `StageIncrease` `GetNewShip` `ReachLevel` |
| `Fleet` | 10 | 18 | `Fleet1` `Fleet1Formation` `Fleet1Mode` `Fleet1Step` `Fleet2` `Fleet2Formation` `Fleet2Mode` `Fleet2Step` `FleetOrder` `SkipPreparation` |
| `Submarine` | 5 | 18 | `Fleet` `Mode` `AutoSearchMode` `DistanceToBoss` `AdvancedConfig` |
| `EnemyPriority` | 1 | 14 | `EnemyScaleBalanceWeight` |
| `HpControl` | 8 | 12 | `UseHpBalance` `UseEmergencyRepair` `UseLowHpRetreat` `HpBalanceThreshold` `HpBalanceWeight` `RepairUseSingleThreshold` `RepairUseMultiThreshold` `LowHpRetreatThreshold` |
| `IslandDirectProduction` | 2 | 10 | `Enable` `Cursors` |
| `OpsiFleet` | 2 | 7 | `Fleet` `Submarine` |
| `EventDaily` | 2 | 4 | `StageFilter` `LastStage` |
| `Coalition` | 2 | 3 | `Mode` `Fleet` |
| `GemsFarming` | 18 | 3 | `EventFallbackStage` `ChangeFlagship` `CommonCV` `CommonCVFilter` `ChangeVanguard` `CommonDD` `CommonDDFilter` `EquipmentCode` `UseEmotionFirst` `IgnoreEmotionWarning` `AllowHighFlagshipLevel` `AllowLowVanguardLevel` …（全 18 項目） |
| `OpsiFleetFilter` | 1 | 3 | `Filter` |

## <DocIcon name="clipboard" /> 全オプショングループ一覧

174 個のグループのフィールド索引を展開して表示します。

::: details 全オプショングループ一覧

| オプショングループ | 項目数 | 参照タスク数 | フィールド一覧 |
| --- | --- | --- | --- |
| `Scheduler` | 8 | 80 | `Enable` `PushNotification` `NextRun` `Command` `SuccessInterval` `FailureInterval` `ServerUpdate` `Sensitive` |
| `Emotion` | 18 | 23 | `Mode` `IgnoreShipwreck` `MinReserve` `RecoveryWait` `Fleet1Value` `Fleet1Record` `Fleet1RecoveryState` `Fleet1Control` `Fleet1Recover` `Fleet1Oath` `Fleet1Onsen` `Fleet2Value` …（全 18 項目） |
| `Campaign` | 12 | 22 | `Name` `Event` `Mode` `UseClearMode` `UseFleetLock` `UseAutoSearch` `MultipleSortiesCount` `ContinueAfterRestart` `Use2xBook` `AmbushEvade` `UseRecommendFleet` `DefeatWithdraw` |
| `StopCondition` | 8 | 22 | `OilLimit` `OilLimitHardFloor` `CoinLimit` `RunCount` `MapAchievement` `StageIncrease` `GetNewShip` `ReachLevel` |
| `Fleet` | 10 | 18 | `Fleet1` `Fleet1Formation` `Fleet1Mode` `Fleet1Step` `Fleet2` `Fleet2Formation` `Fleet2Mode` `Fleet2Step` `FleetOrder` `SkipPreparation` |
| `Submarine` | 5 | 18 | `Fleet` `Mode` `AutoSearchMode` `DistanceToBoss` `AdvancedConfig` |
| `EnemyPriority` | 1 | 14 | `EnemyScaleBalanceWeight` |
| `HpControl` | 8 | 12 | `UseHpBalance` `UseEmergencyRepair` `UseLowHpRetreat` `HpBalanceThreshold` `HpBalanceWeight` `RepairUseSingleThreshold` `RepairUseMultiThreshold` `LowHpRetreatThreshold` |
| `IslandDirectProduction` | 2 | 10 | `Enable` `Cursors` |
| `OpsiFleet` | 2 | 7 | `Fleet` `Submarine` |
| `EventDaily` | 2 | 4 | `StageFilter` `LastStage` |
| `Coalition` | 2 | 3 | `Mode` `Fleet` |
| `GemsFarming` | 18 | 3 | `EventFallbackStage` `ChangeFlagship` `CommonCV` `CommonCVFilter` `ChangeVanguard` `CommonDD` `CommonDDFilter` `EquipmentCode` `UseEmotionFirst` `IgnoreEmotionWarning` `AllowHighFlagshipLevel` `AllowLowVanguardLevel` …（全 18 項目） |
| `OpsiFleetFilter` | 1 | 3 | `Filter` |
| `Equipment` | 3 | 2 | `Enable` `ClearBeforeApply` `Config` |
| `OpsiSirenBug` | 3 | 2 | `SirenResearch_Enable` `Siren_Mode` `Siren_Fleet` |
| `Raid` | 2 | 2 | `Mode` `UseTicket` |
| `ActionPoint` | 4 | 1 | `Value` `Total` `Color` `Record` |
| `AddNewStudent` | 4 | 1 | `Enable` `Favorite` `MinLevel` `MaxLevel` |
| `AutoEquip` | 6 | 1 | `ShipLimit` `EnableSlot1` `EnableSlot2` `EnableSlot3` `EnableSlot4` `EnableSlot5` |
| `Awaken` | 2 | 1 | `LevelCap` `Favourite` |
| `AzurLaneUncensored` | 1 | 1 | `Repository` |
| `Backup` | 2 | 1 | `Enable` `KeepDays` |
| `BattlePass` | 1 | 1 | `Collect` |
| `Benchmark` | 2 | 1 | `DeviceType` `TestScene` |
| `BoxDisassemble` | 6 | 1 | `UsePurpleBox` `PurpleBoxLimit` `UseBlueBox` `BlueBoxLimit` `UseWhiteBox` `WhiteBoxLimit` |
| `BuyFurniture` | 3 | 1 | `Enable` `BuyOption` `LastRun` |
| `Coin` | 4 | 1 | `Value` `Limit` `Color` `Record` |
| `Commission` | 20 | 1 | `PresetFilter` `DynamicProgramming` `TierValueRatio` `DelayHalfLife` `DeadlineFutureHorizon` `FilterValueFloor` `FilterValueHalfLife` `CustomFilter` `Blacklist` `DoMajorCommission` `CommissionNotifyReward` `CommissionNotifyRewardStatistics` …（全 20 項目） |
| `ControlExpOverflow` | 5 | 1 | `Enable` `T4Allow` `T3Allow` `T2Allow` `T1Allow` |
| `Core` | 3 | 1 | `Value` `Color` `Record` |
| `CoreShop` | 2 | 1 | `Enable` `Filter` |
| `Cube` | 3 | 1 | `Value` `Color` `Record` |
| `Daemon` | 1 | 1 | `EnterMap` |
| `Daily` | 14 | 1 | `UseDailySkip` `EscortMission` `EscortMissionFleet` `AdvanceMission` `AdvanceMissionFleet` `FierceAssault` `FierceAssaultFleet` `TacticalTraining` `TacticalTrainingFleet` `SupplyLineDisruption` `ModuleDevelopment` `ModuleDevelopmentFleet` …（全 14 項目） |
| `DailySummary` | 2 | 1 | `Enable` `TriggerTime` |
| `DataKey` | 2 | 1 | `Collect` `ForceCollect` |
| `Device` | 5 | 1 | `EmulatorStartProgressInterval` `EmulatorStartDialogCheckInterval` `Mumu12StatePollInterval` `Mumu12StopWaitTimeout` `Mumu12DeepWaitTimeout` |
| `Dock` | 5 | 1 | `MinLevel` `MaxLevel` `ScanAttributes` `ScanSkills` `OverwriteScan` |
| `Dorm` | 6 | 1 | `Collect` `Feed` `FeedFilter` `ReserveFood` `FeedReserveState` `BuyFood` |
| `DropRecord` | 20 | 1 | `SaveFolder` `RetentionDays` `BackUpMethod` `ZipMethod` `CloudUpload` `ResearchRecord` `CommissionRecord` `CommissionIncomeScreenshot` `CombatRecord` `OpsiHazard1Leveling` `OpsiMeowfficerFarming` `OpsiDaily` …（全 20 項目） |
| `ElectronicProcessing` | 2 | 1 | `Positions` `Products` |
| `Emulator` | 9 | 1 | `Serial` `PackageName` `ServerName` `ScreenshotMethod` `ControlMethod` `GameSettings` `DisableChannelFloat` `ScreenshotDedithering` `AdbRestart` |
| `EmulatorInfo` | 10 | 1 | `Emulator` `name` `path` `EnableRemoteSSH` `RemoteSSHHost` `RemoteSSHPort` `RemoteSSHUser` `RemoteSSHPublicKey` `RemoteStartCommand` `RemoteStopCommand` |
| `EmulatorManagement` | 6 | 1 | `ScheduledEmulatorRestart` `ForceScheduledRestart` `RestartIntervalHours` `DeepRestartAfterFailures` `LoggedInElsewhereEnable` `LoggedInElsewhereWaitMinutes` |
| `EmulatorManager` | 7 | 1 | `EnableRemoteSSH` `RemoteSSHHost` `RemoteSSHPort` `RemoteSSHUser` `RemoteSSHPublicKey` `RemoteStartCommand` `RemoteStopCommand` |
| `Enhance` | 4 | 1 | `ShipToEnhance` `Filter` `CheckPerCategory` `KeepCommonCV` |
| `Error` | 23 | 1 | `HandleError` `SaveError` `StrictRestart` `TaskRestartLimit` `SaveErrorRetentionDays` `SaveErrorBackUpMethod` `SaveErrorZipMethod` `OnePushConfig` `LowPushMode` `ScreenshotLength` `GameStuckRestart` `GameStuckThreshold` …（全 23 項目） |
| `EventGeneral` | 3 | 1 | `UnifiedEvent` `PtLimit` `TimeLimit` |
| `EventShop` | 4 | 1 | `UnlockSSRShip` `BuyURShip` `PresetFilter` `CustomFilter` |
| `EventStory` | 1 | 1 | `SkipBattle` |
| `Exercise` | 8 | 1 | `DelayUntilHoursBeforeNextUpdate` `OpponentChooseMode` `OpponentTrial` `ExerciseStrategy` `LowHpThreshold` `LowHpConfirmWait` `OpponentRefreshValue` `OpponentRefreshRecord` |
| `FleetAffinityTraining` | 2 | 1 | `Enabled` `Target` |
| `FleetDorm` | 2 | 1 | `Enabled` `Floor` |
| `FleetEquipment` | 3 | 1 | `Enabled` `Codes` `State` |
| `FleetInfo` | 3 | 1 | `UpdateEmotion` `Result` `Record` |
| `FleetLevelTraining` | 2 | 1 | `Enabled` `Target` |
| `FleetRotation` | 4 | 1 | `Enabled` `SelectedOnly` `Rules` `State` |
| `FleetTraining` | 5 | 1 | `StopOnComplete` `Notify` `FullScanRecord` `CheckIntervalHours` `State` |
| `Gacha` | 7 | 1 | `Pool` `Amount` `UseTicket` `TicketAmount` `ClearTicket` `ClearTicketTime` `UseDrill` |
| `GameManager` | 1 | 1 | `AutoRestart` |
| `Gem` | 3 | 1 | `Value` `Color` `Record` |
| `GeneralShop` | 7 | 1 | `Enable` `UseGems` `Refresh` `BuySkinBox` `ConsumeCoins` `OverflowCoins` `Filter` |
| `GuildCoin` | 3 | 1 | `Value` `Color` `Record` |
| `GuildLogistics` | 3 | 1 | `Enable` `SelectNewMission` `ExchangeFilter` |
| `GuildOperation` | 6 | 1 | `Enable` `SelectNewOperation` `NewOperationMaxDate` `JoinThreshold` `AttackBoss` `BossFleetRecommend` |
| `GuildShop` | 15 | 1 | `Enable` `Refresh` `Filter` `BOX_T3` `BOX_T4` `BOOK_T2` `BOOK_T3` `RETROFIT_T2` `RETROFIT_T3` `PLATE_T2` `PLATE_T3` `PLATE_T4` …（全 15 項目） |
| `Handmade` | 2 | 1 | `Positions` `Products` |
| `Handover` | 4 | 1 | `ConsumeRetryMinutes` `MaintainLeadMinutes` `MaintainCheckMinutes` `ConflictRetryMinutes` |
| `Hard` | 3 | 1 | `HardStage` `HardFleet` `RunAt18` |
| `Hospital` | 1 | 1 | `UseRecommendFleet` |
| `Industrial` | 2 | 1 | `Positions` `Products` |
| `IslandAirDrop` | 2 | 1 | `LastSteal` `VisitOtherIsland` |
| `IslandBusiness` | 6 | 1 | `BatchEnabled` `Batch1Shops` `Batch2Shops` `SeasonalReplaceEnabled` `SeasonalThreshold` `FillEmptySlots` |
| `IslandBusinessShop1` | 9 | 1 | `Char1` `Char2` `Product1` `Product2` `Product3` `Product4` `Product5` `SeasonalFallback` `BoostReplaceFilter` |
| `IslandBusinessShop2` | 9 | 1 | `Char1` `Char2` `Product1` `Product2` `Product3` `Product4` `Product5` `SeasonalFallback` `BoostReplaceFilter` |
| `IslandBusinessShop3` | 8 | 1 | `Char1` `Char2` `Product1` `Product2` `Product3` `Product4` `Product5` `BoostReplaceFilter` |
| `IslandBusinessShop4` | 8 | 1 | `Char1` `Char2` `Product1` `Product2` `Product3` `Product4` `Product5` `BoostReplaceFilter` |
| `IslandBusinessShop5` | 8 | 1 | `Char1` `Char2` `Product1` `Product2` `Product3` `Product4` `Product5` `BoostReplaceFilter` |
| `IslandCargoPreparation` | 1 | 1 | `Blacklist` |
| `IslandDailyGather` | 1 | 1 | `WorkerFilter` |
| `IslandDailyInteract` | 1 | 1 | `WeeklyPhoto` |
| `IslandDailyOrder` | 3 | 1 | `RejectCount` `RejectFilter` `UrgentDetectRefreshTime` |
| `IslandFarm` | 6 | 1 | `Positions` `WorkerFilter` `MinFarm` `CropTargets` `DefaultCrop` `PlantPotatoes` |
| `IslandFishery` | 22 | 1 | `Positions` `MinShell` `MinCatfish` `MinKoiCarp` `MinCommonCarp` `MinShrimp` `MinCrayfish` `MinBass` `MinCrab` `MinSquid` `MinMackerel` `MinTuna` …（全 22 項目） |
| `IslandForest` | 8 | 1 | `Positions` `CutElegant` `DefaultWood` `WorkerFilter` `MinElegant` `MinPractical` `MinSelected` `MinRaw` |
| `IslandGrill` | 18 | 1 | `PostNumber` `ChefFilter` `Meal1` `MealNumber1` `Meal2` `MealNumber2` `Meal3` `MealNumber3` `Meal4` `MealNumber4` `Meal5` `MealNumber5` …（全 18 項目） |
| `IslandGrillNextTask` | 1 | 1 | `AwayCook` |
| `IslandJuuCoffee` | 19 | 1 | `PostNumber` `ChefFilter` `Friedrich` `Meal1` `MealNumber1` `Meal2` `MealNumber2` `Meal3` `MealNumber3` `Meal4` `MealNumber4` `Meal5` …（全 19 項目） |
| `IslandJuuCoffeeNextTask` | 1 | 1 | `AwayCook` |
| `IslandJuuEatery` | 18 | 1 | `PostNumber` `ChefFilter` `Meal1` `MealNumber1` `Meal2` `MealNumber2` `Meal3` `MealNumber3` `Meal4` `MealNumber4` `Meal5` `MealNumber5` …（全 18 項目） |
| `IslandJuuEateryNextTask` | 1 | 1 | `AwayCook` |
| `IslandMine` | 10 | 1 | `Positions` `MineSilver` `DefaultOre` `WorkerFilter` `MinCoal` `MinCopper` `MinAluminium` `MinIron` `MinSulphur` `MinSilver` |
| `IslandNursery` | 7 | 1 | `Positions` `WorkerFilter` `MinNursery` `CropTargets` `IgnorePineapple` `DefaultCrop` `PlantLavender` |
| `IslandOrchard` | 8 | 1 | `Positions` `WorkerFilter` `MinOrchard` `CropTargets` `IgnoreAvocado` `DefaultCrop` `PlantRubber` `AmagiChanRubber` |
| `IslandPearlSell` | 5 | 1 | `BuyPrice` `SellPrice` `BuyNextRun` `DailyPriceRefresh` `NextPearlTradeTime` |
| `IslandPlan` | 1 | 1 | `Season` |
| `IslandProductionPlanner` | 23 | 1 | `ApplySettings` `Season` `Priority` `FillSparePosts` `AutoPositions` `UnlockedFish` `RescanTechnology` `ScanSeasonTasks` `SeasonTaskTargets` `ScanCargoOrders` `CargoTargets` `CargoTargetDays` …（全 23 項目） |
| `IslandRancher` | 8 | 1 | `MinChicken` `ChickenFilter` `MinPork` `PigFilter` `Milk` `RancherFilter` `Wool` `WoolWorkerFilter` |
| `IslandRestaurant` | 19 | 1 | `PostNumber` `ChefFilter` `DoubleBambooShoots` `Meal1` `MealNumber1` `Meal2` `MealNumber2` `Meal3` `MealNumber3` `Meal4` `MealNumber4` `Meal5` …（全 19 項目） |
| `IslandRestaurantNextTask` | 1 | 1 | `AwayCook` |
| `IslandTeahouse` | 19 | 1 | `PostNumber` `ChefFilter` `Seasonal` `Meal1` `MealNumber1` `Meal2` `MealNumber2` `Meal3` `MealNumber3` `Meal4` `MealNumber4` `Meal5` …（全 19 項目） |
| `IslandTeahouseNextTask` | 1 | 1 | `AwayCook` |
| `IslandWalk` | 34 | 1 | `AirDrop` `AirDropEnable` `AirDropRetry` `AirDropRetryEnable` `AirDropSelf` `AirDropSelfEnable` `DailyLakeniya` `DailyLakeniyaEnable` `DailyLuxi` `DailyLuxiEnable` `DailyAobulaien` `DailyAobulaienEnable` …（全 34 項目） |
| `LimitChallenge` | 5 | 1 | `TargetLevel` `Month` `CompletedLevel` `AttemptedLevel` `Failed` |
| `Log` | 3 | 1 | `LogKeepCount` `LogBackUpMethod` `ZipMethod` |
| `Mail` | 4 | 1 | `ClaimMerit` `ClaimMaintenance` `ClaimTradeLicense` `DeleteCollected` |
| `MaritimeEscort` | 1 | 1 | `Enable` |
| `Medal` | 3 | 1 | `Value` `Color` `Record` |
| `MedalShop2` | 8 | 1 | `Enable` `Filter` `RETROFIT_T1` `RETROFIT_T2` `RETROFIT_T3` `PLATE_T1` `PLATE_T2` `PLATE_T3` |
| `Meowfficer` | 2 | 1 | `BuyAmount` `FortChoreMeowfficer` |
| `MeowfficerScore` | 8 | 1 | `Source` `Folder` `MaxImages` `ReportPath` `DeviceShots` `DeviceInterval` `ScanLimit` `ScanPasses` |
| `MeowfficerTrain` | 8 | 1 | `Enable` `Mode` `RetainTalentedGold` `RetainTalentedPurple` `ScoreTalents` `ScoreThreshold` `EnhanceIndex` `MaxFeedLevel` |
| `Merit` | 3 | 1 | `Value` `Color` `Record` |
| `MeritShop` | 4 | 1 | `Enable` `Refresh` `BuyUnobtainedShip` `Filter` |
| `Oil` | 4 | 1 | `Value` `Limit` `Color` `Record` |
| `OilControl` | 2 | 1 | `Enable` `Target` |
| `OldRetire` | 5 | 1 | `N` `R` `SR` `SSR` `RetireAmount` |
| `OneClickRetire` | 1 | 1 | `KeepLimitBreak` |
| `OperationHandover` | 13 | 1 | `Count` `DailyRunCount` `DailyRunCountUsed` `DailyRunCountRecord` `AutoSupplementTime` `UseHandoverBook` `ConsumeAllBook` `ConsumeAllBookWeekday` `ConsumeAllBookTime` `MaintainOverride` `OilLimit` `ConsumeAllBookRecord` …（全 13 項目） |
| `OpsiAbyssal` | 2 | 1 | `ForceRun` `ContinueAfterRestart` |
| `OpsiAshAssist` | 2 | 1 | `Enable` `Tier` |
| `OpsiAshBeacon` | 8 | 1 | `AttackMode` `AssistRequestLimit` `AssistRequestState` `DossierAutoAttackMode` `DossierSkipAssist` `RequestAssist` `EnsureFullyCollected` `AutoCollectShip` |
| `OpsiCheckLeveling` | 6 | 1 | `TargetLevel` `LastRun` `CheckInterval` `EnableCustomCheck` `CustomCheckPositions` `DelayAfterFull` |
| `OpsiDaemon` | 2 | 1 | `RepairShip` `SelectEnemy` |
| `OpsiDaily` | 7 | 1 | `DoMission` `UseTuningSample` `SkipSirenResearchMission` `KeepMissionZone` `MissionZones` `DeferredMissions` `CollectTargetReward` |
| `OpsiExplore` | 7 | 1 | `SpecialRadar` `ForceRun` `LastZone` `AllowHazard1Leveling` `MeowfficerCleanup` `MeowfficerCleanupState` `ExploreProgress` |
| `OpsiExploreCleanup` | 2 | 1 | `Progress` `State` |
| `OpsiFleetAutoChange` | 3 | 1 | `Enable` `CooldownHours` `LastRun` |
| `OpsiGeneral` | 15 | 1 | `UseLogger` `BuyActionPointLimit` `OilLimit` `RepairThreshold` `UseRepairPack` `RepairPackThreshold` `RepairPackThresholdHazard1` `DoRandomMapEvent` `AkashiShopFilter` `DebugClipRetentionDays` `NotifyOpsiMail` `LauncherPush` …（全 15 項目） |
| `OpsiHazard1Leveling` | 13 | 1 | `TargetZone` `OperationCoinsPreserve` `MinimumActionPointReserve` `ExecuteFixedPatrolScan` `SkipHpCheck` `ActionPointCheckInterval` `SkipStrategicSearchCheck` `Cl1Filter` `RecordNonCL1AP` `RecordSeaMiles` `SeaMilesLastRecord` `PendingMapEvent` …（全 13 項目） |
| `OpsiMeowfficerFarming` | 6 | 1 | `ActionPointPreserve` `HazardLevel` `TargetZone` `StayInZone` `ExecuteFixedPatrolScan` `DebugClip` |
| `OpsiMonthBoss` | 3 | 1 | `Mode` `CheckAdaptability` `ForceRun` |
| `OpsiObscure` | 5 | 1 | `SkipHazard2Obscure` `ForceRun` `FullScan` `RadarScan` `ResumeState` |
| `OpsiPreventActionPointOverflow` | 3 | 1 | `Task` `ActionPointUpperbound` `ActionPointLowerbound` |
| `OpsiScheduling` | 17 | 1 | `BuyActionPoint` `UseSmartSchedulingOperationCoinsPreserve` `OperationCoinsPreserve` `ActionPointPreserve` `OperationCoinsReturnThreshold` `EnableMeowfficerFarming` `EnableObscure` `EnableAbyssal` `EnableStronghold` `TaskPriority` `ObscureAbyssalCheckDelayDays` `StrongholdCheckDelayDays` …（全 17 項目） |
| `OpsiShop` | 3 | 1 | `PresetFilter` `CustomFilter` `DisableBeforeDate` |
| `OpsiSimulatorParameters` | 17 | 1 | `Samples` `Draw` `TotalTime` `TimeUseRatio` `InitialAp` `InitialCoin` `MeowHazardLevel` `CrossWeek` `BuyAp` `Cl1Coin` `Meow3Coin` `Meow5Coin` …（全 17 項目） |
| `OpsiSmartExplore` | 4 | 1 | `Enable` `EventCleanup` `ForceRun` `Progress` |
| `OpsiStronghold` | 3 | 1 | `SubmarineEveryCombat` `ForceRun` `HasStronghold` |
| `OpsiTarget` | 3 | 1 | `TargetFarming` `TargetZone` `LastRun` |
| `OpsiVoucher` | 1 | 1 | `Filter` |
| `Optimization` | 15 | 1 | `OcrDevice` `OcrBackend` `OcrWindowsMlVendorEp` `OcrModelVersionEnglish` `OcrModelVersionChinese` `OcrModelVersionJapanese` `OcrModelVersionTraditionalChinese` `ScreenshotInterval` `CombatScreenshotInterval` `TaskHoardingDuration` `CloseEmulatorDuringLongWait` `WhenTaskQueueEmpty` …（全 15 項目） |
| `PrivateQuarters` | 0 | 1 |  |
| `Pt` | 3 | 1 | `Value` `Color` `Record` |
| `PublicEmotion` | 9 | 1 | `Enable` `Tasks` `FleetValue` `FleetRecord` `FleetRecoveryState` `FleetControl` `FleetRecover` `FleetOath` `FleetOnsen` |
| `PurpleCoin` | 3 | 1 | `Value` `Color` `Record` |
| `RaidDaily` | 1 | 1 | `StageFilter` |
| `Reboot` | 5 | 1 | `Tries` `FirstTryWaitSeconds` `SubsequentTryWaitSeconds` `ObserveSeconds` `ObserveInterval` |
| `Research` | 8 | 1 | `UseCube` `UseCoin` `UsePart` `AllowDelay` `AllowGenreT` `RemainingCommissions` `PresetFilter` `CustomFilter` |
| `Restart` | 4 | 1 | `RandomDelay` `ClearCache` `LoginWaitTimeout` `MoveChannelFloat` |
| `Retirement` | 1 | 1 | `RetireMode` |
| `Reward` | 5 | 1 | `CollectOil` `CollectCoin` `CollectExp` `CollectMission` `CollectWeeklyMission` |
| `ScreenRecord` | 5 | 1 | `StartTimeout` `StopTimeout` `PollInterval` `TranscodeBaseTimeout` `TranscodeMaxTimeout` |
| `Secretary` | 7 | 1 | `CustomFilter` `LowFavorabilityPriority` `FavouriteOnly` `BackupEnable` `CheckInterval` `Notify` `OnePushConfig` |
| `Shipyard` | 4 | 1 | `ResearchSeries` `ShipIndex` `BuyAmount` `LastRun` |
| `ShipyardDr` | 4 | 1 | `ResearchSeries` `ShipIndex` `BuyAmount` `LastRun` |
| `StorageStatistics` | 1 | 1 | `RunIntervalDays` |
| `SupplyPack` | 2 | 1 | `Collect` `DayOfWeek` |
| `Tactical` | 3 | 1 | `TacticalFilter` `RapidTrainingSlot` `SkillAutoSwitch` |
| `TaskBalancer` | 3 | 1 | `Enable` `CoinLimit` `TaskCall` |
| `UiWait` | 20 | 1 | `IslandMapConfirmWait` `IslandMapDestinationWait` `IslandMapConfirmRetryWait` `IslandCharacterConfirmRetryWait` `IslandEntryRetryWait` `PqInteractButtonTimeout` `PqInteractClickWait` `PqInteractStartTimeout` `PqInteractEndTimeout` `PqInteractExitTimeout` `GachaPrepSubmitWait` `GachaPrepTimeout` …（全 20 項目） |
| `WarArchives` | 8 | 1 | `DailyRunCount` `AutoClear` `AutoSelectEvent` `AutoClearTarget` `AutoClearProgress` `DailyRunCountRemain` `DailyRunCountRecord` `DailyRunCountLimit` |
| `Watchdog` | 2 | 1 | `CheckInterval` `DailySummaryCheckInterval` |
| `WoodProcessing` | 2 | 1 | `Positions` `Products` |
| `YellowCoin` | 3 | 1 | `Value` `Color` `Record` |
| `YukikazeTaskManager` | 1 | 1 | `TaskPriorityAdjustment` |
| `C11AffinityFarming` | 1 | 0 | `RunCount` |
| `C122MediumLeveling` | 1 | 0 | `LargeEnemyTolerance` |
| `C124LargeLeveling` | 3 | 0 | `NonLargeEnterTolerance` `NonLargeRetreatTolerance` `PickupAmmo` |
| `C72MysteryFarming` | 1 | 0 | `StepOnA3` |
| `HospitalEvent` | 2 | 0 | `Mode` `Stage` |
| `Minigame` | 1 | 0 | `Collect` |
| `Sos` | 1 | 0 | `Chapter` |

:::

## <DocIcon name="box" /> フィールドの分類と適用ルール

### ユーザー変更可能項目 vs 強制上書き項目

| 定義元ファイル | 挙動 |
| --- | --- |
| `argument.yaml` | 型定義および標準デフォルト値 |
| `default.yaml` | タスク固有の変更可能なデフォルト値 |
| `override.yaml` | 強制上書き。ユーザーによる変更不可（`display: hide` を含む） |

WebUI で設定を変更しても値が元に戻る場合は、まず `override.yaml` を確認してください。

### 可視設定 vs 内部ステータス

`display: hide` が指定されているフィールド（`Campaign.Name` を除く多数の `*Record`、`*State` など）は実行をまたいで状態を維持するための内部ステータスです。状態遷移の仕様を完全に把握している場合を除き、手動編集は避けてください。

### 即時反映 vs 要再起動

| 設定種別 | 反映タイミング |
| --- | --- |
| タスク引数 | タスク境界（次のタスク開始時） |
| スケジューラースイッチ・時刻 | 次回のスケジューリングサイクル |
| `deploy.yaml`（ポート、パスワード、言語） | バックエンドプロセスの再起動時 |
| Android Runtime 設定項目 | Runtime の再起動時 |

## <DocIcon name="circle-alert" /> よくある設定エラー

| 現象 | 主な原因 |
| --- | --- |
| フィールドが存在しない | 当該タスクにそのオプショングループが紐づいていない |
| 保存後に元に戻る | `override.yaml` によって強制上書きされている |
| 項目名が英語キー名で表示される | `i18n` 辞書に該当翻訳が欠落 |
| 変更が反映されない | タスクが実行中。次のタスク境界まで待機 |
| 設定インポート時に項目が消える | バージョン間移行によるフィールドのリネームまたは削除 |

## <DocIcon name="map" /> 関連リンク

- [設定システム（開発者向け）](/ja/azurpilot/developer/config)
- [タスクコマンド一覧](/ja/reference/tasks)
- [CLI・ポート・環境変数](/ja/reference/cli)
