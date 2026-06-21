---
title: responses 库固定版本防兼容问题
created: 2026-06-20
tags: [#工具, #依赖管理, #mock]
type: 工具
status: 完成
confidence: ⭐⭐⭐
---

# responses 库固定版本防兼容问题

> `responses` mock 库固定到 `0.25.3`，不要用浮动版本

## 一、为什么

`requirements.txt` 里 `responses>=0.25.0` 是浮动版本：
- `responses` 0.25.x 系列在 stream/cookies 行为上有 issue
- 与 `requests` 2.32+ 在某些 Python 版本下有兼容问题
- 浮动版本 = 升级时悄悄改行为 = 测试代码可能挂

## 二、推荐写法

```python
# requirements.txt
# ❌ 不要
responses>=0.25.0

# ✅ 固定
responses==0.25.3
```

## 三、什么时候升级

升级要 **显式评估**：
1. 看新版 changelog
2. 测试自己项目的 mock 代码
3. 评估新版本是否解决新场景（支付回调、硬件设备等）

**不要因为 `pip install` 失败就随意升版本**。

## 四、当前项目使用情况

api-test-framework：
- `test_login.py` 中 `test_login_mock` 是**唯一使用**
- 仅 mock 简单的 POST + json 响应
- 0.25.3 完全够用

## 五、教训

### 教训 1：**mock 库要稳定**
测试代码本身被 mock 库影响 = 双重风险（业务代码 + mock 都可能挂）

### 教训 2：**固定版本 = 可重现性**
明天 / 明年重装环境，跑出来的结果一致。

### 教训 3：**升级 mock 库的 ROI 低**
- 不会提升测试质量
- 可能引入新 bug
- 节省的版本号适配工作量 < 排查新 bug 的工作量

## 六、关联
- [[依赖版本管理 - 固定 vs 浮动]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework P2-1
- **可信度**：⭐⭐⭐（实测问题）