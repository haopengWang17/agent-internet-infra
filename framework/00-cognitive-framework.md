---
title: "AI Agent 互联网基础设施 — 长期认知框架"
date: "2026-02-27"
subject: "Agent Internet Infrastructure"
type: "Long-term Research Framework"
version: "v1.0"
---

# AI Agent 互联网基础设施 — 长期认知框架

> **本文档是一个可持续迭代的认知体系，不是一次性报告。** 它提供思维模型、分析框架和关键问题清单，帮助你在这个快速演进的领域持续发现和迭代认知。

---

## TL;DR

今天的互联网是为人类设计的（HTML 页面、验证码、信用卡支付）。AI Agent 正在催生一套全新的基础设施——结构化数据接口、机器身份、自主支付、Agent 间通信协议。我们正处于"Agent 互联网"的 TCP/IP 时刻：协议刚刚确立，原生基础设施刚开始搭建，方向不可逆，但距大规模应用还有 2-3 年。

---

## 一、核心思维模型

### 1.1 第一性原理：Agent 的六大需求

Agent 要像人一样"上网"，需要解决六个底层问题。这是整个领域的认知锚点：

| # | 需求 | 核心问题 | 人类互联网怎么做 | Agent 需要什么 |
|---|------|---------|---------------|--------------|
| 1 | **感知** | 怎么"看到"信息？ | 浏览器渲染 HTML | 结构化数据 API / Agent 浏览器 |
| 2 | **身份** | 怎么证明"我是谁"？ | 用户名密码+验证码 | 机器身份 / 委托授权 / Agent DNS |
| 3 | **支付** | 怎么花钱和赚钱？ | 信用卡+人工确认 | 可编程微支付 / Agent 钱包 |
| 4 | **通信** | 怎么和其他 Agent 对话？ | 人通过 UI 操作 | MCP / A2A 等标准协议 |
| 5 | **发现** | 怎么找到需要的服务？ | 搜索引擎 / App Store | Agent 注册表 / 服务目录 |
| 6 | **运行** | 在哪里"活着"和"思考"？ | 传统云（无状态容器） | 有状态沙盒 / Agent 原生计算 |

**使用方法**: 遇到任何 Agent 基建项目，先问"它解决的是六大需求中的哪一个？"，再问"它是桥梁型（让 Agent 适配人类基础设施）还是原生型（给 Agent 建新的）？"

### 1.2 Bridge vs Native 二分法

这是评估所有 Agent 基建产品的第一个过滤器：

| 类型 | 定义 | 示例 | 短期价值 | 长期风险 |
|------|------|------|---------|---------|
| **Bridge（桥梁型）** | 让 Agent 能用人类互联网 | Browserbase, Firecrawl, Steel | 高——旧互联网不会消失 | 如果 Agent-native API 普及，桥梁价值下降 |
| **Native（原生型）** | 给 Agent 建全新基础设施 | Daytona, x402, ANS, MCP/A2A | 中——需要生态采纳 | 如果方向正确，成为新一代基础设施 |
| **Hybrid（混合型）** | 从桥梁切入但向原生演进 | Composio, Arcade.dev | 高——两头通吃 | 需要持续进化 |

**关键洞察**: 短期确定性最高的是 Bridge 型（Agent 还要很长时间通过浏览器访问旧互联网），但长期价值最大的是 Native 型。最聪明的策略可能是 Hybrid——从桥梁切入建用户基础，再向原生演进。

### 1.3 互联网历史类比时钟

| 互联网阶段 | Agent 互联网对应 | 时间参考 |
|-----------|----------------|---------|
| ARPANET（少数节点互联） | 单 Agent 调单 API | 2023-2024 |
| **TCP/IP + DNS** | **MCP/A2A + ANS** ← 当前 | **2025-2026** |
| WWW + 浏览器大战 | Agent 框架竞争 + 首批 Agent-native 应用 | 2026-2027 |
| 门户 → 搜索引擎 | Agent 注册表 → Agent 发现引擎 | 2027-2028 |
| 电商 + 支付基建 | Agent 经济 + 可编程支付 | 2028-2030 |
| 平台经济（FAANG） | Agent 平台巨头 | 2030+ |

---

## 二、六层基础设施详解

### 第 1 层：感知与数据获取

**核心问题**: Agent 怎么"看到"互联网上的信息？

**当前格局（2026.2）**:

