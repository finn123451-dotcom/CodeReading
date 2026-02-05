# OpenCode 源码深度解析

> 开源 AI 编程代理项目架构分析与核心流程梳理

## 一、项目概述

### 1.1 项目定位

OpenCode 是一个开源的 AI 编程代理（AI Coding Agent），类似于 Claude Code，但具有以下核心特点：

- **完全开源**：100% 开源透明
- **Provider 无关**：支持多种模型提供商（OpenAI、Anthropic、Google、Local Models 等）
- **开箱即用的 LSP 支持**：内置语言服务器协议支持
- **专注于 TUI**：为终端用户打造极致体验
- **客户端/服务器架构**：支持远程控制

### 1.2 技术栈

- **运行时**：Bun（JavaScript/TypeScript 运行时）
- **AI SDK**：Vercel AI SDK（`ai` 包）
- **CLI 框架**：Yargs
- **UI 框架**：Bun UI + 自研 TUI
- **包管理**：Bun

### 1.3 目录结构

```
packages/opencode/src/
├── cli/                    # 命令行接口
│   ├── cmd/               # 子命令实现
│   │   ├── run.ts         # 核心运行命令
│   │   ├── tui/           # TUI 界面
│   │   └── ...
│   └── bootstrap.ts        # CLI 引导程序
├── session/                # 会话管理（核心）
│   ├── prompt.ts          # Prompt 处理
│   ├── llm.ts             # LLM 调用
│   ├── processor.ts        # 消息处理
│   ├── message-v2.ts       # 消息数据结构
│   ├── compaction.ts       # 上下文压缩
│   └── index.ts           # 会话主入口
├── agent/                  # Agent 定义
│   └── agent.ts           # Agent 工厂与配置
├── provider/               # LLM 提供商
│   ├── provider.ts        # 提供商管理
│   ├── transform.ts       # 数据转换
│   └── models.ts          # 模型配置
├── tool/                   # 工具系统
│   ├── tool.ts            # 工具基类
│   ├── registry.ts        # 工具注册表
│   ├── bash.ts            # Bash 工具
│   ├── read.ts            # 读文件工具
│   ├── edit.ts            # 编辑文件工具
│   └── ...
├── storage/                # 数据存储
│   └── storage.ts         # 存储抽象层
├── project/                # 项目管理
│   ├── instance.ts         # 实例管理
│   └── project.ts         # 项目检测
├── config/                 # 配置系统
│   ├── config.ts          # 配置加载
│   └── markdown.ts        # MD 解析
├── util/                   # 工具函数
│   ├── fn.ts              # 函数装饰器
│   ├── log.ts             # 日志系统
│   └── ...
├── bus/                    # 事件总线
├── mcp/                    # MCP 协议支持
├── lsp/                    # LSP 协议支持
└── ...
```

---

## 二、核心架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        CLI Layer                            │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────────┐  │
│  │  run    │ │  tui    │ │ serve   │ │  ... (20+ cmds) │  │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────────┬────────┘  │
└───────┼──────────┼──────────┼───────────────┼────────────┘
        │          │          │               │
        ▼          ▼          ▼               ▼
┌─────────────────────────────────────────────────────────────┐
│                     Session Layer                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              SessionPrompt.prompt()                  │   │
│  │     (接收用户输入 → 创建消息 → 进入处理循环)            │   │
│  └──────────────────────┬───────────────────────────────┘
│                         │
│                         ▼
│  ┌──────────────────────────────────────────────────────┐   │
│  │              SessionProcessor.process()              │   │
│  │     (LLM 流式响应 → 工具调用 → 响应处理)              │   │
│  └──────────────────────┬───────────────────────────────┘
│                         │
└─────────┬───────────────┼───────────────────────────────┘
          │               │
          ▼               ▼
┌──────────────────┐  ┌──────────────────┐
│   LLM Layer      │  │   Tool Layer     │
│  LLM.stream()    │  │ Tool.execute()   │
│ (多 Provider)    │  │  (20+ Tools)     │
└────────┬─────────┘  └────────┬─────────┘
         │                     │
         ▼                     ▼
