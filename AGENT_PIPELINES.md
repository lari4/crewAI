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

## 2. Пайплайн с Reasoning (Task with Reasoning)

**Код:** `lib/crewai/src/crewai/utilities/reasoning_handler.py`, `lib/crewai/src/crewai/agent/core.py:298-550`

### Описание

Когда у агента включен режим `reasoning=True`, перед выполнением задачи агент создает детальный план. Это итеративный процесс: агент создает план, оценивает свою готовность, и если не готов - уточняет план до тех пор, пока не будет уверен или не достигнет максимального количества попыток.

### ASCII Схема

```
┌─────────────────────────────────────────────────────────────────────┐
│                    REASONING PIPELINE (agent.reasoning=True)         │
└─────────────────────────────────────────────────────────────────────┘

Agent.execute_task()
        │
        ├──> Check if reasoning enabled
        │
        ├──> YES → AgentReasoning.handle_agent_reasoning()
        │         │
        │         ├──> [1] Emit AgentReasoningStartedEvent (attempt=1)
        │         │
        │         ├──> [2] CREATE INITIAL PLAN
        │         │         │
        │         │         ├──> Build reasoning prompt:
        │         │         │      ┌──────────────────────────────────────┐
        │         │         │      │ SYSTEM PROMPT:                       │
        │         │         │      │ Prompt: initial_plan                 │
        │         │         │      │                                      │
        │         │         │      │ "You are {role}, a professional      │
        │         │         │      │  with the following background:      │
        │         │         │      │  {backstory}                         │
        │         │         │      │  Your primary goal is: {goal}        │
        │         │         │      │  As {role}, you are creating a       │
        │         │         │      │  strategic plan..."                  │
        │         │         │      └──────────────────────────────────────┘
        │         │         │
        │         │         ├──> Build user prompt:
        │         │         │      ┌──────────────────────────────────────┐
        │         │         │      │ USER PROMPT:                         │
        │         │         │      │ Prompt: create_plan_prompt           │
        │         │         │      │                                      │
        │         │         │      │ "You are {role} with background:     │
        │         │         │      │  {backstory}                         │
        │         │         │      │  Your primary goal is: {goal}        │
        │         │         │      │                                      │
        │         │         │      │  You have been assigned:             │
        │         │         │      │  {description}                       │
        │         │         │      │                                      │
        │         │         │      │  Expected output: {expected_output}  │
        │         │         │      │  Available tools: {tools}            │
        │         │         │      │                                      │
        │         │         │      │  Create a detailed plan that:        │
        │         │         │      │  1. Shows your understanding         │
        │         │         │      │  2. Key steps to complete            │
        │         │         │      │  3. How to approach challenges       │
        │         │         │      │  4. Tool usage strategy              │
        │         │         │      │  5. Expected outcome                 │
        │         │         │      │                                      │
        │         │         │      │  Conclude with:                      │
        │         │         │      │  'READY: I am ready to execute'      │
        │         │         │      │  OR                                  │
        │         │         │      │  'NOT READY: I need to refine        │
        │         │         │      │   because [reason]'"                 │
        │         │         │      └──────────────────────────────────────┘
        │         │         │
        │         │         └──> Call LLM → Get initial plan + ready status
        │         │
        │         ├──> [3] REFINE PLAN IF NEEDED
        │         │         │
        │         │         ╔══════════════════════════════════╗
        │         │         ║  WHILE NOT ready AND              ║
        │         │         ║  attempts < max_reasoning_attempts║
        │         │         ╚══════════════════════════════════╝
        │         │                │
        │         │                ├──> Emit AgentReasoningStartedEvent (attempt++)
        │         │                │
        │         │                ├──> Build refinement prompt:
        │         │                │      ┌──────────────────────────────────────┐
        │         │                │      │ SYSTEM PROMPT:                       │
        │         │                │      │ Prompt: refine_plan                  │
        │         │                │      │                                      │
        │         │                │      │ "You are {role}... you are           │
        │         │                │      │  refining a strategic plan..."       │
        │         │                │      └──────────────────────────────────────┘
        │         │                │
        │         │                ├──> Build user prompt:
        │         │                │      ┌──────────────────────────────────────┐
        │         │                │      │ USER PROMPT:                         │
        │         │                │      │ Prompt: refine_plan_prompt           │
        │         │                │      │                                      │
        │         │                │      │ "You created the following plan:     │
        │         │                │      │  {current_plan}                      │
        │         │                │      │                                      │
        │         │                │      │  However, you're not ready yet.      │
        │         │                │      │                                      │
        │         │                │      │  Refine your plan to address gaps,   │
        │         │                │      │  be specific about tools, strategy.  │
        │         │                │      │                                      │
        │         │                │      │  Conclude with READY or NOT READY"   │
        │         │                │      └──────────────────────────────────────┘
        │         │                │
        │         │                ├──> Call LLM → Get refined plan + ready status
        │         │                │
        │         │                └──> Continue loop if NOT ready
        │         │
        │         ├──> [4] Emit AgentReasoningCompletedEvent
        │         │
        │         └──> Return ReasoningPlan(plan=plan, ready=ready)
        │
        ├──> [5] APPEND REASONING PLAN TO TASK
        │         │
        │         └──> task.description += "\n\n" + reasoning_plan.plan
        │
        └──> [6] Continue with normal task execution
                  (the plan is now part of task description)


┌───────────────────────────────────────────────────────────────────┐
│                    ПРИМЕР DATA FLOW                               │
└───────────────────────────────────────────────────────────────────┘

INPUT:
  agent.reasoning = True
  agent.max_reasoning_attempts = 3
  task.description = "Analyze market trends and create report"
  agent.role = "Market Analyst"
  available tools = [search_tool, chart_tool, report_tool]

ITERATION 1 - Initial Plan:

  LLM Response:
    "To complete this analysis, I will:
     1. Search for recent market data
     2. Analyze trends using statistical methods
     3. Create visualization charts
     4. Compile findings into report

     However, I realize I don't have a clear strategy for
     which markets to focus on or what time period.

     NOT READY: I need to refine my plan because I need to
     specify which markets and timeframes to analyze."

  → ready = False → Continue to refinement

ITERATION 2 - Refined Plan:

  LLM Response:
    "Refined plan:
     1. Focus on tech sector markets (NASDAQ, key tech stocks)
     2. Analyze Q4 2024 data specifically
     3. Use search_tool to gather data on:
        - Stock performance
        - Trading volumes
        - Major events
     4. Use chart_tool to create trend visualizations
     5. Use report_tool to compile structured report

     I now have a clear, actionable plan with specific
     targets and tool usage.

     READY: I am ready to execute the task."

  → ready = True → Exit loop

FINAL TASK DESCRIPTION:
  task.description = "Analyze market trends and create report

  [Reasoning Plan]
  Refined plan:
  1. Focus on tech sector markets (NASDAQ, key tech stocks)
  2. Analyze Q4 2024 data specifically
  ...
  "

  → This enhanced description is used in actual task execution
```

