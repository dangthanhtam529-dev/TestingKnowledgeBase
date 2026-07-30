---
title: 真实事故 - Git 历史泄露 Apifox Token
created: 2026-06-20
tags: [#经验, #安全, #事故]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# 真实事故 - Git 历史泄露 Apifox Token

> `.env` 没加 `.gitignore` 就提交，敏感 token 永久留在 Git 历史里——撤销 token 是唯一可靠修复

## 一、发生时间
2026-02-25（fastapi 项目）

## 二、触发场景
代码审查时发现 `.env` 文件里有真实的 Apifox Token，且仓库是公开的（虽然是私有项目但同步过 GitHub）。

## 三、现象
- 任何人都能用这个 Token 调 Apifox API
- 可能用于下载所有 API 文档（如果项目设了权限）
- 可能用于访问项目相关数据

## 四、根因

1. 项目开始时**没把 .env 加 .gitignore**
2. 调试时 `git add .` 把 .env 提交
3. 后来加了 .gitignore，但**历史里仍有**
4. 没人发现，直到代码审查

## 五、修复

```bash
# 1. 立刻撤销泄露的 Token（在 Apifox 后台）
# 2. 生成新 Token
# 3. 更新 .env
# 4. 清理 Git 历史
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all
# 5. 强制推送
git push origin --force --all
```

## 六、教训

### 教训 1：**Token 一旦提交就视为已泄露**
Git 历史删不干净（其他人可能 fork 了）。**必须撤销 + 重新生成**。

### 教训 2：**`.gitignore` 应该在项目第一天就完整**
包括但不限于：
- `.env` / `.env.local`
- `*.log`
- `logs/`
- 数据库备份
- API 响应 dump

### 教训 3：**日志文件也是泄露源**
- 日志里如果 print token
- 日志文件本身要 .gitignore
- 日志被截图分享时容易泄露

### 教训 4：**代码审查应该独立于功能审查**
本次是 fastapi 项目的安全审查（独立于功能审查）才捕获到。

## 七、预防 checklist

新项目第一天：
- [ ] `.gitignore` 完整（特别是 `.env` / `*.log`）
- [ ] `.env.example` 放仓库（不含真实值）
- [ ] README 写明"需要复制 .env.example → .env 并填值"
- [ ] CI 加 step：检查 git 历史是否含敏感字符串

## 八、关联
- [[配置文件含敏感信息必须加 .gitignore]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：fastapi 项目 SECURITY_FIX.md
- **可信度**：⭐⭐⭐（亲身经历）