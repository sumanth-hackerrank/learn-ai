---
id: bits-conv-s3-cheatsheet
title: "Session 3 cheatsheet: system architecture, models, cost and reliability"
sidebar_label: "Cheatsheet"
sidebar_position: 99
slug: /bits/conversational-ai/session-3/cheatsheet
description: "One-page revision sheet for session 3: conversation state and memory, token budget, reference architecture, model choice, KV cache, GPU memory, cost routing, break-even and reliability."
tags: [bits, cheatsheet]
---

**In one line.** The model is stateless, so the application keeps state and rebuilds a budgeted context every turn, runs it through layers, picks the cheapest model that is good enough, sizes GPUs from weights plus KV cache, and plans for failure.

## The session on one page

```mermaid
flowchart LR
    P["Demo to production<br/>forgets, slow, costly"] --> ST["State and memory<br/>history, task, profile, metadata"]
    ST --> CX["Context assembly<br/>token budget, buffer, window, summary"]
    CX --> AR["Architecture<br/>7 layers, 8-step turn"]
    AR --> OR["Orchestration<br/>workflow, router, agent"]
    OR --> MD["Choosing models<br/>MoE, SSM, SLM, cascade, quantization"]
    MD --> SV["Serving<br/>KV cache, GPU memory, latency"]
    SV --> CO["Cost<br/>caching, routing, break-even"]
    CO --> RL["Reliability<br/>retries, fallback, breaker, handoff"]
```

## Key terms

| Term | Meaning in one line | Remember with |
| --- | --- | --- |
| Context | Tokens sent to the model on this call | Rebuilt every turn |
| Conversation state | What the app keeps for the session | History plus slots |
| Memory | Preferences and facts recalled across sessions | "Window seat" from another chat |
| Augmented LLM | LLM plus memory plus tools | A chat product |
| Reference resolution | Working out what "From Chennai" points to | Needs the earlier turn in context |
| Slot | A field the task needs | destination, departure city, date |
| Session ID | Carried by every request so any server can load state | Servers stay stateless |
| Token budget | How the window is split between prompt parts | 30% retrieved, 30% turns, 15% output |
| Windowed buffer | Only the last k turns are sent | k = 2 forgets turn 1 at turn 4 |
| Rolling summary | A second LLM keeps a short summary | 2 calls per turn |
| Conversation manager | Loads and saves state, assembles context | Layer 3 of 7 |
| Router | Picks the flow or the model | Needs a fallback |
| Agent loop | LLM chooses the next action repeatedly | Plan, act, observe |
| MoE | Many experts, router picks top k per token | 671B total, 37B active |
| Expert collapse | Router keeps favouring a few experts | Fixed by a balance loss or bias |
| SSM | Fixed-size state instead of attending to all tokens | `O(n)` time, lossy recall |
| SLM | Small language model, 15B or fewer | Routing, edge, on-device |
| Cascade | Small model first, validator, large model on failure | 76% saving at 80% small |
| BF16, FP8, INT8, NF4 | Weight formats of 16, 8, 8 and 4 bits | 2, 1, 1 and 0.5 bytes |
| KV cache | Stored keys and values of earlier tokens | Naive `O(n²)`, cached `O(n)` |
| Activations | Short-lived forward-pass buffers | 10 to 20% of weights, at most |
| Prefill and decode | All input at once, then one token per step | Prompt length drives prefill |
| Time to first token | Network, queue and prefill together | What the user feels |
| P50 and P99 | Latency under which 50% and 99% of requests fall | Mean hides the tail |
| Prompt caching | Provider reuses the processed static prefix | Static first, query last |
| Break-even | Volume where self-hosting equals API cost | Course rule: 10B tokens a month |
| Circuit breaker | Stops calling a failing dependency | Closed, open, half-open |
| Idempotent action | Doing it twice equals doing it once | Retry never double-charges |

## Formulas and numbers to remember

**Attention.**

```text
Attention(Q, K, V) = softmax(Q Kᵀ / √d_k) · V
```

- In words: score every pair of tokens, shrink, softmax each row, mix the Values.
- Steps: score, scale, normalise, aggregate. Cost `O(n² · d)`.
- Example: 6 tokens give a 6 by 6 score matrix, each row sums to 1.

**MoE routing.**

```text
router_logits = W_router · x
weights = softmax(top_k_logits)
output = Σ (wᵢ × Expertᵢ(x))
```

- In words: score all experts, keep the best k, weight their outputs.
- Example: DeepSeek-V3 has 671B total, 37B active, so 1 − 37/671 is a 94.5% compute saving. Memory is still all 671B, about 671 GB in FP8 (slide: about 700 GB).

**State space model.**

```text
hₜ = A · h(t-1) + B · xₜ
yₜ = C · hₜ + D · xₜ
```

- In words: new state is the old state scaled plus the new input.
- Example: with A = 0.9 and B = 0.5, the state after the first token is 0.5, then 0.45, 0.405, 0.3645, 0.3281.

**Memory of weights.**

```text
memory = parameters × bytes per weight
```

- In words: 7B × 4 bytes = 28 GB in FP32; 7B × 0.5 bytes = 3.5 GB in 4-bit.

**KV cache.**

```text
M_KV = 2 × layers × heads × d_head × seq_len × batch × bytes
```

- In words: keys and values for every token of every sequence in the batch.
- Example: Llama 2 7B, 2K context, batch 1: 2 × 32 × 32 × 128 × 2048 × 1 × 2 = 1,073,741,824 bytes, about 1.07 GB (exactly 1 GiB).

**GPU memory.**

```text
M_total = M_weights + M_KV-cache + M_activation
```

- In words: weights are fixed, the other two move with the workload.
- Example: 7B BF16 is 14 GB + KV at 4K about 2 GB + activations about 1 to 2 GB, so about 17 to 18 GB.

**Cost.**

```text
cost = tokens × price per 1M / 1,000,000
cascade cost = share × price ratio + (1 − share) × 1
```

- In words: price each side, weight by traffic share.
- Example: 0.8 × (1/20) + 0.2 × 1 = 0.24 of all-large cost, a 76% saving.

**Break-even.**

```text
break-even tokens = fixed monthly cost / API price per token
```

- In words: GPU rent plus DevOps, divided by what the API charges.
- Example: one H100 month is \$2.90 × 730 = \$2,117. Four GPUs plus \$12,000 DevOps is \$20,468, and against \$2,000 per 1B tokens that is 10.2B tokens a month.

