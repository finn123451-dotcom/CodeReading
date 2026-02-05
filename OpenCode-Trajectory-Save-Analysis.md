# OpenCode 二次开发：运行数据保存方案

## 一、需求概述

将 OpenCode 运行过程中的关键数据保存到本地目录，包括：
- **Prompt 数据**：system prompt、user prompt、agent prompt、instruction prompt 等
- **Context 数据**：消息历史、会话状态、工具列表等
- **Response 数据**：LLM 响应、工具调用结果、reasoning 内容等
- **Trajectory 数据**：完整的执行轨迹，包括每个步骤的状态变化

---

## 二、数据流分析

### 2.1 核心数据流

```
User Input → SessionPrompt.createUserMessage → SessionPrompt.loop → LLM.stream → SessionProcessor.process → MessageV2 → Storage
```

### 2.2 关键代码路径

1. **入口**：`packages/opencode/src/session/prompt.ts` - `SessionPrompt.prompt()`
2. **LLM 调用**：`packages/opencode/src/session/llm.ts` - `LLM.stream()`
3. **消息处理**：`packages/opencode/src/session/processor.ts` - `SessionProcessor.process()`
4. **消息存储**：`packages/opencode/src/session/message-v2.ts`
5. **数据持久化**：`packages/opencode/src/storage/storage.ts`

---

## 三、具体修改方案

### 3.1 新建数据保存模块

**文件位置**：`packages/opencode/src/trajectory/trajectory.ts`（新建）

**功能**：
- 提供数据保存接口
- 管理保存目录
- 格式化输出数据

```typescript
// 伪代码结构
export namespace Trajectory {
  const SAVE_DIR = process.env.OPENCODE_TRAJECTORY_DIR || "./trajectory"

  export async function savePrompt(data: PromptData): Promise<void>
  export async function saveContext(data: ContextData): Promise<void>
  export async function saveResponse(data: ResponseData): Promise<void>
  export async function saveTrajectory(data: TrajectoryData): Promise<void>
  export async function saveStep(data: StepData): Promise<void>
}
```

---

### 3.2 需要修改的源文件

#### 文件 1：`packages/opencode/src/session/prompt.ts`

**修改位置 1**：`createUserMessage()` 函数（约第 831 行）

**保存用户 Prompt**：
```typescript
// 在 createUserMessage 函数末尾，消息创建完成后
await Trajectory.savePrompt({
  type: "user",
  sessionID: input.sessionID,
  messageID: info.id,
  agent: info.agent,
  model: info.model,
  system: input.system,
  parts: parts.map(p => ({
    type: p.type,
    content: p.type === "text" ? p.text : p
  })),
  timestamp: Date.now()
})
```

**修改位置 2**：`loop()` 函数中的 system prompt 组装（约第 608 行）

**保存 System Prompt**：
```typescript
// 在 processor.process 调用前
const systemPrompts = [...(await SystemPrompt.environment(model)), ...(await InstructionPrompt.system())]
await Trajectory.savePrompt({
  type: "system",
  sessionID,
  agent: agent.name,
  model: model.id,
  prompts: systemPrompts,
  timestamp: Date.now()
})
```

**修改位置 3**：`loop()` 函数（约第 275-296 行）

**保存消息历史 Context**：
```typescript
// 在 while(true) 循环开始处
await Trajectory.saveContext({
  sessionID,
  step,
  messages: msgs.map(m => ({
    id: m.info.id,
    role: m.info.role,
    parts: m.parts
  })),
  timestamp: Date.now()
})
```

---

#### 文件 2：`packages/opencode/src/session/llm.ts`

**修改位置 1**：`stream()` 函数（约第 46 行）

**保存完整 LLM 请求数据**：
```typescript
// 在 stream 函数开始处
const requestData = {
  sessionID: input.sessionID,
  agent: input.agent.name,
  model: {
    providerID: input.model.providerID,
    modelID: input.model.id
  },
  system: system[0], // 组合后的 system prompt
  messages: input.messages,
  tools: Object.keys(input.tools),
  timestamp: Date.now()
}
await Trajectory.saveRequest(requestData)
```

**修改位置 2**：在 `streamText()` 调用后（约第 183 行后）

**保存 LLM 响应头信息**：
```typescript
// streamText 调用返回后
await Trajectory.saveResponse({
  type: "header",
  sessionID: input.sessionID,
  model: input.model.id,
  provider: input.model.providerID,
  maxOutputTokens,
  temperature: params.temperature,
  timestamp: Date.now()
})
```

---

#### 文件 3：`packages/opencode/src/session/processor.ts`