| 公司 | 类型 | 一句话 | 融资 | Traction |
|------|------|--------|------|----------|
| Browserbase | Bridge | 托管无头浏览器集群 | $67.5M, $300M 估值 | 5000万会话/年, 1000+客户 |
| Firecrawl | Bridge | 网页→结构化数据 API | YC 孵化 | 覆盖 96% 网页 |
| Crawl4AI | Bridge/开源 | 开源 LLM-ready 爬虫 | — | 38,700+ GitHub stars |
| Steel.dev | Bridge/开源 | 开源浏览器 API | — | <1s 启动 |
| Hyperbrowser | Bridge | Web Infra for AI Agents | — | — |
| Lightpanda | Bridge/开源 | AI 专用 headless 浏览器 | — | 开源 |

**关键跟踪问题**:
- MCP 服务器数量增长是否在加速？（如果是，直接 API 访问将取代浏览器访问）
- Browserbase 的 session 量是在增长还是被 MCP 分流？
- 有没有出现"Agent-native 网站"——纯 API、无 HTML、专门服务 Agent？

---

### 第 2 层：身份与信任

**核心问题**: Agent 怎么证明身份？怎么建立 Agent 间信任？

**当前格局（2026.2）**:

| 公司/方案 | 类型 | 一句话 | 融资 | 关键进展 |
|----------|------|--------|------|---------|
| GoDaddy ANS | Native | Agent 的 DNS——基于 DNS+PKI 的身份发现 | GoDaddy 自建 | IETF 标准草案, Salesforce 集成, 开源 |
| Arcade.dev | Hybrid | MCP 的企业级授权运行时 | $12M Seed | Okta+Redis 团队, MCP 核心贡献者 |
| Clerk | Hybrid | 从人类认证扩展到 Agent 认证 | 已有规模融资 | Agent Toolkit, Skills for Agents |
| Auth0 (Okta) | Hybrid | Agent 安全身份方案 | 大公司 | — |
| WorkOS | Hybrid | 企业级 Agent 认证 | — | SSO/SCIM/MFA 适配 |
| ANP (DID) | Native/开源 | 去中心化 Agent 身份 | 社区 | did:wba 方法 |

**关键跟踪问题**:
- ANS 能否获得足够多的 Agent 框架采纳？谁在用？
- Agent 身份是走"中心化注册"（ANS 路线）还是"去中心化"（DID 路线）？
- 企业级 Agent 认证是现有 IAM 厂商扩展（Okta/Auth0），还是 Agent-native 新创公司胜出？

---

### 第 3 层：支付与经济

**核心问题**: Agent 怎么自主交易？

**当前格局（2026.2）**:

| 方案 | 发起方 | 路线 | 最低支付 | 采纳 |
|------|--------|------|---------|------|
| x402 | Coinbase | 加密/USDC 稳定币 | $0.001/请求 | 5000万+交易, Cloudflare 集成 |
| AP2 | Google | 法币+加密兼容 | — | Mastercard, PayPal 参与 |
| Agentic Wallets | Coinbase | Agent 专用钱包 | — | 新产品 |
| MoonPay Wallets | MoonPay | 非托管 Agent 钱包 | — | 新产品 |

**关键跟踪问题**:
- 加密路线（x402）还是法币路线（AP2）最终胜出？还是共存？
- Agent 支付什么时候从"概念验证"变成"大规模真实交易"？
- "机器客户"什么时候占到总交易量的显著比例（>5%）？
- Gartner "$15 万亿 B2B Agent 中介采购（2028）"的预测是否在验证中？

---

### 第 4 层：通信与协作协议

**核心问题**: Agent 之间怎么对话和协作？

**当前格局（2026.2）**:

| 协议 | 发起方 | 功能 | 采纳规模 | 治理 |
|------|--------|------|---------|------|
| MCP | Anthropic | Agent ↔ 工具/数据 | 17,000+ 服务器, 97M+ 月 SDK 下载 | AAIF (Linux Foundation) |
| A2A | Google | Agent ↔ Agent | 50+ 技术伙伴 | Linux Foundation |
| ACP | IBM | 分布式 Agent 消息 | JetBrains IDE 集成 | IBM |
| ANP | 社区 | 去中心化 Agent 网络 | 早期 | 社区 |

**关键认知**: MCP = Agent 的感觉器官（连接工具和数据）; A2A = Agent 的社交能力（和其他 Agent 协作）。**互补不竞争**，大多数系统会同时用两者。