### Используемые промты

1. **initial_plan** - system prompt для первоначального плана
2. **create_plan_prompt** - user prompt для создания детального плана
3. **refine_plan** - system prompt для уточнения плана
4. **refine_plan_prompt** - user prompt для итеративного улучшения

### Ключевые моменты

- Reasoning выполняется ПЕРЕД основной задачей
- План добавляется к описанию задачи, улучшая контекст
- Итеративный процесс до достижения готовности или max_attempts
- Агент сам оценивает свою готовность (READY/NOT READY)

---

## 3. Пайплайн с Planning (Crew Planning Mode)

**Код:** `lib/crewai/src/crewai/utilities/planning_handler.py`, `lib/crewai/src/crewai/crew.py:618-690`

### Описание

Режим планирования создает отдельного агента-планировщика, который анализирует ВСЕ задачи команды и создает детальные пошаговые планы для каждой задачи. В отличие от reasoning (который работает на уровне отдельного агента), planning работает на уровне всей команды.

### ASCII Схема

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PLANNING MODE PIPELINE (crew.planning=True)       │
└─────────────────────────────────────────────────────────────────────┘

Crew.kickoff()
        │
        ├──> Check if planning=True
        │
        ├──> YES → CrewPlanner._handle_crew_planning()
        │         │
        │         ├──> [1] CREATE PLANNING AGENT
        │         │         │
        │         │         └──> Agent(
        │         │                role="Task Execution Planner",
        │         │                goal="Create extremely detailed,
        │         │                      step-by-step plan based on
        │         │                      tasks and tools available",
        │         │                backstory="Planner agent for crew planning",
        │         │                llm=planning_agent_llm
        │         │              )
        │         │
        │         ├──> [2] CREATE TASKS SUMMARY
        │         │         │
        │         │         └──> For each task in crew:
        │         │                ┌──────────────────────────────────┐
        │         │                │ Collect:                         │
        │         │                │ • task_description               │
        │         │                │ • task_expected_output           │
        │         │                │ • agent role                     │
        │         │                │ • agent goal                     │
        │         │                │ • task tools                     │
        │         │                │ • agent tools                    │
        │         │                │ • agent knowledge                │
        │         │                └──────────────────────────────────┘
        │         │                │
        │         │                └──> Format as summary string
        │         │
        │         ├──> [3] CREATE PLANNER TASK
        │         │         │
        │         │         └──> Task(
        │         │                description=f"""
        │         │                  Based on these tasks summary:
        │         │                  {tasks_summary}
        │         │
        │         │                  Create the most descriptive plan based
        │         │                  on the tasks descriptions, tools available,
        │         │                  and agents' goals for them to execute
        │         │                  their goals with perfection.
        │         │                """,
        │         │                expected_output="""
        │         │                  Step by step plan on how the agents can
        │         │                  execute their tasks using the available
        │         │                  tools with mastery
        │         │                """,
        │         │                agent=planning_agent,
        │         │                output_pydantic=PlannerTaskPydanticOutput
        │         │              )
        │         │
        │         ├──> [4] EXECUTE PLANNER TASK
        │         │         │
        │         │         └──> result = planner_task.execute_sync()
        │         │                │
        │         │                └──> Returns: PlannerTaskPydanticOutput(
        │         │                       list_of_plans_per_task=[
        │         │                         PlanPerTask(
        │         │                           task="Task 1",
        │         │                           plan="Step 1: ... Step 2: ..."
        │         │                         ),
        │         │                         PlanPerTask(
        │         │                           task="Task 2",
        │         │                           plan="Step 1: ... Step 2: ..."
        │         │                         ),
        │         │                         ...
        │         │                       ]
        │         │                     )
        │         │
        │         └──> Return list_of_plans_per_task
        │
        ├──> [5] APPEND PLANS TO TASKS
        │         │
        │         └──> For each task, plan in zip(tasks, plans):
        │                task.description += "\n\n" + plan
        │
        └──> [6] Continue with normal crew execution
                  (all tasks now have detailed plans)


