# Rethinking Context Engineering for Agents: Building the Past and Present for LLMs

*From Model to Business · 03*

As I added more business capabilities while building Agents, I found that managing Context gradually became a harder problem than writing prompts.

At the start, the system only needed a role description, conversation history, and a handful of tool definitions. As the scope grew, domain knowledge, user memory, task state, business rules, and tool results all needed to be fed to the model.

If you simply keep appending everything to the Context, the amount of information the model has to process grows steadily—while the slice that actually matters for the current task may be only a fraction of it.

That pushed me to rethink how Context should be designed.

In the first article, I mentioned one idea:

**Every call to an LLM essentially requires rebuilding the relevant "past and present" for the current task.**

So what belongs in that "past and present"? What needs to be stored long term? What needs to be fetched live? And what is only useful during a specific stage of a task?

## 01. Rethinking Context

### 1.1 What Does an LLM Need to Know?

Imagine hiring a buyer with deep domain expertise who knows how to use all of the company's internal systems.

Now hand him a task:

"Based on how the business is doing right now, put together next month's procurement plan."

Even if he is very capable, he cannot start right away.

He needs to know current inventory, sales trends, cash flow, procurement policies, supplier details, and past purchasing experience.

Some of that information is relatively stable, some changes every day, and some only becomes necessary once the analysis is already underway.

An LLM is no different.

In the first article, I simplified a single model call as:

**Output = LLM(Context)**

The model's capability shapes *how* it reasons and processes information, while Context determines *what* it can base its judgment on right now.

Without actual company inventory data, an LLM can only offer generic purchasing advice—it cannot make a judgment grounded in the real state of the business.

### 1.2 What Goes Into Context?

Following the breakdown from the first article, the information an Agent needs can roughly be grouped into seven categories:

| Component | Typical Content |
| --- | --- |
| Instructions | Role responsibilities, behavioral guidelines, decision rules, output requirements |
| Task Information | Task goal, execution plan, task state, execution results |
| Conversation | Message history, conversation summaries, interaction logs |
| Memory | Historical facts, user preferences, relationships, past events |
| Knowledge | Domain theory, business knowledge, company policies, operating methods |
| Environment | Current time, live data, business object state |
| Capabilities | Available tools, call parameters, usage conditions, capability boundaries |

There are no hard walls between these categories.

A company's procurement policy is business knowledge, yet part of it also serves as decision rules. A user preference discovered in conversation can be extracted into memory. A tool result can update task state and also become a business record worth keeping long term.

This categorization exists to make information easier to manage—not to force every piece of information into one rigid storage format.

```mermaid
flowchart TD
    A["Instructions"] --> H["Context System"]
    B["Task Information"] --> H
    C["Conversation"] --> H
    D["Memory"] --> H
    E["Knowledge"] --> H
    F["Environment"] --> H
    G["Capabilities"] --> H
    H --> I["Per-call Context"]
    I --> J["LLM"]
```

What the **Context System** solves is how to organize, manage, and retrieve all of this information—and assemble the right Context for the current model call.

## 02. Organizing and Managing Information

Different kinds of information have different lifecycles, update patterns, and use cases.

If you ignore those differences and dump everything together as plain text, retrieval, updates, and context assembly quickly become messy.

### 2.1 Conversation History vs. Memory

When building a chat assistant, the simplest way to manage Context is passing the most recent turns of conversation to the LLM.

Once history grows past a limit, you summarize it to shrink the payload.

That handles basic multi-turn continuity. But as a user interacts with an assistant over months, conversation history and summaries alone fall short—especially for long-term companion Agents.

Suppose a user has been chatting with an assistant for six months.

Over that time, they may have talked about work, family, hobbies, switching jobs, moving cities, dating, or going through a breakup.

Those details are scattered across many separate sessions.

If the user brings up a friend today, what the assistant really needs is who that friend is, their relationship with the user, and relevant past events—not the last few dozen lines of small talk.

Compressing six months of chat logs into a single running summary runs into a similar wall.

