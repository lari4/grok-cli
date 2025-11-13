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

## Промты для редактирования кода

### 3.1. Morph Fast Apply - Высокоскоростное редактирование кода

**Расположение:**
- `src/tools/morph-editor.ts:19-40` (инструкции для главного агента)
- `src/grok/tools.ts:247-271` (описание инструмента)
- `src/tools/morph-editor.ts:111-143` (промт для Morph API)

**Назначение:** Высокоскоростное применение изменений к коду с использованием специализированной модели Morph Fast Apply. Обеспечивает редактирование со скоростью 4,500+ токенов/сек с точностью 98%.

**Требования:**
- Переменная окружения `MORPH_API_KEY` должна быть установлена
- Работает только с существующими файлами
- Используется модель `morph-v3-large` через API `https://api.morphllm.com/v1`

**Как работает:**
1. Главный Grok агент получает запрос на редактирование файла
2. Агент использует инструмент `edit_file` с тремя параметрами:
   - `target_file`: путь к файлу
   - `instructions`: краткое описание того, что делает редактирование
   - `code_edit`: фрагмент кода с изменениями и маркерами `// ... existing code ...`
3. Инструмент читает текущий код файла
4. Формирует специальный промт для Morph модели
5. Morph модель применяет изменения к оригинальному коду
6. Результат записывается обратно в файл

**Промт для главного агента (инструкции по использованию edit_file):**

```
Use this tool to make an edit to an existing file.

This will be read by a less intelligent model, which will quickly apply the edit.
You should make it clear what the edit is, while also minimizing the unchanged code you write.

When writing the edit, you should specify each edit in sequence, with the special comment
// ... existing code ... to represent unchanged code in between edited lines.

For example:

// ... existing code ...
FIRST_EDIT
// ... existing code ...
SECOND_EDIT
// ... existing code ...
THIRD_EDIT
// ... existing code ...

You should still bias towards repeating as few lines of the original file as possible to convey the change.
But, each edit should contain sufficient context of unchanged lines around the code you're editing to resolve ambiguity.

DO NOT omit spans of pre-existing code (or comments) without using the // ... existing code ... comment
to indicate its absence. If you omit the existing code comment, the model may inadvertently delete these lines.

If you plan on deleting a section, you must provide context before and after to delete it.
If the initial code is:
```
code
Block 1
Block 2
Block 3
code
```

And you want to remove Block 2, you would output:
```
// ... existing code ...
Block 1
Block 3
// ... existing code ...
```

Make sure it is clear what the edit should be, and where it should be applied.

Make edits to a file in a single edit_file call instead of multiple edit_file calls to the same file.
The apply model can handle many distinct edits at once.
```

**Промт, отправляемый в Morph API:**

```xml
<instruction>{instructions от главного агента}</instruction>
<code>{полный текущий код файла}</code>
<update>{code_edit от главного агента с маркерами // ... existing code ...}</update>
```

**Технические детали:**
- **API endpoint:** `https://api.morphllm.com/v1/chat/completions`
- **Модель:** `morph-v3-large`
- **Роль сообщения:** `user`
- **Формат:** XML-теги для структурирования данных
- **Авторизация:** Bearer token из `MORPH_API_KEY`

**Параметры инструмента:**

```typescript
{
  target_file: string,    // Путь к файлу для редактирования
  instructions: string,   // Описание редактирования от первого лица
  code_edit: string      // Код с изменениями и маркерами // ... existing code ...
}
```

**Пример работы:**

Шаг 1 - Главный агент вызывает `edit_file`:
```typescript
{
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
}
```

Шаг 2 - Промт для Morph API:
```xml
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
```

Шаг 3 - Morph возвращает полный обновленный код:
```typescript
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
```

**Важные правила:**
- НЕ используйте `edit_file` для несуществующих файлов
- Всегда используйте маркеры `// ... existing code ...` для обозначения неизменённого кода
- Предоставляйте достаточный контекст вокруг изменений для устранения неоднозначности
- Делайте все изменения в одном вызове `edit_file`, а не в нескольких
- Используйте синтаксис комментариев соответствующего языка (например, `# ... existing code ...` для Python)

---

## Описания инструментов (Tools)

Эта секция содержит описания всех инструментов (tools), доступных агенту Grok CLI. Эти описания являются частью промтов, так как они передаются AI модели для информирования о доступных возможностях.

**Расположение:** `src/grok/tools.ts:5-244`

### 4.1. view_file - Просмотр файлов и директорий

**Описание:**
```
View contents of a file or list directory contents
```

**Параметры:**
- `path` (обязательный, string): Путь к файлу или директории для просмотра
- `start_line` (опциональный, number): Начальная строка для частичного просмотра файла
- `end_line` (опциональный, number): Конечная строка для частичного просмотра файла

**Назначение:** Позволяет агенту читать содержимое файлов или получать список файлов в директории. Поддерживает частичный просмотр больших файлов через указание диапазона строк.

---

### 4.2. create_file - Создание новых файлов

