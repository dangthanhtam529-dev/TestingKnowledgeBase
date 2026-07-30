---
title: Android Activity exported 外部启动机制
created: 2026-07-28
tags: [#逻辑, #Android, #Appium, #移动端]
type: 逻辑
status: 完成
confidence: ⭐⭐
---

# Android - Activity exported 外部启动机制

> 一句话总结：**Android 11+ 默认所有未显式声明 `exported` 的 Activity 都不允许外部进程启动——这正是 Appium 报 `SecurityException: ... not exported` 的根因。**

## 一、为什么

Android 11（API 30）引入了**包可见性（Package Visibility）**的强化策略，目的：

- 防止 App A 通过 Intent 偷偷拉起 App B 的私有页面（窃取数据 / 钓鱼）
- 收紧第三方进程对其他 App 内部组件的访问
- 让 App 开发者显式声明"哪些组件是公开的"

直接影响：**Appium（注入的 UiAutomator2 server 是一个外部进程）想启动一个目标 App 的 Activity，如果这个 Activity 没声明 `exported="true"`，Android 系统直接拒绝。**

## 二、怎么做（机制原理）

### 2.1 `exported` 属性语义

Android Manifest 中：

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">   <!-- 公开，允许外部启动 -->
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>

<activity
    android:name=".PrivateActivity"
    android:exported="false">  <!-- 私有，仅本应用内部能启动 -->
</activity>
```

### 2.2 哪些 Activity 默认可以外部启动

| 情况 | 默认是否可外部启动 |
|---|---|
| **带 `LAUNCHER` intent-filter** | ✅ 可以（系统启动器需要） |
| **带其他 intent-filter 但没声明 exported** | ⚠️ Android 12+ 强制要求显式声明 |
| **只有 `<intent-filter>` 无 `exported`**（target SDK 31+） | ❌ 编译警告 + 运行时拒绝 |

### 2.3 报错信息解读

```
java.lang.SecurityException: Permission Denial:
starting Intent { ... cmp=com.xxx/.yyy.ZZZActivity }
not exported from uid 10043
```

**含义拆解**：

| 部分 | 含义 |
|---|---|
| `Permission Denial` | 权限拒绝 |
| `cmp=com.xxx/.yyy.ZZZActivity` | 你想启动的目标组件 |
| `not exported from uid 10043` | 这个组件没有被 uid 10043（你的 Appium 注入进程）的用户导出 |
| `uid 10043` | Appium 注入的 UiAutomator2 server 在设备里的 uid，**跟你 App 自己的 uid 不同** |

## 三、反例（千万别这么干）

```python
# ❌ 硬猜一个看起来像主界面的 Activity
options.app_activity = "com.xunmeng.pinduoduo.ui.activity.HomeActivity"
# 报错：SecurityException: ... not exported
```

**为什么错**：
- `HomeActivity` 是拼多多某个内部页面，**不是** LAUNCHER Activity
- 它没声明 `exported="true"`，所以拒绝外部启动
- 即使你**猜对了**主页面名，App 改版后名也会变，**写死就是定时炸弹**

## 四、正确的做法

### 方案 1：只写 `app_package`，让 Appium 自己找（✅ 推荐）

```python
options.app_package = "com.xunmeng.pinduoduo"
# ⚠️ 不写 app_activity
```

Appium Server 会用 LAUNCHER intent 自动找入口 Activity。

### 方案 2：自己查 LAUNCHER Activity（兜底）

```bash
adb shell cmd package resolve-activity --brief \
  -c android.intent.category.LAUNCHER \
  -a android.intent.action.MAIN \
  <包名>
```

输出形如：

```
com.xunmeng.pinduoduo/com.xunmeng.pinduoduo.ui.PDDMainActivity
```

把它填回去（**只用于确认是哪个 Activity**，**不要硬猜**）。

### 方案 3：确实要启动非 LAUNCHER 页面

**唯一可行的场景**：测应用内部跳转流程。

```python
options.app_package = "com.example.app"
options.app_activity = "com.example.app.internal.SomePage"   # 必须确认 exported=true
```

这种用法**只在你知道对方 manifest 里确实声明了 `exported="true"` 时才用**，并且写出来加注释说明。

## 五、适用范围

- ✅ **适用**：排查 Appium 启动 Android App 时的 `SecurityException` 报错
- ✅ **适用**：理解 Android 11+ 包可见性安全策略
- ❌ **不适用**：iOS（完全不同的安全模型）
- ❌ **不适用**：被测 App 是你自己写的（你自己控制 manifest，直接声明 `exported="true"`）

## 六、关联

- [[Appium 项目 - 三连环启动坑（venv-导入路径-Activity 拒绝）]]（经验）
- [[Appium - UiAutomator2Options 导入路径（5.x 在子包）]]（工具）

---

## 元信息

- **创建时间**：2026-07-28
- **来源**：appium_practice 项目首次启动排查（2026-07-28）
- **可信度**：⭐⭐（机制部分官方文档可查；具体 uid 编号因设备而异）
- **参考**：[Android 11 Package Visibility 变更](https://developer.android.com/training/package-visibility)、[exported 属性文档](https://developer.android.com/guide/topics/manifest/activity-element#exported)