┌──────────────────┐  ┌──────────────────┐
│ Provider Layer   │  │ Storage Layer    │
│ OpenAI/Anthropic │  │ Message/History  │
│ Google/Gemini...  │  │ Session State    │
└──────────────────┘  └──────────────────┘
```

### 2.2 数据流全景图

```
用户输入
    │
    ▼
┌─────────────────┐
│ CLI (run.ts)    │
│ 参数解析、文件处理│
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│ SessionPrompt   │     │ Agent Config    │
│ .prompt()       │────▶│ .get()          │
└────────┬────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│ createUserMessage│    │ SystemPrompt    │
│ 处理消息parts    │────▶│ .environment()  │
└────────┬────────┘     │ .provider()     │
         │              └─────────────────┘
         ▼
┌─────────────────────────────────────────┐
│          SessionPrompt.loop()           │
│              主处理循环                   │
│  while (true) {                         │
│    1. 获取消息历史                       │
│    2. 检查完成状态                       │
│    3. 插入系统提醒                       │
│    4. 调用 LLM.stream()                 │
│    5. 处理工具调用                       │
│    6. 保存到 Storage                    │
│  }                                      │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│      SessionProcessor.process()         │
│         LLM 流式响应处理                  │
│  ┌───────────────────────────────────┐  │
│  │ fullStream events:                 │  │
│  │ - start                            │  │
│  │ - reasoning-start/delta/end        │  │
│  │ - tool-input-start/call/result     │  │
│  │ - text-start/delta/end             │  │
│  │ - finish-step                      │  │
│  │ - finish                           │  │
│  └───────────────────────────────────┘  │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│          Tool Execution                  │
│  ┌───────────────────────────────────┐  │
│  │ bash.ts / read.ts / edit.ts       │  │
│  │ grep.ts / glob.ts / write.ts      │  │
│  │ task.ts / websearch.ts / ...      │  │
│  └───────────────────────────────────┘  │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│          Storage                         │
│  ┌───────────────────────────────────┐  │
│  │ Storage.write(["message", ...])   │  │
│  │ Storage.write(["part", ...])     │  │
│  │ Storage.write(["session", ...])  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

---

## 三、入口与启动流程

### 3.1 CLI 入口

**文件**：`packages/opencode/src/index.ts`

```typescript
// 主入口文件
const cli = yargs(hideBin(process.argv))
  .scriptName("opencode")
  .command(AcpCommand)
  .command(McpCommand)
  .command(TuiThreadCommand)
  .command(AttachCommand)
  .command(RunCommand)        // 核心运行命令
  .command(GenerateCommand)
  .command(DebugCommand)
  .command(AuthCommand)
  .command(AgentCommand)
  // ... 20+ 命令
  .strict()

await cli.parse()
```

### 3.2 run 命令流程

**文件**：`packages/opencode/src/cli/cmd/run.ts`

```typescript
export const RunCommand = cmd({
  command: "run [message..]",
  describe: "run opencode with a message",
  handler: async (args) => {
    // 1. 处理消息参数
    let message = [...args.message, ...(args["--"] || [])].join(" ")

    // 2. 处理文件附件
    const fileParts: any[] = []
    if (args.file) {
      for (const filepath of args.file) {
        fileParts.push({
          type: "file",
          url: path.resolve(filepath),
          filename: filepath,
          mime: "text/plain",
        })
      }
    }

    // 3. 确定会话策略
    const session = args.continue
      ? await Session.get(args.session)
      : await Session.create({ title: args.title })

    // 4. 调用 SessionPrompt.prompt
    const response = await SessionPrompt.prompt({
      sessionID: session.id,
      messageID: Identifier.ascending("message"),
      model: args.model ? parseModel(args.model) : undefined,
      agent: args.agent,
      parts: [
        ...(message ? [{ type: "text", text: message }] : []),
        ...fileParts,
      ],
    })

    // 5. 输出结果
    if (args.format === "json") {
      // JSON 格式输出
    } else {
      // 默认格式输出
    }
  },
})
```

---

## 四、核心模块详解

### 4.1 Session 模块（核心大脑）

#### 4.1.1 SessionPrompt - Prompt 处理中心

**文件**：`packages/opencode/src/session/prompt.ts`