**Описание:**
```
Create a new file with specified content
```

**Параметры:**
- `path` (обязательный, string): Путь, где должен быть создан файл
- `content` (обязательный, string): Содержимое для записи в файл

**Назначение:** Создание новых файлов с указанным содержимым. Согласно системному промту, НЕ должен использоваться для существующих файлов (только для новых).

**Важно:** Требует подтверждения пользователя перед выполнением (если не установлен флаг сессии).

---

### 4.3. str_replace_editor - Замена текста в файлах

**Описание:**
```
Replace specific text in a file. Use this for single line edits only
```

**Параметры:**
- `path` (обязательный, string): Путь к файлу для редактирования
- `old_str` (обязательный, string): Текст для замены (должен точно совпадать, или используется fuzzy matching для многострочных строк)
- `new_str` (обязательный, string): Текст для замены
- `replace_all` (опциональный, boolean): Заменить все вхождения (по умолчанию: false, заменяет только первое вхождение)

**Назначение:** Основной инструмент для редактирования существующих файлов. Использует точное совпадение или fuzzy matching для поиска текста.

**Важно:**
- Рекомендуется для single-line edits
- Требует подтверждения пользователя
- Согласно системному промту, ВСЕГДА должен использоваться для модификации существующих файлов

---

### 4.4. edit_file - Morph Fast Apply (опциональный)

**Описание:**
```
Use this tool to make an edit to an existing file.

This will be read by a less intelligent model, which will quickly apply the edit...
[См. раздел 3.1 для полного описания]
```

**Параметры:**
- `target_file` (обязательный, string): Целевой файл для модификации
- `instructions` (обязательный, string): Одно предложение, описывающее что вы собираетесь сделать
- `code_edit` (обязательный, string): Только точные строки кода, которые нужно изменить

**Назначение:** Высокоскоростное редактирование кода с использованием Morph Fast Apply.

**Доступность:** Только если установлена переменная окружения `MORPH_API_KEY`.

---

### 4.5. bash - Выполнение bash команд

**Описание:**
```
Execute a bash command
```

**Параметры:**
- `command` (обязательный, string): Bash команда для выполнения

**Назначение:** Выполнение системных команд, таких как git, поиск файлов, навигация, и другие операции операционной системы.

**Важно:**
- Требует подтверждения пользователя
- Согласно системному промту, используется для searching, file discovery, navigation, и system operations

**Примеры использования:**
- `git status`
- `find . -name "*.ts"`
- `grep -r "pattern" src/`
- `ls -la`

---

### 4.6. search - Унифицированный поиск

**Описание:**
```
Unified search tool for finding text content or files (similar to Cursor's search)
```

**Параметры:**
- `query` (обязательный, string): Текст для поиска или паттерн имени/пути файла
- `search_type` (опциональный, enum: "text" | "files" | "both"): Тип поиска (по умолчанию: "both")
- `include_pattern` (опциональный, string): Glob паттерн для включаемых файлов (например, '*.ts', '*.js')
- `exclude_pattern` (опциональный, string): Glob паттерн для исключаемых файлов (например, '*.log', 'node_modules')
- `case_sensitive` (опциональный, boolean): Регистрозависимый поиск (по умолчанию: false)
- `whole_word` (опциональный, boolean): Искать только целые слова (по умолчанию: false)
- `regex` (опциональный, boolean): Query является regex паттерном (по умолчанию: false)
- `max_results` (опциональный, number): Максимальное количество результатов (по умолчанию: 50)
- `file_types` (опциональный, array of strings): Типы файлов для поиска (например, ['js', 'ts', 'py'])
- `include_hidden` (опциональный, boolean): Включать скрытые файлы (по умолчанию: false)

**Назначение:** Мощный унифицированный инструмент поиска, аналогичный поиску в Cursor. Может искать как текст внутри файлов, так и сами файлы по имени.

**Примеры использования:**
- Поиск текста: `{query: "import.*react", search_type: "text"}`
- Поиск файлов: `{query: "component.tsx", search_type: "files"}`
- Regex поиск: `{query: "function\\s+\\w+", regex: true}`

---

### 4.7. create_todo_list - Создание todo списка

**Описание:**
```
Create a new todo list for planning and tracking tasks
```

**Параметры:**
- `todos` (обязательный, array): Массив todo элементов

**Структура todo элемента:**
- `id` (обязательный, string): Уникальный идентификатор
- `content` (обязательный, string): Описание задачи
- `status` (обязательный, enum: "pending" | "in_progress" | "completed"): Текущий статус
- `priority` (обязательный, enum: "high" | "medium" | "low"): Уровень приоритета

**Назначение:** Создание визуального todo списка для планирования и отслеживания задач.

**Визуальная обратная связь:**
- ✅ Зеленый (completed)
- 🔄 Cyan (in_progress)
- ⏳ Yellow (pending)
- 🔴 High priority
- 🟡 Medium priority
- 🟢 Low priority

---

### 4.8. update_todo_list - Обновление todo списка

