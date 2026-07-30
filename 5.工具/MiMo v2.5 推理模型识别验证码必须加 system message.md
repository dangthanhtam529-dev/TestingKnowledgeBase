---
title: MiMo v2.5 推理模型识别验证码必须加 system message
created: 2026-06-23
tags: [#工具, #验证码, #MiMo, #Playwright, #AI]
type: 工具
status: 完成
confidence: ⭐⭐⭐
---

# MiMo v2.5 推理模型识别验证码必须加 system message

> 推理模型（reasoning model）不加 system message 约束时，会把 token 浪费在推理上，导致 content 返回空或不稳定结果

## 一、为什么

用 MiMo v2.5 识别算术验证码（如 "4-4=?"），发现：
- 不加 system message：5 次返回 5 个不同结果（"M7r"、空、"15"、"56"、"4"）
- 加了 system message：5 次全部返回 "4"，完全一致

**根因**：MiMo v2.5 是推理模型（类似 o1/o3），输出分两部分：
- `reasoning_content`：思考过程（消耗大量 token）
- `content`：最终答案

不加约束时，模型在 reasoning 上花太多 token，`content` 被截断或为空。

## 二、怎么做

```python
from openai import OpenAI

client = OpenAI(api_key=API_KEY, base_url="https://token-plan-cn.xiaomimimo.com/v1")

resp = client.chat.completions.create(
    model="mimo-v2.5",
    messages=[
        {"role": "system", "content": "你是一个验证码识别器。只输出最终答案，不要思考过程，不要解释。"},
        {"role": "user", "content": [
            {"type": "text", "text": "识别验证码。如果是算术题就计算，如果是字符就直接输出。只返回答案。"},
            {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{b64}"}},
        ]},
    ],
    max_completion_tokens=500,  # 注意：不是 max_tokens
)
```

**关键点**：
1. **必须加 system message** 限制输出格式
2. **用 `max_completion_tokens`** 不是 `max_tokens`（MiMo API 要求）
3. system message 要明确说"不要思考过程"

## 三、反例（千万别这么干）

```python
# ❌ 不加 system message
resp = client.chat.completions.create(
    model="mimo-v2.5",
    messages=[{"role": "user", "content": [图片 + prompt]}],
    max_tokens=500,  # 参数名也错了
)
# 结果：content="" 或 "M7r" 等乱码
```

## 四、适用范围

- ✅ MiMo v2.5 等推理模型的图片识别场景
- ✅ 需要简短精确输出的场景（验证码、分类、提取）
- ❌ 需要详细分析的场景（不要限制推理）

## 五、关联

- [[Playwright 处理 el-upload 图片上传用 set_input_files]]

---

## 元信息

- **创建时间**：2026-06-23
- **来源**：ui-test-framework 验证码识别调试
- **可信度**：⭐⭐⭐（多次对比验证）