| Topic | Number |
| --- | --- |
| Three launch complaints | forgets; 12 s replies; bill 3 times forecast |
| Budget split | system 10%, state and summary 10%, retrieved 30%, recent turns 30%, user 5%, output 15% (sums to 100%) |
| 4,000-token window | 400, 400, 1,200, 1,200, 200, 600 tokens |
| Packer demo | wanted 3,560, room 3,400, trim 160 from retrieved knowledge |
| History tokens, 150 per turn, 12 turns | full 1,800 at turn 12 (totals 11,700); window k = 4 flat at 600 (6,300); summary about 400 (4,550) |
| Model calls per 12 turns | 12 for buffer and window, 24 for summary |
| Attention scores | 512: 262K; 2K: 4.2M; 8K: 67M; 128K: 16.4B |
| 96 layers at 128K | about 1.6 trillion scores; one FP16 matrix about 33 GB |
| Attention versus scan ratio | n / d_state: 32 times at 512, 2,048 times at 32,768 |
| Naive versus cached K,V work | n = 100: 5,050 against 100; n = 1000: 500,500 against 1,000 |
| FP32, BF16, FP8 or INT8, 4-bit | 7B: 28, 14, 7, 3.5 GB; 70B: 280, 140, 70, 35 GB |
| Quality kept | BF16 about 99.9%, FP8 about 99.5%, INT8 about 99%, NF4 about 98%, AWQ about 98.5% |
| FP16 versus BF16 | FP16 max ±65,504 (overflow risk); BF16 has FP32's range |
| KV cache, Llama 2 7B MHA | 2K, batch 1: about 1.07 GB; 128K, batch 8: about 550 GB (40.7 times the 13.5 GB weights) |
| GQA, 8 KV heads | 128K, batch 8: about 137 GB, 4 times smaller |
| KV cache against context | 1K 0.5, 2K 1.0, 4K 2.0, 8K 4.0 GiB: linear |
| 175B, BF16, 4,096 tokens, batch 4 | weights 350 + KV 77 + activations 39 = 466 GB |
| 175B GPU fit | 6 × 80 = 480 GB (97.1% full, 14 GB spare); 8 × 80 = 640 GB (72.8%) |
| 175B in FP8 | 175 + 77 + 39 = 291 GB; 4 × 80 = 320 GB, 29 GB spare |
| Voice latency budget | 300 + 150 + 600 + 200 + 100 = 1,350 ms; LLM first token 44.4% |
| Tail latency demo | mean 668 ms, P50 600 ms, P99 4,000 ms |
| Prompt caching, \$3 per 1M, 10K tokens, 100 requests | no cache \$3.00; write \$0.0375 (1.25 times); 99 reads \$0.297 (0.10 times); total \$0.3345, 88.9% saving |
| Cache rules | TTL 5 minutes (1 hour option); minimum prefix 1,024 tokens; reads about 90% off |
| Routing, 80,000 turns per day | large only \$780 per day, \$23,400 per month; small only \$78, \$2,340; 70% small \$288.60, \$8,658 |
| Per-turn price | large \$0.00975, small \$0.000975 (ten times less) |
| Small share sensitivity | 50%: \$12,870; 70%: \$8,658; 90%: \$4,446 per month; 70% saves 63.0% |
| SLM cascade saving | 50% small: 47.5%; 80%: 76.0%; 95%: 90.2%; 80% with 25% rejected: 56.0% (our illustration) |
| Output against input price | about 5 times (4 for DeepSeek and gpt-oss-120b) |
| Cached input discount | 90 to 95% (98% for DeepSeek V4.1-Flash) |
| Self-hosting | H100 about \$2.90 per hour; DevOps \$8K to 12K per month; self-host from about 10B tokens a month |
| Break-even demo | 1 GPU: 5.1 to 7.1B; 4 GPUs: 8.2 to 10.2B tokens a month (assumes 730 hours, input tokens only) |
| Bank case study | budget \$15,000 per month, first reply under 2 seconds |

:::note Correction
The cached-input discount is 95% for most price rows but 98% for DeepSeek V4.1-Flash, and output is 4 times input for DeepSeek and gpt-oss-120b. "About 5 times" and "90 to 95% less" hold for most rows, not all.
:::

## Chapter 1: conversation state and memory

### In brief and words you will meet

- Everyday example: "Find a flight to Delhi", then "From Chennai". The app sends the first message again with the second.
- Context = tokens on this call. State = kept for the session. Memory = long-term, recalled later.
- The model is replaceable; the state store is the product's memory.
- Terms: turn, multi-turn, reference resolution, slot, context, conversation state, short-term and long-term memory, augmented LLM (see Key terms).

### A live demo: personalisation and memory in a chat product

- Aim: show personalisation settings with memory off, then on.
- First chat, one turn: "Find a flight to Delhi". Assistant offers flights, asks "from Bengaluru? which date?", and says direct flights take about 2 hours 10 minutes. It assumed Bengaluru from memory.
- Second chat, new window: "I prefer window seats". Assistant says it will prioritise window seats.
- Back in chat 1: "From Chennai" alone is read as Chennai to Delhi. One query plus one response is a turn; linking turns is a multi-turn conversation with reference resolution.
- Third turn: "Book a ticket" gets "one-way or return?".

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

#### Which conversation pattern is this?

- "One-way or return?" is clarification (a required slot is missing). Also confirmation.
- The four patterns: clarification, confirmation, fallback, uncertainty-aware replies.

#### Memory disabled, then enabled

- Memory off: the window-seat preference given in another chat was ignored.
- Memory on: the assistant now prioritises direct flights and window seat, though the request did not say so. It came from memory.
- Models alone are stateless. Chat products are augmented LLMs: LLM plus memory plus function or tool calling.
- An LLM alone only holds what it learned in training; it has no memory of this conversation.
- The external memory sits outside the model. Kinds of memory and where stored (local or cloud) come in a later session.

```mermaid
flowchart LR
    LLM["LLM alone<br/>trained weights only"] --> AUG["Augmented LLM"]
    MEM["Memory"] --> AUG
    TOOLS["Function calling<br/>tool calling"] --> AUG
    AUG --> PROD["Chat product"]
```

#### Privacy and control

- Personalisation can be turned on or off; it is a privacy choice.
- With memory on, preferences are remembered. Short-term memory exists; long-term memory has three kinds (later session).
- Habit: check the preference settings of every model you use.

#### Single turn, multi turn, and the second chat

- First message = single turn. "From Chennai" makes it multi-turn (discourse or reference resolution).
- Preference from another window is captured once personalisation is on.
- It lasts as long as personalisation is on. You can view, manage and delete saved memories and uploaded files.

#### Memory does not change the model

- Nothing in the weights is updated when it "remembers" you.
- Providers say data is not used for training, but check each product's setting.
- Recall = a short note ("prefers window seats") stored outside the model and added to a later prompt.

### Opening of Session 3: system architecture for a real conversational AI

- Covers: layers of a production LLM system, context versus state, long-term memory, token budget, context window and optimising tokens, workflow router (next class).
- It is the baseline for Modules 2, 3 and 4.

#### Learning objectives

- Describe layers and trace a request.
- Distinguish context, state and memory; assemble context within a token budget.
- Choose workflow, router or agent loop.
- Evaluate models on quality, latency, reliability, cost with back-of-envelope numbers.
- Design and defend a reference architecture.

#### Where Session 3 fits in the course

| Module | Sessions |
| --- | --- |
| 1 (L1 to L3) | L1 agents and action loops; L2 LLMs, prompting, structured outputs; L3 system architecture (this session) |
| 2 (L4 to L8) | L4 tools and function calling; L5 memory; L6 embeddings and vector DBs; L7, L8 RAG and agentic RAG |
| 3 (L9 to L11) | L9 planning; L10 multi-agent; L11 evaluation, reliability, cost |
| 4 (L12 to L16) | L12 security and guardrails; L13 deployment and AgentOps; L14 MCP; L15, L16 ethics, governance |

#### Session outline: part A and part B

- Part A, building the system: demo to production; context, state, memory; state types, turn loop, token budget; layers and request lifecycle; workflow, router or agent.
- Part B, choosing and running models: large model or small model, MoE or SSM; optimisation techniques; attention, MoE, SSM, SLM, routing; precision, KV cache, GPU memory; latency, token cost, self-hosting; reliability, case study, takeaways.

### From demo to production

- A bank chatbot wins approval in the demo; three weeks after launch come complaints, none about wrong answers.

