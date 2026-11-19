---
id: bits-conv-s3-choosing-models
title: "Choosing models: families, attention variants, small models and quantization"
sidebar_label: "3 · Choosing models"
sidebar_position: 3
slug: /bits/conversational-ai/session-3/choosing-models
description: "Selection criteria, the model landscape, mixture of experts, quadratic attention, state space models, SLMs, tiering and number formats, with three offline demos."
tags: [bits, conversational-ai, model-selection, quantization]
---

import Infographic from '@site/src/components/Infographic';

**In one line.** Pick a model by measuring quality, latency, cost, context, privacy and deployment on your own task, then use cheaper architectures (mixture of experts, state space models, small models, cascades) and smaller number formats (BF16, FP8, INT8, 4-bit) to cut what it costs to run.

:::note Not covered yet in class
The course deck covers this part (Part B, slides 26 to 37), but the class had not reached it. These notes follow the deck in slide order. Nothing here is matched to a recording. Model names, sizes, scores and prices are the deck's own, as printed in October 2026; they are attributed to the course material and not checked elsewhere.
:::

:::tip Before you start
- You should know how a transformer works and what a context window is: see [Transformer architecture](/docs/bits/conversational-ai/session-2/transformer-architecture) and [Tokenization and context windows](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows).
- You should know why the application, not the model, holds state: see [Conversation state and memory](/docs/bits/conversational-ai/session-3/conversation-state-and-memory) and [Context assembly and architecture](/docs/bits/conversational-ai/session-3/context-assembly-and-architecture).
- Reading time about 25 minutes, plus 5 minutes to run the three demos.
- After this chapter you can list the criteria for choosing a model, explain why a mixture of experts is cheap to run but not to store, show why attention cost grows with the square of the length, size a model in each number format, and sketch a small-model-first cascade.
:::

## In brief

- **Choose on your own evidence.** Public benchmarks are a starting point; your evaluation set decides.
- **Five model families.** Frontier APIs, open mixture-of-experts, open dense transformers, small models, and hybrid state space models.
- **Attention is the expensive part.** Every token looks at every other token, so cost grows with the square of the length.
- **Sparse and linear designs trade memory for compute.** A mixture of experts runs few weights per token but keeps all of them in memory. A state space model keeps a fixed-size state but forgets some detail.
- **Small models and cascades save money.** Let a cheap model answer the easy traffic and escalate the rest.
- **Fewer bits per weight shrink the model.** INT8 halves BF16, and 4-bit halves it again, for a small quality loss.
- **Everyday example.** A hospital sends a cold to the nurse and a rare case to the specialist. The nurse is cheap and fast; the specialist is kept for the cases that need one. A cascade does the same for questions.

## Words you will meet

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Dense model | Every weight is used for every token | A 31B dense model runs all 31B per token |
| Mixture of experts (MoE) | Many expert sub-networks; a router picks a few per token | 256 routed experts, 8 picked |
| Router | A small layer that scores the experts for each token | `W_router · x` gives one score per expert |
| Active parameters | The weights that actually run for one token | 37B of 671B |
| State space model (SSM) | A model that carries a fixed-size state instead of attending to all tokens | Mamba-2 |
| SLM | Small language model, 15B parameters or fewer | Gemma 4 E2B to 12B |
| Cascade | A cheap model answers first; a larger one handles failures | Small model, validator, large model |
| BF16, FP8, INT8, NF4 | Number formats for weights, 16, 8, 8 and 4 bits | BF16 is 2 bytes per weight |
| Quantization | Storing weights in fewer bits | 70B in INT8 is 70 GB |

## Part B: choosing and running models

- **Part B** of the course material is titled "Choosing and Running Models".
- **Its three themes**:
  - Model landscape, architectures and routing.
  - Precision, KV cache and GPU memory.
  - Latency, cost, self-hosting and reliability.
- **This chapter** covers the first theme and the number formats of the second. The KV cache, GPU memory, latency, cost and reliability continue in [Serving, cost and reliability](/docs/bits/conversational-ai/session-3/serving-cost-and-reliability).

## Model selection criteria

- **Task quality**: measured on your own evaluation set, not only on public benchmarks.
- **Latency**: time to first token and tokens per second.
- **Cost**: price per input and output token at your volume.
- **Context length**: enough for state, retrieval and output.
- **Privacy and residency**: where the data goes, and the contractual and regulatory limits.
- **Deployment**: a managed API or a self-hosted open-weight model.
- **Source**: Tunstall et al. (2022), Chapter 8, which benchmarks quality, latency and memory.

**Course material: the six criteria as a decision flow**

```mermaid
flowchart TB
    T["Your task<br/>+ your evaluation set"] --> Q["Task quality<br/>on your own data"]
    Q --> L["Latency<br/>first token, tokens per second"]
    L --> C["Cost<br/>per input and output token"]
    C --> X["Context length<br/>state + retrieval + output"]
    X --> P["Privacy and residency<br/>data location, contracts"]
    P --> D{"Deployment"}
    D -->|"data may leave, least effort"| A["Managed API"]
    D -->|"data must stay, you tune it"| S["Self-hosted open-weight model"]
```

