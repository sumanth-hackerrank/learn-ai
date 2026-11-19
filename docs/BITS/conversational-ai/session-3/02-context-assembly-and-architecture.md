---
id: bits-conv-s3-architecture
title: "Context assembly, memory strategies and reference architecture"
sidebar_label: "2 · Context assembly and architecture"
sidebar_position: 2
slug: /bits/conversational-ai/session-3/context-assembly-and-architecture
description: "The token budget, memory strategies, the layered reference architecture, one turn end to end, and workflow, router or agent, with three offline demos."
tags: [bits, conversational-ai, architecture, memory]
---

import Infographic from '@site/src/components/Infographic';

**In one line.** Every turn, the system packs a fixed token budget with the right pieces, chooses how much history to carry, and runs the turn through a layered architecture and an orchestration pattern chosen to be as simple as the task allows.

:::note Not covered yet in class
The course deck covers this part (slides 19 to 25 of the Session 3 deck), but the class had not reached it. These notes follow the deck in slide order. Nothing here is matched to a recording.
:::

:::tip Before you start
- You should know the difference between context, conversation state and memory: see [Conversation state and memory](/docs/bits/conversational-ai/session-3/conversation-state-and-memory), and what a context window is: see [Tokenization and context windows](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows).
- Reading time about 20 minutes, plus 5 minutes to run the three demos.
- After this chapter you can split a context window into a budget, compare buffer, window and summary memory by tokens sent per turn, name the layers of the reference architecture, walk one turn through its eight steps, and pick workflow, router or agent.
:::

## In brief

- **The context window is a budget.** Six kinds of content compete for it, and the output needs its share too.
- **Every token sent costs money and adds latency.** So decide what is mandatory, what is trimmed first and what is fetched on demand.
- **Three ways to carry history.** Send everything, send the last k turns, or send a running summary.
- **Seven layers plus three cross-cutting concerns** make up the reference architecture.
- **One turn has eight steps**, from receiving the message to saving the trace.
- **Start simple.** A workflow first, a router if requests vary, an agent only where the task is open-ended.
- **Everyday example.** Packing a suitcase with a weight limit: the passport is mandatory, the books are trimmed first, and you leave space for the souvenirs you bring back (the output).

## Words you will meet

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Token budget | How the context window is divided between the parts of the prompt | 30% retrieved knowledge, 30% recent turns |
| Conversation buffer | The whole history is sent in every prompt | Turn 12 sends all 12 turns |
| Windowed buffer | Only the last k turns are sent | k = 4 forgets turn 1 at turn 5 |
| Rolling summary | A second LLM keeps a short running summary of the history | 400 tokens however long the chat |
| Conversation manager | The layer that loads and saves state and assembles context each turn | Reads the session, builds the prompt |
| Orchestrator | The layer that decides the next step | Workflow, router or agent loop |
| Router | A step that picks the flow or the model for a request | "Billing question" goes to the billing path |
| Agent loop | The LLM chooses the next action repeatedly | Plan, call a tool, observe, repeat |

## Context assembly: the token budget

- **Six parts compete for the context window.** The slide gives an illustrative split.

| Part of the prompt | Share |
| --- | --- |
| System prompt and policies | 10% |
| Task state and summary | 10% |
| Retrieved knowledge | 30% |
| Recent turns | 30% |
| User message | 5% |
| Reserved for output | 15% |

- **The shares add up to 100%** (checked in the first demo below).
- **Every token sent costs money and adds latency.**
- **Decide three things in advance**: what is mandatory, what is trimmed first, and what is fetched on demand.
- **The split is illustrative.** Tune it on your own evaluation set.

**Course material: the budget as a flow.** Each turn the parts are collected, counted and trimmed until they fit.

```mermaid
flowchart LR
  A["System prompt<br/>+ policies (10%)"] --> P["Assembled prompt"]
  B["Task state<br/>+ summary (10%)"] --> P
  C["Retrieved<br/>knowledge (30%)"] --> P
  D["Recent turns (30%)"] --> P
  E["User message (5%)"] --> P
  P --> L["LLM"]
  R["Reserved for<br/>output (15%)"] -.->|"space kept free"| L
```

