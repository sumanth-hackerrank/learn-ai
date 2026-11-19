---
id: bits-conv-s2-cheatsheet
title: "Session 2 cheatsheet: transformers, generation, prompting and structured outputs"
sidebar_label: "Cheatsheet"
sidebar_position: 99
slug: /bits/conversational-ai/session-2/cheatsheet
description: "One-page revision sheet for session 2: transformer architecture, generation and limits, prompting techniques, structured outputs and conversation design patterns."
tags: [bits, cheatsheet]
---

**In one line.** An LLM is a tokenizer, a stack of transformer blocks and a language-modelling head that writes one token at a time; you steer it with prompts and sampling settings, make its reply safe for programs with schemas and validation, and shape the dialogue with design patterns.

## The session on one page

```mermaid
flowchart LR
  A["1 Transformer<br/>attention, encoder, decoder"] --> B["2 Generation<br/>next token, sampling"]
  B --> C["2 Building and limits<br/>pretrain, fine-tune, cut-off"]
  C --> D["3 Prompting<br/>structure, shots, CoT, ToT, APE"]
  D --> E["4 Response control<br/>temperature, top_p"]
  E --> F["4 Structured output<br/>schema, validate, constrain"]
  F --> G["4 Design patterns<br/>roles, history, intents"]
```

- Session outline: Part I understanding LLMs (transformer, architectures, generation, pretraining and fine-tuning, limits); Part II prompting (structure, in-context learning, CoT, ToT, APE); Part III structured outputs and response control (temperature, top P, JSON schema, validation, constrained generation); Part IV conversation design patterns (turns, roles, background context, patterns, errors and callbacks, capturing intent); wrap-up with key takeaways.
- Why Part III matters: structured output is how an LLM connects with external systems through a JSON schema.

## Key terms

| Term | Meaning in one line | Remember with |
| --- | --- | --- |
| Three layers of an LLM | Tokenizer, stack of transformer blocks, language-modelling head | Text, token IDs, vectors, next-token probabilities |
| Self attention | Each token looks at the other tokens of its own sequence | "bank" looks at "boat" and "river" |
| Cross attention | Decoder query looks at encoder key and value | Hindi "aam" attends to English "mangoes" |
| Query, key, value | What I look for, what I offer, what I hand over | Self: all from one sequence |
| Multi-head attention | Several heads in parallel, concatenated, times the output matrix | 64 wide, 4 heads, 16 each |
| Positional encoding | Position information added to the static embedding | Token 3 differs from token 4 |
| Add and norm | Residual connection then layer normalisation after each sub-layer | After attention and after feed-forward |
| Feed-forward network | Two linear layers with ReLU on each position | Sits after attention |
| Causal mask | Hides future tokens; cells above the diagonal blocked | "I" sees only "I" |
| Autoregressive | One token at a time, output fed back | Even a comma is a token |
| Encoder, decoder | Encoder understands (bidirectional), decoder generates (unidirectional) | BERT, GPT, T5 |
| Vocabulary | The full set of tokens the model knows | About 50,000 (a round example) |
| Greedy decoding | Always take the top token | Same sentence every run |
| Sampling | Weighted random draw | 0.7 x 0.8 x 0.6 = 0.336 |
| Foundation (base) model | After pretraining only; completes text | Not yet an assistant |
| Fine-tuning, alignment | More training into classifier or assistant, then alignment | Weights updated again, then frozen |
| Parameters | The learned weights | Q, K, V, output matrices, feed-forward |
| Knowledge cut-off | Nothing known after training data ends | Weather needs an API |
| Hallucination | Fluent, confident, wrong | Trained for likely tokens, not facts |
| Context window | Tokens seen at once, shared by system, user, assistant | 200-token toy window |
| Prompt engineering | Designing input to steer output, no weight change | Immediate, cheap, any LLM |
| Instruction prompt | Instruction plus data | "Classify ..." plus "This is a great movie" |
| Structure framework | Persona, style and tone, error handling, content, output format | Financial analyst |
| System, user prompt | Builder rules versus typed text | Persona and fallback in system |
| Zero-, one-, few-shot | No, one, two or more examples | "Actions speak louder than words" |
| Chain-of-thought (CoT) | Steps before the answer | "Let's think step by step" |
| Tree-of-thought (ToT) | Generate, evaluate, prune, expand paths | Game of 24 |
| BFS, DFS | Level by level, or one branch deep | Search orders for ToT |
| Chat template | Special tokens wrapping each message | User and end markers |
| APE | An LLM writes and scores prompts | N = 10 to 50 |
| Temperature | Reshapes all probabilities | T = 0.2 gives mat 0.946 |
| top_p (nucleus) | Smallest top set whose cumulative probability reaches p | 0.50 + 0.20 reaches 0.70 |
| JSON Schema | Contract: types, enums, required | `unit` is "C" or "F" |
| Validation | Check schema and business rules after generation | Retry once, then escalate |
| Constrained sampling | Only legal tokens at each decoding step | "amazing" blocked |
| Stateless | Model keeps nothing; app resends history | Whole message list each call |
| Graceful fallback | Helpful reply when out of scope | "Student Services can help" |

## Chapter 1: Transformer architecture

### The three layers of an LLM

- Layer 1 tokenizer; layer 2 stack of transformer blocks; layer 3 language-modelling head.

```mermaid
flowchart LR
  T["Text"] --> L1["Tokenizer"]
  L1 -->|"token IDs"| L2["Transformer blocks"]
  L2 -->|"contextual vectors"| L3["LM head"]
  L3 --> P["Probability of each<br/>vocabulary token"]
```

### Encoder and decoder

- A transformer generally has an encoder and a decoder; using both is not essential.
- Encoder purpose: understanding. Decoder purpose: generating.
- Embedding model uses only the encoder. Generative model uses only the decoder.
- A language model is defined by predicting the next token in a sequence.
- GPT (Generative Pre-trained Transformer) models have only decoders. Google T5 has both.

### Inside the stack

- Token IDs pick vectors from the embedding matrix; the static vector plus positional encoding goes into the layers.
- Each layer: multi-head self attention, add and norm, feed-forward, add and norm. Layers are stacked many times.
- Original model stacked 6; modern models far more. Safe claim: dozens of layers against 6 in 2017. The layer count of GPT-5 is not published or verified here.
- Output: softmax gives a probability distribution over the vocabulary.