┌───────────────────────────────────────────────────────────────────┐
│                    ВИЗУАЛИЗАЦИЯ ПРОЦЕССА                          │
└───────────────────────────────────────────────────────────────────┘

BEFORE PLANNING:

  Task 1: "Research market trends"
    Agent: Market Analyst
    Tools: [search, scrape]

  Task 2: "Write blog post about findings"
    Agent: Content Writer
    Tools: [write_file]

  Task 3: "Create social media posts"
    Agent: Social Media Manager
    Tools: [post_to_twitter]

        ↓
        ↓ Planning Agent analyzes all tasks
        ↓

PLANNER CREATES UNIFIED STRATEGY:

  "Looking at all three tasks together, I recommend:

   Task 1 Plan:
   Step 1: Use search tool with specific queries for Q4 2024 trends
   Step 2: Scrape top 5 industry reports
   Step 3: Organize findings by category
   Step 4: Ensure data is ready for Task 2

   Task 2 Plan:
   Step 1: Review Task 1 output for key insights
   Step 2: Create blog outline with sections:
      - Introduction, Trend #1, Trend #2, Conclusion
   Step 3: Write each section, citing Task 1 data
   Step 4: Save with descriptive filename for Task 3 reference

   Task 3 Plan:
   Step 1: Extract key quotes from Task 2 blog post
   Step 2: Create 3 tweet variations highlighting different angles
   Step 3: Ensure consistency with blog message
   Step 4: Post using post_to_twitter tool"

        ↓
        ↓ Plans appended to task descriptions
        ↓

AFTER PLANNING:

  Task 1: "Research market trends

  [EXECUTION PLAN]
  Step 1: Use search tool with specific queries for Q4 2024..."

  Task 2: "Write blog post about findings

  [EXECUTION PLAN]
  Step 1: Review Task 1 output for key insights..."

  Task 3: "Create social media posts

  [EXECUTION PLAN]
  Step 1: Extract key quotes from Task 2 blog post..."

  → All tasks now have coordinated, detailed plans
  → Agents execute with clear strategy
```

### Используемые промты

**Planning Agent Prompts:**
1. **Role:** "Task Execution Planner"
2. **Goal:** "Create extremely detailed, step-by-step plan..."
3. **Backstory:** "Planner agent for crew planning"
4. **Task Description:** Динамический промт со всей информацией о задачах
5. **Expected Output:** "Step by step plan on how the agents can execute..."

### Ключевые моменты

- Planning работает на уровне ВСЕЙ команды, а не отдельных агентов
- Создается отдельный специализированный агент-планировщик
- Выходные данные структурированы (Pydantic модель)
- Планы координируют работу между задачами
- Выполняется ОДИН РАЗ перед началом всех задач

---

## 4. Иерархический пайплайн (Hierarchical Process)

**Код:** `lib/crewai/src/crewai/crew.py:824-853`

### Описание

В иерархическом режиме создается агент-менеджер, который не выполняет задачи сам, а делегирует их подходящим агентам команды. Менеджер анализирует задачу и решает, какому агенту её поручить.

### ASCII Схема

```
┌─────────────────────────────────────────────────────────────────────┐
│              HIERARCHICAL PROCESS (process=Process.hierarchical)     │
└─────────────────────────────────────────────────────────────────────┘

