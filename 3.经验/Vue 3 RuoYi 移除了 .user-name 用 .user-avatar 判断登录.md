---
title: Vue 3 RuoYi 移除了 .user-name 用 .user-avatar 判断登录
created: 2026-06-23
tags: [#经验, #Vue3, #RuoYi, #Playwright]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# Vue 3 RuoYi 移除了 .user-name，用 .user-avatar 判断登录状态

> Vue 2 版 RuoYi 导航栏有 `.user-name` 文字，Vue 3 版本移除了，只有头像图片

## 一、为什么

用 Playwright 做 UI 自动化，`is_logged_in()` 检查 `.user-name` 元素是否存在。
- Vue 2：`.user-name` 显示用户名文字 ✅
- Vue 3：`.user-name` 不存在，只有 `.user-avatar` 图片 ❌

导致所有依赖登录状态判断的测试都失败，但截图显示页面已正常加载。

## 二、怎么做

```python
# ❌ Vue 2 写法
def is_logged_in(self):
    return self.page.locator(".user-name").is_visible()

# ✅ Vue 3 写法
def is_logged_in(self):
    return self.page.locator(".user-avatar").is_visible()
```

**导航栏结构对比**：

| 版本 | 结构 |
|------|------|
| Vue 2 | `<span class="user-name">{{ name }}</span>` |
| Vue 3 | `<img :src="userStore.avatar" class="user-avatar" />` |

## 三、反例（千万别这么干）

```python
# ❌ 用 .user-name 判断（Vue 3 不存在）
assert page.locator(".user-name").is_visible()

# ❌ 用 URL 判断不够可靠（SPA 可能延迟渲染）
assert "/login" not in page.url
```

## 四、适用范围

- ✅ Vue 3 + Element Plus 的 RuoYi 项目
- ✅ 任何 SPA 前端的登录状态判断
- ❌ Vue 2 版 RuoYi（继续用 `.user-name`）

## 五、关联

- [[storage_state 复用机制必须有测试触发才会生成]]

---

## 元信息

- **创建时间**：2026-06-23
- **来源**：ui-test-framework 登录状态判断调试
- **可信度**：⭐⭐⭐（前端源码确认）