| Part | What it does |
| --- | --- |
| Embeddings + positional encoding | IDs become dense vectors plus position |
| Multi-head self attention | Each token attends to all, in parallel heads |
| Add and norm | Residual, then layer norm |
| Feed-forward | Two linear layers with ReLU per position |
| N stacked layers | Encoder and decoder each stack N blocks (N = 6 originally) |
| Linear + softmax | Decoder output to vocabulary probabilities |

```mermaid
flowchart TB
  A["Token IDs"] --> B["Embedding lookup"] --> C["Add positional encoding"]
  C --> D["Multi-head self attention"] --> E["Add and norm"]
  E --> F["Feed-forward"] --> G["Add and norm"]
  G -->|"repeat N times"| D
  G -->|"after last layer"| H["Linear + softmax"]
```

- Reading the original figure: left is the encoder block, right the decoder block; the arrow from encoder into the decoder's second attention is cross attention.

### Self attention and cross attention

- Self attention is in both encoder and decoder; a decoder-only model has self attention only.
- Encoder-decoder models (such as machine translation) also have cross attention.
- Self attention example: "The boat drifted to the bank of the river." "Bank" is ambiguous (institution or riverbank); the surrounding words settle it. Query, key and value are generated in both encoder and decoder.
- Cross attention example: translating "I love mangoes" into Hindi. Query from the decoder producing the Hindi word; key and value from the encoder that read the English. While generating "aam" in "Mujhe aam pasand hain", the decoder focuses on "mangoes".

| Mechanism | Used in | Query from | Key, value from |
| --- | --- | --- | --- |
| Self attention | Encoder and decoder | Same sequence | Same sequence |
| Cross attention | Decoder of encoder-decoder | Decoder states | Encoder output |

```mermaid
sequenceDiagram
  participant E as Encoder
  participant D as Decoder
  E->>E: Self attention over the English
  E-->>D: Encoder output (keys, values)
  D->>E: Query: which English word matters now?
  E-->>D: "mangoes"
  D->>D: Generate "aam"
```

### Multi-head attention

- Useful for understanding the context of a word; there are several heads (12, 24 and so on), each with its own query, key and value.
- Dimensions: width 64, 4 heads, 64 / 4 = 16, so 4 query, 4 key, 4 value matrices; each head works on width 16.
- Heads run in parallel with learned projections; one may capture syntax, one semantics, one subject-verb-object links.
- Head outputs are concatenated, then multiplied by the output matrix. Four matrices (query, key, value, output) hold learnable parameters, updated in training.
- Correction: each per-head matrix is 64 by 16, not 16 by 16; 4 x 16 concatenates back to 64; the output matrix maps 64 to 64.

```mermaid
flowchart TB
  X["Input width 64"] --> H1["Head 1 width 16"]
  X --> H2["Head 2 width 16"]
  X --> H3["Head 3 width 16"]
  X --> H4["Head 4 width 16"]
  H1 --> C["Concatenate 4 x 16 = 64"]
  H2 --> C
  H3 --> C
  H4 --> C
  C --> O["Output matrix, width 64"]
```

### Seeing a transformer work: an interactive visualiser

- A website from researchers at the Georgia Institute of Technology (not Stanford); it explains each step and is worth opening.
- "Bank" has one token ID and a static embedding; contextual learning decides riverbank or financial bank.
- Model shown: GPT-2 small, decoder-only. "artificial intelligence is transforming the field" gives next word "of", then "medicine".
- Token embedding (static) is added to the position embedding. GPT-2 has 12 layers and 12 heads per layer.
- Inside one head: Q dot K transpose, divide by square root of d, add mask (generative model), softmax, multiply by V, multiply by output matrix.
- Response control at the end: temperature (1 or 2 changes distribution); top K (K = 5 lists 5 words; K = 1 gives the top word 100 per cent; K = 7 keeps seven); top P (cumulative probability stays within the value, for example 0.5).
- Generate button keeps adding the next word, running the whole transformer for each; chat tools hide this. Illustration accepts up to 12 words and a few example sentences only.
- Q: is conversational AI research saturated? No. Material draws on many recent papers; read publications, then form your own idea. Keep up with mailing lists (Stanford, deeplearning.ai) and Google Scholar alerts.
- Q: which earlier subjects? Loss and training topics, and the query, key, value, output matrices, are assumed from earlier courses; use the visualiser, then your deep-learning notes.

### Decoders are autoregressive and masked

- A decoder is always unidirectional (masks the future) and autoregressive (one token at a time, never a paragraph or table at once; even commas and full stops).
- Masked self attention is the base of autoregression. The encoder is always bidirectional.
- "I love cats": an encoder sees all tokens at once; in a decoder "I" sees only "I", "love" sees "I" and "love"; cells above the diagonal are blocked.
- Decoder output is next-token probabilities; best for generation, chat and code.

| | Encoder | Decoder |
| --- | --- | --- |
| Direction | Bidirectional | Unidirectional, causal mask |
| Processing | Parallel, all tokens | One token at a time |
| Attention | Self attention with positions | Masked self; cross in encoder-decoder |
| Output | Contextual embeddings | Next-token probabilities |
| Best for | Classification, NER, embeddings | Generation, chat, code |

### The three transformer architectures

- Most of this course uses decoder-only (GPT-4o, Claude and others). Use the architecture the task needs; encoder-decoder for everything wastes resources.

| | Encoder-only | Decoder-only | Encoder-decoder |
| --- | --- | --- | --- |
| Strength | Bidirectional context | Autoregressive generation | Encoder reads, decoder generates via cross attention |
| Uses | Sentiment, NER, extractive QA, classification, semantic search | Generation, chatbots, code, few-shot, instruction following, tool use | Translation, summarisation, text-to-text, generative QA, data-to-text |
| Models | BERT, RoBERTa, DeBERTa, DistilBERT | GPT-4o, Claude, Llama 3, Mistral, Gemini | T5, FLAN-T5, BART, mT5, PEGASUS |

### Choosing an architecture by task