**Figure: every criterion is a filter. A model that fails the privacy test is out whatever its benchmark score.**

## The LLM landscape, October 2026

- **Reading the table**: five model families. Dense means all weights are active per token. MoE means only the routed experts run.
- **Attribution**: everything in this table is the course material's own, taken from its slide. The slide's sources are BenchLM (2026) and vendor pricing pages.

| Family | Key models (Oct 2026) | Context window | MMLU-Pro | Price per 1M tokens (in / out) | Best use case |
| --- | --- | --- | --- | --- | --- |
| Frontier APIs (architecture undisclosed) | GPT-6 Astra, GPT-6.1 Sol, Claude Opus 5.5, Gemini 4 Argon | about 1M | 89 to 92% (†) | \$2 to \$10 / \$10 to \$50 | Hard reasoning, agents, coding |
| Mixture-of-Experts (open) | DeepSeek V4-Pro, Kimi K3, Qwen3.8, GLM-5.3 | 1M | 87 to 89% | From \$0.30 / \$1.20 | Cost-effective at scale |
| Dense Transformer (open) | Gemma 4 31B, Qwen3.8-27B, Qwen3.5-27B | 256K to 1M | 84 to 86% | about \$0.80 / \$4, or self-host | Self-hosting, fine-tuning |
| Small LMs (up to 15B) | Gemma 4 E2B to 12B, Ministral 3, Phi-4 | 128K to 256K | 60 to 77% | about \$0.10 / \$0.50, or on-device | Routing, edge, on-device |
| Hybrid SSM / linear attention | Nemotron 3, Granite 4, Qwen3.5 (DeltaNet) | Up to 1M | 78 to 87% | Mostly self-hosted | Long context, lower memory |

- **Caveats printed with the table**:
  - MMLU-Pro is mostly vendor self-reported; plain MMLU is now saturated, with most top models scoring above 85%.
  - † marks previous-generation scores (Claude Opus 5 and Gemini 3.1 Pro); the newest models were not yet listed.
  - List prices are for October 2026: verify them before use.
- **How to read it**: the families trade quality for price. Frontier models score highest and cost most; small models score lowest and cost least. The middle families are where self-hosting and fine-tuning become possible.

**Course material: the five families by what you pay in**

```mermaid
flowchart LR
    F["Frontier APIs<br/>highest quality, highest price"] --> M["Open MoE<br/>cost-effective at scale"]
    M --> D["Open dense<br/>self-host and fine-tune"]
    D --> H["Hybrid SSM<br/>long context, less memory"]
    H --> S["Small LMs<br/>routing, edge, on-device"]
```

**Figure: the order follows the deck's table from the top row down. It is a reading aid, not a ranking of every model.**

## Attention mechanism fundamentals

- **Self-attention in transformers** uses three roles for every token:
  - **Query (Q)**: what am I looking for? It is compared against all Keys to produce attention scores.
  - **Key (K)**: what do I contain? It is matched against queries to score relevance.
  - **Value (V)**: what information do I have? It is aggregated by the attention weights into the output.
- **The scaled dot-product attention formula**: `Attention(Q, K, V) = softmax(Q Kᵀ / √d_k) · V`.
  - In words: score every pair of tokens, shrink the scores, turn each row into percentages, and use them to mix the Values.
- **Step 1, Score**: compute `Q Kᵀ`. The dot product gives raw attention scores in an `n × n` matrix.
- **Step 2, Scale**: divide by `√d_k`. This stops the softmax saturating when `d_k` is large.
- **Step 3, Normalise**: softmax over each row converts it to a probability distribution between 0 and 1.
- **Step 4, Aggregate**: multiply by V. The result is a weighted sum of Values, a context-aware output.
- **Sources**: Vaswani et al. (2017); Tunstall et al. (2022), Chapter 3.

**Course material: the four attention steps**

```mermaid
flowchart LR
    I["Q, K, V<br/>from the tokens"] --> S1["1 Score<br/>Q Kᵀ gives n by n"]
    S1 --> S2["2 Scale<br/>divide by √d_k"]
    S2 --> S3["3 Normalise<br/>softmax per row"]
    S3 --> S4["4 Aggregate<br/>multiply by V"]
    S4 --> O["Context-aware<br/>output"]
```

**Figure: the demo below runs exactly these four steps on 6 tokens and shows the score matrix is 6 by 6 with every row summing to 1.**

## Mixture of experts

**Course material: where the experts go**

<Infographic src="/img/bits-conv/s3-models-moe-figures.png" alt="Left: the transformer architecture figure with the two feed-forward blocks boxed and labelled 'MoE goes here'. Right: a standard decoder block next to a mixture-of-experts decoder block in which the single feed-forward network is replaced by a router and several experts." caption="Compare the two decoder blocks on the right: only the feed-forward part changes." />