Summaries have a length budget. As new details arrive, older ones get compressed away or lost entirely—and a detail that looked unimportant today can turn out to be the key to understanding something months later.

So in my design, **conversation history and memory are managed separately**.

Conversation history records the interactions that took place. Memory stores information extracted from those interactions that carries ongoing value.

Session summaries are still useful for keeping a single conversation coherent—they just shouldn't be asked to do the job of an entire memory system.

### 2.2 How Should Memory Be Structured?

Discussions of Agent memory often split it into short-term memory and long-term memory.

When designing a real memory system, however, I care more about *what the information means* than *how long it sticks around*.

A common pattern is predefining a list of memory categories and extracting matching items from conversation logs.

While designing memory for a companion Agent, I took a different angle.

If you pay attention to how people actually talk day to day, a large share of conversation isn't just listing static facts about themselves—it's telling stories about *events*.

What happened today, who they ran into, where they went, a disagreement with someone, or an update on something that's been unfolding.

An event can involve a time, a place, participants, what happened, and how relationships shifted along the way. And those events continually enrich our understanding of the people involved.

So for a companion Agent, I lean toward organizing memory around two core anchors:

- **Person Profiles:** Basic info, traits, preferences, and relationships between people.
- **Events:** Things that happened or are unfolding, along with the people involved, time, place, interactions, and follow-up updates.

Suppose the user says they got into an argument with a colleague today.

First, that is an event—we record what happened and who was involved.

Later, when the user mentions that colleague again, the system can attach new updates to the event history and adjust the person's profile and relationship status accordingly.

When the user brings up a *person*, the system can pull that person's profile and related events. When they bring up an *event*, it can pull the people involved and earlier context.

```mermaid
flowchart TD
    A["Conversation history"] --> B["Extraction & analysis"]
    B --> C["Person profiles"]
    B --> D["Events"]
    C <-->|"People ↔ Event links"| D
    D -->|"Updates profiles & relationships"| C
    C --> E["On-demand analysis"]
    D --> E
    E --> F["Derived info: interests, preferences, traits"]
```

As for interests, preferences, or behavioral tendencies, those can be derived from person profiles and event history when needed—you don't always have to build a separate schema for every single attribute on day one.

Of course, that structure comes from the nature of companion Agents.

For work-focused Agents, memory may instead center on projects, customers, business objects, past decisions, and execution lessons. The structure should always follow the domain.

### 2.3 Validity of Information

Events also raise a second problem: **whether information is still valid**.

Suppose a user once told the assistant:

"I've been looking for a new job lately."

A month later, they say:

"I just started at a new company."

The job search is still part of the user's history, but *"the user is currently job-hunting"* is no longer true—and starting the new role may require updating their occupation in the person profile.

This isn't just appending a new memory entry. It involves tracking event progression, changing validity, and updating profiles.

Relationships, preferences, and life circumstances behave the same way.

If a user used to date someone and they later broke up, the past relationship and shared memories still matter—but the model must not treat that person as the user's current partner.

So *whether an event has ended* and *whether a fact inside it is still valid* are two distinct questions.

A piece of information can be kept long term while only being valid for a specific window of time; an event that has already concluded can still shape future judgment.

In practice, I find it helpful to track three separate dimensions:

| Dimension | Question to Answer |
| --- | --- |
| Retention Period | How long should this information be stored? |
| Validity Window | When can this information be treated as a current fact? |
| Usage Condition | Under what circumstances should it be provided to the model? |

That is also why I avoid using retention duration as the primary way to categorize memory.

Duration tells you nothing about what a piece of information means, nor whether it is still accurate.

I prefer organizing memory by business meaning first, then managing change through timestamps, status, and validity attributes.

### 2.4 Memory Systems Can Evolve With the Business

A memory system does not need to be overly elaborate at the start of a project.

As long as raw conversation history is preserved in line with privacy and data-retention requirements, you can re-run extraction and analysis later whenever new requirements appear.

Early on, a product may only need basic user info and explicit preferences.

Later, when relationships and event timelines prove valuable, you can add extraction and modeling for them. If you later want to track shifting interests, you can analyze the existing history, profiles, and events.

