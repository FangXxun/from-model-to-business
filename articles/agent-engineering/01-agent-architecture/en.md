# From LLM to Agent: Rethinking the System Architecture of AI Agents

*From Model to Business · 01*

As I built Agents in practice, I gradually noticed that many concepts in this space don't actually sit at the same level of abstraction.

Memory, RAG, MCP, Skills, ReAct, and Workflow all sound like essential building blocks for an Agent, yet they solve very different categories of problems.

If you start from these technologies when trying to understand Agents, it is easy to see plenty of implementation techniques without ever grasping the basic structure of the system.

So I want to start from the model itself and work upward to derive the core architecture of an Agent.

For now, we won't go into complex task planning, multi-agent collaboration, or specific frameworks.

Let's start with the most fundamental question:

**What do we actually need to build around a large language model so it can take part in real-world tasks?**

## 01. What Is the Difference Between an LLM and an Agent?

A Large Language Model (LLM) is an AI model trained on vast amounts of data that can understand language, generate content, and perform a degree of reasoning.

As a mental model, you can think of an LLM as someone with very broad knowledge and strong comprehension and judgment.

From an application engineering perspective, an LLM's basic mode of operation can be simplified as:

**Input → LLM → Output**

Whether it is answering a simple question or working through a complex chain of reasoning, it takes the information given to it and produces an output.

However, an LLM on its own has clear boundaries.

For example, we can ask it:

"How do you tell whether a company's inventory level is healthy?"

It can explain concepts like inventory turnover, safety stock, and demand forecasting.

But if we go a step further and ask:

"Analyze our company's current inventory and identify which products need restocking."

An LLM alone cannot complete that reliably.

It doesn't know what products the company carries, what the current stock levels are, or how recent sales look—and it has no way to log into the company's inventory management system to look them up.

It has the ability to analyze a problem, but it lacks the ability to gather external information and take real-world actions.

The most straightforward way to bridge that gap is to give the model tools.

We can give it a database query tool to inspect inventory data, a calculation tool to assess stockout risk, and a business API to create purchase orders.

At the most basic engineering level, we can think of the prototype of an Agent as:

**Agent ≈ LLM + Tools**

Of course, an LLM cannot execute external tools directly. It needs an external program in between to pass messages, run the requested operations, and return the results.

So a more accurate expression is:

**Agent ≈ LLM + Tools + Runtime**

If the LLM is analogous to the brain, tools are how it perceives and acts on the outside world.

Having tool-calling capability doesn't automatically make a system highly autonomous, yet this basic structure captures the real difference between mainstream LLM-based Agents and standalone models.

**An Agent is not a new kind of LLM. It is an application system built around an LLM that can use external capabilities to get tasks done.**

## 02. How Does an Agent Know What It Should Do?

Imagine a company hires a new employee with broad knowledge and sharp comprehension.

The company sets him up with a laptop, gives him access to internal systems, and grants the relevant permissions.

Is he ready to do his job well?

Clearly not.

He has general knowledge and the right tools, but he doesn't yet know his role, his goals, or the company's internal rules of conduct.

An Agent needs the exact same clarity.

For a procurement Agent, for example, we might define the following requirements:

- Your responsibility is to analyze company inventory and provide purchasing recommendations.
- You need to weigh stockout risk, procurement cost, and delivery lead time.
- When required information is missing, gather it first.
- Never create a purchase order without user confirmation.

We pass these requirements to the model as Instructions, and the System Prompt is one common way to carry them.

This is analogous to handing a new hire a job description and operating guidelines—without retraining the model or changing its weights.

It is also why the same underlying LLM can act as a procurement assistant, a coding assistant, a customer support assistant, or a data analysis assistant in different applications.

The model itself may not have changed at all. What changed are the instructions it receives, the information it sees, and the tools it can use.

Of course, behavioral constraints written in a prompt are not real access control.

**Instructions guide the model's behavior; code enforces that real operations follow business rules.**

## 03. How Does an Agent Use Tools?

### 3.1 Connecting the Model to Tools