**核心功能**：
1. 接收用户输入，创建用户消息
2. 管理主处理循环（loop）
3. 协调 LLM 调用和工具执行

```typescript
export namespace SessionPrompt {
  // 主入口函数
  export const prompt = fn(PromptInput, async (input) => {
    const session = await Session.get(input.sessionID)
    const message = await createUserMessage(input)  // 创建用户消息
    return loop(input.sessionID)                    // 进入处理循环
  })

  // 主处理循环
  export const loop = fn(Identifier.schema("session"), async (sessionID) => {
    while (true) {
      // 1. 获取消息历史
      let msgs = await MessageV2.filterCompacted(MessageV2.stream(sessionID))

      // 2. 查找最后一个用户消息
      let lastUser: MessageV2.User | undefined

      // 3. 检查是否完成
      if (lastAssistant?.finish && !["tool-calls", "unknown"].includes(lastAssistant.finish)) {
        break  // 退出循环，完成处理
      }

      // 4. 插入系统提醒
      msgs = await insertReminders({ messages: msgs, agent, session })

      // 5. 创建处理器
      const processor = SessionProcessor.create({ ... })

      // 6. 解析工具
      const tools = await resolveTools({ ... })

      // 7. 调用 LLM 处理
      const result = await processor.process({
        user: lastUser,
        agent,
        system: [...(await SystemPrompt.environment(model)), ...(await InstructionPrompt.system())],
        messages: [...MessageV2.toModelMessages(msgs, model), ...],
        tools,
        model,
      })
    }
  })
}
```

#### 4.1.2 SystemPrompt - 系统提示管理

**文件**：`packages/opencode/src/session/system.ts`

**功能**：根据不同模型提供商返回对应的系统提示

```typescript
export namespace SystemPrompt {
  export function provider(model: Provider.Model) {
    if (model.api.id.includes("gpt-5")) return [PROMPT_CODEX]
    if (model.api.id.includes("gpt-") || model.api.id.includes("o1") || model.api.id.includes("o3"))
      return [PROMPT_BEAST]
    if (model.api.id.includes("gemini-")) return [PROMPT_GEMINI]
    if (model.api.id.includes("claude")) return [PROMPT_ANTHROPIC]
    return [PROMPT_ANTHROPIC_WITHOUT_TODO]
  }

  export async function environment(model: Provider.Model) {
    return [
      `You are powered by the model named ${model.api.id}.`,
      `Here is some useful information about the environment you are running in:`,
      `<env>`,
      `  Working directory: ${Instance.directory}`,
      `  Is directory a git repo: ${project.vcs === "git" ? "yes" : "no"}`,
      `  Platform: ${process.platform}`,
      `  Today's date: ${new Date().toDateString()}`,
      `</env>`,
    ].join("\n")
  }
}
```

**Prompt 模板文件**（`session/prompt/`）：
- `plan.txt` - Plan 模式系统提醒
- `build-switch.txt` - Plan 转 Build 切换
- `anthropic.txt` - Claude 系统提示
- `beast.txt` - GPT-4/5 系统提示
- `gemini.txt` - Gemini 系统提示
- 等...

#### 4.1.3 InstructionPrompt - 指令管理

**文件**：`packages/opencode/src/session/instruction.ts`

**功能**：加载项目级指令文件

```typescript
export namespace InstructionPrompt {
  const FILES = ["AGENTS.md", "CLAUDE.md", "CONTEXT.md"]

  async function globalFiles() {
    return [
      path.join(Global.Path.config, "AGENTS.md"),
      path.join(os.homedir(), ".claude", "CLAUDE.md"),
    ]
  }

