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