**修改位置 1**：`process()` 函数（约第 45 行开始的主循环）

**保存每个 Step 的完整轨迹**：
```typescript
// 在 for await (const value of stream.fullStream) 循环内
case "start":
  // 保存 step 开始
  await Trajectory.saveStep({
    sessionID: input.sessionID,
    messageID: input.assistantMessage.id,
    stepType: "start",
    timestamp: Date.now()
  })
  break

case "reasoning-start":
  // 保存 reasoning 开始
  await Trajectory.saveStep({
    sessionID: input.sessionID,
    messageID: input.assistantMessage.id,
    stepType: "reasoning-start",
    reasoningId: value.id,
    timestamp: Date.now()
  })
  break

case "tool-input-start":
  // 保存工具调用开始
  await Trajectory.saveStep({
    sessionID: input.sessionID,
    messageID: input.assistantMessage.id,
    stepType: "tool-call-start",
    toolName: value.toolName,
    toolCallId: value.id,
    timestamp: Date.now()
  })
  break

case "tool-call":
  // 保存工具调用详情
  await Trajectory.saveStep({
    sessionID: input.sessionID,
    messageID: input.assistantMessage.id,
    stepType: "tool-call",
    toolName: value.toolName,
    toolCallId: value.toolCallId,
    input: value.input,
    timestamp: Date.now()
  })
  break

case "tool-result":
  // 保存工具执行结果
  await Trajectory.saveStep({
    sessionID: input.sessionID,
    messageID: input.assistantMessage.id,
    stepType: "tool-result",
    toolCallId: value.toolCallId,
    result: value.output,
    timestamp: Date.now()
  })
  break

case "text-start":
  // 保存文本生成开始
  await Trajectory.saveStep({
    sessionID: input.sessionID,
    messageID: input.assistantMessage.id,
    stepType: "text-start",
    timestamp: Date.now()
  })
  break

case "finish-step":
  // 保存 step 完成信息
  await Trajectory.saveResponse({
    type: "step-complete",
    sessionID: input.sessionID,
    messageID: input.assistantMessage.id,
    finishReason: value.finishReason,
    usage: value.usage,
    cost: Session.getUsage({ model: input.model, usage: value.usage }).cost,
    timestamp: Date.now()
  })
  break
```

**修改位置 2**：`process()` 函数末尾（约第 328 行）

**保存完整 Response**：
```typescript
case "finish":
  // 保存最终完成状态
  await Trajectory.saveResponse({
    type: "complete",
    sessionID: input.sessionID,
    messageID: input.assistantMessage.id,
    finalMessage: currentText?.text,
    timestamp: Date.now()
  })
  break
```

---

#### 文件 4：`packages/opencode/src/session/message-v2.ts`

**修改位置 1**：`toModelMessages()` 函数（约第 438 行）

**保存消息转换前的原始数据**：
```typescript
// 在 toModelMessages 函数开头
await Trajectory.saveContext({
  type: "raw-messages",
  sessionID: // 从上下文中获取
  messages: input.map(m => ({
    id: m.info.id,
    role: m.info.role,
    parts: m.parts
  })),
  timestamp: Date.now()
})
```

---

#### 文件 5：`packages/opencode/src/session/compaction.ts`

**修改位置**：`process()` 函数（约第 92 行）

**保存上下文压缩事件**：
```typescript
export async function process(input: {
  // ... 现有参数
}) {
  // 在函数开头保存 compaction 事件
  await Trajectory.saveTrajectory({
    type: "compaction",
    sessionID: input.sessionID,
    parentID: input.parentID,
    auto: input.auto,
    messageCount: input.messages.length,
    timestamp: Date.now()
  })
  // ... 现有代码
}
```

---

#### 文件 6：`packages/opencode/src/session/index.ts`

**修改位置**：`fork()` 函数（约第 158 行）

**保存会话分叉事件**：
```typescript
export const fork = fn(
  z.object({
    sessionID: Identifier.schema("session"),
    messageID: Identifier.schema("message").optional(),
  }),
  async (input) => {
    // 在 fork 操作前保存
    await Trajectory.saveTrajectory({
      type: "session-fork",
      originalSessionID: input.sessionID,
      forkMessageID: input.messageID,
      timestamp: Date.now()
    })
    // ... 现有代码
  }
)
```

---

## 四、数据结构定义

### 4.1 PromptData
```typescript
interface PromptData {
  type: "system" | "user" | "agent" | "instruction"
  sessionID: string
  messageID?: string
  agent?: string
  model?: {
    providerID: string
    modelID: string
  }
  prompts?: string[]
  system?: string
  parts?: Array<{
    type: string
    content: string | object
  }>
  timestamp: number
}
```