And as models improve and extraction rules mature, you can reprocess historical data to upgrade existing memories.

```mermaid
flowchart TD
    A["Raw conversation history"] --> B["Current business needs"]
    B --> C["Extraction & analysis"]
    C --> D["Current memory system"]
    E["New business needs"] --> F["Add or refine extraction rules"]
    A --> G["Re-extract & analyze"]
    F --> G
    G --> H["New or updated memories"]
    H --> D
```

Reprocessing history does carry compute cost, and details that need to take effect immediately still require real-time extraction and updates—if a user explicitly changes a preference, it shouldn't wait for a batch job.

Conceptually, though, storing raw source data and building derived memory can stay loosely coupled.

Memory categories, extraction logic, and refresh cadence can all evolve alongside the business.

Rather than trying to pre-define every possible memory type up front, I prefer starting from what the business actually needs to remember and how it will be used—and building from there.

### 2.5 Knowledge, Task State, and Live Data

Memory isn't the only thing an Agent has to manage.

Consider a procurement Agent:

- Company purchasing policy, safety-stock formulas, and supplier criteria are relatively stable **business knowledge**.
- Which analyses are done and which inputs are still missing belong to **task state**.
- Current stock levels, available cash, and order status are **live data** owned by existing business systems.

None of these have to live inside the same database.

| Information Type | Typical Home |
| --- | --- |
| Domain knowledge & policies | Knowledge base, rule configs, reference docs |
| User memory & past experience | Memory system, historical business records |
| Current task state | Structured task state |
| Live business data | Existing business systems, databases, APIs |
| Instructions & capabilities | Prompt configs, domain modules, tool registry |

In particular, there is no reason to duplicate data that already lives in an operational system just to connect an Agent.

Inventory counts should come from the inventory system—not from whatever number the Agent happened to remember from its last lookup.

The Context System doesn't have to store everything itself; it just needs to know *where* each piece of information lives and *how* to fetch it.

## 03. Retrieving Information

Once information is organized, the next problem is finding what the current task actually needs.

### 3.1 Different Information Calls for Different Retrieval Methods

Because we're building with LLMs, it is tempting to throw embeddings and a vector database at every retrieval problem.

Many business lookups don't need semantic search at all.

When a user asks:

"Pull up last month's procurement records."

The entity and time window are explicit—a structured database query gives the exact answer.

When a user asks:

"What was the name of that supplier that keeps delivering late?"

There is no exact supplier name, so the system may need to search across historical events, delivery-issue logs, and semantic descriptions.

Those two requests call for very different retrieval paths:

| Retrieval Method | Best Fit |
| --- | --- |
| Direct read | Known IDs, static configs, current task state |
| Structured query | Explicit entities, time ranges, statuses, filter conditions |
| Keyword search | Names, domain terminology, exact phrases |
| Vector search | Semantically related text phrased differently |
| Graph / relation lookup | Relationships between people, objects, or events |
| Hybrid search | Combining structured filters with semantic matching |
| Live tool query | Current inventory, account balances, order status |

For large collections of domain documents, keyword, vector, or hybrid search feeding into the model is the classic RAG (Retrieval-Augmented Generation) pattern.

For well-structured business data, querying the database or API directly is usually more accurate and easier to control.

Pick the retrieval technique after understanding the shape of the data—not the other way around.

### 3.2 Relevance Is More Than Semantic Similarity

Suppose a user tells a companion assistant:

"I got into another fight with Alex."

Pure vector similarity search might pull back lots of past messages about arguments, frustration, or interpersonal tension.

What the model actually needs, though, is who Alex is, what the user's current relationship with Alex is, past conflicts between them, and how the last one ended.

Some of the most crucial facts may have very low semantic similarity to the user's message.

For example, the user might have mentioned weeks ago that Alex is their co-founder.

That sentence says nothing about arguments or emotions—yet it completely changes how the assistant interprets what just happened.

With the person-profile and event-linked memory structure above, the system can identify the person being discussed first, pull their profile and linked events, and then filter for what matters to the current topic.

