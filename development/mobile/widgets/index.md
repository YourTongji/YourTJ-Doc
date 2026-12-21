# 桌面小组件

移动端在 Android（Glance）、iOS（WidgetKit）和 HarmonyOS（ArkTS Form Kit）上提供桌面课表小组件。小组件不联网，渲染所需的数据全部来自 App 提前写入共享存储的本地投影。投影由两部分组成：校园快照推算出的官方课表，以及自定义格子。快照的结构与淘汰规则见[持久化存储](/development/mobile/persistence)。

下文 `lib/` 开头的路径都相对 `apps/mobile/packages/forum_app/`；各层的完整路径见文末表格。

## 组件清单与平台差异

| 组件 | Android | iOS | HarmonyOS |
| --- | --- | --- | --- |
| 下一节课（NextClass） | 尺寸分档 Compact / WideCompact / Expanded | 仅 systemSmall | 2*2 / 2*4 |
| 今日课表（TodaySchedule） | 中尺寸今日 + 大尺寸今日/明天双列 | systemMedium / systemLarge；中尺寸在今日非 unknown 且剩余课程不超过 2 门时并排显示明天 | 2*4 / 4*4 |
| 课程时间线（CourseTimeline） | 可 resize，带"今天/明天"切换按钮 | 无实现 | 2*4 / 4*4，带"今天/明天"切换按钮 |