| Task | Encoder-only | Decoder-only | Encoder-decoder |
| --- | --- | --- | --- |
| Sentiment analysis | Best | Possible | Overkill |
| Text generation | No | Best | Possible |
| Machine translation | No | Suboptimal | Best (cross attention aligns) |
| Named entity recognition | Best | Inefficient | Overkill |
| Conversational AI | No | Best | Less common |
| Summarisation | No | Modern | Traditional |
| Semantic search | Best | Possible | Overkill |
| Code generation | No | Best | Possible |

```mermaid
flowchart TB
  S["What does the task need?"] --> Q1["Generate new text?"]
  Q1 -->|"no: label, extract, embed"| ENC["Encoder-only"]
  Q1 -->|"yes: sequence to sequence"| ED["Encoder-decoder"]
  Q1 -->|"yes: chat, code, completion"| DEC["Decoder-only"]
```

### More from the course material and the three demos

- Add and norm is residual plus layer norm; feed-forward is two linear layers with ReLU. Sources: Vaswani 2017 (transformer), Devlin 2019 (BERT), Brown 2020 (GPT-3), Raffel 2020 (T5).
- Demo, self attention by hand (toy vectors I (1, 0), love (0, 1), cats (1, 1), too (0.5, 0.5), Q = K = V): row "I" scores 1, 0, 1, 0.5; scaled by 1.414 gives 0.707, 0, 0.707, 0.354; exponentials 2.028, 1, 2.028, 1.425 sum to 6.481; weights 0.313, 0.154, 0.313, 0.220; new vector (0.736, 0.577). Every row sums to 1; "too" attends most to "cats" (0.322), new vector (0.661, 0.661).
- Demo, causal mask: row "I" is (1, 0, 0, 0); "love" is (0.33, 0.67, 0, 0); above-diagonal is 0; last row 0.226, 0.226, 0.322, 0.226. Changing only the last token leaves the first three outputs unchanged (False) and changes the fourth (True).
- Demo, multi-head with random seeded weights: width 8, 2 heads of 4; token 0 weight rows 0.384, 0.126, 0.389, 0.101 against 0.348, 0.064, 0.311, 0.278; four 8 by 8 matrices give 256 parameters. Differences carry no meaning with random weights.

## Chapter 2: Generation, training and limits

### How an LLM generates a response

- Query "Why are flamingos pink?" is tokenised ("Why", "are", "flamingo", "s", "pink", "?"); no morphological analysis, the tokeniser just cuts text.
- Tokens go through the transformer stack and LM head, which gives a probability to every vocabulary token (50,000 tokens gives 50,000 probabilities); "from" has the highest and is the output.
- The chosen token is appended and the model runs again (autoregressive). Diagram source: Hands-On Large Language Models (Alammar, Grootendorst).

```mermaid
flowchart LR
  Q["Query"] --> TK["Tokenise"]
  TK --> M["Transformer stack + LM head"]
  M --> PR["Probability for every token"]
  PR --> SP["Sampling strategy picks one"]
  SP -->|"append to input"| TK
```

### Sampling strategies

- Greedy: highest-probability token (simplest). Random sampling: weighted draw. Top-k and top-p: restrict the pool first.
- Correction: greedy takes the single best token; top-k keeps the k best; top-p keeps the smallest set reaching p; both then sample from what is left; temperature reshapes probabilities before any of this.

### Building an LLM: three stages

- Stage 1: prepare data and implement the architecture (data preparation and sampling, attention). Stage 2: pretrain on unlabelled text, giving a foundation (base) model. Stage 3: fine-tune (post-training).
- Fine-tuning builds a classifier (labelled dataset) or a personal assistant (instruction dataset). Multimodal is possible; this course is text only.

```mermaid
flowchart LR
  S1["Stage 1 data + architecture"] --> S2["Stage 2 pretrain"]
  S2 --> FM["Foundation model"] --> S3["Stage 3 fine-tune"]
  S3 -->|"labelled classes"| CL["Classifier"]
  S3 -->|"instruction dataset"| PA["Assistant"]
```

### What pretraining updates

- Pretraining updates all parameters: Q, K, V and output matrices and the feed-forward network. Then they are frozen. Fine-tuning updates them again, then frozen again.
- The model only knows its training data; it cannot reach, for example, your Excel environment.

### From pretraining to capabilities

- Data: crawled internet text, books, Wikipedia, research articles; trillions of words; curated, deduplicated, filtered before pretraining.
- Foundation models only complete text (text completion, few-shot). Fine-tuning on labelled data adds classification, summarisation, translation, assistant skills.
- Life of an LLM: pretraining, fine-tuning, alignment (reinforcement-style training, many algorithms). Added: usually RLHF or similar; only named in the lecture.

```mermaid
flowchart LR
  W["Web, books, Wikipedia, papers"] --> PP["Curate, deduplicate, filter"]
  PP --> PT["Pretraining"] --> FM["Foundation model"]
  LD["Labelled dataset"] --> FT["Fine-tuning"]
  FM --> FT --> AL["Alignment"] --> FIN["Frozen model"]
```

### Limitations of LLMs

#### ChatGPT then and now

- 2022: confident wrong answers, even simple maths; no outside world, no calculator (hallucination).
- Now far better thanks to training, augmentation, tools and APIs, and memory.

#### Hallucination, knowledge cut-off

- Hallucination: fluent, confident, wrong or unsupported answer. Knowledge cut-off: nothing after training data ends; weights frozen.

#### The scholar in a closed room

- A bright student in a closed room with no books, phone or laptop answers only from what he learned. That is the cut-off.
- Temperature today (Bangalore, Delhi) comes from a weather API, not the weights: give the scholar a phone or laptop. Mitigation: give it hands, meaning retrieval and tool calls.

```mermaid
sequenceDiagram
  participant U as User
  participant M as LLM frozen
  participant W as Weather API
  U->>M: Temperature today?
  M->>W: Tool call
  W-->>M: Current temperature
  M-->>U: Answer from tool result
```

#### Context window, inconsistent outputs, prompt injection, mitigations

- Context window: where the LLM sees data at once. Too small cannot hold detail; very large can still lose detail in the middle. Handled by memory management (later session).
- Inconsistent outputs: same prompt, different answers or formats; better now but wording changes.
- Prompt injection: protect the LLM from it; also control output so it does not answer every query.
- One mitigation per session across the course. Correction: hallucination is not caused by frozen weights; it comes from training for likely tokens, not for fact checks. Retrieval and tools reduce it, never remove it.

