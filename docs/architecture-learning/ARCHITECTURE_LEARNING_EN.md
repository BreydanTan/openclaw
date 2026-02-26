# OpenClaw Architecture Learning Guide — From Zero to Mastery

> **Target Audience**: Junior developers / Learners who want to understand concepts needed to vibe-code a similar project
> **Cognitive Load Note**: This document follows **Cognitive Load Theory** — starting from the simplest concepts and building up progressively. After each section you should be able to answer "What did I learn?"

---

## Table of Contents

1. [What is This Project?](#1-what-is-this-project)
2. [Concepts to Know Before Reading Code](#2-concepts-to-know-before-reading-code)
3. [Full Tech Stack Overview](#3-full-tech-stack-overview)
4. [Project Directory Map](#4-project-directory-map)
5. [Core Architecture: Hexagonal + Plugin System](#5-core-architecture-hexagonal--plugin-system)
6. [Data Flow: A Message's Complete Journey](#6-data-flow-a-messages-complete-journey)
7. [Design Patterns In Detail](#7-design-patterns-in-detail)
8. [Channel System](#8-channel-system)
9. [Plugin System](#9-plugin-system)
10. [Hook System](#10-hook-system)
11. [Skills System](#11-skills-system)
12. [Routing System](#12-routing-system)
13. [Session Management](#13-session-management)
14. [Configuration System](#14-configuration-system)
15. [Security Model](#15-security-model)
16. [Gateway Server](#16-gateway-server)
17. [AI Provider Abstraction](#17-ai-provider-abstraction)
18. [Build and Deployment](#18-build-and-deployment)
19. [Testing Strategy](#19-testing-strategy)
20. [How to Vibe-Code a Similar Project](#20-how-to-vibe-code-a-similar-project)

---

## 1. What is This Project?

**OpenClaw** is a **personal AI assistant platform**. Think of it as:

> An AI assistant that runs on your own devices and can talk to you on WhatsApp, Telegram, Slack, Discord, and many other messaging platforms — all at the same time.

Here's a real-world analogy:

```
Imagine you have a super secretary (AI Agent).
This secretary sits in a "control center" (Gateway).
The control center is connected to many "phone lines" (Channels) — WhatsApp, Telegram, Discord...
No matter which platform you message from, the secretary receives it, thinks, and replies.
```

```mermaid
graph TB
    UserA["👤 User - WhatsApp"] --> GW["🏢 Gateway Control Center"]
    UserB["👤 User - Telegram"] --> GW
    UserC["👤 User - Discord"] --> GW
    UserD["👤 User - Slack"] --> GW
    GW --> AI["🤖 AI Agent Brain"]
    AI --> LLM["🧠 LLM Models<br>OpenAI / Claude / Gemini"]
    AI --> Tools["🔧 Tools<br>Search / Execute / Email"]
    AI --> Memory["💾 Memory System<br>Vector Database"]
```

**Key Points**:
- This is a **Multi-channel AI Gateway**
- Written in **TypeScript**
- Uses a **Plugin Architecture** for extreme extensibility
- Designed as a **single-user personal assistant**, not a SaaS platform

---

## 2. Concepts to Know Before Reading Code

### 2.1 What is a "Gateway"?

```mermaid
graph LR
    subgraph External World
        WA[WhatsApp]
        TG[Telegram]
        DC[Discord]
    end
    subgraph Gateway
        Router[Router]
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

**Gateway = Translation Center + Dispatch Center**

- It receives messages from different platforms (each with a different format)
- Translates them into a unified internal format
- Hands them to the AI for processing
- Translates the reply back to each platform's format and sends it

### 2.2 What is a "Plugin"?

Plugins are like LEGO bricks. The core system is the baseplate, plugins are the bricks you snap on.

```
🧱 Core System = Baseplate
  ├── 🔌 Discord Plugin = A brick
  ├── 🔌 Telegram Plugin = A brick
  ├── 🔌 Memory Plugin = A brick
  └── 🔌 Voice Call Plugin = A brick
```

**Benefit**: You can add new features without modifying core code.

### 2.3 What is a "Channel"?

Channel = A connector to a messaging platform.

| Channel | Description |
|---------|-------------|
| WhatsApp | Connects via Baileys library to WhatsApp Web |
| Telegram | Connects via Grammy framework to Telegram Bot API |
| Discord | Connects via Discord.js to Discord Bot |
| Slack | Connects via Bolt framework to Slack |
| Signal | Connects via Signal protocol |
| iMessage | Connects via macOS native interface |

### 2.4 What is a "Hook"?

Hook = A callback function that fires automatically at specific moments.

```mermaid
graph LR
    A[Event Occurs] --> B{Any hooks?}
    B -->|Yes| C[Execute hook function]
    B -->|No| D[Continue normal flow]
    C --> D
```

Examples:
- `before_agent_start`: Before the AI starts thinking
- `message_received`: When a message arrives
- `after_tool_call`: After a tool finishes executing

### 2.5 What is the "Adapter Pattern"?

Adapters are like power converters — your laptop (core system) has one plug type, but different countries (platforms) have different outlets. The adapter handles the conversion.

```
WhatsApp API ──→ [WhatsApp Adapter] ──→ Unified Internal Format
Telegram API ──→ [Telegram Adapter] ──→ Unified Internal Format
Discord  API ──→ [Discord Adapter]  ──→ Unified Internal Format
```

### 2.6 What is a "Session"?

Session = A continuous conversation.

Every time you chat with the AI, that conversation context is a "session". A session contains:
- Your messages (user messages)
- AI's replies (assistant messages)
- Metadata (time, channel, user ID, etc.)

---

## 3. Full Tech Stack Overview

### 3.1 Language and Runtime

| Technology | Purpose | Why |
|-----------|---------|-----|
| **TypeScript** | Primary language | Type-safe, readable, extensible |
| **Node.js ≥22** | Runtime | Async I/O is ideal for handling many messages |
| **ES Modules** | Module system | Modern JavaScript standard |

### 3.2 Core Frameworks

| Framework | Purpose |
|-----------|---------|
| **Express 5** | HTTP server |
| **ws** | WebSocket real-time communication |
| **Commander.js** | CLI tool framework |
| **Zod** | Data validation |
| **Lit** | Web components (frontend UI) |

### 3.3 Messaging Platform SDKs

| Library | Platform |
|---------|----------|
| `grammy` | Telegram |
| `@slack/bolt` | Slack |
| `@discordjs/voice` | Discord |
| `@whiskeysockets/baileys` | WhatsApp |
| `@line/bot-sdk` | LINE |

### 3.4 AI / LLM

| Library | Purpose |
|---------|---------|
| `@mariozechner/pi-agent-core` | Agent runtime core |
| `@mariozechner/pi-ai` | AI adapters |
| `sqlite-vec` | Vector database (memory system) |

### 3.5 Development Tools

| Tool | Purpose |
|------|---------|
| `pnpm` | Package manager (monorepo) |
| `tsdown` | TypeScript bundler |
| `vitest` | Test framework |
| `oxlint` | Linter |
| `oxfmt` | Code formatter |

---

## 4. Project Directory Map

```
openclaw/
├── 📁 src/                    ← 🔥 Core source code (most important!)
│   ├── index.ts               ← Entry point + public API exports
│   ├── entry.ts               ← CLI launcher (handles Node args)
│   ├── runtime.ts             ← Runtime environment abstraction
│   ├── globals.ts             ← Global state (verbose, yes flags)
│   │
│   ├── 📁 gateway/            ← 🏢 Gateway server (control plane)
│   │   ├── server.impl.ts     ← Main server implementation (770 LOC)
│   │   ├── server-chat.ts     ← Message handling
│   │   ├── server-channels.ts ← Channel management
│   │   ├── server-plugins.ts  ← Plugin loading
│   │   └── protocol/          ← WebSocket protocol definitions
│   │
│   ├── 📁 agents/             ← 🤖 AI Agent system
│   │   ├── pi-embedded-runner/ ← Agent execution engine
│   │   ├── tools/             ← Agent available tools
│   │   ├── skills/            ← Skills loading system
│   │   └── auth-profiles/     ← Authentication management
│   │
│   ├── 📁 channels/           ← 📱 Channel abstraction layer
│   │   └── plugins/           ← Channel plugin interface definitions
│   │       ├── types.plugin.ts ← ChannelPlugin core type ⭐
│   │       └── types.core.ts  ← Core adapter types
│   │
│   ├── 📁 plugins/            ← 🔌 Plugin system
│   │   ├── types.ts           ← Plugin API type definitions ⭐
│   │   ├── hooks.ts           ← Hook execution engine
│   │   ├── loader.ts          ← Plugin loader
│   │   ├── registry.ts        ← Plugin registry
│   │   └── manifest.ts        ← Plugin manifest parsing
│   │
│   ├── 📁 routing/            ← 🔀 Message routing
│   │   ├── resolve-route.ts   ← Route resolution algorithm
│   │   ├── session-key.ts     ← Session key generation
│   │   └── bindings.ts        ← Agent binding rules
│   │
│   ├── 📁 config/             ← ⚙️ Configuration system
│   │   ├── config.ts          ← Config load/save
│   │   └── types.ts           ← Config types
│   │
│   ├── 📁 plugin-sdk/         ← 📦 Plugin SDK (API for plugin developers)
│   ├── 📁 security/           ← 🔒 Security module
│   ├── 📁 sessions/           ← 💬 Session management
│   ├── 📁 memory/             ← 🧠 Memory/RAG system
│   ├── 📁 hooks/              ← 🪝 Hook definitions
│   ├── 📁 cli/                ← 💻 Command-line interface
│   ├── 📁 web/                ← 🌐 Web interface
│   └── 📁 infra/              ← 🏗️ Infrastructure utilities
│
├── 📁 extensions/             ← 🧩 Extension plugins (40+)
│   ├── discord/               ← Discord channel plugin
│   ├── telegram/              ← Telegram channel plugin
│   ├── slack/                 ← Slack channel plugin
│   ├── whatsapp/              ← WhatsApp channel plugin
│   ├── memory-lancedb/        ← LanceDB memory plugin
│   └── ...more extensions
│
├── 📁 skills/                 ← 🎯 Skill definitions (60+)
│   ├── github/                ← GitHub operations skill
│   ├── weather/               ← Weather query skill
│   ├── slack/                 ← Slack operations skill
│   └── ...more skills
│
├── 📁 ui/                     ← 🖥️ Frontend UI (Lit Web Components)
├── 📁 apps/                   ← 📱 Native apps
│   ├── ios/                   ← iOS (Swift)
│   ├── macos/                 ← macOS (Swift)
│   └── android/               ← Android (Kotlin)
│
├── 📁 docs/                   ← 📚 Documentation
├── 📁 scripts/                ← 🛠️ Build/utility scripts
├── 📁 test/                   ← 🧪 Test helpers
├── package.json               ← Project configuration
├── tsconfig.json              ← TypeScript configuration
└── pnpm-workspace.yaml        ← Monorepo workspace configuration
```

---

## 5. Core Architecture: Hexagonal + Plugin System

### 5.1 Architecture Overview

OpenClaw uses **Hexagonal Architecture** (also called **Ports & Adapters Architecture**).

#### What is Hexagonal Architecture?

```mermaid
graph TB
    subgraph "External World - Inbound Ports"
        WA[WhatsApp<br>Adapter]
        TG[Telegram<br>Adapter]
        DC[Discord<br>Adapter]
        SL[Slack<br>Adapter]
        WEB[Web<br>Adapter]
    end

    subgraph "Core Business Logic"
        RT[Routing Engine]
        AG[Agent Executor]
        SM[Session Manager]
        MM[Memory Manager]
    end

    subgraph "External World - Outbound Ports"
        OAI[OpenAI<br>Adapter]
        ANT[Anthropic<br>Adapter]
        GEM[Gemini<br>Adapter]
        DB[(SQLite Vec<br>Vector DB)]
        FS[(File System<br>Session Store)]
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

**Core Idea**:
- **Core logic** doesn't depend on any external service
- External services connect through **adapters**
- Want to swap WhatsApp? Just swap the adapter
- Want to add a new AI model? Write a new Provider adapter

### 5.2 Layered Architecture

```
┌─────────────────────────────────────────────────┐
│                    CLI Layer                      │ ← User interaction
│  (Commander.js / TUI)                           │
├─────────────────────────────────────────────────┤
│                 Gateway Layer                     │ ← HTTP/WebSocket server
│  (Express + ws)                                 │
├─────────────────────────────────────────────────┤
│            Channel Adapter Layer                  │ ← Platform integration
│  (Discord / Telegram / Slack / WhatsApp / ...)  │
├─────────────────────────────────────────────────┤
│                Routing Layer                      │ ← Message dispatch
│  (resolve-route / bindings / session-key)       │
├─────────────────────────────────────────────────┤
│            Agent Execution Layer                  │ ← AI reasoning
│  (pi-embedded-runner / tools / skills)          │
├─────────────────────────────────────────────────┤
│                Plugin Layer                       │ ← Extensibility
│  (hooks / plugins / extensions)                 │
├─────────────────────────────────────────────────┤
│            Infrastructure Layer                   │ ← Foundation services
│  (config / security / memory / sessions / infra)│
└─────────────────────────────────────────────────┘
```

---

## 6. Data Flow: A Message's Complete Journey

Let's trace a WhatsApp message from sending to receiving a reply:

```mermaid
sequenceDiagram
    participant U as 👤 User (WhatsApp)
    participant WA as 📱 WhatsApp Adapter
    participant GW as 🏢 Gateway
    participant HK as 🪝 Hooks
    participant RT as 🔀 Router
    participant AG as 🤖 Agent
    participant LLM as 🧠 LLM (Claude/GPT)
    participant MEM as 💾 Memory
    participant SS as 📝 Session Store

    U->>WA: Send "What's the weather tomorrow?"
    WA->>WA: Normalize message format
    WA->>GW: Pass normalized message

    GW->>HK: Trigger message_received hook
    HK-->>GW: Hook processing complete

    GW->>RT: Resolve route (who handles this?)
    RT->>RT: Match binding rules
    RT-->>GW: Return agentId + sessionKey

    GW->>SS: Load session history
    SS-->>GW: Return historical messages

    GW->>HK: Trigger before_agent_start hook
    GW->>AG: Start Agent execution

    AG->>MEM: Search relevant memories
    MEM-->>AG: Return memory context

    AG->>HK: Trigger before_model_resolve hook
    AG->>LLM: Send prompt + history + context
    LLM-->>AG: Return reply + tool calls

    AG->>AG: Execute tools (e.g., weather query)
    AG->>HK: Trigger after_tool_call hook

    AG->>LLM: Send tool results
    LLM-->>AG: Return final reply

    AG->>SS: Save session
    AG->>HK: Trigger agent_end hook

    AG-->>GW: Return reply text
    GW->>HK: Trigger message_sending hook
    GW->>WA: Send reply via WhatsApp
    WA->>U: "Tomorrow: Sunny, 77°F..."
    GW->>HK: Trigger message_sent hook
```

### Key Takeaways

1. **Normalization**: Each platform has different message formats; adapters convert to a unified format
2. **Routing Decision**: Based on sender, channel, group, etc., the system decides which Agent handles the message
3. **Hook Interception**: Nearly every step has hooks — plugins can intervene anywhere
4. **Tool Loop**: The Agent may call multiple tools before producing a final reply
5. **Session Persistence**: All conversations are saved to disk

---

## 7. Design Patterns In Detail

### 7.1 Adapter Pattern ⭐ Most Critical

**Where Used**: Channel system, AI Provider system

**Plain English**: Like a universal power adapter — different phones have different charging ports, but your power bank has one output. The adapter is the converter.

```mermaid
graph LR
    subgraph "Different APIs"
        A1["Discord API<br>JSON + WebSocket"]
        A2["Telegram API<br>HTTP Long Polling"]
        A3["WhatsApp API<br>WebSocket + Protobuf"]
    end

    subgraph "Adapter Layer"
        AD1[Discord Adapter]
        AD2[Telegram Adapter]
        AD3[WhatsApp Adapter]
    end

    subgraph "Unified Interface"
        UI[ChannelPlugin Interface]
    end

    A1 --> AD1 --> UI
    A2 --> AD2 --> UI
    A3 --> AD3 --> UI
```

**In Code** (`src/channels/plugins/types.plugin.ts`):

```typescript
// Every channel plugin must implement this interface
type ChannelPlugin = {
  id: ChannelId;           // "discord" | "telegram" | ...
  meta: ChannelMeta;       // Name, icon, metadata
  capabilities: ChannelCapabilities;  // Supported features

  // Optional adapters — not every platform supports all features
  outbound?: ChannelOutboundAdapter;    // Send messages
  messaging?: ChannelMessagingAdapter;  // Message handling
  threading?: ChannelThreadingAdapter;  // Thread support
  groups?: ChannelGroupAdapter;         // Group management
  security?: ChannelSecurityAdapter;    // Security policies
  // ...20+ more adapter types
};
```

### 7.2 Registry Pattern

**Where Used**: Plugin system, channel management

**Plain English**: Like a phone book — register all contacts (plugins/channels) in one place, look them up when needed.

```typescript
// Plugin Registry (simplified)
type PluginRegistry = {
  plugins: PluginRecord[];       // All registered plugins
  tools: ToolRegistration[];     // All tools
  hooks: HookRegistration[];     // All hooks
  channels: ChannelRegistration[];  // All channels
  providers: ProviderRegistration[]; // All AI providers
};
```

```mermaid
graph TB
    subgraph "Plugin Registry"
        R[Registry]
    end

    P1[Discord Plugin] -->|register| R
    P2[Telegram Plugin] -->|register| R
    P3[Memory Plugin] -->|register| R
    P4[Voice Plugin] -->|register| R

    R -->|lookup| GW[Gateway uses them]
```

### 7.3 Observer / Pub-Sub Pattern

**Where Used**: Hook system, Agent events

**Plain English**: Like subscribing to a YouTube channel — you follow certain events, and get notified when they happen.

```mermaid
graph TB
    E["Event: message_received"] --> H1["Hook 1: Log it"]
    E --> H2["Hook 2: Content filter"]
    E --> H3["Hook 3: Auto-translate"]
```

```typescript
// Register a hook (subscribe to an event)
api.on("message_received", async (event, ctx) => {
  console.log(`Message received: ${event.content}`);
});

// When a message arrives, all subscribers are notified
```

### 7.4 Strategy Pattern

**Where Used**: Authentication system, routing strategies, DM policies

**Plain English**: Same problem, different strategies. Like getting to work by car, subway, or bike.

```typescript
// AI Provider auth — same "authenticate" action, different strategies
type ProviderAuthMethod = {
  id: string;        // "oauth" | "api_key" | "device_code"
  kind: ProviderAuthKind;
  run: (ctx) => Promise<ProviderAuthResult>;  // Each strategy's implementation
};

// OpenAI uses API Key strategy
// Anthropic uses OAuth strategy
// Google uses Device Code strategy
```

### 7.5 Middleware Pattern

**Where Used**: Hook system

**Plain English**: Like a factory assembly line — messages pass through processing stations, each can inspect, modify, or block.

```mermaid
graph LR
    MSG[Message] --> M1["Middleware 1<br>Logging"]
    M1 --> M2["Middleware 2<br>Content Safety"]
    M2 --> M3["Middleware 3<br>Formatting"]
    M3 --> AGENT[Agent Processing]
```

```typescript
// Hook Runner implements two types of middleware:

// 1. Parallel execution (hooks that don't modify data)
async function runVoidHook(hookName, event, ctx) {
  const hooks = getHooksForName(registry, hookName);
  await Promise.all(hooks.map(h => h.handler(event, ctx)));
}

// 2. Sequential execution (hooks that can modify data, sorted by priority)
async function runModifyingHook(hookName, event, ctx, merge) {
  const hooks = getHooksForName(registry, hookName); // sorted by priority
  let result;
  for (const hook of hooks) {
    const next = await hook.handler(event, ctx);
    result = merge(result, next);  // merge results
  }
  return result;
}
```

### 7.6 Factory Pattern

**Where Used**: Plugin creation, tool creation

**Plain English**: A factory produces different products based on your needs.

```typescript
// Tool Factory — dynamically creates tools based on context
type OpenClawPluginToolFactory = (
  ctx: OpenClawPluginToolContext,
) => AnyAgentTool | AnyAgentTool[] | null;

// Usage example:
// WhatsApp plugin registers a login tool factory
agentTools: () => [createLoginTool()]
```

### 7.7 Chain of Responsibility

**Where Used**: Route resolution

**Plain English**: A request passes down a chain, each handler decides if it can handle it.

```mermaid
graph TD
    MSG[Message Received] --> C1{"Exact match<br>sender ID?"}
    C1 -->|Match| R1[Use this Agent]
    C1 -->|No match| C2{"Match<br>parent thread?"}
    C2 -->|Match| R2[Use this Agent]
    C2 -->|No match| C3{"Match Discord<br>guild + roles?"}
    C3 -->|Match| R3[Use this Agent]
    C3 -->|No match| C4{"Match<br>team/guild?"}
    C4 -->|Match| R4[Use this Agent]
    C4 -->|No match| C5{"Match<br>account?"}
    C5 -->|Match| R5[Use this Agent]
    C5 -->|No match| C6{"Match<br>channel?"}
    C6 -->|Match| R6[Use this Agent]
    C6 -->|No match| R7[Use default Agent]
```

### 7.8 More Patterns at a Glance

| Pattern | Location | Description |
|---------|----------|-------------|
| **Singleton** | Plugin Registry | One global registry instance |
| **Builder** | Config construction | Step-by-step build complex config objects |
| **State Machine** | Session lifecycle | Sessions have multiple state transitions |
| **Decorator** | Hook system | Hooks add behavior without modifying core code |
| **Template Method** | Agent execution | Fixed execution flow, customizable steps |
| **Composition** | Config includes | Configs can combine multiple files |

---

## 8. Channel System

### 8.1 Channel Plugin Structure

Every channel is an extension that follows a fixed file structure:

```
extensions/discord/
├── package.json              ← npm package config
├── openclaw.plugin.json      ← Plugin manifest (declares ID, channels, etc.)
├── index.ts                  ← Entry file (registers the plugin)
└── src/
    ├── channel.ts            ← ChannelPlugin implementation ⭐
    ├── monitor.ts            ← Inbound message listener
    ├── send.ts               ← Outbound message sender
    ├── accounts.ts           ← Account configuration management
    ├── runtime.ts            ← Runtime setup
    └── thread-bindings.ts    ← Thread → session mapping
```

### 8.2 ChannelPlugin Interface Breakdown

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

### 8.3 Channel Registration Flow

```mermaid
sequenceDiagram
    participant EXT as Extension (index.ts)
    participant API as OpenClawPluginApi
    participant REG as Plugin Registry
    participant GW as Gateway

    EXT->>API: register(api) is called
    EXT->>API: api.registerChannel({ plugin: discordPlugin })
    API->>REG: Add to channels list
    GW->>REG: Query all registered channels at startup
    GW->>GW: Start listeners for each enabled channel
```

### 8.4 Real Code Example (Discord)

```typescript
// extensions/discord/index.ts — entry file
export default {
  id: "discord",
  name: "Discord",
  register(api: OpenClawPluginApi) {
    setDiscordRuntime(api.runtime);              // Set runtime
    api.registerChannel({ plugin: discordPlugin }); // Register channel
    registerDiscordSubagentHooks(api);            // Register hooks
  },
};

// extensions/discord/src/channel.ts — channel implementation (simplified)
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
    textChunkLimit: 2000,  // Discord message character limit
    sendText: async ({ to, text }) => {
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

## 9. Plugin System

### 9.1 The Core Plugin API

```mermaid
graph TB
    subgraph OpenClawPluginApi
        RT[registerTool<br>Register tools]
        RH[registerHook<br>Register hooks]
        RC[registerChannel<br>Register channels]
        RP[registerProvider<br>Register AI providers]
        RS[registerService<br>Register background services]
        RHR[registerHttpRoute<br>Register HTTP routes]
        RGM[registerGatewayMethod<br>Register Gateway methods]
        RCM[registerCommand<br>Register custom commands]
        RCL[registerCli<br>Register CLI commands]
    end

    Plugin --> RT
    Plugin --> RH
    Plugin --> RC
    Plugin --> RP
    Plugin --> RS
    Plugin --> RHR
    Plugin --> RGM
    Plugin --> RCM
    Plugin --> RCL
```

### 9.2 Plugin Definition

```typescript
// The basic structure of a plugin
type OpenClawPluginDefinition = {
  id?: string;            // Unique identifier
  name?: string;          // Display name
  description?: string;   // Description
  version?: string;       // Version
  kind?: "memory";        // Special type (e.g., memory plugin)
  configSchema?: Schema;  // Config validation rules

  // Registration phase — declare what the plugin provides
  register?: (api: OpenClawPluginApi) => void;

  // Activation phase — start background tasks etc.
  activate?: (api: OpenClawPluginApi) => void;
};
```

### 9.3 Plugin Manifest

Every plugin needs an `openclaw.plugin.json`:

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

### 9.4 Plugin Loading Flow

```mermaid
flowchart TD
    A[Gateway Starts] --> B[Scan plugin directories]
    B --> C[Load openclaw.plugin.json]
    C --> D{Plugin enabled?}
    D -->|No| E[Skip]
    D -->|Yes| F[Validate config]
    F --> G[Call register function]
    G --> H[Register tools/hooks/channels/providers]
    H --> I[Call activate function]
    I --> J[Start background services]
    J --> K[Plugin Ready]
```

### 9.5 Plugin Sources

```
Plugin Sources (by priority):
├── 📦 bundled   — Built-in plugins (in extensions/ directory)
├── 🌍 global    — Globally installed npm plugins
├── 📂 workspace — Local workspace plugins
└── ⚙️ config    — Plugins specified in config file
```

---

## 10. Hook System

### 10.1 Complete Hook Lifecycle

```mermaid
graph TB
    subgraph "Gateway-Level Hooks"
        GS["gateway_start<br>Gateway started"]
        GE["gateway_stop<br>Gateway stopping"]
    end

    subgraph "Message-Level Hooks"
        MR["message_received<br>Message arrived"]
        MS["message_sending<br>About to send"]
        MST["message_sent<br>Send complete"]
    end

    subgraph "Agent-Level Hooks"
        BMR["before_model_resolve<br>Before model selection"]
        BPB["before_prompt_build<br>Before building prompt"]
        BAS["before_agent_start<br>Before agent starts"]
        LI["llm_input<br>LLM input"]
        LO["llm_output<br>LLM output"]
        AE["agent_end<br>Agent finished"]
    end

    subgraph "Tool-Level Hooks"
        BTC["before_tool_call<br>Before tool execution"]
        ATC["after_tool_call<br>After tool execution"]
        TRP["tool_result_persist<br>Tool result persistence"]
    end

    subgraph "Session-Level Hooks"
        SS["session_start<br>Session began"]
        SE["session_end<br>Session ended"]
        BC["before_compaction<br>Before compaction"]
        AC["after_compaction<br>After compaction"]
        BR["before_reset<br>Before reset"]
    end

    subgraph "Sub-Agent Hooks"
        SAS["subagent_spawning<br>Spawning sub-agent"]
        SAD["subagent_delivery_target<br>Sub-agent target"]
        SAP["subagent_spawned<br>Sub-agent spawned"]
        SAE["subagent_ended<br>Sub-agent ended"]
    end
```

### 10.2 Two Types of Hook Execution

```mermaid
graph TB
    subgraph "Void Hook (Fire-and-Forget)"
        V1[Hook A] & V2[Hook B] & V3[Hook C]
        V1 & V2 & V3 -->|parallel| VR[Done]
    end

    subgraph "Modifying Hook (Data-Changing)"
        M1["Hook A<br>Priority: 100"] --> M2["Hook B<br>Priority: 50"]
        M2 --> M3["Hook C<br>Priority: 10"]
        M3 --> MR[Merged Result]
    end
```

- **Void Hook**: Notify only, don't modify data. All handlers run in parallel.
- **Modifying Hook**: Can modify data. Run sequentially by priority, highest first.

### 10.3 Usage Examples

```typescript
// Register a modifying hook — inject context before Agent starts
api.on("before_prompt_build", async (event, ctx) => {
  return {
    prependContext: "Current time: " + new Date().toISOString(),
  };
}, { priority: 50 });

// Register a notification hook — log all tool calls
api.on("after_tool_call", async (event, ctx) => {
  console.log(`Tool ${event.toolName} completed in ${event.durationMs}ms`);
});

// Register an interception hook — block dangerous tool calls
api.on("before_tool_call", async (event, ctx) => {
  if (event.toolName === "delete_all_data") {
    return { block: true, blockReason: "Dangerous operation blocked" };
  }
});
```

---

## 11. Skills System

### 11.1 What is a Skill?

Skill = A capability expansion pack for an AI Agent. Each skill is a Markdown file that describes what the Agent can do and how.

```
📁 skills/weather/
└── SKILL.md          ← Skill definition file
```

### 11.2 SKILL.md Structure

```markdown
---
name: weather
description: "Query weather information"
metadata:
  openclaw:
    emoji: "🌤️"
    requires:
      bins: ["curl"]                  ← Required system commands
      env: ["WEATHER_API_KEY"]        ← Required environment variables
    install:
      - id: brew
        kind: brew
        formula: curl
---

# Weather Skill

You can query weather information worldwide...

## Usage
...
```

### 11.3 Skill Loading Flow

```mermaid
flowchart TD
    A[Agent Starts] --> B[Scan skill directories]
    B --> C[Parse SKILL.md frontmatter]
    C --> D{"Environment satisfied?<br>bins/env check"}
    D -->|No| E[Skip this skill]
    D -->|Yes| F[Register as Agent tool]
    F --> G[Agent can use this skill]
```

### 11.4 Progressive Disclosure Design

```
SKILL.md          ← Always loaded (brief overview, <50 lines)
├── compiler.md   ← Loaded on-demand (detailed specification)
├── examples/     ← Loaded on-demand (usage examples)
├── lib/          ← Executed on-demand (script library)
└── guidance/     ← Loaded on-demand (implementation hints)
```

This follows the **Progressive Disclosure** principle: give the Agent minimal info first, load more when needed.

---

## 12. Routing System

### 12.1 What is Routing?

When a message comes in, the system needs to decide:
- Which **Agent** handles it?
- Which **session** does it belong to?

### 12.2 Session Key

```
Format: [agent:<agentId>:]<scope>:<target>
Example: agent:code:peer:telegram:123456

agent:code      → Use the Agent named "code"
peer            → Separate sessions by sender
telegram:123456 → From Telegram user 123456
```

### 12.3 Route Matching Priority

```
Priority from highest to lowest:
1. binding.peer        → Exact match on sender ID
2. binding.peer.parent → Match the thread parent
3. binding.guild+roles → Match Discord guild + roles
4. binding.guild       → Match Discord guild
5. binding.team        → Match Teams team
6. binding.account     → Match account
7. binding.channel     → Match channel
8. default             → Use default Agent
```

### 12.4 Binding Configuration Example

```yaml
# Binding rules in config file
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

## 13. Session Management

### 13.1 Session Storage

```
~/.openclaw/sessions/
├── agent:default:peer:telegram:123456/
│   └── main.json        ← Session data (message history)
├── agent:code:peer:discord:789012/
│   └── main.json
└── ...
```

### 13.2 Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: First message
    Created --> Active: Session established
    Active --> Active: Ongoing conversation
    Active --> Compacting: Too many messages
    Compacting --> Active: Compaction done
    Active --> Reset: /new or /reset
    Reset --> Created: Start fresh
    Active --> Expired: Long inactivity
    Expired --> [*]
```

### 13.3 Session Compaction

When conversations get too long, the system auto-compresses old messages:

```
Before compaction:
[System] + [User1] + [Assistant1] + [User2] + [Assistant2] + ... + [User100] + [Assistant100]
                    ↓ compaction
After compaction:
[System] + [Summary: Previously discussed...] + [User99] + [Assistant99] + [User100] + [Assistant100]
```

### 13.4 Session Scopes

| Mode | Description | Use Case |
|------|-------------|----------|
| `per-sender` | Each sender gets their own session | Multiple users sharing one Bot |
| `global` | Everyone shares one session | Single user |

---

## 14. Configuration System

### 14.1 Config File Location

```
~/.openclaw/config.yaml    ← Main config file (YAML format)
```

### 14.2 Configuration Structure Overview

```yaml
# Gateway config
gateway:
  port: 18789
  bind: "loopback"      # Allow only local connections
  auth:
    token: "your-secret-token"

# Agent config
agents:
  - id: "default"
    model: "claude-sonnet-4-20250514"
    skills: ["github", "weather"]

# Channel config
channels:
  telegram:
    accounts:
      default:
        token: "env:TELEGRAM_BOT_TOKEN"   # Read from env var
        dm:
          policy: "allowlist"
          allowFrom: ["123456789"]
  discord:
    accounts:
      default:
        token: "env:DISCORD_BOT_TOKEN"

# Model providers
models:
  anthropic:
    apiKey: "env:ANTHROPIC_API_KEY"
  openai:
    apiKey: "env:OPENAI_API_KEY"

# Plugins
plugins:
  entries:
    memory-lancedb:
      enabled: true
```

### 14.3 Special Config Features

| Feature | Description |
|---------|-------------|
| `env:` prefix | Read sensitive values from environment variables |
| `includes:` | Compose multiple config files |
| Hot reload | Changes take effect automatically after saving |
| Zod validation | Type and range validation for config values |
| Migration | Auto-upgrade old config formats |

---

## 15. Security Model

### 15.1 Multi-Layer Security

```mermaid
graph TB
    subgraph "Layer 1: Gateway Auth"
        AUTH[Token/Password Auth]
        RATE[IP Rate Limiting]
        PAIR[Device Pairing]
    end

    subgraph "Layer 2: Channel Security"
        AL[Sender Allowlist]
        DM[DM Policy Control]
        MG[Mention Gating]
    end

    subgraph "Layer 3: Agent Security"
        TA[Tool Access Control]
        EA[Execution Approval]
        SB[Sandbox Execution]
    end

    subgraph "Layer 4: Audit"
        LOG[Operation Logs]
        AUDIT[Audit Trail]
    end

    AUTH --> AL --> TA --> LOG
    RATE --> DM --> EA --> AUDIT
    PAIR --> MG --> SB
```

### 15.2 DM Policies

| Policy | Description |
|--------|-------------|
| `pairing` | Must verify identity through pairing first |
| `allowlist` | Only allow users on the allowlist |
| `open` | Allow everyone (not recommended) |
| `disabled` | Disable DMs |

### 15.3 Tool Security

```typescript
// Dangerous tool marking
type ToolPolicy = {
  allow?: string[];    // Users allowed to use
  deny?: string[];     // Users blocked from using
  gating?: "owner-only" | "allowlist" | "open";
};
```

---

## 16. Gateway Server

### 16.1 Gateway Startup Flow

```mermaid
flowchart TD
    A[Gateway Starts] --> B[Load Configuration]
    B --> C[Migrate Legacy Config]
    C --> D[Load Plugins]
    D --> E[Register Channels/Tools/Hooks]
    E --> F[Start HTTP Server]
    F --> G[Start WebSocket Server]
    G --> H[Initialize Channel Connections]
    H --> I[Start Heartbeat Monitor]
    I --> J[Start Cron Jobs]
    J --> K[Trigger gateway_start Hook]
    K --> L["Gateway Ready ✅"]
```

### 16.2 Gateway Protocol

The Gateway uses WebSocket for real-time communication:

```typescript
// Request frame
type RequestFrame = {
  type: "request";
  id: string;       // Request ID
  method: string;   // e.g., "chat.send"
  params: any;      // Parameters
};

// Response frame
type ResponseFrame = {
  type: "response";
  id: string;       // Corresponding request ID
  result?: any;     // Success result
  error?: ErrorShape; // Error info
};

// Event frame
type EventFrame = {
  type: "event";
  event: string;    // Event name
  data: any;        // Event data
};
```

### 16.3 Gateway RPC Methods

| Method Group | Example | Description |
|-------------|---------|-------------|
| `chat.*` | `chat.send` | Send/manage chat messages |
| `agent.*` | `agent.create` | Manage AI Agents |
| `channels.*` | `channels.status` | Manage messaging channels |
| `sessions.*` | `sessions.list` | Manage sessions |
| `config.*` | `config.get` | Read/write configuration |
| `models.*` | `models.list` | List available models |
| `skills.*` | `skills.list` | Manage skills |

---

## 17. AI Provider Abstraction

### 17.1 Provider Interface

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

### 17.2 Authentication Methods

| Method | Description | Use Case |
|--------|-------------|----------|
| `api_key` | API key | OpenAI etc. |
| `oauth` | OAuth 2.0 | Anthropic Pro/Max |
| `device_code` | Device code auth | Google Gemini |
| `token` | Bearer Token | Custom services |

### 17.3 Model Failover

```mermaid
graph TD
    A["Try preferred model<br>Claude Opus"] --> B{Success?}
    B -->|Yes| C[Return result]
    B -->|No| D["Try fallback<br>Claude Sonnet"]
    D --> E{Success?}
    E -->|Yes| C
    E -->|No| F["Try third choice<br>GPT-4"]
    F --> G{Success?}
    G -->|Yes| C
    G -->|No| H[Report error]
```

---

## 18. Build and Deployment

### 18.1 Build Pipeline

```mermaid
flowchart LR
    A["TypeScript<br>Source"] --> B["tsdown<br>Bundle"]
    B --> C["JavaScript<br>ESM Modules"]
    C --> D["dist/ directory"]

    E["UI Source<br>Lit Components"] --> F["Vite<br>Bundle"]
    F --> G["Static Assets"]
    G --> D
```

### 18.2 Deployment Options

| Method | Command | Description |
|--------|---------|-------------|
| **npm global install** | `npm install -g openclaw` | Most common |
| **Docker** | `docker run openclaw` | Containerized deployment |
| **From source** | `pnpm build && node dist/` | For developers |
| **Native apps** | iOS/macOS/Android | Mobile platforms |

### 18.3 Monorepo Structure

```yaml
# pnpm-workspace.yaml
packages:
  - .              # Main package
  - ui             # Frontend UI
  - packages/*     # Sub-packages
  - extensions/*   # Extension plugins
```

---

## 19. Testing Strategy

### 19.1 Test Pyramid

```
        /  Live Tests  \          ← Real API calls
       / Docker Tests   \         ← Containerized integration
      /   E2E Tests      \        ← End-to-end tests
     /   Unit Tests       \       ← Unit tests (most)
    /_____________________\
```

### 19.2 Test Configuration

| Type | Config File | Trigger |
|------|------------|---------|
| Unit tests | `vitest.unit.config.ts` | `pnpm test:fast` |
| E2E tests | `vitest.e2e.config.ts` | `pnpm test:e2e` |
| Live tests | `vitest.live.config.ts` | `pnpm test:live` |
| Docker tests | Scripts | `pnpm test:docker:all` |

### 19.3 Test Scale

- **1,281+ test files**
- Coverage targets: 70% lines/functions, 55% branches

---

## 20. How to Vibe-Code a Similar Project

### 20.1 Core Concept Checklist

If you want to vibe-code (have AI write code for you) a similar project, you need to understand these concepts:

```
Must-understand concepts (learn in order):
├── Layer 1: Fundamentals
│   ├── TypeScript basic syntax
│   ├── Node.js async programming (async/await)
│   ├── ES Modules (import/export)
│   └── npm/pnpm package management
│
├── Layer 2: Architecture Concepts
│   ├── Adapter Pattern (most critical!)
│   ├── Plugin Architecture
│   ├── Registry Pattern
│   ├── Hooks / Middleware
│   └── Event-Driven Programming
│
├── Layer 3: Platform Knowledge
│   ├── WebSocket communication
│   ├── HTTP/REST APIs
│   ├── Bot API basics for each platform
│   └── OAuth authentication flow
│
└── Layer 4: AI-Specific
    ├── LLM API calls (OpenAI/Anthropic)
    ├── Tool Calling
    ├── Session Management
    └── Vector Embeddings (memory system)
```

### 20.2 Prompt Framework for Vibe Coding

```
I want to build a multi-platform AI chat assistant. Help me:

1. Create a Gateway server
   - Use Express for HTTP
   - Use ws for WebSocket

2. Design a ChannelPlugin interface
   - Each messaging platform implements this interface
   - Include send/receive/configure methods

3. Implement a Plugin Registry
   - Plugins can register channels, tools, hooks
   - Support dynamic loading

4. Add message routing
   - Route to different Agents based on sender/channel/group
   - Use Session Keys for session management

5. Connect AI Providers
   - Use Adapter Pattern to support multiple LLMs
   - Support tool-calling loops
```

### 20.3 Phased Build Guide

```mermaid
graph TD
    P1["Phase 1: MVP<br>1 channel + 1 LLM"] --> P2["Phase 2: Multi-channel<br>Add adapter pattern"]
    P2 --> P3["Phase 3: Plugin system<br>Extensible architecture"]
    P3 --> P4["Phase 4: Hook system<br>Lifecycle management"]
    P4 --> P5["Phase 5: Full features<br>Memory/Security/TUI"]

    style P1 fill:#90EE90
    style P2 fill:#87CEEB
    style P3 fill:#DDA0DD
    style P4 fill:#F0E68C
    style P5 fill:#FFA07A
```

**Phase 1 (1-2 days)**:
- A simple HTTP server
- Connect one LLM API (e.g., OpenAI)
- One Telegram Bot channel

**Phase 2 (2-3 days)**:
- Define `ChannelPlugin` interface
- Refactor Telegram into an adapter
- Add a second channel (e.g., Discord)

**Phase 3 (3-5 days)**:
- Implement a Plugin Registry
- Load channels as plugins
- Support config files

**Phase 4 (3-5 days)**:
- Add Hook system
- Implement message routing
- Add session management

**Phase 5 (ongoing iteration)**:
- Memory system
- Security controls
- TUI interface
- More channels and tools

---

## Summary: Key Takeaways

| Dimension | OpenClaw's Choice | Why |
|-----------|------------------|-----|
| Architecture | Hexagonal + Plugins | Highly extensible, stable core |
| Language | TypeScript | Type safety + rich ecosystem |
| Communication | WebSocket + HTTP | Real-time + compatibility |
| Extension | Plugins + Hooks | Extend without changing core code |
| Storage | File system + SQLite | Simple, no DB server needed |
| Security | Multi-layer protection | Personal data must be protected |
| Testing | 4-layer strategy | Reliability first |

> **Remember**: You don't need to understand everything at once. Start with "A Message's Journey" (Chapter 6) to understand how data flows, then dive into each subsystem as needed.

---

*This document was auto-generated based on OpenClaw codebase analysis. Last updated: 2026-02-26*