| User says | Cause | Fixed by |
| --- | --- | --- |
| "It forgets my account type" | No managed state; history overflows the window | State stores, history strategies, token budget |
| "Replies take 12 seconds" | Large model every turn, no streaming, no timeouts | Streaming, model tiering, timeouts |
| "Bill is 3 times the forecast" | Long histories resent, no routing or caching | Routing, prompt caching, history limits |

- Many more problems appear over time. Source: Vajjala et al. (2020), chapters 1 and 2.

### Context, conversation state and memory

#### Conversation state, in the flight chat

- State = kept by the app for the session: history, task, collected fields, identity. Survives between turns. Short-term memory.
- "Book a flight to Delhi": destination = Delhi, departure and date still empty.
- Slots needed: destination, departure city, date, time, number of tickets.

#### Memory: preferences and facts, recalled later

- The window-seat preference is personalisation, not part of the conversation. A new chat that says "book another flight" checks the memory: long-term memory, across sessions.
- Two, three or four turns of one chat are conversation state (short-term).

#### The three concepts

| | Context | State | Memory |
| --- | --- | --- | --- |
| Lifetime | Rebuilt every turn | Between turns | Across sessions |
| Limits | Window, cost, latency | Storage, expiry | Consent, privacy |

| Moment | Context | State | Memory |
| --- | --- | --- | --- |
| Turn 1 "flight to Delhi" | Instructions plus message | destination = Delhi, departure unknown | Window seat saved |
| Turn 2 "From Chennai, tomorrow" | Instructions, earlier turns, message | adds Chennai and tomorrow | Window seat if relevant |
| New chat "Book another flight" | Instructions, message, recalled memory | Empty fields | Window seat recalled |

### More from the course material

- Class stopped at the definitions; slides 10 to 18 continue the same idea.

#### Stateless model, stateful system

- Each call carries everything: instructions, state, retrieved text, recent turns.
- Without memory the model forgets a name given one turn earlier.
- Sources: Alammar and Grootendorst (2024) ch. 7; OpenAI (2025).

```mermaid
flowchart LR
    U["User message"] --> CM["Conversation manager"]
    CM -->|"load"| SS["State store<br/>cache + database"]
    SS --> CM
    CM --> LLM["LLM<br/>no memory between calls"]
    LLM --> CM
    CM -->|"save"| SS
    CM --> R["Reply"]
```

#### Why state lives outside the model

- LLM APIs and app servers are stateless; any server can take the next turn, so add servers freely.
- State goes in shared stores (cache, database, logs); every request carries a session ID.
- Benefits: resume after crash or device switch, audit decisions, scale horizontally.

#### Conversation state: what and where

| What | Purpose | Stored in | Lifetime |
| --- | --- | --- | --- |
| Dialogue history | Resolve references, stay consistent | Cache and database | Session |
| Task state | Progress toward goal (step, slots, pending confirmation) | Database or cache | Task |
| User profile | Personalise and enforce permissions (tier, language, consent) | Database | Long-lived |
| Runtime metadata | Debug, cost, audit (trace ID, versions, tokens, latency) | Logs and traces | Audit period |

#### The per-turn state loop

```mermaid
flowchart LR
    A["1 Receive<br/>message + session ID<br/>trace ID"] --> B["2 Load<br/>history, task, profile"]
    B --> C["3 Build prompt"]
    C --> D["4 Generate<br/>LLM and tools"]
    D --> E["5 Update<br/>append turn, slots, step"]
    E --> F["6 Log<br/>model, tokens, latency"]
```

- Worked turn 3: session `s-81f2`, trace `t-5c9a`; step `collect_exam`; prompt = system plus last 6 turns plus task JSON; LLM fills `exam = mid-sem`; step becomes `collect_reason`; log 1,240 input tokens, 58 output tokens, 820 ms.

#### Dialogue history

- Ordered transcript: user turns, assistant replies, tool calls and results. Stored as a message list with roles system, user, assistant, tool.
- Cache for the active session (fast, TTL e.g. 30 minutes idle); database for the durable transcript.
- History grows, so shrink it: sliding window (last k), summarise, retrieve relevant past turns.

#### Task state: tracking the user's goal

- Classic dialogue state tracking: intent, slots, current step. Explicit state makes flows reliable, resumable, testable.
- Example JSON: intent `register_makeup_exam`, step `confirm`, slots course, exam, reason, `pending_confirmation`, `expires_at`.

```mermaid
stateDiagram-v2
    [*] --> CollectSlots
    CollectSlots --> CollectSlots: slot missing, ask
    CollectSlots --> Confirm: all slots filled
    Confirm --> Execute: user says yes
    Confirm --> CollectSlots: user says no
    Execute --> Done: API called
    Done --> [*]
```

#### User profile: long-lived memory

- Stable facts across sessions for personalisation (language, level) and access control (tier). Load only the fields relevant to this turn.
- Privacy by design: consent first, minimise, erase on request, never in logs (mask personal data).
- Demo link: the chat memory switch is the `personalize` consent flag; "manage memories" is erase on request.
- Sources: Packer et al. (2023); Government of India (2023); European Union (2016).

#### Runtime metadata: observability

- Operational data per turn, not content: debug, cost and latency, reproduce answers, audits.
- OpenTelemetry GenAI conventions name the attributes (status: Development). Attributes: `trace_id`, `gen_ai.request.model`, `prompt_version`, `gen_ai.usage.input_tokens` (1240), `gen_ai.usage.output_tokens` (58), `latency_ms` (820).
- One trace per turn, one span per step. In the 820 ms waterfall, `llm.chat` is the longest span, with the `exam_calendar` tool call inside it.

#### Worked example: state after turn 3

| Record | Contents |
| --- | --- |
| History | 6 messages (3 user, 3 assistant); TTL renewed to 30 minutes; copied to database |
| Task state | intent register_makeup_exam; course AIMLCZG521, exam mid-sem; step collect_reason |
| Profile | en-IN; M.Tech WILP; consent.store_history true; unchanged |
| Metadata | trace t-5c9a; prompt v12; 1,240 in, 58 out; 820 ms; no personal data in logs |

- If the server restarts, any server reloads the four records and asks for the reason.

### Chapter 1 code demos

- Demo 1 (state loop): prints `messages in prompt: 7`, `history length: 6`, task step `collect_reason`, log 1,240 / 58 / 820. `history[-6:]` is the sliding window; state is updated after the call so a failed call changes nothing. The 1,240, 58 and 820 are given data, not measurements.
- Demo 2 (shared store): server-1 `Missing: departure_city, date`, server-2 `Missing: date`; `new chat, recalled seat: window` while task slots are `{}`; consent flag off stores nothing; erase empties preferences. `setdefault` creates a record on first use.

## Chapter 2: context assembly and architecture

### In brief and words you will meet

- Window is a budget; every token costs money and latency; decide mandatory, trimmed first, fetched on demand.
- Suitcase analogy: passport mandatory, books trimmed first, space left for the souvenirs (output).
- Terms: token budget, conversation buffer, windowed buffer, rolling summary, conversation manager, orchestrator, router, agent loop.

### Context assembly: the token budget

| Part | Share |
| --- | --- |
| System prompt and policies | 10% |
| Task state and summary | 10% |
| Retrieved knowledge | 30% |
| Recent turns | 30% |
| User message | 5% |
| Reserved for output | 15% |

- Sums to 100%. The split is illustrative: tune it on your own evaluation set.
- Trim rule: keep mandatory parts (system prompt, user message), trim optional parts (retrieved text, older turns) first until the prompt fits window minus output reserve.

