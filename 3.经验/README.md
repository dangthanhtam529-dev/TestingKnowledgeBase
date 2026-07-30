---
title: 3.经验（Experience）
created: 2026-06-20
tags: [#索引, #经验]
type: 思维
status: 完成
---

# 3.经验（Experience）

> **踩坑教训 / 最佳实践** —— 有"前 → 后"对比

## 📑 笔记列表

### 🔥 真实事故

- [[真实事故 - 用 rows[-1] 误删生产数据]] ⭐
- [[真实事故 - 后端表 DDL 漏了]]
- [[真实事故 - Git 历史泄露 Apifox Token]]
- [[字段长度不一致 - bed_number 255 vs elder 20]]

### 🟡 工具 / 框架 bug

- [[assert_json_has 用 None 判断存在性的 bug]]
- [[login 和 test-login 不能混用]]
- [[多 worker 写同一日志文件行交错]]
- [[Appium 项目 - 三连环启动坑（venv-导入路径-Activity 拒绝）]]

### 🟢 UI / Playwright 等待机制

- [[Vue 3 RuoYi 移除了 .user-name 用 .user-avatar 判断登录]]
- [[storage_state 复用机制必须有测试触发才会生成]]
- [[Playwright 内置等待是元素级的不是业务级的]]
- [[SPA 路由切换 URL 变了但页面没重载的处理]]
- [[Playwright 处理 el-upload 图片上传用 set_input_files]]

### 🟠 待评估

- [[5xx 静默重试可能掩盖 bug]]

## 💡 何时来这里

- 遇到 bug 怀疑是踩过的坑
- 调试超过 30 分钟还没解决
- 想要"以前见过这个"

## 📐 笔记结构

每条经验笔记应包含：
- 发生时间（YYYY-MM-DD）
- 触发场景（在哪里遇到）
- 现象（出了什么问题）
- 根因（为什么）
- 修复（怎么解决）
- 教训（以后怎么避免）