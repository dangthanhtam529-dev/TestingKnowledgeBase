---
title: MySQL 窗口函数 - PARTITION BY 别加 ORDER BY 才能算整组占比
created: 2026-07-22
tags: [#工具, #SQL, #MySQL, #窗口函数, #PARTITION BY]
type: 工具
status: 完成
difficulty: 中级
confidence: ⭐⭐⭐
---

# MySQL 窗口函数 - PARTITION BY 别加 ORDER BY 才能算整组占比

> 一句话总结：**`SUM(...) OVER (PARTITION BY col ORDER BY x)` 会把聚合函数变成"组内按 x 排序后逐行累加"，而不是"整组一次性算"——你要算"每行占整组百分比"就千万别带 ORDER BY。**

## 一、为什么

业务里经常要算"每个用户消费占他总消费的占比"、"每个商品占类目总销售额的比重"这种**组内占比**。最直觉的写法是窗口函数套个 `total / SUM(total)`。

但很多人会顺手写：

```sql
SELECT user_id, total_price,
    total_price * 100 / SUM(total_price) OVER (PARTITION BY user_id ORDER BY total_price) AS rate
FROM orders;
```

然后发现：**每个分组的第一条永远是 100%**，越往下越低，看起来像"占比在递减"。这就诡异了。

真实原因就是 `ORDER BY total_price` 把 `SUM()` 拐成了**累计求和**——窗口函数的标志性陷阱之一。

## 二、怎么做

### ✅ 正确写法（整组一次性算，每行一个"对整组的占比"）

```sql
SELECT user_id, total_price,
    total_price * 100 / SUM(total_price) OVER (PARTITION BY user_id) AS rate
FROM orders;
```

特点：同一个 `user_id` 下，每一行的 `rate` 都"对相同的分母比"。**同组相加 = 100%**。

### ✅ 想要累计求和（每行展示到当前行为止的累计值）

这种场景是合法的，只是要明白**含义不同**：

```sql
-- 每行展示"到当前行为止的累计金额"
SELECT user_id, total_price,
    SUM(total_price) OVER (PARTITION BY user_id ORDER BY total_price) AS running_total
FROM orders;
```

特点：同一组最后一行 = 整组总和，**每行相加 ≠ 100%**，而是逐行递增到 100%。

### ✅ 既想要"按 total_price 排序后整组的总和"又想"展示累计"

明确写 `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`，意图最清晰：

```sql
SELECT user_id, total_price,
    SUM(total_price) OVER (
        PARTITION BY user_id
        ORDER BY total_price
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM orders;
```

## 三、反例（千万别这么干）

### ❌ 反例 1：以为 `OVER (PARTITION BY ...)` 必须带 `ORDER BY`

```sql
-- ❌ 错把"占比"和"累计"混淆
SELECT user_id, total_price,
    total_price * 100 / SUM(total_price) OVER (PARTITION BY user_id ORDER BY total_price) AS rate
FROM orders;
```

查询结果长这样（每组第一行永远 100%）：

```
+--------+-------------+-----------+
| user_id| total_price | rate      |
+--------+-------------+-----------+
| 1      | 1899        | 100.000000|  ← 第一行：自己 / 自己 = 100%
| 1      | 4799        | 71.648253 |  ← 第二行：自己 / (1899+4799)
| 1      | 8999        | 57.329426 |
| 1      | 14999       | 48.863044 |
+--------+-------------+-----------+
```

> 上表的 `rate` 不是"占比"，而是"自己占总累计的比例"——同一个组内的 `rate` 加起来**不等于 100%**。

### ❌ 反例 2：用窗口函数算"整组占比"，却用 `GROUP BY`

```sql
-- GROUP BY 会把多行压成一行，"每行占整组"根本算不出来
SELECT user_id, SUM(total_price) AS total
FROM orders
GROUP BY user_id;
```

这一查只能拿到每个用户的**总消费**，但拿不到"每笔订单占总消费的多少"。所以必须用窗口函数（保留原行）。

> 💡 **坑在哪？** 窗口函数不带 `ORDER BY` 时，`SUM/AVG/MAX/MIN/COUNT` 全是"整组聚合"；**带 ORDER BY** 时会变成"组内按顺序逐行滚动"。一句话带不带决定了语义。

### 🧪 自检方法

任何"占比"查询，**先跑一次"同组 rate 加起来 = 100% 不等于"**：

```sql
SELECT user_id, SUM(rate)
FROM (
    SELECT user_id,
        total_price * 100 / SUM(total_price) OVER (PARTITION BY user_id ORDER BY total_price) AS rate
    FROM orders
) t
GROUP BY user_id;
```

- 如果返回的是 **100%**（每个 user_id 都对）→ 写法正确
- 如果返回的是 **大于 100% 的数字**（且越靠后越大）→ 你带 ORDER BY 了，整组被"滚"了

## 四、适用范围

- ✅ **适用**：
  - "每行占整组百分比"（订单占比 / 用户消费占比 / 商品类目占比 / 流量渠道占比）
  - "每行占整组其它列的对比"（每行销售额 / 整组销售额 = X%）
  - 任何"保持原行数 + 拿全组聚合值"的场景

- ❌ **不适用**：
  - 想算"逐行累计"（到当前行为止已发生多少）—— 这是**带 ORDER BY** 的合法场景，含义不是占比而是"过去累计"
  - 求"整组共用一个值"且每行都展示（`SUM(...) OVER (PARTITION BY col)` **不带 ORDER BY** 是对的）
  - 没有 `PARTITION BY` 也不要 ORDER BY（`OVER ()` = 整张表聚合）—— 整表只剩一行，比例无意义

> 💡 关键判断：**先问自己"我要的是'每行对一个固定分母比'还是'每行对到当前为止的所有行比'"**。前者去 ORDER BY，后者留 ORDER BY。

## 五、关联

- [[README]] 5.工具下"SQL / MySQL"分类
- MySQL 8.0 官方：[Window Functions](https://dev.mysql.com/doc/refman/8.0/en/window-functions.html)
- 教程库：`D:\Software\Obsidian\SoftwareTest\Testing\SQL教程\chapters\06-advanced-query.md` §6.5.5

---

## 元信息

- **创建时间**：2026-07-22
- **最后更新**：2026-07-22
- **来源**：自我反思（亲手 SQL 实测验证）
- **可信度**：⭐⭐⭐（亲手跑过反例 + 正确写法对照）
