# Android Receiver 详解

Receiver 是 Android 小组件的生命周期入口：组件的放置、更新、删除由系统以广播形式通知到它。它不渲染 UI（渲染是 `GlanceAppWidget` 的事），职责是"什么时候该更新、更新前做什么准备"。

自排调度统一建立在插件的 [HomeWidgetScheduler](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/third_party/home_widget/android/src/main/kotlin/es/antonborri/home_widget/HomeWidgetScheduler.kt) 之上：按 receiver 类名存一份待触发时刻表，只为最近的一个未来时刻设置一个 `AlarmManager` 闹钟；到期由 `HomeWidgetScheduledUpdateReceiver` 广播带 `TRIGGERED_FROM_HOME_WIDGET` 标记的 `ACTION_APPWIDGET_UPDATE`，再为下一个时刻设置闹钟。**时刻表的全量所有者是 Flutter 侧**：`ScheduleWidgetBridge._write` 用 `HomeWidget.scheduleWidgetUpdates` 覆盖整张表（含课程起止、每日零点、`generatedAt + 7 天 + 1ms` 的过期点）。因此 receiver 不能调用 `HomeWidgetScheduler.schedule`（同样是整表替换），只能用两个增量 API：

- `mergeAndArmNext`：把若干时刻并入已存的表，不丢弃任何未来时刻；
- `pruneAndArmNext`：丢掉已过去的时刻并为下一个时刻设置闹钟；`catchUp = true` 时若表里已有过期时刻会先补一次更新，`catchUp = false` 用于调用方自己刚渲染过的场景。

数据从哪来、谁负责渲染见[概览](/development/mobile/widgets/)。

系统通过 `AppWidgetProvider.onReceive` 按广播动作分发四个钩子：

| 钩子 | 触发时机 |
| --- | --- |
| `onEnabled` | 该组件类型第一次在桌面被放置 |
| `onUpdate` | 需要刷新：首次放置后、闹钟到点、重启恢复 |
| `onDeleted` | 删除了一个或多个实例 |
| `onDisabled` | 最后一个实例被移除 |

基类 `HomeWidgetGlanceWidgetReceiver` 已经实现了默认行为：`onEnabled` 调 `pruneAndArmNext(catchUp = false)`，按桥存的时刻表重新设置下一次闹钟（首次放置时系统会触发一次更新，无需补更新）；`onUpdate` 对每个实例刷新 Glance 状态并重渲染。四个钩子都由 `AppWidgetProvider.onReceive` 分发，`ACTION_APPWIDGET_UPDATE` 经 `super.onReceive` 才调到 `onUpdate`，所以子类覆盖 `onReceive` 时先 `super.onReceive` 会先完成渲染，再做自己的重排。三个 receiver 只在需要补充语义时覆盖：

```mermaid
sequenceDiagram
  participant S as Android 系统
  participant R as Receiver
  participant W as GlanceAppWidget
  S->>R: onReceive（ACTION_APPWIDGET_ENABLED）→ onEnabled
  R->>R: HomeWidgetScheduler.pruneAndArmNext(catchUp=false)（基类默认实现，只重新设置闹钟）
  S->>R: onReceive（ACTION_APPWIDGET_UPDATE）
  R->>R: super.onReceive → onUpdate（基类默认：刷新 Glance 状态）
  R->>W: 重渲染
  R->>R: NextClass：系统驱动时 pruneAndArmNext，随后 mergeAndArmNext 并入倒计时翻页点
  R->>R: CourseTimeline：仅系统驱动时 pruneAndArmNext
  S->>R: onReceive（ACTION_APPWIDGET_DELETED）→ onDeleted
  S->>R: onReceive（ACTION_APPWIDGET_DISABLED）→ onDisabled
  R->>R: 仅 CourseTimeline 取消调度
```

## NextClassWidgetReceiver

代码在 [NextClassWidget.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/NextClassWidget.kt) 末尾。三个 receiver 里唯一自己精算刷新时刻的：

