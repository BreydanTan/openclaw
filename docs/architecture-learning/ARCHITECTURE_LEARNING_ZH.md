# OpenClaw 架构学习指南 — 从零到精通

> **目标读者**：初级开发者 / 想通过 Vibe Coding 构建类似项目的学习者
> **认知负荷提示**：本文遵循 **认知负荷理论（Cognitive Load Theory）**，从最简单的概念开始，逐层递进。每一章节结束后你应该能回答"我学到了什么？"。

---

## 目录

1. [这个项目是什么？](#1-这个项目是什么)
2. [在学代码之前你需要知道的概念](#2-在学代码之前你需要知道的概念)
3. [技术栈全览](#3-技术栈全览)
4. [项目目录结构地图](#4-项目目录结构地图)
5. [核心架构：六边形架构 + 插件系统](#5-核心架构六边形架构--插件系统)
6. [数据流：一条消息的完整旅程](#6-数据流一条消息的完整旅程)
7. [设计模式详解](#7-设计模式详解)
8. [频道系统（Channel System）](#8-频道系统channel-system)
9. [插件系统（Plugin System）](#9-插件系统plugin-system)
10. [钩子系统（Hook System）](#10-钩子系统hook-system)
11. [技能系统（Skills System）](#11-技能系统skills-system)
12. [路由系统（Routing System）](#12-路由系统routing-system)
13. [会话管理（Session Management）](#13-会话管理session-management)
14. [配置系统（Configuration）](#14-配置系统configuration)
15. [安全模型（Security Model）](#15-安全模型security-model)
16. [Gateway 服务器](#16-gateway-服务器)
17. [AI Provider 抽象层](#17-ai-provider-抽象层)
18. [构建与部署](#18-构建与部署)
19. [测试策略](#19-测试策略)
20. [如何用 Vibe Coding 构建类似项目](#20-如何用-vibe-coding-构建类似项目)

---

## 1. 这个项目是什么？

**OpenClaw** 是一个**个人 AI 助手平台**。你可以把它想象成：

> 一个跑在你自己设备上的 AI 助手，它能同时在 WhatsApp、Telegram、Slack、Discord、微信等多个聊天平台上回复你。

用一个生活中的比喻：

```
想象你有一个超级秘书（AI Agent）。
这个秘书坐在一个"控制中心"（Gateway）里。
控制中心连接着很多"电话线"（Channels）—— WhatsApp、Telegram、Discord...
无论你从哪个平台发消息，秘书都能收到、思考、回复你。
```

```mermaid
graph TB
    用户A[👤 用户 - WhatsApp] --> GW[🏢 Gateway 控制中心]
    用户B[👤 用户 - Telegram] --> GW
    用户C[👤 用户 - Discord] --> GW
    用户D[👤 用户 - Slack] --> GW
    GW --> AI[🤖 AI Agent 大脑]
    AI --> LLM[🧠 LLM 大模型<br>OpenAI / Claude / Gemini]
    AI --> 工具[🔧 工具<br>搜索 / 执行命令 / 发邮件]
    AI --> 记忆[💾 记忆系统<br>向量数据库]
```

**关键点**：
- 这是一个 **多渠道 AI 网关**（Multi-channel AI Gateway）
- 用 **TypeScript** 写的
- 采用 **插件架构**，高度可扩展
- 是一个**单用户个人助手**，不是 SaaS 平台

---

## 2. 在学代码之前你需要知道的概念

### 2.1 什么是"网关"（Gateway）？

```mermaid
graph LR
    subgraph 外部世界
        WA[WhatsApp]
        TG[Telegram]
        DC[Discord]
    end
    subgraph Gateway 网关
        Router[路由器]
        Agent[AI Agent]
    end
    WA --> Router
    TG --> Router
    DC --> Router
    Router --> Agent
    Agent --> Router
    Router --> WA
    Router --> TG
    Router --> DC
```

**网关 = 翻译中心 + 调度中心**

- 它接收来自不同平台的消息（每个平台格式不同）
- 统一翻译成内部格式
- 交给 AI 处理
- 把回复翻译回各平台的格式并发送

### 2.2 什么是"插件"（Plugin）？

插件就像乐高积木。核心系统是底板，插件是你往上插的积木块。

```
🧱 核心系统（Core）= 底板
  ├── 🔌 Discord 插件 = 一块积木
  ├── 🔌 Telegram 插件 = 一块积木
  ├── 🔌 记忆插件 = 一块积木
  └── 🔌 语音通话插件 = 一块积木
```

**好处**：不需要修改核心代码就能添加新功能。

### 2.3 什么是"频道"（Channel）？

频道 = 一个消息平台的连接器。

| 频道 | 说明 |
|------|------|
| WhatsApp | 通过 Baileys 库连接 WhatsApp Web |
| Telegram | 通过 Grammy 框架连接 Telegram Bot API |
| Discord | 通过 Discord.js 连接 Discord Bot |
| Slack | 通过 Bolt 框架连接 Slack |
| Signal | 通过 Signal 协议连接 |
| iMessage | 通过 macOS 原生接口 |

### 2.4 什么是"Hook"（钩子）？

钩子 = 在特定时刻自动触发的回调函数。

```mermaid
graph LR
    A[事件发生] --> B{有钩子吗？}
    B -->|有| C[执行钩子函数]
    B -->|没有| D[继续正常流程]
    C --> D
```

比如：
- `before_agent_start`：AI 开始思考之前
- `message_received`：收到消息时
- `after_tool_call`：工具执行完之后

### 2.5 什么是"适配器模式"（Adapter Pattern）？

适配器就像电源转换器 —— 你的笔记本电脑（核心系统）用同一个接口，但不同国家（不同平台）的插座不同，适配器负责转换。

```
WhatsApp API ──→ [WhatsApp 适配器] ──→ 统一内部消息格式
Telegram API ──→ [Telegram 适配器] ──→ 统一内部消息格式
Discord  API ──→ [Discord 适配器]  ──→ 统一内部消息格式
```

### 2.6 什么是"会话"（Session）？

会话 = 一段连续的对话。

每次你跟 AI 聊天，这个对话上下文就是一个"会话"。会话包含：
- 你说的话（用户消息）
- AI 的回复（助手消息）
- 一些元数据（时间、渠道、用户 ID 等）

---

## 3. 技术栈全览

### 3.1 语言和运行时

| 技术 | 用途 | 为什么选它 |
|------|------|------------|
| **TypeScript** | 主要开发语言 | 类型安全、可读性强、易于扩展 |
| **Node.js ≥22** | 运行时 | 异步 I/O 非常适合处理大量消息 |
| **ES Modules** | 模块系统 | 现代 JavaScript 标准 |

### 3.2 核心框架

| 框架 | 用途 |
|------|------|
| **Express 5** | HTTP 服务器 |
| **ws** | WebSocket 实时通讯 |
| **Commander.js** | CLI 命令行工具 |
| **Zod** | 数据验证 |
| **Lit** | Web 组件（前端 UI） |

### 3.3 消息平台 SDK

| 库 | 连接的平台 |
|----|-----------|
| `grammy` | Telegram |
| `@slack/bolt` | Slack |
| `@discordjs/voice` | Discord |
| `@whiskeysockets/baileys` | WhatsApp |
| `@line/bot-sdk` | LINE |

### 3.4 AI / LLM

| 库 | 用途 |
|----|------|
| `@mariozechner/pi-agent-core` | Agent 运行时核心 |
| `@mariozechner/pi-ai` | AI 适配器 |
| `sqlite-vec` | 向量数据库（记忆系统） |

### 3.5 开发工具

| 工具 | 用途 |
|------|------|
| `pnpm` | 包管理器（Monorepo） |
| `tsdown` | TypeScript 打包器 |
| `vitest` | 测试框架 |
| `oxlint` | 代码检查 |
| `oxfmt` | 代码格式化 |

---

## 4. 项目目录结构地图

```
openclaw/
├── 📁 src/                    ← 🔥 核心源代码（最重要！）
│   ├── index.ts               ← 程序入口 + 公共 API 导出
│   ├── entry.ts               ← CLI 启动器（处理 Node 参数）
│   ├── runtime.ts             ← 运行时环境抽象
│   ├── globals.ts             ← 全局状态（verbose、yes 等）
│   │
│   ├── 📁 gateway/            ← 🏢 Gateway 服务器（控制平面）
│   │   ├── server.impl.ts     ← 服务器主实现（770行）
│   │   ├── server-chat.ts     ← 消息处理
│   │   ├── server-channels.ts ← 频道管理
│   │   ├── server-plugins.ts  ← 插件加载
│   │   └── protocol/          ← WebSocket 协议定义
│   │
│   ├── 📁 agents/             ← 🤖 AI Agent 系统
│   │   ├── pi-embedded-runner/ ← Agent 执行引擎
│   │   ├── tools/             ← Agent 可用工具
│   │   ├── skills/            ← 技能加载系统
│   │   └── auth-profiles/     ← 认证管理
│   │
│   ├── 📁 channels/           ← 📱 频道抽象层
│   │   └── plugins/           ← 频道插件接口定义
│   │       ├── types.plugin.ts ← ChannelPlugin 核心类型 ⭐
│   │       └── types.core.ts  ← 核心适配器类型
│   │
│   ├── 📁 plugins/            ← 🔌 插件系统
│   │   ├── types.ts           ← 插件 API 类型定义 ⭐
│   │   ├── hooks.ts           ← Hook 执行引擎
│   │   ├── loader.ts          ← 插件加载器
│   │   ├── registry.ts        ← 插件注册表
│   │   └── manifest.ts        ← 插件清单解析
│   │
│   ├── 📁 routing/            ← 🔀 消息路由
│   │   ├── resolve-route.ts   ← 路由解析算法
│   │   ├── session-key.ts     ← 会话 Key 生成
│   │   └── bindings.ts        ← Agent 绑定规则
│   │
│   ├── 📁 config/             ← ⚙️ 配置系统
│   │   ├── config.ts          ← 配置加载/保存
│   │   └── types.ts           ← 配置类型
│   │
│   ├── 📁 plugin-sdk/         ← 📦 插件 SDK（给插件开发者的 API）
│   ├── 📁 security/           ← 🔒 安全模块
│   ├── 📁 sessions/           ← 💬 会话管理
│   ├── 📁 memory/             ← 🧠 记忆/RAG 系统
│   ├── 📁 hooks/              ← 🪝 Hook 定义
│   ├── 📁 cli/                ← 💻 命令行界面
│   ├── 📁 web/                ← 🌐 Web 界面
│   └── 📁 infra/              ← 🏗️ 基础设施工具
│
├── 📁 extensions/             ← 🧩 扩展插件（40+）
│   ├── discord/               ← Discord 频道插件
│   ├── telegram/              ← Telegram 频道插件
│   ├── slack/                 ← Slack 频道插件
│   ├── whatsapp/              ← WhatsApp 频道插件
│   ├── memory-lancedb/        ← LanceDB 记忆插件
│   └── ...更多扩展
│
├── 📁 skills/                 ← 🎯 技能定义（60+）
│   ├── github/                ← GitHub 操作技能
│   ├── weather/               ← 天气查询技能
│   ├── slack/                 ← Slack 操作技能
│   └── ...更多技能
│
├── 📁 ui/                     ← 🖥️ 前端 UI（Lit Web Components）
├── 📁 apps/                   ← 📱 原生应用
│   ├── ios/                   ← iOS (Swift)
│   ├── macos/                 ← macOS (Swift)
│   └── android/               ← Android (Kotlin)
│
├── 📁 docs/                   ← 📚 文档
├── 📁 scripts/                ← 🛠️ 构建/工具脚本
├── 📁 test/                   ← 🧪 测试辅助
├── package.json               ← 项目配置
├── tsconfig.json              ← TypeScript 配置
└── pnpm-workspace.yaml        ← Monorepo 工作区配置
```

---

## 5. 核心架构：六边形架构 + 插件系统

### 5.1 架构概览

OpenClaw 采用的是 **六边形架构（Hexagonal Architecture）**，也叫 **端口与适配器架构（Ports & Adapters）**。

#### 什么是六边形架构？

```mermaid
graph TB
    subgraph 外部世界 - 入站端口
        WA[WhatsApp<br>适配器]
        TG[Telegram<br>适配器]
        DC[Discord<br>适配器]
        SL[Slack<br>适配器]
        WEB[Web<br>适配器]
    end

    subgraph 核心业务逻辑
        RT[路由引擎]
        AG[Agent 执行器]
        SM[会话管理器]
        MM[记忆管理器]
    end

    subgraph 外部世界 - 出站端口
        OAI[OpenAI<br>适配器]
        ANT[Anthropic<br>适配器]
        GEM[Gemini<br>适配器]
        DB[(SQLite Vec<br>向量数据库)]
        FS[(文件系统<br>会话存储)]
    end

    WA --> RT
    TG --> RT
    DC --> RT
    SL --> RT
    WEB --> RT
    RT --> AG
    AG --> SM
    AG --> MM
    AG --> OAI
    AG --> ANT
    AG --> GEM
    MM --> DB
    SM --> FS
```

**核心思想**：
- **核心逻辑**不依赖任何外部服务
- 外部服务通过**适配器**连接
- 想换 WhatsApp？换个适配器就行
- 想加新的 AI 模型？写个新的 Provider 适配器

### 5.2 分层架构

```
┌─────────────────────────────────────────────────┐
│                    CLI 层                        │ ← 用户交互
│  (Commander.js / TUI)                           │
├─────────────────────────────────────────────────┤
│                  Gateway 层                      │ ← HTTP/WebSocket 服务
│  (Express + ws)                                 │
├─────────────────────────────────────────────────┤
│               频道适配器层                        │ ← 消息平台对接
│  (Discord / Telegram / Slack / WhatsApp / ...)  │
├─────────────────────────────────────────────────┤
│                 路由层                           │ ← 消息分发
│  (resolve-route / bindings / session-key)       │
├─────────────────────────────────────────────────┤
│               Agent 执行层                       │ ← AI 推理
│  (pi-embedded-runner / tools / skills)          │
├─────────────────────────────────────────────────┤
│                插件层                            │ ← 扩展能力
│  (hooks / plugins / extensions)                 │
├─────────────────────────────────────────────────┤
│              基础设施层                           │ ← 底层服务
│  (config / security / memory / sessions / infra)│
└─────────────────────────────────────────────────┘
```

---

## 6. 数据流：一条消息的完整旅程

让我们跟踪一条 WhatsApp 消息从发送到收到回复的完整过程：

```mermaid
sequenceDiagram
    participant U as 👤 用户 (WhatsApp)
    participant WA as 📱 WhatsApp 适配器
    participant GW as 🏢 Gateway
    participant HK as 🪝 Hooks
    participant RT as 🔀 路由器
    participant AG as 🤖 Agent
    participant LLM as 🧠 LLM (Claude/GPT)
    participant MEM as 💾 记忆系统
    participant SS as 📝 会话存储

    U->>WA: 发送 "明天天气怎么样？"
    WA->>WA: 标准化消息格式
    WA->>GW: 传递标准化消息

    GW->>HK: 触发 message_received 钩子
    HK-->>GW: 钩子处理完毕

    GW->>RT: 解析路由（谁来处理？）
    RT->>RT: 匹配绑定规则
    RT-->>GW: 返回 agentId + sessionKey

    GW->>SS: 加载会话历史
    SS-->>GW: 返回历史消息

    GW->>HK: 触发 before_agent_start 钩子
    GW->>AG: 启动 Agent 运行

    AG->>MEM: 搜索相关记忆
    MEM-->>AG: 返回记忆上下文

    AG->>HK: 触发 before_model_resolve 钩子
    AG->>LLM: 发送 prompt + 历史 + 上下文
    LLM-->>AG: 返回回复 + 工具调用

    AG->>AG: 执行工具（如：天气查询）
    AG->>HK: 触发 after_tool_call 钩子

    AG->>LLM: 发送工具结果
    LLM-->>AG: 返回最终回复

    AG->>SS: 保存会话
    AG->>HK: 触发 agent_end 钩子

    AG-->>GW: 返回回复文本
    GW->>HK: 触发 message_sending 钩子
    GW->>WA: 通过 WhatsApp 发送回复
    WA->>U: "明天北京晴，25°C..."
    GW->>HK: 触发 message_sent 钩子
```

### 关键理解点

1. **标准化**：每个平台的消息格式不同，适配器负责转成统一格式
2. **路由决策**：根据发送者、频道、群组等信息决定哪个 Agent 来处理
3. **Hook 拦截**：几乎每个环节都有钩子，插件可以在任何地方介入
4. **工具循环**：Agent 可能需要多次调用工具才能给出最终回复
5. **会话持久化**：所有对话都保存在磁盘上

---

## 7. 设计模式详解

### 7.1 适配器模式（Adapter Pattern）⭐ 最核心

**在哪用的**：频道系统、AI Provider 系统

**通俗解释**：就像万能充电头 —— 不同手机用不同充电口，但你的充电宝只有一个输出口。适配器就是那个转接头。

```mermaid
graph LR
    subgraph 不同的 API
        A1[Discord API<br>JSON + WebSocket]
        A2[Telegram API<br>HTTP Long Polling]
        A3[WhatsApp API<br>WebSocket + Protobuf]
    end

    subgraph 适配器层
        AD1[Discord 适配器]
        AD2[Telegram 适配器]
        AD3[WhatsApp 适配器]
    end

    subgraph 统一接口
        UI[ChannelPlugin 接口]
    end

    A1 --> AD1 --> UI
    A2 --> AD2 --> UI
    A3 --> AD3 --> UI
```

**代码中的体现**（`src/channels/plugins/types.plugin.ts`）：

```typescript
// 每个频道插件都要实现这个接口
type ChannelPlugin = {
  id: ChannelId;           // "discord" | "telegram" | ...
  meta: ChannelMeta;       // 名称、图标等元数据
  capabilities: ChannelCapabilities;  // 支持的功能

  // 可选的适配器 —— 不是每个平台都支持所有功能
  outbound?: ChannelOutboundAdapter;    // 发送消息
  messaging?: ChannelMessagingAdapter;  // 消息处理
  threading?: ChannelThreadingAdapter;  // 线程支持
  groups?: ChannelGroupAdapter;         // 群组管理
  security?: ChannelSecurityAdapter;    // 安全策略
  // ...还有 20+ 种适配器
};
```

### 7.2 注册表模式（Registry Pattern）

**在哪用的**：插件系统、频道管理

**通俗解释**：就像通讯录 —— 把所有联系人（插件/频道）登记在一个地方，需要时查找。

```typescript
// 插件注册表（简化版）
type PluginRegistry = {
  plugins: PluginRecord[];       // 所有注册的插件
  tools: ToolRegistration[];     // 所有工具
  hooks: HookRegistration[];     // 所有钩子
  channels: ChannelRegistration[];  // 所有频道
  providers: ProviderRegistration[]; // 所有 AI 提供商
};
```

```mermaid
graph TB
    subgraph 插件注册表 Registry
        R[注册表]
    end

    P1[Discord 插件] -->|注册| R
    P2[Telegram 插件] -->|注册| R
    P3[记忆插件] -->|注册| R
    P4[语音插件] -->|注册| R

    R -->|查找| GW[Gateway 使用]
```

### 7.3 观察者/发布-订阅模式（Observer / Pub-Sub）

**在哪用的**：Hook 系统、Agent 事件

**通俗解释**：就像订阅 YouTube 频道 —— 你关注了某个事件，当事件发生时你会收到通知。

```mermaid
graph TB
    E[事件：message_received] --> H1[Hook 1: 记录日志]
    E --> H2[Hook 2: 内容过滤]
    E --> H3[Hook 3: 自动翻译]
```

```typescript
// 注册一个钩子（订阅事件）
api.on("message_received", async (event, ctx) => {
  console.log(`收到消息: ${event.content}`);
});

// 当消息到来时，所有订阅者都会被通知
```

### 7.4 策略模式（Strategy Pattern）

**在哪用的**：认证系统、路由策略、DM 策略

**通俗解释**：同一个问题，用不同的策略来解决。就像出门可以开车、坐地铁或骑车。

```typescript
// AI Provider 认证 —— 同一个"认证"动作，不同的策略
type ProviderAuthMethod = {
  id: string;        // "oauth" | "api_key" | "device_code"
  kind: ProviderAuthKind;
  run: (ctx) => Promise<ProviderAuthResult>;  // 每种策略的具体实现
};

// OpenAI 用 API Key 策略
// Anthropic 用 OAuth 策略
// Google 用 Device Code 策略
```

### 7.5 中间件模式（Middleware Pattern）

**在哪用的**：Hook 系统

**通俗解释**：就像工厂流水线 —— 消息经过一个个处理站，每站可以检查、修改或拦截。

```mermaid
graph LR
    MSG[消息] --> M1[中间件 1<br>日志记录]
    M1 --> M2[中间件 2<br>内容安全]
    M2 --> M3[中间件 3<br>格式化]
    M3 --> AGENT[Agent 处理]
```

```typescript
// Hook Runner 实现了两种类型的中间件：

// 1. 并行执行（不修改数据的钩子）
async function runVoidHook(hookName, event, ctx) {
  const hooks = getHooksForName(registry, hookName);
  await Promise.all(hooks.map(h => h.handler(event, ctx)));
}

// 2. 串行执行（可以修改数据的钩子，按优先级排序）
async function runModifyingHook(hookName, event, ctx, merge) {
  const hooks = getHooksForName(registry, hookName); // 按优先级排序
  let result;
  for (const hook of hooks) {
    const next = await hook.handler(event, ctx);
    result = merge(result, next);  // 合并结果
  }
  return result;
}
```

### 7.6 工厂模式（Factory Pattern）

**在哪用的**：插件创建、工具创建

**通俗解释**：工厂根据你的需求生产不同的产品。

```typescript
// 工具工厂 —— 根据上下文动态创建工具
type OpenClawPluginToolFactory = (
  ctx: OpenClawPluginToolContext,
) => AnyAgentTool | AnyAgentTool[] | null;

// 使用示例：
// WhatsApp 插件注册了一个登录工具工厂
agentTools: () => [createLoginTool()]
```

### 7.7 责任链模式（Chain of Responsibility）

**在哪用的**：路由解析

**通俗解释**：一个请求沿着处理链传递，每个处理者决定自己能不能处理。

```mermaid
graph TD
    MSG[收到消息] --> C1{精确匹配<br>发送者 ID？}
    C1 -->|匹配| R1[使用这个 Agent]
    C1 -->|不匹配| C2{匹配<br>父级线程？}
    C2 -->|匹配| R2[使用这个 Agent]
    C2 -->|不匹配| C3{匹配 Discord<br>服务器 + 角色？}
    C3 -->|匹配| R3[使用这个 Agent]
    C3 -->|不匹配| C4{匹配<br>团队/服务器？}
    C4 -->|匹配| R4[使用这个 Agent]
    C4 -->|不匹配| C5{匹配<br>账号？}
    C5 -->|匹配| R5[使用这个 Agent]
    C5 -->|不匹配| C6{匹配<br>频道？}
    C6 -->|匹配| R6[使用这个 Agent]
    C6 -->|不匹配| R7[使用默认 Agent]
```

### 7.8 更多模式一览

| 模式 | 位置 | 简要说明 |
|------|------|---------|
| **单例模式** | 插件注册表 | 全局只有一个注册表实例 |
| **建造者模式** | 配置构建 | 分步构建复杂的配置对象 |
| **状态机模式** | 会话生命周期 | 会话有多种状态转换 |
| **装饰器模式** | Hook 系统 | 钩子在不修改核心代码的情况下增加行为 |
| **模板方法模式** | Agent 执行 | 固定的执行流程，可自定义的步骤 |
| **组合模式** | 配置 includes | 配置可以组合多个文件 |

---

## 8. 频道系统（Channel System）

### 8.1 频道插件的结构

每个频道都是一个扩展（extension），遵循固定的文件结构：

```
extensions/discord/
├── package.json              ← npm 包配置
├── openclaw.plugin.json      ← 插件清单（声明 ID、频道等）
├── index.ts                  ← 入口文件（注册插件）
└── src/
    ├── channel.ts            ← ChannelPlugin 实现 ⭐
    ├── monitor.ts            ← 入站消息监听
    ├── send.ts               ← 出站消息发送
    ├── accounts.ts           ← 账号配置管理
    ├── runtime.ts            ← 运行时设置
    └── thread-bindings.ts    ← 线程 → 会话映射
```

### 8.2 ChannelPlugin 接口详解

```mermaid
classDiagram
    class ChannelPlugin {
        +id: ChannelId
        +meta: ChannelMeta
        +capabilities: ChannelCapabilities
        +config: ChannelConfigAdapter
        +security: ChannelSecurityAdapter
        +outbound: ChannelOutboundAdapter
        +messaging: ChannelMessagingAdapter
        +gateway: ChannelGatewayAdapter
        +threading: ChannelThreadingAdapter
        +groups: ChannelGroupAdapter
        +status: ChannelStatusAdapter
        +onboarding: ChannelOnboardingAdapter
        +directory: ChannelDirectoryAdapter
        +actions: ChannelMessageActionAdapter
        +agentTools: ChannelAgentToolFactory
    }

    class ChannelConfigAdapter {
        +listAccountIds()
        +resolveAccount()
        +defaultAccountId()
        +isConfigured()
    }

    class ChannelOutboundAdapter {
        +sendText()
        +sendMedia()
        +sendPoll()
        +textChunkLimit: number
    }

    class ChannelSecurityAdapter {
        +resolveDmPolicy()
        +collectWarnings()
    }

    ChannelPlugin --> ChannelConfigAdapter
    ChannelPlugin --> ChannelOutboundAdapter
    ChannelPlugin --> ChannelSecurityAdapter
```

### 8.3 频道注册流程

```mermaid
sequenceDiagram
    participant EXT as 扩展 (index.ts)
    participant API as OpenClawPluginApi
    participant REG as 插件注册表
    participant GW as Gateway

    EXT->>API: register(api) 被调用
    EXT->>API: api.registerChannel({ plugin: discordPlugin })
    API->>REG: 添加到 channels 列表
    GW->>REG: 启动时查询所有已注册频道
    GW->>GW: 为每个启用的频道启动监听
```

### 8.4 实际代码示例（Discord）

```typescript
// extensions/discord/index.ts — 入口文件
export default {
  id: "discord",
  name: "Discord",
  register(api: OpenClawPluginApi) {
    setDiscordRuntime(api.runtime);            // 设置运行时
    api.registerChannel({ plugin: discordPlugin }); // 注册频道
    registerDiscordSubagentHooks(api);          // 注册钩子
  },
};

// extensions/discord/src/channel.ts — 频道实现（简化）
export const discordPlugin: ChannelPlugin = {
  id: "discord",
  meta: getChatChannelMeta("discord"),
  capabilities: {
    chatTypes: ["direct", "channel", "thread"],
    polls: true,
    reactions: true,
    threads: true,
    media: true,
  },

  outbound: {
    textChunkLimit: 2000,  // Discord 消息字数限制
    sendText: async ({ to, text }) => {
      // 调用 Discord API 发送消息
      return await sendDiscordMessage(to, text);
    },
    sendMedia: async ({ to, mediaUrl }) => {
      return await sendDiscordMedia(to, mediaUrl);
    },
  },

  security: {
    resolveDmPolicy: ({ account }) => ({
      policy: account.config.dm?.policy ?? "pairing",
      allowFrom: account.config.dm?.allowFrom ?? [],
    }),
  },
};
```

---

## 9. 插件系统（Plugin System）

### 9.1 插件的核心 API

```mermaid
graph TB
    subgraph OpenClawPluginApi
        RT[registerTool<br>注册工具]
        RH[registerHook<br>注册钩子]
        RC[registerChannel<br>注册频道]
        RP[registerProvider<br>注册 AI 提供商]
        RS[registerService<br>注册后台服务]
        RHR[registerHttpRoute<br>注册 HTTP 路由]
        RGM[registerGatewayMethod<br>注册 Gateway 方法]
        RCM[registerCommand<br>注册自定义命令]
        RCL[registerCli<br>注册 CLI 命令]
    end

    插件 --> RT
    插件 --> RH
    插件 --> RC
    插件 --> RP
    插件 --> RS
    插件 --> RHR
    插件 --> RGM
    插件 --> RCM
    插件 --> RCL
```

### 9.2 插件定义

```typescript
// 一个插件的基本结构
type OpenClawPluginDefinition = {
  id?: string;            // 唯一标识
  name?: string;          // 显示名称
  description?: string;   // 描述
  version?: string;       // 版本号
  kind?: "memory";        // 特殊类型（如：记忆插件）
  configSchema?: Schema;  // 配置验证规则

  // 注册阶段 —— 声明插件提供什么
  register?: (api: OpenClawPluginApi) => void;

  // 激活阶段 —— 启动后台任务等
  activate?: (api: OpenClawPluginApi) => void;
};
```

### 9.3 插件清单（Manifest）

每个插件需要一个 `openclaw.plugin.json`：

```json
{
  "id": "discord",
  "channels": ["discord"],
  "providers": [],
  "skills": ["./skills/discord-admin"],
  "configSchema": {
    "type": "object",
    "properties": {
      "token": { "type": "string" }
    }
  }
}
```

### 9.4 插件加载流程

```mermaid
flowchart TD
    A[Gateway 启动] --> B[扫描插件目录]
    B --> C[加载 openclaw.plugin.json]
    C --> D{插件是否启用？}
    D -->|否| E[跳过]
    D -->|是| F[验证配置]
    F --> G[调用 register 函数]
    G --> H[注册工具/钩子/频道/提供商]
    H --> I[调用 activate 函数]
    I --> J[启动后台服务]
    J --> K[插件就绪]
```

### 9.5 插件来源

```
插件来源（按优先级）：
├── 📦 bundled  — 内置插件（extensions/ 目录下）
├── 🌍 global   — 全局安装的 npm 插件
├── 📂 workspace — 工作区本地插件
└── ⚙️ config   — 配置文件中指定的插件
```

---

## 10. 钩子系统（Hook System）

### 10.1 完整的钩子生命周期

```mermaid
graph TB
    subgraph Gateway 级钩子
        GS[gateway_start<br>Gateway 启动]
        GE[gateway_stop<br>Gateway 停止]
    end

    subgraph 消息级钩子
        MR[message_received<br>收到消息]
        MS[message_sending<br>准备发送]
        MST[message_sent<br>发送完成]
    end

    subgraph Agent 级钩子
        BMR[before_model_resolve<br>模型选择前]
        BPB[before_prompt_build<br>构建 Prompt 前]
        BAS[before_agent_start<br>Agent 启动前]
        LI[llm_input<br>LLM 输入]
        LO[llm_output<br>LLM 输出]
        AE[agent_end<br>Agent 结束]
    end

    subgraph 工具级钩子
        BTC[before_tool_call<br>工具调用前]
        ATC[after_tool_call<br>工具调用后]
        TRP[tool_result_persist<br>工具结果持久化]
    end

    subgraph 会话级钩子
        SS[session_start<br>会话开始]
        SE[session_end<br>会话结束]
        BC[before_compaction<br>压缩前]
        AC[after_compaction<br>压缩后]
        BR[before_reset<br>重置前]
    end

    subgraph 子 Agent 钩子
        SAS[subagent_spawning<br>子 Agent 生成中]
        SAD[subagent_delivery_target<br>子 Agent 目标]
        SAP[subagent_spawned<br>子 Agent 已生成]
        SAE[subagent_ended<br>子 Agent 结束]
    end
```

### 10.2 钩子的两种运行方式

```mermaid
graph TB
    subgraph "Void Hook（触发即忘）"
        V1[Hook A] & V2[Hook B] & V3[Hook C]
        V1 & V2 & V3 -->|并行执行| VR[完成]
    end

    subgraph "Modifying Hook（修改数据）"
        M1[Hook A<br>优先级: 100] --> M2[Hook B<br>优先级: 50]
        M2 --> M3[Hook C<br>优先级: 10]
        M3 --> MR[合并结果]
    end
```

- **Void Hook**：只通知，不修改数据。所有处理器并行执行。
- **Modifying Hook**：可以修改数据。按优先级串行执行，高优先级先执行。

### 10.3 使用示例

```typescript
// 注册一个修改型钩子 —— 在 Agent 启动前注入上下文
api.on("before_prompt_build", async (event, ctx) => {
  return {
    prependContext: "当前时间: " + new Date().toISOString(),
  };
}, { priority: 50 });

// 注册一个通知型钩子 —— 记录所有工具调用
api.on("after_tool_call", async (event, ctx) => {
  console.log(`工具 ${event.toolName} 执行完毕，耗时 ${event.durationMs}ms`);
});

// 注册一个拦截型钩子 —— 阻止危险工具调用
api.on("before_tool_call", async (event, ctx) => {
  if (event.toolName === "delete_all_data") {
    return { block: true, blockReason: "危险操作已被阻止" };
  }
});
```

---

## 11. 技能系统（Skills System）

### 11.1 什么是 Skill（技能）？

技能 = AI Agent 的能力扩展包。每个技能是一个 Markdown 文件，描述了 Agent 能做什么以及如何做。

```
📁 skills/weather/
└── SKILL.md          ← 技能定义文件
```

### 11.2 SKILL.md 结构

```markdown
---
name: weather
description: "查询天气信息"
metadata:
  openclaw:
    emoji: "🌤️"
    requires:
      bins: ["curl"]     ← 需要的系统命令
      env: ["WEATHER_API_KEY"]  ← 需要的环境变量
    install:
      - id: brew
        kind: brew
        formula: curl
---

# 天气技能

你可以查询世界各地的天气信息...

## 使用方法
...
```

### 11.3 技能加载流程

```mermaid
flowchart TD
    A[Agent 启动] --> B[扫描技能目录]
    B --> C[解析 SKILL.md frontmatter]
    C --> D{环境满足？<br>bins/env 检查}
    D -->|否| E[跳过此技能]
    D -->|是| F[注册为 Agent 工具]
    F --> G[Agent 可使用此技能]
```

### 11.4 技能的渐进披露设计

```
SKILL.md          ← 总是加载（简短概述，<50行）
├── compiler.md   ← 按需加载（详细规范）
├── examples/     ← 按需加载（使用示例）
├── lib/          ← 按需执行（脚本库）
└── guidance/     ← 按需加载（实现指南）
```

这遵循了**渐进披露**原则：先给 Agent 最少的信息，需要时再加载更多。

---

## 12. 路由系统（Routing System）

### 12.1 什么是路由？

当一条消息进来时，系统需要决定：
- 哪个 **Agent** 来处理？
- 这属于哪个 **会话**？

### 12.2 Session Key（会话键）

```
格式: [agent:<agentId>:]<scope>:<target>
示例: agent:code:peer:telegram:123456

agent:code      → 使用名为 "code" 的 Agent
peer            → 按发送者区分会话
telegram:123456 → 来自 Telegram 用户 123456
```

### 12.3 路由匹配优先级

```
优先级从高到低：
1. binding.peer        → 精确匹配发送者 ID
2. binding.peer.parent → 匹配线程的父级
3. binding.guild+roles → 匹配 Discord 服务器 + 角色
4. binding.guild       → 匹配 Discord 服务器
5. binding.team        → 匹配 Teams 团队
6. binding.account     → 匹配账号
7. binding.channel     → 匹配频道
8. default             → 使用默认 Agent
```

### 12.4 绑定配置示例

```yaml
# 配置文件中的绑定规则
bindings:
  - agentId: "code-assistant"
    match:
      channel: "discord"
      guildId: "123456789"
      memberRoleIds: ["developer"]

  - agentId: "general-assistant"
    match:
      channel: "telegram"
```

---

## 13. 会话管理（Session Management）

### 13.1 会话存储

```
~/.openclaw/sessions/
├── agent:default:peer:telegram:123456/
│   └── main.json        ← 会话数据（消息历史）
├── agent:code:peer:discord:789012/
│   └── main.json
└── ...
```

### 13.2 会话生命周期

```mermaid
stateDiagram-v2
    [*] --> 创建: 首次消息
    创建 --> 活跃: 会话建立
    活跃 --> 活跃: 持续对话
    活跃 --> 压缩: 消息过多
    压缩 --> 活跃: 压缩完成
    活跃 --> 重置: /new 或 /reset
    重置 --> 创建: 重新开始
    活跃 --> 过期: 长时间无活动
    过期 --> [*]
```

### 13.3 会话压缩（Compaction）

当对话太长时，系统会自动压缩旧消息：

```
压缩前：
[系统消息] + [用户1] + [助手1] + [用户2] + [助手2] + ... + [用户100] + [助手100]
                    ↓ 压缩
压缩后：
[系统消息] + [压缩摘要: 之前讨论了...] + [用户99] + [助手99] + [用户100] + [助手100]
```

### 13.4 会话作用域

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| `per-sender` | 每个发送者一个会话 | 多用户使用同一个 Bot |
| `global` | 所有人共享一个会话 | 单用户使用 |

---

## 14. 配置系统（Configuration）

### 14.1 配置文件位置

```
~/.openclaw/config.yaml    ← 主配置文件（YAML 格式）
```

### 14.2 配置结构概览

```yaml
# Gateway 配置
gateway:
  port: 18789
  bind: "loopback"      # 只允许本地连接
  auth:
    token: "your-secret-token"

# Agent 配置
agents:
  - id: "default"
    model: "claude-sonnet-4-20250514"
    skills: ["github", "weather"]

# 频道配置
channels:
  telegram:
    accounts:
      default:
        token: "env:TELEGRAM_BOT_TOKEN"   # 从环境变量读取
        dm:
          policy: "allowlist"
          allowFrom: ["123456789"]
  discord:
    accounts:
      default:
        token: "env:DISCORD_BOT_TOKEN"

# 模型提供商
models:
  anthropic:
    apiKey: "env:ANTHROPIC_API_KEY"
  openai:
    apiKey: "env:OPENAI_API_KEY"

# 插件
plugins:
  entries:
    memory-lancedb:
      enabled: true
```

### 14.3 配置的特殊功能

| 功能 | 说明 |
|------|------|
| `env:` 前缀 | 从环境变量读取敏感值 |
| `includes:` | 组合多个配置文件 |
| 热重载 | 修改配置文件后自动生效 |
| Zod 验证 | 配置值的类型和范围验证 |
| 迁移 | 自动升级旧版配置格式 |

---

## 15. 安全模型（Security Model）

### 15.1 多层安全策略

```mermaid
graph TB
    subgraph "第 1 层: Gateway 认证"
        AUTH[Token/密码认证]
        RATE[IP 速率限制]
        PAIR[设备配对]
    end

    subgraph "第 2 层: 频道安全"
        AL[发送者白名单]
        DM[DM 策略控制]
        MG[@提及 门控]
    end

    subgraph "第 3 层: Agent 安全"
        TA[工具访问控制]
        EA[执行审批]
        SB[沙箱执行]
    end

    subgraph "第 4 层: 审计"
        LOG[操作日志]
        AUDIT[审计跟踪]
    end

    AUTH --> AL --> TA --> LOG
    RATE --> DM --> EA --> AUDIT
    PAIR --> MG --> SB
```

### 15.2 DM 策略

| 策略 | 说明 |
|------|------|
| `pairing` | 需要先配对验证身份 |
| `allowlist` | 只允许白名单中的用户 |
| `open` | 允许所有人（不推荐） |
| `disabled` | 禁止 DM |

### 15.3 工具安全

```typescript
// 危险工具标记
type ToolPolicy = {
  allow?: string[];    // 允许使用的用户
  deny?: string[];     // 禁止使用的用户
  gating?: "owner-only" | "allowlist" | "open";
};
```

---

## 16. Gateway 服务器

### 16.1 Gateway 启动流程

```mermaid
flowchart TD
    A[Gateway 启动] --> B[加载配置]
    B --> C[迁移旧配置]
    C --> D[加载插件]
    D --> E[注册频道/工具/钩子]
    E --> F[启动 HTTP 服务器]
    F --> G[启动 WebSocket 服务器]
    G --> H[初始化频道连接]
    H --> I[启动心跳监控]
    I --> J[启动定时任务]
    J --> K[触发 gateway_start 钩子]
    K --> L[Gateway 就绪 ✅]
```

### 16.2 Gateway 协议

Gateway 使用 WebSocket 进行实时通信，消息格式：

```typescript
// 请求帧
type RequestFrame = {
  type: "request";
  id: string;       // 请求 ID
  method: string;   // 如 "chat.send"
  params: any;      // 参数
};

// 响应帧
type ResponseFrame = {
  type: "response";
  id: string;       // 对应的请求 ID
  result?: any;     // 成功结果
  error?: ErrorShape; // 错误信息
};

// 事件帧
type EventFrame = {
  type: "event";
  event: string;    // 事件名
  data: any;        // 事件数据
};
```

### 16.3 Gateway RPC 方法

| 方法组 | 示例 | 说明 |
|--------|------|------|
| `chat.*` | `chat.send` | 发送/管理聊天消息 |
| `agent.*` | `agent.create` | 管理 AI Agent |
| `channels.*` | `channels.status` | 管理消息频道 |
| `sessions.*` | `sessions.list` | 管理会话 |
| `config.*` | `config.get` | 读写配置 |
| `models.*` | `models.list` | 列出可用模型 |
| `skills.*` | `skills.list` | 管理技能 |

---

## 17. AI Provider 抽象层

### 17.1 Provider 接口

```mermaid
classDiagram
    class ProviderPlugin {
        +id: string
        +label: string
        +models: ModelProviderConfig
        +auth: ProviderAuthMethod[]
        +formatApiKey()
        +refreshOAuth()
    }

    class ProviderAuthMethod {
        +id: string
        +kind: ProviderAuthKind
        +run(ctx): Promise
    }

    ProviderPlugin --> ProviderAuthMethod

    class Anthropic {
        id = "anthropic"
        auth = [OAuth]
    }
    class OpenAI {
        id = "openai"
        auth = [APIKey, OAuth]
    }
    class Google {
        id = "google"
        auth = [DeviceCode]
    }

    ProviderPlugin <|-- Anthropic
    ProviderPlugin <|-- OpenAI
    ProviderPlugin <|-- Google
```

### 17.2 认证方式

| 方式 | 说明 | 使用场景 |
|------|------|---------|
| `api_key` | API 密钥 | OpenAI 等 |
| `oauth` | OAuth 2.0 | Anthropic Pro/Max |
| `device_code` | 设备码授权 | Google Gemini |
| `token` | Bearer Token | 自定义服务 |

### 17.3 模型容错（Model Failover）

```mermaid
graph TD
    A[尝试首选模型<br>Claude Opus] --> B{成功？}
    B -->|是| C[返回结果]
    B -->|否| D[尝试备选模型<br>Claude Sonnet]
    D --> E{成功？}
    E -->|是| C
    E -->|否| F[尝试第三选择<br>GPT-4]
    F --> G{成功？}
    G -->|是| C
    G -->|否| H[报告错误]
```

---

## 18. 构建与部署

### 18.1 构建流程

```mermaid
flowchart LR
    A[TypeScript<br>源代码] --> B[tsdown<br>打包]
    B --> C[JavaScript<br>ESM 模块]
    C --> D[dist/ 目录]

    E[UI 源代码<br>Lit Components] --> F[Vite<br>打包]
    F --> G[静态资源]
    G --> D
```

### 18.2 部署方式

| 方式 | 命令 | 说明 |
|------|------|------|
| **npm 全局安装** | `npm install -g openclaw` | 最常用 |
| **Docker** | `docker run openclaw` | 容器化部署 |
| **从源码** | `pnpm build && node dist/` | 开发者使用 |
| **原生应用** | iOS/macOS/Android | 移动端 |

### 18.3 Monorepo 结构

```yaml
# pnpm-workspace.yaml
packages:
  - .              # 主包
  - ui             # 前端 UI
  - packages/*     # 子包
  - extensions/*   # 扩展插件
```

---

## 19. 测试策略

### 19.1 测试金字塔

```
        /  Live Tests  \          ← 真实 API 调用
       / Docker Tests   \         ← 容器化集成测试
      /   E2E Tests      \        ← 端到端测试
     /   Unit Tests       \       ← 单元测试（最多）
    /_____________________\
```

### 19.2 测试配置

| 类型 | 配置文件 | 触发方式 |
|------|---------|---------|
| 单元测试 | `vitest.unit.config.ts` | `pnpm test:fast` |
| 端到端测试 | `vitest.e2e.config.ts` | `pnpm test:e2e` |
| 实时测试 | `vitest.live.config.ts` | `pnpm test:live` |
| Docker 测试 | 脚本 | `pnpm test:docker:all` |

### 19.3 测试数量

- **1,281+ 个测试文件**
- 覆盖率目标：70% 行/函数，55% 分支

---

## 20. 如何用 Vibe Coding 构建类似项目

### 20.1 核心概念清单

如果你想用 Vibe Coding（让 AI 帮你写代码）构建一个类似的项目，你需要理解这些概念：

```
必须理解的概念（按顺序学习）：
├── 第1层: 基础
│   ├── TypeScript 基础语法
│   ├── Node.js 异步编程 (async/await)
│   ├── ES Modules (import/export)
│   └── npm/pnpm 包管理
│
├── 第2层: 架构概念
│   ├── 适配器模式（最核心！）
│   ├── 插件架构
│   ├── 注册表模式
│   ├── 钩子/中间件
│   └── 事件驱动编程
│
├── 第3层: 平台知识
│   ├── WebSocket 通信
│   ├── HTTP/REST API
│   ├── 各平台 Bot API 基础
│   └── OAuth 认证流程
│
└── 第4层: AI 特定
    ├── LLM API 调用（OpenAI/Anthropic）
    ├── Tool Calling（工具调用）
    ├── 会话管理
    └── 向量嵌入（记忆系统）
```

### 20.2 Vibe Coding 时应该给 AI 的 Prompt 框架

```
我想构建一个多平台 AI 聊天助手。请帮我：

1. 创建一个 Gateway 服务器
   - 用 Express 做 HTTP
   - 用 ws 做 WebSocket

2. 设计一个 ChannelPlugin 接口
   - 每个消息平台实现这个接口
   - 包含 send/receive/configure 方法

3. 实现一个插件注册表
   - 插件可以注册频道、工具、钩子
   - 支持动态加载

4. 添加消息路由
   - 根据发送者/频道/群组路由到不同 Agent
   - 使用 Session Key 管理会话

5. 连接 AI Provider
   - 使用适配器模式支持多个 LLM
   - 支持工具调用循环
```

### 20.3 分阶段构建指南

```mermaid
graph TD
    P1[阶段1: 最小可用<br>1个频道 + 1个LLM] --> P2[阶段2: 多频道<br>添加适配器模式]
    P2 --> P3[阶段3: 插件系统<br>可扩展架构]
    P3 --> P4[阶段4: Hook 系统<br>生命周期管理]
    P4 --> P5[阶段5: 完整功能<br>记忆/安全/TUI]

    style P1 fill:#90EE90
    style P2 fill:#87CEEB
    style P3 fill:#DDA0DD
    style P4 fill:#F0E68C
    style P5 fill:#FFA07A
```

**阶段 1（1-2天）**：
- 一个简单的 HTTP 服务器
- 连接一个 LLM API（如 OpenAI）
- 一个 Telegram Bot 频道

**阶段 2（2-3天）**：
- 定义 `ChannelPlugin` 接口
- 把 Telegram 改造成适配器
- 添加第二个频道（如 Discord）

**阶段 3（3-5天）**：
- 实现插件注册表
- 让频道以插件形式加载
- 支持配置文件

**阶段 4（3-5天）**：
- 添加 Hook 系统
- 实现消息路由
- 添加会话管理

**阶段 5（持续迭代）**：
- 记忆系统
- 安全控制
- TUI 界面
- 更多频道和工具

---

## 总结：关键要点

| 维度 | OpenClaw 的选择 | 为什么 |
|------|----------------|--------|
| 架构 | 六边形 + 插件 | 高度可扩展，核心稳定 |
| 语言 | TypeScript | 类型安全 + 生态丰富 |
| 通信 | WebSocket + HTTP | 实时 + 兼容 |
| 扩展 | 插件 + 钩子 | 不改核心代码即可扩展 |
| 存储 | 文件系统 + SQLite | 简单、不需要数据库服务 |
| 安全 | 多层防护 | 个人数据必须保护 |
| 测试 | 4层测试策略 | 可靠性优先 |

> **记住**：你不需要一次理解所有东西。先从"一条消息的旅程"（第6章）开始，理解数据如何流动，然后按需深入每个子系统。

---

*本文档由 AI 自动生成，基于 OpenClaw 代码库分析。最后更新：2026-02-26*
