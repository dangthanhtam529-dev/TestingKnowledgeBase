---
title: LangChain artifact - 不进模型只给业务代码
created: 2026-07-31
tags: [#逻辑, #AI, #LangChain, #artifact, #ToolMessage, #同名异义]
type: 逻辑
status: 完成
confidence: ⭐⭐
---

# LangChain artifact - 不进模型只给业务代码

> `ToolMessage` 上有两个槽：`content` 给 LLM 看，`artifact` **绕过模型**直接给你的业务代码——这是开发工具时预设的"标准化返回结构"，不是 OpenAI Agent 文档里那种 agent 间传递的产物

## 一、为什么

### 1.1 痛点：复杂工具输出 = 双重风险

工具返回复杂数据（DataFrame、JSON、bytes、向量）时，如果**只走 `content`（文本）**：
- **token 浪费**：原始数据塞进模型 context
- **信息丢失**：必须先把结构化数据序列化成文本
- **下游难用**：业务代码想用原始数据得自己再解析

### 1.2 LangChain 的解法：双槽 `ToolMessage`

```python
tool_message = ToolMessage(
    content="给 LLM 看的文本摘要",
    tool_call_id="call_123",
    name="search_books",
    artifact={...},  # 你的业务代码直接消费
)
```

| 槽 | 内容 | 给谁 |
|---|---|---|
| `content` | 文本（通常摘要） | LLM（进 context） |
| `artifact` | 任意 Python 对象（dict / DataFrame / bytes） | **绕过模型**给业务代码 |

### 1.3 官方原话

> "Artifact of the Tool execution which is **not meant to be sent to the model**.
> Should only be specified if it is different from the message content, e.g. if only a subset of the full tool output is being passed as message content but the full output is needed in other parts of the code."

来源：[LangChain Reference - ToolMessage.artifact](https://reference.langchain.com/python/langchain-core/messages/tool/ToolMessage/artifact)

## 二、怎么做

### 2.1 标准用法：返回 `(content, artifact)` 元组

```python
from langchain.tools import tool

@tool
def query_orders(user_id: str) -> tuple[str, dict]:
    """查用户订单"""
    orders = db.query("SELECT * FROM orders WHERE user_id = ?", user_id)
    content = f"查到 {len(orders)} 条订单"  # 给 LLM
    artifact = {"user_id": user_id, "orders": orders, "count": len(orders)}  # 给业务代码
    return content, artifact
```

### 2.2 下游代码直接拿 artifact

```python
result = tool.invoke({"user_id": "u_123"})
# result.content = "查到 5 条订单"          ← 给 LLM 的
# result.artifact = {"orders": [...], ...}  ← 你的代码直接用
```

不需要再解析文本，**artifact 就是开发工具时自己定义的 schema**。

### 2.3 典型场景

| 工具 | content（给 LLM） | artifact（给业务） |
|---|---|---|
| **RAG 检索** | "找到 3 个相关段落" | `[{"doc_id", "page", "score"}, ...]` |
| **查数据库** | "5 条记录" | `[{"id", "name", ...}, ...]` |
| **图片生成** | "图已生成" | base64 bytes |
| **网页抓取** | "页面标题：xxx" | HTML 原文 |
| **代码执行** | "stdout: 42" | DataFrame |

## 三、反例（千万别这么干）

### ❌ 反例 1：artifact 里塞原始 DataFrame，让 LLM 序列化它

```python
@tool
def query_data():
    df = pd.read_sql("SELECT * FROM big_table", db)  # 100 万行
    return "查询完成", df  # artifact 是 DataFrame
# LLM 看到的是 content="查询完成"，但 artifact 根本不会进 context
# → 你的下游代码想用 df 是 OK 的，但如果你"想 LLM 看到表格内容"就 100% 失败
```

### ❌ 反例 2：把 artifact 当 OpenAI agent artifact 用

混淆两种 artifact（详见四、概念辨析）。

### ❌ 反例 3：artifact 和 content 一样

```python
@tool
def get_user(user_id: str):
    user = db.get(user_id)
    return str(user), str(user)  # ❌ 完全重复
# 浪费 token，没有利用 artifact 的设计
```

## 四、同名异义：LangChain artifact vs OpenAI Agent artifact

| 维度 | LangChain artifact | OpenAI Agent artifact |
|---|---|---|
| **出现位置** | `ToolMessage` 的字段 | Agent 输出 / 中间产物 |
| **作用域** | 单个工具调用的返回值 | Agent 间 / 步骤间的数据载体 |
| **谁生成** | 工具开发者（你自己定义 schema） | Agent 运行时自己决定产出 |
| **谁消费** | 业务代码（绕过模型） | 下游 Agent / 工具 / 模型 |
| **典型用法** | 查 DB 返回 dict | research agent 输出"客户画像"给 pricing agent |
| **是否进模型 context** | ❌ 永不进 | ✅ 可进（看编排设计） |

**最容易踩的坑**：以为两个 artifact 是同一个概念，把 OpenAI 文档的描述直接套到 LangChain 代码上。

## 五、适用范围

- ✅ **适用**：工具返回结构化/大数据对象（RAG、DB、图片、HTML、向量）
- ✅ **适用**：需要在下游业务代码里**直接消费原始数据**的场景
- ✅ **适用**：减少 token 消耗（避免把大数据塞进 content）
- ❌ **不适用**：工具返回纯文本（直接用 content 即可）
- ❌ **不适用**：下游必须靠模型理解的内容（这时只能放 content）

## 六、关联

- [[深度学习基础 - 感知机到神经网络的演化逻辑]]（同维度，AI 基础概念）
- [LangChain Messages 官方文档](https://docs.langchain.com/oss/python/langchain/messages)
- [LangChain Reference - ToolMessage.artifact](https://reference.langchain.com/python/langchain-core/messages/tool/ToolMessage/artifact)
- [LangChain Blog: Improving core tool interfaces](https://www.langchain.com/blog/improving-core-tool-interfaces-and-docs-in-langchain)

---

## 元信息

- **创建时间**：2026-07-31
- **来源**：读 LangChain 官方文档 + Tavily 验证 + 自我消化
- **可信度**：⭐⭐（文档已读，但未在实际项目中完整验证过完整链路）