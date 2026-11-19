---
id: bits-conv-s3-state-memory
title: "Conversation state, context and memory"
sidebar_label: "1 · Conversation state and memory"
sidebar_position: 1
slug: /bits/conversational-ai/session-3/conversation-state-and-memory
description: "Why the model is stateless and the system is not: dialogue history, task state, user profile, runtime metadata, the per-turn state loop, and what ChatGPT-style memory does."
tags: [bits, conversational-ai]
---

import Infographic from '@site/src/components/Infographic';

**In one line.** The model forgets everything between calls, so the application keeps the conversation state (history, task slots, profile, metadata) in stores outside the model, rebuilds the context on every turn, and keeps long-term memory across sessions.

:::tip Before you start
- You should know that an LLM is stateless and has a finite context window: see [Tokenization and context windows](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows) and [Generation, training and limits](/docs/bits/conversational-ai/session-2/generation-training-and-limits).
- You should know the conversation design patterns (clarification, confirmation, fallback): see [Structured outputs and design](/docs/bits/conversational-ai/session-2/structured-outputs-and-design).
- Reading time about 30 minutes, plus 5 minutes to run the two demos.
- After this chapter you can tell context, conversation state and memory apart, name the four kinds of state and where each is stored, and trace one turn through the six-step state loop.
:::

## In brief

- **Everyday example**: you ask a travel assistant "Find a flight to Delhi", then just "From Chennai". It joins the two, because the application sent the first message again along with the second.
- **Context** is the set of tokens sent to the model on this call. It is rebuilt every turn.
- **Conversation state** is what the application keeps for the session: history, task progress, collected fields, identity.
- **Memory** is long-term: preferences and facts recalled in a later conversation.
- **The model is replaceable, the state store is the product's memory.**

## Words you will meet

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Turn | One user message and the reply to it | "Find a flight to Delhi" and the answer |
| Multi-turn conversation | Several turns where later ones lean on earlier ones | "From Chennai" after the Delhi question |
| Reference resolution | Working out what "it", "that exam" or a bare "from Chennai" points to | "From Chennai" means a flight from Chennai to Delhi |
| Slot | A field the task needs filled | destination, departure city, date, time, number of tickets |
| Context | Tokens sent to the model on this call | Instructions, earlier turns and the new message |
| Conversation state | What the application keeps for the session | History plus slots |
| Short-term memory | Lasts inside one conversation | The flight-booking chat |
| Long-term memory | Lasts across conversations | "I prefer window seats" |
| Augmented LLM | An LLM plus memory and tools | ChatGPT with memory and function calling |

## A live demo: personalisation and memory in a chat product

The class opens with a chat assistant, to show what memory feels like before the architecture explains it.

- **Aim**: show the personalisation settings of a chat assistant, with memory off and then on, before moving to the next session.
- **First chat, a single turn**: the user types "Find a flight to Delhi".
  - The assistant offers to find flights to Delhi and compare prices, timings and airlines.
  - It asks whether the user is flying from Bengaluru and on what date.
  - It already assumed Bengaluru because that place was already in its memory. It adds that direct flights from Bengaluru take about 2 hours 10 minutes.
- **Second chat, a new window**: the user types "I prefer window seats".
  - The assistant answers that it will prioritise window seats when helping with travel and seating reservations.
- **Back in the first chat, the second turn**: the user types only "From Chennai".
  - The first message with its answer is one turn: one query and one response.
  - The second message gives no detail, only the departure city, yet the assistant takes it as a flight from Chennai to Delhi.
  - This is a **multi-turn conversation** with **reference resolution**: the assistant referred to the previous turn.
- **Third turn**: "Book a ticket". The assistant asks whether it is a one-way or a return ticket.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Assistant
    U->>A: Find a flight to Delhi
    A-->>U: Flying from Bengaluru? Which date?
    U->>A: From Chennai
    A-->>U: Flights from Chennai to Delhi
    U->>A: Book a ticket
    A-->>U: One-way or return?
