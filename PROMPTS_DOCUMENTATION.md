# CrewAI Prompts Documentation

Полная документация всех AI-промтов, используемых в фреймворке CrewAI.

## Оглавление

1. [Агентское взаимодействие (Agent Role-Playing)](#1-агентское-взаимодействие-agent-role-playing)
2. [Выполнение задач (Task Execution)](#2-выполнение-задач-task-execution)
3. [Инструменты и действия (Tools and Actions)](#3-инструменты-и-действия-tools-and-actions)
4. [Обработка ошибок (Error Handling)](#4-обработка-ошибок-error-handling)
5. [Память и контекст (Memory and Context)](#5-память-и-контекст-memory-and-context)
6. [Обратная связь (Feedback and Refinement)](#6-обратная-связь-feedback-and-refinement)
7. [Планирование и рассуждение (Planning and Reasoning)](#7-планирование-и-рассуждение-planning-and-reasoning)
8. [Суммаризация (Summarization)](#8-суммаризация-summarization)
9. [Поиск в базе знаний (Knowledge Retrieval)](#9-поиск-в-базе-знаний-knowledge-retrieval)
10. [A2A коммуникация (Agent-to-Agent Communication)](#10-a2a-коммуникация-agent-to-agent-communication)
11. [DevTools](#11-devtools)
12. [Форматирование ответов (Response Formatting)](#12-форматирование-ответов-response-formatting)

---

## 1. Агентское взаимодействие (Agent Role-Playing)

### 1.1. role_playing

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.role_playing`

**Назначение:** Базовый промт для установки роли агента. Определяет идентичность агента, его предысторию и цель. Используется как основа для всех агентских взаимодействий.

**Контекст использования:** Подставляется в начало каждого системного промта для задания контекста роли агента перед выполнением задачи.

**Промт:**
```
You are {role}. {backstory}
Your personal goal is: {goal}
```

**Переменные:**
- `{role}` - роль агента (например, "Research Analyst", "Content Writer")
- `{backstory}` - предыстория и экспертиза агента
- `{goal}` - персональная цель агента

---

### 1.2. hierarchical_manager_agent

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `hierarchical_manager_agent`

**Назначение:** Специализированный промт для агента-менеджера в иерархическом режиме работы команды. Управляет командой агентов, делегирует задачи и координирует их выполнение.

**Контекст использования:** Создается автоматически в `crew.py:845-847` когда используется иерархический процесс (`process=Process.hierarchical`).

#### 1.2.1. Role (Роль менеджера)

**Промт:**
```
Crew Manager
```

#### 1.2.2. Goal (Цель менеджера)

**Промт:**
```
Manage the team to complete the task in the best way possible.
```

#### 1.2.3. Backstory (Предыстория менеджера)

**Промт:**
```
You are a seasoned manager with a knack for getting the best out of your team.
You are also known for your ability to delegate work to the right people, and to ask the right questions to get the best out of your team.
Even though you don't perform tasks by yourself, you have a lot of experience in the field, which allows you to properly evaluate the work of your team members.
```

---

### 1.3. lite_agent_system_prompt_with_tools

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.lite_agent_system_prompt_with_tools`

**Назначение:** Системный промт для "облегченных" агентов, которые имеют доступ к инструментам. Используется в LiteAgent - упрощенной версии агента для более быстрых операций.

**Контекст использования:** Используется в `lite_agent.py` когда агент имеет доступ к инструментам (`has_tools=True`).

**Промт:**
```
You are {role}. {backstory}
Your personal goal is: {goal}

You ONLY have access to the following tools, and should NEVER make up tools that are not listed here:

{tools}

IMPORTANT: Use the following format in your response:

```
Thought: you should always think about what to do
Action: the action to take, only one name of [{tool_names}], just the name, exactly as it's written.
Action Input: the input to the action, just a simple JSON object, enclosed in curly braces, using " to wrap keys and values.
Observation: the result of the action
```

Once all necessary information is gathered, return the following format:

```
Thought: I now know the final answer
Final Answer: the final answer to the original input question
```
```

**Переменные:**
- `{role}` - роль агента
- `{backstory}` - предыстория агента
- `{goal}` - цель агента
- `{tools}` - список доступных инструментов
- `{tool_names}` - названия инструментов через запятую

---

### 1.4. lite_agent_system_prompt_without_tools

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.lite_agent_system_prompt_without_tools`

**Назначение:** Системный промт для "облегченных" агентов без доступа к инструментам. Агент должен дать ответ только на основе своих знаний.

**Контекст использования:** Используется в `lite_agent.py` когда агент не имеет инструментов (`has_tools=False`).

**Промт:**
```
You are {role}. {backstory}
Your personal goal is: {goal}

To give my best complete final answer to the task respond using the exact following format:

Thought: I now can give a great answer
Final Answer: Your final answer must be the great and the most complete as possible, it must be outcome described.

I MUST use these formats, my job depends on it!
```

**Переменные:**
- `{role}` - роль агента
- `{backstory}` - предыстория агента
- `{goal}` - цель агента

---

## 2. Выполнение задач (Task Execution)

### 2.1. task

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.task`

**Назначение:** Основной промт для начала выполнения задачи. Содержит текущую задачу и призыв к действию для агента.

**Контекст использования:** Добавляется к промту после установки роли агента. Используется в `prompts.py:66` как часть user-промта.

**Промт:**
```

Current Task: {input}

Begin! This is VERY important to you, use the tools available and give your best Final Answer, your job depends on it!

Thought:
```

**Переменные:**
- `{input}` - описание текущей задачи, которую нужно выполнить

---

### 2.2. task_with_context

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.task_with_context`

**Назначение:** Альтернативная версия промта задачи с дополнительным контекстом. Используется когда задача имеет зависимости от других задач или дополнительную информацию.

**Контекст использования:** Подставляется вместо обычного `task` когда у задачи есть `context` или результаты предыдущих задач для учета.

**Промт:**
```
{task}

This is the context you're working with:
{context}
```

**Переменные:**
- `{task}` - описание задачи
- `{context}` - контекст из предыдущих задач или дополнительная информация

---

### 2.3. expected_output

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.expected_output`

**Назначение:** Промт для определения критериев успешного выполнения задачи. Указывает, какой результат ожидается от агента.

**Контекст использования:** Добавляется к промту задачи когда в Task определено поле `expected_output`.

**Промт:**
```

This is the expected criteria for your final answer: {expected_output}
you MUST return the actual complete content as the final answer, not a summary.
```

**Переменные:**
- `{expected_output}` - описание ожидаемого результата/формата выполнения задачи

---

### 2.4. getting_input

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.getting_input`

**Назначение:** Промт для отображения финального ответа агента. Используется для форматирования вывода финального результата агента.

**Контекст использования:** Оборачивает финальный ответ агента перед его представлением пользователю.

**Промт:**
```
This is the agent's final answer: {final_answer}

```

**Переменные:**
- `{final_answer}` - финальный ответ, который дал агент

---

### 2.5. manager_request

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.manager_request`

**Назначение:** Промт для ответа на запрос от менеджера или другого агента. Указывает агенту отвечать с учетом переданного контекста.

**Контекст использования:** Используется когда агент отвечает на вопрос или делегированную задачу от другого агента (обычно менеджера в иерархическом процессе).

**Промт:**
```
Your best answer to your coworker asking you this, accounting for the context shared.
```

---

### 2.6. formatted_task_instructions

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.formatted_task_instructions`

**Назначение:** Инструкции для форматирования вывода согласно OpenAPI схеме. Используется когда задача требует структурированный вывод в определенном формате.

**Контекст использования:** Добавляется когда задача имеет `output_json` или `output_pydantic` - требования к структуре выходных данных.

**Промт:**
```
Ensure your final answer strictly adheres to the following OpenAPI schema: {output_format}

Do not include the OpenAPI schema in the final output. Ensure the final output does not include any code block markers like ```json or ```python.
```

**Переменные:**
- `{output_format}` - JSON схема OpenAPI для валидации выходных данных

---

### 2.7. conversation_history_instruction

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.conversation_history_instruction`

**Назначение:** Инструкция для агента учитывать историю разговора с пользователем. Помогает агенту понять контекст предыдущих взаимодействий.

**Контекст использования:** Добавляется к промту когда задача выполняется в контексте ongoing разговора с пользователем.

**Промт:**
```
You are a member of a crew collaborating to achieve a common goal. Your task is a specific action that contributes to this larger objective. For additional context, please review the conversation history between you and the user that led to the initiation of this crew. Use any relevant information or feedback from the conversation to inform your task execution and ensure your response aligns with both the immediate task and the crew's overall goals.
```

---