  export async function system() {
    const paths = await systemPaths()
    const files = Array.from(paths).map(async (p) => {
      const content = await Bun.file(p).text().catch(() => "")
      return content ? "Instructions from: " + p + "\n" + content : ""
    })
    return Promise.all(files).then((result) => result.filter(Boolean))
  }
}
```

#### 4.1.4 SessionProcessor - 消息处理器

**文件**：`packages/opencode/src/session/processor.ts`

**核心功能**：处理 LLM 流式响应，管理工具调用生命周期

```typescript
export namespace SessionProcessor {
  export function create(input: {
    assistantMessage: MessageV2.Assistant
    sessionID: string
    model: Provider.Model
    abort: AbortSignal
  }) {
    const toolcalls: Record<string, MessageV2.ToolPart> = {}

    return {
      async process(streamInput: LLM.StreamInput) {
        const stream = await LLM.stream(streamInput)

        for await (const value of stream.fullStream) {
          switch (value.type) {
            case "start":
              // 会话开始
              break

            case "reasoning-start":
              // 推理开始
              break

            case "reasoning-delta":
              // 推理内容增量
              break

            case "reasoning-end":
              // 推理结束
              break

            case "tool-input-start":
              // 工具输入开始
              break

            case "tool-call":
              // 工具调用
              const part = await Session.updatePart({ ... })
              toolcalls[value.toolCallId] = part
              break

            case "tool-result":
              // 工具结果
              await Session.updatePart({ ... })
              delete toolcalls[value.toolCallId]
              break

            case "tool-error":
              // 工具错误
              break

            case "text-start":
              // 文本生成开始
              break

            case "text-delta":
              // 文本增量
              break

            case "text-end":
              // 文本生成结束
              break

            case "finish-step":
              // 步骤完成
              input.assistantMessage.finish = value.finishReason
              input.assistantMessage.cost += usage.cost
              input.assistantMessage.tokens = usage.tokens
              break

            case "finish":
              // 完全结束
              break
          }
        }
      },
    }
  }
}
```

#### 4.1.5 MessageV2 - 消息数据结构

**文件**：`packages/opencode/src/session/message-v2.ts`

**核心数据结构**：

```typescript
// 用户消息
export const User = Base.extend({
  role: z.literal("user"),
  time: z.object({ created: z.number() }),
  agent: z.string(),
  model: z.object({ providerID: z.string(), modelID: z.string() }),
  system: z.string().optional(),
  tools: z.record(z.string(), z.boolean()).optional(),
  variant: z.string().optional(),
})

// 助手消息
export const Assistant = Base.extend({
  role: z.literal("assistant"),
  time: z.object({ created: z.number(), completed: z.number().optional() }),
  parentID: z.string(),
  modelID: z.string(),
  providerID: z.string(),
  agent: z.string(),
  cost: z.number(),
  tokens: z.object({
    input: z.number(),
    output: z.number(),
    reasoning: z.number(),
    cache: z.object({ read: z.number(), write: z.number() }),
  }),
  finish: z.string().optional(),  // stop, tool-calls, length, etc.
})

// 消息部分（Parts）
export const Part = z.discriminatedUnion("type", [
  TextPart,           // 文本
  ToolPart,           // 工具调用
  ReasoningPart,      // 推理过程
  FilePart,          // 文件附件
  StepStartPart,     // 步骤开始
  StepFinishPart,    // 步骤完成
  SnapshotPart,      // 快照
  PatchPart,         // 补丁
  AgentPart,         // Agent 引用
  RetryPart,         // 重试
  CompactionPart,    // 压缩
  SubtaskPart,       // 子任务
])