```

**Figure: three turns of one chat. Each later message is understood only because the earlier ones are sent with it.**

### Which conversation pattern is this?

- **The question**: the assistant is asking for more detail before booking. Which of the four patterns discussed earlier does that fit?
- **The answer from the room**: clarification, and confirmation (and a verification-style check). Yes: it asks one thing at a time, and it asks the user to confirm.
- **Course material**: the design patterns in the deck are clarification, confirmation, fallback and uncertainty-aware replies. "One-way or return?" is clarification, because a required slot is missing. See [Structured outputs and design](/docs/bits/conversational-ai/session-2/structured-outputs-and-design).

### Memory disabled, then enabled

- **Observation with memory disabled**: the window-seat preference was given in one chat window. In the flight chat the assistant did not take it into account and did not ask whether the user wanted a window seat.
  - Reason: in the personalisation settings, the memory option had been disabled.
- **Enable memory, then go back to the chat**: the user states "I prefer a window seat" again.
- **Then ask for a ticket**: "Book me a ticket from Chennai to ..." The assistant now says it will prioritise direct flights and the window-seat preference.
  - This preference was not in the request. It came from memory.
- **Models alone are stateless.** The class keeps repeating this point.
  - The chat products we use, ChatGPT or any similar model, are **augmented LLMs**: LLMs with memory added, with function calling or tool calling added to connect to the outside world, and so on.
  - An LLM alone is a trained model. It holds knowledge it learned by heart from its dataset. It has no memory of what happened in this conversation. It can answer only from what is in its parameters.

```mermaid
flowchart LR
    LLM["LLM alone<br/>trained weights only"] --> AUG["Augmented LLM"]
    MEM["Memory"] --> AUG
    TOOLS["Function calling<br/>tool calling"] --> AUG
    AUG --> PROD["Chat product"]
```

**Figure: the chat product is an LLM plus memory plus tools.**

**A reader would ask: if LLMs are stateless, where does this memory sit?**

- **Answer**: there is an external memory. The product keeps a memory outside the model.
- **Detail deferred**: the kinds of memory, which memory sits on the user's own machine and which comes from the cloud, are covered in a later session on memory.

### Privacy and control

- **Personalisation can be enabled or disabled.** It is a privacy matter: you may not want your data to go into ChatGPT or any proprietary model, and you always have that control.
- **With memory enabled**, the assistant remembers your preferences.
- **Exercise**: play with these settings. This is how conversational systems with memory are built, and the aim of the course is to learn how to build them.
- **Short-term and long-term memory**: there is short-term memory, and there is long-term memory with three different kinds. Where each kind is stored (a database, the cloud, local storage) will take a lot of time, so it comes later.
- **Habit to build**: whenever you use a model such as Gemini or Claude, observe how it takes your data. Go to the preference settings and understand them.

### Single turn, multi turn, and the second chat

- **Single turn versus multi turn**: the first message is a single turn. The "From Chennai" message makes it a multi-turn conversation, because the assistant took the previous conversation into account. This is discourse (reference) resolution.
- **Cross-chat preference**: the window-seat preference was given in a different chat window, not in this one. Once personalisation was enabled, it was captured and used here.

**A reader would ask: is the preference kept only for the session, or does it survive after the chat ends?**

- **Answer**: it stays for as long as personalisation is enabled.
- **You can clear it**: the settings page shows an overview of what the assistant has learned about you. You can manage the saved memories and delete them.
- **Uploaded files**: whatever you uploaded can be removed too.

### Memory does not change the model

- **The model does not remember.** Nothing is updated in the model's parameters when it "remembers" you.
- **A caution**: providers claim your data is not used for training, but data kept may later be taken for training. Check this in each product.
- **Where to look**: the setting appears under different names in all the proprietary models. Go through the general settings and see how memory is managed.

:::note Added for this site
The recall in the demo is a product feature, not learning. The assistant stores a short note ("prefers window seats") in a store outside the model and adds it to the prompt of a later chat. The weights do not change. The demo below builds this idea in miniature.
:::

## Opening of Session 3: system architecture for a real conversational AI

- **What Session 3 is about**: the system architecture for real-world conversational AI. The slides are on the course portal.
- **What it covers**:
  - the layers of a production LLM-based conversational system;
  - what a **context** is and what a **conversation state** is (the demo above showed the difference);
  - what **long-term memory** is, and how to assemble context within a token budget;
  - the context window, how tokens are distributed in it, and how to optimise them;
  - the workflow router, to be covered at the start of the next class.
- **Why it matters**: this is the baseline for later modules. Module 2 builds on it, and so do Modules 3 and 4. It is very fundamental.

### Learning objectives

**Course material: learning objectives of the session.**

- Describe the layers of a production LLM-based conversational system and trace one request through them.
- Distinguish context, conversation state and long-term memory, and assemble context within a token budget.
- Choose between a workflow, a router and an agent loop for a given use case.
- Evaluate model options on quality, latency, reliability and cost with back-of-envelope numbers.
- Design and defend a reference architecture for an enterprise scenario.

### Where Session 3 fits in the course

**Course material: the four modules.** Session 3 is the map: each box in today's architecture is opened up in a later session.

| Module | Sessions |
| --- | --- |
| Module 1 (L1 to L3) | L1 agents and action loops; L2 LLMs, prompting, structured outputs; **L3 system architecture (this session)** |
| Module 2 (L4 to L8) | L4 tools and function calling; L5 memory; L6 embeddings and vector databases; L7 and L8 RAG and agentic RAG |
| Module 3 (L9 to L11) | L9 planning; L10 multi-agent orchestration; L11 evaluation, reliability, cost |
| Module 4 (L12 to L16) | L12 security and guardrails; L13 deployment and AgentOps; L14 MCP; L15 and L16 ethics, governance |

### Session outline: part A and part B

- **Part A, building the system**:
  - from demo to production;
  - context, conversation state, and memory;
  - state types, the turn loop, and the token budget;
  - architecture layers and the request lifecycle;
  - orchestration: workflow, router, or agent.
- **Part B, choosing and running models**: how to choose a model. Many models exist, so this part gives high-level guidance:
  - whether to always go for a large language model, or for a small language model, a mixture of experts, or a state-space model;
  - the optimisation techniques that are available.
- **Course material, the remaining Part B items**: attention, mixture of experts, state-space models, small language models and routing; precision, KV cache and GPU memory; latency, token cost and self-hosting; reliability, a case study and takeaways.

```mermaid
flowchart LR
    S3["Session 3"] --> A["Part A<br/>Building the system"]
    S3 --> B["Part B<br/>Choosing and running models"]
    A --> A1["Demo to production"]
    A --> A2["Context, state, memory"]
    A --> A3["Layers and request lifecycle"]
    A --> A4["Workflow, router, agent"]
    B --> B1["Selection criteria,<br/>landscape"]
    B --> B2["Attention, MoE, SSM, SLM"]
    B --> B3["Precision, KV cache,<br/>GPU memory"]
    B --> B4["Latency, cost,<br/>reliability"]
