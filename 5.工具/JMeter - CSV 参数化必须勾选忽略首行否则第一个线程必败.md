---
title: JMeter - CSV 参数化必须勾选忽略首行否则第一个线程必败
created: 2026-07-10
tags: [#工具, #JMeter, #性能测试, #参数化, #CSV, #DataSet]
type: 工具
status: 完成
confidence: ⭐⭐⭐
---

# JMeter - CSV 参数化必须勾选忽略首行否则第一个线程必败

> CSV 第一行是列名（表头）时，必须勾"忽略首行"；否则多线程下**第一个线程必败、后续的都能跑通**——最阴险的间歇性失败

## 一、为什么

### 症状（看起来像玄学）

- 跑线程组（Thread Group）：10 个线程
- 看 View Results Tree：
  - ❌ **线程 1（第一个）：红字 FAIL**
  - ✅ 线程 2 ~ 10：**全部 PASS**
- 加线程数到 20，还是**只有第一个红**
- 单线程跑：**就红这一个**
- 排查 30 分钟无果

### 根因

你的 CSV 文件长这样：
```csv
username,password
test01,pass01
test02,pass02
test03,pass03
```

**第一行是列名**（`username,password`），不是数据。

JMeter 的 CSV Data Set Config **默认会把第一行当数据**：

| 线程 | JMeter 拿到的 username | JMeter 拿到的 password | 结果 |
|---|---|---|---|
| **1** | `username`（列名当 username）| `password`（列名当 password）| ❌ 鉴权失败 401 |
| 2 | `test01` | `pass01` | ✅ |
| 3 | `test02` | `pass02` | ✅ |
| ... | ... | ... | ✅ |

> 💡 间歇性失败的本质：**不是 100% 失败，是第一行被列名污染**。

## 二、怎么做

### 步骤 1：准备 CSV 文件

保存为 **UTF-8 编码**（Excel 默认 GBK → 中文乱码，见反例 1）：

```csv
username,password
test01,pass01
test02,pass02
```

### 步骤 2：线程组下加 CSV Data Set Config

线程组右键 → Add → Config Element → **CSV Data Set Config**

### 步骤 3：配置（关键字段标 ⭐）

| 字段 | 值 | 说明 |
|---|---|---|
| **Filename** | `data/users.csv` | 相对路径（放 bin 目录或绝对路径）|
| **File encoding** | `UTF-8` | **必填**，否则中文乱码 |
| **Variable Names** | `username,password` | 跟 CSV 列名一致；空则用 col1, col2 |
| ⭐ **Ignore first line** | **`True`** | **核心**：跳过列名行 |
| **Delimiter** | `,` | 逗号（默认）|
| **Allow quoted data?** | `True` | 字段含逗号时必须 True |
| **Recycle on EOF?** | `True` | 数据用完循环用 |
| **Stop thread on EOF?** | `False` | 配合 Recycle 一起看 |
| **Sharing mode** | `All threads` | 多线程共享一份数据 |

### 步骤 4：在 HTTP 请求里引用变量

请求参数里写 `${username}` / `${password}`（不是硬编码）。

### 验证方法

跑 5 个线程：
- ✅ 5 个都 PASS → 配置正确
- ❌ 只有第 1 个 FAIL → 99% 是 `Ignore first line` 没勾

## 三、反例（千万别这么干）

### ❌ 反例 1：默认不勾"忽略首行"

- CSV 里有列名行
- `Ignore first line` 留空 / False
- → 第一个线程用列名当数据 → 必败

### ❌ 反例 2：用 Excel 直接保存 CSV

- Excel 默认存为 **GBK 编码**
- 中文用户名 → JMeter 读取 → **乱码**
- → 鉴权失败但日志是乱码，**难定位**
- 解决：Excel 另存为 **CSV UTF-8（逗号分隔）**，或用 Notepad++ 改编码

### ❌ 反例 3：CSV 里有空行

```csv
username,password
test01,pass01

test02,pass02
```

- 中间空行 → JMeter 跳过 / 报错
- → 线程跑到某次突然失败
- 解决：保存前清理末尾空行

### ❌ 反例 4：列名写错大小写

```csv
Username,Password   ← 大写
```

- 但 Variable Names 写 `username,password`（小写）
- JMeter **不报错**但变量取不到值
- → 请求里的 `${username}` 拼成 `null` → 后端报参数错误
- 解决：CSV 列名 = Variable Names **完全一致**

### ❌ 反例 5：变量名前后加空格

```csv
username, password   ← password 前面有空格
```

- 变量名变成 ` password`（带前导空格）
- 引用 `${password}` 找不到（变量叫 ` password`）
- → 静默失败
- 解决：CSV 头**不要有多余空格**

### ❌ 反例 6：以为 Variable Names 留空就行

- 留空 → JMeter 用 `col1, col2, ...` 命名
- 引用 `${col1}` 没问题，但**没有自解释性**
- 多个 CSV 时变量名冲突风险高
- 解决：**永远显式写 Variable Names**

## 四、为什么"第一个线程必败"是最危险的信号

| 失败模式 | 难度 |
|---|---|
| 全员失败 | 🟢 一眼看出是配置问题 |
| **只有第一个失败** | 🔴 **误以为是偶发/网络问题** |
| 偶发 1/10 失败 | 🟡 怀疑数据问题 |
| 跑久了才挂 | 🟠 怀疑资源问题 |

**看到"只有第一个线程失败、其他都成功"** → 第一反应就该是"CSV 忽略首行没勾"。

## 五、适用范围

- ✅ **适用**：所有用 CSV Data Set Config 做参数化的场景
- ✅ **适用**：登录、查询、压测多用户场景
- ❌ **不适用**：用 `__CSVRead()` 函数（已过时，**不推荐**）
- ❌ **不适用**：用数据库做数据源（用 JDBC Request）

## 六、关联

- [[JMeter - Cookie 缺失时用 JSON Extractor 提取 Token 做身份认证]]（同系列：登录场景常用 CSV）
- [[JMeter - 必须显式设置 Content-Type Header 即便 body 是 JSON]]（同系列：POST 参数化请求必配）
- [[接口测试 - 数据命名规则]]（接口测试数据命名规范，性能测试可参考）

---

## 元信息

- **创建时间**：2026-07-10
- **来源**：性能测试实操（2026-07-09）
- **可信度**：⭐⭐⭐（必踩坑，多人验证）