**Course material: what gets trimmed first.** The rule is to decide it before the prompt is built.

```mermaid
flowchart TB
  S["Collect all parts"] --> T{"Fits in window<br/>minus output reserve?"}
  T -->|yes| G["Send prompt"]
  T -->|no| M["Keep mandatory parts<br/>system prompt, user message"]
  M --> X["Trim optional parts first<br/>retrieved text, older turns"]
  X --> T
```

## Memory types and strategies

- **Three strategies** for carrying the conversation forward.

### 1. Conversation buffer

- **Whole history in every prompt**: nothing is lost, but the prompt grows to the token limit.
- **Shape of the call**: `chat_history` (all past turns) plus the new prompt go to the LLM, which returns the reply.

```mermaid
flowchart LR
  H["chat_history<br/>(all past turns)"] --> L["LLM"]
  N["new prompt"] --> L
  L --> R["reply"]
```

**Figure: conversation buffer.**

### 2. Windowed conversation buffer

- **Only the last k turns are sent.** A fact given in turn 1 is gone by turn 4.
- **Slide example with k = 2**: turn 1 is forgotten, turns 2 and 3 are kept in the prompt, and the new question is the current turn.

```mermaid
flowchart LR
  T1["Turn 1<br/>forgotten"] ~~~ T2["Turn 2<br/>kept"]
  T2 --> L["LLM"]
  T3["Turn 3<br/>kept"] --> L
  Q["New question<br/>current"] --> L
  L --> R["reply"]
  style T1 stroke-dasharray: 5 5
```

**Figure: window with k = 2.**

### 3. Conversation summary

- **A second LLM keeps a running summary**: few tokens, but two calls per turn and details may be lost.
- **Flow on the slide**: chat history plus new lines go to the summariser LLM, which produces the summary; the summary plus the new question go to the LLM, which replies.

```mermaid
flowchart LR
  A["Chat history<br/>+ new lines"] --> S["Summariser LLM"]
  S --> M["Summary"]
  M -.->|"kept for the next turn"| A
  M --> B["Summary<br/>+ new question"]
  B --> L["LLM"]
  L --> R["Reply"]
```

**Figure: rolling summary. Two model calls per turn.**

### Tokens sent per turn

- **Slide setup**: 150 tokens per turn, 12 turns. The chart plots history tokens in the prompt against the turn.
- **Full buffer**: no loss inside the window; cost and latency grow every turn.
- **Window of k turns** (the chart uses the last 4): bounded cost; forgets anything older than k turns.
- **Rolling summary**: bounded history; one extra LLM call per turn, and the summary may drop details.
- **Tip from the slide**: keep key facts as structured state so a summary cannot drop them.

<Infographic src="/img/bits-conv/s3-state-memory-tokens.png" alt="Line chart of history tokens in the prompt against turn 1 to 12 for full buffer, window of last 4 turns and rolling summary, with a pros and cons table" caption="Follow the red line (full buffer) up to about 1800 at turn 12, while the orange window line is flat after turn 4 and the blue summary line is flat after turn 2." />

- **Reading the figure**: the red full-buffer line reaches about 1800 tokens at turn 12 (12 times 150). The orange window line stops growing at 600 (4 times 150). The blue summary line levels off near 400. The 400 is read off the chart, so treat it as approximate.

| Memory type | Pros | Cons |
| --- | --- | --- |
| Conversation buffer | Simplest. No loss inside the context window. | More tokens and slower. Needs a large context. |
| Windowed buffer | Small prompts. No loss over the last k turns. | Only the last k turns. No compression. |
| Conversation summary | Whole history in few tokens. Long chats work. | Extra LLM call per turn. Depends on summary quality. |

**Course material: choosing a strategy.**