**关键跟踪问题**:
- MCP 服务器数量季度增长率？（从 17,000 到 50,000 是关键里程碑）
- A2A 在真实企业场景的部署案例数？
- AAIF 是否有效推进了跨平台互操作？还是各家仍在建围墙花园？
- 协议层之上，谁在建"协议中间件"赚钱？（类比 HTTP 之上的 CDN/API Gateway）

---

### 第 5 层：发现与注册

**核心问题**: Agent 怎么找到需要的服务和其他 Agent？

**当前格局（2026.2）**: 极早期，大厂各自建注册表

| 方案 | 类型 | 覆盖范围 |
|------|------|---------|
| GoDaddy ANS | 开放标准 | 跨平台 |
| Salesforce MuleSoft Agent Fabric | 企业级 | Salesforce 生态 |
| Microsoft Agent 365 + Entra | 企业级 | Microsoft 生态 |
| AWS Marketplace for Agents | 市场 | AWS 生态 |
| JetBrains ACP Registry | 垂直 | IDE/编码 |

**关键跟踪问题**:
- **最大的空白**: 有没有跨平台的开放 Agent 发现引擎？（类比互联网的 Google）
- 大厂的注册表会走向互通，还是形成围墙花园？
- Agent 发现是走"DNS 式"（ANS）还是"搜索引擎式"？

---

### 第 6 层：运行时与计算

**核心问题**: Agent 在哪里运行？传统云够不够用？

**当前格局（2026.2）**:

| 公司 | 一句话 | 核心差异 | 融资 | Traction |
|------|--------|---------|------|----------|
| Daytona | Agent 的可组合计算机 | fork/snapshot/resume | $31M | ARR $1M→$2M (6周), YC→F100 |
| E2B | Agent 安全沙盒 | 基于 Firecracker microVM, 80ms 启动 | $32M | 88% Fortune 100 使用 |
| Neon | Agent 创建的数据库 | 80%+ DB 由 Agent 创建, 500ms 创建 | 被 Databricks 收购 | — |
| Modal Labs | AI 无服务器计算 | — | — | — |

**关键跟踪问题**:
- AWS/GCP/Azure 什么时候推出 Agent-native 计算服务？（是 Daytona/E2B 最大的生存威胁）
- Daytona 的"可组合计算机"原语会不会成为新标准？
- Agent 计算的单位经济模型是什么？（按沙盒小时？按 fork 数？按快照数？）

---

### 跨层设施：记忆与状态

| 公司 | 一句话 | 融资 | Traction |
|------|--------|------|----------|
| Mem0 | AI 的持久化记忆层 | $24M | 41K GitHub stars, AWS 独家合作, 186M API 调用/Q3 |
| Letta | Agent 的操作系统级记忆 | $10M Seed | 源自 MemGPT 论文, Jeff Dean 天使 |
| Zep | 图结构 Agent 记忆 | — | — |

---

## 三、关键认知工具

### 3.1 五大拐点追踪表

| # | 拐点 | 状态 | 触发信号 | 影响 |
|---|------|------|---------|------|
| 1 | 协议标准化 | ✅ 已发生 | MCP 97M 下载; AAIF 成立 | 竞争从"标准之争"转向"标准之上的产品竞争" |
| 2 | Agent 变成"客户" | ⏳ 进行中 | 80%+ Neon DB 由 Agent 创建 | 催生 Agent-native 基础设施全栈需求 |
| 3 | 企业大规模部署 | 🔜 2026-2027 | 100%企业计划扩大 Agent 使用 | 但 40%+ 项目可能被砍——"幻灭谷" |
| 4 | 安全信任框架 | 🔜 2026-2028 | EU AI Act 2026.8 生效 | 催生 Agent 安全/合规独立基础设施需求 |
| 5 | 大厂全面入场 | ⏳ 进行中 | AWS AgentCore, Databricks 收购 Neon | 创业公司需找到大厂覆盖不到的缝隙 |

### 3.2 情景推演框架

**三个情景，定期重新评估概率**:

| 情景 | 描述 | 当前概率 | 关键假设 | 预警信号 |
|------|------|---------|---------|---------|
| 🟢 乐观 | Agent 互联网 2028 年成为现实 | 30-40% | 协议互操作成熟 + 支付达临界量 + 安全框架够用 | MCP 服务器 >50K; x402 交易 >5亿 |
| 🟡 基准 | 缓慢推进，2030 年成形 | 40-50% | 垂直场景先落地 → 幻灭谷 → 整合成熟 | 企业 Agent 续费率; 垂直龙头出现 |
| 🔴 悲观 | Agent 泡沫破裂 | 10-20% | 重大安全事件 或 LLM 能力停滞 或 协议碎片化 | Agent 安全事件; 40%+项目真的被砍 |