Crew.kickoff()
        │
        ├──> Detect process=Process.hierarchical
        │
        ├──> _run_hierarchical_process()
        │         │
        │         ├──> [1] CREATE/GET MANAGER AGENT
        │         │         │
        │         │         ├──> If manager_agent provided:
        │         │         │      └──> Use provided manager
        │         │         │
        │         │         └──> Else: Create default manager
        │         │                ┌──────────────────────────────────────┐
        │         │                │ MANAGER AGENT:                       │
        │         │                │                                      │
        │         │                │ role: i18n.retrieve(                 │
        │         │                │   "hierarchical_manager_agent",      │
        │         │                │   "role"                             │
        │         │                │ ) = "Crew Manager"                   │
        │         │                │                                      │
        │         │                │ goal: i18n.retrieve(                 │
        │         │                │   "hierarchical_manager_agent",      │
        │         │                │   "goal"                             │
        │         │                │ ) = "Manage the team to complete     │
        │         │                │      the task in the best way        │
        │         │                │      possible."                      │
        │         │                │                                      │
        │         │                │ backstory: i18n.retrieve(            │
        │         │                │   "hierarchical_manager_agent",      │
        │         │                │   "backstory"                        │
        │         │                │ ) = "You are a seasoned manager..."  │
        │         │                │                                      │
        │         │                │ tools: AgentTools(                   │
        │         │                │   agents=self.agents                 │
        │         │                │ ).tools()                            │
        │         │                │ → Delegation tools for all agents    │
        │         │                │                                      │
        │         │                │ allow_delegation: True               │
        │         │                │                                      │
        │         │                │ llm: self.manager_llm                │
        │         │                └──────────────────────────────────────┘
        │         │
        │         ├──> [2] SET MANAGER CONTEXT
        │         │         │
        │         │         └──> manager_agent.crew = self
        │         │
        │         ├──> [3] EXECUTE TASKS THROUGH MANAGER
        │         │         │
        │         │         └──> _execute_tasks(self.tasks)
        │         │                │
        │         │                └──> For each task:
        │         │                       │
        │         │                       ├──> agent_to_use = manager_agent
        │         │                       │
        │         │                       ├──> Inject delegation tools:
        │         │                       │      ┌──────────────────────────┐
        │         │                       │      │ AVAILABLE TOOLS:         │
        │         │                       │      │                          │
        │         │                       │      │ • Delegate work to:      │
        │         │                       │      │   - Research Analyst     │
        │         │                       │      │   - Content Writer       │
        │         │                       │      │   - Data Engineer        │
        │         │                       │      │                          │
        │         │                       │      │ • Ask question to:       │
        │         │                       │      │   - Research Analyst     │
        │         │                       │      │   - Content Writer       │
        │         │                       │      │   - Data Engineer        │
        │         │                       │      └──────────────────────────┘
        │         │                       │
        │         │                       └──> Manager executes task
        │         │                              │
        │         │                              ├──> Manager analyzes task
        │         │                              │
        │         │                              ├──> Manager chooses agent
        │         │                              │      via delegation tool
        │         │                              │
        │         │                              └──> Chosen agent executes
        │         │
        │         └──> Return crew output
        │
        └──> Return CrewOutput


┌───────────────────────────────────────────────────────────────────┐
│                    DELEGATION FLOW ДЕТАЛЬНО                       │
└───────────────────────────────────────────────────────────────────┘

SETUP:
  Crew has 3 agents:
    - Agent A: Research Analyst (tools: search, scrape)
    - Agent B: Content Writer (tools: write_file)
    - Agent C: Data Engineer (tools: sql_query, analyze)

  Task: "Analyze customer data and create report"

        ↓

MANAGER RECEIVES TASK:

  Manager Prompt:
    ┌──────────────────────────────────────────────────────────┐
    │ You are Crew Manager. You are a seasoned manager with   │
    │ a knack for getting the best out of your team.          │
    │ Your personal goal is: Manage the team to complete the  │
    │ task in the best way possible.                          │
    │                                                          │
    │ You ONLY have access to the following tools:            │
    │                                                          │
    │ • Delegate work to coworker                             │
    │   Coworkers: Research Analyst, Content Writer,          │
    │              Data Engineer                              │
    │   Input: {task, context, coworker}                      │
    │                                                          │
    │ • Ask question to coworker                              │
    │   Coworkers: Research Analyst, Content Writer,          │
    │              Data Engineer                              │
    │   Input: {question, context, coworker}                  │
    │                                                          │
    │ Current Task: Analyze customer data and create report   │
    │                                                          │
    │ Thought:                                                 │
    └──────────────────────────────────────────────────────────┘