| Limitation | Meaning | Mitigation |
| --- | --- | --- |
| Hallucination | Fluent but false | Ground with RAG; validate |
| Knowledge cut-off | Nothing after training | Retrieval and tool calls |
| Context-window limits | Finite tokens; "lost in the middle" | Summarise history; retrieve chunks |
| Inconsistent outputs | Different answers or formats | Lower temperature; structured outputs; schema validation |
| Prompt injection | Malicious input overrides instructions | Separate instructions from data; filter inputs; least-privilege tools |

- Sources on slide: Ji 2023, Liu 2024, Greshake 2023; build figures from Raschka 2024.

### Part 2 begins: prompting strategies

- Prompting: the query or instructions steering the LLM to the desired output without changing weights. Weight updates happen only with training or fine-tuning.

```mermaid
flowchart LR
  D["Dataset"] --> U["Weights updated"]
  Q["Query"] --> F["Frozen model"] --> R["Response"]
```

### Demos (offline stand-ins, not a real model)

- Bigram demo: greedy always gives "why are flamingos pink ?"; sampled seeds 0 to 4 differ. Over 1000 samples the top sentence appears 329 times (hand value 0.7 x 0.8 x 0.6 = 0.336); "why are birds pink from ?" 53 times (0.3 x 0.5 x 0.4 = 0.06, so about 60).
- Sampling demo with scores from 3.0, the 2.6, TV 0.8, bike 0.2: T 1.0 gives from 0.543, the 0.364, TV 0.060, bike 0.033; T 0.5 leader 0.682; T 2.0 leader 0.417, bike 0.103; top-k 2 gives 0.599 and 0.401; top-p 0.9 keeps the same two (0.543 + 0.364 = 0.907); 1000 draws give from 587, the 413.

## Chapter 3: Prompting techniques

### Prompt engineering

- Designing input to get the desired output. Why: immediate (no retraining), works with any LLM, low cost. Challenges: need to know how to prompt; needs experiments; may not transfer across tasks or models; bounded by model ability.
- Levers: clear instructions, context, output format, few-shot examples, step-by-step reasoning. No weight update.

### Basic prompting

- "The sky is" has no instruction; the model completes the text ("blue"). An LLM is a text-prediction machine. A prompt can be a few words, a question, statement or instruction.

### Instruction-based prompting

- Instruction ("classify the text into negative or positive") plus data ("This is a great movie"); output states the sentiment. Instruction = what to do; data = what to apply it to.

### Prompt structure framework

- A standard recipe: who to behave as, how to respond, what information to use, what to do when it cannot answer, what format. Goal: clarity, consistency, control; without it hallucination and unpredictable output.

| Part | What it sets |
| --- | --- |
| Priming (persona) | Role, for example research assistant, storyteller, summariser, experienced ML architect, Python coder |
| Style and tone | Language level; for a five-year-old use simple, soft, funny words |
| Error handling | Decline out-of-scope; "I do not have the information about that." |
| Content | Query, examples, data, static or dynamic |
| Output format | Paragraph, bullets, table, or JSON for another component |

- Financial analyst example: priming "financial analyst for quarterly earnings reports of technology companies"; plain, jargon-free, formal tone; decline unrelated requests; format "Summary: ..."; content "Summarise Apple's Q3 2024 earnings and its significance."

```mermaid
flowchart LR
  P["Priming"] --> F["Final prompt"]
  T["Style and tone"] --> F
  E["Error handling"] --> F
  O["Output format"] --> F
  C["Content"] --> F
  F --> L["LLM"]
```

### In-context learning

- "Actions speak louder than words": show input and output pairs rather than describe the task. Examples sit in the context window.
- Zero-shot: instruction only (same as instruction prompting), for example classify "I think the food was okay." into neutral, negative or positive. One-shot: one example. Few-shot: two or more (like a model question paper); example labels alright Neutral, great Positive, horrible Negative.
- Q: rule-based chatbot gives a general answer on "call drop": pattern matching has no fallback; a persona, fallback rule and format prompt handles out-of-pattern questions (not answered in the lecture).

```mermaid
flowchart LR
  I["Instruction"] --> P["Prompt"]
  X["0, 1 or 3 examples"] --> P
  Q["Query"] --> P
  P --> M["LLM"] --> A["Neutral"]
```

### Where the rest goes, recap, system and user prompt

- Rest of part: CoT, ToT, APE, then control of responses (structured output, temperature, top-p, JSON, schema, validation, constrained generation), then design patterns.
- Recap: basic prompt has no instruction (the model completes); instruction prompt has instruction and data.
- System prompt (builder: persona, fallback, format, set in the background) versus user prompt (instruction and data). Error-handling rules generally live on the system side; style and tone can sit in the user prompt (write a story for a five-year-old).

### Reasoning prompts: chain-of-thought

- Reasoning model: understands, interprets and thinks before it answers. "Think before you speak." Link: ReAct, a base for agents.
- CoT helps tasks needing several steps: arithmetic, logic, symbolic, common sense. Like step marks in maths; errors drop because the model does not jump to the answer.
- Standard prompt: Roger has 5 balls, buys 2 cans of 3, answer "11". Cafeteria: 23 apples, used 20, bought 6; model said 27 (wrong); right working 23 - 20 = 3, 3 + 6 = 9. CoT example shows steps: 5 + 6 = 11, so the model works step by step and answers 9.

```mermaid
flowchart LR
  Q1["Example: answer 11"] --> M1["LLM"] --> W["27 wrong"]
  Q2["Example with steps"] --> M2["LLM"] --> S1["23 - 20 = 3"] --> S2["3 + 6 = 9"] --> R["9 right"]
```

### Where CoT came from, and zero-shot CoT

- Wei et al. (2022) introduced it; Nye et al. (2021) cited. Zero-shot CoT (Kojima et al., 2022): add only "Let's think step by step" to the question, no examples.
- Correction: this improves plain zero-shot a lot; it does not always beat few-shot CoT. Test both.

### Tree-of-thought: the idea

- Extension of CoT for problems with several routes. Explore multiple paths, evaluate (rate) intermediate thoughts, prune the weak. Search can be BFS or DFS (added: BFS expands a whole level; DFS follows one branch deep).

