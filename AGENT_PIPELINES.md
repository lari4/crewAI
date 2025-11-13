# CrewAI Agent Pipelines and Workflows

Полная документация всех пайплайнов выполнения агентов и задач в фреймворке CrewAI.

## Оглавление

1. [Базовый пайплайн выполнения задачи (Standard Task Execution)](#1-базовый-пайплайн-выполнения-задачи-standard-task-execution)
2. [Пайплайн с Reasoning (Task with Reasoning)](#2-пайплайн-с-reasoning-task-with-reasoning)
3. [Пайплайн с Planning (Crew Planning Mode)](#3-пайплайн-с-planning-crew-planning-mode)
4. [Иерархический пайплайн (Hierarchical Process)](#4-иерархический-пайплайн-hierarchical-process)
5. [Пайплайн делегирования (Agent Delegation)](#5-пайплайн-делегирования-agent-delegation)
6. [Пайплайн с базой знаний (Knowledge Retrieval)](#6-пайплайн-с-базой-знаний-knowledge-retrieval)
7. [Пайплайн с памятью (Memory Integration)](#7-пайплайн-с-памятью-memory-integration)
8. [Пайплайн обратной связи (Human Feedback Loop)](#8-пайплайн-обратной-связи-human-feedback-loop)
9. [Sequential vs Parallel Execution](#9-sequential-vs-parallel-execution)
10. [Conditional Tasks Pipeline](#10-conditional-tasks-pipeline)

---

## 1. Базовый пайплайн выполнения задачи (Standard Task Execution)

**Код:** `lib/crewai/src/crewai/task.py:451-587`, `lib/crewai/src/crewai/agents/crew_agent_executor.py:161-313`

### Описание

Стандартный пайплайн выполнения задачи агентом. Включает инициализацию, выполнение с использованием инструментов по протоколу ReAct (Thought/Action/Observation), и финализацию результата.

### ASCII Схема

```
┌─────────────────────────────────────────────────────────────────────┐
│                         TASK EXECUTION PIPELINE                      │
└─────────────────────────────────────────────────────────────────────┘

User calls Crew.kickoff(inputs)
        │
        ├──> Crew interpolates inputs into tasks
        │
        ├──> Task.execute_sync()
        │         │
        │         ├──> [1] Record start time
        │         ├──> [2] Set prompt context
        │         ├──> [3] Emit TaskStartedEvent
        │         │
        │         ├──> [4] Agent.execute_task(task, context, tools)
        │         │         │
        │         │         ├──> Build task prompt:
        │         │         │      ┌──────────────────────────────────┐
        │         │         │      │ PROMPTS USED:                    │
        │         │         │      │ • role_playing                   │
        │         │         │      │ • tools (if has_tools)           │
        │         │         │      │ • task                           │
        │         │         │      │ • expected_output                │
        │         │         │      └──────────────────────────────────┘
        │         │         │
        │         │         ├──> CrewAgentExecutor.invoke()
        │         │         │         │
        │         │         │         ├──> Format system/user prompts
        │         │         │         ├──> Add to conversation history
        │         │         │         │
        │         │         │         ├──> _invoke_loop() [MAIN LOOP]
        │         │         │         │      │
        │         │         │         │      ╔═══════════════════════╗
        │         │         │         │      ║  WHILE not finished:  ║
        │         │         │         │      ╚═══════════════════════╝
        │         │         │         │         │
        │         │         │         │         ├──> [A] Check max iterations
        │         │         │         │         │      (if exceeded → force final answer)
        │         │         │         │         │
        │         │         │         │         ├──> [B] Call LLM:
        │         │         │         │         │      llm.call(messages, tools, callbacks)
        │         │         │         │         │
        │         │         │         │         ├──> [C] Parse response:
        │         │         │         │         │      ┌─────────────────────┐
        │         │         │         │         │      │ Expected format:    │
        │         │         │         │         │      │                     │
        │         │         │         │         │      │ Thought: [thinking] │
        │         │         │         │         │      │ Action: [tool_name] │
        │         │         │         │         │      │ Action Input: {...} │
        │         │         │         │         │      │ Observation: [...]  │
        │         │         │         │         │      │                     │
        │         │         │         │         │      │ OR:                 │
        │         │         │         │         │      │                     │
        │         │         │         │         │      │ Thought: [...]      │
        │         │         │         │         │      │ Final Answer: [...] │
        │         │         │         │         │      └─────────────────────┘
        │         │         │         │         │
        │         │         │         │         ├──> [D] If AgentAction:
        │         │         │         │         │      ├──> Execute tool
        │         │         │         │         │      ├──> Get observation
        │         │         │         │         │      ├──> Add to messages
        │         │         │         │         │      └──> Continue loop
        │         │         │         │         │
        │         │         │         │         └──> [E] If AgentFinish:
        │         │         │         │                └──> Exit loop with final answer
        │         │         │         │
        │         │         │         └──> Return final answer
        │         │         │
        │         │         └──> Return result
        │         │
        │         ├──> [5] Export output (pydantic/json if specified)
        │         ├──> [6] Create TaskOutput object
        │         ├──> [7] Process guardrails (if configured)
        │         ├──> [8] Execute task callback
        │         ├──> [9] Save to file (if output_file specified)
        │         ├──> [10] Record end time
        │         ├──> [11] Emit TaskCompletedEvent
        │         │
        │         └──> Return TaskOutput
        │
        └──> Return CrewOutput


┌───────────────────────────────────────────────────────────────────┐
│                    DATA FLOW ЧЕРЕЗ ПРОМТЫ                         │
└───────────────────────────────────────────────────────────────────┘

INPUT:
  task.description = "Research latest AI trends in 2024"
  agent.role = "Research Analyst"
  agent.goal = "Find accurate and comprehensive information"
  agent.backstory = "Expert researcher with 10 years experience"

PROMPT BUILDING:
  ┌──────────────────────────────────────────────────────────┐
  │ System Prompt:                                           │
  │                                                          │
  │ You are Research Analyst. Expert researcher with 10     │
  │ years experience                                         │
  │ Your personal goal is: Find accurate and comprehensive  │
  │ information                                              │
  │                                                          │
  │ You ONLY have access to the following tools:            │
  │ - search_tool: Search the internet                      │
  │ - scrape_tool: Scrape website content                   │
  │                                                          │
  │ Use the following format:                               │
  │ Thought: [your thinking]                                │
  │ Action: [tool name]                                     │
  │ Action Input: {"key": "value"}                          │
  │ Observation: [result]                                   │
  └──────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────┐
  │ User Prompt:                                             │
  │                                                          │
  │ Current Task: Research latest AI trends in 2024         │
  │                                                          │
  │ Begin! This is VERY important to you, use the tools     │
  │ available and give your best Final Answer, your job     │
  │ depends on it!                                           │
  │                                                          │
  │ Thought:                                                 │
  └──────────────────────────────────────────────────────────┘

LLM ITERATION 1:
  Response:
    "Thought: I need to search for recent AI developments
     Action: search_tool
     Action Input: {"query": "latest AI trends 2024"}
     Observation:"

  → Tool executes → Returns results → Added to conversation

LLM ITERATION 2:
  Response:
    "Thought: I need more details on GPT-4
     Action: scrape_tool
     Action Input: {"url": "https://..."}
     Observation:"

  → Tool executes → Returns results → Added to conversation

LLM ITERATION 3:
  Response:
    "Thought: I now have enough information
     Final Answer: Based on my research, the latest AI trends
     in 2024 include: [detailed summary]..."

  → AgentFinish detected → Exit loop

OUTPUT:
  TaskOutput(
    raw="Based on my research, the latest AI trends...",
    agent="Research Analyst"
  )
```

### Используемые промты

1. **role_playing** - устанавливает роль агента
2. **tools** - описывает доступные инструменты и формат ReAct
3. **task** - текущая задача
4. **expected_output** - критерии успешного выполнения
5. **observation** - маркер результата инструмента
6. **format** - напоминание о правильном формате ответа
7. **final_answer_format** - формат финального ответа

### Ключевые моменты

- Агент работает в цикле Thought → Action → Observation
- Каждая итерация добавляет сообщения в историю разговора
- Максимальное количество итераций контролируется `max_iter`
- При превышении итераций срабатывает `force_final_answer`

---