```

**Figure: the two parts of Session 3.**

## From demo to production

- **Where the notebook ends**: most of the course is hands-on in a Jupyter notebook. That works fine, but a demo is not enough to build a system.
- **The story**: a bank builds a chatbot.
  - In the demo it answers every question very well, and the management approves it.
  - Three weeks after launch, complaints arrive. None of them says the answers are wrong.
- **Complaint 1: "It forgets."** It forgets my account type.
  - Cause: there is no managed state.
  - Also: the history overflows the context window.
  - The question this raises: how do you manage history?
- **Context window overflow**: in a long conversation with a very limited context window, some of the earlier turns would have been deleted. How can that be managed efficiently, and which optimisation techniques exist?
- **Complaint 2: latency.** With a large model with a large number of parameters, every query takes a long time to answer.
  - Cause: a large model on every turn, no streaming, no timeouts.
  - Result: the reply takes 12 seconds.
- **Complaint 3: cost.** Long histories are resent every turn, with no routing and no caching.
  - Result: the bill is three times the forecast.
- **Only three are listed**: a retail-bank assistant works well at demo level, but over time many problems come up beyond these three.
- **The questions to answer**:
  - How do you give a memory to a model that has no state?
  - A large model means a very large number of parameters, and token consumption is very high.
  - To tackle this, we need a clear separation of context, conversation state and memory.

**Course material: the three complaints, with causes.** The source is Vajjala et al. (2020), chapters 1 and 2, which describe the path from an NLP pipeline to deployment and monitoring.

| What the user says | Cause | Fixed by (later in this session) |
| --- | --- | --- |
| "It forgets my account type" | No managed state; history overflows the context window | State stores, history strategies, token budget |
| "Replies take 12 seconds" | Large model on every turn, no streaming, no timeouts | Streaming, model tiering, timeouts |
| "Bill is 3 times the forecast" | Long histories resent every turn, no routing or caching | Routing, prompt caching, history limits |

```mermaid
flowchart TB
    D["Demo<br/>one user, short chats"] --> L["Launch"]
    L --> C1["Forgets account type<br/>no managed state<br/>history overflow"]
    L --> C2["12 s replies<br/>large model every turn<br/>no streaming, no timeouts"]
    L --> C3["Bill 3 times forecast<br/>long histories resent<br/>no routing, no caching"]