### 4.2 ContextData
```typescript
interface ContextData {
  type: "message-history" | "raw-messages" | "session-state"
  sessionID: string
  step?: number
  messages?: Array<{
    id: string
    role: "user" | "assistant"
    parts: MessageV2.Part[]
  }>
  state?: object
  timestamp: number
}
```

### 4.3 ResponseData
```typescript
interface ResponseData {
  type: "header" | "step-complete" | "complete" | "error"
  sessionID: string
  messageID?: string
  model?: string
  provider?: string
  finishReason?: string
  usage?: {
    inputTokens: number
    outputTokens: number
    reasoningTokens?: number
  }
  cost?: number
  finalMessage?: string
  error?: string
  timestamp: number
}
```

### 4.4 StepData
```typescript
interface StepData {
  sessionID: string
  messageID: string
  stepType: "start" | "reasoning-start" | "reasoning-delta" | "tool-call-start" | "tool-call" | "tool-result" | "text-start" | "text-delta"
  reasoningId?: string
  toolName?: string
  toolCallId?: string
  input?: object
  result?: object
  timestamp: number
}
```

### 4.5 TrajectoryData
```typescript
interface TrajectoryData {
  type: "compaction" | "session-fork" | "session-start" | "session-end"
  sessionID: string
  parentID?: string
  forkMessageID?: string
  messageCount?: number
  auto?: boolean
  timestamp: number
}
```

---

## 五、输出文件结构

### 5.1 保存目录结构

```
./trajectory/
├── {sessionID}/
│   ├── prompt/
│   │   ├── {timestamp}-system.json
│   │   ├── {timestamp}-user.json
│   │   └── {timestamp}-agent.json
│   ├── context/
│   │   ├── {timestamp}-history.json
│   │   └── {timestamp}-raw.json
│   ├── response/
│   │   ├── {timestamp}-step-{n}.json
│   │   └── {timestamp}-final.json
│   ├── step/
│   │   ├── {timestamp}-{stepType}.json
│   │   └── ...
│   └── trajectory.json
```

### 5.2 文件命名规则

- 时间戳格式：`{YYYYMMDD-HHmmss.SSS}`
- 文件名格式：`{timestamp}-{type}[-{detail}].json`

---

## 六、配置项建议

在 `packages/opencode/src/config/config.ts` 中添加配置：

```typescript
interface Config {
  // ... 现有配置

  trajectory?: {
    enabled: boolean
    dir: string  // 保存目录，默认为 "./trajectory"
    savePrompt: boolean      // 默认 true
    saveContext: boolean     // 默认 true
    saveResponse: boolean    // 默认 true
    saveSteps: boolean       // 默认 true
    format: "json" | "jsonl" // 默认 "json"
  }

  // ... 其他配置
}
```

---

## 七、修改优先级

### 高优先级（核心功能）
1. `session/prompt.ts` - 保存 user prompt 和 system prompt
2. `session/processor.ts` - 保存 step 轨迹数据
3. 新建 `trajectory/trajectory.ts` - 数据保存模块

### 中优先级（补充功能）
4. `session/llm.ts` - 保存 LLM 请求头信息
5. `session/message-v2.ts` - 保存原始消息数据

### 低优先级（可选功能）
6. `session/compaction.ts` - 保存上下文压缩事件
7. `session/index.ts` - 保存会话分叉事件

---

## 八、注意事项

1. **性能影响**：数据保存是异步操作，不应阻塞主流程
2. **存储空间**：考虑添加自动清理机制，限制保存的数据量
3. **敏感信息**：注意过滤 API keys、tokens 等敏感信息
4. **向后兼容**：确保修改不影响原有功能
5. **测试**：编写单元测试验证数据保存的正确性

---

## 九、总结

本方案涉及的核心修改点：

| 文件 | 修改点 | 保存的数据 |
|------|--------|----------|
| `session/prompt.ts` | `createUserMessage()`, `loop()` | user prompt, system prompt, context |
| `session/llm.ts` | `stream()` | LLM request header |
| `session/processor.ts` | `process()` 全循环 | step 轨迹, tool calls, responses |
| `session/message-v2.ts` | `toModelMessages()` | 原始消息数据 |
| `session/compaction.ts` | `process()` | compaction 事件 |
| `session/index.ts` | `fork()` | session fork 事件 |
| `trajectory/trajectory.ts` | **新建** | 数据保存模块 |
