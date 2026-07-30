---
title: 多 worker 写同一日志文件行交错
created: 2026-06-20
tags: [#经验, #pytest-xdist, #日志]
type: 经验
status: 完成
confidence: ⭐⭐⭐
---

# 多 worker 写同一日志文件行交错

> Python `logging.FileHandler` 不是并发安全的，并行测试时多个 worker 写同一文件导致日志行交错错乱

## 一、发生时间
2026-06-02（api-test-framework P0-4 并行化后）

## 二、触发场景
`pytest -n auto` 并行跑测试，多 worker 写同一个 `logs/test.log`。

## 三、现象
日志文件里出现**行交错**：
```
2026-06-02 18:23:43 INFO [worker-1] test_x started
2026-06-02 18:23:43 INFO [worker-2] test_y started
2026-06-02 18:23:43 INFO [worker-1]   fixture created
2026-06-02 18:23:43 INFO [worker-2]   assertion failed
2026-06-02 18:23:43 INFO [worker-1] test_x passed
2026-06-02 18:23:43 INFO [worker-2] test_y failed
```

**完全无法看**——一个测试的日志被另一个切碎。

## 四、根因
Python `logging` 模块的 `FileHandler` 不支持并发写入：
- 两个 worker 同时打开同一个文件
- `write()` 不是原子操作
- 内核会把两个进程的写操作交错

## 五、解决方案（按推荐度）

### 方案 1：**每 worker 独立日志文件**（推荐）
```python
# conftest.py
worker_id = os.environ.get("PYTEST_XDIST_WORKER", "master")
log_file = f"logs/test_{worker_id}.log"
logging.basicConfig(filename=log_file)
```

**优点**：
- 完全无并发问题
- 每个 worker 日志独立清晰
- 排查问题容易

### 方案 2：**用 concurrent-log-handler 库**
```bash
pip install concurrent-log-handler
```

```python
from concurrent_log_handler import ConcurrentRotatingFileHandler
handler = ConcurrentRotatingFileHandler("logs/test.log", "a", 1024*1024, 5)
```

**优点**：保留单一日志文件
**缺点**：依赖第三方库

### 方案 3：**串行写（牺牲性能）**
- 所有 worker 排队写日志
- 太慢，不推荐

## 六、教训

### 教训 1：**并发场景下 FileHandler 不安全**
任何共享资源的写入都要考虑并发。

### 教训 2：**pytest-xdist 的 worker 标识很重要**
`PYTEST_XDIST_WORKER` 环境变量是标记 worker 的关键。

### 教训 3：**短期能忍但要记下来**
"日志交叉问题"在 CHANGELOG 里被明确标记为"已知问题未解决"——**比忽略它好**。

## 七、当前状态（已用方案 1）

✅ 已实现 `worker_id` 后缀的日志文件名：
- `logs/test_master.log`（单 worker 时）
- `logs/test_gw0.log` / `logs/test_gw1.log`（并行时）

## 八、关联
- [[pytest-xdist 并行 - 导出文件加 worker_id 后缀]]

---

## 元信息

- **创建时间**：2026-06-20
- **来源**：api-test-framework 2026-06-02 P0-4
- **可信度**：⭐⭐⭐（已修复）