#### Questions at this point

- Zero-shot: instruction then data. One-shot: one example set then query. Zero-shot CoT: no example, one added line.
- A mistake in an intermediate step affects the answer; take control of it.
- Choose by tokens: system prompt, user prompt and every example are tokens. Simple question, save tokens: zero-shot. Complicated, particular answer type: few-shot. Cost first; open-source models make few-shot fine.

### Chain versus tree

- CoT: one road. ToT: a junction with several roads; compare and choose. Scheduling example: approach A prioritise constraints, B deadlines, C overall cost; reject weak, develop promising. Nodes are thoughts; branches are alternatives; generate, evaluate, search with BFS or DFS.
- Single-prompt ToT style: "explore at least three approaches, evaluate pros, cons, likelihood, recommend the best". Source: Yao et al. (2023).

```mermaid
flowchart LR
  G["Generate thoughts"] --> E["Evaluate"] --> P["Prune"] --> X["Expand"] --> G
```

### Tree-of-thought example: Game of 24

- Numbers 4, 9, 10, 13; use each once with plus, minus, times, divide; any order; reach 24.
- Thought A: 13 - 9 = 4, left {4, 4, 10}: 10 - 4 = 6, 6 x 4 = 24 (sure). Thought B: 10 - 4 = 6, left {6, 9, 13}: 13 - 9 = 4, 6 x 4 = 24 (sure). Thought C: 4 + 9 = 13, left {10, 13, 13}: impossible, pruned.
- Expand B: B1 13 - 9 = 4 left {6, 4}, 6 x 4 = 24 works; B2 13 + 9 = 22 left {6, 22} fails; B3 9 - 6 = 3 left {3, 13} fails. Solution (10 - 4) x (13 - 9) = 24. Ratings: sure, likely, impossible.
- Reported: ToT 74% against CoT 4% with GPT-4 (slide; not reproduced).
- Solver: 20 distinct expressions; {4,4,10} and {6,9,13} True, {10,13,13} False, {6,4} True, {6,22} and {3,13} False; slide answer found. A solver proves; a model only estimates and prunes to save calls.
- Counting: 48 first thoughts (12 ordered pairs x 4 operators), 9204 complete paths (not 9216: division by zero skipped).

```mermaid
flowchart TB
  R["4, 9, 10, 13"] --> A["A: 13 - 9 = 4<br/>sure"]
  R --> B["B: 10 - 4 = 6<br/>sure"]
  R --> C["C: 4 + 9 = 13<br/>impossible"]
  C --> X["Pruned"]
  B --> B1["B1: 6 x 4 = 24"]
  B --> B2["B2 fails"]
  B --> B3["B3 fails"]
```

### When tree-of-thought pays off

- Puzzles, planning, maths, logical reasoning, decision making, operational-research style problems with many paths. Simple problem: zero-shot. Do not decide on tokens alone; the problem type matters.

### Automatic prompt engineer (APE)

- Zhou et al. (2023): an LLM writes the prompt. Steps: instruction generation (task plus few examples gives candidates), evaluation (run through the target model, score), selection (best).
- Pipeline: demonstrations, N = 10 to 50 candidates, run on a validation set, score by accuracy, deploy the best.

#### Guidelines for the APE meta-prompt

- Persona "expert prompt engineer"; 5 to 10 demonstrations; criteria clarity, specificity, correct format; "Generate 10 distinct prompt instructions"; iterate "Refine your best candidate using these failure cases".
- Result: APE matched or beat human prompts on 24 of 24 Instruction Induction tasks (slide adds 17 of 21 BIG-Bench).

### Choosing the right prompting technique

| Technique | Best for | Cost | Evidence | Uses |
| --- | --- | --- | --- | --- |
| Zero-shot | Simple tasks | Low | Baseline | FAQ, translation |
| Few-shot | Formats and labels | Low | Grows with model size (Brown 2020) | Sentiment, entity extraction |
| CoT | Multi-step reasoning | Medium | GSM8K 18% to 57% (PaLM 540B) | Maths word problems, debugging |
| ToT | Search and planning | High (many calls) | Game of 24 4% to 74% | Puzzles, planning, crosswords |
| APE | Unclear wording | Medium (offline) | 24 of 24 tasks | Optimising production prompts |

- No technique always best: match task complexity, cost, latency. Percentages are the slide's, not checked here. Real tasks often combine techniques.

```mermaid
flowchart TB
  S["New task"] --> Q1["Simple and familiar?"]
  Q1 -->|"yes"| Z["Zero-shot"]
  Q1 -->|"no, wording unclear"| AP["APE"]
  Q1 -->|"no, domain format"| FS["Few-shot"]
  Q1 -->|"no, multi-step"| CT["CoT"]
  Q1 -->|"no, several paths"| TT["ToT"]
```

#### Questions on cost and control

- CoT and ToT make output tokens exceed input tokens; control it through the prompt (for ToT tell the model to explore alternate paths).
- Hosted models (Claude, ChatGPT, Gemini) apply undisclosed strategies themselves; for your own system apply the techniques yourself. Few-shot needs your examples; entity extraction is a typical few-shot task.

### Hands-on notebook: prompting with Phi-3

- Needs a GPU; outputs quoted are saved notebook outputs, not re-run. Sampling is on, so runs differ.
- Loading: Phi-3-mini-4k-instruct, `return_full_text=False` (new text only), `max_new_tokens=500` (length cap), `do_sample=True` (variation).
- First prompt and chat template: joke about chickens; template wraps messages in the user marker, end marker, endoftext marker. `temperature=0.9, num_return_sequences=3` and `top_p=0.9, num_return_sequences=3` give three different jokes.
- Complex prompt: persona + instruction + context + data_format + audience + tone + data. With the placeholder `MY TEXT TO SUMMARIZE` the model asked for the text (good). Prompt is 631 characters and 100 words; context 21 words and format 20 words are longest; tone 7 shortest.
- In-context learning: "Gigamuru" example then "screeg"; the model used the made-up verb correctly (one-shot).
- Chain prompting: step 1 name and slogan (ConvoBot Pro); step 2 sales pitch using the earlier answer in an f-string.
- CoT: cafeteria answer 23 - 20 = 3, 3 + 6 = 9. Zero-shot CoT: add "Let's think step-by-step."
- ToT in one prompt: three experts, one step each, leave if wrong; all agreed on 9. A single prompt only imitates a tree. Correction: the notebook comment mislabels it as zero-shot CoT.
- Output verification: zero-shot RPG JSON gives chatty text and invented fields; format template (keys `description`, `name`, `armor`, `weapon`, "only use this format") gives exactly those four keys.

