---
title: Playwright 内置等待是元素级的不是业务级的
created: 2026-06-23
tags: [#经验, #Playwright, #等待机制, #SPA]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# Playwright 内置等待是元素级的，不是业务级的

> Playwright 自动等待只保证"元素可见可点击"，不保证"业务流程完成"或"页面真正渲染"

## 一、为什么

Playwright 文档强调"不需要手动等待"，很多测试代码因此完全不加任何等待。
但在 SPA（Vue/React）项目中，会出现以下问题：

**现象**：URL 已经跳转到 `/index`，但页面一片空白，`.user-avatar` 找不到。

**原因**：
- Playwright 的 `page.goto()` 等的是**网络加载完成**（domcontentloaded/load/networkidle）
- Vue SPA 的 `<div id="app">` 是一个空壳，JS 挂载后才渲染内容
- `domcontentloaded` 触发时，Vue 还没开始挂载组件
- Playwright 认为"页面加载完了"，但实际内容还是空白

**Playwright 自动等待能解决的**：
- ✅ 等元素出现在 DOM
- ✅ 等元素可见
- ✅ 等元素可点击（不是 disabled）
- ✅ 等元素稳定（没有动画）

**Playwright 自动等待解决不了的**：
- ❌ 等 SPA 框架完成渲染（Vue/React 挂载）
- ❌ 等 API 响应回来后页面更新
- ❌ 等 WebSocket 连接建立
- ❌ 等懒加载组件加载完成
- ❌ 等路由守卫放行后内容渲染

## 二、怎么做

### 原则：区分"元素等待"和"业务等待"

```python
# 元素等待：Playwright 自动处理，不用管
page.locator("button").click()  # 自动等 button 可见可点击

# 业务等待：必须手动处理
page.goto("/index", wait_until="domcontentloaded")
page.wait_for_selector(".user-avatar", timeout=15000)  # 等 SPA 渲染完成
```

### 常见场景的等待策略

**场景 1：SPA 跳转后等内容渲染**
```python
page.goto("/index", wait_until="domcontentloaded")
# ❌ 不够：domcontentloaded 不等于 Vue 渲染完成
page.locator(".user-avatar").click()

# ✅ 正确：显式等关键元素出现
page.wait_for_selector(".user-avatar", timeout=15000)
page.locator(".user-avatar").click()
```

**场景 2：表单提交后等结果**
```python
page.locator("button:has-text('确定')").click()
# ❌ 不够：点击成功不等于后端处理完成
assert page.locator(".el-message--success").is_visible()

# ✅ 正确：等弹窗关闭或成功提示出现
page.locator(".el-dialog").wait_for(state="hidden", timeout=10000)
```

**场景 3：文件上传后等结果**
```python
page.locator(".el-upload__input").set_input_files("image.png")
# ❌ 不够：文件设置不等于上传完成
page.locator("button:has-text('提交')").click()

# ✅ 正确：等上传列表出现
page.locator(".el-upload-list__item").last.wait_for(state="visible", timeout=15000)
```

**场景 4：侧边栏菜单等待**
```python
# ❌ 不够：页面加载不等于菜单渲染
page.locator(".el-menu-item:has-text('护理项目')").click()

# ✅ 正确：等菜单容器出现，再展开子菜单
page.locator(".el-menu").first.wait_for(state="visible", timeout=15000)
# 展开父菜单后再点子菜单
```

## 三、反例（千万别这么干）

```python
# ❌ 完全不加等待（SPA 场景会翻车）
page.goto("/index")
page.locator(".user-avatar").click()  # 可能找到的是旧页面的残留元素

# ❌ 到处加 time.sleep（过时做法，且浪费时间）
page.goto("/index")
time.sleep(3)  # 不管页面实际状态，固定等 3 秒
page.locator(".user-avatar").click()

# ❌ 用 networkidle 等 SPA（会超时）
page.goto("/index", wait_until="networkidle")  # WebSocket 永远不会 idle
```

## 四、适用范围

- ✅ Vue / React / Angular 等 SPA 项目
- ✅ 有 WebSocket / 长轮询的页面
- ✅ 有懒加载 / 动态渲染的页面
- ❌ 纯服务端渲染（SSR）页面（domcontentloaded 就够了）
- ❌ 静态 HTML 页面（不需要额外等待）

## 五、等待优先级

| 优先级 | 方式 | 场景 |
|--------|------|------|
| 1 | 不加等待 | 元素操作（click/fill），Playwright 自动处理 |
| 2 | `wait_for_selector` | SPA 渲染、动态内容出现 |
| 3 | `wait_for_url` | 页面跳转完成 |
| 4 | `wait_for_load_state` | 整体页面状态（domcontentloaded） |
| 5 | `wait_for_timeout` | 兜底方案，能不用就不用 |

## 六、关联

- [[Vue 3 RuoYi 移除了 .user-name 用 .user-avatar 判断登录]]
- [[Playwright 处理 el-upload 图片上传用 set_input_files]]

---

## 元信息

- **创建时间**：2026-06-23
- **来源**：ui-test-framework SPA 渲染时序问题调试
- **可信度**：⭐⭐⭐（多次踩坑验证）