Semantic similarity is just one signal.

True relevance also depends on the business entity, task goal, validity, and timing. An outdated relationship fact is still misleading even if it scores high on similarity; a more recent message isn't automatically more important than an older foundational one.

**The goal of retrieval isn't finding the text most similar to the user's message—it is finding the information that helps the model understand the problem and make a sound judgment.**

### 3.3 When Should Information Be Retrieved?

Timing is another easy detail to overlook.

Some information needs to be in place *before* the model starts reasoning—current task state, the entity in focus, and core business rules. Without them, the model may not even know what step to take next.

Other information only becomes relevant *after* an initial pass.

For example, our procurement Agent checks inventory first, spots several low-stock products, and only then realizes it needs sales trends and incoming-shipment data for those specific items.

That gives us two retrieval patterns:

**Proactive (program-driven) retrieval:** Code gathers essential baseline context up front based on user input, task state, and business scenario.

**On-demand (model-driven) retrieval:** During execution, the model identifies missing evidence and calls tools or retrieval functions to fetch it.

```mermaid
flowchart TD
    A["User request"] --> B["Code fetches baseline info"]
    B --> C["Build Context"]
    C --> D["LLM understands & decides"]
    D --> E{"More info needed?"}
    E -->|"Yes"| F["Query data or retrieve docs"]
    F --> G["Update task info"]
    G --> C
    E -->|"No"| H["Execute next step or respond"]
```

Fetching everything up front forces code to guess what the model might need, easily flooding the Context with noise.

Leaving everything for the model to fetch risks starving it of the baseline facts required to realize *what* it should look up.

In practice, decide per business scenario what code should inject proactively and what the model should pull on demand.

## 04. Dynamically Building Context

Retrieving information is only half the job—you shouldn't blindly concatenate every search result into the prompt.

What a model call needs depends on which stage the task is currently in.

### 4.1 Baseline Context vs. On-Demand Context

Suppose a general assistant supports inventory, finance, procurement, and customer management.

When a user simply asks for one product's stock level, there is no reason to load domain rules, reference docs, and detailed tool definitions for every other area.

At the same time, the model still needs a lightweight overview of what capabilities the system has, or it won't know how to handle new requests.

In practice, I like splitting Context into three layers based on *how and when* it is supplied:

| Context Layer | Typical Content |
| --- | --- |
| Baseline Context | Assistant role, shared rules, essential facts, high-level capability overview |
| Task Context | Current goal, task state, relevant dialogue, key execution results |
| On-Demand Context | Domain knowledge, business rules, targeted memory, specific tool definitions |

Baseline Context stays relatively stable. Task Context evolves as the job advances. On-demand Context loads based on the active business domain and current need.

This doesn't conflict with the seven-category breakdown earlier—that classified *what* information is; this classifies *when* it enters the model call.

A user preference, for instance, is Memory by category, yet if it affects every interaction it can live in Baseline Context; if it only matters in one narrow scenario, load it on demand.

### 4.2 Context Is Not Append-Only

Inside an Agent Loop, the most straightforward implementation keeps appending every model output and tool result onto the message history.

That preserves a complete trace and is easy to write.

As iterations pile up, though, Context bloats—and worse, information that mattered in an earlier phase may stop being useful in the current one.

Take a procurement task moving through inventory analysis, sales forecasting, budget review, and plan drafting.

During inventory analysis, the model may need raw stock tables across dozens of SKUs.

Once it moves into drafting the procurement plan, what it really needs are the resulting stock gaps, forecast outputs, budget limits, and supplier constraints. All of the raw inventory rows don't necessarily have to stay in the prompt—they remain stored in the system and can always be re-queried if needed.

So as a task progresses, Context should support not only adding information, but also **replacing and dropping** it.

```mermaid
flowchart TD
    A["Inventory analysis phase"] --> B["Stock data & analysis rules"]
    B --> C["Produce stock analysis"]
    C --> D["Update task state"]
    D --> E["Procurement plan phase"]
    E --> F["Stock gaps, budget limits, buying rules"]
    F --> G["Draft procurement plan"]
```