### Next, and more from the course material

- Next: temperature and top-p, JSON schema, validation (structured outputs chapter). Slide-only figures: Schulhoff 2024 (prompt engineering); few-shot gain grows with model size; 4% against 74%; 18% to 57%; APE 17 of 21 BIG-Bench.

## Chapter 4: Structured outputs and design

### What this part covers

- Response control (temperature, top_p), why free text fails, JSON Schema (types, enums, required), why prompts alone cannot guarantee validity, constrained sampling and libraries; then message roles, single and multi turn, context window, patterns and intents.

### Response control: temperature

- Besides prompting, sampling parameters: temperature and top_p. Temperature controls randomness: low (0 or 0.2) is focused and repeatable; high (0.8) is diverse. Stories: high. Deterministic answers: very low. Higher temperature flattens the distribution. Vocabulary size varies by model (50,000 is a round example).
- By hand (cat distribution mat 0.45, sofa 0.25, floor 0.15, roof 0.08, moon 0.05, elephant 0.02, made up): T 1.0 leaves them; T 0.2 gives mat 0.946; T 1.5 gives mat 0.353. Temperature never changes which token is first.

### Response control: top_p

- Also nucleus sampling. Guideline: use temperature or top_p, not both; if both, hold one constant and vary the other. Temperature reshapes all; top_p cuts the tail. Higher top_p means a larger pool.
- Sky example: blue 0.50 (0.50), clear 0.20 (0.70), cloudy 0.15 (0.85), dark 0.08 (0.93). top_p 1 allows everything (not greedy); 0.7 keeps blue, clear; 0.8 keeps 3; 0.9 keeps 4; very low (0.1) can leave one token.
- Cat top_p 0.8: 0.45, 0.70, 0.85 so three tokens; mat 0.45 / 0.85 = 0.529.
- Q: why not set both? Temperature adds no constraint, top_p does; together they overlap and are hard to predict. For structured output use low temperature or low top_p alone; change in small steps on the same prompt.

### Choosing temperature and top_p

| Use case | Temperature | top_p | Effect |
| --- | --- | --- | --- |
| Brainstorming | High | High | Diverse, unexpected |
| Email generation | Low | High | Predictable, focused |
| Creative writing | High | Low | Creative yet coherent |
| Translation | Low | High | Coherent, varied vocabulary |

- Thumb rule only (Alammar, Grootendorst 2024). Correction: the table sets both; read it as direction, tune one at a time.

### The structured output problem

- Free text varies ("I am Priya from Chennai", "Name is Arjun", "Hi, call me Meena"); a form with drop-downs and numeric fields keeps the same shape. Free-form output: varying format, hard extraction, no type safety (22 against "twenty-two"), breaks APIs, needs fragile regex.
- Paris example: location Paris, temperature 22, unit C, condition partly cloudy. JSON strengths: same schema, type-safe, required fields checked, fits databases, APIs and UIs, machine-parsable.

### JSON Schema: a contract with the app

- JSON Schema annotates and validates JSON; a formal specification the model follows. Example: object with `location` string, `temperature` number, `unit` enum C or F, `condition` string; required `location`, `temperature`, `unit`.
- Enforces types, enums, required fields. OpenAI, Anthropic and Google APIs accept it. Reused in function calling.

### Structured outputs: contracts between components

- Credit card payload: action `extend_due_date`, `card_last4` "4417", `days` 7, `needs_confirmation` true, `confidence` 0.92. Model confidence is not well calibrated; get confirmation from the user.
- Rules: ask for JSON matching a schema; validate schema and business rules before acting; never let free text trigger an action; version prompts and schemas like code.
- Business rules: extra checks like a cheque (signature present, genuine, funds); a schema says "number" but not "at least 21".

### Three layers: guide, validate, constrain

- Production apps must verify and control output. Guide: instructions and few-shot examples before generation, cannot forbid. Validate: check after generation, retry costs a call. Constrain: only valid tokens during decoding (a letter blocked where a number is needed).

### Output validation

- Check by another LLM, an algorithm or rules; on failure build a new prompt with the failure and retry (token cost). Tools: Guardrails, Guidance, LMQL. Rules are faster and cheaper than an LLM checker. Validation is a safety net, not a guarantee, and happens after generation.

### Constrained sampling

- "Classify: What a great movie." The model may say "amazing". Constrained sampling applies a grammar at each step so only legal tokens (positive, neutral, negative) can be chosen, like a drop-down. It removes likely but invalid tokens (unlike top_p, which removes unlikely ones). Temperature and top_p still act inside the legal set. Sources: Willard, Louf (2023).
- Correction: constraint acts at each decoding step, not before generation. It guarantees format only; correctness needs evaluation.

### Constrained generation libraries and recap

- Instructor: Pydantic class, validate, auto retry; for API models. Outlines: constrain, needs token probabilities, so local models (Llama, Mistral), not OpenAI or Anthropic. Guidance: template interleaving generation, constraints, code. LMQL: declarative query language, research tool. Status labels are the course's own.
- Analogy: Instructor marks and asks for a rewrite; Outlines is a drop-down; Guidance a half-filled form; LMQL writes the form's rules.
- Correction: Instructor is a validate-and-retry wrapper usable wherever you get text back; what API models cannot do is constrain decoding.
- Recap: control by prompting, by temperature and top_p, by verifying (validation or constrained sampling); constrained sampling comes via Python packages.
- Q: temperature 0, still need layers? Yes; the model may still misbehave in the failing 10 to 20 per cent. Q: where do business rules live? In validation (Instructor style); proprietary models allow only that, with low temperature.

```mermaid
flowchart TD
  Q["Can you reach token probabilities?"]
  Q -->|"no, API model"| I["Validate: Instructor"]
  Q -->|"yes, local model"| O["Constrain: Outlines"]
  Q -->|"want templates"| G["Guidance"]
  Q -->|"research"| M["LMQL"]
```

