---
title: FastAPI 路由冲突调试技巧
created: 2026-06-20
tags: [#工具, #FastAPI, #调试]
type: 工具
status: 完成
confidence: ⭐⭐⭐
---

# FastAPI 路由冲突调试技巧

> FastAPI 路由匹配按注册顺序。调试时打印路由列表可快速定位问题

## 一、调试脚本

```python
# debug_routes.py
from app.main import app  # 你的 FastAPI app

for route in app.routes:
    methods = getattr(route, "methods", None) or "?"
    path = route.path
    print(f"{methods}  {path}")
```

**输出示例**：
```
{'GET'}  /api/v1/projects/
{'GET'}  /api/v1/projects/{project_id}
{'GET'}  /api/v1/defects/enums
{'GET'}  /api/v1/defects/{defect_id}
```

## 二、判断冲突

**问题模式**：
```python
# ❌ 参数化路由在前
router.include_router(crud.router)     # /defects/{defect_id}
router.include_router(stats.router)    # /defects/enums
```

请求 `GET /defects/enums`：
1. 遍历到第一个匹配的 `/defects/{defect_id}`
2. `defect_id = "enums"`（贪婪匹配）
3. 路由命中但参数错

**修复**：
```python
# ✅ 具体路由在前
router.include_router(stats.router)    # /defects/enums
router.include_router(crud.router)     # /defects/{defect_id}
```

## 三、快速验证修复

```bash
# 用 curl 测试
curl -X GET http://localhost:8000/api/v1/defects/enums

# 应该看到正常的枚举响应
# {"code": 200, "data": {"status": [...], "severity": [...]}}
```

如果看到"defect not found"或 SQL 错误，就是路由顺序反了。

## 四、其他调试技巧

### 1. 启动时打印路由

```python
@app.on_event("startup")
async def print_routes():
    for route in app.routes:
        print(f"  {route.methods}  {route.path}")
```

### 2. OpenAPI schema 看路由

```bash
# 启动后访问
curl http://localhost:8000/openapi.json | python -m json.tool
```

### 3. 测试用例断言路由

```python
def test_routes_registered():
    paths = [r.path for r in app.routes]
    assert "/api/v1/defects/enums" in paths
    assert "/api/v1/defects/{defect_id}" in paths
```

## 五、适用范围

- ✅ FastAPI 项目
- ✅ 路由匹配异常时
- ✅ 调试 404 错误

## 六、关联
- [[FastAPI 路由按注册顺序匹配]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：fastapi 项目（2026-04-10 API 联调）
- **可信度**：⭐⭐⭐（已验证）