```

**Figure: a good notebook demo does not make a good system.**

## Context, conversation state and memory

### Conversation state, in the flight chat

- **Conversation state**: what the application keeps for the session.
  - It holds the history, the task, the collected fields and the identity.
  - It survives between turns.
  - The memory type used is **short-term memory**.
- **Example from the demo**: the user asked "Book a flight to Delhi", with no departure place. Later the user gave Chennai.
  - On "Book a flight to Delhi" the model creates slots: the destination is Delhi.
  - A booking needs a departure city too, so the slot is incomplete.
  - The date slot is also incomplete, because no date was given.
- **The slots a booking needs**: destination, departure city, date, time, and the number of tickets. The model needs all of them before it can book.
  - These slots should be held in memory: destination Delhi, departure still to come, then date, time and so on.
  - It is a multi-turn conversation, so the assistant can also recall the earlier part.
- **Kept by the application for the session**: that is the whole definition of state.

### Memory: preferences and facts, recalled later

- **Memory**: preferences and facts, recalled later.
- **Example**: the window-seat preference was given in another chat. It is not part of the conversation. It is a personal preference, which is personalisation.
- **The question this raises**: how do you give the model a memory that holds your preferences?
- **How it works**: when the user later starts a new conversation and says "book another flight", the system checks the memory, and that memory is the **long-term memory**.
- **Long-term memory** works across sessions.
- **Two chats in the demo**: one chat was for booking the flight, the other was for the window seat. The preference crossed from one to the other. That is long-term memory.
- **Within one instance**: two, three or four turns of one conversation are the **conversation state**, stored in short-term memory.

### The three concepts

- **Context**: what goes to the model on this call.
- **Conversation state**: the status within a session.
- **Memory**: what lasts across sessions.

**Course material: context, conversation state and memory, side by side.**

| | Context | Conversation state | Memory |
| --- | --- | --- | --- |
| What | Tokens sent to the model on this call | Kept by the application for the session: history, task progress, collected fields, identity | Preferences and facts, recalled later |
| Lifetime | Ephemeral, rebuilt every turn | Survives between turns | Across sessions |
| Limits | Window, cost and latency | Storage and expiry | Consent and privacy |
| Type | Short-term (this call) | Short-term (this session) | Long-term (across sessions) |

**Course material: the flight-booking example, turn by turn.** Source: Jurafsky and Martin (2025); Packer et al. (2023).

| Moment | User says | Context sent | State | Memory |
| --- | --- | --- | --- | --- |
| Turn 1 | "I want to book a flight to Delhi." | System instructions and this message | destination = Delhi, departure_city = unknown | Saved preference: window seat |
| Turn 2 | "From Chennai, tomorrow." | Instructions, earlier turns and this message | destination = Delhi, departure_city = Chennai, date = tomorrow | Window-seat preference, if relevant |
| New conversation later | "Book another flight." | Instructions, this message and recalled memory | New booking, fields empty | Window-seat preference recalled from the earlier chat |

```mermaid
flowchart LR
    M["Memory<br/>long-term, across sessions"] -->|recall| C["Context<br/>this call only"]
    S["Conversation state<br/>this session"] -->|select| C
    C --> L["LLM call"]
    L --> R["Reply"]
    R -->|update| S
    S -.->|promote preferences| M
```

**Figure: memory and state feed the context on each call. The reply updates the state, and lasting preferences are promoted to memory.**

## More from the course material

:::note Where the class stopped
The class reached the definitions of context, conversation state and memory and then ran out of time; the remaining slides of this part (slides 10 to 18) were not covered yet. They continue the same idea, and the demos below use them.
:::

### Stateless model, stateful system

**Course material.**

- **Each call must carry everything the model needs**: instructions, state, retrieved text and recent turns.
- **Without memory**, the model forgets a name given one turn earlier.
- **The model is replaceable.** The state store is the product's memory.
- **Sources**: Alammar and Grootendorst (2024), chapter 7; OpenAI (2025).

```mermaid
flowchart LR
    U["User message"] --> CM["Conversation manager"]
    CM -->|load| SS["State store<br/>cache + database"]
    SS --> CM
    CM --> LLM["LLM<br/>no memory between calls"]
    LLM --> CM
    CM -->|save| SS
    CM --> R["Reply"]
```

**Figure: the conversation manager loads state, calls the stateless model, saves state and returns the reply.**

### Why state lives outside the model

**Course material.**

- **LLM APIs are stateless**: each call sees only the messages sent with it.
- **App servers are stateless too**: any server can handle the next turn, so we can add servers freely.
- **State goes in shared stores**: cache, database, logs.
- **Benefits**: resume after a crash or a device switch, audit every decision, scale horizontally.
- **Every request carries a session ID**, and state is loaded per turn.

```mermaid
flowchart LR
    U["User"] --> LB["Load balancer"]
    LB --> S1["Server 1<br/>stateless"]
    LB --> S2["Server 2<br/>stateless"]
    LB --> S3["Server 3<br/>stateless"]
    S1 --> API["LLM API"]
    S2 --> API
    S3 --> API
    S1 --> ST["Shared state stores<br/>cache, database, logs"]
    S2 --> ST
    S3 --> ST
