---
title: requests 默认连接池够用原则
created: 2026-06-20
tags: [#工具, #requests, #性能]
type: 工具
status: 完成
confidence: ⭐⭐⭐
---

# requests 默认连接池够用原则

> 90% 的接口测试不需要自定义连接池。理解何时才需要

## 一、为什么

`requests.Session()` 默认配置：
- `pool_connections = 10`（连接池数）
- `pool_maxsize = 10`（每池最大连接数）
- **总共 10 × 10 = 100 个连接**

很多开发者担心"并发不够"就急着自定义。但实际上：
- **单 worker + 几十条用例** → 完全够用
- **几百条用例 + 顺序执行** → 依然够用
- **真出问题**（连接等待超时）→ 再考虑

## 二、什么时候需要自定义

| 场景 | 是否需要 |
|---|---|
| 单 worker + 几十/几百条用例 | ❌ 不需要 |
| pytest-xdist 并行（4 worker）| ⚠️ 看情况 |
| 压测（>100 并发）| ✅ 需要 |
| 频繁创建新 Session | ⚠️ 看情况 |

## 三、判断"够不够"的方法

```python
import time
import requests

start = time.time()
session = requests.Session()

# 跑 N 个请求
for i in range(100):
    session.get("http://example.com/api")

elapsed = time.time() - start
print(f"100 个请求耗时: {elapsed:.2f}s")
# < 5s = 完全够
# 5-30s = 还行
# > 30s = 考虑优化
```

## 四、自定义连接池的方法（仅在需要时）

```python
from requests.adapters import HTTPAdapter

session = requests.Session()
adapter = HTTPAdapter(
    pool_connections=20,  # 池数
    pool_maxsize=20,      # 每池大小
)
session.mount("http://", adapter)
session.mount("https://", adapter)
```

**推荐值**：
- 中等并发：20 × 20 = 400
- 高并发：50 × 50 = 2500

## 五、教训

### 教训 1：**不要预先优化**
"理论上的瓶颈" ≠ "实际的瓶颈"。先跑再说。

### 教训 2：**自定义配置 = 维护成本**
配置后要：
- 文档化
- 监控连接池使用率
- 定期评估是否调整

### 教训 3：**问题驱动 vs 假设驱动**
- ❌ "听说 requests 默认池不够" → 改
- ✅ "我跑了 100 个请求耗时 60s" → 改

## 六、关联
- [[pytest-xdist 并行 - 导出文件加 worker_id 后缀]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework P2-2（评估后无改动）
- **可信度**：⭐⭐⭐（实测评估）