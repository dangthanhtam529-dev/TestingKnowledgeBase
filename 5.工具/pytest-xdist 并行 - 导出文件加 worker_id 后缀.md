---
title: pytest-xdist 并行 - 导出文件加 worker_id 后缀
created: 2026-06-20
tags: [#工具, #pytest-xdist, #并行]
type: 工具
status: 完成
confidence: ⭐⭐⭐
---

# pytest-xdist 并行 - 导出文件加 worker_id 后缀

> pytest-xdist 并行跑测试时，导出文件名要带 worker_id 后缀避免冲突

## 一、场景

用 `pytest -n auto` 并行跑测试，测试代码里导出文件：

```python
# ❌ 并行时所有 worker 写同一个文件名
def test_export():
    filename = f"护理项目_{datetime.now():%Y%m%d_%H%M%S}.xlsx"
    df.to_excel(filename)
    # worker-1 / worker-2 同时写 → 文件冲突 / 内容错乱
```

## 二、怎么做

```python
import os
from datetime import datetime

worker_id = os.environ.get("PYTEST_XDIST_WORKER", "master")
filename = f"护理项目_{datetime.now():%Y%m%d_%H%M%S}_{worker_id}.xlsx"
df.to_excel(filename)
```

**原理**：
- `PYTEST_XDIST_WORKER` 是 pytest-xdist 设的环境变量
- 单 worker 时是 `"master"`
- 多 worker 时是 `"gw0"`、`"gw1"`、...

## 三、生成的文件名

```
# 单 worker
护理项目_20260620_180000_master.xlsx

# 4 worker 并行
护理项目_20260620_180000_gw0.xlsx
护理项目_20260620_180000_gw1.xlsx
护理项目_20260620_180000_gw2.xlsx
护理项目_20260620_180000_gw3.xlsx
```

## 四、注意事项

### 1. **teardown 也要考虑 worker_id**
```python
# 如果测试结束要清理导出的文件
def cleanup(filename):
    worker_id = os.environ.get("PYTEST_XDIST_WORKER", "master")
    # 用同样的 worker_id 拼文件名
    ...
```

### 2. **报告里的链接也要对**
```python
# allure 附件也要带 worker_id
allure.attach(
    df.to_excel(),  # 或读文件
    name=f"export_{worker_id}",
    attachment_type=allure.attachment_type.XLSX,
)
```

### 3. **默认行为可选**
`pytest-xdist` 默认 master 也算 worker（值为 `"master"`），所以代码在单/多 worker 都能跑。

## 五、适用范围

- ✅ pytest-xdist 并行场景
- ✅ 任何导出文件 / 上传文件 / 写日志的测试代码

## 六、关联
- [[多 worker 写同一日志文件行交错]]
- [[Session fixture 失败用 SKIP 不用 assert]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework P0-4
- **可信度**：⭐⭐⭐（已修复）