```

**Figure: any server can take any turn, because the state is in the shared stores and the request carries a session ID.**

### Conversation state: what and where

**Course material.** Principle: keep state outside the model, so conversations can be resumed, audited and scaled across servers. Sources: Jurafsky and Martin (2025); OpenAI (2025); Wiggins (2017).

| What | Purpose | Examples | Stored in | Lifetime |
| --- | --- | --- | --- | --- |
| Dialogue history | Lets the model resolve references and stay consistent | User turns, assistant replies, tool results | Cache and database | Session |
| Task state | Tracks progress toward the user's goal | Current step, collected fields (slots), pending confirmation | Database or cache | Task |
| User profile | Personalises responses and enforces permissions | Tier, language, preferences, consent flags | Database | Long-lived |
| Runtime metadata | Supports debugging, cost control and audit | Trace ID, model and prompt version, token counts, latency | Logs and traces | Audit period |

### The per-turn state loop

**Course material.** Each turn runs the same six steps. Sources: OpenAI (2025); OpenTelemetry (2025).

```mermaid
flowchart LR
    A["1 Receive<br/>message + session ID<br/>create trace ID"] --> B["2 Load<br/>history, task state,<br/>profile"]
    B --> C["3 Build prompt<br/>system + profile<br/>+ recent history + task"]
    C --> D["4 Generate<br/>call LLM and tools"]
    D --> E["5 Update<br/>append turn,<br/>update slots and step"]
    E --> F["6 Log<br/>model version,<br/>tokens, latency"]
```

**Figure: the per-turn state loop.**

**Worked example, a course assistant at turn 3.**

1. **Receive**: the user says "Yes, the mid-sem one." Session `s-81f2`, trace `t-5c9a`.
2. **Load**: the history says the user wants a makeup exam. The task step is `collect_exam`. The profile language is English.
3. **Build prompt**: the system prompt, plus the last 6 turns, plus the task state as JSON.
4. **Generate**: the LLM fills `exam = mid-sem` and asks for a reason.
5. **Update**: `slots.exam = "mid-sem"` and `step = collect_reason`.
6. **Log**: model, 1,240 input tokens, 58 output tokens, 820 ms.

### Dialogue history

**Course material.**

- **What**: the ordered transcript. User turns, assistant replies, tool calls and results.
- **Why**: it resolves references ("that exam") and keeps answers consistent.
- **Where**: a cache for the active session (fast), a database for the durable transcript.
- **Cache entries expire** with a time to live (TTL), for example 30 minutes idle. The database copy supports resume and review.
- **Stored as a message list**:

```text
[ {"role": "system", "content": "You are a course assistant..."},
  {"role": "user", "content": "I missed the mid-sem."},
  {"role": "assistant", "content": "Want a makeup exam?"},
  {"role": "tool", "name": "exam_calendar",
    "content": "{\"makeup_date\": \"2026-11-14\"}"} ]
```

- **History grows every turn**, so keep what fits the context window. Details come in a later session.

| Strategy | What it does |
| --- | --- |
| Sliding window | Keep the last k turns |
| Summarise | Replace older turns with a running summary |
| Retrieve | Embed past turns and fetch only the relevant ones |

```mermaid
flowchart TB
    H["History grows<br/>every turn"] --> Q{"Fits the<br/>context window?"}
    Q -->|yes| K["Send as is"]
    Q -->|no| W["Sliding window<br/>keep last k turns"]
    Q -->|no| SU["Summarise<br/>older turns"]
    Q -->|no| RE["Retrieve<br/>relevant past turns"]
```

**Figure: three ways to shrink a history that no longer fits.**

### Task state: tracking the user's goal

**Course material.**

- **Classic dialogue state tracking**: intent, slots and the current step.
- **Explicit state**, not inferred from history, makes the flow reliable, resumable and testable.
- **Example task state** (JSON):

```text
{
  "intent": "register_makeup_exam",
  "step": "confirm",
  "slots": {"course": "AIMLCZG521", "exam": "mid-sem", "reason": "medical"},
  "pending_confirmation": true,
  "expires_at": "2026-10-21T18:00Z"
}
```

```mermaid
stateDiagram-v2
    [*] --> CollectSlots
    CollectSlots --> CollectSlots: slot missing, ask for field
    CollectSlots --> Confirm: all slots filled
    Confirm --> Execute: user says yes
    Confirm --> CollectSlots: user says no
    Execute --> Done: registration API called
    Done --> [*]
```

**Figure: the task steps. "Confirm" asks "Register for mid-sem makeup?" and "Execute" calls the registration API.**

### User profile: long-lived memory

**Course material.**

- **What**: stable facts and preferences that persist across sessions.
- **Why**: personalisation (language, level) and access control (tier, permissions).
- **Load selectively**: inject only the fields relevant to this turn.
- **Example profile record**:

```text
{ "user_id": "u-2291",
  "tier": "M.Tech WILP",
  "language": "en-IN",
  "preferences": {"answer_style": "concise"},
  "consent": {"store_history": true, "personalize": true, "analytics": false} }
