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
