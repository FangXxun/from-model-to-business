# Rethinking Agent Runtime: From Single Decisions to Continuous Execution

*From Model to Business · 02*

In the previous article, we started from the LLM itself and derived the core architecture of an Agent: one intelligent core surrounded by a Context System, a Tool System, and a Runtime.

The LLM understands information, analyzes problems, and makes decisions. Tools supply external capabilities. Context gives the model a basis for its decisions. The Runtime coordinates all of them.

One key question remains:

**When a user gives an Agent a complex task, how do we keep it working through the job instead of stopping after a single output?**

Consider a request like:

"Analyze our current inventory risk and put together next month's procurement plan."

That is clearly not a simple Q&A.

The system may need to query stock levels, pull sales data, check available budget, and then synthesize everything into a plan. Along the way, it may discover missing information, run follow-up queries, or revise an earlier judgment.

That brings us to how an Agent runs.

## 01. From Single Decisions to Continuous Execution

### 1.1 How an LLM Works by Default

From an application engineering perspective, a single LLM call is simply:

**Input → LLM → Output**

Each call reads the current Context, reasons over it, and generates an output.

Suppose we ask a procurement Agent:

"Show me which products are currently low on stock."

Using the information available, the model decides to call an inventory query tool and outputs a tool call request.

The program executes the query and returns the result.

At that point, a single model call has finished.

If the user goes further—asking the Agent to evaluate stockout risk, cross-check sales trends, and propose a procurement plan—one call is no longer enough, because later decisions depend on the results of earlier actions.

For example:

1. Query current inventory.
2. Notice that several products are running low.
3. Pull sales trends for those specific products.
4. Recalculate projected inventory with incoming shipments factored in.
5. Produce restocking recommendations.

Those steps cannot be fixed completely up front, because what to do next depends on what the earlier steps return.

**Complex tasks are rarely solved in a single decision. They usually require adjusting the next action based on execution feedback.**

### 1.2 ReAct: Combining Reasoning and Acting

ReAct (Reasoning and Acting) is an approach that interleaves reasoning with action.

The basic idea is simple: the model reasons over the information it currently has to decide the next action, runs that action to obtain a new observation, and folds the observation back into the next round of reasoning.

```mermaid
flowchart TD
    A["Reasoning<br/>Decide the next action from current context"]
    B["Acting<br/>Call a tool or perform an external operation"]
    C["Observation<br/>Capture the actual result of the action"]

    A --> B
    B --> C
    C -->|"Feedback"| A
```

In our procurement example, once the Agent queries inventory and gets real numbers back, it uses them to decide whether to pull sales forecasts next.

Rather than mechanically following a hard-coded script, it chooses each step based on what it learns.

What defines ReAct is the alternation between reasoning and acting—not pre-defining every step in advance.

Still, ReAct describes a *model decision method*. Production software also has to answer an engineering question:

**What triggers the next model call? What actually executes the tool? And what decides when the whole task is done?**

An LLM will not automatically invoke itself a second time after returning an output, and a tool will not decide what should happen next.

External code has to orchestrate that loop.

### 1.3 Agent Loop: Turning Decisions Into a Running Program

In practice, we need a Runtime program that wires together model calls, output parsing, tool execution, feedback handling, and task state updates.

Organizing multiple rounds of model decisions and actions inside a program loop is commonly called an **Agent Loop**.

It does not sit at the same level of abstraction as ReAct.

ReAct describes a decision method combining reasoning and action; Agent Loop describes how code keeps executing those decisions until the task concludes.

A typical loop looks like this:

```mermaid
flowchart TD
    A["User task"] --> B["Call LLM"]
    B --> C["Parse model output"]
    C --> D["Execute tool or program logic"]
    D --> E["Capture result and update state"]
    E --> F{"Should execution continue?"}
    F -->|"Yes"| G["Build next-round context"]
    G --> B
    F -->|"No"| H["Complete, pause, or handle error"]
```

Notice that looping does not mean every single step inside the loop has to call the LLM.

If the program can already confirm from task state that every goal is satisfied, it can stop immediately without spending another model call just to ask whether to exit.