```

| Privacy by design | What it means |
| --- | --- |
| Consent first | Store or use data only for purposes the user agreed to |
| Minimise | Keep only the fields the assistant needs |
| Erase on request | Support deletion of the profile and history |
| Never in logs | Mask personal data in traces |

- **Sources**: Packer et al. (2023); Government of India (2023); European Union (2016).
- **Link to the demo**: the memory switch in the chat product is the `personalize` consent flag, and "manage memories" is erase on request.

### Runtime metadata: observability

**Course material.**

- **What**: operational data about each turn, not conversation content.
- **Why**: debug failures, track cost and latency, reproduce answers, satisfy audits.
- **Standard**: the OpenTelemetry GenAI conventions name the attributes. They are still in Development status.

| Attribute | Example value |
| --- | --- |
| `trace_id` | `t-5c9a...` |
| `gen_ai.request.model` | `gpt-6.1-sol` |
| `prompt_version` | `course-assist v12` |
| `gen_ai.usage.input_tokens` | 1240 |
| `gen_ai.usage.output_tokens` | 58 |
| `latency_ms` | 820 |

- **One trace per turn, one span per step.**

<Infographic src="/img/bits-conv/s3-state-trace-spans.png" alt="Waterfall chart of one turn of 820 ms: load_state, retrieve_docs, llm.chat with tool exam_calendar inside it, and save_state plus log at the end" caption="Read left to right on the time axis from 0 to 820 ms: the llm.chat span is the longest, and the tool call runs inside it." />

- **Reading the figure**: the top bar is the whole turn (trace `t-5c9a`). Below it, `load_state` and `retrieve_docs` run first, `llm.chat` is the longest span with the `exam_calendar` tool call inside it, and `save_state` plus the log close the turn.

```mermaid
flowchart TB
    T["turn<br/>trace t-5c9a, 820 ms"] --> LS["load_state"]
    T --> RD["retrieve_docs"]
    T --> LC["llm.chat"]
    LC --> TL["tool: exam_calendar"]
    T --> SL["save_state + log"]
```

**Figure: the span tree of one turn.**

### Worked example: state after turn 3

**Course material.** The conversation so far:

- **U1**: "I missed my mid-sem." **A1**: "Would you like a makeup exam?"
- **U2**: "Yes, for AIMLCZG521." **A2**: "Which exam, mid-sem or comprehensive?"
- **U3**: "The mid-sem one."

| Record | Where | Contents after turn 3 |
| --- | --- | --- |
| Dialogue history | Cache and database | 6 messages (3 user, 3 assistant); cache TTL renewed to 30 minutes; copied to the database transcript |
| Task state | Database | intent register_makeup_exam; slots course = AIMLCZG521, exam = mid-sem; step collect_reason |
| User profile | Database | language en-IN; tier M.Tech WILP; consent.store_history true; unchanged this turn |
| Runtime metadata | Traces | trace t-5c9a; model and prompt v12; 1,240 in and 58 out tokens; 820 ms; no personal data in logs |

- **If the server restarts now**, any server can reload these four records and ask for the reason.

## Code you can run

:::warning Offline stand-ins
A real model and a real database need internet and accounts, so both demos use a scripted stand-in for the model and plain Python dictionaries for the stores. The 1,240 input tokens, 58 output tokens and 820 ms are the course material's own numbers, handed to the stand-in as data. They are not measurements. Both blocks ran with the Python 3.12 standard library only.
:::

### The per-turn state loop

We replay turn 3 of the makeup-exam example through the six steps, starting from the state after turn 2, so the printed state can be checked against the slide.

```python
import json

STORE = {
    "history": {"s-81f2": [
        {"role": "user", "content": "I missed my mid-sem."},
        {"role": "assistant", "content": "Would you like a makeup exam?"},
        {"role": "user", "content": "Yes, for AIMLCZG521."},
        {"role": "assistant", "content": "Which exam: mid-sem or comprehensive?"},
    ]},
    "task": {"s-81f2": {"intent": "register_makeup_exam", "step": "collect_exam",
                        "slots": {"course": "AIMLCZG521"}}},
    "profile": {"u-2291": {"tier": "M.Tech WILP", "language": "en-IN"}},
    "logs": [],
}

SYSTEM = "You are a course assistant."


def stub_llm(messages):
    reply = "Thanks. What is the reason for the makeup request?"
    return {"text": reply, "input_tokens": 1240, "output_tokens": 58, "latency_ms": 820}


