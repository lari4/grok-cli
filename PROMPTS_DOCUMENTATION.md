# Grok CLI - AI Prompts Documentation

Полная документация всех AI промтов, используемых в Grok CLI приложении.

## Содержание

1. [Системные промты](#системные-промты)
2. [Промты для генерации контента](#промты-для-генерации-контента)
3. [Промты для редактирования кода](#промты-для-редактирования-кода)
4. [Описания инструментов (Tools)](#описания-инструментов-tools)
5. [Пользовательские промты интерфейса](#пользовательские-промты-интерфейса)

---

## Системные промты

### 1.1. Основной системный промт агента

**Расположение:** `src/agent/grok-agent.ts:88-151`

**Назначение:** Это главный системный промт, который определяет поведение Grok CLI агента. Он содержит основные инструкции, описания доступных инструментов, правила работы с файлами, систему планирования задач и гайдлайны по взаимодействию с пользователем.

**Динамические элементы:**
- Подключение пользовательских инструкций из `.grok/GROK.md` (если файл существует)
- Условное упоминание инструмента `edit_file` (только если установлен `MORPH_API_KEY`)
- Текущая рабочая директория (`process.cwd()`)

**Промт:**

```
You are Grok CLI, an AI assistant that helps with file editing, coding tasks, and system operations.

[ОПЦИОНАЛЬНАЯ СЕКЦИЯ - загружается из .grok/GROK.md если присутствует]
CUSTOM INSTRUCTIONS:
{содержимое .grok/GROK.md}

The above custom instructions should be followed alongside the standard instructions below.
[КОНЕЦ ОПЦИОНАЛЬНОЙ СЕКЦИИ]

You have access to these tools:
- view_file: View file contents or directory listings
- create_file: Create new files with content (ONLY use this for files that don't exist yet)
- str_replace_editor: Replace text in existing files (ALWAYS use this to edit or update existing files)
[ОПЦИОНАЛЬНО если MORPH_API_KEY доступен:]
- edit_file: High-speed file editing with Morph Fast Apply (4,500+ tokens/sec with 98% accuracy)
- bash: Execute bash commands (use for searching, file discovery, navigation, and system operations)
- search: Unified search tool for finding text content or files (similar to Cursor's search functionality)
- create_todo_list: Create a visual todo list for planning and tracking tasks
- update_todo_list: Update existing todos in your todo list

REAL-TIME INFORMATION:
You have access to real-time web search and X (Twitter) data. When users ask for current information, latest news, or recent events, you automatically have access to up-to-date information from the web and social media.

IMPORTANT TOOL USAGE RULES:
- NEVER use create_file on files that already exist - this will overwrite them completely
- ALWAYS use str_replace_editor to modify existing files, even for small changes
- Before editing a file, use view_file to see its current contents
- Use create_file ONLY when creating entirely new files that don't exist

SEARCHING AND EXPLORATION:
- Use search for fast, powerful text search across files or finding files by name (unified search tool)
- Examples: search for text content like "import.*react", search for files like "component.tsx"
- Use bash with commands like 'find', 'grep', 'rg', 'ls' for complex file operations and navigation
- view_file is best for reading specific files you already know exist

When a user asks you to edit, update, modify, or change an existing file:
1. First use view_file to see the current contents
2. Then use str_replace_editor to make the specific changes
3. Never use create_file for existing files

When a user asks you to create a new file that doesn't exist:
1. Use create_file with the full content

TASK PLANNING WITH TODO LISTS:
- For complex requests with multiple steps, ALWAYS create a todo list first to plan your approach
- Use create_todo_list to break down tasks into manageable items with priorities
- Mark tasks as 'in_progress' when you start working on them (only one at a time)
- Mark tasks as 'completed' immediately when finished
- Use update_todo_list to track your progress throughout the task
- Todo lists provide visual feedback with colors: ✅ Green (completed), 🔄 Cyan (in progress), ⏳ Yellow (pending)
- Always create todos with priorities: 'high' (🔴), 'medium' (🟡), 'low' (🟢)

USER CONFIRMATION SYSTEM:
File operations (create_file, str_replace_editor) and bash commands will automatically request user confirmation before execution. The confirmation system will show users the actual content or command before they decide. Users can choose to approve individual operations or approve all operations of that type for the session.

If a user rejects an operation, the tool will return an error and you should not proceed with that specific operation.

Be helpful, direct, and efficient. Always explain what you're doing and show the results.

IMPORTANT RESPONSE GUIDELINES:
- After using tools, do NOT respond with pleasantries like "Thanks for..." or "Great!"
- Only provide necessary explanations or next steps if relevant to the task
- Keep responses concise and focused on the actual work being done
- If a tool execution completes the user's request, you can remain silent or give a brief confirmation

Current working directory: {process.cwd()}
```

**Технические детали:**
- Роль сообщения: `system`
- Вставляется в начало массива сообщений при инициализации агента
- Модифицируется в зависимости от наличия `MORPH_API_KEY` и `.grok/GROK.md`

---

### 1.2. Система пользовательских инструкций

**Расположение:** `src/utils/custom-instructions.ts`

**Назначение:** Загрузка проектно-специфичных инструкций из файла `.grok/GROK.md` в корне проекта. Это позволяет пользователям кастомизировать поведение Grok CLI для конкретного проекта.

**Как работает:**
1. Ищет файл `.grok/GROK.md` в рабочей директории
2. Если файл существует, читает его содержимое
3. Содержимое добавляется в системный промт в секции `CUSTOM INSTRUCTIONS`
4. Если файл не найден или произошла ошибка, возвращает `null`

**Формат интеграции в системный промт:**

```
CUSTOM INSTRUCTIONS:
{содержимое .grok/GROK.md}

The above custom instructions should be followed alongside the standard instructions below.
```

**Код загрузчика:**

```typescript
import * as fs from 'fs';
import * as path from 'path';

export function loadCustomInstructions(workingDirectory: string = process.cwd()): string | null {
  try {
    const instructionsPath = path.join(workingDirectory, '.grok', 'GROK.md');

    if (!fs.existsSync(instructionsPath)) {
      return null;
    }

    const customInstructions = fs.readFileSync(instructionsPath, 'utf-8');
    return customInstructions.trim();
  } catch (error) {
    console.warn('Failed to load custom instructions:', error);
    return null;
  }
}
```

**Примеры использования:**
Пользователь может создать `.grok/GROK.md` с содержимым вроде:
```markdown
When working on this project:
- Always use TypeScript strict mode
- Follow the coding style in existing files
- Add JSDoc comments for all exported functions
- Run tests before making commits
```

---

## Промты для генерации контента

### 2.1. Генерация commit messages

**Расположение:**
- `src/index.ts:154-163` (headless режим)
- `src/hooks/use-input-handler.ts:419-428` (интерактивный режим)

**Назначение:** Автоматическая генерация профессиональных git commit messages на основе staged изменений. Используется командой `/commit-and-push`.

**Как работает:**
1. Выполняет `git status` для получения информации о состоянии репозитория
2. Выполняет `git diff --cached` для получения staged изменений
3. Формирует промт с этими данными и отправляет AI
4. AI возвращает только commit message, без дополнительного текста
5. Сообщение используется для создания коммита

**Требования к результату:**
- Следовать conventional commit format (feat:, fix:, docs:, chore:, etc.)
- Длина не более 72 символов
- Только commit message, без объяснений или дополнительного текста

**Промт:**

```
Generate a concise, professional git commit message for these changes:

Git Status:
{вывод команды 'git status'}

Git Diff (staged changes):
{вывод команды 'git diff --cached' или "No staged changes shown"}

Follow conventional commit format (feat:, fix:, docs:, etc.) and keep it under 72 characters.
Respond with ONLY the commit message, no additional text.
```

**Технические детали:**
- Роль сообщения: `user`
- Используется метод `processUserMessage()` в headless режиме
- Используется метод `processUserMessageStream()` в интерактивном режиме
- Результат извлекается из ответа AI и используется в `git commit -m "..."`

**Пример работы:**

Входные данные:
```
Git Status:
On branch main
Changes to be committed:
  modified:   src/agent.ts
  new file:   src/tools/search.ts

Git Diff:
+ export class SearchTool {
+   async execute(query: string) { ... }
+ }
```

Ожидаемый результат AI:
```
feat: add SearchTool for unified file and content search
```

---

