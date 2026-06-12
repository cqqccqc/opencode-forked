# OpenCode 核心源码教学素材

本文档从 OpenCode 项目核心源码中提取关键代码片段和架构说明，适合用于教学和理解 AI 编程助手的内部实现。

---

## 目录

1. [项目入口和启动](#1-项目入口和启动)
2. [LLM Provider 抽象](#2-llm-provider-抽象)
3. [工具系统](#3-工具系统)
4. [Session 管理](#4-session-管理)
5. [Agent 系统](#5-agent-系统)
6. [权限系统](#6-权限系统)
7. [TUI 架构](#7-tui-架构)
8. [配置系统](#8-配置系统)

---

## 1. 项目入口和启动

### 1.1 CLI 入口结构

OpenCode 使用 `yargs` 构建 CLI，所有命令通过统一的入口文件注册：

```typescript
// packages/opencode/src/index.ts (简化版)
import yargs from "yargs"

const cli = yargs(args)
  .scriptName("opencode")
  .wrap(100)
  .help("help", "show help")
  .version("version", "show version number", InstallationVersion)
  // 全局选项
  .option("print-logs", { describe: "print logs to stderr", type: "boolean" })
  .option("log-level", { describe: "log level", type: "string" })
  .option("pure", { describe: "run without external plugins", type: "boolean" })
  // 注册所有命令
  .command(RunCommand)
  .command(GenerateCommand)
  .command(AgentCommand)
  .command(SessionCommand)
  // ... 更多命令
```

**关键概念：**
- **命令模式**：每个功能作为独立命令模块
- **中间件**：在命令执行前设置环境变量和全局状态
- **统一错误处理**：通过 `fail` 回调处理参数错误

### 1.2 启动流程

```
┌─────────────┐
│  CLI 入口    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 环境初始化   │ ← 设置 OPENCODE_PID, AGENT 等环境变量
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 命令解析     │ ← yargs 解析命令和参数
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ 命令执行     │ ← 调用对应命令的 handler
└─────────────┘
```

---

## 2. LLM Provider 抽象

### 2.1 Provider 定义接口

OpenCode 抽象了不同的 LLM Provider（Anthropic、OpenAI、Google 等），通过统一接口访问：

```typescript
// packages/llm/src/provider.ts (简化版)
export interface Definition<Factory extends ModelFactory> {
  readonly id: ProviderID        // provider 唯一标识
  readonly model: Factory        // 模型工厂函数
  readonly apis?: Record<string, AnyModelFactory>  // 多 API 支持
}

// 使用示例
const provider = make({
  id: "anthropic",
  model: (id, options) => new Model({ /* ... */ })
})
```

### 2.2 LLM 请求核心

LLM 模块负责统一不同 Provider 的消息格式和 streaming 处理：

```typescript
// packages/llm/src/llm.ts (核心结构简化)
export class LLMRequest {
  constructor(readonly input: {
    readonly model: Model
    readonly system: SystemPart[]
    readonly messages: Message[]
    readonly tools: ToolDefinition[]
    readonly toolChoice?: ToolChoice
    readonly generation: GenerationOptions
  }) {}
}

// 请求输入（简化后的用户友好接口）
export type RequestInput = {
  readonly system?: string
  readonly prompt?: string
  readonly messages?: Message[]
  readonly tools?: ToolDefinition[]
  readonly toolChoice?: ToolChoiceInput
  readonly generation?: GenerationOptions.Input
}
```

### 2.3 消息格式转换

不同 Provider 有不同的消息格式，OpenCode 通过统一的消息类型抽象：

```typescript
// 消息类型（简化）
type Message = 
  | { role: "user"; content: ContentPart[] }
  | { role: "assistant"; content: ContentPart[] }
  | { role: "system"; content: string }

type ContentPart =
  | { type: "text"; text: string }
  | { type: "image"; url: string }
  | { type: "tool-use"; id: string; name: string; input: unknown }
  | { type: "tool-result"; toolUseId: string; content: string }
```

### 2.4 Streaming 处理

LLM 响应通过 SSE 流式传输，核心处理逻辑：

```typescript
// Streaming 处理伪代码
export const stream = (request: LLMRequest) =>
  Effect.gen(function* () {
    const client = yield* getClient(request.model)
    
    // 建立连接
    const response = yield* client.stream(request)
    
    // 解析流式响应
    for await (const chunk of response) {
      if (chunk.type === "content-block-delta") {
        yield* emitTextDelta(chunk.delta.text)
      } else if (chunk.type === "tool-use") {
        yield* emitToolCall(chunk)
      }
    }
  })
```

---

## 3. 工具系统

### 3.1 工具定义接口

工具是 LLM 与外部系统交互的桥梁，通过类型安全的 Schema 定义：

```typescript
// packages/llm/src/tool.ts (简化版)
export interface Tool<Parameters, Success> {
  readonly description: string
  readonly parameters: ToolSchema<Parameters>    // 输入参数 Schema
  readonly success: ToolSchema<Success>        // 输出 Schema
  readonly execute?: (params: Parameters) => Effect<Success, ToolFailure>
  readonly toModelOutput?: (input, output) => ToolContent[]
}

// 工具 Schema 约束：必须是纯数据转换，不能有解码服务
export type ToolSchema<T> = Schema.Codec<T, any, never, never>
```

### 3.2 工具注册机制

工具通过 `ToolRegistry` 统一注册和管理：

```typescript
// packages/core/src/tool/registry.ts (简化版)
export interface Interface {
  readonly materialize: (permissions?: Ruleset) => Effect<Materialization>
  readonly register: (tools: Record<string, AnyTool>) => Effect<void>
}

// 注册流程
const registry = yield* ToolRegistry.Service
yield* registry.register({
  "bash": bashTool,
  "read": readTool,
  "edit": editTool
})

// 物化工具（应用权限过滤）
const materialized = yield* registry.materialize(permissions)
```

### 3.3 核心 Bash 工具实现

Bash 工具允许 LLM 执行 shell 命令，是最重要的核心工具：

```typescript
// packages/core/src/tool/bash.ts (简化版)
export const layer = Layer.effectDiscard(
  Effect.gen(function* () {
    const tools = yield* Tools.Service
    
    yield* tools.register({
      [name]: Tool.make({
        description: "执行 shell 命令",
        input: Schema.Struct({
          command: Schema.String,
          workdir: Schema.String.pipe(Schema.optional),
          timeout: PositiveInt.pipe(Schema.optional)
        }),
        output: Schema.Struct({
          command: Schema.String,
          exitCode: Schema.Number,
          output: Schema.String
        }),
        execute: (input) => Effect.gen(function* () {
          // 1. 权限检查
          yield* permission.assert({ action: "bash", resources: [input.command] })
          
          // 2. 执行命令
          const result = yield* appProcess.run(command, {
            timeout: Duration.millis(input.timeout ?? DEFAULT_TIMEOUT_MS),
            maxOutputBytes: MAX_CAPTURE_BYTES
          })
          
          // 3. 返回结果
          return {
            command: input.command,
            exitCode: result.exitCode,
            output: result.stdout
          }
        })
      })
    })
  })
)
```

### 3.4 Read/Edit 工具

文件操作工具的基础结构：

```typescript
// Read 工具（简化）
Tool.make({
  description: "读取文件内容",
  input: Schema.Struct({
    path: Schema.String,
    offset: Schema.Int.pipe(Schema.optional),
    limit: Schema.Int.pipe(Schema.optional)
  }),
  output: FileSystem.Content,
  execute: (input) => Effect.gen(function* () {
    const absolute = path.resolve(location.directory, input.path)
    const content = yield* fs.readFile(absolute)
    return content
  })
})

// Edit 工具（简化）
Tool.make({
  description: "替换文件中的文本",
  input: Schema.Struct({
    path: Schema.String,
    oldString: Schema.String,
    newString: Schema.String,
    replaceAll: Schema.Boolean.pipe(Schema.optional)
  }),
  output: Schema.Struct({
    replacements: Schema.Number,
    resource: Schema.String
  }),
  execute: (input) => Effect.gen(function* () {
    // 精确匹配替换逻辑
    const content = yield* fs.readFile(path)
    const replaced = input.replaceAll 
      ? content.replaceAll(input.oldString, input.newString)
      : content.replace(input.oldString, input.newString)
    yield* fs.writeFile(path, replaced)
    return { replacements: 1 }
  })
})
```

---

## 4. Session 管理

### 4.1 Session 数据结构

Session 是对话的核心持久化单元：

```typescript
// packages/core/src/session/schema.ts (简化版)
export class Info extends Schema.Class("SessionV2.Info")({
  id: ID,                              // session 唯一标识
  parentID: ID.pipe(Schema.optional),   // 父 session（用于分支）
  projectID: ProjectV2.ID,             // 所属项目
  agent: AgentV2.ID.pipe(Schema.optional),
  model: ModelV2.Ref.pipe(Schema.optional),
  cost: Schema.Finite,                 // 累计成本
  tokens: Schema.Struct({
    input: Schema.Finite,
    output: Schema.Finite,
    reasoning: Schema.Finite,
    cache: Schema.Struct({
      read: Schema.Finite,
      write: Schema.Finite
    })
  }),
  title: Schema.String,
  location: Location.Ref,              // 工作目录
  time: Schema.Struct({
    created: DateTimeUtcFromMillis,
    updated: DateTimeUtcFromMillis
  })
}) {}
```

### 4.2 消息类型系统

Session 中的消息通过 Tagged Union 实现类型安全：

```typescript
// packages/core/src/session/message.ts (简化版)
export class User extends Schema.Class("Session.Message.User")({
  type: Schema.Literal("user"),
  text: Schema.String,
  files: Schema.Array(FileAttachment),
  agents: Schema.Array(Schema.String)  // 提及的 agent
}) {}

export class Assistant extends Schema.Class("Session.Message.Assistant")({
  type: Schema.Literal("assistant"),
  agent: Schema.String,
  model: ModelV2.Ref,
  content: AssistantContent.pipe(Schema.Array),  // 文本/工具调用/推理
  finish: Schema.String.pipe(Schema.optional),   // 结束原因
  cost: Schema.Finite.pipe(Schema.optional),
  tokens: Schema.Struct({
    input: Schema.Finite,
    output: Schema.Finite,
    reasoning: Schema.Finite
  }).pipe(Schema.optional)
}) {}

export const Message = Schema.Union([
  User,
  Assistant,
  AgentSwitched,
  ModelSwitched,
  Compaction
]).pipe(Schema.toTaggedUnion("type"))
```

### 4.3 事件流架构

Session 的所有变更通过事件持久化：

```typescript
// packages/core/src/session/event.ts (简化版)
// 事件定义示例
export const Prompted = EventV2.define({
  type: "session.next.prompted",
  schema: {
    timestamp: DateTimeUtcFromMillis,
    sessionID: SessionSchema.ID,
    messageID: SessionMessageID.ID,
    prompt: Prompt,
    delivery: Schema.Literals(["steer", "queue"])
  }
})

export namespace Step {
  export const Started = EventV2.define({
    type: "session.next.step.started",
    schema: {
      timestamp: DateTimeUtcFromMillis,
      sessionID: SessionSchema.ID,
      assistantMessageID: SessionMessageID.ID,
      agent: Schema.String,
      model: ModelV2.Ref
    }
  })

  export const Ended = EventV2.define({
    type: "session.next.step.ended",
    schema: {
      timestamp: DateTimeUtcFromMillis,
      sessionID: SessionSchema.ID,
      assistantMessageID: SessionMessageID.ID,
      finish: Schema.String,
      cost: Schema.Finite,
      tokens: Schema.Struct({
        input: Schema.Finite,
        output: Schema.Finite,
        reasoning: Schema.Finite,
        cache: Schema.Struct({
          read: Schema.Finite,
          write: Schema.Finite
        })
      })
    }
  })
}

export namespace Tool {
  export const Called = EventV2.define({
    type: "session.next.tool.called",
    schema: {
      timestamp: DateTimeUtcFromMillis,
      sessionID: SessionSchema.ID,
      assistantMessageID: SessionMessageID.ID,
      callID: Schema.String,
      tool: Schema.String,
      input: Schema.Record(Schema.String, Schema.Unknown),
      provider: Schema.Struct({
        executed: Schema.Boolean
      })
    }
  })

  export const Success = EventV2.define({
    type: "session.next.tool.success",
    schema: {
      timestamp: DateTimeUtcFromMillis,
      sessionID: SessionSchema.ID,
      assistantMessageID: SessionMessageID.ID,
      callID: Schema.String,
      structured: Schema.Record(Schema.String, Schema.Any),
      content: Schema.Array(ToolContent),
      result: Schema.Unknown
    }
  })
}
```

### 4.4 运行协调器

Session 的执行通过 RunCoordinator 管理，确保同一时刻只有一个执行链：

```typescript
// packages/core/src/session/run-coordinator.ts (核心逻辑简化)
type Mode = "run" | "wake"
type Demand = { readonly _tag: "run" } | { readonly _tag: "wake"; readonly seq?: number }

export interface Coordinator<Key, A, E> {
  readonly run: (key: Key) => Effect.Effect<A, E>
  readonly wake: (key: Key, seq?: number) => Effect.Effect<void>
  readonly interrupt: (key: Key, seq?: number) => Effect.Effect<void>
}

// 执行状态机
// idle --run/wake--> draining --run/wake--> draining + coalesced rerun --> idle

// 核心协调逻辑
const start = (key, entry, demand, successor = false) => {
  const owner = fork(
    drain(key, demand).pipe(
      Effect.onExit((exit) => Effect.sync(() => settle(key, entry, demand, exit)))
    )
  )
  entry.owner = owner
}

const settle = (key, entry, demand, exit) => {
  if (exit._tag === "Success" && !entry.stopping) {
    if (entry.pending !== undefined) {
      // 有后续请求，继续执行
      entry.current = entry.pending
      entry.pending = undefined
      start(key, entry, entry.current, true)
    } else {
      // 没有后续请求，进入空闲
      active.delete(key)
    }
  }
  // ... 处理失败和中断情况
}
```

**关键概念：**
- **需求合并**：多次调用合并为一次执行
- **显式优先**：run 优先于 wake
- **中断清理**：支持安全的执行中断

---

## 5. Agent 系统

### 5.1 Agent 配置结构

Agent 代表不同的 AI 助手角色，每个 Agent 有独立的配置：

```typescript
// packages/core/src/agent.ts (简化版)
export class Info extends Schema.Class("AgentV2.Info")({
  id: ID,                              // agent 唯一标识
  model: ModelV2.Ref.pipe(Schema.optional),     // 使用的模型
  request: ProviderV2.Request,          // HTTP 请求配置
  system: Schema.String.pipe(Schema.optional), // 系统提示词
  description: Schema.String.pipe(Schema.optional),
  mode: Schema.Literals(["subagent", "primary", "all"]),
  hidden: Schema.Boolean,               // 是否在 UI 隐藏
  color: Color.pipe(Schema.optional),
  permissions: PermissionSchema.Ruleset // 权限规则
}) {}

// 默认 agent ID
export const defaultID = ID.make("build")
```

### 5.2 Agent 选择逻辑

系统根据配置选择合适的 Agent：

```typescript
// Agent 选择伪代码
const selectedDefault = () => {
  const data = state.get()
  
  // 1. 优先使用用户配置的默认
  const configured = data.default 
    ? selectable(data.agents.get(data.default)) 
    : undefined
  if (configured) return configured
  
  // 2. 回退到 build agent
  const build = selectable(data.agents.get(ID.make("build")))
  if (build) return build
  
  // 3. 选择第一个可用的 agent
  for (const agent of data.agents.values()) {
    const fallback = selectable(agent)
    if (fallback) return fallback
  }
}

// Agent 可选条件
const selectable = (agent) => 
  agent && agent.mode !== "subagent" && !agent.hidden
    ? agent 
    : undefined
```

### 5.3 Agent 模式

Agent 有三种模式：
- **primary**：主要 agent，在 UI 中可见
- **subagent**：子 agent，仅由系统内部调用
- **all**：所有场景都可用

---

## 6. 权限系统

### 6.1 权限规则结构

权限系统控制 LLM 可以执行的操作：

```typescript
// packages/core/src/permission/schema.ts (简化版)
export class Rule extends Schema.Class("PermissionV2.Rule")({
  action: Schema.String,              // 操作类型（bash, read, edit 等）
  resource: Wildcard,                 // 资源模式（支持通配符）
  effect: Schema.Literals(["allow", "deny"])
})

export type Ruleset = ReadonlyArray<Rule>

// 规则示例
const exampleRules: Ruleset = [
  { action: "bash", resource: "ls -la", effect: "allow" },
  { action: "bash", resource: "rm *", effect: "deny" },
  { action: "edit", resource: "*.md", effect: "allow" },
  { action: "edit", resource: "*.json", effect: "deny" }
]
```

### 6.2 权限断言

权限检查通过 `assert` 方法实现：

```typescript
// 权限检查伪代码
export const assert = (input: {
  action: string
  resources: string[]
  sessionID: string
  agent: string
}) => Effect.gen(function* () {
  const ruleset = yield* getPermissionRules(input.sessionID)
  
  for (const resource of input.resources) {
    // 查找匹配的规则（反向遍历，后面的规则优先）
    const rule = findLast(ruleset, rule => 
      Wildcard.match(resource, rule.resource) && 
      Wildcard.match(input.action, rule.action)
    )
    
    // 默认拒绝
    if (!rule || rule.effect === "deny") {
      return yield* Effect.fail(new PermissionDeniedError())
    }
  }
  
  return Effect.void
})

// 通配符匹配
const Wildcard.match = (pattern: string, value: string) => {
  const regex = pattern
    .replace(/\*/g, ".*")
    .replace(/\?/g, ".")
  return new RegExp(`^${regex}$`).test(value)
}
```

### 6.3 工具权限绑定

工具可以声明所需的权限：

```typescript
// packages/core/src/tool/tool.ts (简化版)
export const withPermission = (
  tool: Definition<Input, Output>,
  permission: string
) => {
  const decorated = Object.freeze({})
  runtimes.set(decorated, { 
    ...runtimeOf(tool), 
    permission 
  })
  return decorated
}

// 使用示例
export const layer = Layer.effectDiscard(
  Effect.gen(function* () {
    yield* tools.register({
      edit: Tool.withPermission(editTool, "edit")
    })
  })
)
```

---

## 7. TUI 架构

### 7.1 TUI 应用结构

OpenCode 使用 Solid.js 和 OpenTUI 构建终端界面：

```typescript
// packages/tui/src/app.tsx (结构简化)
export function App(input: TuiInput) {
  // 创建渲染器
  const renderer = createCliRenderer({
    fps: 60,
    // ... 配置
  })
  
  return (
    <ErrorBoundary fallback={ErrorComponent}>
      <ArgsProvider value={input.args}>
        <ThemeProvider>
          <RouteProvider url={input.url}>
            <ProjectProvider>
              <DataProvider>
                <Switch fallback={NotFound}>
                  <Match when={route() === "/home"}>
                    <Home />
                  </Match>
                  <Match when={route().startsWith("/session/")}>
                    <Session />
                  </Match>
                </Switch>
              </DataProvider>
            </ProjectProvider>
          </RouteProvider>
        </ThemeProvider>
      </ArgsProvider>
    </ErrorBoundary>
  )
}
```

### 7.2 路由系统

TUI 通过 URL 参数控制界面状态：

```
tui://home?workspace=xxx     → 主页（会话列表）
tui://session/{id}           → 会话界面
tui://dialog/model           → 模型选择对话框
```

### 7.3 上下文管理

TUI 使用 Solid.js 的 Context 传递状态：

```typescript
// 主要 Context
- ProjectProvider: 项目信息
- SessionProvider: 会话状态
- ThemeProvider: 主题配置
- ClipboardProvider: 剪贴板
- DialogProvider: 对话框状态
- SyncProvider: 数据同步
```

### 7.4 键盘绑定

OpenCode 使用 OpenTUI Keymap 系统：

```typescript
// packages/tui/src/keymap.tsx (简化)
const bindings = [
  // 全局绑定
  { command: "command.palette.show", keys: ["Meta+P"] },
  { command: "session.new", keys: ["Meta+N"] },
  
  // Session 绑定
  { command: "prompt.submit", keys: ["Enter"], mode: "prompt" },
  { command: "prompt.interrupt", keys: ["Meta+C"], mode: "running" },
  
  // 导航绑定
  { command: "session.list", keys: ["Meta+L"] },
  { command: "model.list", keys: ["Meta+M"] },
  
  // 工具绑定
  { command: "theme.switch", keys: ["Meta+T"] },
  { command: "help.show", keys: ["Meta+?"] }
]
```

---

## 8. 配置系统

### 8.1 Provider 配置

Provider 配置定义了如何连接 LLM 服务：

```typescript
// packages/core/src/config/provider.ts (简化版)
export class Info extends Schema.Class("ConfigV2.Provider")({
  name: Schema.String.pipe(Schema.optional),
  env: Schema.Array(Schema.String).pipe(Schema.optional),
  api: ProviderV2.Api.pipe(Schema.optional),
  request: Request.pipe(Schema.optional),
  models: Schema.Record(Schema.String, Model).pipe(Schema.optional)
}) {}

class Model extends Schema.Class("ConfigV2.Model")({
  family: ModelV2.Family.pipe(Schema.optional),
  name: Schema.String.pipe(Schema.optional),
  api: ModelApi.pipe(Schema.optional),
  capabilities: ModelV2.Capabilities.pipe(Schema.optional),
  cost: Schema.Union([Cost, Cost.pipe(Schema.Array)]).pipe(Schema.optional),
  limit: Limit.pipe(Schema.optional)
}) {}
```

### 8.2 配置文件结构

配置通过 `.opencode/settings.json` 管理：

```json
{
  "providers": {
    "anthropic": {
      "api": {
        "type": "aisdk",
        "baseURL": "https://api.anthropic.com"
      },
      "models": {
        "claude-sonnet-4-6": {
          "family": "anthropic",
          "api": {
            "type": "aisdk",
            "modelId": "claude-sonnet-4-6"
          }
        }
      }
    }
  },
  "models": {
    "default": "anthropic/claude-sonnet-4-6"
  }
}
```

---

## 模块关系总结

```
┌─────────────────────────────────────────────────────────────┐
│                         CLI 入口                             │
│                    (packages/opencode)                      │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               ▼
┌───────────────────┐         ┌──────────────────┐
│   LLM 抽象层      │         │   核心 API 层     │
│  (packages/llm)   │◄────────┤ (packages/core)  │
└─────────┬─────────┘         └────────┬─────────┘
          │                            │
          │         ┌──────────────────┼──────────────────┐
          │         │                  │                  │
          ▼         ▼                  ▼                  ▼
    ┌─────────┐ ┌─────────┐     ┌──────────┐     ┌──────────┐
    │Provider │ │Protocol │     │Tool Reg  │     │Session   │
    │抽象     │ │转换     │     │工具系统  │     │会话管理  │
    └─────────┘ └─────────┘     └──────────┘     └──────────┘
                                                   │
                              ┌────────────────────┼────────────┐
                              │                    │            │
                              ▼                    ▼            ▼
                        ┌──────────┐        ┌──────────┐ ┌─────────┐
                        │  Agent   │        │Permission│ │  TUI    │
                        │Agent系统 │        │权限系统  │ │终端界面 │
                        └──────────┘        └──────────┘ └─────────┘
```

**数据流向：**
1. 用户在 TUI 输入 → Session 创建 Prompted 事件
2. Session 通过 RunCoordinator 启动执行
3. 执行过程中调用 LLM，通过 Provider 抽象层请求模型
4. 模型返回工具调用 → ToolRegistry 查找并执行工具
5. 工具执行前通过 Permission 检查权限
6. 所有变更通过 Event 持久化到数据库

---

## 教学建议

### 初学者路径：
1. 先理解 **CLI 入口** 和 **TUI 架构**，了解整体结构
2. 学习 **工具系统**，理解如何扩展功能
3. 研究 **Session 管理**，理解对话流程
4. 最后深入 **LLM 抽象**，理解模型交互

### 进阶主题：
- Effect 生态的异步编程模式
- Tagged Union 的类型安全设计
- 事件驱动的状态管理
- 权限系统的安全边界设计