def handle_turn(session_id, user_id, text, trace_id):
    history = STORE["history"][session_id]
    task = STORE["task"][session_id]
    profile = STORE["profile"][user_id]
    prompt = [{"role": "system", "content": SYSTEM + " Language: " + profile["language"]}]
    prompt += history[-6:]
    prompt.append({"role": "user", "content": text})
    prompt.append({"role": "system", "content": "Task state: " + json.dumps(task)})
    result = stub_llm(prompt)
    history.append({"role": "user", "content": text})
    history.append({"role": "assistant", "content": result["text"]})
    if task["step"] == "collect_exam" and "mid-sem" in text.lower():
        task["slots"]["exam"] = "mid-sem"
        task["step"] = "collect_reason"
    STORE["logs"].append({"trace_id": trace_id, "session": session_id,
                          "input_tokens": result["input_tokens"],
                          "output_tokens": result["output_tokens"],
                          "latency_ms": result["latency_ms"]})
    return result["text"], len(prompt)


reply, n_messages = handle_turn("s-81f2", "u-2291", "Yes, the mid-sem one.", "t-5c9a")
print("messages in prompt:", n_messages)
print("reply:", reply)
print("history length:", len(STORE["history"]["s-81f2"]))
print("task:", json.dumps(STORE["task"]["s-81f2"]))
print("log:", json.dumps(STORE["logs"][-1]))
```

**Reading the output.**

- **`messages in prompt: 7`**: one system message, the 4 earlier history messages, the new user message and the task-state message.
- **`history length: 6`**: 3 user and 3 assistant messages, as in the worked example.
- **`task`** shows `exam = mid-sem` and `step = collect_reason`, the update from step 5.
- **`log`** carries 1,240 in, 58 out and 820 ms. A missing log line would mean step 6 was skipped, and the cost for that turn could not be audited.

**Line by line.**

- **`history[-6:]`** is the sliding window: only the last 6 messages enter the prompt. Here the history has 4, so all are sent.
- **The task state is serialised with `json.dumps`** and sent as text, so the model sees explicit state instead of having to infer it from the history.
- **`stub_llm` ignores its input.** It stands in for the real call and returns the slide's numbers as given data.
- **The state is updated after the call**, not before, so a failed call leaves the stores unchanged.

### A state store shared by stateless servers

Now we show that three servers with no memory of their own can run one conversation, and that a preference given in another chat is recalled in a new one, and erased on request.

```python
import json

SHARED = {"history": {}, "task": {}, "profile": {}}


class Server:
    def __init__(self, name):
        self.name = name

    def turn(self, session_id, user_id, text):
        history = SHARED["history"].setdefault(session_id, [])
        task = SHARED["task"].setdefault(session_id, {"intent": None, "slots": {}})
        profile = SHARED["profile"].setdefault(
            user_id, {"preferences": {}, "consent": {"personalize": True}})
        history.append({"role": "user", "content": text})
        lowered = text.lower()
        if "to delhi" in lowered:
            task["intent"] = "book_flight"
            task["slots"]["destination"] = "Delhi"
        if "from chennai" in lowered:
            task["slots"]["departure_city"] = "Chennai"
        if "window seat" in lowered and profile["consent"]["personalize"]:
            profile["preferences"]["seat"] = "window"
        missing = [s for s in ("destination", "departure_city", "date")
                   if s not in task["slots"]]
        reply = "Missing: " + ", ".join(missing) if missing else "Ready to confirm"
        history.append({"role": "assistant", "content": reply})
        return self.name, reply


a, b, c = Server("server-1"), Server("server-2"), Server("server-3")
print(a.turn("chat-A", "u-1", "Find a flight to Delhi"))
print(b.turn("chat-A", "u-1", "From Chennai"))
print(c.turn("chat-B", "u-1", "I prefer a window seat"))
print("chat-A task:", json.dumps(SHARED["task"]["chat-A"]))
print("chat-A messages:", len(SHARED["history"]["chat-A"]))
print("chat-B messages:", len(SHARED["history"]["chat-B"]))
print("profile:", json.dumps(SHARED["profile"]["u-1"]))

SHARED["task"]["chat-C"] = {"intent": "book_flight", "slots": {}}
recalled = SHARED["profile"]["u-1"]["preferences"].get("seat")
print("new chat, recalled seat:", recalled)
print("new chat, task slots:", SHARED["task"]["chat-C"]["slots"])