```mermaid
flowchart TB
  Q{"Does the chat stay short<br/>and the context window large?"}
  Q -->|yes| B["Conversation buffer"]
  Q -->|no| F{"Do old turns matter?"}
  F -->|"no, only recent ones"| W["Windowed buffer"]
  F -->|"yes, in short form"| S["Rolling summary<br/>+ key facts as structured state"]
```

:::note Added for this site
The decision diagram above is a restatement of the slide's pros and cons table as a flow. The slide itself gives no decision rule.
:::

## Reference architecture: layers

- **Seven layers, top to bottom**, then three cross-cutting concerns.

| Layer | What it does |
| --- | --- |
| Channels | Web, mobile app, WhatsApp, voice |
| API gateway | Authentication, rate limits, session ID, streaming |
| Conversation manager | Load and save state, assemble context each turn |
| Orchestrator | Workflow, router or agent loop decides the next step |
| LLM layer | Model router, prompts, structured outputs |
| Tools and retrieval | APIs, databases, RAG (the slide points to lectures 4 and 6 to 8) |
| State and memory stores | Session cache, database, vector store (lecture 5) |

- **Cross-cutting concerns** (they touch every layer):
  - Guardrails (lecture 12).
  - Observability and evaluation (lectures 11 and 13).
  - Security and governance (lectures 15 and 16).

```mermaid
flowchart TB
  CH["Channels<br/>web, mobile, WhatsApp, voice"] --> GW["API gateway<br/>auth, rate limits, session ID, streaming"]
  GW --> CM["Conversation manager<br/>load and save state, assemble context"]
  CM --> OR["Orchestrator<br/>workflow, router or agent loop"]
  OR --> LL["LLM layer<br/>model router, prompts, structured outputs"]
  OR --> TR["Tools and retrieval<br/>APIs, databases, RAG"]
  CM --> ST["State and memory stores<br/>session cache, database, vector store"]
  GR["Guardrails"] -.- OR
  OB["Observability<br/>and evaluation"] -.- OR
  SG["Security<br/>and governance"] -.- GW
```

**Figure: the reference architecture. Solid arrows show the main call path; dotted lines show cross-cutting concerns.**

- **Why layers**: each layer has one job, so you can swap a channel, a model or a store without rewriting the others.
- **State lives in the stores, not in the model**: the conversation manager loads it at the start of a turn and saves it at the end.

## Request lifecycle: one turn end to end

- **Eight steps** for every turn.

| Step | Name | What happens |
| --- | --- | --- |
| 1 | Receive and authenticate | Identify the user and the session |
| 2 | Load state | History, task progress, user profile |
| 3 | Assemble context | System prompt, state, retrieved text, recent turns |
| 4 | Plan or route | Answer directly, retrieve, call a tool, or hand off |
| 5 | Call the model | Stream tokens; enforce a timeout |
| 6 | Act and re-call | Run tools or retrieval, feed results back |
| 7 | Validate and respond | Schema and policy checks, then reply |
| 8 | Save and log | Update state, store trace, token and latency metrics |

```mermaid
flowchart TB
  S1["1 Receive and authenticate<br/>user and session"] --> S2["2 Load state<br/>history, task progress, profile"]
  S2 --> S3["3 Assemble context<br/>prompt, state, retrieved text, turns"]
  S3 --> S4{"4 Plan or route"}
  S4 -->|"answer directly"| S5["5 Call the model<br/>stream tokens, timeout"]
  S4 -->|"retrieve or call a tool"| S6["6 Act and re-call<br/>run tools, feed results back"]
  S4 -->|"hand off"| HO["Human agent"]
  S5 --> S7["7 Validate and respond<br/>schema and policy checks"]
  S6 --> S5
  S7 --> S8["8 Save and log<br/>state, trace, token and latency metrics"]
```

**Figure: the request lifecycle. Step 6 loops back to step 5 until the model has what it needs.**

**Course material: the same turn as a message exchange.**

