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

## 3. Morph Fast Apply Pipeline

Высокоскоростной пайплайн редактирования кода с использованием специализированной Morph модели. Позволяет применять изменения к коду со скоростью 4,500+ токенов/сек с точностью 98%.

**Расположение:** `src/tools/morph-editor.ts:42-143`

**Требования:** Переменная окружения `MORPH_API_KEY` должна быть установлена

**Промты используемые:**
1. Инструкции для главного агента по использованию `edit_file` tool (см. PROMPTS_DOCUMENTATION.md раздел 3.1)
2. XML-промт для Morph API модели

**ASCII схема:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MORPH FAST APPLY PIPELINE                            │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────┐
│ Main Agent decides to    │ ← Called from Main Message Processing Pipeline
│ use edit_file tool       │   via executeTool()
└────────┬─────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Extract parameters from tool_call (line 48):          │
│ - targetFile: string                                   │
│ - instructions: string (что мы делаем)                 │
│ - codeEdit: string (код с // ... existing code ...)   │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Resolve path and check exists (line 48-55)            │
│ path.resolve(targetFile)                               │
│ fs.pathExists(resolvedPath)                            │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──┐
      │File │ No   ┌─────────────────────────────────┐
      │exist│─────→│ Return error:                   │
      │ ?   │      │ "File not found: {targetFile}"  │
      └──┬──┘      └─────────────────────────────────┘
         │ Yes
         ▼
┌────────────────────────────────────────────────────────┐
│ Check MORPH_API_KEY configured (line 57-62)           │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──┐
      │ Key │ No   ┌─────────────────────────────────┐
      │ set?│─────→│ Return error:                   │
      │     │      │ "MORPH_API_KEY not configured"  │
      └──┬──┘      └─────────────────────────────────┘
         │ Yes
         ▼
┌────────────────────────────────────────────────────────┐
│ Read initial code (line 65)                           │
│ initialCode = await fs.readFile(resolvedPath, "utf-8")│
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Request user confirmation (line 68-86)                │
│ → See Confirmation System Flow                         │
│                                                        │
│ Show:                                                  │
│ - Operation: "Edit file with Morph Fast Apply"        │
│ - Filename: targetFile                                │
│ - Content:                                             │
│   Instructions: {instructions}                         │
│   Edit: {codeEdit}                                    │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──┐
      │Conf-│ No   ┌─────────────────────────────────┐
      │irmed│─────→│ Return error:                   │
      │ ?   │      │ "File edit cancelled by user"   │
      └──┬──┘      └─────────────────────────────────┘
         │ Yes
         ▼
┌────────────────────────────────────────────────────────┐
│ Call Morph API (line 89, 111-143)                     │
│ callMorphApply(instructions, initialCode, codeEdit)   │
│                                                        │
│ API Request:                                           │
│ ┌──────────────────────────────────────────────┐     │
│ │ POST https://api.morphllm.com/v1/chat/       │     │
│ │      completions                              │     │
│ │                                               │     │
│ │ Headers:                                      │     │
│ │   Authorization: Bearer {MORPH_API_KEY}       │     │
│ │   Content-Type: application/json              │     │
│ │                                               │     │
│ │ Body: {                                       │     │
│ │   model: "morph-v3-large",                    │     │
│ │   messages: [{                                │     │
│ │     role: "user",                             │     │
│ │     content: "<instruction>...</instruction>  │     │
│ │               <code>...</code>                │     │
│ │               <update>...</update>"           │     │
│ │   }]                                          │     │
│ │ }                                             │     │
│ └──────────────────────────────────────────────┘     │
│                                                        │
│ PROMPT STRUCTURE:                                     │
│ <instruction>{instructions}</instruction>             │
│ <code>{initialCode}</code>                            │
│ <update>{codeEdit}</update>                           │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Morph API Response:                                    │
│ {                                                      │
│   choices: [{                                          │
│     message: {                                         │
│       content: "{полный обновленный код файла}"        │
│     }                                                  │
│   }]                                                   │
│ }                                                      │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Extract merged code from response (line 136)          │
│ mergedCode = response.data.choices[0].message.content  │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Write merged code to file (line 92)                   │
│ await fs.writeFile(resolvedPath, mergedCode, "utf-8") │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Generate diff for display (line 95-97)                │
│ const diff = generateDiff(oldLines, newLines, file)   │
│ → Unified diff format with 3 lines context            │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Return ToolResult (line 99-102)                       │
│ {                                                      │
│   success: true,                                       │
│   output: diff (показывает изменения)                 │
│ }                                                      │
└────────────────────────────────────────────────────────┘
```

**Данные передаваемые между компонентами:**

```typescript
// От главного агента → Morph tool
toolCall: GrokToolCall = {
  id: "call_abc123",
  type: "function",
  function: {
    name: "edit_file",
    arguments: JSON.stringify({
      target_file: "src/utils/helper.ts",
      instructions: "I am adding error handling to the parseData function",
      code_edit: `
// ... existing code ...
export function parseData(input: string) {
  try {
    return JSON.parse(input);
  } catch (error) {
    console.error('Failed to parse data:', error);
    return null;
  }
}
// ... existing code ...
      `
    })
  }
}

// Read from file system
initialCode: string = `
import { SomeType } from './types';

export function parseData(input: string) {
  return JSON.parse(input);
}

export function otherFunction() {
  // some code
}
`

// Sent to Morph API
morphPrompt: string = `
<instruction>I am adding error handling to the parseData function</instruction>
<code>
import { SomeType } from './types';

export function parseData(input: string) {
  return JSON.parse(input);
}

export function otherFunction() {
  // some code
}
</code>
<update>
// ... existing code ...
export function parseData(input: string) {
  try {
    return JSON.parse(input);
  } catch (error) {
    console.error('Failed to parse data:', error);
    return null;
  }
}
// ... existing code ...
</update>
`

// Received from Morph API
mergedCode: string = `
import { SomeType } from './types';

export function parseData(input: string) {
  try {
    return JSON.parse(input);
  } catch (error) {
    console.error('Failed to parse data:', error);
    return null;
  }
}

export function otherFunction() {
  // some code
}
`

// Returned to main agent
toolResult: ToolResult = {
  success: true,
  output: `
@@ -2,7 +2,11 @@
 import { SomeType } from './types';

-export function parseData(input: string) {
-  return JSON.parse(input);
+export function parseData(input: string) {
+  try {
+    return JSON.parse(input);
+  } catch (error) {
+    console.error('Failed to parse data:', error);
+    return null;
+  }
 }
  `
}
```

**Ключевые моменты:**

1. **Двухуровневая система промтов:**
   - Уровень 1: Главный агент получает инструкции как использовать `edit_file`
   - Уровень 2: Morph модель получает XML-промт с instruction, code, update

2. **Marker system:**
   - `// ... existing code ...` маркеры показывают где находится неизменённый код
   - Morph модель "понимает" что нужно сохранить код между маркерами
   - Главный агент должен использовать эти маркеры в `code_edit`

3. **Скорость:**
   - Morph специализирована на быстром применении изменений
   - Не нужно генерировать весь файл - только применить правки
   - 4,500+ токенов/сек vs ~100 токенов/сек для обычной генерации

4. **Точность:**
   - 98% accuracy для code edits
   - Сохраняет форматирование и стиль кода
   - Минимизирует случайные изменения

---

## 4. File Operations Pipelines

Пайплайны для базовых файловых операций: просмотр, создание и редактирование файлов.

### 4.1. View File Pipeline

**Расположение:** `src/tools/text-editor.ts:11-69`

**Назначение:** Просмотр содержимого файла или листинга директории с опциональной пагинацией.

**ASCII схема:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         VIEW FILE PIPELINE                              │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────┐
│ Main Agent calls         │ ← Parameters: path, start_line?, end_line?
│ view_file tool           │
└────────┬─────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Resolve path (line 16)                                │
│ const resolvedPath = path.resolve(filePath)            │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Check exists (line 18)                                │
│ if (!fs.pathExists(resolvedPath))                     │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──────┐
      │ Exists? │ No   ┌─────────────────────────────────┐
      │         │─────→│ Return error:                   │
      │         │      │ "Path not found: {filePath}"    │
      └──┬──────┘      └─────────────────────────────────┘
         │ Yes
         ▼
      ┌──┴────────┐
      │ Directory │ Yes  ┌────────────────────────────────┐
      │ ?         │─────→│ List directory (line 21-26)    │
      └──┬────────┘      │ - Get all entries              │
         │ No            │ - Format as tree               │
         │               │ - Return listing               │
         │               └────────────────────────────────┘
         ▼
┌────────────────────────────────────────────────────────┐
│ Read file content (line 29)                           │
│ const content = await fs.readFile(resolvedPath)       │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Split into lines (line 30)                            │
│ const lines = content.split('\n')                     │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴────────┐
      │ viewRange │ Yes  ┌────────────────────────────────┐
      │ specified?│─────→│ Extract range (line 32-42)     │
      └──┬────────┘      │ - Slice lines[start...end]     │
         │ No            │ - Add line numbers             │
         │               │ - Return formatted             │
         │               └────────────────────────────────┘
         ▼
      ┌──┴────────┐
      │ Lines > 10│ Yes  ┌────────────────────────────────┐
      │ ?         │─────→│ Return first 10 + message      │
      └──┬────────┘      │ (line 45-56)                   │
         │ No            │ "+X more lines available"      │
         │               └────────────────────────────────┘
         ▼
┌────────────────────────────────────────────────────────┐
│ Return full file with line numbers (line 58-62)       │
│ Format: "1: line content"                              │
└────────────────────────────────────────────────────────┘
```

**Выходные форматы:**

```typescript
// Директория
output: `Contents of ./src/:
  file1.ts
  file2.ts
  subdirectory/
`

// Файл с range
output: `10: function example() {
11:   return true;
12: }
`

// Большой файл (>10 строк)
output: `1: import ...
2: export ...
...
10: }
+45 more lines available (use start_line and end_line to view more)
`

// Полный файл
output: `1: import ...
2: export ...
3: ...
15: }
`
```

---

### 4.2. Create File Pipeline

**Расположение:** `src/tools/text-editor.ts:166-228`

**Назначение:** Создание нового файла с указанным содержимым.

**ASCII схема (сокращённая):**

```
┌──────────────────────────┐
│ call create_file         │ ← Parameters: path, content
└────────┬─────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Request user confirmation (line 171-192)              │
│ Show: Preview of file content to be created           │
└────────┬───────────────────────────────────────────────┘
         │
         ▼ confirmed
┌────────────────────────────────────────────────────────┐
│ Create directory path if needed (line 204)            │
│ await fs.ensureDir(path.dirname(resolvedPath))        │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Write file (line 205)                                 │
│ await fs.writeFile(resolvedPath, content, "utf-8")    │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Add to edit history (line 207-211)                    │
│ For undo support                                       │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Generate diff showing new file (line 214-216)         │
│ Return ToolResult with diff                            │
└────────────────────────────────────────────────────────┘
```

---

### 4.3. String Replace Pipeline

**Расположение:** `src/tools/text-editor.ts:71-164`

**Назначение:** Замена текста в существующем файле с поддержкой fuzzy matching.

**ASCII схема (сокращённая):**

```
┌──────────────────────────┐
│ call str_replace_editor  │ ← Parameters: path, old_str, new_str, replace_all?
└────────┬─────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Read file content (line 87)                           │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──────┐
      │old_str  │ No   ┌────────────────────────────────┐
      │ found?  │─────→│ Try fuzzy match (line 90-93)   │
      └──┬──────┘      │ For multi-line functions       │
         │ Yes          └────────┬───────────────────────┘
         │                       │
         │                       ▼
         │                  ┌────┴────┐
         │                  │ Found?  │ No → Return error
         │                  └────┬────┘
         │                       │ Yes
         │◄──────────────────────┘
         ▼
┌────────────────────────────────────────────────────────┐
│ Request user confirmation (line 110-136)              │
│ Show: Diff preview of changes                         │
└────────┬───────────────────────────────────────────────┘
         │
         ▼ confirmed
┌────────────────────────────────────────────────────────┐
│ Replace content (line 138-141)                        │
│ if (replaceAll): split + join                         │
│ else: replace first occurrence                        │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Write file + generate diff                            │
│ Return ToolResult with diff                            │
└────────────────────────────────────────────────────────┘
```

**Fuzzy Matching:**
- Используется для многострочных функций
- Нормализует пробелы и кавычки
- Сопоставляет структуру кода, а не точный текст
- См. `src/tools/text-editor.ts:411-454`

---

## 5. Search Operations Pipeline

Унифицированный поиск по содержимому файлов и именам файлов с использованием ripgrep.

**Расположение:** `src/tools/search.ts:38-428`

**ASCII схема (упрощённая):**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       SEARCH OPERATIONS PIPELINE                        │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────┐
│ call search tool         │ ← Parameters: query, search_type, options...
└────────┬─────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Determine search_type (line 48)                       │
│ - "text": search in file contents                     │
│ - "files": search file names                          │
│ - "both": both searches (default)                     │
└────────┬───────────────────────────────────────────────┘
         │
    ┌────┴─────┐
    │          │
    ▼          ▼
┌─────────┐ ┌─────────────────────────────────────────┐
│ Text    │ │ Files                                   │
│ Search  │ │ Search                                  │
└────┬────┘ └────┬────────────────────────────────────┘
     │           │
     │           ▼
     │      ┌─────────────────────────────────────────┐
     │      │ findFilesByPattern() (line 259-339)    │
     │      │ - Walk directory tree (max depth: 10)  │
     │      │ - Calculate file scores                │
     │      │ - Return sorted results                │
     │      └────┬────────────────────────────────────┘
     │           │
     ▼           │
┌──────────────────────────────────────────────┐        │
│ executeRipgrep() (line 112-222)             │        │
│                                              │        │
│ Build ripgrep arguments:                    │        │
│ - --json --with-filename --line-number      │        │
│ - --ignore-case (if not case_sensitive)     │        │
│ - --word-regexp (if whole_word)             │        │
│ - --fixed-strings (if not regex)            │        │
│ - --max-count N (if max_results)            │        │
│ - --type filters (if file_types)            │        │
│ - --glob patterns (include/exclude)         │        │
│ - Default excludes: .git, node_modules      │        │
│                                              │        │
│ Spawn ripgrep process                        │        │
│ Parse JSON output line by line              │        │
│ Extract: file, line, column, text, match    │        │
└──────────────┬───────────────────────────────┘        │
               │                                        │
               └──────────┬─────────────────────────────┘
                          │
                          ▼
               ┌──────────────────────────────────────┐
               │ Format unified results (line 91-95) │
               │ - Combine text and file results     │
               │ - Return formatted string            │
               └──────────┬───────────────────────────┘
                          │
                          ▼
               ┌──────────────────────────────────────┐
               │ Return ToolResult                    │
               │ { success: true, output: "..." }     │
               └──────────────────────────────────────┘
```

**Ripgrep команда пример:**

```bash
rg --json --with-filename --line-number --column \
   --no-heading --color=never --ignore-case \
   --max-count 50 --type ts \
   --glob '*.tsx' --glob '!*.test.ts' \
   --no-require-git --follow \
   --glob '!.git/**' --glob '!node_modules/**' \
   "search query" /path/to/directory
```

**Scoring для file search:**
- Exact match: 100
- Contains query: 80
- Path contains: 60
- Fuzzy match: 10-40

---

## 6. Todo List Management Pipeline

Создание и обновление визуальных todo списков для планирования задач.

**Расположение:** `src/tools/todo-tool.ts`

### 6.1. Create Todo List (сокращённая схема)

```
call create_todo_list → Validate todos → Store → Format with colors → Return
```

**Цветовое кодирование (ANSI):**
- `\x1b[32m` (Green): completed ●
- `\x1b[36m` (Cyan): in_progress ◐
- `\x1b[37m` (White): pending ○

**Приоритеты:**
- 🔴 high
- 🟡 medium
- 🟢 low

### 6.2. Update Todo List (сокращённая схема)

```
call update_todo_list → Find todos by ID → Update fields → Format → Return
```

---

## 7. Bash Command Execution Pipeline

Выполнение системных команд с поддержкой подтверждения и специальной обработки `cd`.

**Расположение:** `src/tools/bash.ts:13-69`

**ASCII схема (сокращённая):**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   BASH COMMAND EXECUTION PIPELINE                       │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────┐
│ call bash tool           │ ← Parameters: command, timeout?
└────────┬─────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Request user confirmation (line 16-32)                │
│ Show: Command + Working directory                     │
└────────┬───────────────────────────────────────────────┘
         │
         ▼ confirmed
      ┌──┴──────┐
      │ cd      │ Yes  ┌────────────────────────────────┐
      │ command?│─────→│ Special handling (line 34-49)  │
      └──┬──────┘      │ - Extract directory            │
         │ No          │ - Call process.chdir()         │
         │             │ - Return new path              │
         │             └────────────────────────────────┘
         ▼
┌────────────────────────────────────────────────────────┐
│ Execute command via exec() (line 51-55)               │
│ Options:                                               │
│ - cwd: this.currentDirectory                          │
│ - timeout: 30000ms (default)                          │
│ - maxBuffer: 1MB                                       │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Capture stdout and stderr                             │
│ Return combined output (line 57)                       │
│ Format: stdout + "\nSTDERR:\n" + stderr               │
└────────────────────────────────────────────────────────┘
```

**Особенности:**
- `cd` команды меняют внутреннее состояние `currentDirectory`
- Timeout по умолчанию: 30 секунд
- Stderr добавляется в output с префиксом "STDERR:"

---

## 8. Confirmation System Flow

Система подтверждения пользователя для чувствительных операций.

**Расположение:** `src/utils/confirmation-service.ts`

**ASCII схема:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CONFIRMATION SYSTEM FLOW                           │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────┐
│ Tool wants to execute sensitive  │ (file/bash operation)
│ operation                        │
└────────┬─────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Check session flags (line 50-56)                      │
│ sessionFlags = {                                       │
│   allOperations: boolean,                             │
│   fileOperations: boolean,                            │
│   bashCommands: boolean                               │
│ }                                                      │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴─────────┐
      │ Any flag   │ Yes  ┌─────────────────────────────┐
      │ allows it? │─────→│ Skip confirmation           │
      └──┬─────────┘      │ Execute immediately         │
         │ No             └─────────────────────────────┘
         ▼
┌────────────────────────────────────────────────────────┐
│ Emit 'confirmation-requested' event (line 74-76)      │
│ EventEmitter → UI listens for this                    │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ UI shows confirmation dialog                          │
│ - Operation name                                       │
│ - Filename (if applicable)                            │
│ - Content preview                                      │
│ - Checkbox: "Don't ask again for [operation type]"    │
│                                                        │
│ User chooses:                                          │
│ - [Approve]                                            │
│ - [Approve All] (sets allOperations flag)             │
│ - [Deny]                                               │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ Wait for UI response via Promise (line 78)            │
│ resolver called by UI event handler                    │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
      ┌──┴──────────┐
      │ Don't ask   │ Yes  ┌────────────────────────────┐
      │ again?      │─────→│ Set session flag (81-88)   │
      └──┬──────────┘      │ - fileOperations: true     │
         │ No              │ - bashCommands: true       │
         │                 │ - allOperations: true      │
         │                 └────────────────────────────┘
         ▼
      ┌──┴──────┐
      │Approved?│ Yes  ┌─────────────────────────────────┐
      │         │─────→│ Return { confirmed: true, ... } │
      └──┬──────┘      └─────────────────────────────────┘
         │ No
         ▼
┌────────────────────────────────────────────────────────┐
│ Return { confirmed: false, feedback?: string }        │
│ Tool returns error to agent                            │
└────────────────────────────────────────────────────────┘
```

**Session Flags:**

| Flag | Effect | Set By |
|------|--------|--------|
| `allOperations` | Bypass ALL confirmations | Shift+Tab toggle, "Approve All" |
| `fileOperations` | Bypass file ops only | "Don't ask again" in file dialog |
| `bashCommands` | Bypass bash only | "Don't ask again" in bash dialog |

**Special Cases:**
- `/commit-and-push` command implicitly sets `allOperations = true`
- Headless mode sets `allOperations = true` at initialization
- Flags reset when session ends

---

## Заключение

Эта документация охватывает все основные пайплайны в Grok CLI:

### Промт-пайплайны:
1. **Main Message Processing** - основной цикл агента с tool execution
2. **Commit Generation** - AI-генерация commit messages
3. **Morph Fast Apply** - высокоскоростное редактирование кода

### Tool-пайплайны:
4. **File Operations** - view, create, str_replace
5. **Search** - текстовый и файловый поиск
6. **Todo Management** - планирование задач
7. **Bash Execution** - выполнение команд
8. **Confirmation** - система подтверждений

### Ключевые архитектурные паттерны:

**1. Agent Loop Pattern**
```
while (toolRounds < maxToolRounds && hasToolCalls) {
  response = callAPI()
  if (response.tool_calls) {
    results = executeTools()
    addToContext()
    continue
  }
  break
}
```

**2. Streaming Pattern**
```
for await (chunk of stream) {
  yield content | tool_calls | tool_result | token_count | done
}
```

**3. Confirmation Pattern**
```
if (!sessionFlag) {
  confirmed = await requestConfirmation()
  if (confirmed.dontAskAgain) setSessionFlag()
  if (!confirmed) return error
}
proceed()
```

**4. Two-Level Prompting (Morph)**
```
Level 1: Main Agent → knows how to use edit_file
Level 2: Morph Model → applies edits with XML prompt
```

**5. Context Accumulation**
```
messages[] += user_message
messages[] += assistant_response
messages[] += tool_results
→ Full context in every API call
```

### Данные между промтами:

Все промты связаны через единый массив `messages`:
```typescript
messages: GrokMessage[] = [
  { role: "system", content: systemPrompt },
  { role: "user", content: userMessage },
  { role: "assistant", content: response, tool_calls: [...] },
  { role: "tool", tool_call_id: id, content: result },
  // ... цикл продолжается с полным контекстом
]
```

Это обеспечивает:
- **Память** - агент помнит все предыдущие действия
- **Контекст** - каждый tool call имеет полную историю
- **Согласованность** - решения основаны на всей conversation

---

**Конец документации Agent Pipelines**