SHARED["profile"]["u-1"]["consent"]["personalize"] = False
d = Server("server-4")
d.turn("chat-D", "u-1", "I prefer a window seat and aisle snacks")
SHARED["profile"]["u-1"]["preferences"].clear()
print("after erase:", json.dumps(SHARED["profile"]["u-1"]))
```

**Reading the output.**

- **Server-1 replies `Missing: departure_city, date`**, then server-2 takes the next turn of the same chat and replies `Missing: date`. It knew the destination only because the state was in the shared store.
- **Server-3 handles chat B** and stores `seat: window` in the profile. Chat A's task state holds only destination and departure city, because the seat preference is not a task slot.
- **`new chat, recalled seat: window`** while `new chat, task slots: {}`: the preference crosses sessions (long-term memory), the slots do not (short-term state).
- **After personalisation is switched off**, server-4 does not store anything new, and the erase leaves an empty preferences record with `personalize: false`. This is the consent flag and "erase on request" in miniature.

**Line by line.**

- **`setdefault`** creates a record on first use and returns the stored one afterwards, so a server needs no memory of its own.
- **The consent check `profile["consent"]["personalize"]`** guards the write. Without it, a user who switched memory off would still be profiled.
- **The reply is built from the slots that are missing**, which is the clarification pattern: ask only for what is absent.

## Common mistakes

- **Treating the chat history as the memory.** It feels right because the assistant "remembers" within a chat. But history is session state, rebuilt into the context each turn, and it vanishes with the session. Use a profile or memory store for what must last.
- **Believing the model learns your preference.** It feels right because the next chat knows you. The weights did not change: a note was stored outside the model and put in the prompt. Check the product's settings for how that data is kept and used.
- **Keeping state inside the app server.** It works with one server. With three servers, the next turn may land on a server that has no state. Put state in shared stores and carry a session ID.
- **Inferring task progress from the history each time.** It feels simpler. It makes flows hard to test and resume. Keep explicit task state with intent, slots and step.
- **Storing everything about the user.** More data feels more useful. Store only what the assistant needs, with consent, and mask personal data in logs.

## Practice questions

<details>
<summary><strong>Q1 (Easy).</strong> In a chat, you say "Find a flight to Delhi" and then "From Chennai", and the assistant books from Chennai. Which is this: single turn or multi turn, and what is it called when the assistant links the two?</summary>

It is a multi-turn conversation. Linking the second message to the first is reference resolution (also called discourse resolution). It works because the first turn is sent again inside the context of the second call.

</details>

<details>
<summary><strong>Q2 (Easy).</strong> Which of context, conversation state and memory lasts across sessions?</summary>

Memory. Context lasts for one call and is rebuilt every turn. Conversation state lasts for the session.

</details>

<details>
<summary><strong>Q3 (Medium).</strong> A user switches memory off, yet earlier preferences still appear in the profile store. Which privacy rules are broken or missing?</summary>

The consent flag must stop new storing and use, and the user must be able to erase what is stored. The demo shows both: the write is guarded by `consent.personalize`, and the erase empties the preferences record. A product must also say how stored data may be used (for example for training), and that is worth checking in the settings.

</details>

<details>
<summary><strong>Q4 (Medium).</strong> The three launch complaints are "it forgets my account type", "replies take 12 seconds" and "the bill is 3 times the forecast". Pair each with its cause.</summary>

Forgetting: no managed state and history overflowing the context window. 12 seconds: a large model on every turn with no streaming and no timeouts. Triple bill: long histories resent every turn with no routing and no caching.

</details>

<details>
<summary><strong>Q5 (Stretch).</strong> Why can any one of three servers handle the next turn, and what must every request carry for that to work?</summary>

The servers hold no state of their own. The state (history, task state, profile, metadata) lives in shared stores, and each request carries a session ID, so the server loads the state for that session at the start of the turn and saves it at the end. If one server crashes, another reloads the same records and continues.

</details>

<details>
<summary><strong>Q6 (Stretch).</strong> Turn 3 logs 1,240 input tokens and 58 output tokens. The history had only 6 messages. Name two things in the prompt, other than the history, that account for the input size.</summary>

The system prompt with the profile fields (language, tier), and the task state serialised as JSON. Retrieved documents and tool results can add more. The log also lets you see which of these grows when the bill rises.

</details>

## Check yourself

- I can explain, with the flight example, the difference between context, conversation state and memory.
- I can name the four kinds of conversation state, where each is stored and how long each lasts.
- I can trace one turn through receive, load, build prompt, generate, update and log.
- I can say why the state lives outside the model and what a request must carry.
- I can describe what a chat product's memory setting does and does not change.

## Where to go next

- **Next**: [Context assembly and architecture](/docs/bits/conversational-ai/session-3/context-assembly-and-architecture), on memory strategies, the token budget, the reference architecture and orchestration.
- **Related**: [Structured outputs and design](/docs/bits/conversational-ai/session-2/structured-outputs-and-design), for the clarification and confirmation patterns the booking demo used.