Android 三个组件是 [GlanceAppWidget](https://developer.android.com/develop/ui/compose/glance)，由 [`NextClassWidgetReceiver`](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/NextClassWidget.kt) / [`TodayScheduleWidgetReceiver`](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/TodayScheduleWidget.kt) / [`CourseTimelineWidgetReceiver`](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/CourseTimelineWidget.kt) 三个 receiver 托管，均继承 vendored home_widget 插件的 `HomeWidgetGlanceWidgetReceiver`；生命周期钩子与自排调度见 [Android Receiver 详解](/development/mobile/widgets/receivers)。iOS 只有一个 [WidgetBundle](https://developer.apple.com/documentation/widgetkit/widgetbundle)，内含 `NextClassWidget` 和 `TodayScheduleWidget` 两个 [StaticConfiguration](https://developer.apple.com/documentation/widgetkit/staticconfiguration)。HarmonyOS 的三种卡片共用 `ScheduleCard.ets` 一个渲染入口，由 `schedule_forms.json` 声明三个 form（NextClass / TodaySchedule / CourseTimeline），`ScheduleFormStore.ets` 读投影、算状态并刷新卡片，`ScheduleWidgetPlugin.ets` 实现 Flutter 侧 `home_widget` 通道。

各端的渲染行为有几处刻意不同：

- **已结束课程**：iOS 在展示层过滤——`Day.remaining(at:)` 只保留 `endAt > now` 的课程，已结束课程自动从列表消失；但状态计算走未过滤的完整天，以此区分"今日课程已结束"（finished）和"今天没课"（noClasses）。Android 不过滤全天列表，而是用 `current` 标记高亮状态机选中的课程（正在上的那门；课间或尚未开始时是下一门）；HarmonyOS 同样渲染未过滤的当日课程，状态由 `nextClass` 计算，列表项不单独高亮。
- **明天切换**：仅 Android 与 HarmonyOS 的 CourseTimeline 有逐组件的"今天/明天"切换。iOS 的明天内容只在今日课表组件内附带展示。
- **刷新驱动**：iOS 完全由 WidgetKit 时间线驱动；Android 依赖 Flutter 与 receiver 双方排的闹钟；HarmonyOS 依赖 Form Kit 的系统定时刷新（`schedule_forms.json` 声明 `scheduledUpdateTime: 00:00`、`updateDuration: 1`）加 App 写入后的主动刷新，见下节。
- **可点击区域**：iOS 整个组件可点；Android 的列表区域（TodaySchedule 大尺寸、CourseTimeline 的 `LazyColumn`）内课程项不响应点击，标题等非列表区域可点；没有列表的 NextClass 与 TodaySchedule 中尺寸整块可点；HarmonyOS 整张卡片可点。

## 数据流

```mermaid
flowchart LR
  A["校园页快照<br/>campus_snapshot_store"] --> B["ScheduleWidgetProjection<br/>schema 2"]
  M["自定义格子<br/>timetable_memo_store"] -->|"setBlocks"| C["ScheduleWidgetBridge"]
  B --> C
  C --> D["共享存储"]
  D --> E["Android Glance"]
  D --> F["iOS WidgetKit"]
  D --> G["HarmonyOS Form Kit"]
```

- **官方课表来源**：校园页把 profile / calendar / timetable / today 四类数据以单行原子快照写入 `CampusSnapshotStore`（`lib/src/offline/campus_snapshot_store.dart`）。小组件只消费这份快照的投影，不请求学校接口，也不读排课器 store——排课方案（`/api/pk/plan-items`）不进小组件。
- **自定义格子叠加**：自定义格子（点空白格添加或长按拖动选多节，模型是 `lib/src/pages/campus/timetable/timetable_memo_store.dart` 的 `TimetableBlock`）经 `ScheduleWidgetBridge.setBlocks` 交给桥；`ScheduleWidgetProjection.withBlocks` 把它按星期与教学周叠进 `days[].courses[]`，课程带 `custom: true`。投影带标题、地点、颜色、星期、节次与周次（及格子 id），备注留在 App 里。叠加不落在节假日、调休日（`kind == 'moved'`）和未知日上。
- **投影生成**：`ScheduleWidgetProjection.fromSnapshot`（`lib/src/campus_widget/schedule_widget_projection.dart`）把快照整理成 schema 2 投影：当日保留服务端权威结果，校历规则可靠时再推算未来七天；时区固定 `Asia/Shanghai`。`blocks` 字段随投影保存自定义格子，后续学校刷新时由 `withBlocks` 重新排布。
- **写入触发点**：三处。
  - `_commitPersistent`（`lib/src/pages/campus/campus_state.dart`）：校园页刷新完成、四个白名单数据集齐全时，先落快照，再拉校历规则，最后经 `ScheduleWidgetBridge.write` 写入共享存储；桥写入前会把已保存的自定义格子重新叠上。两处失败都有容忍：校历规则拉取失败时保留权威快照、未来天按 unknown 发布；桥写入失败时异常被吞掉，快照本身仍可读。
  - `setBlocks`（`timetable_memo_store.dart` 的 `timetableMemoProvider`）：自定义格子加载完成或变更时发布；桥把格子记入按账号作用域分的缓存，再读回当前投影，只有作用域一致且格子确有变化时才重写（投影不存在或作用域不匹配时不写，格子留待下一次 `write` 叠上），不依赖校园页刷新。
  - 设置页「从离线课表刷新」（`lib/src/pages/settings/schedule_widget_settings_page.dart` 的 `_refresh`）：读已落盘快照并请求校历规则重建投影后写入（规则请求失败时未来天按 unknown 发布）；刷新前需完成隐私确认。
- **共享存储**：App Group `group.tj.yourtj.forumApp.widgets`，是 Flutter 写投影、原生读投影的通道。该标识符仅 iOS 生效，即 [App Groups](https://developer.apple.com/documentation/xcode/configuring-app-groups) 共享容器；Android 侧插件忽略它，数据落在插件固定的 SharedPreferences 文件里；HarmonyOS 落在 Form Kit 的 GSKV preferences（`ScheduleFormStore.ets` 的 `yourtj_schedule_widget`）。原生解析失败一律按无投影处理。

共享存储里的键：

| 键 | 内容 |
| --- | --- |
| `schedule_widget_projection` | 正式投影 |
| `schedule_widget_projection_pending` | 两段式落盘的临时键 |
| `schedule_widget_empty_state` | 终态（`ready` 或四个清除终态） |
| `schedule_widget_transparency_percent` | 背景透明度（0–15，默认 9） |
| `schedule_widget_site` | 写入时的站点 origin，用于切换环境时清旧投影 |

**调度分工**（写入完成后由谁、在什么时刻唤醒组件）：

- Flutter 侧 `updateTimesAfter` 算出候选时刻：八天窗口内全部课程的起止时间（过期点之前）、每个自然日的 00:00（上海）、`generatedAt + 7 天 + 1ms` 的过期点。这组时刻在 `_write` 时同时排给 NextClass、TodaySchedule、CourseTimeline 三个 Android receiver。
- iOS 不设闹钟：WidgetKit `getTimeline` 用 `timelineDates(after:)` 生成同构的时间线条目（课程起止、每日零点、过期点），渲染到条目时刻自动切换。
- HarmonyOS 不排自定义闹钟：插件对 `scheduleWidgetUpdates` / `cancelScheduledWidgetUpdates` 直接返回 false，刷新由 Form Kit 的系统定时（`schedule_forms.json`）和 App 写入后的 `refreshCards` 驱动。
- Android 三个 receiver 的生命周期钩子都走 vendored 插件的 `HomeWidgetGlanceWidgetReceiver` 基类（`onEnabled` 用 `pruneAndArmNext` 按桥存的时刻表设置下一次闹钟）。NextClass 还在 `onReceive` 里把倒计时翻页点经 `mergeAndArmNext` 合并进时刻表；CourseTimeline 在系统驱动更新时重新设置下一次闹钟，并在最后一个组件移除时取消调度。详见 [Android Receiver 详解](/development/mobile/widgets/receivers)。

Android manifest 注册了 `HomeWidgetScheduledUpdateReceiver`，监听 `BOOT_COMPLETED`、`MY_PACKAGE_REPLACED` 与 `SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`，重启、重装或重新授予精确闹钟权限后闹钟恢复。MainActivity 启动时会调用 `publishScheduleWidgetPreviews`（仅 Android 15+ 生效）生成选择器预览，按安装时间缓存，失败则保留静态预览资源。

## 投影 schema（schema 2）

`schemaVersion` 为 2，时区恒为 `Asia/Shanghai`，各端解析时版本或时区不匹配即拒绝。`days` 是八天窗口（今天 + 未来 7 天）：`days[0]` 是服务端权威结果（`source: server-adjusted`），其余每天在校历规则可靠时为 `local-resolved`（由校历规则与学期课表本地推算，含调课、补课、节假日），规则不可用时为 `unknown`——unknown 天照常发布，组件显示"需要更新课表"而不是编造内容。`generatedAt` 距今严格大于 7 天即视为过期（stale）。

Dart 模型、Kotlin 解析器、Swift 解码器保留 schema 1 读路径：读 `today` 对象加 `schoolDate` 与 `semester.week`，旧数据可直接迁移；HarmonyOS 的 `ScheduleData.ets` 只接受 schema 2。

顶层字段的读取方如下（`toJson` 写出的每个字段都列出）：

| 字段 | 读者 |
| --- | --- |
| `schemaVersion` / `timezone` | 各端解析时校验 |
| `identity.siteKey` / `accountScope` / `bindingRevision` | 原生解析时校验非空后即丢弃；Dart 保留 `accountScope` 用于作用域匹配，见下节 |
| `generatedAt` | 各端读（过期判断、"更新于"） |
| `schoolDate` | schema 1 读路径消费（Dart / Kotlin / Swift） |
| `semester.id` | Dart / iOS 读入模型但未用于展示 |
| `semester.week` | schema 1 读路径消费（Dart / Kotlin / Swift） |
| `sectionTimes` | Dart 读回用于 `withBlocks` 重排自定义格子；原生不读（课程起止已带具体时间） |
| `days[].date` / `kind` / `courses` | 各端读 |
| `days[].week` | Android / iOS 读（表头"第 N 周"）；HarmonyOS 读入卡片数据但未展示 |
| `days[].adjustmentLabel` | Android / iOS 读（调休标签、节假日标题）；HarmonyOS 不读 |
| `days[].source` | Android / iOS 解码但未用于渲染；HarmonyOS 不读 |
| `days[].holiday` | 目前无读取方 |
| `blocks` | Dart `fromJson` / `withBlocks` 读回，用于后续学校刷新重排；原生不读 |

`days[].courses[]` 每门课：`stableId`（对 `[源日期|]名称|星期|起始节|结束节|教室` 做 sha256 取前 16 位：当日服务端结果不带日期前缀，本地推算的未来天以源日期为前缀，补课/调课取原上课日，同一门课改期后 id 仍稳定）、`name`、`teacher`、`room`、`campus`、`startSection` / `endSection`、`startAt` / `endAt`（上海时区 ISO 串）、`colorSlot`（1–8：官方课程由 Dart 侧 `courseColorSlotFor(name)` 按课程名稳定分配，自定义格子沿用格子颜色）。自定义格子叠出的课程额外带 `custom: true`——Dart 侧用它在下一次重排时替换上一次叠加的格子课程，原生忽略该字段、按普通课程渲染。Android 侧 8 个槽位对应 `widget_colors.xml` 的色值资源，iOS 侧 8 个槽位在 Swift 里以硬编码的明/暗两套 RGB 数组镜像 web 端 `tokens.css` 的 `--gf-color-course-1..8`，HarmonyOS 侧对应 `color.json` 的 `course_slot_*`。

`blocks` 仅非空时写出。`blocks[]` 每项：`id`、`title`、`place`、`colorSlot`（1–8）、`days`（1=周一 … 7=周日）、`start` / `end`（节次）、`weeks`（教学周，空数组表示每周重复）。

## 生命周期与隐私

**隐私确认**。首次打开小组件设置页或从课表页添加小组件前，会弹隐私确认（`confirmScheduleWidgetPrivacy`，`lib/src/pages/settings/schedule_widget_settings_page.dart`；结果记在 SharedPreferences 的 `schedule_widget_privacy_ack`）。确认前设置页不刷新、课表页不请求 launcher 添加；校园页刷新仍按自身流程写入投影。

**添加小组件**。课表页的小组件面板（`lib/src/pages/campus/timetable/campus_timetable_sheets.dart` 的 `_WidgetSheet`）在 Android 8+ 与 HarmonyOS 上可请求桌面添加：`ScheduleWidgetBridge.canRequestPin()` 探测支持后，`requestPin(kind)` 在 Android 上打开 launcher 的放置对话框、在 HarmonyOS 上打开 Form Kit 的卡片管理界面（用户仍需确认）；iOS 没有该 API，面板只展示手动步骤。

**身份字段不做账号比对**。`siteKey` 与 `accountScope` 是写入端对站点、账号作用域做 sha256 后截取前 16 位，`bindingRevision` 是快照里的服务端绑定版本号原样写入；原生解析后只校验非空即丢弃。Dart 侧只用 `accountScope` 做作用域匹配：`setBlocks` 只在读回投影的 `accountScope` 与格子来源一致时重写，`_write` 按它取缓存的格子、只沿用同作用域投影里的 `blocks`。任何一端都不拿它与当前登录账号比较，跨账号隔离靠清除流程。

**清除入口与终态**。`ScheduleWidgetBridge.clear(state:)` 删除投影和临时键、写入终态到 `schedule_widget_empty_state`、取消三个 receiver 的闹钟并触发一次刷新。终态有四个，各自有专属文案（各端一致）：

| 终态 | 触发入口 |
| --- | --- |
| `signedOut` | 登出、401 会话失效、重新登录进入登录页：`clearOfflineCache` / `clearOfflineCacheQuietly`（`lib/src/providers.dart`） |
| `unbound` | 校园页发现未绑定：`_clearPersistent`（`lib/src/pages/campus/campus_state.dart`） |
| `authorizationRequired` | 校园页发现绑定需要重新授权：同上 |
| `needsData` | 默认终态；设置页「清除桌面数据」（`schedule_widget_settings_page.dart` 的 `_clear`）、设置页「清除校园缓存」（`lib/src/pages/settings/campus_cache_clear_tile.dart` 的 `clearCampusDeviceCache`）、校园页其余清除路径，以及切换站点环境时 `prepareEnvironment` 清旧站点的投影 |

写入流程有三层保护：

- **两段式落盘**：先写临时键 `schedule_widget_projection_pending`，读回并完整反序列化校验后才提升为正式键、清掉临时键，同时把 `empty_state` 置为 `ready`；写一半被杀进程不会留下半份数据。读到 `ready` 但无投影时各端都按"需要更新课表"渲染。
- **代际隔离**：桥内 `generation` 计数器在 `clear`、清除校园缓存（`clearCampusDeviceCache` 与 CacheCoordinator 的 campus 失效回调直接调 `bridge.invalidate()`）或 `offlineCacheEpochProvider` 变化时递增；`write`、`setBlocks` 入队时记下代际，执行时与最新代际比对，作废旧账号排队中的写入。`prepareEnvironment` 与 `write` / `setBlocks` / `clear` 共用同一条串行队列。
- **站点切换清理**：`prepareEnvironment(site)` 在存储初始化时调用（`lib/src/storage/storage_providers.dart` 的 `storageBootstrapProvider`，dev 用 `https://dev.yourtj.de`，生产用 `https://f.yourtj.de`）。原生容器由开发与生产安装共享，站点与记录的 `schedule_widget_site` 不同时先 `_clear('needsData')` 再写入新站点。

## 设置与存储占用

背景透明度在设置页用滑块调整（0–15%，默认 9%），写入共享存储的 `schedule_widget_transparency_percent` 后触发组件刷新；连续手势的写入由 `schedule_widget_transparency.dart` 串行排序，旧写入不会覆盖新写入。

小组件的共享存储占用由 `ScheduleWidgetBridge.usageBytes()` 统计（投影与临时键的 UTF-8 字节数），并计入设置页存储统计的 campus 类别（`lib/src/storage/storage_providers.dart`）。

## 深链契约

组件点击经深链回 App：

- **构造方**：Android 在组件表面点击时以 `HOME_WIDGET_LAUNCH_ACTION` 启动 `ThemeRouterActivity`，URI 为 `yourtj://campus/today`。iOS 两个组件的 `widgetURL` 均为 `yourtj://campus/today?homeWidget=true`。HarmonyOS 的 `ScheduleCard` 用 `postCardAction` 打开 `EntryAbility`，NextClass / TodaySchedule 传 `yourtj://campus/today`，CourseTimeline 传 `yourtj://campus/timetable`。
- **转发方**：iOS vendored home_widget 插件的 scene 回调只转发带 `homeWidget` 查询参数的链接，其余深链不走小组件通道。Android 插件以 launch action 识别组件点击。HarmonyOS 的 `ScheduleWidgetPlugin.acceptWant` 只接受上述两个 `widgetUri` 并转发到 `home_widget/updates` 事件流。
- **消费方**：`scheduleWidgetLinkProvider`（`lib/src/providers.dart`）把链接流交给 `lib/src/app.dart`，只校验 `scheme == yourtj` 且 `host == campus`，然后递增 `scheduleWidgetEntryProvider` 并 `go('/campus')`；校园页监听到计数器变化后从设备快照直接打开课表页并后台刷新（`enterFromWidget('timetable')`）。

点击是**组件级**行为：Android 的 `LazyColumn` 列表区域会消费触摸，列表内课程项不触发跳转；标题等非列表区域响应点击，没有列表的 NextClass 与 TodaySchedule 中尺寸整块可点。若未来需要"点课程聚焦"，正确入口是给 `LazyColumn` 的 item 各自加 `clickable` 并在 URI 上重新引入课程标识参数——不要把列表区域的静默当作 bug 修掉。

## 守护测试

小组件契约由三层测试守护，改动任一层都会先于真机暴露问题：

- `test/campus_widget_test.dart`（12 个测试）：Dart 逻辑单测，用内存数据库与假仓库跑真实代码。覆盖：快照的原子写入、作用域隔离、损坏 schema 丢弃；投影最小化（编码结果不含姓名、token、cookie、学号、邮箱、成绩、消息）与状态机（upcoming / inClass / break / finished / noClasses / holiday / needsRefresh / stale）；过期点精确边界的空课条目；八天窗口内服务端今日权威、未来天本地推算、节假日与调课规则；自定义格子按星期与教学周落位、不落节假日/调休日、往返后仍可重排；11 / 12 节时间回退；schema 1 读路径与可选文本清洗；网络失败时保留最后一份快照与投影；绑定版本变化时清掉旧快照与小组件；校历规则失败仍发布 unknown 未来天。
- `test/native_widget_structure_test.dart`（23 个测试）：原生结构与数值契约测试，直接读源文件与工程文件做字符串/正则匹配。覆盖：HarmonyOS 卡片的可 resize 尺寸；Glance 组件纯本地渲染（无 `java.net` / `OkHttp`，iOS 无 `URLSession`）与无障碍语义；manifest 的 receiver 注册、`BOOT_COMPLETED`、不申请 `SCHEDULE_EXACT_ALARM`；三个 widget 的尺寸、resize 模式与选择器预览资源；Android 12 预览缩放与 4dp 色条；大型课表双等宽列与独立滚动结构；NextClass 尺寸分档与宽紧凑布局；CourseTimeline 的今天/明天切换与 receiver 接线；三个 receiver 共用桥的更新时刻表、`clear` 取消全部 receiver、receiver 不得用 `schedule` 覆盖桥的时刻表（NextClass 用 `mergeAndArmNext`，CourseTimeline 不合并）；iOS WidgetBundle 构成、Runner 与扩展的 App Group entitlements、部署目标（均为 iOS 15.0，home_widget 桥同最低版本）；iOS 课程色与 web `tokens.css` 做数值换算比对；字号下限（iOS ≥11pt）与截断策略；vendored home_widget 插件的 iOS 13 reload 兼容行为（reload 返回 false，保证登录清理能完成）；深链必须带 `homeWidget=true` 标记；debug 配置与开发 APK 的 ABI splits。
- 交互层测试：`test/campus_widget_entry_test.dart`（点小组件后先用快照打开课表、后台等新数据；普通恢复仍等校验后的新数据）、`test/schedule_widget_settings_test.dart`（隐私确认只弹一次；刷新会用校历规则补明天课程）、`test/schedule_widget_transparency_test.dart`（透明度手势写入排序、失败回滚）。

## 各层位置

| 层 | 位置 |
| --- | --- |
| Flutter 桥接 | [schedule_widget_bridge.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/campus_widget/schedule_widget_bridge.dart) |
| 投影模型 | [schedule_widget_projection.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/campus_widget/schedule_widget_projection.dart) |
| 自定义格子来源 | [timetable_memo_store.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/pages/campus/timetable/timetable_memo_store.dart) |
| 写入触发 | [campus_state.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/pages/campus/campus_state.dart) |
| 设置页、隐私确认与手动刷新 | [schedule_widget_settings_page.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/pages/settings/schedule_widget_settings_page.dart) |
| 透明度滑块 | [schedule_widget_transparency.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/pages/settings/schedule_widget_transparency.dart) |
| 添加小组件入口 | [campus_timetable_sheets.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/pages/campus/timetable/campus_timetable_sheets.dart)（`_WidgetSheet`） |
| 存储占用统计 | [storage_providers.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/storage/storage_providers.dart) |
| 深链消费 | [app.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/app.dart)、[providers.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/lib/src/providers.dart) |
| Android 基类与组件表面（含 Android 15+ 预览） | [ScheduleGlanceWidget.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/ScheduleGlanceWidget.kt) |
| Android 共享 UI | [ScheduleWidgetCommon.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/ScheduleWidgetCommon.kt) |
| Android 下一节课 | [NextClassWidget.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/NextClassWidget.kt)（含 receiver） |
| Android 今日课表 | [TodayScheduleWidget.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/TodayScheduleWidget.kt)（含 receiver） |
| Android 课程时间线 | [CourseTimelineWidget.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/CourseTimelineWidget.kt)（含 receiver 与日期切换 action） |
| Android 解析 | [ScheduleWidgetData.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/ScheduleWidgetData.kt) |
| iOS WidgetKit | [ScheduleWidgets.swift](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/ios/ScheduleWidgets/ScheduleWidgets.swift) |
| iOS 解析 | [ScheduleProjection.swift](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/ios/ScheduleWidgets/ScheduleProjection.swift) |
| HarmonyOS 卡片与表单 | [ScheduleCard.ets](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/ohos/entry/src/main/ets/widget/pages/ScheduleCard.ets)、[ScheduleFormStore.ets](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/ohos/entry/src/main/ets/widget/ScheduleFormStore.ets)、[ScheduleFormAbility.ets](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/ohos/entry/src/main/ets/widget/ScheduleFormAbility.ets)、[ScheduleData.ets](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/ohos/entry/src/main/ets/widget/ScheduleData.ets) |
| HarmonyOS 插件与表单声明 | [ScheduleWidgetPlugin.ets](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/ohos/entry/src/main/ets/widget/ScheduleWidgetPlugin.ets)、[schedule_forms.json](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/ohos/entry/src/main/resources/base/profile/schedule_forms.json) |
| home_widget 插件 | [third_party/home_widget/](https://github.com/YourTongji/YourTJ-Hub/tree/dev/apps/mobile/third_party/home_widget/)（仓库内 vendor，非 pub 依赖；含 `HomeWidgetScheduler.kt`） |
| Dart 逻辑测试 | [campus_widget_test.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/test/campus_widget_test.dart) |
| 原生契约测试 | [native_widget_structure_test.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/test/native_widget_structure_test.dart) |
| 交互层测试 | [campus_widget_entry_test.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/test/campus_widget_entry_test.dart)、[schedule_widget_settings_test.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/test/schedule_widget_settings_test.dart)、[schedule_widget_transparency_test.dart](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/test/schedule_widget_transparency_test.dart) |
