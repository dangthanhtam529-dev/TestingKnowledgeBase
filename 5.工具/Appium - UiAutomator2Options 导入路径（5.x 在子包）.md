---
title: Appium 5.x UiAutomator2Options 导入路径
created: 2026-07-28
tags: [#工具, #UI测试, #Appium, #Android, #Python]
type: 工具
status: 完成
confidence: ⭐⭐⭐
---

# Appium - UiAutomator2Options 导入路径（5.x 在子包）

> 一句话总结：**Appium-Python-Client 4.x / 5.x 起，`UiAutomator2Options` 从 `appium.options` 顶层模块移到了 `appium.options.android` 子包；用老路径导入会报 `ImportError`。**

## 一、为什么

Appium-Python-Client 在 4.x 大版本做了包结构重构，把 Android / iOS 的 Options 类下沉到各自的子包。这样做的好处：

- 顶层模块更干净（不再混入具体平台的类）
- 不同平台之间不会互相污染命名空间
- 跟 Appium Server 的驱动按平台划分的结构对齐

但这次重构**没有给老路径留 deprecation 警告**——直接 `ImportError`，新手很容易卡在这一步。

## 二、怎么做

### ✅ 新写法（4.x / 5.x 推荐）

```python
from appium.options.android import UiAutomator2Options
```

完整启动示例：

```python
from appium import webdriver
from appium.options.android import UiAutomator2Options

options = UiAutomator2Options()
options.platform_name = "Android"
options.device_name = "emulator-5554"
options.app_package = "com.xunmeng.pinduoduo"
options.no_reset = True

driver = webdriver.Remote("http://localhost:4723", options=options)
```

### 📦 升级到最新版

```bash
python -m pip install -U Appium-Python-Client
```

## 三、反例（千万别这么干）

```python
# ❌ 老写法（2.x / 3.x 可用，5.x 报错）
from appium.options import UiAutomator2Options

# 报错：
# ImportError: cannot import name 'UiAutomator2Options' from 'appium.options'
```

```python
# ❌ 用通配导入碰运气
from appium.options import *   # 5.x 中也不会有 UiAutomator2Options
```

## 四、版本对应

| Client 版本 | 顶层路径 | 子包路径 | 推荐度 |
|---|---|---|---|
| **2.x / 3.x** | `appium.options.UiAutomator2Options` ✅ | ❌ | 老项目兼容 |
| **4.x / 5.x** | ❌（ImportError） | `appium.options.android.UiAutomator2Options` ✅ | 当前推荐 |
| **未来** | 可能再次重构 | 先看官方 changelog | 留意 |

> iOS 同理：`XCUITestOptions` 也在 `appium.options.ios` 子包下。

## 五、适用范围

- ✅ **适用**：任何新 Appium 项目
- ✅ **适用**：升级 Client 后老脚本报错
- ❌ **不适用**：项目锁了老版本 Client（按项目 `requirements.txt`）

## 六、关联

- [[Appium 项目 - 三连环启动坑（venv-导入路径-Activity 拒绝）]]（经验）
- [Appium-Python-Client 官方 changelog](https://github.com/appium/python-client/releases)

---

## 元信息

- **创建时间**：2026-07-28
- **来源**：appium_practice 项目首次启动排查（2026-07-28）
- **可信度**：⭐⭐⭐（实测 5.3.1）
- **关联版本**：Appium-Python-Client 5.3.1