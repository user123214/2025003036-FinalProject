# 习惯打卡 - Habit Tracker

一个基于 Jetpack Compose + Material 3 的 Android 习惯打卡应用。

## 功能特性

- 新增/编辑/删除习惯（支持颜色和图标个性化）
- 每日打卡（支持备注）
- 连续打卡天数统计
- 周完成率进度条 + 7 天日历圆点视图
- 搜索和筛选习惯
- 3 套主题背景切换（晨间仪式感 / 硬核生产力 / 趣味多巴胺）
- 深色/浅色模式

## 技术栈

- **UI：** Jetpack Compose + Material 3
- **数据库：** Room（2 张表：habits + habit_records）
- **网络：** Retrofit + OkHttp（Advice Slip API）
- **状态管理：** ViewModel + StateFlow
- **持久化：** DataStore Preferences
- **导航：** Navigation Compose
- **异步：** Kotlin Coroutines

## 运行环境

- **最低 Android 版本：** API 24（Android 7.0）
- **推荐 Android 版本：** API 34+
- **开发环境：** JDK 17+、Android Studio Hedgehog+

## 运行步骤

1. 使用 Android Studio 打开本项目
2. 等待 Gradle 同步完成
3. 连接模拟器（API 24+）或真机，点击 Run 按钮
4. 点击右下角 `+` 按钮创建第一个习惯开始使用