MANAGER REASONING:

  Iteration 1:
    Thought: This task requires data analysis followed by
             report writing. I should delegate to Data Engineer
             first for analysis.
    Action: Delegate work to coworker
    Action Input: {
      "coworker": "Data Engineer",
      "task": "Analyze customer data from Q4 2024",
      "context": "We need to understand customer behavior..."
    }

    → Data Engineer executes → Returns analysis results

  Iteration 2:
    Thought: Now I have the analysis. I need to create a
             professional report. Content Writer is best for this.
    Action: Delegate work to coworker
    Action Input: {
      "coworker": "Content Writer",
      "task": "Create executive report from analysis",
      "context": "[Data Engineer's analysis results]"
    }

    → Content Writer executes → Returns formatted report

  Iteration 3:
    Thought: I now have the complete report
    Final Answer: [Complete report created by Content Writer]

        ↓

RESULT: Task completed through 2 delegations
```

### Используемые промты

1. **hierarchical_manager_agent.role** - "Crew Manager"
2. **hierarchical_manager_agent.goal** - управление командой
3. **hierarchical_manager_agent.backstory** - опыт менеджера
4. **delegate_work** - промт инструмента делегирования
5. **ask_question** - промт инструмента для вопросов
6. **manager_request** - формат ответа на запрос менеджера

### Ключевые моменты

- Менеджер НЕ выполняет задачи сам
- Менеджер принимает решения о делегировании
- Каждая задача проходит через менеджера
- Менеджер координирует работу команды
- Агенты получают задачи через инструмент делегирования

---

## 5. Пайплайн делегирования (Agent Delegation)

**Код:** `lib/crewai/src/crewai/tools/agent_tools/delegate_work_tool.py`, `lib/crewai/src/crewai/tools/agent_tools/ask_question_tool.py`

### Описание

Агенты могут делегировать задачи другим агентам в команде (если `allow_delegation=True`). Это позволяет разделять сложные задачи между специалистами.

### ASCII Схема

```
┌───────────────────────────────────────────────────────────┐
│        AGENT DELEGATION PIPELINE (allow_delegation=True)  │
└───────────────────────────────────────────────────────────┘

Agent A (with allow_delegation=True) executing task
        │
        ├──> Receives delegation tools:
        │      • Delegate work to coworker
        │      • Ask question to coworker
        │
        ├──> During execution loop, decides to delegate
        │
        ├──> Uses "Delegate work to coworker" tool
        │         │
        │         └──> DelegateWorkTool._run()
        │                │
        │                ├──> Parse input:
        │                │      {
        │                │        "task": "Research AI trends",
        │                │        "context": "Full context...",
        │                │        "coworker": "Research Analyst"
        │                │      }
        │                │
        │                ├──> Find coworker agent by role
        │                │
        │                ├──> Create delegated task:
        │                │      Task(
        │                │        description=input["task"],
        │                │        agent=coworker_agent
        │                │      )
        │                │
        │                ├──> Execute delegated task:
        │                │      └──> coworker_agent.execute_task()
        │                │             (full execution loop)
        │                │
        │                └──> Return coworker's result
        │
        └──> Agent A receives result and continues
```

### Используемые промты

1. **delegate_work** - описание инструмента делегирования
2. **ask_question** - описание инструмента для вопросов
3. **agent_tool_unexisting_coworker** - ошибка несуществующего коллеги
4. **manager_request** - формат ответа на делегированную задачу

---

## 6. Пайплайн с базой знаний (Knowledge Retrieval)

**Код:** `lib/crewai/src/crewai/agent/core.py:386-450`

### Описание

Когда у агента или команды есть база знаний, перед выполнением задачи система оптимизирует поисковый запрос и извлекает релевантные документы из векторной базы данных.

### ASCII Схема

```
┌───────────────────────────────────────────────────────────┐
│         KNOWLEDGE RETRIEVAL PIPELINE                      │
└───────────────────────────────────────────────────────────┘