```mermaid
sequenceDiagram
  participant U as User
  participant G as Gateway
  participant C as Conversation manager
  participant O as Orchestrator
  participant M as LLM
  participant T as Tools and retrieval
  U->>G: message
  G->>C: user and session ID
  C->>C: load state, assemble context
  C->>O: assembled context
  O->>M: call the model
  M-->>O: tokens or a tool request
  O->>T: run tool or retrieval
  T-->>O: result
  O->>M: re-call with result
  M-->>O: final text
  O->>C: validated reply
  C->>C: save state, log trace and metrics
  C-->>U: reply
```

## Orchestration: workflow, router or agent

| Pattern | How it works | Best for | Watch out |
| --- | --- | --- | --- |
| Workflow | Fixed steps; the LLM fills slots or drafts text | Regulated, form-like tasks | Rigid when requests vary |
| Router | An LLM or a small model picks the flow or the model | Many request types, one entry point | Misrouting; needs a fallback |
| Agent loop (deeper in lectures 9 and 10) | The LLM chooses the next action repeatedly | Open-ended, multi-step problems | Variable cost and latency; harder to test |

- **Rule**: start with the simplest pattern that meets the requirement; add autonomy only where the task varies.
- **Sources named on the slide**: Li (2025); Anthropic (2024); Yao et al. (2023); Alammar and Grootendorst (2024), Chapter 7.

```mermaid
flowchart LR
  subgraph W["Workflow"]
    W1["Step 1"] --> W2["Fill slots"] --> W3["Draft text"]
  end
  subgraph R["Router"]
    R0["Request"] --> R1{"Pick flow<br/>or model"}
    R1 -->|"type A"| RA["Flow A"]
    R1 -->|"type B"| RB["Flow B"]
    R1 -->|"unsure"| RF["Fallback"]
  end
  subgraph A["Agent loop"]
    A1["Plan"] --> A2["Act with a tool"] --> A3["Observe"] --> A1
  end
```

**Figure: three orchestration patterns. Fixed path, branching path, loop.**

**Course material: choosing the pattern.**

```mermaid
flowchart TB
  Q1{"Are the steps known<br/>and the same every time?"}
  Q1 -->|yes| W["Workflow"]
  Q1 -->|no| Q2{"Many request types,<br/>each with a known flow?"}
  Q2 -->|yes| R["Router, with a fallback"]
  Q2 -->|"no, open-ended"| A["Agent loop<br/>with limits on cost and steps"]
```

:::note Added for this site
This decision path restates the slide's "Best for" column and its rule (start with the simplest pattern). The slide gives no flow chart for it.
:::

## Common LLM workflow patterns

- **Six pattern names**, following Anthropic (2024) as the slide states.

| Pattern | What it means |
| --- | --- |
| Prompt chaining | Output of one call feeds the next |
| Routing | Classify the request, send it to a specialised path |
| Parallelization | Run independent calls at once, then merge |
| Orchestrator and workers | A lead LLM splits the task and delegates |
| Evaluator and optimizer | One call drafts, another critiques, loop |
| Agent loop | The LLM plans, acts with tools, observes, repeats |

- **Deeper treatment** in lectures 9 and 10.

**Prompt chaining.**

```mermaid
flowchart LR
  I["Input"] --> C1["LLM call 1"] --> C2["LLM call 2"] --> C3["LLM call 3"] --> O["Output"]
```

**Routing.**

```mermaid
flowchart LR
  I["Request"] --> K{"Classify"}
  K -->|"type A"| PA["Specialised path A"]
  K -->|"type B"| PB["Specialised path B"]
```

**Parallelization.**

```mermaid
flowchart LR
  I["Task"] --> A["Call A"]
  I --> B["Call B"]
  I --> C["Call C"]
  A --> M["Merge"]
  B --> M
  C --> M
```

**Orchestrator and workers.**

```mermaid
flowchart TB
  L["Lead LLM<br/>splits the task"] --> W1["Worker 1"]
  L --> W2["Worker 2"]
  L --> W3["Worker 3"]
  W1 --> S["Lead LLM<br/>combines results"]
  W2 --> S
  W3 --> S
```

