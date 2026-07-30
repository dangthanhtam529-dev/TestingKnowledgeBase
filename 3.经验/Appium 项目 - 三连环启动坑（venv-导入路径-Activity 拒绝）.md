---
title: Appium 三连环启动坑
created: 2026-07-28
tags: [#经验, #UI测试, #Appium, #Android, #踩坑]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# Appium 项目 - 三连环启动坑（venv/导入路径/Activity 拒绝）

> 一句话总结：**Appium 5.x 起 `UiAutomator2Options` 在 `appium.options.android` 子包；最稳的姿势是只写 `app_package` 不写 `app_activity`，让 Appium 用 LAUNCHER intent 找入口 Activity。**

## 一、发生时间

2026-07-28

## 二、触发场景

在新电脑（Windows + Python 3.12 + Appium Server 3.1.2 + uiautomator2 驱动 6.7.0）上第一次跑一个最简单的 Appium 脚本（启动拼多多，打印 Activity，退出）：

```python
from appium import webdriver
from appium.options import UiAutomator2Options   # ← 这里就埋了第一个雷
# ...
options.app_activity = "com.xunmeng.pinduoduo.ui.activity.HomeActivity"   # ← 第二个雷
```

## 三、现象（按出现顺序）

### 现象 1：解释器错位

```
ModuleNotFoundError: No module named 'appium'
```

但 `pip install` 显示已经装好了。

### 现象 2：导入失败

```
ImportError: cannot import name 'UiAutomator2Options' from 'appium.options'
```

升级 `Appium-Python-Client` 后类找不到。

### 现象 3：被 Android 拒绝

```
java.lang.SecurityException: ... not exported from uid 10043
Intent { ... cmp=com.xunmeng.pinduoduo/.ui.activity.HomeActivity }
```

Appium 连上了、App 也拉起来了，但启动时 Android 系统拒绝，进程崩溃。

## 四、根因

### 根因 1：pip 装到了别的 Python 解释器

Windows 上多 Python 共存很常见（系统 Python / 用户 Python / venv Python）。`pip` 没指定 `-m` 时，可能装到了环境变量里排在前面的那个解释器，而不是脚本实际用的那个。

### 根因 2：Appium-Python-Client 5.x 重构了包结构

旧版（2.x / 3.x）：

```python
from appium.options import UiAutomator2Options   # ✅ 老版本可以
```

新版（5.x）类移到了子包：

```python
from appium.options.android import UiAutomator2Options   # ✅ 5.x
```

`appium.options` 顶层模块还在，但里面没有 `UiAutomator2Options` 了。

### 根因 3：硬写的 Activity 名不是 LAUNCHER Activity

`com.xunmeng.pinduoduo.ui.activity.HomeActivity` 是某个内部页面 Activity，不是 launcher Activity。Android 11+ 安全策略：未在 manifest 声明 `exported="true"` 的 Activity 不允许外部进程（这里就是 Appium 注入的 UiAutomator2 server）启动。

## 五、修复

### 修复 1：venv + `python -m pip`

```bash
cd G:\appium_practice
C:/Users/DELL/AppData/Local/Programs/Python/Python312/python.exe -m venv venv
source venv/Scripts/activate          # Git Bash
python -m pip install -U Appium-Python-Client
```

> 关键：用 `python -m pip` 而不是直接 `pip`，保证装到当前解释器。

### 修复 2：改导入路径

```python
# ❌ 旧
from appium.options import UiAutomator2Options

# ✅ 新（5.x）
from appium.options.android import UiAutomator2Options
```

### 修复 3：不写 app_activity，让 Appium 自己找

```python
from appium import webdriver
from appium.options.android import UiAutomator2Options   # 5.x 路径

options = UiAutomator2Options()
options.platform_name = "Android"
options.device_name = "emulator-5554"
options.app_package = "com.xunmeng.pinduoduo"   # 只传包名
# ⚠️ 不写 app_activity —— Appium 会自动用 LAUNCHER intent 找入口 Activity
options.no_reset = True

driver = webdriver.Remote("http://localhost:4723", options=options)
print(driver.current_activity)   # 验证启动成功
driver.quit()
```

> Appium Server 内部会跑 `cmd package resolve-activity --brief ... LAUNCHER` 找真正的入口 Activity，**从根上避开 `not exported` 问题**。

如果非要自己确认启动 Activity：

```bash
adb shell cmd package resolve-activity --brief \
  -c android.intent.category.LAUNCHER \
  -a android.intent.action.MAIN \
  <包名>
```

输出第一行（形如 `com.xxx/.yyy.MainActivity`）就是真的入口。

## 六、教训

> **Appium 5.x + Android 11+ 的稳定启动姿势：venv 隔离环境 → `python -m pip` 装包 → `appium.options.android` 子包导入 → 只写 `app_package`，让 Appium 自己找 Activity。**  
> 任意一环错都会失败，但每个错都长得不一样，需要按顺序排查。

### 引申规则

- **Android UI 自动化项目必须用 venv**——pip + 多 Python 解释器是 Windows 必踩坑
- **升第三方库后，先看官方 changelog**——`UiAutomator2Options` 这种重构式变更不会主动通知
- **凡是 `exported` 错误，第一反应是不硬写 Activity**，让框架自动解析
- **Appium Server 2.x+ 必须配 Appium-Python-Client 3.x+**——版本要对齐

## 七、适用范围

- ✅ **适用**：新搭 Appium 测试项目、升级 Client 后导入报错、Android 11+ 设备的 App 启动测试
- ✅ **适用**：所有 Android 自动化场景（不光是拼多多）
- ❌ **不适用**：iOS（走 `XCUITestOptions`，完全不同的导入路径）
- ❌ **不适用**：硬启动某个非 LAUNCHER 的特定 Activity（必须手动传 `app_activity`，并确认 manifest 里有 `exported="true"`）

## 八、关联

- [[Appium 5.x - UiAutomator2Options 在 appium.options.android 子包]]（工具维度，待补）
- [[Android 11+ Activity exported 安全策略]]（逻辑维度，待补）
- [[venv 必用 - Windows 多 Python 解释器场景]]（规则维度，待补）

---

## 元信息

- **创建时间**：2026-07-28
- **来源**：appium_practice 项目初次启动失败排查
- **可信度**：⭐⭐⭐（已验证，整套跑通）
- **关联版本**：Appium Server 3.1.2 / Appium-Python-Client 5.3.1 / uiautomator2 6.7.0 / Python 3.12 / Android 模拟器 emulator-5554