```mermaid
flowchart TB
    S["Collect all parts"] --> T{"Fits in window<br/>minus output reserve?"}
    T -->|"yes"| G["Send prompt"]
    T -->|"no"| M["Keep mandatory parts"]
    M --> X["Trim optional parts first"]
    X --> T
```

### Memory types and strategies

#### 1. Conversation buffer

- Whole history every prompt. Nothing lost; prompt grows to the limit. Simplest, needs a large context.

#### 2. Windowed conversation buffer

- Last k turns only. A fact from turn 1 is gone by turn 4. Slide example k = 2: turn 1 forgotten, turns 2 and 3 kept.

#### 3. Conversation summary

- A second LLM keeps a running summary: few tokens, two calls per turn, details may be lost.

#### Tokens sent per turn

- Setup: 150 tokens per turn, 12 turns, window k = 4, summary near 400 (read off the chart, approximate).
- Full buffer 1,800 at turn 12; window flat at 600; summary flat from turn 2. Totals 11,700, 6,300, 4,550; calls 12, 12, 24.
- Tip: keep key facts as structured state so a summary cannot drop them.
- Name given in turn 1 is forgotten at turn 4 with k = 2, remembered by the full buffer.

```mermaid
flowchart TB
    Q{"Short chat and large window?"}
    Q -->|"yes"| B["Conversation buffer"]
    Q -->|"no"| F{"Do old turns matter?"}
    F -->|"only recent"| W["Windowed buffer"]
    F -->|"yes, in short form"| S["Rolling summary<br/>+ key facts as state"]
```

- Decision flow is our restatement of the slide's pros and cons (marked as added).

### Reference architecture: layers

| Layer | Job |
| --- | --- |
| Channels | Web, mobile, WhatsApp, voice |
| API gateway | Auth, rate limits, session ID, streaming |
| Conversation manager | Load and save state, assemble context |
| Orchestrator | Workflow, router or agent loop |
| LLM layer | Model router, prompts, structured outputs |
| Tools and retrieval | APIs, databases, RAG (lectures 4, 6 to 8) |
| State and memory stores | Session cache, database, vector store (lecture 5) |

- Cross-cutting: guardrails (L12), observability and evaluation (L11, L13), security and governance (L15, L16).
- Why layers: one job each, so swap a channel, model or store without rewriting others. State lives in stores, not the model.

```mermaid
flowchart TB
    CH["Channels"] --> GW["API gateway"]
    GW --> CM["Conversation manager"]
    CM --> OR["Orchestrator"]
    OR --> LL["LLM layer"]
    OR --> TR["Tools and retrieval"]
    CM --> ST["State and memory stores"]
    GR["Guardrails"] -.- OR
    OB["Observability, evaluation"] -.- OR
    SG["Security, governance"] -.- GW
```

### Request lifecycle: one turn end to end

| Step | Name | What happens |
| --- | --- | --- |
| 1 | Receive and authenticate | Identify user and session |
| 2 | Load state | History, task, profile |
| 3 | Assemble context | System prompt, state, retrieved text, recent turns |
| 4 | Plan or route | Answer, retrieve, call a tool, or hand off |
| 5 | Call the model | Stream tokens; timeout |
| 6 | Act and re-call | Run tools or retrieval, feed back (loops to 5) |
| 7 | Validate and respond | Schema and policy checks |
| 8 | Save and log | State, trace, token and latency metrics |

```mermaid
flowchart TB
    S1["1 Receive"] --> S2["2 Load state"]
    S2 --> S3["3 Assemble context"]
    S3 --> S4{"4 Plan or route"}
    S4 -->|"answer directly"| S5["5 Call the model"]
    S4 -->|"tool or retrieval"| S6["6 Act and re-call"]
    S4 -->|"hand off"| HO["Human agent"]
    S6 --> S5
    S5 --> S7["7 Validate and respond"]
    S7 --> S8["8 Save and log"]
```

- Message exchange: user, gateway, conversation manager (load, assemble), orchestrator, model, tools and back; the manager saves and logs, then replies.

### Orchestration: workflow, router or agent

- Workflow: fixed steps, LLM fills slots or drafts. Regulated, form-like. Rigid.
- Router: LLM or small model picks flow or model. Many request types. Misrouting, needs fallback.
- Agent loop: LLM chooses next action repeatedly. Open-ended. Variable cost and latency, hard to test (lectures 9, 10).
- Rule: simplest pattern that meets the requirement; add autonomy only where the task varies.
- Sources: Li (2025); Anthropic (2024); Yao et al. (2023); Alammar and Grootendorst (2024) ch. 7.
- Choice flow: steps known and same: workflow. Many types, each known flow: router with fallback. Open-ended: agent loop with limits (our restatement).

### Common LLM workflow patterns

| Pattern | Meaning |
| --- | --- |
| Prompt chaining | Output of one call feeds the next |
| Routing | Classify, send to a specialised path |
| Parallelization | Independent calls at once, then merge |
| Orchestrator and workers | Lead LLM splits and delegates |
| Evaluator and optimizer | Draft, critique, loop |
| Agent loop | Plan, act with tools, observe, repeat |

### Chapter 2 code demos

- Demo 1 packer: shares sum to 100; 4,000 window gives 400, 400, 1,200, 1,200, 200, 600; wanted 3,560, room 3,400, trim 160 from retrieved knowledge; final 3,400 + 600 = 4,000; system (380) and user (60) untouched. `cut = min(...)` never trims below a part's own share. The 4,000 window is our choice, not a slide figure.
- Demo 2 memory: totals 11,700 / 6,300 / 4,550; calls 12 / 12 / 24; `SUMMARY_CAP = 400` is read from the chart.
- Demo 3 eight steps: router picks direct, workflow, agent (2 tool calls), fallback (offers a human); history 0, 2, 4, 6 messages; context capped at last 4 plus new one, so 5 messages at turn 4. `route` is a keyword stub.

## Chapter 3: choosing models

### In brief and words you will meet

- Choose on your own evidence; five families; attention is expensive; MoE and SSM trade memory for compute; small models and cascades save money; fewer bits shrink the model (INT8 halves BF16, 4-bit halves again).
- Hospital analogy: nurse for a cold, specialist for a rare case.
- Terms: dense, MoE, router, active parameters, SSM, SLM, cascade, BF16 FP8 INT8 NF4, quantization.
- Model names, sizes, scores and prices are the deck's own (October 2026), not checked elsewhere.

### Part B: choosing and running models

- Three themes: landscape, architectures and routing; precision, KV cache and GPU memory; latency, cost, self-hosting, reliability. Chapter 3 covers theme 1 and number formats; chapter 4 the rest.

### Model selection criteria

- Task quality (own evaluation set), latency (time to first token, tokens per second), cost (per input and output token at your volume), context length (state, retrieval, output), privacy and residency, deployment (managed API or self-hosted open weights).
- A model that fails privacy is out whatever its benchmark. Source: Tunstall et al. (2022) ch. 8.

### The LLM landscape, October 2026

| Family | Context | MMLU-Pro | Price per 1M (in / out) | Best use |
| --- | --- | --- | --- | --- |
| Frontier APIs | about 1M | 89 to 92% (†) | \$2 to \$10 / \$10 to \$50 | Hard reasoning, agents, coding |
| Open MoE | 1M | 87 to 89% | from \$0.30 / \$1.20 | Cost-effective at scale |
| Open dense | 256K to 1M | 84 to 86% | about \$0.80 / \$4, or self-host | Self-hosting, fine-tuning |
| Small LMs (up to 15B) | 128K to 256K | 60 to 77% | about \$0.10 / \$0.50, or on-device | Routing, edge |
| Hybrid SSM or linear | up to 1M | 78 to 87% | mostly self-hosted | Long context, lower memory |

