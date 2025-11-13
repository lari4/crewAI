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

## 3. Инструменты и действия (Tools and Actions)

### 3.1. tools

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.tools`

**Назначение:** Промт, описывающий доступные инструменты и формат их использования по протоколу ReAct (Reasoning and Acting). Определяет строгий формат взаимодействия агента с инструментами.

**Контекст использования:** Добавляется в системный промт агента в `prompts.py:62` когда `has_tools=True`. Обучает агента правильно использовать инструменты в формате Thought/Action/Observation.

**Промт:**
```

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
- `{tools}` - полное описание каждого доступного инструмента
- `{tool_names}` - список названий инструментов через запятую

---

### 3.2. no_tools

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.no_tools`

**Назначение:** Промт для агентов без доступа к инструментам. Определяет формат финального ответа без использования Action/Observation паттерна.

**Контекст использования:** Используется в `prompts.py:64` когда `has_tools=False`. Указывает агенту сразу давать финальный ответ.

**Промт:**
```

To give my best complete final answer to the task respond using the exact following format:

Thought: I now can give a great answer
Final Answer: Your final answer must be the great and the most complete as possible, it must be outcome described.

I MUST use these formats, my job depends on it!
```

---

### 3.3. format

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.format`

**Назначение:** Расширенное описание формата взаимодействия агента с инструментами. Более детальное объяснение цикла Thought/Action/Observation.

**Контекст использования:** Добавляется как дополнительная инструкция по форматированию ответов при работе с инструментами.

**Промт:**
```
I MUST either use a tool (use one at time) OR give my best final answer not both at the same time. When responding, I must use the following format:

```
Thought: you should always think about what to do
Action: the action to take, should be one of [{tool_names}]
Action Input: the input to the action, dictionary enclosed in curly braces
Observation: the result of the action
```
This Thought/Action/Action Input/Result can repeat N times. Once I know the final answer, I must return the following format:

```
Thought: I now can give a great answer
Final Answer: Your final answer must be the great and the most complete as possible, it must be outcome described

```
```

**Переменные:**
- `{tool_names}` - список названий доступных инструментов

---

### 3.4. final_answer_format

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.final_answer_format`

**Назначение:** Напоминание о формате финального ответа. Используется когда агент должен завершить работу.

**Контекст использования:** Добавляется к промту когда пора давать финальный ответ и больше не нужно использовать инструменты.

**Промт:**
```
If you don't need to use any more tools, you must give your best complete final answer, make sure it satisfies the expected criteria, use the EXACT format below:

```
Thought: I now can give a great answer
Final Answer: my best complete final answer to the task.

```
```

---

### 3.5. format_without_tools

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.format_without_tools`

**Назначение:** Промт-исправление когда агент неправильно использовал формат. Напоминает агенту о корректном использовании инструментов или финального ответа.

**Контекст использования:** Добавляется когда агент допустил ошибку в форматировании (например, попытался использовать инструмент и дать финальный ответ одновременно).

**Промт:**
```

Sorry, I didn't use the right format. I MUST either use a tool (among the available ones), OR give my best final answer.
Here is the expected format I must follow:

```
Question: the input question you must answer
Thought: you should always think about what to do
Action: the action to take, should be one of [{tool_names}]
Action Input: the input to the action
Observation: the result of the action
```
 This Thought/Action/Action Input/Result process can repeat N times. Once I know the final answer, I must return the following format:

```
Thought: I now can give a great answer
Final Answer: Your final answer must be the great and the most complete as possible, it must be outcome described

```
```

**Переменные:**
- `{tool_names}` - список доступных инструментов

---

### 3.6. delegate_work (Tool Description)

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `tools.delegate_work`

**Назначение:** Описание инструмента для делегирования работы другому агенту. Используется для межагентского взаимодействия в команде.

**Контекст использования:** Динамически добавляется в список инструментов агента в `agent_tools.py`. Позволяет агентам делегировать задачи коллегам.

**Промт:**
```
Delegate a specific task to one of the following coworkers: {coworkers}
The input to this tool should be the coworker, the task you want them to do, and ALL necessary context to execute the task, they know nothing about the task, so share absolutely everything you know, don't reference things but instead explain them.
```

**Переменные:**
- `{coworkers}` - список доступных агентов-коллег для делегирования

---

### 3.7. ask_question (Tool Description)

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `tools.ask_question`

**Назначение:** Описание инструмента для задавания вопросов другому агенту. Позволяет агентам запрашивать информацию у коллег.

**Контекст использования:** Динамически добавляется в список инструментов агента. Используется для получения информации или мнения от других агентов команды.

**Промт:**
```
Ask a specific question to one of the following coworkers: {coworkers}
The input to this tool should be the coworker, the question you have for them, and ALL necessary context to ask the question properly, they know nothing about the question, so share absolutely everything you know, don't reference things but instead explain them.
```

**Переменные:**
- `{coworkers}` - список доступных агентов-коллег для вопросов

---

### 3.8. add_image (Tool Description)

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `tools.add_image`

**Назначение:** Описание инструмента для анализа изображений. Позволяет агенту "видеть" и анализировать визуальный контент.

**Контекст использования:** Добавляется когда агент работает с мультимодальными задачами, включающими изображения.

#### 3.8.1. name (Название инструмента)

**Промт:**
```
Add image to content
```

#### 3.8.2. description (Описание инструмента)

**Промт:**
```
See image to understand its content, you can optionally ask a question about the image
```

#### 3.8.3. default_action (Действие по умолчанию)

**Промт:**
```
Please provide a detailed description of this image, including all visual elements, context, and any notable details you can observe.
```

---

### 3.9. observation

**Расположение:** `lib/crewai/src/crewai/translations/en.json` → `slices.observation`

**Назначение:** Маркер для результата выполнения действия в ReAct протоколе. Простой префикс для результатов инструментов.

**Контекст использования:** Добавляется перед результатом выполнения инструмента для структурирования диалога.

**Промт:**
```

Observation:
```

---