Likewise, tool failures or steps awaiting user confirmation can be handled directly by deterministic business rules.

**ReAct addresses how the model combines reasoning and acting; Agent Loop addresses how code orchestrates multiple rounds of decisions and execution.**

They belong to different layers. An Agent Loop can host ReAct, and it can just as easily host other decision methods—it is not tied exclusively to ReAct.

## 02. Decision vs. Exit: Two Distinct Questions at Runtime

So far we have looked at how the model picks the next action and how code drives multiple iterations.

In real systems, though, there is another distinction that is easy to blur:

**What to do next and whether to keep going are two different questions.**

### 2.1 Action Decision: What Should Happen Next?

Action decisions focus on advancing the task.

After an inventory lookup finishes, for example, the model may weigh:

- Do we need to check the sales forecast?
- Do we need to compute safety stock?
- Do we need to compare procurement costs?
- Do we already have enough to draft a procurement plan?

Because these choices often involve language understanding, synthesis, and business judgment, the LLM is usually well suited to participate in them.

### 2.2 Exit Decision: Should Execution Continue?

Exit decisions focus on whether the task has met its stopping condition.

They do not always require the LLM.

Suppose the user asks for the current inventory level of a single product, and the program has already received the complete result and confirmed it can be returned directly.

There is no reason to make another LLM call just to ask if we are done—code can finish immediately.

On the other hand, if the user asks for *both* current inventory *and* recent sales history, and only the inventory query has completed, the task cannot be considered complete even if the model has already written a polished-sounding reply.

The program needs to check task state to verify whether any goals remain unfinished.

So exit decisions can be handled directly by code rules, or assisted by the model in more open-ended cases—but the final validation still belongs in code.

### 2.3 Paused, Completed, and Failed States

Real-world applications also need to distinguish between different task states:

| State | Meaning |
| --- | --- |
| Running | Task is still executing |
| Completed | Task has satisfied its completion criteria |
| Paused | Waiting on an external condition before continuing |
| Blocked | Hit an unresolved blocker |
| Failed | Execution failed |

For instance, a procurement Agent may finish drafting a plan, yet submitting the purchase request requires user confirmation.

The task should enter `Paused` and wait for the user—not be marked `Completed`.

Or if the inventory API throws an error, the Runtime can record the failure reason, preserve the current state, and wait for a retry or human intervention.

None of these states can be reduced to whether the model happened to emit a final message.

**The model thinking it is done does not mean the program has verified completion; the program stopping does not mean the business task succeeded.**

An Agent Runtime therefore needs explicit exit, pause, and error-handling logic—not just action decisions.

An Agent Loop is a common pattern for sustained execution, but looping itself is not mandatory for every task.

What *is* mandatory is clear control over when to continue, when to pause, and when to stop.

## 03. Different Ways to Execute Tasks

So far we have covered the core questions every runtime has to handle.

In practice, tasks behave very differently: some have paths we can define up front, some have to adapt based on execution results, some need an overall plan before starting, and some only need a single decision.

Before comparing them, it helps to clarify one thing: **Workflow, ReAct, Agent Loop, and Plan-and-Execute do not all sit at the same level of abstraction.**

They span process orchestration, model decision-making, program execution, and task planning—so they shouldn't be treated as four mutually exclusive modes.

### 3.1 Workflow: Predefined Execution Paths

A Workflow defines steps and transition rules up front during development.

Consider a standard purchase request flow:

```mermaid
flowchart TD
    A["Extract request details"] --> B["Query inventory"]
    B --> C["Validate rules"]
    C --> D{"Meets purchase criteria?"}
    D -->|"Yes"| E["User confirmation"]
    D -->|"No"| F["End workflow"]
    E --> G["Create purchase order"]
    G --> H["Done"]
```

Code executes each step along the defined transitions—branching one way when a condition holds, another way when it doesn't.

Workflows can include conditionals, loops, parallel nodes, and even LLM calls inside individual steps.

Their defining trait is that the main execution path is fixed at development time.

That works very well when business rules are clear and processes are stable.

Trouble shows up when users can make open-ended requests that combine multiple capabilities in one turn.

Suppose a system has 10 freely composable business capabilities. Counting non-empty combinations alone, the theoretical total is:

$$
2^{10}-1=1023
$$

And that is before accounting for ordering, conditional branches, or dependencies.

Of course, nobody builds over a thousand separate Workflows—reusable subflows, parameterization, and dynamic routing eliminate much of the duplication.

Even so, trying to cover every open-ended user request with predefined branches can quickly become hard to design and maintain.

**Workflows excel at well-defined processes; they are a poor fit for enumerating every possible combination of open-ended requests.**

### 3.2 ReAct and Agent Loop: Dynamic Decisions and Program Execution

We already introduced ReAct and Agent Loop above, and it is worth reinforcing that they are not competing alternatives.

ReAct focuses on how the model reasons over current context, selects an action, and folds the observation back into subsequent reasoning.

Agent Loop is the program structure that coordinates model calls, tool execution, feedback, and state updates.

When a user asks to analyze inventory risk, for instance, we don't have to script every possible query sequence ahead of time. The model decides what to inspect next based on what it sees, and the Runtime executes those steps and feeds the results into the next turn.

| Layer | Question It Answers |
| --- | --- |
| ReAct | How does the model choose actions from observations? |
| Agent Loop | How does code orchestrate multiple turns of model calls and actions? |

Again, an Agent Loop does not require the LLM to make every decision. Deterministic checks belong in code, specialized calculations belong in algorithms, and the model handles the parts that call for language understanding and synthesis.

### 3.3 Plan-and-Execute: Plan First, Then Execute

When a task is complex enough to require decomposition, deciding purely one step at a time can make it harder to stay aligned with the overall goal.

Take:

"Analyze company-wide inventory risk and build next month's procurement plan around available cash flow."

That naturally breaks into sub-tasks:

1. Inventory risk analysis.
2. Sales trend forecasting.
3. Available budget analysis.
4. Procurement plan drafting.

Along with clear dependencies—drafting the plan waits until inventory analysis, sales forecasting, and budget analysis are done.

That is the core idea behind Plan-and-Execute: the planning stage decomposes the goal and maps out dependencies, while the execution stage carries out each piece.

Crucially, Plan-and-Execute does not dictate *how* each sub-task runs. One sub-task might run as a Workflow, another through an Agent Loop, and another as a plain algorithm or program. And if results diverge from expectations, the plan can be revised.

**Planning organizes the overall task; execution mechanisms carry out each individual piece.**

### 3.4 How These Approaches Fit Together

Each concept addresses a different problem:

| Concept | Layer | Primary Problem Solved |
| --- | --- | --- |
| Workflow | Process orchestration | Running along a predefined path |
| ReAct | Decision method | Interleaving reasoning and action |
| Agent Loop | Program runtime | Coordinating repeated model calls and tool execution |
| Plan-and-Execute | Task planning | Decomposing and structuring complex tasks |

They are not mutually exclusive.

A complex task can use Plan-and-Execute to break down the high-level goal, run sub-tasks inside an Agent Loop, hand deterministic business steps to a Workflow, and rely on ReAct for dynamic decisions.

You don't need to pick a single execution mode for an entire system—design each piece around the task it serves.

### 3.5 Other Runtime Optimization Mechanisms

Beyond those core building blocks, you will often run into a few additional patterns tied to planning, decision-making, or execution. They don't sit at the same abstraction layer, and none of them are mandatory.

**Reflection**

Review the generated output, catch issues, and revise before returning it.

```mermaid
flowchart TD
    A["Generate output"] --> B["Review & evaluate"]
    B --> C{"Meets criteria?"}
    C -->|"Yes"| D["Return output"]
    C -->|"No"| E["Send revision feedback"]
    E --> A
```

Best for improving output quality—writing, code generation, or proposal drafting where a review pass pays off.

**Tree Search**

Keep multiple candidate decision paths alive, explore and evaluate them, and choose the strongest option. Useful for hard decisions where greedy single-path choices fall short, at the cost of higher compute and evaluation overhead.

**Parallel Execution**

Run independent tasks concurrently instead of waiting for each one sequentially—for example, fetching inventory, sales data, and available budget at the same time before synthesizing. Great for latency and throughput, provided you respect true data dependencies.