- Caveats: MMLU-Pro mostly vendor reported; plain MMLU saturated (top models above 85%); † previous-generation scores; list prices for October 2026, verify before use.
- Families trade quality for price: frontier highest and dearest, small lowest and cheapest.

### Attention mechanism fundamentals

- Q: what am I looking for; K: what do I contain; V: what information do I have.
- Four steps: score `Q Kᵀ` (n by n), scale by `√d_k` (stops softmax saturating), softmax per row, multiply by V. Sources: Vaswani et al. (2017); Tunstall et al. (2022) ch. 3.

### Mixture of experts

- The feed-forward block of each layer is replaced by a router plus experts; attention is unchanged. Concept from Shazeer et al. (2017).

#### Router mechanism: how sparse activation achieves efficiency

- Router: input token (d dims), linear layer d to number of experts, top-K (K = 2 in Mixtral).
- DeepSeek-V3 (December 2024): 671B total, 256 routed experts plus 1 shared per MoE layer, top 8 per token, 37B active (94.5% saving), all 671B in GPU memory (about 700 GB in FP8).

```mermaid
flowchart TB
    X["Input token<br/>d dimensions"] --> R["Router linear layer"]
    R --> K["Top-K"]
    K --> W["softmax over K scores"]
    W --> E1["Expert i"]
    W --> E2["Expert j"]
    E1 --> SUM["Weighted sum"]
    E2 --> SUM
```

#### Load balancing

- Expert collapse: router favours a few experts, the rest stay idle and under-trained.
- Classic fix: `L_aux = α × load_balance_loss` (penalty when loads are uneven). DeepSeek-V3 adjusts a per-expert bias plus a tiny balance loss, α = 0.0001.
- Cheap per token in compute, but memory is for all experts: 37B sets speed, 671B sets GPU count.

### Transformer's quadratic complexity problem

- Cost `O(n² · d)`. Scores per matrix: 512: 262K; 2K: 4.2M; 8K: 67M; 128K: 16.4B (impractical).
- 96 layers at 128K is about 1.6 trillion scores per head. Naive attention at 100K tokens or more is impractical.
- Ways out: FlashAttention cuts memory (compute stays `O(n²)`); sparse attention and SSMs cut compute. Sources: Dao et al. (2022); Dao (2023); Shah et al. (2024).
- Doubling length quadruples the matrix.

### State space models: linear complexity

- Attention: `O(n² · d)`, every token sees all, about 33 GB per head per layer at 128K (FP16), impractical beyond 128K. SSM (Mamba-2): `O(n · d)`, sequential state, constant memory `O(d_state)`, 1M+ tokens.
- `hₜ` hidden state (d_state = 16 in Mamba; 64 to 256 in Mamba-2); `xₜ` input; A, B, C, D learned; Mamba makes B, C, Δ input-dependent (selective SSM).
- Trade-off: lossy recall, so hybrids keep a few attention layers. Sources: Gu and Dao (2023); Dao and Gu (2024).

### Small language models

- 15B or fewer, for edge and routing (October 2026; developer reports and BenchLM 2026).

| Model | Params | MMLU-Pro | Notes |
| --- | --- | --- | --- |
| Gemma 4 | E2B / E4B / 12B | 60 / 69 / 77% | Multimodal; Apache 2.0; phones, laptops, Jetson |
| Qwen3.5 | 0.8B to 9B | 82.5% (9B) | Hybrid DeltaNet; 201 languages |
| Granite 4.2 | 3B / 8B | 68 / 74% | Dense, explicit reasoning; Apache 2.0 |
| Phi-4-mini | 3.8B | about 53% | Strong maths and code; MIT; NPUs, 4 GB GPUs |
| Ministral 3 | 3B / 8B / 14B | not reported | Base, instruct, reasoning; Apache 2.0 |

- Routing tip: SLM tier for FAQ, classification, slot-filling. 80% of traffic at 1/20 price: 0.8 × (1/20) + 0.2 × 1 = 0.24, so about 76% saving.

### Model tiering: cascade with fallback

- Router (small) then small model answers, validator checks schema and confidence; pass: reply; fail: large model. Fallback on error, timeout or rate limit: switch model or provider.
- Self-hosting: shrink with distillation, quantization, pruning, ONNX; benchmark before and after. Measure the router: cheap and mostly right. Sources: Chen et al. (2023); Ong et al. (2024).
- Our illustration (not a measurement): 25% rejection with the small call still paid drops the saving from 76% to 56%.

```mermaid
flowchart TB
    R["Request"] --> SM["Small model answers"]
    SM --> V{"Validator"}
    V -->|"pass"| U["Reply"]
    V -->|"invalid or low confidence"| LG["Large model"]
    SM -.->|"error, timeout, rate limit"| FB["Switch model or provider"]
    FB --> LG
    LG --> U
```

### Floating point formats

- Deck title: "Why BF16 won the LLM era". Split into sign, exponent (range), mantissa (precision).

| Format | Sign / exp / mantissa | Notes |
| --- | --- | --- |
| FP32 | 1 / 8 / 23 | Pre-training; ±3.4×10³⁸; 4 bytes; 70B = 280 GB |
| BF16 | 1 / 8 / 7 | FP32 range, no overflow; inference default on H100, A100; 2 bytes; 70B = 140 GB |
| FP16 | 1 / 5 / 10 | Max ±65,504, overflow risk; mixed-precision training with loss scaling |

- FP8 (Hopper and later): E4M3 (weights, activations; 4-bit exponent, 3-bit mantissa; max 448; more precision); E5M2 (gradients; max 57,344; more range). H100 FP8 tensor cores up to 2 times BF16 throughput.
- Sweet spot: BF16 inference default; FP8 on H100-class; NF4 for QLoRA or consumer GPUs. Sources: Micikevicius et al. (2022); NVIDIA (2023).

### Quantization: making models efficient

| Precision | Bits | 7B | 70B | Quality | Speed |
| --- | --- | --- | --- | --- | --- |
| FP32 | 32 | 28 GB | 280 GB | 100% | 1× |
| BF16 | 16 | 14 GB | 140 GB | about 99.9% | 1.5 to 2× |
| FP8 | 8 | 7 GB | 70 GB | about 99.5% | 2 to 3× |
| INT8 | 8 | 7 GB | 70 GB | about 99% | 1 to 1.5× |
| NF4 / GPTQ-4bit | 4 | 3.5 GB | 35 GB | about 98% | 3 to 6× |
| INT4 / AWQ | 4 | 3.5 GB | 35 GB | about 98.5% | 4 to 6× |

- INT8 halves BF16 and is 4 times smaller than FP32 for about 1% loss; 4-bit costs about 1 to 2%. Use FP8 on H100-class, keep BF16 when memory allows.
- Quality and speed columns are slide figures, not measured by the demo.

### Chapter 3 code demos