### 3.3 产品评估四象限

评估任何 Agent 基建产品时，在这两个维度上定位：

```
                    高 — Agent 使用量
                    │
    ┌───────────────┼───────────────┐
    │               │               │
    │  "基础设施赢家"  │  "桥梁型现金牛"  │
    │  (Daytona型)   │  (Browserbase型) │
    │  高原生+高采纳   │  高采纳+低原生    │
    │               │               │
  ──┼───────────────┼───────────────┼── Agent-native 程度
    │               │               │
    │  "先知型赌注"    │  "待验证概念"     │
    │  (ANS型)       │  (各类早期项目)    │
    │  高原生+低采纳   │  低原生+低采纳    │
    │               │               │
    └───────────────┼───────────────┘
                    │
                    低
```

### 3.4 每月认知迭代清单

**每月花 2 小时做以下检查，持续更新认知**:

**数据更新（30分钟）**:
- MCP 服务器数量（从 mcp.so 或类似目录查看）
- 本月 Agent 基建领域的融资事件（Crunchbase/IT桔子）
- 大厂 Agent 基建新产品/公告
- 是否有 Agent 引发的重大安全事件

**认知校准（30分钟）**:
- 重新评估三个情景的概率——有没有变化？
- 五大拐点的状态有没有更新？
- Bridge vs Native 的天平有没有倾斜？（MCP 普及是否在加速 → 对 Bridge 型的影响）

**新发现（60分钟）**:
- 有没有新的"专为 Agent 建的"产品出现？
- 有没有"Agent-native 网站/服务"的早期案例？（不提供 HTML，只提供 Agent API）
- 有没有跨层的新模式？（比如身份+支付合一、通信+发现合一）

---

## 四、核心认知地图

### 4.1 从"给人用的互联网"到"给 Agent 用的互联网"的迁移

```
给人用的互联网                    给 Agent 用的互联网
━━━━━━━━━━━━━━                   ━━━━━━━━━━━━━━━━━
HTML 网页          →  Bridge →   结构化 API (MCP)
                      (Browserbase)
用户名密码          →  Bridge →   机器身份 (ANS/DID)
                      (Clerk/Auth0)
信用卡支付          →  Bridge →   可编程微支付 (x402/AP2)
                      (?)
搜索引擎            →  ???   →   Agent 发现引擎 (待出现)

App Store           →  ???   →   Agent 注册表 (ANS/大厂各建)

AWS/GCP 容器        →  Bridge →   Agent-native 计算 (Daytona/E2B)
                      (传统云)
无状态 API          →  Bridge →   有状态 Agent 记忆 (Mem0/Letta)
                      (Redis/Postgres)
```

**最大的空白**:
1. **Agent 的"Google"**——跨平台的 Agent 发现引擎（不隶属于任何大厂）
2. **Agent 的"Stripe"**——法币世界的 Agent 原生支付（x402 走加密路线，法币路线还没有独立创业公司）
3. **Agent-native 网站/服务**——纯为 Agent 设计的 SaaS（无 HTML，只有 API + MCP 端点）
4. **Agent 安全监控**——Agent 世界的"Datadog"（运行时行为监控、异常检测、合规审计）

### 4.2 需要持续追问的十大问题