- **Reading the figure**: in a mixture of experts, the feed-forward block of each transformer layer is replaced by a router and several expert networks. Attention is unchanged.
- **Figure credits**: left, Vaswani et al. (2017), Figure 1, annotated; right, A. Chawla, Daily Dose of Data Science. The concept is from Shazeer et al. (2017).

### Router mechanism: how sparse activation achieves efficiency

- **The routing decision**, in four lines:
  - `router_logits = W_router · x`
  - `top_k_experts = TopK(router_logits, k=2)`
  - `weights = softmax(top_k_logits)`
  - `output = Σ (wᵢ × Expertᵢ(x))`
  - In words: score every expert, keep the best k, turn their scores into weights that sum to 1, and add up their outputs using those weights.
- **The router network** has three parts:
  - The input token, a vector of d dimensions.
  - A router linear layer from d to the number of experts.
  - A top-K selection (K = 2 in Mixtral).
- **Example, DeepSeek-V3 (December 2024)**:
  - 671B parameters in total; 256 routed experts plus 1 shared expert per MoE layer.
  - The router picks the top 8 routed experts per token.
  - Active parameters per token: 37B, a 94.5% saving.
  - All 671B stay in GPU memory, about 700 GB in FP8.
- **Sources**: Shazeer et al. (2017); Jiang et al. (2024); DeepSeek-AI (2024).

**Course material: the per-token routing path**

```mermaid
flowchart TB
    X["Input token<br/>d dimensions"] --> R["Router linear layer<br/>d to num_experts"]
    R --> K["Select top-K<br/>K = 2 in Mixtral"]
    K --> W["softmax over the<br/>K chosen scores"]
    W --> E1["Expert i"]
    W --> E2["Expert j"]
    E1 --> SUM["Weighted sum<br/>w_i x Expert_i(x)"]
    E2 --> SUM
    SUM --> OUT["Layer output"]
```

**Figure: only the chosen experts compute. The others sit in memory and do nothing for this token.**

### Load balancing

- **The challenge, expert collapse**: the router keeps favouring a few experts; the rest stay idle and under-trained.
- **The classic solution, an auxiliary load-balance loss**: `L_aux = α × load_balance_loss`.
  - In words: add a penalty to training that grows when some experts get far more tokens than others.
- **DeepSeek-V3 instead** adjusts a per-expert bias, plus a tiny balance loss with α = 0.0001.

**Course material: the collapse loop**

```mermaid
flowchart LR
    A["Router favours<br/>a few experts"] --> B["Those experts<br/>train more"]
    B --> C["They get better,<br/>so the router<br/>picks them more"]
    C --> A
    C -.->|"remedy"| D["Balance loss<br/>or per-expert bias"]
    D --> E["Tokens spread<br/>across experts"]
```

**Figure: left alone, the loop feeds itself. The load-balance term breaks it.**

- **What this means for choosing a model**: a mixture of experts is cheap per token in compute, but its memory bill is for all the experts. The 37B active parameters set the speed; the 671B total set how many GPUs you need.

## Transformer's quadratic complexity problem

- **Why attention is expensive for long sequences**: its cost is `O(n² · d)`, where n is the sequence length and d is the model dimension.
- **Memory requirements**, one attention-score matrix:

| Sequence length | Attention scores |
| --- | --- |
| 512 tokens | 512² = 262K |
| 2K tokens | 2,048² = 4.2M |
| 8K tokens | 8,192² = 67M |
| 128K tokens | 128,000² = 16.4B (impractical) |

- **It grows quadratically**: every token attends to every other token. `Q Kᵀ` is `[n × d] · [d × n]`, giving an `[n × n]` matrix.
- **For L layers** the total is `L × n²` scores. With 96 layers at n = 128K that is 96 × 16.4B, about 1.6 trillion scores per head.
- **Conclusion**: naive attention on inputs of 100K tokens or more is impractical.
- **Ways out**: FlashAttention cuts memory while compute stays `O(n²)`; sparse attention and SSMs cut compute.
- **Sources**: Vaswani et al. (2017); Dao et al. (2022); Dao (2023); Shah et al. (2024).

**Course material: why a longer input costs so much more**

```mermaid
flowchart LR
    N["Sequence length n"] --> M["n by n<br/>score matrix"]
    M --> C["Compute and memory<br/>grow as n squared"]
    C --> F["FlashAttention<br/>less memory, same compute"]
    C --> SP["Sparse attention<br/>and SSMs<br/>less compute"]
```

**Figure: doubling the length quadruples the matrix. The two remedies attack different parts of the cost.**

## State space models: linear complexity

- **How SSMs address the quadratic problem**, side by side:

| | Transformer attention | State space model (Mamba-2) |
| --- | --- | --- |
| Complexity | `O(n² · d)` | `O(n · d)` |
| Token visibility | Every token sees all tokens | Sequential state propagation |
| Memory at 128K | About 33 GB per head per layer (FP16) | Constant per step, `O(d_state)` |
| Context scaling | Impractical beyond 128K tokens | 1M+ tokens efficiently |

- **The state space representation** (Mamba, S4, Mamba-2):
  - `hₜ = A · h(t-1) + B · xₜ`
  - `yₜ = C · hₜ + D · xₜ`
  - In words: the new state is the old state, scaled, plus the new input; the output reads the state.
- **The symbols**:
  - `hₜ` is the hidden state, a fixed-size summary of history (d_state = 16 in Mamba; 64 to 256 in Mamba-2).
  - `xₜ` is the current input token embedding, of model dimension d.
  - `A, B, C, D` are learned parameters. Mamba makes B, C and the step Δ depend on the input (a selective SSM).
- **Key insight**: a fixed-size state gives `O(n)` time and `O(1)` memory per step.
- **Trade-off**: recall is lossy, so hybrid models keep a few attention layers.
- **Sources**: Gu and Dao (2023); Dao and Gu (2024).

**Course material: the state carries history forward**

```mermaid
flowchart LR
    H0["State h(t-1)<br/>fixed size"] --> U["h(t) = A h(t-1) + B x(t)"]
    X["Token x(t)"] --> U
    U --> H1["State h(t)"]
    U --> Y["y(t) = C h(t) + D x(t)"]
    H1 -.->|"next step"| H0
```

**Figure: nothing here grows with n. A transformer would keep every earlier token instead.**

## Small language models

- **Efficient models** of 15B parameters or fewer, for edge devices and for routing requests (October 2026).
- **Attribution**: the table is the course material's, from developer reports and BenchLM (2026). MMLU-Pro is as reported by developers; n/r means not reported.

| Model | Params | Context | MMLU-Pro | Strengths | Deployment target |
| --- | --- | --- | --- | --- | --- |
| Gemma 4 (Google) | E2B / E4B / 12B | 128K / 256K | 60 / 69 / 77% | Multimodal (image, audio); Apache 2.0 | Phones (LiteRT), laptops, Jetson |
| Qwen3.5 (Alibaba) | 0.8B to 9B | 262K | 82.5% (9B) | Hybrid DeltaNet; text, image, video; 201 languages | Phones, laptops; Ollama, vLLM |
| Granite 4.2 (IBM) | 3B / 8B | 128K | 68 / 74% | Dense, explicit reasoning; Apache 2.0 | vLLM, watsonx, AWS, Ollama |
| Phi-4-mini (Microsoft) | 3.8B | 128K | about 53% | Strong maths and code for its size; MIT | Copilot+ PC NPUs, 4 GB GPUs |
| Ministral 3 (Mistral) | 3B / 8B / 14B | 256K | n/r | Base, instruct and reasoning variants; Apache 2.0 | Edge, local, NVIDIA NIM |