- Demo 1 routing: top-2 of 8 experts per token, weights sum to 1 (0.624 + 0.376 for token 0); every expert ran at least once but unevenly (expert 4 three times, expert 0 once); 37/671 is 5.514% active; +3 bias on expert 0 makes it chosen for all 6 tokens (collapse).
- Demo 2 attention: scores 262,144; 4,194,304; 67,108,864; 16,384,000,000; 96 layers is 1.57 trillion; 128K FP16 matrix 32.8 GB; ratio attention to scan is n / d_state (32 at 512, 2,048 at 32,768); 6 by 6 score matrix rows sum to 1; SSM state 0.5, 0.45, 0.405, 0.3645, 0.3281.
- Demo 3 sizes: INT8 against BF16 is 0.5, against FP32 0.25; cascade saving 47.5%, 76.0%, 90.2% at 50, 80, 95% small share; 56.0% with 25% rejection.

## Chapter 4: serving, cost and reliability

### In brief and words you will meet

- KV cache, GPU memory (weights fixed, KV grows), latency (network, queue, prefill, decode; user feels first token), cost (output about 5 times input, cache reads far less), API first then self-host, reliability planned.
- Restaurant analogy: KV cache is the waiter's notes, GPU memory the kitchen, latency the wait for the first dish, reliability what happens when the oven breaks.
- Terms: KV cache, prefill, decode, time to first token, P50 and P99, prompt caching, routing, break-even, circuit breaker, idempotent action.
- Prices and names are the deck's own (October to November 2026), not checked against vendor pages.

### Why a KV cache is needed

- Tokens are generated one at a time. Naive: each step recomputes K and V of all earlier tokens, `O(n²)`. With cache: compute only the new K and V, `O(n)`.
- n tokens: naive does n(n+1)/2 computations (n = 100: 5,050 against 100).
- Only K and V cached: Q changes with each position; K and V are constant once computed. Sources: Pope et al. (2023); Alammar and Grootendorst (2024) ch. 3.

### KV cache: the hidden memory consumer

- Llama 2 7B (MHA): 32 layers, 32 heads, d_head 128, BF16; weights about 13.5 GB.

| Setting | KV heads | Context | Batch | KV cache |
| --- | --- | --- | --- | --- |
| MHA | 32 | 2K | 1 | about 1.07 GB |
| MHA | 32 | 128K | 8 | about 550 GB |
| GQA | 8 | 128K | 8 | about 137 GB |

- Forgetting the leading 2 halves everything. Sources: Touvron et al. (2023); Ainslie et al. (2023); Kwon et al. (2023).

### GPU memory estimation

- Weights fixed: 7B BF16 = 14 GB; 70B NF4 = 35 GB. KV dynamic: Llama 2 7B at 2K about 1 GB (exact 2.15 GB at 4K). Activations temporary, at most 10 to 20% of weights (1.4 to 2.8 GB for 7B).
- 7B BF16 example: 14 + about 2 + about 1 to 2 = 17 to 18 GB.

```mermaid
flowchart TB
    W["Weights<br/>fixed"] --> T["Total memory"]
    K["KV cache<br/>grows with sequence and batch"] --> T
    A["Activations<br/>10 to 20% of weights"] --> T
    T --> F{"Below GPU memory?"}
    F -->|"yes"| OK["Fits, keep headroom"]
    F -->|"no"| OPT["Quantise, shrink KV cache,<br/>or split across GPUs"]
```

### Hands-on: memory calculation for a 175B model

- Config: 175B, BF16, 4,096 tokens, batch 4, 96 layers, 96 heads, d_head 128, hidden 12,288.
- Weights 350 GB; KV 2 × 96 × 96 × 128 × 4096 × 4 × 2 about 77 GB; activations 4 × 4,096 × 12,288 × 96 × 2 about 39 GB (upper bound); total about 466 GB.
- BF16: 8 × 80 GB = 640 GB with tensor parallelism; 6 × 80 GB = 480 GB fits with almost no headroom (97.1% full). FP8: 291 GB on 4 × 80 GB = 320 GB.
- Not modelled: framework and fragmentation, so 97% is risky. Sources: Brown et al. (2020); Pope et al. (2023).

### Memory-efficient inference at scale (2026)

- FlashAttention-3: tiles attention in on-chip SRAM, 1.5 to 2 times faster than FA-2 on H100, linear memory, enables 8K+ contexts; FlashAttention-4 (2026) targets Blackwell.
- PagedAttention (vLLM): KV in blocks; waste falls from 60 to 80% to under 4%; 2 to 4 times throughput; works with continuous batching; used in vLLM, TGI, TRT-LLM.
- Offloading to CPU or NVMe: fits models beyond GPU memory, much slower (PCIe bound); FlexGen runs 175B on one 16 GB GPU; research and batch only.
- Tensor parallelism: split weight matrices, lower latency, all-reduce every layer, one node of 2 to 8 GPUs on NVLink. Pipeline parallelism: split layers, higher throughput via micro-batching, multi-node, bubbles.
- Recommendation: FlashAttention plus PagedAttention baseline; TP = 4 to 8 for 70B and larger. Sources: Shah et al. (2024); Kwon et al. (2023); Sheng et al. (2023); Shoeybi et al. (2019); Zadouri et al. (2026).

### Latency: anatomy of a streamed response

- Network and queue, prefill (all input in parallel), first token t1 (time to first token = network + queue + prefill), then decode one token per step with cached K and V.
- Four rules: trim context (longer prompt, longer prefill); report P50 and P99; stream tokens; parallelise independent calls.
- Voice budget: speech recognition 300 + retrieval 150 + LLM first token 600 + speech synthesis 200 + network 100 = 1,350 ms; LLM is 44.4%.
- Tail demo (made-up): 98 at 600 ms and 2 at 4,000 ms give mean 668, P50 600, P99 4,000.

### Token economics: understanding API costs

| Model | Input | Output | Cached | Context |
| --- | --- | --- | --- | --- |
| GPT-6.1 Sol | \$2.00 | \$10.00 | \$0.10 | 1.05M |
| GPT-6 Luna | \$0.10 | \$0.50 | \$0.01 | 1.05M |
| Claude Opus 5.5 | \$4.00 | \$20.00 | \$0.20 | 1M |
| Claude Sonnet 5.5 | \$2.00 | \$10.00 | \$0.10 | 1M |
| Claude Haiku 5.5 | \$0.10 | \$0.50 | \$0.01 | 1M |
| Gemini 4 Argon | \$2.00 (†) | \$10.00 (†) | \$0.10 | 1M |
| DeepSeek V4.1-Flash | \$0.30 | \$1.20 | \$0.006 | 1M |
| gpt-oss-120b | \$0.15 | \$0.60 | N/A | 128K |

- Per 1M tokens, list prices. Output about 5 times input; cache reads 90 to 95% less: cap output, cache prompts.
- Footnotes: GPT-6.x prices rise above 272K-token prompts; Haiku rate is for prompts up to 100K; DeepSeek shown at peak rate; (†) introductory until 30 November 2026, then \$4 in and \$20 out.
- Correction: DeepSeek cached discount is 98%; output is 4 times input for DeepSeek and gpt-oss-120b.

### Prompt caching: up to 90% off repeated input

- Cache static prompts (system prompt, few-shot examples, large documents). TTL 5 minutes default, 1 hour option (Anthropic). Minimum prefix 1,024 tokens. Discount about 90% (Anthropic, GPT-6), 95% (Gemini 4).
- Example at \$3 per 1M: 10K tokens × 100 requests = \$3.00 uncached; write \$0.0375 (1.25 times); 99 reads \$0.297; total \$0.33, 89% saving (exact 88.9%).
- Strategy: static content first, query last; any byte change before the breakpoint is a miss, so use fixed versioned templates and no timestamps up front.

### Cost worked example: routing at scale