// 工具调用状态
export const ToolState = z.discriminatedUnion("status", [
  ToolStatePending,   // 待执行
  ToolStateRunning,   // 执行中
  ToolStateCompleted, // 已完成
  ToolStateError,     // 错误
])
```

---

### 4.2 LLM 模块

#### 4.2.1 LLM.stream - LLM 调用核心

**文件**：`packages/opencode/src/session/llm.ts`

```typescript
export async function stream(input: StreamInput) {
  // 1. 获取 Provider 和认证
  const [language, cfg, provider, auth] = await Promise.all([
    Provider.getLanguage(input.model),
    Config.get(),
    Provider.getProvider(input.model.providerID),
    Auth.get(input.model.providerID),
  ])

  // 2. 组装 System Prompt
  const system = []
  system.push([
    ...(input.agent.prompt ? [input.agent.prompt] : SystemPrompt.provider(input.model)),
    ...input.system,
    ...(input.user.system ? [input.user.system] : []),
  ].filter((x) => x).join("\n"))

  // 3. 构建 Provider 选项
  const options = pipe(
    ProviderTransform.options({ model: input.model, sessionID: input.sessionID }),
    mergeDeep(input.model.options),
    mergeDeep(input.agent.options),
    mergeDeep(variant),
  )

  // 4. 调用 LLM
  return streamText({
    model: wrapLanguageModel({ model: language, middleware }),
    messages: [
      ...system.map((x): ModelMessage => ({ role: "system", content: x })),
      ...input.messages,
    ],
    tools: resolvedTools,
    abortSignal: input.abort,
    // ... 其他参数
  })
}
```

#### 4.2.2 Provider - 模型提供商管理

**文件**：`packages/opencode/src/provider/provider.ts`

**支持的提供商**：

```typescript
const BUNDLED_PROVIDERS: Record<string, (options: any) => SDK> = {
  "@ai-sdk/amazon-bedrock": createAmazonBedrock,
  "@ai-sdk/anthropic": createAnthropic,
  "@ai-sdk/azure": createAzure,
  "@ai-sdk/google": createGoogleGenerativeAI,
  "@ai-sdk/google-vertex": createVertex,
  "@ai-sdk/openai": createOpenAI,
  "@ai-sdk/openai-compatible": createOpenAICompatible,
  "@openrouter/ai-sdk-provider": createOpenRouter,
  "@ai-sdk/xai": createXai,
  "@ai-sdk/mistral": createMistral,
  "@ai-sdk/groq": createGroq,
  "@ai-sdk/deepinfra": createDeepInfra,
  "@ai-sdk/cerebras": createCerebras,
  "@ai-sdk/cohere": createCohere,
  "@ai-sdk/gateway": createGateway,
  "@ai-sdk/togetherai": createTogetherAI,
  "@ai-sdk/perplexity": createPerplexity,
  "@ai-sdk/vercel": createVercel,
  "@gitlab/gitlab-ai-provider": createGitHubCopilotOpenAICompatible,
}
```

---

### 4.3 Tool 模块

#### 4.3.1 工具系统架构

**文件**：`packages/opencode/src/tool/tool.ts`

```typescript
export namespace Tool {
  export interface Context<M extends Metadata = Metadata> {
    sessionID: string
    messageID: string
    agent: string
    abort: AbortSignal
    callID?: string
    extra?: { [key: string]: any }
    messages: MessageV2.WithParts[]
    metadata(input: { title?: string; metadata?: M }): void
    ask(input: PermissionNext.Request): Promise<void>
  }

  export interface Info<Parameters extends z.ZodType = z.ZodType, M extends Metadata = Metadata> {
    id: string
    init: (ctx?: InitContext) => Promise<{
      description: string
      parameters: Parameters
      execute(args: z.infer<Parameters>, ctx: Context): Promise<{
        title: string
        metadata: M
        output: string
        attachments?: MessageV2.FilePart[]
      }>
    }>
  }
}
```

#### 4.3.2 核心工具列表

| 工具名 | 文件 | 功能 |
|--------|------|------|
| bash | `tool/bash.ts` | 执行 Bash 命令 |
| read | `tool/read.ts` | 读取文件 |
| edit | `tool/edit.ts` | 编辑文件 |
| write | `tool/write.ts` | 写入文件 |
| glob | `tool/glob.ts` | 文件匹配 |
| grep | `tool/grep.ts` | 内容搜索 |
| list | `tool/ls.ts` | 列出目录 |
| task | `tool/task.ts` | 子任务执行 |
| websearch | `tool/websearch.ts` | 网络搜索 |
| webfetch | `tool/webfetch.ts` | 网络请求 |
| todowrite | `tool/todo.ts` | Todo 列表 |
| lsp | `tool/lsp.ts` | LSP 请求 |
| codesearch | `tool/codesearch.ts` | 代码搜索 |
| batch | `tool/batch.ts` | 批量操作 |
| question | `tool/question.ts` | 向用户提问 |
| plan | `tool/plan.ts` | 计划工具 |
| skill | `tool/skill.ts` | 技能调用 |
| mcp | `tool/mcp.ts` | MCP 工具 |
| ... | ... | ... |

---

### 4.4 Agent 模块

#### 4.4.1 Agent 定义

**文件**：`packages/opencode/src/agent/agent.ts`

```typescript
export namespace Agent {
  export const Info = z.object({
    name: z.string(),
    description: z.string().optional(),
    mode: z.enum(["subagent", "primary", "all"]),
    native: z.boolean().optional(),
    hidden: z.boolean().optional(),
    topP: z.number().optional(),
    temperature: z.number().optional(),
    color: z.string().optional(),
    permission: PermissionNext.Ruleset,
    model: z.object({
      modelID: z.string(),
      providerID: z.string(),
    }).optional(),
    variant: z.string().optional(),
    prompt: z.string().optional(),
    options: z.record(z.string(), z.any()),
    steps: z.number().int().positive().optional(),
  })
}
```

#### 4.4.2 内置 Agent

```typescript
// build - 默认 Agent
build: {
  name: "build",
  description: "The default agent. Executes tools based on configured permissions.",
  mode: "primary",
  native: true,
  // 完整工具权限
}