| # | 问题 | 为什么重要 | 当前最佳答案 |
|---|------|-----------|------------|
| 1 | Agent-native 的网站/服务长什么样？ | 如果这种形态出现，整个"桥梁层"的逻辑都会变 | 还没有——MCP 服务器是最接近的雏形 |
| 2 | Agent 身份最终走中心化还是去中心化？ | 决定了这一层的商业模式和权力结构 | ANS（中心化/DNS 式）目前领先，DID 还太早 |
| 3 | Agent 支付走加密还是法币？ | 决定了谁来建支付基建（crypto 公司 vs 传统支付） | 加密路线（x402）先发，但法币（AP2）有大厂背书 |
| 4 | 大厂会不会把 Agent 基建全部垂直整合？ | 如果 AWS 做了 Agent 版 Lambda，Daytona 怎么办？ | 大厂在做，但速度慢且通用化——专用创业公司有窗口 |
| 5 | MCP 之上的"中间件"长什么样？ | 类比 HTTP 之上有 CDN/WAF/API Gateway——MCP 之上会有什么？ | Arcade.dev 在做"MCP 的安全运行时"，但生态还早 |
| 6 | Agent 记忆会成为独立基础设施层吗？ | 还是被 LLM 自身的长上下文能力取代？ | Mem0/Letta 在赌独立层，但 1M+ token 上下文是威胁 |
| 7 | "Agent 幻灭谷"（40%项目被砍）对基建公司的影响？ | 基建公司是受损还是受益？ | 可能受益——不管应用层成败，都需要基建。类比淘金时代卖铲子 |
| 8 | 第一个"杀手级" Agent-native 应用是什么？ | 就像 WWW 有了浏览器才真正起飞 | 编码 Agent（Cursor/Devin）最接近，但还不是"Agent 互联网"的杀手应用 |
| 9 | Agent 安全会催生多大的独立市场？ | EU AI Act + 实际安全事件会加速这个需求 | 还很早——但一个 Agent 4小时可污染 87% 下游决策的事实说明这是刚需 |
| 10 | 中国市场会走什么不同路径？ | 政策环境、技术生态、支付基础设施都不同 | 需要单独研究——本次框架以全球/美国为主 |

---

## 五、关键数据仪表盘

**定期更新以下数据点以校准认知**:

### 市场规模与增长

| 指标 | 数值 | 来源/日期 |
|------|------|----------|
| AI Agent 市场规模（2025） | $80.3 亿 | Fortune Business Insights |
| AI Agent 市场预测（2034） | $2,513.8 亿, CAGR 46.6% | Fortune Business Insights |
| AI Agent 创业融资（2024） | $38 亿（2023 的 3x） | CB Insights |
| MCP 市场规模（2025） | $18 亿 | 行业估算 |
| B2B Agent 中介采购预测（2028） | $15 万亿 | Gartner |
| 全球活跃 Agent 预测（2029） | 10 亿+ | IDC |
| 企业应用集成 Agent（2026 vs 2025） | 40% vs <5% | Gartner |

### 关键公司融资

| 公司 | 总融资 | 最新轮 | 估值 | 层级 |
|------|--------|--------|------|------|
| Browserbase | $67.5M | Series B $40M (2025.6) | $300M | 感知层 |
| E2B | $32M | Series A $21M | — | 运行时层 |
| Daytona | $31M | Series A $24M | — | 运行时层 |
| Composio | $29M | Series A | — | 工具层 |
| Mem0 | $24M | Series A $20M | — | 记忆层 |
| Arcade.dev | $12M | Seed | — | 身份层 |
| Letta | $10M | Seed | — | 记忆层 |
| Neon | — | 被 Databricks 收购 | — | 数据层 |

### 协议采纳

| 协议 | 指标 | 数值 | 日期 |
|------|------|------|------|
| MCP | 服务器数量 | 17,000+ | 2026.2 |
| MCP | 月 SDK 下载 | 97M+ | 2026.2 |
| MCP | 平台支持 | OpenAI, Anthropic, Google, Microsoft | 2025-2026 |
| A2A | 技术合作伙伴 | 50+ | 2025.4 |
| x402 | 交易量 | 5,000 万+ | 2026.2 |

---

## 六、迭代机制

### 6.1 认知版本控制

每次重大认知更新时，在此处记录：

| 版本 | 日期 | 关键更新 |
|------|------|---------|
| v1.0 | 2026-02-27 | 初始框架建立：六层模型、Bridge/Native 二分法、五大拐点、三情景、十大问题 |
| v1.1 | — | （下次更新时填写） |

### 6.2 认知校准触发器

**以下事件发生时，立即更新本框架**:

- 大厂推出 Agent-native 基础设施产品（如 AWS 版 Daytona）
- Agent 引发重大安全事件（记忆投毒、自主操作失控等）
- 新协议出现并获得主流采纳
- 某一层出现 $1B+ 估值公司
- 出现首个真正的"Agent-native 网站/服务"
- 中国市场出现差异化路径
- 任一拐点状态发生变化
- 三情景概率需要重大调整

### 6.3 下一步研究方向

**优先级 1（建议下次研究）**:
- 中国市场的 Agent 基建格局——有哪些不同的玩家和路径？
- Agent 安全监控这一层的深度扫描——谁在做"Agent 的 Datadog"？