- 80,000 turns per day; 2,000 input and 250 output tokens; large \$3 in and \$15 out; small \$0.30 in and \$1.50 out (illustrative).
- Large \$780 per day / \$23,400 per month; small \$78 / \$2,340; 70% small \$288.60 / \$8,658 (54.60 + 234.00). Month = day times 30.
- Not modelled: the small model may answer worse. Other levers: caching, output caps, history trimming. Detailed optimisation in L11. Sources: Ong et al. (2024); Chen et al. (2023).

### Self-hosting versus API: break-even analysis

| Factor | Managed API | Self-hosted (vLLM on H100 or B200) |
| --- | --- | --- |
| Upfront | \$0 | Rent \$0; buy \$35 to 40K (H100), \$30 to 50K (B200) |
| Monthly at 1B input tokens | about \$2,000; small tiers \$100 to 300 | about \$1K to 4.5K per H100-month plus DevOps |
| Maintenance | None | DevOps and on-call, often \$8K to 12K per month |
| Scalability | Instant within rate limits | Rent: hours to days; buy: 3 to 7 month lead |
| Privacy | Data sent to vendor | Full control |
| Latency | Variable | Predictable on dedicated GPUs |
| Break-even | Wins at most volumes | 10B tokens a month or more, residency, or custom model |

- GPU rental (October 2026, on demand): H100 about \$2.90 per hour, H200 about \$5.30, B200 about \$8.80.
- Our sketch (730 hours per month, input tokens only): one H100 month \$2,117; 1 GPU 5.1 to 7.1B tokens; 4 GPUs 8.2 to 10.2B; against small tiers 34 to 205B. At 4 GPUs with \$10K DevOps, \$18,468 against API \$20,000 at 10B: self-host cheaper; at 5B, API cheaper.

### Reliability: planning for failure

| Pattern | Meaning |
| --- | --- |
| Timeouts and retries | Bounded retries, backoff and jitter |
| Fallbacks | Second model or provider; cached or templated answer |
| Circuit breakers | Stop calling a failing dependency; recover gradually |
| Graceful degradation | Tool down: answer from knowledge base and say so |
| Safe repeats | Idempotent actions, no double charge |
| Human handoff | Escalate with full context when confidence is low |

- Breaker states (standard pattern from Nygard 2018, added): closed (calls go), open (skipped, fallback), half-open (trial calls). Sources: Nygard (2018); Kleppmann (2017).

```mermaid
flowchart TB
    Q["Request"] --> CALL["Call with timeout"]
    CALL --> OKQ{"Answer in time?"}
    OKQ -->|"yes"| CONF{"Confidence high enough?"}
    OKQ -->|"no"| RETRY{"Retries left?"}
    RETRY -->|"yes"| WAIT["Backoff and jitter, retry"]
    WAIT --> CALL
    RETRY -->|"no"| FB["Fallback model or cached answer"]
    FB --> DEG["Degrade gracefully and say so"]
    CONF -->|"yes"| DONE["Reply"]
    CONF -->|"no"| HO["Human handoff with context"]
    DEG --> DONE
```

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures pass a limit
    Open --> HalfOpen: after a wait
    HalfOpen --> Closed: trial call succeeds
    HalfOpen --> Open: trial call fails