**Описание:**
```
Update existing todos in the todo list
```

**Параметры:**
- `updates` (обязательный, array): Массив обновлений todo элементов

**Структура update элемента:**
- `id` (обязательный, string): ID элемента для обновления
- `status` (опциональный, enum: "pending" | "in_progress" | "completed"): Новый статус
- `content` (опциональный, string): Новое содержимое
- `priority` (опциональный, enum: "high" | "medium" | "low"): Новый приоритет

**Назначение:** Обновление существующих todo элементов. Используется для отслеживания прогресса выполнения задач.

**Важно:** Согласно системному промту, агент должен:
- Помечать задачи как 'in_progress' при начале работы (только одна одновременно)
- Помечать задачи как 'completed' сразу после завершения
- Использовать todo списки для сложных запросов с несколькими шагами

---

## Пользовательские промты интерфейса

Эта секция содержит текстовое содержимое, которое отображается пользователю через UI интерфейс. Хотя технически это не промты для AI, они являются важной частью пользовательского опыта и обучения.

### 5.1. Help команда

**Расположение:** `src/hooks/use-input-handler.ts:258-304`

**Триггер:** Пользователь вводит `/help`

**Назначение:** Показывает справочную информацию о доступных командах, хоткеях и возможностях Grok CLI.

**Содержимое:**

```
Grok CLI Help:

Built-in Commands:
  /clear      - Clear chat history
  /help       - Show this help
  /models     - Switch between available models
  /exit       - Exit application
  exit, quit  - Exit application

Git Commands:
  /commit-and-push - AI-generated commit + push to remote

Enhanced Input Features:
  ↑/↓ Arrow   - Navigate command history
  Ctrl+C      - Clear input (press twice to exit)
  Ctrl+←/→    - Move by word
  Ctrl+A/E    - Move to line start/end
  Ctrl+W      - Delete word before cursor
  Ctrl+K      - Delete to end of line
  Ctrl+U      - Delete to start of line
  Shift+Tab   - Toggle auto-edit mode (bypass confirmations)

Direct Commands (executed immediately):
  ls [path]   - List directory contents
  pwd         - Show current directory
  cd <path>   - Change directory
  cat <file>  - View file contents
  mkdir <dir> - Create directory
  touch <file>- Create empty file

Model Configuration:
  Edit ~/.grok/models.json to add custom models (Claude, GPT, Gemini, etc.)

For complex operations, just describe what you want in natural language.
Examples:
  "edit package.json and add a new script"
  "create a new React component called Header"
  "show me all TypeScript files in this project"
```

**Категории:**
1. **Built-in Commands** - встроенные команды для управления приложением
2. **Git Commands** - специализированные git команды с AI помощью
3. **Enhanced Input Features** - клавиатурные хоткеи для улучшенного ввода
4. **Direct Commands** - команды, которые выполняются немедленно без AI обработки
5. **Model Configuration** - информация о кастомизации моделей
6. **Examples** - примеры использования natural language

---

### 5.2. Startup Tips

**Расположение:** `src/ui/components/chat-interface.tsx:295-312`

**Триггер:** Показывается при первом запуске, когда история чата пуста

**Назначение:** Быстрый onboarding для новых пользователей с основными советами по использованию Grok CLI.

**Содержимое:**

```
Tips for getting started:
1. Ask questions, edit files, or run commands.
2. Be specific for the best results.
3. Create GROK.md files to customize your interactions with Grok.
4. Press Shift+Tab to toggle auto-edit mode.
5. /help for more information.
```

**Особенности отображения:**
- Показывается с цветом `cyan` для заголовка
- Показывается с цветом `gray` для каждого совета
- Автоматически скрывается после появления первого сообщения в чате
- Не показывается если открыт диалог подтверждения

**Ключевые советы:**
1. Основные возможности (вопросы, редактирование, команды)
2. Важность точности для лучших результатов
3. Кастомизация через GROK.md файлы
4. Быстрый доступ к auto-edit режиму
5. Ссылка на help команду для подробной информации

---

## Заключение

Эта документация охватывает все AI промты и пользовательский текстовый контент, используемый в Grok CLI:

### Промты для AI:
1. **Системные промты** - определяют поведение агента
2. **Промты генерации контента** - создание commit messages
3. **Промты редактирования кода** - Morph Fast Apply инструкции
4. **Описания инструментов** - спецификации всех доступных tools

### Пользовательский контент:
5. **UI промты** - help, tips, onboarding

### Ключевые технологии:
- **Основная модель:** Grok (X.AI) через OpenAI-compatible API
- **Дополнительная модель:** Morph Fast Apply для высокоскоростного редактирования
- **API endpoints:**
  - Grok: `https://api.x.ai/v1`
  - Morph: `https://api.morphllm.com/v1`

### Конфигурация:
- **Пользовательские настройки:** `~/.grok/user-settings.json`
- **Проектные настройки:** `.grok/settings.json`
- **Кастомные инструкции:** `.grok/GROK.md`
- **Модели:** `~/.grok/models.json`

