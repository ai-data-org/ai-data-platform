# AI Data Platform

三个独立仓库，合起来是一套**可自托管**的数据智能平台：

**问数 → 数据质量问题 → 账号与数据权限**，三者共用同一套身份体系。

> 每个系统的共同判断：**把判定交给确定性代码，模型只做它擅长的部分。**

---

## 三个系统

| 仓库 | 它做什么 | 一句话记法 |
|---|---|---|
| [chatdata-agent](https://github.com/liusongboyy/chatdata-agent) | 中文问数。业务人员提问，得到表格 / 图表 / 结论 | **模型只产出查询意图，SQL 由确定性渲染器生成** |
| [guarddata-agent](https://github.com/liusongboyy/guarddata-agent) | 数据质量监控。发现异常，做确定性下钻归因 | **判定是算术，模型只负责措辞** |
| [iam-platform](https://github.com/liusongboyy/iam-platform) | 统一的用户 / 组织 / 角色 / 权限平台 | **差异点是组织层级的数据权限** |

三者是**独立产品**，不是同一个应用的三个模块：

- 数据质量**不复用**问数的语义建模，它自带建模（[ADR-0001](https://github.com/liusongboyy/guarddata-agent/blob/main/docs/adr/0001-independent-product-own-modeling.md)）
- 问数**不内置**账号中心，它只依赖 IAM 的 `iam-client`
- IAM **不内置任何应用**，问数与数据质量都以「应用」的身份注册进来

## 它们怎么连在一起

```mermaid
flowchart TB
    subgraph apps["业务系统 · 各自独立部署、独立发布"]
        direction LR
        ASK["<b>chatdata-agent</b><br/>问数<br/>:8082 / :8081"]
        GD["<b>guarddata-agent</b><br/>数据质量<br/>:9080 / :9081"]
    end

    IAM["<b>iam-platform</b><br/>账号 · 组织 · 角色 · 数据权限<br/>:9000"]

    ASK -- "iam-client<br/>内省令牌 · 权限上报" --> IAM
    GD  -- "iam-client<br/>内省令牌 · 权限上报" --> IAM

    ASK -. "只读查询" .-> BIZ[("业务库")]
    GD  -. "采样查询" .-> BIZ

    style IAM fill:#dcfce7,stroke:#16a34a
    style apps fill:#eef2ff,stroke:#6366f1
```

**三个仓库之间只有一条依赖**：问数与数据质量依赖 IAM 的 `iam-client`（一个 SDK）。
它们不互相依赖，也不跨库直连——身份库归 IAM，业务库归各自。

## 为什么这么拆

问数最早把 IAM 放在同一个仓库里。拆出去的直接原因是**发布节奏被绑死了**：

> 改 IAM 的一个权限码，问数也得跟着发一次版。而 IAM 要服务的已经不止问数了。

代价是构建有了顺序依赖——下游必须先 `mvn install` IAM 的 SDK。
这个代价是显性的、写进了下面启动顺序里的；绑死的发布节奏是隐性的，只在出事时才痛。

## 怎么跑起来

**顺序是硬的：IAM 是根，另外两个依赖它的 SDK。**

```bash
# ① iam-platform —— 先装 SDK，再起服务
git clone https://github.com/liusongboyy/iam-platform.git
cd iam-platform
mvn -DskipTests install -pl iam-client -am     # 下游就靠这一步
# 建库、起服务见它的 docs/local-dev.md（:9000）
```

```bash
# ② chatdata-agent（问数）
git clone https://github.com/liusongboyy/chatdata-agent.git
cd chatdata-agent
docker compose up -d        # MySQL 13306 / Redis 16379
cp .env.example .env        # 填数据库密码与 LLM Key
# 建库、启动见 README「快速开始」（:8082）
```

```bash
# ③ guarddata-agent（数据质量）
git clone https://github.com/liusongboyy/guarddata-agent.git
cd guarddata-agent
docker compose up -d        # MySQL 13307 / Redis 16380
cp .env.example .env
# 建库、在 IAM 里登记应用、启动见 README「快速开始」（:9080）
```

三个平台的端口是**错开**的，可以在同一台机器上并存：

| 平台 | 网关 | 服务 | MySQL | Redis |
|---|---|---|---|---|
| iam-platform | — | 9000 | 任选（IAM_DB 可配） | 任选 |
| chatdata-agent | 8082 | 8081 | 13306 | 16379 |
| guarddata-agent | 9080 | 9081 | 13307 | 16380 |

## 第一次跑最常卡住的地方

| 现象 | 原因 | 怎么办 |
|---|---|---|
| `iam-client:0.1.0-SNAPSHOT was not found` | 没装 IAM 的 SDK | 在 iam-platform 里 `mvn install -pl iam-client -am` |
| 服务起来了，打开某个管理页 500 | 身份库缺表 | IAM 的 `sql/` 要**全部**执行，别只跑 `01-schema` |
| 登录成功但立刻被踢回登录页 | `IAM_ISSUER` 与实际访问地址不一致 | 三处地址要对齐（见各仓 `docs/local-dev.md`） |
| 表建了但服务报"表不存在" | 连到了本机 3306，不是 docker 的 13307 | `mysql` 要带 `-P13307` |

## 设计上有共同取向

三个系统在各自领域里反复做了同一个选择：

1. **宁可拒绝，不要猜。** 字段有歧义、时间口径不明、权限规则求值失败——都直接拒绝。
   猜错的表现是数字不对，而用户无从察觉。
2. **失败方向必须安全。** 没配授权 = 拒绝访问（不是放开）；取不到动态变量 = 拒绝查询（不是跳过规则敏感列默认关闭。
3. **不静默。** 降级要说明、截断要提示、理解错了要回显。问数界面上那块「我理解成了」就是为此存在的。
4. **可复现。** 同一份配置生成逐字节相同的 SQL；同一份数据、同一套配置，重跑永远是同一个结论。

## 许可

三个仓库都采用 [Apache License 2.0](LICENSE)。
