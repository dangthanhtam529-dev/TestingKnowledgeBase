---
title: SPA 路由切换 URL 变了但页面没重载的处理
created: 2026-06-24
tags: [#经验, #Playwright, #SPA, #Vue, #路由]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# SPA 路由切换：URL 变了但页面没重载

> Vue/React SPA 中，点击菜单/跳转路由时 URL 变了，但 `<body>` 没有重载，`domcontentloaded` 不会触发，必须用 `wait_for_selector` 等目标内容出现

## 一、为什么

Playwright 的等待机制基于浏览器原生事件：
- `domcontentloaded`：HTML 解析完成
- `load`：所有资源加载完成
- `networkidle`：网络空闲

但 Vue Router 做客户端路由切换时，这些事件都**不会触发**——因为没有真正的页面导航，只是 JS 动态替换组件。

**后果**：URL 已经变了，但页面内容还是旧的（或者空白），直接操作元素会找不到。

## 二、怎么做

### 场景 1：菜单导航（URL 变 + 无重载）

```python
# ❌ 不够：URL 变了但 Vue 组件还没渲染
page.click("text=护理计划")
page.locator(".el-table").click()  # 可能找到旧页面的残留元素

# ✅ 正确：等目标内容出现
page.click("text=护理计划")
page.wait_for_selector(".el-table", timeout=10000)  # 等新页面的表格渲染
```

### 场景 2：storage_state 恢复后的 SPA 渲染

```python
# ❌ 不够：domcontentloaded 只保证 HTML 壳子
page.goto("/index", wait_until="domcontentloaded")
page.locator(".user-avatar").click()  # Vue 还没挂载

# ✅ 正确：额外等关键元素
page.goto("/index", wait_until="domcontentloaded")
page.wait_for_selector(".avatar-wrapper", timeout=20000)  # 等 Vue 挂载
page.wait_for_selector(".el-menu", timeout=20000)  # 等菜单渲染
```

### 场景 3：表单提交成功后跳转

```python
# ✅ URL 变了 + 等目标内容
page.locator("button:has-text('确定')").click()
page.wait_for_url(lambda url: "/login" not in url, timeout=15000)  # 等 URL 变化
page.wait_for_selector(".el-table", timeout=10000)  # 等新页面内容
```

### 场景 4：表单提交失败（URL 不变）

```python
# ✅ 等错误提示或弹窗状态
page.locator("button:has-text('确定')").click()
try:
    page.locator(".el-dialog").wait_for(state="hidden", timeout=8000)  # 成功：弹窗关闭
except Exception:
    # 失败：弹窗不关闭，检查错误提示
    error = page.locator(".el-message--error")
    if error.count() > 0:
        print(f"后端报错: {error.first.inner_text()}")
```

## 三、反例（千万别这么干）

```python
# ❌ 用 time.sleep 等固定时间（不管页面实际状态）
page.click("text=护理计划")
time.sleep(3)  # 可能 3 秒不够，也可能浪费 2 秒

# ❌ 只检查 URL 不检查内容
page.click("text=护理计划")
assert "/nursingPlan" in page.url  # URL 对了但内容可能是空白

# ❌ 用 networkidle 等 SPA（会超时）
page.goto("/index", wait_until="networkidle")  # WebSocket 永远不会 idle
```

## 四、判断公式

| URL 变化 | 页面重载 | 等待策略 |
|----------|---------|---------|
| ✅ 变 | ✅ 重载 | `wait_until="domcontentloaded"` 就够 |
| ✅ 变 | ❌ 不重载 | `domcontentloaded` + `wait_for_selector` |
| ❌ 不变 | ❌ 不重载 | 只用 `wait_for_selector` |

**核心原则：不管 URL 变不变，永远用 `wait_for_selector` 等目标元素出现，这是最可靠的。**

## 五、适用范围

- ✅ Vue Router / React Router 客户端路由
- ✅ Element Plus / Ant Design 等 SPA UI 框架
- ✅ 任何前端渲染、后端不重载的场景
- ❌ 传统服务端渲染（SSR）页面（domcontentloaded 就够了）

## 六、关联

- [[Playwright 内置等待是元素级的不是业务级的]]
- [[storage_state 复用机制必须有测试触发才会生成]]

---

## 元信息

- **创建时间**：2026-06-24
- **来源**：ui-test-framework SPA 菜单导航 + storage_state 渲染调试
- **可信度**：⭐⭐⭐（多次踩坑验证）