**Evaluator and optimizer.**

```mermaid
flowchart LR
  D["Draft"] --> E["Critique"]
  E -->|"needs work"| D
  E -->|"good enough"| O["Output"]
```

**Agent loop.**

```mermaid
flowchart LR
  P["Plan"] --> A["Act with tools"] --> O["Observe"] --> P
  O -->|"done"| F["Final answer"]
```

## Code you can run

All three demos use only the standard library, are deterministic and need no model. They are offline stand-ins that reproduce the slide arithmetic. The 4,000-token window is a choice made for this page, not a slide figure.

### Demo 1: a token-budget packer

We split a 4,000-token window by the slide's shares, then trim over-long parts in a fixed order while keeping the mandatory parts whole.

```python
WINDOW = 4000

SHARES = [
    ("System prompt and policies", 10),
    ("Task state and summary", 10),
    ("Retrieved knowledge", 30),
    ("Recent turns", 30),
    ("User message", 5),
    ("Reserved for output", 15),
]

print("share check:", sum(p for _, p in SHARES), "percent")
budget = {name: WINDOW * pct // 100 for name, pct in SHARES}
for name, tokens in budget.items():
    print(f"{name:28s} {tokens:5d}")

wanted = {
    "System prompt and policies": 380,
    "Task state and summary": 520,
    "Retrieved knowledge": 1700,
    "Recent turns": 900,
    "User message": 60,
}
TRIM_ORDER = ["Retrieved knowledge", "Recent turns", "Task state and summary"]
MANDATORY = ["System prompt and policies", "User message"]

output_reserve = budget["Reserved for output"]
room = WINDOW - output_reserve
used = dict(wanted)
total = sum(used.values())
print("\nwanted input:", total, "room for input:", room)

for name in TRIM_ORDER:
    over = sum(used.values()) - room
    if over <= 0:
        break
    cut = min(over, used[name] - budget[name] if used[name] > budget[name] else 0)
    used[name] -= cut
    print(f"trim {name}: -{cut} tokens")

print("\nfinal")
for name, tokens in used.items():
    print(f"{name:28s} {tokens:5d}")
print("input total", sum(used.values()), "+ output reserve", output_reserve,
      "=", sum(used.values()) + output_reserve, "of", WINDOW)
for name in MANDATORY:
    assert used[name] == wanted[name]
```

**Reading the output**

- **The shares sum to 100 percent**, and on a 4,000-token window they become 400, 400, 1,200, 1,200, 200 and 600 tokens.
- **The prompt wanted 3,560 tokens** but only 3,400 fit once 600 are reserved for output. So the packer trims 160 tokens from retrieved knowledge, the first item in the trim order.
- **The final total is exactly 4,000**: 3,400 input plus 600 reserved. The system prompt (380) and user message (60) were not touched.
- **A wrong value** would be a total above 4,000 (the output would be cut off) or a mandatory part that shrank.

**Line by line**

- `budget = {name: WINDOW * pct // 100 ...}` turns each percentage into tokens with integer division.
- `TRIM_ORDER` is the "what is trimmed first" decision from the slide, written down as data.
- `cut = min(over, used[name] - budget[name] ...)` never trims a part below its own budget share, so one part cannot be wiped out to save another.

### Demo 2: tokens sent per turn for each memory strategy

We reproduce the slide's chart: 150 tokens per turn, a window of the last 4 turns and a summary that levels off near 400.

