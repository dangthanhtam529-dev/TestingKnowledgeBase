---
title: FastAPI 路由按注册顺序匹配
created: 2026-06-20
tags: [#逻辑, #FastAPI, #路由]
type: 逻辑
status: 完成
confidence: ⭐⭐⭐
---

# FastAPI 路由按注册顺序匹配

> FastAPI 路由匹配是"先注册先匹配"，参数化路径 `/{id}` 必须放最后

## 一、为什么

FastAPI 内部用有序列表存储路由，按顺序遍历匹配：
```python
# 路由注册
router.include_router(stats.router)    # /defects/enums
router.include_router(crud.router)     # /defects/{defect_id}
```

如果先注册 `crud.router`：
- `/defects/enums` 请求会先匹配到 `/{defect_id}`（因为 params 占位符贪婪匹配）
- `enums` 被当成 defect_id，传到 crud 函数里
- 后续数据库查询报错或返回奇怪结果

## 二、原理示意

```
请求: GET /defects/enums

路由列表（按注册顺序）:
[0] /defects/{defect_id}   ← ❌ 先匹配！defect_id="enums"
[1] /defects/enums         ← 永远不会到这里

路由列表（正确顺序）:
[0] /defects/enums         ← ✅ 先匹配！
[1] /defects/{defect_id}   ← 兜底
```

## 三、怎么做

```python
# backend/app/api/routes/defects/__init__.py

# ✅ 正确：先注册具体路径，再注册参数化路径
router.include_router(stats.router)    # 包含 /enums, /stats
router.include_router(crud.router)     # 包含 /{defect_id}
```

**经验法则**：
- 路由列表按"具体 → 通用"排列
- 所有非参数化路径必须在参数化路径之前
- 使用 `include_router` 时检查顺序

## 四、反例

```python
# ❌ 反了
router.include_router(crud.router)     # /{defect_id}
router.include_router(stats.router)    # /enums ← 永远匹配不到
```

## 五、检测方法

```python
# 调试时打印路由顺序
for route in router.routes:
    print(route.path, getattr(route, "methods", "?"))
```

## 六、关联

- [[FastAPI - 路由冲突调试]]
- [[接口测试 - 不能用 rows[-1] 或 rows[0] 拿 ID]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：fastapi 项目 API_INTEGRATION_REPORT.md（2026-04-10）
- **可信度**：⭐⭐⭐（真实 bug，已修复）