**Multi-Agent**

When a business spans multiple distinct domains, split responsibilities across separate Agents—for instance, an inventory Agent, a finance Agent, and a procurement Agent.

The point isn't multiplying model calls or maximizing Agent count; it is clear domain boundaries and focused responsibilities.

## 04. From Runtime Mechanisms to Engineering Practice

Knowing the patterns is one thing; combining them sensibly inside a real business is where the hard work actually sits.

### 4.1 The Boundaries of Workflows

A Workflow shines when paths are clear and code can strictly govern every step's input, output, and transition.

When capabilities multiply and user requests become open-ended, trying to anticipate every path up front creates a maze of combinations and maintenance overhead.

That isn't a flaw in Workflows—it's simply their boundary.

Use Workflows where processes are clear, stable, and predictable. For open-ended tasks where users freely combine capabilities, avoid hard-coding every possible combination as a fixed flowchart.

**Local business processes can be deterministic even when the overall task path is not.**

That is why, in complex Agent systems, I prefer investing in clean capability design rather than endlessly multiplying workflow branches.

### 4.2 Multi-Agent Design Starts With Business Abstraction

The real value of Multi-Agent systems isn't splitting one task into several LLM calls. It is organizing related rules, knowledge, and capabilities around sensible business domains.

An enterprise assistant might touch inventory, finance, procurement, sales, and customer management—each with its own rules, vocabulary, and tools.

Putting everything inside one Agent steadily inflates the context and decision space the model has to navigate.

Grouping cohesive capabilities into domain modules—and coordinating them through planning and execution—applies the classic divide-and-conquer principle.

Still, not every module needs to be its own Agent. If a group of tools is tightly related and lightweight, keeping it in a single module (or loading it dynamically) is plenty.

**Good Multi-Agent design rests on sound domain abstraction—not splitting Agents just for the sake of having more Agents.**

### 4.3 There Is No Single Best Runtime

Looking back across these mechanisms, each one solves a distinct problem:

| Task Characteristic or Problem | Candidate Design |
| --- | --- |
| Execution path is well defined | Workflow |
| Decisions depend on live observations | ReAct |
| Multi-turn decisions and tool calls need orchestration | Agent Loop |
| Overall task is complex and needs decomposition | Plan-and-Execute |
| Output benefits from review and revision | Reflection |
| Multiple candidate decision paths need exploration | Tree Search |
| Independent sub-tasks can run concurrently | Parallel Execution |
| Domains are complex enough to benefit from specialization | Multi-Agent |

You can use them alone or stack them across layers—for example, Plan-and-Execute for overall coordination, an Agent Loop inside each specialized Agent, and Workflows for deterministic sub-processes.

More layers doesn't automatically mean a better system. Every mechanism adds design, runtime, and maintenance cost.

Start by understanding the business task itself: which decisions need the LLM, which belong in deterministic code, which need specialized algorithms, and which must stay with a human—then pick the simplest runtime that fits.

**No runtime pattern fits every business. The right design always starts from the requirements.**

## Closing: Technology Ultimately Serves the Business

Starting from a single LLM call, we walked through ReAct, Agent Loop, and the broader landscape of planning and execution mechanisms.

Those techniques offer useful options, but they are not the goal.

In real projects, what matters most isn't memorizing every Agent pattern or building the most elaborate architecture—it is understanding the business task well enough to decide what belongs in the LLM, what belongs in code, what belongs in specialized algorithms, what requires human judgment, and how all of them should collaborate.

That is where I see the core value of a Forward Deployed Engineer (FDE):

**An FDE doesn't just wire AI into a business system. Starting from the business problem, an FDE decides how to combine LLMs, code, algorithms, and human expertise so the technology actually solves the problem.**

And a specialized Agent is the output of that business understanding and engineering design.

If building an Agent extends general model capabilities into real workflows, the FDE's job is turning that general capability into reliable domain capability.

Once the runtime is in place, one major question remains:

**On every single decision, what information should the model actually receive?**

How does task state carry forward? How do we draw on past experience? How do we organize context across different business modules?

That is the topic of the next article—Context Engineering.