### Conversational design patterns: roles

- Topics: roles, turns, context and history, patterns, intents. Exercise: watch how ChatGPT, Claude or Gemini manage context, clarify, confirm, fall back.
- System sets persona, rules, scope, format ("You are a BITS course assistant. Answer only course-related queries."); users may try to override, so enforce critical rules outside the prompt (validation, permission checks). Assistant messages are earlier replies (the application can write them). Some APIs take `system` as a separate parameter.

| Role | Purpose |
| --- | --- |
| System | Persona, rules, scope, format |
| User | Current input |
| Assistant | Model reply, kept as history |

### Single-turn versus multi-turn

- Single turn: one query, one response, no memory ("Translate this sentence."). Multi turn: context carries and resolves references ("What about its fees?"), for booking, troubleshooting, tutoring.

### Managing conversation history

- LLMs are stateless; the application resends system, user and assistant messages every call. Longer history means more tokens, cost, latency, and may exceed the window. Strategies: sliding window (last k turns), summarise older turns, retrieve relevant turns, keep key facts as structured state (Liu 2024).

```mermaid
sequenceDiagram
  participant A as Application
  participant M as LLM
  A->>M: system + turn 1
  M-->>A: answer 1
  A->>M: system + turn 1 + answer 1 + turn 2
  M-->>A: answer 2
```

### The context window cost by hand

- Window 200, fixed part 75, 125 left, 20 per turn: 125 / 20 = 6.25, so 6 turns (not 5), 5 spare. Uploaded documents take tokens. Real windows change often; check the provider.

```mermaid
flowchart LR
  W["Window 200"] --> F["Fixed 75"]
  W --> T["Turns 125"]
  T --> N["6 turns fit"] --> X["Turn 7: trim, summarise, retrieve"]
```

### Conversational design patterns and responses for user intents

- Clarification (ambiguous or missing), confirmation (irreversible or costly), graceful fallback (out of scope, escalate), uncertainty-aware (low confidence or no evidence). Order shown is a design choice. Sources: Kuhn 2022; Kadavath 2022.
- Intents (restaurant analogy; Jurafsky, Martin 2025): informational (short answer, source), transactional (collect, confirm, act), troubleshooting (steps, check), complaint (acknowledge, apologise, escalate), out of scope (brief, steer back).

### Questions about the context window

- Limit is tokens, set per model. Window holds input, output and system tokens, plus the provider's hidden prompts and personalisation. Input and output are priced separately. A 2 million token window is a figure quoted for one model. Context engineering comes later.

### Zero-shot and one-shot JSON output, key takeaways

- Zero-shot RPG JSON: wrapped in prose and a fence with invented fields. One-shot format template: only the four keys (Lyra Shadowend). Examples are a soft contract. Correction: the "one-shot" prompt describes a format; a true one-shot adds a complete sample. Not run offline here.
- Takeaways: transformers power LLMs (decoder-only dominates); next-token prediction, pretraining and fine-tuning; know the limits; structure prompts with examples and CoT or ToT; control output with temperature, top_p, schema, validate or constrain; design conversations (roles, history, clarify, confirm, fall back); next: agents with tools.

### Demos

- Temperature and top_p demo: T 0.2 mat 0.946; T 1.5 mat 0.353, elephant 0.044 (original 0.020); T 1.0 reproduces input; top_p 0.8 keeps 3; 1.0 keeps all six; T 1.5 then top_p 0.8 needs four tokens (roof joins).
- Validator demo: attempt 1 prose rejected as not valid JSON; attempt 2 "twenty-two" rejected as wrong type; attempt 3 accepted with 22 as a number. The bool check matters because True is an integer in Python.
- Constrained demo: free decoding picks "amazing" 0.30; legal mass 0.26 + 0.10 + 0.06 = 0.42; positive 0.619; constrained greedy picks "positive"; T 0.3 gives 0.953; T 3.0 gives 0.427, 0.311, 0.262; wrong but legal labels still pass.
- Context demo: 6 turns fit; turn 7 fails (5 left); sliding window of 3 turns (4 to 6) sends 75 + 60 = 135 tokens.

## Formulas and numbers to remember

```text
weights = softmax(Q K^T / sqrt(d))
output  = weights x V
width per head = model width / heads
p(T) = softmax(log p / T)
nucleus = smallest top set with cumulative probability >= p, then divide by its total
turns that fit = (window - fixed part) // tokens per turn
```

- In words: score every pair, scale, softmax, blend values; heads split the width and rejoin; temperature divides log-probabilities; top_p stops at the first running total reaching p and renormalises; the window is a shared budget.
- Examples: weights 0.313, 0.154, 0.313, 0.220; 64 / 4 = 16; mat 0.946 at T 0.2; mat 0.529 at top_p 0.8; 125 // 20 = 6.

| Number | Value |
| --- | --- |
| Original transformer layers | 6 |
| GPT-2 small | 12 layers, 12 heads |
| Flamingo scores | T 0.5: 0.682; T 1.0: 0.543; T 2.0: 0.417 |
| Top-k 2 | 0.599, 0.401 |
| Chain 0.7 x 0.8 x 0.6 | 0.336 (329 of 1000) |
| Constrained labels | mass 0.42; positive 0.619; T 0.3 0.953 |
| Game of 24 | 48 first thoughts, 9204 paths, 20 expressions |
| Slide figures (not reproduced) | ToT 74% against CoT 4%; GSM8K 18% to 57%; APE 24 of 24 and 17 of 21 |
| Cafeteria | standard 27 wrong; CoT 9 |
| APE | N = 10 to 50 candidates; 5 to 10 demonstrations |
| Notebook prompt | 631 characters, 100 words |
| Context window toy | 200, 75, 20, 6 turns, 5 spare |

## Compare and choose

| Choice | Pick |
| --- | --- |
| Understand text | Encoder |
| Generate text | Decoder |
| Translate | Encoder-decoder |
| Simple task, token budget | Zero-shot |
| Format needed | Few-shot |
| Multi-step maths | CoT |
| Puzzle or plan | ToT |
| Wording unclear | APE |
| API model, need valid output | Validate (Instructor) |
| Local model, guaranteed format | Constrain (Outlines) |
| Intent is complaint | Acknowledge, apologise, escalate |
| Ambiguous request | Clarify |
| Irreversible action | Confirm |