```python
TOKENS_PER_TURN = 150
WINDOW_K = 4
SUMMARY_CAP = 400
TURNS = 12

def full_buffer(t):
    return TOKENS_PER_TURN * t

def window(t):
    return TOKENS_PER_TURN * min(t, WINDOW_K)

def summary(t):
    return TOKENS_PER_TURN if t == 1 else SUMMARY_CAP

print("turn  full  window  summary")
for t in range(1, TURNS + 1):
    print(f"{t:4d}  {full_buffer(t):4d}  {window(t):6d}  {summary(t):7d}")

totals = {
    "full buffer": sum(full_buffer(t) for t in range(1, TURNS + 1)),
    "window": sum(window(t) for t in range(1, TURNS + 1)),
    "summary": sum(summary(t) for t in range(1, TURNS + 1)),
}
print("\ntotal history tokens over", TURNS, "turns")
for name, value in totals.items():
    print(f"{name:12s} {value:6d}")
llm_calls = {"full buffer": TURNS, "window": TURNS, "summary": 2 * TURNS}
print("model calls:", llm_calls)

turns = [f"turn {i}" for i in range(1, TURNS + 1)]
turns[0] = "turn 1: my name is Asha"
def visible(strategy, t):
    if strategy == "full buffer":
        return turns[:t]
    if strategy == "window k=2":
        return turns[max(0, t - 2):t]
    return None
for strategy in ["full buffer", "window k=2"]:
    seen = visible(strategy, 4)
    print(strategy, "at turn 4 remembers the name:", any("Asha" in x for x in seen))
```

**Reading the output**

- **Full buffer** grows by 150 every turn and reaches 1,800 at turn 12, as on the chart.
- **The window** matches the full buffer up to turn 4 and then stays at 600.
- **The summary** holds 400 from turn 2 (read from the chart, so approximate) and never grows.
- **Totals over 12 turns**: 11,700, 6,300 and 4,550 history tokens. The summary strategy sends the fewest history tokens but makes 24 model calls against 12.
- **The last two lines** show the cost of forgetting: with k = 2, the name given in turn 1 is gone at turn 4, while the full buffer still has it.

**Line by line**

- `SUMMARY_CAP = 400` is the plateau read from the chart, not a measured value.
- `visible(...)` returns the list of turns the model would see, so the forgetting test is a plain substring check.

### Demo 3: one turn through the eight steps, with a router

We run four messages through a stub that follows the request lifecycle and routes to a workflow, an agent, a direct reply or a fallback.

```python
STEPS = [
    "Receive and authenticate",
    "Load state",
    "Assemble context",
    "Plan or route",
    "Call the model",
    "Act and re-call",
    "Validate and respond",
    "Save and log",
]

def route(message):
    text = message.lower()
    if "balance" in text or "transfer" in text:
        return "workflow"
    if "compare" in text or "plan" in text:
        return "agent"
    if "hello" in text or "thanks" in text:
        return "direct"
    return "fallback"

def run_turn(message, session_id, store):
    trace = []
    trace.append((STEPS[0], f"session {session_id}"))
    state = store.setdefault(session_id, {"history": [], "turn": 0})
    trace.append((STEPS[1], f"{len(state['history'])} past messages"))
    context = state["history"][-4:] + [message]
    trace.append((STEPS[2], f"{len(context)} messages in prompt"))
    path = route(message)
    trace.append((STEPS[3], f"path = {path}"))
    reply = {"workflow": "Step 1 of 2: which account?",
             "agent": "Let me look that up and compare.",
             "direct": "Hello, how can I help?",
             "fallback": "I can help with accounts. Want a human agent?"}[path]
    trace.append((STEPS[4], "stub model, timeout 10 s"))
    calls = {"workflow": 0, "agent": 2, "direct": 0, "fallback": 0}[path]
    trace.append((STEPS[5], f"{calls} tool calls"))
    ok = len(reply) > 0 and len(reply) < 200
    trace.append((STEPS[6], "schema and policy ok" if ok else "blocked"))
    state["history"] += [message, reply]
    state["turn"] += 1
    trace.append((STEPS[7], f"turn {state['turn']} saved"))
    return reply, trace

store = {}
for msg in ["hello", "what is my balance", "compare two plans", "tell me a joke"]:
    reply, trace = run_turn(msg, "s-42", store)
    print(f"\nuser: {msg}\nbot:  {reply}")
    for i, (step, note) in enumerate(trace, 1):
        print(f"  {i}. {step:26s} {note}")
```

