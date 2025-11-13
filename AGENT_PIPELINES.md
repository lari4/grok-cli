# Grok CLI - Agent Pipelines Documentation

Полная документация всех пайплайнов и схем работы агента в Grok CLI приложении.

## Содержание

1. [Main Message Processing Pipeline](#1-main-message-processing-pipeline)
2. [Commit Message Generation Pipeline](#2-commit-message-generation-pipeline)
3. [Morph Fast Apply Pipeline](#3-morph-fast-apply-pipeline)
4. [File Operations Pipelines](#4-file-operations-pipelines)
5. [Search Operations Pipeline](#5-search-operations-pipeline)
6. [Todo List Management Pipeline](#6-todo-list-management-pipeline)
7. [Bash Command Execution Pipeline](#7-bash-command-execution-pipeline)
8. [Confirmation System Flow](#8-confirmation-system-flow)

---

## 1. Main Message Processing Pipeline

Основной пайплайн обработки сообщений пользователя. Существует в двух вариантах: streaming (для UI) и non-streaming (для headless режима).

### 1.1. Non-Streaming Pipeline

**Расположение:** `src/agent/grok-agent.ts:203-363`

**Назначение:** Обработка пользовательского запроса с полным ответом в конце (используется в headless режиме, например, для commit generation).

**Входные данные:**
- `message: string` - текст сообщения от пользователя

**Выходные данные:**
- `ChatEntry[]` - массив всех записей чата (сообщения пользователя, ассистента, tool calls, результаты)

**ASCII схема потока данных:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MAIN MESSAGE PROCESSING PIPELINE                     │
│                          (Non-Streaming Mode)                           │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐
│  User Message    │ ← Input: message: string
└────────┬─────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Create ChatEntry & Add to history (line 205-210)      │
│ - type: "user"                                         │
│ - content: message                                     │
│ - timestamp: new Date()                                │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Add to messages array as GrokMessage (line 211-214)   │
│ - role: "user"                                         │
│ - content: message                                     │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Get all tools via getAllGrokTools() (line 218)        │
│ → Returns GrokTool[] (built-in + MCP tools)           │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Call grokClient.chat() (line 219-226)                 │
│ Parameters:                                            │
│ - messages: GrokMessage[]                              │
│ - tools: GrokTool[]                                    │
│ - search_parameters: auto/off (based on keywords)     │
│ Returns: GrokChatResponse                              │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│         AGENT LOOP (max 400 rounds)                    │
│         toolRounds < maxToolRounds                     │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──┐
      │ Has │ No   ┌─────────────────────────────────┐
      │tool │─────→│ Add final assistant response    │
      │call?│      │ Break loop (line 325-337)       │
      └──┬──┘      └─────────────────────────────────┘
         │ Yes
         ▼
┌────────────────────────────────────────────────────────┐
│ Add assistant message to history (line 244-251)       │
│ - type: "assistant"                                    │
│ - content: response.content                            │
│ - toolCalls: response.tool_calls                       │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Create tool_call entries (line 261-270)               │
│ For each tool_call:                                    │
│ - type: "tool_call"                                    │
│ - toolCall: { id, name, args }                         │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Execute each tool via executeTool() (line 274)        │
│ → See Tool Execution Pipeline                          │
│ Returns: ToolResult { success, output/error }         │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Update entries with results (line 277-302)            │
│ - Change type from "tool_call" to "tool_result"       │
│ - Add toolResult property                              │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Add tool results to messages (line 305-311)           │
│ - role: "tool"                                         │
│ - tool_call_id: id                                     │
│ - content: result.output or result.error              │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Call grokClient.chat() again with updated messages    │
│ → Continue loop with new context                      │
└────────┬───────────────────────────────────────────────┘
         │
         └──────────┐ Loop back to "Has tool call?" check
                    │
         ┌──────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Return ChatEntry[] (line 353)                         │
│ Contains full conversation history:                    │
│ - user messages                                        │
│ - assistant messages                                   │
│ - tool calls                                           │
│ - tool results                                         │
└────────────────────────────────────────────────────────┘
```

**Ключевые моменты:**

1. **Система промтов:**
   - Системный промт добавляется один раз при инициализации агента (см. `src/agent/grok-agent.ts:88-151`)
   - Содержит инструкции о доступных инструментах, правилах работы, гайдлайнах

2. **Контекст:**
   - Все сообщения (user, assistant, tool results) добавляются в массив `messages`
   - Каждый следующий вызов API содержит полную историю разговора
   - Это позволяет агенту "помнить" предыдущие действия и результаты

3. **Безопасность:**
   - Максимум 400 раундов tool execution предотвращает бесконечные циклы
   - Конфигурируется через параметр `maxToolRounds`

4. **Данные между промтами:**
   ```typescript
   // От пользователя к агенту
   User message → System prompt + User message → Grok API

   // От Grok API к инструментам
   Response with tool_calls → executeTool(toolCall) → ToolResult

   // От инструментов обратно к агенту
   ToolResult → Added to messages → Next Grok API call with full context
   ```

---

### 1.2. Streaming Pipeline

**Расположение:** `src/agent/grok-agent.ts:395-634`

**Назначение:** Обработка с потоковой передачей результатов для real-time UI обновлений.

**Входные данные:**
- `message: string` - текст сообщения от пользователя
- `cancelSignal?: AbortSignal` - опциональный сигнал для отмены

**Выходные данные:**
- `AsyncGenerator<StreamingChunk>` - генератор потоковых чанков

**Типы StreamingChunk:**
```typescript
type StreamingChunk =
  | { type: "content", content: string }           // Текст ответа (по частям)
  | { type: "tool_calls", toolCalls: GrokToolCall[] } // Все tool calls сразу
  | { type: "tool_result", toolCall, toolResult }  // Результат каждого tool
  | { type: "token_count", tokenCount: number }    // Обновление счетчика токенов
  | { type: "done" }                               // Сигнал завершения
```

**ASCII схема потока данных:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MAIN MESSAGE PROCESSING PIPELINE                     │
│                            (Streaming Mode)                             │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐
│  User Message    │ ← Input: message: string, cancelSignal?: AbortSignal
└────────┬─────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Create AbortController (line 399)                     │
│ - For cancellation support                            │
│ - Combines with user-provided signal                  │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Add user message to history & messages (line 402-408) │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Calculate input token count (line 411-417)            │
│ - Count tokens in all messages                        │
│ - Update this.inputTokens                             │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│         AGENT LOOP (max 400 rounds)                    │
│         toolRounds < maxToolRounds                     │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Check cancellation (line 428-435)                     │
│ if (abortController.signal.aborted) return             │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Open stream: grokClient.chatStream() (line 439-446)   │
│ Returns: AsyncIterable<GrokStreamChunk>               │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│         STREAM ACCUMULATION LOOP                       │
│         For each chunk in stream                       │
└────────┬───────────────────────────────────────────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌───────┐ ┌──────────────────────────────────────┐
│ Text  │ │ Accumulate with messageReducer       │
│ chunk │→│ (line 465)                           │
└───────┘ │ - Builds up complete message         │
          │ - Detects complete tool_calls        │
          └──────┬───────────────────────────────┘
                 │
                 ▼
          ┌─────────────────────────────────────┐
          │ YIELD content chunk (line 496-499)  │
          │ { type: "content", content: delta } │───→ To UI
          └─────────────────────────────────────┘
                 │
                 ▼
          ┌─────────────────────────────────────┐
          │ Update token count every 250ms      │
          │ (line 502-509)                      │
          │ YIELD { type: "token_count", ... }  │───→ To UI
          └──────┬──────────────────────────────┘
                 │
                 └──────┐ Continue stream
                        │
         ┌──────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Stream complete - accumulated message ready            │
│ Add to this.messages (line 514-521)                    │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──┐
      │ Has │ No   ┌─────────────────────────────────┐
      │tool │─────→│ Break loop (line 595)           │
      │call?│      │ YIELD { type: "done" }          │───→ To UI
      └──┬──┘      └─────────────────────────────────┘
         │ Yes
         ▼
┌────────────────────────────────────────────────────────┐
│ Increment tool rounds (line 531)                      │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ YIELD tool_calls (line 535-539)                       │
│ { type: "tool_calls", toolCalls: [...] }              │───→ To UI
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│         TOOL EXECUTION LOOP                            │
│         For each tool_call in tool_calls               │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Check cancellation (line 546-549)                     │
│ if aborted: YIELD error and break                     │───→ To UI
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Execute tool: executeTool(toolCall) (line 556)        │
│ → See Tool Execution Pipeline                          │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ YIELD tool_result (line 563-571)                      │
│ { type: "tool_result", toolCall, toolResult }         │───→ To UI
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Add tool result to messages (line 573-578)            │
│ - role: "tool"                                         │
│ - tool_call_id: id                                     │
│ - content: result                                      │
└────────┬───────────────────────────────────────────────┘
         │
         └──────┐ Next tool or end of tools
                │
         ┌──────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Update token count after tools (line 587-590)         │
│ YIELD { type: "token_count", tokenCount }             │───→ To UI
└────────┬───────────────────────────────────────────────┘
         │
         └──────────┐ Loop back to start new API stream
                    │
         ┌──────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ All tool rounds complete                               │
│ YIELD { type: "done" } (line 607)                     │───→ To UI
└────────────────────────────────────────────────────────┘
```

**Ключевые моменты:**

1. **Real-time обновления:**
   - Контент стримится по мере генерации (не ждет полного ответа)
   - Token count обновляется каждые 250ms
   - Tool calls и results отправляются сразу после выполнения

2. **Cancellation support:**
   - Пользователь может отменить операцию в любой момент
   - Проверка отмены перед каждым API вызовом и tool execution
   - Graceful shutdown с уведомлением UI

3. **UI Integration:**
   - Каждый yield обновляет UI через `setChatHistory()`
   - См. `src/hooks/use-input-handler.ts:610-737` для обработки чанков

4. **Message Accumulation:**
   - `messageReducer()` собирает фрагменты потока в полное сообщение
   - Детектирует завершение tool_calls когда имена функций полностью получены
   - Обеспечивает корректную работу с partial JSON

---

## 2. Commit Message Generation Pipeline

Специализированный пайплайн для автоматической генерации git commit messages на основе staged изменений. Использует AI для анализа `git status` и `git diff` и создания профессионального commit message.

**Расположение:**
- Headless режим: `src/index.ts:110-228`
- Интерактивный режим: `src/hooks/use-input-handler.ts:347-548`

**Триггер:** Команда `grok git commit-and-push` или `/commit-and-push` в чате

**Промты используемые:**
1. Системный промт агента (стандартный)
2. Специальный промт для генерации commit message (см. PROMPTS_DOCUMENTATION.md раздел 2.1)

### 2.1. Headless Mode Pipeline

**Назначение:** Выполнение commit и push без UI взаимодействия (напрямую из командной строки).

**ASCII схема:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│              COMMIT MESSAGE GENERATION PIPELINE (Headless)              │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────┐
│ Command: grok git commit-and-push│ ← Entry point (index.ts:403-404)
└────────┬─────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Create GrokAgent (line 117)                           │
│ - Load API key, base URL, model                       │
│ - Initialize system prompt                            │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Enable auto-approval (line 121)                       │
│ confirmationService.setSessionFlag("allOperations")   │
│ → Bypass all confirmations for bash/file operations   │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 1: Check for changes                             │
│ Execute: git status --porcelain (line 127-134)        │
│ via agent.executeBashCommand()                        │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──┐
      │Empty│ Yes  ┌─────────────────────────────────┐
      │ ?   │─────→│ Log error & Exit(1)             │
      └──┬──┘      │ "No changes to commit"          │
         │ No      └─────────────────────────────────┘
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 2: Stage all changes                             │
│ Execute: git add . (line 139-148)                     │
│ via agent.executeBashCommand()                        │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──┐
      │Error│ Yes  ┌─────────────────────────────────┐
      │ ?   │─────→│ Log error & Exit(1)             │
      └──┬──┘      │ "Failed to stage changes"       │
         │ No      └─────────────────────────────────┘
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 3: Get diff of staged changes                    │
│ Execute: git diff --cached (line 151)                 │
│ via agent.executeBashCommand()                        │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 4: Generate commit message prompt                │
│ (line 154-163)                                        │
│                                                        │
│ PROMPT TEMPLATE:                                      │
│ ┌────────────────────────────────────────────────┐   │
│ │ Generate a concise, professional git commit    │   │
│ │ message for these changes:                     │   │
│ │                                                 │   │
│ │ Git Status:                                    │   │
│ │ ${initialStatusResult.output}                  │   │
│ │                                                 │   │
│ │ Git Diff (staged changes):                     │   │
│ │ ${diffResult.output}                           │   │
│ │                                                 │   │
│ │ Follow conventional commit format              │   │
│ │ (feat:, fix:, docs:, etc.) and keep it        │   │
│ │ under 72 characters.                           │   │
│ │ Respond with ONLY the commit message,          │   │
│ │ no additional text.                            │   │
│ └────────────────────────────────────────────────┘   │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 5: Call AI for message generation                │
│ agent.processUserMessage(commitPrompt) (line 167)     │
│                                                        │
│ Flow через Main Pipeline:                             │
│ ┌────────────────────────────────────────────────┐   │
│ │ System Prompt (agent instructions)             │   │
│ │           +                                     │   │
│ │ User Message (commit prompt)                   │   │
│ │           ↓                                     │   │
│ │ Grok APICall                                   │   │
│ │           ↓                                     │   │
│ │ Response: "feat: add new search feature"       │   │
│ └────────────────────────────────────────────────┘   │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 6: Extract commit message (line 171-176)         │
│ Find last assistant entry in ChatEntry[]              │
│ Extract content from response                          │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 7: Clean commit message (line 184)               │
│ - Remove leading/trailing quotes                      │
│ - Trim whitespace                                      │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 8: Execute commit                                │
│ Execute: git commit -m "${cleanCommitMessage}"        │
│ (line 188-189)                                        │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──┐
      │Error│ Yes  ┌─────────────────────────────────┐
      │ ?   │─────→│ Log error & Exit(1)             │
      └──┬──┘      │ "Failed to create commit"       │
         │ No      └─────────────────────────────────┘
         ▼
┌────────────────────────────────────────────────────────┐
│ STEP 9: Push to remote                                │
│ Execute: git push (line 200)                          │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴───┐
      │Error?│ Yes  ┌─────────────────────────────────┐
      │"no   │─────→│ Try: git push -u origin HEAD    │
      │upstr"│      │ (line 207-209)                  │
      └──┬───┘      └────────┬────────────────────────┘
         │ No               │
         │                  ▼
         │              ┌───┴───┐
         │              │Error? │ Yes ┌──────────────┐
         │              │       │────→│Log & Exit(1) │
         │              └───┬───┘     └──────────────┘
         │                  │ No
         ▼                  │
┌────────────────────────┐  │
│ SUCCESS                │◄─┘
│ Exit(0)                │
└────────────────────────┘
```

**Данные передаваемые между шагами:**

```typescript
// Шаг 1 → Шаг 4
initialStatusResult: ToolResult {
  success: true,
  output: "M  src/file.ts\nA  src/new.ts\n..."
}

// Шаг 3 → Шаг 4
diffResult: ToolResult {
  success: true,
  output: "+function newFeature() {...}\n-old code\n..."
}

// Шаг 4 → Шаг 5
commitPrompt: string = "Generate a concise, professional git commit message..."

// Шаг 5 → Шаг 6
commitMessageEntries: ChatEntry[] = [
  { type: "user", content: commitPrompt },
  { type: "assistant", content: "feat: add new search feature" }
]

// Шаг 6 → Шаг 7
commitMessage: string = "feat: add new search feature"

// Шаг 7 → Шаг 8
cleanCommitMessage: string = "feat: add new search feature" (без кавычек)
```

**Ключевые моменты:**

1. **Auto-approval режим:**
   - Все bash команды выполняются без подтверждения
   - Критично для headless режима
   - Установлен через `confirmationService.setSessionFlag("allOperations", true)`

2. **Error handling:**
   - Каждый шаг проверяется на ошибки
   - При ошибке - немедленный exit с кодом 1
   - Логирование всех ошибок в stderr

3. **Git push логика:**
   - Сначала пытается простой `git push`
   - Если ошибка "no upstream branch" → пробует `git push -u origin HEAD`
   - Это покрывает случай первого push новой ветки

---

### 2.2. Interactive Mode Pipeline

**Расположение:** `src/hooks/use-input-handler.ts:347-548`

**Назначение:** Выполнение commit и push с real-time обновлениями UI и отображением прогресса.

**Отличия от headless режима:**

1. **Streaming responses:**
   - Использует `agent.processUserMessageStream()` для генерации commit message
   - Real-time отображение генерируемого текста

2. **Chat entries:**
   - Каждый шаг добавляет entry в chat history
   - Пользователь видит весь процесс

3. **Error handling:**
   - Ошибки отображаются в чате
   - Не прерывают сессию (в отличие от headless)

**Abbreviated ASCII схема (показывает отличия):**

```
┌─────────────────────────────────────────────────────────────────────────┐
│            COMMIT MESSAGE GENERATION PIPELINE (Interactive)             │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────┐
│ User types: /commit-and- │
│ push in chat             │
└────────┬─────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Add user command entry to chat (line 348-353)         │
│ → User sees: "User: /commit-and-push"                 │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Check git status                                       │
│ Add progress entry to chat (line 360-378)             │
│ → User sees: "Checking for changes..."                │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Add staged files: git add .                           │
│ Add progress entry to chat (line 399-413)             │
│ → User sees: "Staging files..."                       │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Generate commit message via STREAMING                  │
│ for await (chunk of stream) (line 433-476)            │
│                                                        │
│ → User sees: "Generating commit message..."           │
│   Then: "feat: add new..." (streaming character by    │
│   character)                                           │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Create commit with message                            │
│ Add result entry to chat (line 478-501)               │
│ → User sees: "✓ Commit created: feat: add new..."     │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Push to remote                                         │
│ Add result entry to chat (line 504-534)               │
│ → User sees: "✓ Successfully pushed to remote"        │
└────────────────────────────────────────────────────────┘
```

**Данные между промтами (то же что в headless, но через UI):**

```typescript
Chat History Updates:
[
  { type: "user", content: "/commit-and-push" },
  { type: "assistant", content: "Checking for changes..." },
  { type: "assistant", content: "Staging files..." },
  { type: "assistant", content: "Generating commit message...", streaming: true },
  { type: "assistant", content: "feat: add new search feature", streaming: false },
  { type: "assistant", content: "✓ Commit created: feat: add new search feature" },
  { type: "assistant", content: "✓ Successfully pushed to remote" }
]
```

**Ключевые моменты:**

1. **Real-time UI:**
   - Каждый этап виден пользователю
   - Streaming генерации commit message
   - Прогресс-индикаторы

2. **Non-blocking:**
   - Ошибки показываются в чате
   - Пользователь может продолжать работу
   - История сохраняется

3. **Same prompts:**
   - Использует те же промты что и headless
   - Та же логика генерации
   - Отличается только способ отображения

---