```

### Case study: retail bank assistant

| Requirement | Design decision |
| --- | --- |
| Web, app, WhatsApp | Gateway with channel adapters |
| Account information | Authentication first, then tool calls (L4) |
| Policy questions | RAG over policy documents (L6 to L8) |
| Block a lost card | Fixed workflow with explicit confirmation |
| Disputes | Human handoff with conversation summary |
| Budget \$15,000 per month | Router: small model for most turns |
| First reply under 2 seconds | Streaming, timeouts, fallback model |

- A design synthesis of the session. Illustration: 70/30 at \$8,658 fits the budget; 50% small is \$12,870; large only \$23,400 does not.

### Key takeaways

- The LLM is one component; architecture decides reliability, speed, cost.
- Models are stateless: manage state, assemble context deliberately.
- Use the simplest orchestration pattern that works.
- Choose models by measured quality, latency, cost, privacy; route between tiers.
- Size GPUs from weights plus KV cache; quantise and cache prompts to cut cost.
- Plan for failure: timeouts, fallbacks, graceful degradation, human handoff.

### Chapter 4 code demos

- Demo 1 KV: counts 1, 3, 6, 55, 5050, 500500 naive; 1.07 GB = 1.0 GiB; 550 GB = 40.7 times weights; GQA 137 GB, 4.0 times smaller; 0.5, 1.0, 2.0, 4.0 GiB at 1K to 8K.
- Demo 2 memory: 466.0 GB exact; 6 GPUs 97.1% used, 14 GB spare; 8 GPUs 72.8%; FP8 291 GB, 29 GB spare; `math.ceil` for GPU count.
- Demo 3 cost: \$0.00975 per large turn, \$0.000975 per small turn; 63.0% saving at 70%; 50% \$12,870, 90% \$4,446.
- Demo 4: latency budget, P99, break-even (730 hours, 4-GPU setup and latency samples are our assumptions); four H100s serving 10B tokens a month was not checked.

## Compare and choose

**Context, state, memory**

| | Context | Conversation state | Memory |
| --- | --- | --- | --- |
| Lifetime | One call, rebuilt every turn | Between turns of a session | Across sessions |
| Type | Short-term | Short-term | Long-term |
| Limit | Window, cost, latency | Storage, expiry | Consent, privacy |

**Four kinds of state**

| What | Stored in | Lifetime |
| --- | --- | --- |
| Dialogue history | Cache and database | Session |
| Task state (intent, slots, step) | Database or cache | Task |
| User profile | Database | Long-lived |
| Runtime metadata (trace ID, tokens, latency) | Logs and traces | Audit period |

**History strategies**

| Strategy | Pro | Con |
| --- | --- | --- |
| Buffer (all turns) | Simplest, no loss | Grows to the limit |
| Window (last k) | Small, bounded | Forgets older turns |
| Summary | Few tokens, long chats | Extra call, details may drop |
| Retrieve | Only relevant turns | Needs embeddings |

**Orchestration**

| Pattern | Best for | Watch out |
| --- | --- | --- |
| Workflow | Regulated, form-like tasks | Rigid |
| Router | Many request types, one entry | Misrouting, needs fallback |
| Agent loop | Open-ended, multi-step | Variable cost, hard to test |

- Six workflow patterns: prompt chaining, routing, parallelization, orchestrator and workers, evaluator and optimizer, agent loop.

**Model families**

| Family | Best use |
| --- | --- |
| Frontier APIs | Hard reasoning, agents, coding |
| Open MoE | Cost-effective at scale |
| Open dense | Self-hosting, fine-tuning |
| Small LMs | Routing, edge, on-device |
| Hybrid SSM | Long context, lower memory |

**Transformer attention versus SSM**

| | Attention | SSM (Mamba-2) |
| --- | --- | --- |
| Complexity | `O(n² · d)` | `O(n · d)` |
| Memory per step | Grows with n | Constant `O(d_state)` |
| Recall | Every token visible | Lossy, so hybrids keep some attention |

**Which number format**

| Situation | Format |
| --- | --- |
| Pre-training | FP32 weights, mixed precision |
| H100 or B200 inference | FP8 |
| A100, memory allows | BF16 |
| A10G, V100 | INT8 |
| Consumer GPU, QLoRA, edge | NF4 or INT4 |

**Parallelism**

| Method | Splits | Notes |
| --- | --- | --- |
| Tensor parallelism | Weight matrices | Lower latency, one node on NVLink, TP 4 to 8 for 70B and larger |
| Pipeline parallelism | Layers | Higher throughput, multi-node, bubbles |

**API versus self-host**

| Choose | When |
| --- | --- |
| Managed API | Default, low or uneven volume |
| Self-host | Data must stay in, steady volume of 10B tokens a month or more, custom model |

## Traps and common mistakes

- Treating chat history as memory → history is session state; store lasting facts in a profile or memory store.
- Believing the model learned your preference → weights do not change; a note is stored outside and added to the prompt.
- Keeping state in the app server → use shared stores and a session ID.
- Inferring task progress from history → keep explicit intent, slots and step.
- Equal shares for every prompt part → retrieved text and recent turns need most; tune on your evaluation set.
- Forgetting the output reserve → subtract it first, or the reply is cut off.
- Trusting a summary for every detail → keep key facts as structured state.
- Reaching for an agent first → start with a workflow, add a router or loop only where tasks vary.
- Choosing by public benchmark alone → MMLU-Pro is mostly vendor reported; test on your own set.
- Judging MoE by active parameters → memory needs all 671B; speed follows the 37B.
- Assuming a long context is free → attention cost grows with n squared.
- Quoting the 76% saving blindly → it assumes 80% small share and ignores router and validator cost.
- Quantizing without re-benchmarking → a 1 to 2% average loss can hide a larger drop on your task.
- Sizing a GPU from weights alone → add KV cache and activations, keep headroom (97% full is risky).
- Trusting average latency → report P50 and P99 and time to first token.
- Putting a timestamp at the top of the prompt → any early change is a cache miss; static first, query last.
- Self-hosting for a lower per-token price → DevOps and idle GPUs dominate at low volume.
- Retrying actions blindly → make actions idempotent, bound retries, back off.

## Likely questions

<details>
<summary><strong>Q1.</strong> Define context, conversation state and memory with one example each.</summary>

Context is the tokens sent on this call. State is what the app keeps for the session, such as destination = Delhi. Memory lasts across sessions, such as a window-seat preference.

</details>

<details>
<summary><strong>Q2.</strong> Why can any one of three servers handle the next turn?</summary>

Servers hold no state. History, task state, profile and metadata sit in shared stores, and each request carries a session ID.

</details>

<details>
<summary><strong>Q3.</strong> Name the six steps of the per-turn state loop.</summary>

Receive, load, build prompt, generate, update, log.

</details>

<details>
<summary><strong>Q4.</strong> On a 4,000-token window, how many tokens go to retrieved knowledge and to the output reserve?</summary>

30% is 1,200 tokens for retrieved knowledge. 15% is 600 tokens reserved for output.

</details>

<details>
<summary><strong>Q5.</strong> At 150 tokens per turn, what does a window of 4 turns send at turn 10, against a full buffer?</summary>

Window: 4 × 150 = 600. Full buffer: 10 × 150 = 1,500.

</details>

<details>
<summary><strong>Q6.</strong> A MoE has 671B parameters and 37B active. Which sets memory and which sets speed?</summary>

Total (671B) sets memory, about 671 GB in FP8. Active (37B) sets compute per token, a 94.5% saving.

</details>

<details>
<summary><strong>Q7.</strong> How much does the attention score matrix grow from 8K to 128K tokens?</summary>

The slide lengths are 8,192 and 128,000, a ratio of 15.6, so the matrix grows about 244 times (16.4B over 67M).

</details>

<details>
<summary><strong>Q8.</strong> Why are only K and V cached, not Q?</summary>

Q belongs to the position being generated and changes every step. K and V describe earlier tokens and never change, so they are computed once.

</details>

<details>
<summary><strong>Q9.</strong> Compute the KV cache of Llama 2 7B at 2K context, batch 1.</summary>

2 × 32 × 32 × 128 × 2048 × 1 × 2 = 1,073,741,824 bytes, about 1.07 GB. At 128K and batch 8 it is about 550 GB, and GQA with 8 KV heads cuts that to about 137 GB.

</details>

<details>
<summary><strong>Q10.</strong> How much memory does a 175B model need in BF16 and in FP8?</summary>

BF16: 350 + 77 + 39 = 466 GB, so 8 × 80 GB (or 6 with almost no headroom). FP8: 175 + 77 + 39 = 291 GB, so 4 × 80 GB.

</details>

<details>
<summary><strong>Q11.</strong> Cache reads are 90% cheaper, so why is the example saving 89%?</summary>

The first request is a write at 1.25 times the price (\$0.0375 instead of \$0.03). Total \$0.3345 against \$3.00 is 88.9%.

</details>

<details>
<summary><strong>Q12.</strong> What does 80,000 turns a day cost with 70% on the small model?</summary>

\$288.60 per day, \$8,658 per month, against \$23,400 for large only. With 90% small it falls to \$4,446.

</details>

<details>
<summary><strong>Q13.</strong> When should you self-host instead of using an API?</summary>

For data residency, a steady volume of about 10B tokens a month or more, or a custom model. Otherwise start with an API.

</details>

<details>
<summary><strong>Q14.</strong> Why is P99 reported next to P50?</summary>

A few slow requests vanish in the mean. With 98 at 600 ms and 2 at 4,000 ms the mean is 668 ms and P50 is 600 ms, but P99 is 4,000 ms.

</details>

## Code patterns

**KV cache size**

```python
def kv_bytes(layers, kv_heads, d_head, seq_len, batch, bytes_per):
    return 2 * layers * kv_heads * d_head * seq_len * batch * bytes_per

llama2 = dict(layers=32, kv_heads=32, d_head=128, bytes_per=2)
small = kv_bytes(seq_len=2048, batch=1, **llama2)
print("Llama 2 7B, 2K context, batch 1:", f"{small:,}", "bytes =", round(small / 1e9, 2), "GB =", small / 2**30, "GiB")
```

**Weights in each format, and the cascade saving**

```python
def gigabytes(params_billion, bits):
    return params_billion * 1e9 * (bits / 8) / 1e9

def blended_cost(small_share, small_price_ratio):
    return small_share * small_price_ratio + (1 - small_share) * 1.0

cost = blended_cost(0.8, 1 / 20)
print(f"cascade cost vs all-large: {cost:.2f}, saving {1 - cost:.0%}")
```

**Prompt caching and per-turn price**

```python
def cache_cost(tokens, requests, price_per_m, write_mult=1.25, read_mult=0.10):
    no_cache = tokens * requests * price_per_m / 1e6
    first = tokens * price_per_m * write_mult / 1e6
    rest = tokens * price_per_m * read_mult / 1e6 * (requests - 1)
    return no_cache, first, rest, first + rest

def per_turn(in_tokens, out_tokens, price_in, price_out):
    return in_tokens * price_in / 1e6 + out_tokens * price_out / 1e6
```

## Read more

- [Conversation state and memory](/docs/bits/conversational-ai/session-3/conversation-state-and-memory): context against state against memory, the four state kinds and the six-step loop.
- [Context assembly and architecture](/docs/bits/conversational-ai/session-3/context-assembly-and-architecture): token budget, memory strategies, seven layers, eight-step turn, workflow, router or agent.
- [Choosing models](/docs/bits/conversational-ai/session-3/choosing-models): selection criteria, MoE, quadratic attention, SSMs, SLMs, cascades and number formats.
- [Serving, cost and reliability](/docs/bits/conversational-ai/session-3/serving-cost-and-reliability): KV cache, GPU memory, latency, caching, routing cost, break-even and reliability patterns.