// plan - 只读 Agent（禁止编辑）
plan: {
  name: "plan",
  description: "Plan mode. Disallows all edit tools.",
  mode: "primary",
  native: true,
  // 禁止 edit 工具
}

// general - 通用子 Agent
general: {
  name: "general",
  description: "General-purpose agent for researching complex questions...",
  mode: "subagent",
  native: true,
}

// explore - 探索 Agent
explore: {
  name: "explore",
  description: "Fast agent specialized for exploring codebases.",
  mode: "subagent",
  native: true,
}
```

---

### 4.5 Storage 模块

#### 4.5.1 数据存储抽象

**文件**：`packages/opencode/src/storage/storage.ts`

```typescript
export namespace Storage {
  // 写入数据
  export async function write<T>(key: string[], content: T) {
    const target = path.join(dir, ...key) + ".json"
    using _ = await Lock.write(target)
    await Bun.write(target, JSON.stringify(content, null, 2))
  }

  // 读取数据
  export async function read<T>(key: string[]): Promise<T> {
    const target = path.join(dir, ...key) + ".json"
    using _ = await Lock.read(target)
    const result = await Bun.file(target).json()
    return result as T
  }

  // 列出键
  export async function list(prefix: string[]) {
    const glob = new Bun.Glob("**/*")
    const result = await Array.fromAsync(
      glob.scan({
        cwd: path.join(dir, ...prefix),
        onlyFiles: true,
      }),
    )
    return result.map((x) => [...prefix, ...x.slice(0, -5).split(path.sep)])
  }
}
```

#### 4.5.2 存储结构

```
~/.opencode/storage/
├── session/
│   └── {sessionID}.json
├── message/
│   └── {sessionID}/
│       └── {messageID}.json
├── part/
│   └── {messageID}/
│       └── {partID}.json
├── session_diff/
│   └── {sessionID}.json
└── project/
    └── {projectID}.json
```

---

### 4.6 配置系统

#### 4.6.1 配置加载优先级

**文件**：`packages/opencode/src/config/config.ts`

```
配置加载顺序（低 → 高优先级）：
1. Remote .well-known/opencode (组织默认配置)
2. Global config (~/.config/opencode/opencode.json)
3. Custom config (OPENCODE_CONFIG)
4. Project config (opencode.json)
5. .opencode directories (.opencode/agents/, .opencode/commands/, etc.)
6. Inline config (OPENCODE_CONFIG_CONTENT)
7. Managed config directory (企业版，管理员控制)
```

#### 4.6.2 配置结构

```typescript
export const Info = z.object({
  permission: PermissionNext.Ruleset,
  instructions: z.string().array().optional(),
  compaction: z.object({
    auto: z.boolean().optional(),
    prune: z.boolean().optional(),
  }).optional(),
  experimental: z.record(z.string(), z.any()).optional(),
  openTelemetry: z.boolean().optional(),
  username: z.string().optional(),
})
```

---

### 4.7 权限系统

#### 4.7.1 PermissionNext

**文件**：`packages/opencode/src/permission/next.ts`

```typescript
export namespace PermissionNext {
  export type Ruleset = Array<{
    permission: string
    action: "allow" | "deny" | "ask"
    pattern?: string
  }>