**优先级 2**:
- MCP 生态的详细拆解——17,000+ 服务器中，哪些类别最多？增长最快？
- Agent 支付层的深度对比——x402 vs AP2 的技术和生态细节

**优先级 3**:
- 垂直行业 Agent 基建（金融、医疗、法律各有什么特殊需求？）
- Agent-native 应用的早期案例搜集

---

## 附录 A：信源与延伸阅读

### 核心框架文章
- [Madrona: The AI Agent Infrastructure Stack — Three Defining Layers](https://www.madrona.com/ai-agent-infrastructure-three-layers-tools-data-orchestration/)
- [AIMultiple: The 7 Layers of Agentic AI Stack in 2026](https://aimultiple.com/agentic-ai-stack)
- [CB Insights: The AI agent market map](https://www.cbinsights.com/research/ai-agent-market-map/)

### Agent-Native 产品
- [Daytona: Redefining Agent Experience](https://www.daytona.io/dotfiles/daytona-redefining-agent-experience)
- [Browserbase: Building the future of web automation](https://www.browserbase.com/blog/series-b-and-beyond)
- [E2B: The Enterprise AI Agent Cloud](https://e2b.dev/)
- [GoDaddy ANS: Building Trust at Internet Scale](https://www.godaddy.com/resources/news/building-trust-at-internet-scale-godaddys-agent-name-service-registry-for-the-agentic-ai-marketplace)

### 协议
- [Anthropic MCP](https://modelcontextprotocol.io/)
- [Google A2A Protocol](https://a2aprotocol.ai/)
- [Agent Network Protocol White Paper](https://www.agent-network-protocol.com/specs/white-paper.html)

### 支付
- [x402 Protocol](https://www.x402.org/)
- [Coinbase Agentic Wallets](https://www.coinbase.com/developer-platform/discover/launches/agentic-wallets)
- [Google AP2](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol)

### 行业预测
- [Gartner: Strategic Predictions for 2026](https://www.gartner.com/en/articles/strategic-predictions-for-2026)
- [Gartner: 40% of Agentic AI Projects Will Be Canceled by 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)
- [IDC: Agent Adoption — The IT Industry's Next Great Inflection Point](https://www.idc.com/resource-center/blog/agent-adoption-the-it-industrys-next-great-inflection-point/)

### 安全与治理
- [Microsoft: Taxonomy of Failure Modes in AI Agents](https://www.microsoft.com/en-us/security/blog/2025/04/24/new-whitepaper-outlines-the-taxonomy-of-failure-modes-in-ai-agents/)
- [OWASP: AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)
- [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)

---

## 附录 B：术语对照表

| 英文 | 中文 | 说明 |
|------|------|------|
| Agent-native | Agent 原生 | 专门为 AI Agent 设计，不是适配人类互联网 |
| Bridge | 桥梁型 | 让 Agent 能用人类互联网的中间层 |
| MCP (Model Context Protocol) | 模型上下文协议 | Anthropic 推出，Agent 连接工具/数据的标准 |
| A2A (Agent-to-Agent) | Agent 间通信协议 | Google 推出，Agent 之间协作的标准 |
| ANS (Agent Name Service) | Agent 命名服务 | GoDaddy 推出，Agent 的 DNS |
| ANP (Agent Network Protocol) | Agent 网络协议 | 开源，去中心化 Agent 通信 |
| x402 | x402 支付协议 | Coinbase 推出，基于 HTTP 402 的 Agent 微支付 |
| AP2 (Agent Payment Protocol) | Agent 支付协议 | Google 推出，兼容法币和加密 |
| DID (Decentralized Identifier) | 去中心化标识符 | W3C 标准，无需中心化权威的身份验证 |
| Headless Browser | 无头浏览器 | 没有 UI 的浏览器，供程序/Agent 使用 |
| Sandbox | 沙盒 | 隔离的安全执行环境 |
| Fork/Snapshot | 分叉/快照 | Agent 计算的核心原语——分叉执行路径/保存中间状态 |
| Machine Customer | 机器客户 | Gartner 概念，AI Agent 作为自主经济主体 |
| Agent Washing | Agent 洗白 | 把传统产品重新包装为"Agent"但无实质 Agent 能力 |
| AAIF (Agentic AI Foundation) | Agentic AI 基金会 | Linux Foundation 下，Anthropic+OpenAI+Block 创立 |