**Building Context is not endlessly accumulating an execution log—it is reorganizing information around the current state of the task.**

### 4.3 Task State Should Not Depend Solely on Chat History

In the second article, I separated action decisions from exit decisions.

The Runtime needs to know whether a task is complete, whether any goals remain unfinished, and whether it is waiting on user confirmation.

If all of that lives only inside prose chat history, the system has to ask the model to re-read past turns just to figure out where things stand—and once history gets truncated or summarized, key details can vanish.

For task information that can be expressed cleanly, I prefer maintaining it in structured program state:

- Current task goals.
- Completed and pending items.
- Business objects currently in focus.
- Key data already gathered.
- Actions awaiting user confirmation.
- Tool results and references to them.

That structured state can feed directly into the next round's Context without forcing the model to re-infer it from raw messages.

For open-ended discussion that resists structuring, keep raw turns or concise summaries.

Even then, the goal of summarization is stripping repetition and noise—not blindly shrinking text. Compressing a detailed inventory report down to *"some products need restocking"* while dropping which SKUs, how short they are, and when shipments arrive leaves the next decision step almost blind.

What can be summarized and what must stay verbatim always depends on the task.

### 4.4 Organizing Context by Business Domain

In the second article, I argued that good Multi-Agent design starts from sensible domain abstraction.

The same holds for Context Systems.

In an assistant spanning multiple professional domains, each domain carries its own knowledge, decision rules, tools, and operational data.

Stuffing all of it into one shared prompt makes maintenance harder with every new feature—and tweaking one domain's rules can unexpectedly shift behavior in another.

I prefer letting each business module supply its own specialized Context and tools.

The shared Runtime loads the relevant module(s) for the current task, then merges their contributions with shared instructions, task state, and relevant memory to assemble the final Context.

```mermaid
flowchart TD
    A["User request & current task"] --> B["Domain identification"]
    B --> C["Inventory module"]
    B --> D["Finance module"]
    B --> E["Procurement module"]
    C --> F["Context System"]
    D --> F
    E --> F
    G["Shared rules, task state, memory"] --> F
    F --> H["Current Context"]
    H --> I["LLM"]
```

This does not automatically require multiple separate Agents.

Even with a single LLM and one Agent Loop, dynamically loading domain modules gives the model different expertise and capabilities across different phases of a task.

When a request crosses domains, load the relevant modules together; when the task shifts phases, swap modules as needed.

First and foremost, that design solves how domain knowledge and capabilities are organized—reducing token usage is a welcome secondary effect.

## 05. The Essence of Context Engineering

Back to the buyer example from the start.

If we want that buyer to do great work, we have to understand *what* information he needs in each situation, *where* it comes from, and *which* details actually change his judgment.

If we don't understand how a good buyer builds a procurement plan, we will struggle to assemble truly effective Context for an LLM either.

In practice, designing a Context System comes down to a few grounded questions:

- What information does this business task actually require?
- How should that information be organized and stored?
- How should it be updated when reality changes?
- When should each piece be fetched?
- Across stages of the task, what stays in Context and what can be dropped?

Whether you need a knowledge base, a vector database, a memory system, or dynamic module loading comes *after* answering those questions—not before.

That echoes the conclusion from the previous article on runtime: technology offers options, and the business problem decides which ones are worth using.

This is where I see the value of a Forward Deployed Engineer (FDE) in Context Engineering: understanding what information and judgment criteria domain experts rely on, and turning that into Context an LLM can actually retrieve, read, and act on.

An LLM brings broad knowledge and strong comprehension—but it doesn't know how any specific company operates, it doesn't know any individual user's history, and it doesn't automatically know which details matter in a specialized job.

That is what the Context System bridges.

And once the model has the right information and knows what to do next, it still needs the ability to *act*.

How do we turn existing business functions, specialized algorithms, and external services into tools an LLM can understand and use reliably?

That is the subject of the next article—Tool Engineering for Agents.