- **Routing tip**: let an SLM tier handle simple intents (FAQ, classification, slot-filling).
  - If it serves 80% of traffic at 1/20 of the price (the slide's example is Claude Haiku 5.5 against Sonnet 5.5), total spend drops by about 76%.
  - Worked out: 0.8 × (1/20) + 0.2 × 1 = 0.04 + 0.2 = 0.24 of the all-large cost, so 1 − 0.24 = 76%. The demo below reproduces this.
- **Sources**: Google (2026) Gemma 4; Alibaba (2026) Qwen3.5; IBM (2026) Granite 4.2; Microsoft (2025) Phi-4-mini; Mistral AI (2025) Ministral 3.

## Model tiering: cascade with fallback

- **The flow**: a request goes to a small router model. The small model answers. A validator checks schema and confidence. If it passes, reply to the user. If it is invalid or low confidence, send the request to the large model, then reply.
- **Fallback**: switch model or provider on errors, timeouts or rate limits.
- **Self-hosting**: shrink models (distillation, quantization, pruning, ONNX) and benchmark quality, latency and memory before and after.
- **Measure the router itself**: it must be cheap and mostly right.
- **Sources**: Chen et al. (2023); Ong et al. (2024); Tunstall et al. (2022), Chapter 8.

**Course material: the cascade**

```mermaid
flowchart TB
    R["Request"] --> RT["Router<br/>small model"]
    RT --> SM["Small model<br/>answers"]
    SM --> V{"Validator<br/>schema + confidence"}
    V -->|"pass"| U["Reply to user"]
    V -->|"invalid or low confidence"| LG["Large model"]
    LG --> U
    SM -.->|"error, timeout, rate limit"| FB["Fallback:<br/>switch model or provider"]
    FB --> LG
```

**Figure: the saving depends on how often the validator lets the small answer through. The demo below shows the 76% falling to 56% if one small answer in four is escalated and the small call is still paid for.**

:::note Added for this site
The course material gives the 76% figure for a router that sends 80% of traffic to the small tier. It does not say what happens when the validator rejects some small answers. The 56% figure in the demo is our own illustration of that case: we assumed a 25% rejection rate, and the small call is still charged before the large call is made. It is arithmetic on the deck's inputs, not a measurement.
:::

## Floating point formats

- **Understanding precision trade-offs**: the deck's title for this slide is "Why BF16 won the LLM era".
- **Each format splits its bits into a sign, an exponent (range) and a mantissa (precision)**:

| Format | Sign | Exponent | Mantissa | Notes |
| --- | --- | --- | --- | --- |
| FP32 (Float32) | 1 | 8 | 23 | Standard for pre-training. Range ±3.4×10³⁸. 4 bytes per weight; a 70B model is 280 GB |
| BF16 (BFloat16) | 1 | 8 | 7 | Same exponent range as FP32 (no overflow risk). Preferred for LLM inference on H100 and A100. 2 bytes per weight; 70B is 140 GB |
| FP16 (Float16) | 1 | 5 | 10 | Max value ±65,504, so there is overflow risk. Used in mixed-precision training with loss scaling. 2 bytes but a narrower range than BF16 |

- **FP8, on Hopper (H100) and later GPUs**:
  - **E4M3** (weights, activations): 4-bit exponent, 3-bit mantissa; max 448. More precision, less range.
  - **E5M2** (gradients): 5-bit exponent, 2-bit mantissa; max 57,344. More range, less precision.
  - H100 FP8 tensor cores give up to 2× BF16 peak throughput.
- **Sweet spot**: BF16 as the inference default; FP8 on H100-class GPUs; NF4 for QLoRA or consumer GPUs.
- **Sources**: Micikevicius et al. (2022); NVIDIA (2023).

**Course material: choosing a format**

```mermaid
flowchart TB
    S["What are you doing?"] --> T{"Pre-training?"}
    T -->|"yes"| F32["FP32 weights,<br/>mixed precision"]
    T -->|"no, inference"| G{"GPU class?"}
    G -->|"H100 or B200"| F8["FP8"]
    G -->|"A100, memory allows"| B16["BF16 default"]
    G -->|"A10G, V100"| I8["INT8"]
    G -->|"consumer GPU,<br/>QLoRA, edge"| Q4["NF4 or INT4"]
```

**Figure: this decision path is assembled from the "best use" column of the next section's table and the slide's "sweet spot" line. Keep BF16 when memory allows.**

## Quantization: making models efficient

- **Lower precision means smaller, faster models.**
- **Table from the course material** (Sources: Dettmers et al. (2022); Frantar et al. (2022); Lin et al. (2024); Micikevicius et al. (2022)):

| Precision | Bits per parameter | Memory (7B) | Memory (70B) | Quality | Speed | Best use |
| --- | --- | --- | --- | --- | --- | --- |
| FP32 | 32 | 28 GB | 280 GB | 100% | 1× | Training from scratch |
| BF16 | 16 | 14 GB | 140 GB | about 99.9% | 1.5 to 2× | LLM inference standard (H100, A100) |
| FP8 (E4M3/E5M2) | 8 | 7 GB | 70 GB | about 99.5% | 2 to 3× | H100/B200 native (Transformer Engine); current default |
| INT8 (LLM.int8) | 8 | 7 GB | 70 GB | about 99% | 1 to 1.5× | Production inference on A10G, V100, A100 |
| NF4 / GPTQ-4bit | 4 | 3.5 GB | 35 GB | about 98% | 3 to 6× | QLoRA fine-tuning and edge deployment |
| INT4 / AWQ | 4 | 3.5 GB | 35 GB | about 98.5% | 4 to 6× | Mobile and edge; best quality at 4-bit |

- **Production rule**:
  - INT8 halves BF16 memory (and is 4× smaller than FP32) for about 1% quality loss.
  - 4-bit halves it again; 4-bit methods (GPTQ, AWQ) cost about 1 to 2% quality.
  - Use FP8 on H100-class GPUs; keep BF16 when memory allows.
- **Memory is parameters times bytes per weight**: 7B × 4 bytes = 28 GB for FP32; 7B × 0.5 bytes = 3.5 GB for 4-bit. The demo below prints the whole table.
- **Quality and speed columns** are the slide's figures; the demo does not measure them.

## Code you can run

The three demos run offline with numpy and the standard library, and use no model weights. They reproduce the deck's arithmetic and show the mechanisms on toy numbers.

### Demo 1: top-k expert routing

We score 8 toy experts for 6 toy tokens, keep the top 2, and weight their outputs, as in the router mechanism above.

```python
import numpy as np

rng = np.random.default_rng(7)
num_experts, d, k = 8, 4, 2
W_router = rng.normal(size=(num_experts, d))
tokens = rng.normal(size=(6, d))

def softmax(z):
    z = z - z.max()
    e = np.exp(z)
    return e / e.sum()

experts = [rng.normal(size=(d, d)) for _ in range(num_experts)]
usage = np.zeros(num_experts, dtype=int)

for t, x in enumerate(tokens):
    logits = W_router @ x
    top = np.argsort(logits)[::-1][:k]
    w = softmax(logits[top])
    out = sum(wi * (experts[i] @ x) for wi, i in zip(w, top))
    usage[top] += 1
    print(f"token {t}: top-{k} experts {top.tolist()} weights {np.round(w, 3).tolist()} out[0]={out[0]:.3f}")

print("expert usage over 6 tokens:", usage.tolist())
print("experts that ran at least once:", int((usage > 0).sum()), "of", num_experts)

total, active = 671, 37
print(f"DeepSeek-V3 slide: active share {active / total:.3%}, saving {1 - active / total:.1%}")
print(f"all {total}B weights in FP8 need {total * 1} GB")

biased = W_router @ tokens.T
biased[0] += 3.0
picks = np.argsort(biased, axis=0)[::-1][:k]
print("with expert 0 given a +3 logit bias, expert 0 is chosen for", int((picks == 0).any(axis=0).sum()), "of 6 tokens")
```

**Reading the output**

- Each token gets exactly 2 experts, and the two weights sum to 1 (0.624 + 0.376 for token 0). Only those 2 experts of 8 compute for that token.
- Over 6 tokens every expert ran at least once, but the usage is uneven: expert 4 ran 3 times, expert 0 once. That is a small picture of the load-balancing problem.
- The slide's numbers come out as printed: 37/671 is 5.514% active, a 94.5% saving, and 671B weights at one byte each need 671 GB, which the slide rounds to about 700 GB.
- The last line makes expert collapse concrete: add a constant +3 to one expert's score and it is picked for all 6 tokens. A router that drifts this way leaves the other experts idle.
- A wrong value would be weights that do not sum to 1, or more than 2 experts per token.

**Line by line**

- `np.argsort(logits)[::-1][:k]` sorts ascending, reverses to get the best first, and keeps k. These are the `TopK` indices.
- `softmax(logits[top])` runs softmax over only the chosen scores, as in the slide's `weights = softmax(top_k_logits)`.
- `sum(wi * (experts[i] @ x) ...)` is the slide's `Σ (wᵢ × Expertᵢ(x))`. Each toy expert is a plain matrix.
- `biased[0] += 3.0` adds the bias to row 0, which is expert 0's score for every token.

### Demo 2: attention cost against a linear scan

We count the score entries of full attention, repeat the slide's table, compare operation counts with a state-space scan, and run the four attention steps and a tiny SSM.

```python
import numpy as np

for n in (512, 2048, 8192, 128000):
    print(f"n={n:>7,}: n^2 = {n * n:>18,} attention scores")
n = 128000
print(f"96 layers at n=128,000: {96 * n * n:,} = {96 * n * n / 1e12:.2f} trillion")
print(f"one n x n matrix in FP16: {n * n * 2 / 1e9:.1f} GB")

def attention_ops(n, d):
    return n * n * d

def scan_ops(n, d, d_state):
    return n * d * d_state

d, d_state = 64, 16
print("\nsequence  attention ops   scan ops    ratio")
for n in (512, 2048, 8192, 32768):
    a, s = attention_ops(n, d), scan_ops(n, d, d_state)
    print(f"{n:>8,}  {a:>13,}  {s:>10,}  {a / s:>7.1f}x")

rng = np.random.default_rng(0)
n, d = 6, 3
x = rng.normal(size=(n, d))
Q, K, V = x, x, x
scores = Q @ K.T / np.sqrt(d)
w = np.exp(scores - scores.max(axis=1, keepdims=True))
w = w / w.sum(axis=1, keepdims=True)
print("\nscore matrix shape:", scores.shape, "row sums:", np.round(w.sum(axis=1), 3).tolist())
print("attention output shape:", (w @ V).shape)

A, B, C, D = 0.9, 0.5, 1.0, 0.0
h = 0.0
ys = []
for xt in [1.0, 0.0, 0.0, 0.0, 0.0]:
    h = A * h + B * xt
    ys.append(C * h + D * xt)
print("\nssm state after each step:", np.round(ys, 4).tolist())
print("state size stays 1 number; input at step 1 fades by 0.9 each step")
```

**Reading the output**

- The first four lines are the slide's table, exactly: 262,144 (the slide's 262K), 4,194,304 (4.2M), 67,108,864 (67M) and 16,384,000,000 (16.4B).
- 96 layers at 128,000 tokens is 1,572,864,000,000, which is 1.57 trillion (the slide's "about 1.6 trillion").
- One 128,000 by 128,000 matrix in FP16 (2 bytes per score) is 32.8 GB, which matches the slide's "about 33 GB per head per layer".
- The operation counts use a toy rule, `n² · d` for attention and `n · d · d_state` for the scan, with d = 64 and d_state = 16. The ratio is simply n divided by d_state: 32× at 512 tokens, 2,048× at 32,768. The ratio itself is exact for this rule; real kernels differ by constants, so treat it as the shape of the growth, not a speed test.
- The 6-token attention check gives a 6 by 6 score matrix with every row summing to 1.0, and an output of shape 6 by 3: one mixed vector per token.
- The SSM state after the first token is 0.5, then it fades by 0.9 each step (0.45, 0.405, 0.3645, 0.3281). That fade is the "lossy recall" trade-off in miniature: the old input is still in the state, but weaker.

**Line by line**

- `scores = Q @ K.T / np.sqrt(d)` is steps 1 and 2. Using `x` for all three of Q, K and V is a simplification for the toy; real models use separate learned projections.
- `scores.max(axis=1, keepdims=True)` is subtracted before `exp` so the softmax cannot overflow. It does not change the result.
- `h = A * h + B * xt` is the slide's `hₜ = A · h(t-1) + B · xₜ` with one-number state; `ys.append(C * h + D * xt)` is the output equation.

### Demo 3: bytes per weight and the cascade saving

We turn bits per weight into gigabytes for 7B and 70B models, then reproduce the 76% routing saving and see how it shifts.

```python
formats = [
    ("FP32", 32),
    ("BF16", 16),
    ("FP8", 8),
    ("INT8", 8),
    ("NF4", 4),
    ("INT4", 4),
]

def gigabytes(params_billion, bits):
    return params_billion * 1e9 * (bits / 8) / 1e9

print(f"{'format':<6} {'bits':>4} {'bytes':>5} {'7B GB':>7} {'70B GB':>7}")
for name, bits in formats:
    print(f"{name:<6} {bits:>4} {bits / 8:>5.1f} {gigabytes(7, bits):>7.1f} {gigabytes(70, bits):>7.1f}")

print("\nINT8 vs BF16:", gigabytes(70, 8) / gigabytes(70, 16))
print("INT8 vs FP32:", gigabytes(70, 8) / gigabytes(70, 32))

def blended_cost(small_share, small_price_ratio):
    return small_share * small_price_ratio + (1 - small_share) * 1.0

cost = blended_cost(0.8, 1 / 20)
print(f"\ncascade cost vs all-large: {cost:.2f}, saving {1 - cost:.0%}")
for share in (0.5, 0.8, 0.95):
    print(f"small share {share:.0%}: saving {1 - blended_cost(share, 1 / 20):.1%}")

def with_validator(small_share, ratio, fail_rate):
    small_calls = small_share
    escalated = small_share * fail_rate
    return small_calls * ratio + escalated * 1.0 + (1 - small_share) * 1.0

print("if 25% of small answers fail validation and go to the large model:",
      f"{1 - with_validator(0.8, 1 / 20, 0.25):.1%} saving")
```

**Reading the output**

- The table matches the slide: FP32 is 4 bytes and 28 GB or 280 GB; BF16 is 2 bytes and 14 or 140 GB; FP8 and INT8 are 1 byte and 7 or 70 GB; NF4 and INT4 are 0.5 bytes and 3.5 or 35 GB.
- INT8 against BF16 prints 0.5 and INT8 against FP32 prints 0.25: the "halves" and "4× smaller" in the production rule.
- With 80% of traffic on a model at 1/20 of the price, cost is 0.24 of the all-large cost, a 76% saving, as the routing tip says.
- The saving moves with the share the small model handles: 47.5% at 50%, 76.0% at 80%, 90.2% at 95%. The tip's figure is only as good as the 80%.
- With a validator that rejects one small answer in four, and the small call still paid, the saving falls to 56.0%. That is our illustration, not a number from the course material.

**Line by line**

- `params_billion * 1e9 * (bits / 8) / 1e9` is parameters times bytes per weight, expressed in gigabytes (1 GB taken as 10⁹ bytes, which is what the slide's round numbers use).
- `blended_cost` expresses prices relative to the large model (1.0), so 0.24 reads as "24% of what the large model alone would cost".
- `with_validator` charges the small call for every request it handles, then adds a large call for each rejected one.

## Common mistakes

- **Choosing by a public benchmark score alone.** It feels objective, but MMLU-Pro is mostly vendor self-reported and plain MMLU is saturated. Build a small evaluation set from your own conversations and test the shortlist on it, then check latency and cost at your volume.
- **Judging a mixture of experts by its active parameters.** "37B active" sounds like a 37B model. All 671B must still sit in memory, about 700 GB in FP8. Size the hardware by total parameters and expect speed by active parameters.
- **Assuming a bigger context window is free.** Attention cost grows with the square of the length, and 128K tokens is 16.4B scores per matrix. Send what the turn needs (see [Context assembly and architecture](/docs/bits/conversational-ai/session-3/context-assembly-and-architecture)) and treat the maximum as a limit, not a target.
- **Quoting the 76% cascade saving without checking the router.** It assumes the small tier handles 80% of traffic at 1/20 of the price and ignores the cost of the router and the validator. Measure the router itself: it must be cheap and mostly right.
- **Quantizing without re-benchmarking.** A 1 to 2% average loss can hide a larger drop on your task. Benchmark quality, latency and memory before and after, as the cascade slide advises.

## Practice questions

<details>
<summary><strong>Q1 (Easy).</strong> Name the six model selection criteria.</summary>

Task quality (on your own evaluation set), latency (time to first token and tokens per second), cost (per input and output token at your volume), context length (enough for state, retrieval and output), privacy and residency, and deployment (managed API or self-hosted open-weight model).

</details>

<details>
<summary><strong>Q2 (Easy).</strong> A 70B model is stored in INT8. How much memory do the weights need, and how does that compare with BF16 and FP32?</summary>

70 billion weights at 1 byte each is 70 GB. BF16 uses 2 bytes, so 140 GB: INT8 is half. FP32 uses 4 bytes, so 280 GB: INT8 is a quarter.

</details>

<details>
<summary><strong>Q3 (Medium).</strong> A mixture of experts has 671B parameters and 37B active per token. Which number sets the GPU memory you need, which sets the work per token, and what is the saving?</summary>

The total (671B) sets memory, because every expert must be loaded; in FP8 that is about 671 GB, which the slide rounds to about 700 GB. The active count (37B) sets compute per token. The saving is 1 − 37/671, about 94.5%, in compute only.

</details>

<details>
<summary><strong>Q4 (Medium).</strong> By what factor does the attention score matrix grow when the context goes from 8K to 128K tokens?</summary>

The slide's lengths are 8,192 and 128,000 tokens, a ratio of 15.6. The matrix grows with the square of that: about 244 times. The slide's rounded counts agree: 16.4 billion divided by 67 million is about 244. Had the second length been 131,072 (exactly 16 times), the growth would be exactly 256 times.

</details>

<details>
<summary><strong>Q5 (Medium).</strong> A router sends 90% of requests to a small model at 1/20 of the price. What fraction of the all-large cost remains, ignoring the router and the validator?</summary>

0.9 × (1/20) + 0.1 × 1 = 0.045 + 0.1 = 0.145, so about 14.5% of the cost remains, a saving of 85.5%.

</details>

<details>
<summary><strong>Q6 (Stretch).</strong> Why does a state space model scale to 1M tokens when attention does not, and what does it give up?</summary>

It carries a fixed-size hidden state, updated once per token, so time is O(n) and memory per step is constant. Attention keeps an n by n score matrix. The price is lossy recall: the state is a summary, and details from far back fade. That is why hybrid models keep a few attention layers.

</details>

<details>
<summary><strong>Q7 (Stretch).</strong> Why is FP16 riskier than BF16 for large models, although both use 2 bytes?</summary>

FP16 has a 5-bit exponent, so its largest value is ±65,504 and values can overflow. BF16 keeps FP32's 8-bit exponent, so its range is the same as FP32, at the cost of a 7-bit mantissa (less precision). Range matters more than precision for LLM inference, which is why BF16 became the default.

</details>

## Go deeper

- Tunstall et al. (2022), Chapters 3 and 8: attention and benchmarking quality, latency and memory.
- Vaswani et al. (2017), attention; Shazeer et al. (2017) and Jiang et al. (2024), mixture of experts; DeepSeek-AI (2024), DeepSeek-V3.
- Dao et al. (2022) and Dao (2023), FlashAttention; Gu and Dao (2023) and Dao and Gu (2024), state space models.
- Chen et al. (2023) and Ong et al. (2024), model cascades and routing.
- Micikevicius et al. (2022), Dettmers et al. (2022), Frantar et al. (2022) and Lin et al. (2024), number formats and quantization.
- These are the deck's own references. They were not opened for these notes.

## Check yourself

- I can list the six criteria for choosing a model and say which one rules a model out regardless of quality.
- I can describe the five model families and what each is best at.
- I can walk through the four attention steps and write the formula.
- I can explain top-k routing and why a mixture of experts saves compute but not memory.
- I can show why attention cost is quadratic, and compute the score count for a given length.
- I can explain what a state space model keeps instead of all tokens, and what it loses.
- I can sketch a small-model-first cascade with a validator and a fallback.
- I can compute the memory of a model in FP32, BF16, INT8 and 4-bit.

## Where to go next

- **Next**: [Serving, cost and reliability](/docs/bits/conversational-ai/session-3/serving-cost-and-reliability), for the KV cache, GPU memory, latency, token economics, self-hosting and reliability.
- **Related**: [Context assembly and architecture](/docs/bits/conversational-ai/session-3/context-assembly-and-architecture), for how much context each turn should carry.