  export function evaluate(
    permission: string,
    target: string,
    ruleset: Ruleset,
  ): { action: "allow" | "deny" | "ask" }
}
```

#### 4.7.2 默认权限规则

```typescript
const defaults = PermissionNext.fromConfig({
  "*": "allow",           // 默认允许
  doom_loop: "ask",       // 死循环检测
  question: "deny",       // 禁止用户提问
  plan_enter: "deny",     // 禁止进入计划模式
  read: {
    "*": "allow",
    "*.env": "ask",       // .env 文件需要确认
    "*.env.*": "ask",
  },
})
```

---

## 五、关键流程分析

### 5.1 完整请求处理流程

```
1. 用户输入
   │
   ▼
2. CLI 参数解析 (run.ts)
   │
   ├── 解析消息参数
   ├── 处理文件附件
   └── 确定会话
   │
   ▼
3. SessionPrompt.prompt()
   │
   ├── 创建用户消息
   │   ├── 解析 prompt parts
   │   ├── 处理文件路径
   │   └── 保存到 Storage
   │
   └── 进入 loop()
   │
   ▼
4. 主循环 while(true)
   │
   ├── 4.1 获取消息历史
   │   └── MessageV2.stream(sessionID)
   │
   ├── 4.2 检查完成状态
   │   └── 如果 lastAssistant.finish 有效则退出
   │
   ├── 4.3 组装 System Prompt
   │   ├── SystemPrompt.environment()
   │   ├── SystemPrompt.provider()
   │   └── InstructionPrompt.system()
   │
   ├── 4.4 插入系统提醒
   │   └── insertReminders()
   │
   ├── 4.5 创建消息处理器
   │   └── SessionProcessor.create()
   │
   ├── 4.6 解析可用工具
   │   └── resolveTools()
   │
   ├── 4.7 调用 LLM 处理
   │   └── processor.process()
   │       │
   │       ├── LLM.stream()
   │       │   ├── 组装请求参数
   │       │   ├── 调用 Provider
   │       │   └── 返回流式响应
   │       │
   │       └── 处理流事件
   │           ├── reasoning-start/delta/end
   │           ├── tool-input-start/call/result/error
   │           ├── text-start/delta/end
   │           └── finish-step
   │
   └── 4.8 保存结果到 Storage
       └── Session.updateMessage/Part()
```

### 5.2 工具调用流程

```
LLM 返回 tool-call
    │
    ▼
SessionProcessor 检测 tool-call 事件
    │
    ├── 创建 ToolPart (pending)
    └── 更新到 Storage
    │
    ▼
ToolRegistry 获取工具实现
    │
    ├── 权限检查
    └── 参数验证
    │
    ▼
调用工具 execute()
    │
    ├── bash.ts: spawn child process
    ├── read.ts: Bun.file().text()
    ├── edit.ts: fs.writeFile
    ├── grep.ts: ripgrep search
    └── ... (20+ 工具)
    │
    ▼
返回结果
    │
    ├── 更新 ToolPart (completed)
    ├── 保存 output 到 Storage
    └── 触发 LLM 继续处理
```

### 5.3 上下文管理流程

```
消息历史增长 → Token 超出限制
    │
    ▼
SessionCompaction.isOverflow()
    │
    ├── 计算当前 token 使用
    └── 与模型限制比较
    │
    ▼
触发压缩 (自动或手动)
    │
    ├── 创建 CompactionPart
    ├── 调用 LLM 总结历史
    │   └── "What did we do so far?"
    │
    ├── 保留摘要，清理旧内容
    └── 保存压缩结果
    │
    ▼