Agent.execute_task()
        │
        ├──> Check if knowledge available
        │
        ├──> YES → Knowledge retrieval process
        │         │
        │         ├──> [1] Emit KnowledgeRetrievalStartedEvent
        │         │
        │         ├──> [2] OPTIMIZE SEARCH QUERY
        │         │         │
        │         │         ├──> System Prompt:
        │         │         │      ┌────────────────────────────────┐
        │         │         │      │ knowledge_search_query_        │
        │         │         │      │ system_prompt:                 │
        │         │         │      │                                │
        │         │         │      │ "Your goal is to rewrite the   │
        │         │         │      │  user query so that it is      │
        │         │         │      │  optimized for retrieval from  │
        │         │         │      │  a vector database..."         │
        │         │         │      └────────────────────────────────┘
        │         │         │
        │         │         ├──> User Prompt:
        │         │         │      ┌────────────────────────────────┐
        │         │         │      │ knowledge_search_query:        │
        │         │         │      │                                │
        │         │         │      │ "The original query is:        │
        │         │         │      │  {task_prompt}."               │
        │         │         │      └────────────────────────────────┘
        │         │         │
        │         │         └──> LLM optimizes query for vector search
        │         │                Example:
        │         │                  Original: "Analyze market trends"
        │         │                  Optimized: "market trends analysis
        │         │                             stock performance Q4 2024"
        │         │
        │         ├──> [3] QUERY AGENT KNOWLEDGE
        │         │         │
        │         │         └──> knowledge.query([optimized_query])
        │         │                │
        │         │                └──> Returns: List of relevant documents
        │         │
        │         ├──> [4] QUERY CREW KNOWLEDGE (if available)
        │         │         │
        │         │         └──> crew.query_knowledge([optimized_query])
        │         │                │
        │         │                └──> Returns: List of relevant documents
        │         │
        │         ├──> [5] APPEND TO TASK PROMPT
        │         │         │
        │         │         └──> task_prompt += "\n\nKnowledge:\n" +
        │         │                              extracted_snippets
        │         │
        │         ├──> [6] Emit KnowledgeRetrievalCompletedEvent
        │         │
        │         └──> Continue with enhanced task_prompt
        │
        └──> Execute task with knowledge context
```

### Используемые промты

1. **knowledge_search_query** - обертка запроса
2. **knowledge_search_query_system_prompt** - оптимизация для векторного поиска

---

## 7. Пайплайн с памятью (Memory Integration)

**Код:** `lib/crewai/src/crewai/agent/core.py:346-381`

### Описание

Система памяти сохраняет информацию из предыдущих взаимодействий и извлекает релевантный контекст для текущей задачи.

### ASCII Схема

```
┌───────────────────────────────────────────────────────────┐
│            MEMORY INTEGRATION PIPELINE                    │
└───────────────────────────────────────────────────────────┘

Agent.execute_task()
        │
        ├──> Check if crew has memory
        │
        ├──> YES → Memory retrieval process
        │         │
        │         ├──> [1] Emit MemoryRetrievalStartedEvent
        │         │
        │         ├──> [2] BUILD CONTEXTUAL MEMORY
        │         │         │
        │         │         ├──> Query Short-term Memory:
        │         │         │      Recent interactions, last N messages
        │         │         │
        │         │         ├──> Query Long-term Memory:
        │         │         │      Important facts stored permanently
        │         │         │
        │         │         ├──> Query Entity Memory:
        │         │         │      Relationships and entity information
        │         │         │
        │         │         ├──> Query External Memory:
        │         │         │      User-provided memory context
        │         │         │
        │         │         └──> Combine all memories
        │         │
        │         ├──> [3] APPEND TO TASK PROMPT
        │         │         │
        │         │         └──> Use "memory" slice:
        │         │                ┌────────────────────────────────┐
        │         │                │ "\n\n# Useful context: \n       │
        │         │                │  {memory}"                     │
        │         │                └────────────────────────────────┘
        │         │
        │         ├──> [4] Emit MemoryRetrievalCompletedEvent
        │         │
        │         └──> Continue with enhanced task_prompt
        │
        └──> After execution:
               └──> Save new information to memory
```

### Используемые промты

1. **memory** - формат добавления памяти к промту
2. **summary** - суммаризация длинных разговоров

---

## 8. Пайплайн обратной связи (Human Feedback Loop)

**Код:** `lib/crewai/src/crewai/agents/crew_agent_executor.py:467-537`

### Описание

Когда включен режим human input, пользователь может давать обратную связь на результаты агента, после чего агент улучшает свой ответ.

### ASCII Схема

```
┌───────────────────────────────────────────────────────────┐
│         HUMAN FEEDBACK LOOP (task.human_input=True)       │
└───────────────────────────────────────────────────────────┘