**Reading the output**

- **Each turn prints all eight steps** in the slide's order, so you can see where state is loaded and saved.
- **State grows by two messages per turn** (the user message and the reply): 0, 2, 4, 6 past messages.
- **Context is capped at the last 4 messages plus the new one**, so turn 4 shows 5 messages in the prompt, not 7.
- **The router picks four different paths**: direct, workflow, agent (2 tool calls) and fallback for the joke it cannot handle, which offers a human agent.

**Line by line**

- `route` is a keyword stub standing in for the slide's "LLM or small model picks the flow".
- `store.setdefault(session_id, ...)` is the session lookup in step 2. Without the session ID from step 1, every turn would start empty.

## Common mistakes

- **Giving every part an equal share.** It feels fair. Retrieved text and recent turns usually need most of the room, and the output needs a reserve; set shares on your own evaluation set.
- **Forgetting to reserve output tokens.** The prompt fits, then the reply is cut off. Subtract the output reserve before packing.
- **Sending the whole history forever.** It is the simplest and loses nothing, until cost and latency grow every turn. Use a window or a summary, and keep key facts as structured state.
- **Trusting a summary to keep every detail.** A summary compresses, so a name or number can drop out. Store key facts separately.
- **Reaching for an agent first.** Autonomy feels modern. It brings variable cost and latency and is harder to test. Start with a workflow and add a router or loop only where the task varies.

## Practice questions

<details>
<summary><strong>Q1 (Easy).</strong> On the slide's budget split, how many tokens of a 4,000-token window go to retrieved knowledge?</summary>

Retrieved knowledge is 30%, and 30% of 4,000 is 1,200 tokens. Recent turns also get 1,200, the output reserve 600.

</details>

<details>
<summary><strong>Q2 (Easy).</strong> Name the eight steps of one turn in order.</summary>

Receive and authenticate, load state, assemble context, plan or route, call the model, act and re-call, validate and respond, save and log.

</details>

<details>
<summary><strong>Q3 (Medium).</strong> With 150 tokens per turn, how many history tokens does a window of the last 4 turns send at turn 10, and a full buffer?</summary>

The window sends 4 times 150 = 600. The full buffer sends 10 times 150 = 1,500. The gap grows by 150 every turn after turn 4.

</details>

<details>
<summary><strong>Q4 (Medium).</strong> Why does a rolling summary cost two model calls per turn?</summary>

One call updates the summary from the chat history plus the new lines, and a second call answers the new question from the summary. The saving is in the prompt size, not in the number of calls.

</details>

<details>
<summary><strong>Q5 (Stretch).</strong> A bank assistant must always collect an account type, then an amount, then confirm. Which pattern fits, and what would make you move to a router?</summary>

A workflow: the steps are fixed, the task is form-like and regulated, and the LLM only fills slots or drafts text. Move to a router when many different request types arrive at one entry point, each with its own known flow. Add a fallback, because misrouting is the main risk.

</details>

## Go deeper

- **Course material for this part**: slides 19 to 25 of the Session 3 deck.
- **Sources the slides name**: Alammar and Grootendorst (2024), Chapters 3, 6 and 7; Anthropic (2024) for the workflow pattern names; Li (2025) and Yao et al. (2023) for orchestration. Not opened for these notes.

## Check yourself

- I can split a context window into the six budget parts and say what is trimmed first.
- I can compare buffer, window and summary memory by tokens sent per turn and by extra model calls.
- I can name the seven layers and the three cross-cutting concerns of the reference architecture.
- I can walk one turn through its eight steps and say where state is loaded and saved.
- I can choose between workflow, router and agent loop, and name six common workflow patterns.

## Where to go next

- **Next chapter**: [Choosing models](/docs/bits/conversational-ai/session-3/choosing-models), where the LLM layer's model choice is covered.
- **Related**: [Conversation state and memory](/docs/bits/conversational-ai/session-3/conversation-state-and-memory), which defines the state this chapter loads and saves every turn.