- 不覆盖 `onEnabled` / `onUpdate`：基类已经会按桥存的时刻表设置下一次闹钟；源码注释写明，在这里再排新表会把完整时刻表（含 `+1ms` 过期切换）替换成单条记录。
- 覆盖 `onReceive`：先走基类；只处理 `ACTION_APPWIDGET_UPDATE`。如果广播不是插件/闹钟触发的（`TRIGGERED_FROM_HOME_WIDGET` 为假，例如重启后的系统更新），先 `pruneAndArmNext(catchUp = false)` 按已存的表重新设置下一次闹钟。
- 随后读共享存储里的投影，经 `nextUpdateAt(now)` 从四类候选时刻中取最近的一个——倒计时文案的下次翻页（5 分钟取整边界，剩余超过 24 小时后改为小时粒度）、八天窗口内下一门课程的起止、下一上海午夜、`generatedAt + 7 天 + 1ms` 的投影过期点——交给 `mergeAndArmNext` 并入时刻表，让闹钟链继续往下走。
- 为什么需要这层自排：倒计时翻页点依赖渲染侧状态机，`updateTimesAfter` 算不出来（它只排课程起止、午夜、过期点）。分工是 Flutter 排粗粒度时刻、receiver 补翻页，且只合并、不覆盖。
- 投影不存在或 `nextUpdateAt` 返回空时直接返回，不合并任何时刻。

## TodayScheduleWidgetReceiver

代码在 [TodayScheduleWidget.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/TodayScheduleWidget.kt) 末尾。纯宿主：除 `override val glanceAppWidget` 外没有任何 override，生命周期全走基类默认实现。它的更新完全来自 Flutter——`updateTimesAfter` 排的课程起止、午夜、过期点已覆盖"今日课表"需要的全部刷新时机，没有需要原生侧补算的细粒度时刻。只有渲染内容依赖 Flutter 算不出的时刻时才需要自排。

## CourseTimelineWidgetReceiver

代码在 [CourseTimelineWidget.kt](https://github.com/YourTongji/YourTJ-Hub/blob/dev/apps/mobile/packages/forum_app/android/app/src/main/kotlin/tj/yourtj/forum_app/widget/CourseTimelineWidget.kt) 末尾。生命周期钩子覆盖最全的一个：

- `onEnabled` 走基类默认实现（`pruneAndArmNext` 重设下一次闹钟）
- `onUpdate` 走基类渲染；午夜翻页由 Flutter 的 `updateTimesAfter` 排给三个 receiver。
- `onReceive`：只在系统驱动更新（`ACTION_APPWIDGET_UPDATE` 且不带 `TRIGGERED_FROM_HOME_WIDGET`）时 `pruneAndArmNext(catchUp = false)` 按已存的表重新设置下一次闹钟。时间线没有倒计时，所以不解析投影、不调用 `mergeAndArmNext`。
- `onDeleted`：清理被删实例的"显示明天"偏好（`course_timeline_show_tomorrow:<appWidgetId>`），组件删了偏好不残留。
- `onDisabled`：`HomeWidgetScheduler.cancel` 取消调度，最后一个组件移除后不再空转。

同一文件里的切换按钮走 [ActionCallback](https://developer.android.com/reference/kotlin/androidx/glance/appwidget/action/ActionCallback)（`ToggleCourseTimelineDayAction`），链路是：点击 → 把 `glanceId` 换成 `appWidgetId` → 翻转该实例的偏好 → `updateAppWidgetState` 同步插件状态 → `widget.update` 立即重渲染。

## 系统广播与其他端

- `HomeWidgetScheduledUpdateReceiver` 在 manifest 里监听 `BOOT_COMPLETED`、`MY_PACKAGE_REPLACED` 与 `SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`，重启、重装或重新授予精确闹钟权限后调用 `rescheduleAll` 为所有 receiver 重新设置闹钟；应用未申请 `SCHEDULE_EXACT_ALARM`，闹钟不精确，可能被系统延迟。
- iOS 侧没有 receiver 概念：WidgetKit 由系统统一调度，组件无需关心生命周期钩子，刷新时刻由 `Projection.timelineDates(after:)` 生成时间线条目。
- HarmonyOS 侧也没有 receiver：Form Kit 负责卡片生命周期与交互回调（`ScheduleFormAbility.ets` 的 `onAddForm` / `onUpdateForm` / `onRemoveForm` 管理卡片，`onFormEvent` 处理切换按钮；"显示明天"偏好按 form id 存，`onRemoveForm` 时清理），系统按 `schedule_forms.json` 的 00:00 与 `updateDuration` 定时刷新，App 写入后调 `refreshCards` 主动刷新。