Task execution completes → AgentFinish
        │
        ├──> Check if human_input=True or ask_for_human_input=True
        │
        ├──> YES → _handle_human_feedback()
        │         │
        │         ├──> [1] SHOW OUTPUT TO USER
        │         │         │
        │         │         └──> "Here is the agent's output:
        │         │                [agent's answer]
        │         │
        │         │                Please provide feedback
        │         │                (or press Enter to accept):"
        │         │
        │         ├──> [2] GET USER FEEDBACK
        │         │         │
        │         │         ├──> If feedback is empty:
        │         │         │      └──> User satisfied → Return answer
        │         │         │
        │         │         └──> If feedback provided:
        │         │                └──> Continue to refinement
        │         │
        │         ├──> [3] REFINE WITH FEEDBACK
        │         │         │
        │         │         ╔══════════════════════════╗
        │         │         ║  FEEDBACK REFINEMENT LOOP ║
        │         │         ╚══════════════════════════╝
        │         │                │
        │         │                ├──> Append feedback to messages:
        │         │                │      ┌──────────────────────────┐
        │         │                │      │ feedback_instructions:   │
        │         │                │      │                          │
        │         │                │      │ "User feedback:          │
        │         │                │      │  {feedback}              │
        │         │                │      │  Instructions: Use this  │
        │         │                │      │  feedback to enhance the │
        │         │                │      │  next output iteration.  │
        │         │                │      │  Note: Do not respond or │
        │         │                │      │  add commentary."        │
        │         │                │      └──────────────────────────┘
        │         │                │
        │         │                ├──> Call _invoke_loop() again
        │         │                │      (agent refines answer)
        │         │                │
        │         │                ├──> Get improved answer
        │         │                │
        │         │                ├──> Show to user again
        │         │                │
        │         │                ├──> Ask for more feedback
        │         │                │
        │         │                └──> If satisfied: Exit loop
        │         │                     Else: Continue refinement
        │         │
        │         └──> Return final refined answer
        │
        └──> Continue with task completion


EXAMPLE FLOW:

Initial Answer:
  "The market trends show growth in tech sector."

User Feedback:
  "Can you provide specific numbers and timeframes?"

Refined Answer (Iteration 1):
  "Tech sector grew 15% in Q4 2024, with cloud computing
   up 22% and AI/ML up 31%."

User Feedback:
  "" (empty - satisfied)

  → Final answer accepted
```

### Используемые промты

1. **feedback_instructions** - инструкции по использованию feedback
2. **human_feedback** - промт для повторной оценки с учетом feedback

---

## 9. Sequential vs Parallel Execution

**Код:** `lib/crewai/src/crewai/crew.py:820-942`, `lib/crewai/src/crewai/task.py:474-487`

### Описание

Задачи могут выполняться последовательно (ожидая завершения предыдущей) или параллельно (одновременно).

### ASCII Схема

```
┌───────────────────────────────────────────────────────────┐
│            SEQUENTIAL vs PARALLEL EXECUTION               │
└───────────────────────────────────────────────────────────┘

═══════════════════════════════════════════════════════════
SEQUENTIAL EXECUTION (task.async_execution=False)
═══════════════════════════════════════════════════════════

Task 1 (sync) ──────> [Execute] ──────> Complete
                                              │
                                              ├──> Output saved
                                              │
Task 2 (sync) ─────────────────────────> [Execute] ──> Complete
                                                            │
                                                            ├──> Uses Task 1 output as context
                                                            │
Task 3 (sync) ──────────────────────────────────────> [Execute] ──> Complete
                                                                        │
                                                                        └──> Uses Task 1 & 2 outputs

Timeline:  |──Task1──|──Task2──|──Task3──|

Benefits:
  ✓ Tasks can use previous outputs as context
  ✓ Predictable execution order
  ✓ Clear dependencies

═══════════════════════════════════════════════════════════
PARALLEL EXECUTION (task.async_execution=True)
═══════════════════════════════════════════════════════════

Task 1 (sync)  ──────> [Execute] ──────> Complete
                                              │
                                              └──> Output saved
Task 2 (async) ──────> [Execute in thread] ──┐
                                              ├──> All async tasks
Task 3 (async) ──────> [Execute in thread] ──┤     complete
                                              │
Task 4 (async) ──────> [Execute in thread] ──┘
                                              │
Task 5 (sync)  ───────────────────────────> [Execute] ──> Complete
                                                              │
                                                              └──> Uses Task 1 output
                                                                   (NOT Task 2-4 outputs)

Timeline:  |──Task1──|
                      |──Task2──|
                      |──Task3──|  All parallel
                      |──Task4──|
                                |──Task5──|

Benefits:
  ✓ Faster execution (multiple tasks at once)
  ✓ Independent tasks don't block each other

Limitations:
  ✗ Async tasks cannot use each other's output
  ✗ Async tasks only get context from last sync task
```

### Ключевые моменты

- **Sync tasks** ждут завершения всех предыдущих задач
- **Async tasks** выполняются параллельно в отдельных потоках
- **Context для async** - только от последней sync задачи
- **Использование:** async для независимых задач (research, data gathering)

---

## 10. Conditional Tasks Pipeline

**Код:** `lib/crewai/src/crewai/crew.py:944-968`, `lib/crewai/src/crewai/task.py:245-266`

### Описание

Условные задачи выполняются только если условие (функция) возвращает True на основе результата предыдущей задачи.

### ASCII Схема

```
┌───────────────────────────────────────────────────────────┐
│              CONDITIONAL TASK PIPELINE                    │
└───────────────────────────────────────────────────────────┘

Task 1 (normal) ──────> [Execute] ──────> Output: "SUCCESS"
                                                      │
                                                      │
ConditionalTask 2 ────────────────────────────────────┘
    condition: lambda output: "SUCCESS" in output.raw
        │
        ├──> Evaluate condition(previous_output)
        │      │
        │      ├──> Returns True
        │      │      └──> EXECUTE TASK
        │      │
        │      └──> Returns False
        │             └──> SKIP TASK
        │                   │
        │                   └──> Use skipped_task_output as result


EXAMPLE WITH BRANCHING:

Task 1: Check data quality
   ↓
   Output: "Data quality: POOR"
   ↓
   ├──> ConditionalTask 2:
   │      condition: lambda o: "POOR" in o.raw
   │      task: "Clean and fix data"
   │      ✓ EXECUTES (condition True)
   │
   └──> ConditionalTask 3:
          condition: lambda o: "GOOD" in o.raw
          task: "Proceed with analysis"
          ✗ SKIPS (condition False)
          Uses skipped_task_output


FLOW DIAGRAM:

┌──────────────┐
│   Task 1     │
│  (Quality    │
│   Check)     │
└──────┬───────┘
       │
       ├─────── Output ───────┐
       │                      │
       ├────> "POOR" ─────────┼────> ConditionalTask 2
       │                      │       (Clean Data)
       │                      │       → EXECUTES
       │                      │
       └────> "GOOD" ─────────┼────> ConditionalTask 3
                              │       (Analyze Data)
                              │       → SKIPS
                              │
                              └────> ConditionalTask 4
                                      (Send Report)
                                      → Check condition...
```

### Используемые компоненты

- **ConditionalTask** класс (наследуется от Task)
- **condition** - функция принимает TaskOutput, возвращает bool
- **skipped_task_output** - результат если задача пропущена

### Ключевые моменты

- Условие проверяется ПОСЛЕ выполнения предыдущей задачи
- Можно создавать ветвления в workflow
- Пропущенные задачи возвращают predefined output
- Полезно для error handling и alternative flows

---

## Сводная таблица пайплайнов

| Пайплайн | Когда активируется | Основные промты | Ключевая особенность |
|----------|-------------------|-----------------|---------------------|
| **Standard Task** | Всегда | role_playing, tools, task | Базовый ReAct цикл |
| **Reasoning** | `agent.reasoning=True` | initial_plan, refine_plan, create_plan_prompt | Итеративное планирование на уровне агента |
| **Planning** | `crew.planning=True` | Planning Agent prompts | Координированное планирование для всей команды |
| **Hierarchical** | `process=Process.hierarchical` | hierarchical_manager_agent, delegate_work | Менеджер делегирует задачи |
| **Delegation** | `allow_delegation=True` | delegate_work, ask_question | Агенты делегируют друг другу |
| **Knowledge** | Есть knowledge sources | knowledge_search_query, knowledge_search_query_system_prompt | Векторный поиск документов |
| **Memory** | `crew.memory=True` | memory, summary | Извлечение из памяти |
| **Human Feedback** | `task.human_input=True` | feedback_instructions, human_feedback | Итеративное улучшение с пользователем |
| **Parallel** | `task.async_execution=True` | Те же что и Standard | Параллельное выполнение |
| **Conditional** | Тип ConditionalTask | Те же что и Standard | Условное выполнение на основе результата |

---

## Комбинированный пайплайн (все вместе)

Когда включены все возможности, пайплайн выглядит так:

```
1. Crew Planning (если planning=True)
     ↓ Создаются планы для всех задач

2. Task execution начинается
     ↓

3. Agent Reasoning (если reasoning=True)
     ↓ Агент создает план для конкретной задачи

4. Knowledge Retrieval
     ↓ Извлекаются релевантные документы

5. Memory Retrieval
     ↓ Извлекается контекст из памяти

6. Enhanced Task Prompt сформирован
     ↓ (plan + knowledge + memory + context)

7. Agent Execution Loop (ReAct)
     ↓ Может использовать delegation
     ↓ Может использовать tools
     ↓ Итерации до Final Answer

8. Human Feedback (если human_input=True)
     ↓ Пользователь дает обратную связь
     ↓ Агент улучшает ответ

9. Task Complete
     ↓ Сохранение в память
     ↓ Output передается следующей задаче

10. Conditional Check (если ConditionalTask)
     ↓ Проверка условия
     ↓ Выполнение или пропуск
```

---

Это завершает документацию всех основных пайплайнов CrewAI!