继续处理
```

---

## 六、数据流与控制流总结

### 6.1 核心数据流

| 阶段 | 输入 | 处理 | 输出 |
|------|------|------|------|
| CLI 解析 | 用户命令、参数、文件 | 参数验证、文件处理 | PromptInput |
| 消息创建 | PromptInput | Part 解析、文件读取 | MessageV2.User |
| Prompt 组装 | Agent/Provider/Instruction | System Prompt 拼接 | System Messages |
| LLM 调用 | System + History + Tools | Provider API 调用 | StreamResponse |
| 响应处理 | Stream Events | 事件解析、状态更新 | ToolCalls + Text |
| 工具执行 | ToolCall | 工具实现执行 | ToolResult |
| 状态保存 | 所有变更 | 写入 Storage | 持久化数据 |

### 6.2 核心控制流

```
start
  │
  ├─→ CLI (yargs)
  │     │
  │     └─→ RunCommand.handler
  │           │
  │           └─→ SessionPrompt.prompt()
  │                 │
  │                 ├─→ createUserMessage()
  │                 │     │
  │                 │     └─→ Storage.write()
  │                 │
  │                 └─→ loop()
  │                       │
  │                       ├─→ MessageV2.stream()
  │                       ├─→ SystemPrompt.*()
  │                       ├─→ SessionProcessor.create()
  │                       │     │
  │                       │     └─→ LLM.stream()
  │                       │           │
  │                       │           └─→ Provider API
  │                       │                 │
  │                       │                 └─→ [Stream Events]
  │                       │
  │                       └─→ Tool.execute()
  │                             │
  │                             └─→ [Result]
  │
  └─→ end
```

---

## 七、扩展点与二次开发指南

### 7.1 添加新工具

**步骤**：

1. 创建工具文件：`tool/newtool.ts`

```typescript
export const NewTool = Tool.define(
  "newtool",
  async () => {
    return {
      description: "My new tool",
      parameters: z.object({
        input: z.string(),
      }),
      async execute(args, ctx) {
        // 实现逻辑
        return {
          title: "Done",
          metadata: {},
          output: "result",
        }
      },
    }
  },
)
```

2. 注册到工具表：`tool/registry.ts`

### 7.2 添加新 Provider

**步骤**：

1. 安装对应 SDK：`bun add @ai-sdk/newprovider`
2. 在 `provider/provider.ts` 中添加

```typescript
const BUNDLED_PROVIDERS = {
  "@ai-sdk/newprovider": createNewProvider,
}
```

3. 配置 model：添加到 `models.ts`

### 7.3 添加新 Agent

**步骤**：

1. 在 `agent/agent.ts` 中定义

```typescript
const agents = {
  myagent: {
    name: "myagent",
    description: "My custom agent",
    mode: "subagent",
    native: true,
    permission: [...],
  },
}
```

2. 添加 prompt 模板：`agent/prompt/myagent.txt`

### 7.4 数据采集扩展点

**关键 Hook 位置**：

| 位置 | Hook 名称 | 用途 |
|------|----------|------|
| `session/prompt.ts` | `chat.message` | 消息创建时 |
| `session/prompt.ts` | `experimental.chat.messages.transform` | 消息转换前 |
| `session/llm.ts` | `experimental.chat.system.transform` | System Prompt 变换 |
| `session/llm.ts` | `chat.params` | LLM 参数设置 |
| `session/llm.ts` | `chat.headers` | HTTP 头设置 |
| `session/processor.ts` | `experimental.text.complete` | 文本生成完成 |
| `tool/` | `tool.execute.before/after` | 工具执行前后 |

---

## 八、总结

OpenCode 是一个架构清晰、模块化的 AI 编程代理项目：

### 核心优势

1. **清晰的层次结构**：CLI → Session → LLM → Tool → Storage
2. **灵活的 Provider 机制**：支持 20+ LLM 提供商
3. **强大的工具系统**：20+ 内置工具，可扩展
4. **完善的权限控制**：细粒度的工具使用权限
5. **上下文管理**：自动压缩、摘要、清理

### 核心文件索引

| 文件 | 行数 | 功能 |
|------|------|------|
| `session/prompt.ts` | 1445+ | 核心处理循环 |
| `session/processor.ts` | 408 | 流式响应处理 |
| `session/llm.ts` | 290 | LLM 调用 |
| `session/message-v2.ts` | 750 | 消息数据结构 |
| `agent/agent.ts` | 300+ | Agent 定义 |
| `provider/provider.ts` | 400+ | Provider 管理 |
| `tool/tool.ts` | 90 | 工具基类 |
| `storage/storage.ts` | 228 | 存储抽象 |
| `config/config.ts` | 200+ | 配置系统 |

---

> 本文基于 OpenCode 项目源码分析编写
> 源码仓库：https://github.com/anomalyco/opencode
> 分析日期：2026-02-05