## Traps and common mistakes

- Thinking the model writes a whole answer at once → one token at a time.
- Using encoder-decoder for everything → pick by task.
- Thinking "bank" has one fixed meaning inside → attention makes it contextual.
- Mixing up where Q, K, V come from → self: one sequence; cross: query decoder, key and value encoder.
- Letting a decoder see the future → the causal mask keeps training fair.
- Thinking the model looks facts up → frozen weights; add retrieval or tools.
- Expecting identical answers → sample less (low temperature or greedy).
- Treating a base model as an assistant → fine-tuning and alignment.
- Calling prompting training → no weights change.
- Assuming a bigger window solves memory → summarise, retrieve.
- Treating a prompt as a question only, or leaving out the fallback → add instruction, data, decline rule.
- Describing when an example would do → show examples in the same format wanted back.
- Assuming a bigger technique is better, or ToT for a simple question → cheapest that works.
- Leaving placeholder text in data → fill it before judging.
- Trusting a chain of thought blindly → check steps.
- Setting temperature and top_p together → tune one.
- "Prompt said JSON only" → validate, retry or constrain.
- Schema match means correct → add business rules and confirmation; do not trust model confidence 0.92.
- Free text triggering actions → schema-shaped action, validated.
- Assuming the model remembers → resend history.
- Assuming the window holds only the chat → system and hidden prompts count; input and output priced separately.

## Likely questions

<details>
<summary><strong>Q1.</strong> Name the three layers of an LLM.</summary>

Tokenizer, transformer blocks, language-modelling head.

</details>

<details>
<summary><strong>Q2.</strong> Where do Q, K, V come from in self and cross attention?</summary>

Self: one sequence. Cross: query from decoder, key and value from encoder.

</details>

<details>
<summary><strong>Q3.</strong> Why a causal mask?</summary>

The decoder must predict the next token without seeing it; future cells get minus infinity before softmax and weight 0.

</details>

<details>
<summary><strong>Q4.</strong> Width 64, 4 heads?</summary>

16 per head; concatenate to 64; multiply by the output matrix.

</details>

<details>
<summary><strong>Q5.</strong> Why can an LLM not give today's temperature?</summary>

Frozen weights; a tool such as a weather API supplies it.

</details>

<details>
<summary><strong>Q6.</strong> List limitations and mitigations.</summary>

Hallucination (RAG, validate), cut-off (tools), context limits (summarise, retrieve), inconsistency (low temperature, schema), prompt injection (separate instructions and data, filters, least privilege).

</details>

<details>
<summary><strong>Q7.</strong> top_p 0.8 on 0.45, 0.25, 0.15, 0.08, 0.05, 0.02?</summary>

Keeps three tokens (0.85 reached); first becomes 0.529.

</details>

<details>
<summary><strong>Q8.</strong> Which prompting technique for which task?</summary>

Zero-shot simple, few-shot formats, CoT multi-step, ToT planning, APE unclear wording.

</details>

<details>
<summary><strong>Q9.</strong> Five parts of the structure framework?</summary>

Priming, style and tone, error handling, content, output format.

</details>

<details>
<summary><strong>Q10.</strong> Guide, validate, constrain?</summary>

Before (no guarantee), after (retry, extra call), during decoding (format guaranteed, not truth).

</details>

<details>
<summary><strong>Q11.</strong> Turns in a 200-token window, 75 fixed, 20 per turn?</summary>

6 turns, 5 spare; then window, summary, retrieval or state.

</details>

<details>
<summary><strong>Q12.</strong> "This is the third time my query is unanswered!"</summary>

Complaint: acknowledge, apologise, escalate.

</details>

<details>
<summary><strong>Q13.</strong> Why can Instructor not constrain an API model?</summary>

Token probabilities are not exposed, so only validation after generation is possible.

</details>

<details>
<summary><strong>Q14.</strong> Why does the solver prove what ToT only estimates?</summary>

It tries every ordering and operation; a model judges each state once and prunes to save calls.

</details>

## Code patterns

```python
import math

probs = [0.45, 0.25, 0.15, 0.08, 0.05, 0.02]

def with_temperature(p, t):
    scaled = [math.exp(math.log(x) / t) for x in p]
    total = sum(scaled)
    return [s / total for s in scaled]

def nucleus(p, top_p):
    order = sorted(range(len(p)), key=lambda i: -p[i])
    kept, running = [], 0.0
    for i in order:
        kept.append(i)
        running += p[i]
        if running >= top_p:
            break
    mass = sum(p[i] for i in kept)
    return {i: p[i] / mass for i in kept}
```

```python
import numpy as np

def softmax(rows):
    shifted = rows - rows.max(axis=1, keepdims=True)
    e = np.exp(shifted)
    return e / e.sum(axis=1, keepdims=True)

scaled = X @ X.T / np.sqrt(d)
mask = np.triu(np.ones((n, n), dtype=bool), k=1)
weights = softmax(np.where(mask, -np.inf, scaled))
```

```python
prompt = "Weather in Paris as JSON."
for attempt in (1, 2, 3):
    reply = fake_model(prompt)
    data, error = validate(reply, SCHEMA)
    if error is None:
        print("accepted:", data)
        break
    prompt = f"{prompt}\nYour last reply failed: {error}. Reply with JSON only."
```

```python
def renormalise(dist, allowed):
    kept = {t: p for t, p in dist.items() if t in allowed}
    total = sum(kept.values())
    return {t: p / total for t, p in kept.items()}
```

## Read more

- [Transformer architecture](/docs/bits/conversational-ai/session-2/transformer-architecture): three layers, attention types, multi-head widths, causal mask, choosing an architecture.
- [Generation, training and limits](/docs/bits/conversational-ai/session-2/generation-training-and-limits): generation loop, sampling, build stages, limitations and mitigations.
- [Prompting techniques](/docs/bits/conversational-ai/session-2/prompting-techniques): structure framework, shots, CoT, ToT with Game of 24, APE, choosing, notebook.
- [Structured outputs and design](/docs/bits/conversational-ai/session-2/structured-outputs-and-design): temperature and top_p, JSON Schema, validate and constrain, roles, history, patterns, intents.