Suppose we have already equipped our procurement Agent with tools to query inventory, fetch sales forecasts, calculate safety stock, and create purchase orders.

For the LLM to use them, we need to tell it what each tool does, what parameters it takes, and when it should be used.

When the model decides a tool is needed, it emits a structured invocation request that an external program can parse. The external program performs the actual operation and sends the result back.

Common technologies involved here include:

| Technology | Primary Role |
| --- | --- |
| Structured Output | Constrains the structure of model outputs |
| Function Calling | Expresses tool invocation requests and arguments |
| MCP | Standardizes connections between AI applications and external tools or data sources |

Although these sit at different implementation layers, they all help connect the model to external systems.

### 3.2 Tools and Decision-Making

Based on what they do, tools generally fall into three categories.

| Tool Type | Examples |
| --- | --- |
| Information Retrieval | Database queries, web search |
| Specialized Computation | Math calculations, risk scoring |
| Real-World Actions | Creating orders, sending messages |

Even with the exact same tools and permissions, a brand-new buyer and a buyer with ten years of experience will perform very differently.

Tool use therefore really involves three questions:

- **What**: What tools are available?
- **How**: How are they called?
- **When & Why**: When should a tool be used, and why?

The first two are about building and wiring up tool capabilities.

The third is about the basis on which the model makes decisions.

**Having tools does not mean knowing when to use them.**

## 04. What Does an LLM Base Its Decisions On?

Sticking with procurement, suppose a user asks:

"Help me decide whether this product needs to be restocked."

Once the task goal and available actions are clear, the model mainly needs two kinds of information to make that judgment:

**Decision rules, and the relevant information those rules apply to.**

### 4.1 Decision Rules

Decision rules tell the model what principles, criteria, and methods to follow when making a judgment.

Suppose the company uses a simplified restocking rule:

Restock when projected available inventory falls below safety stock, where projected available inventory equals current stock plus incoming shipments minus expected sales over the same period.

Decision rules can come from company policy, domain theory, operating procedures, expert intuition, or explicit requirements from the user.

Just because an LLM has broad general knowledge doesn't mean it knows the exact standard this particular business uses.

### 4.2 Relevant Information

Knowing the rule alone still isn't enough to make a concrete decision.

Suppose the system provides the following facts:

| Item | Value |
| --- | --- |
| Current inventory | 120 units |
| Incoming shipments | 50 units |
| Expected sales (same period) | 150 units |
| Safety stock | 80 units |

Applying the rule above:

Projected available inventory = 120 + 50 − 150 = 20 units.

Since projected available inventory (20) is below safety stock (80), the product needs to be restocked.

Here, the decision rule tells the model *how* to judge, while the relevant information supplies the *facts and figures* needed for that judgment.

Of course, for a problem with an exact formula and deterministic condition like this, ordinary code can make the decision directly.

**Building an Agent around an LLM does not mean every business judgment has to be made by the LLM.**

For the judgments where the model *does* belong, our core job is giving it the right decision rules along with complete, accurate, and relevant information.

And all of that information ultimately enters the model as part of its Context.

## 05. Context: The Information System Built Around the Model

### 5.1 Every Model Call Needs Its Own "History and Present"

During standard inference, an LLM does not automatically accumulate persistent memory from previous interactions.

The reason we can hold multi-turn conversations, refer back to what we discussed earlier, or resume an unfinished task is that an external system keeps feeding the model the relevant information.

**Every call to an LLM essentially requires rebuilding the relevant "past and present" for the current task.**

It needs to know who it is, what has happened so far, what it is currently doing, which rules apply, and what actions it can take next.

Together, all of that makes up the model's Context.

From an application engineering perspective, a single model call can be simplified as:

**Output = LLM(Context)**

Even with the exact same model, different Context can lead to completely different behavior and task outcomes.

So it helps to think of Context as the information environment the model inhabits for that specific call.

### 5.2 What Goes Into Context?

Context isn't a concept sitting alongside task state, memory, and conversation history—it is the unified input that brings them together.

Looking at content and origin, the information an Agent needs can roughly be grouped into the following categories:

| Component | Typical Content |
| --- | --- |
| Instructions | Role, responsibilities, decision rules, behavioral constraints, output format |
| Task Information | User input, task goal, execution plan, task state, execution results |
| Conversation | Message history, conversation summaries, interaction logs |
| Memory | Historical facts, events, user preferences, domain experience |
| Knowledge | Domain theory, business knowledge, company policies, operating methods |
| Environment | Live data, business object state, external environment, UI state |
| Capabilities | Available tools, descriptions, call parameters, usage conditions |

These categories are not strictly isolated from one another.

Decision rules can come from external knowledge; memory can be extracted from conversation history; task state updates as tools return results.

Rebuilding the model's "past and present" does not mean dumping everything into every call.

Different tasks need different information, and even the same task may need different Context at different stages.

That is why we need a **Context System** around the model to handle how information is organized, managed, retrieved, and assembled.

Techniques like RAG, memory retrieval, and context compression are simply engineering tools inside that system, each solving a different sub-problem.

**Context is the information handed to the model on a single call; the Context System is the engineering architecture built to manage and produce it.**

Its core goal is straightforward: give the model the right, necessary, and effective information at the moment it needs it.

## 06. A Complete Agent Architecture

Working through the steps above, we can derive a reasonably complete Agent system starting from a single LLM.

From an application engineering standpoint, I prefer to summarize it as **one intelligent core surrounded by three engineering systems**.

### LLM: The Intelligent Core

Handles natural language understanding, analysis, reasoning, generation, and decision-making—producing outputs based on the current Context.

### Context System: Information Input

Organizes, manages, and supplies the information the model needs. It answers *what the model needs to know*.

### Tool System: External Capabilities

Provides external capabilities such as information retrieval, specialized computation, and real-world actions. It answers *what the model can do*.

### Runtime / Agent Harness: Execution and Control

Coordinates the LLM, Context System, Tool System, and ordinary program logic. It answers *how the whole Agent system runs*.

---

| Component | Core Responsibility |
| --- | --- |
| LLM | Intelligent core |
| Context System | Information input |
| Tool System | External capabilities |
| Runtime / Agent Harness | Execution and control |

This is not a specific Agent framework or a particular execution pattern. It is simply a logical abstraction of how mainstream LLM-based Agent systems fit together—distilled from engineering practice rather than proposed as an industry standard.

Different Agents mainly differ in how they organize information, expose capabilities, make decisions, and control execution.

The point of laying out this architecture isn't to define a rigid standard every Agent must follow, but to clarify which problem each Agent technology is actually trying to solve.

## Closing: From General Intelligence to Specialized Capability

Back to the new hire from the start.

By now, we have clarified his role, handed him tools, decision rules, domain knowledge, history, and live business data, and put operational management around him.

Technically, he has the baseline conditions to start doing real work.

Does that mean he already performs like a seasoned domain expert?

Not necessarily.

Broad general knowledge is not the same as deep domain expertise.

Having tools is not the same as knowing when to use them.

And strong reasoning ability is not the same as professional judgment sharpened by years of practice.

So when building Agents, it helps to separate three layers of questions:

**Architecture:** What components make up an Agent, and what does each one own?

**Runtime:** How do we coordinate model calls, program checks, and tool execution so an Agent can carry complex tasks to completion?

**Specialization:** How do we turn domain knowledge, business rules, past experience, and judgment methods into information and capabilities an Agent can actually use?

If going from LLM to Agent is about extending general intelligence into the external world, then going from a general-purpose Agent to a specialized Agent is about turning that general intelligence into real business capability.

Before we dive into specialization, though, we first need to understand how an Agent coordinates these building blocks to execute complex tasks over multiple steps.

That will be the topic of the next article.

---

## Further Reading

[1] Anthropic — Building Effective Agents

https://www.anthropic.com/engineering/building-effective-agents

[2] Anthropic — Effective Context Engineering for AI Agents

https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

[3] OpenAI — A Practical Guide to Building AI Agents

https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf

[4] Model Context Protocol

https://modelcontextprotocol.io/
