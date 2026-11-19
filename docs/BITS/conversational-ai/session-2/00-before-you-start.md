---
id: bits-conv-s2-prereqs
title: "Before you start: transformers, prompting and structured outputs"
sidebar_label: "0 · Before you start"
sidebar_position: 0
slug: /bits/conversational-ai/session-2/before-you-start
description: "Plain-language background on dot products, probabilities, learning by error, trees and JSON, plus a refresher of session 1, ahead of session 2."
tags: [bits, prerequisites]
---

**In one line.** This page explains, in simple words, the maths and ideas that session 2 relies on, so attention, sampling and schemas feel familiar before you meet them.

:::tip Before you start
Reading time: about 20 minutes. Session 1 should be done.

After this page you can:
- multiply a vector by a matrix and take a dot product by hand;
- turn scores into probabilities and say what temperature and top_p change;
- follow a tree search and a JSON description of data.
:::

:::note Added for this site
The background here is added to support the session. It is not class material.
:::

## What the session builds on

```mermaid
flowchart LR
  S1["Session 1<br/>tokens, embeddings,<br/>stateless calls"] --> T["Transformer architecture<br/>chapter 1"]
  D["Dot product"] --> T
  M["Matrix times vector"] --> T
  SM["Softmax"] --> T
  SM --> G["Generation and limits<br/>chapter 2"]
  L["Learning by error"] --> G
  P["Sampling and cumulative<br/>probability"] --> G
  P --> O["Structured outputs<br/>chapter 4"]
  TR["Trees: BFS and DFS"] --> PR["Prompting techniques<br/>chapter 3"]
  J["JSON"] --> O
```

| Prerequisite | One line | Where it is taught |
| --- | --- | --- |
| Session 1 refresher | Tokens, embeddings, statelessness, tool calls | [Session 1](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows) |
| Dot product | Multiply pairs, add up: a similarity score | General background |
| Matrix times vector | Each output is a dot product of one row with the input | General background |
| Softmax | Turns any scores into probabilities that sum to 1 | General background |
| Sampling and top_p | Draw at random by weight; keep the top slice | General background |
| Learning by error | Nudge a number so the error shrinks | General background |
| Trees: BFS and DFS | Two orders to explore branching choices | General background |
| JSON | Labelled data as text | General background |

### What session 1 gave you

**In simple words.** A model reads tokens (chunks of text), each with an ID, and each ID is swapped for a row of numbers called an embedding. The context window is how many tokens it can see at once. The model is stateless, so the application resends the history, and a tool call is a request for an outside function to run.

**A tiny example.** "I love cats" might become the IDs 5, 9, 2. Each ID picks one row of the embedding table, so the model receives three lists of numbers.

**Why this session needs it.** [Transformer architecture](/docs/bits/conversational-ai/session-2/transformer-architecture) starts from the token embeddings that [Tokenization and context windows](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows) built; [Building blocks](/docs/bits/conversational-ai/session-1/building-blocks-and-llm-limits) explains why statelessness matters for chat.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Why must a chat app resend earlier turns?</summary>

The model is stateless and remembers nothing between calls.

</details>

### Dot product

**In simple words.** A dot product measures how well two lists of numbers point the same way. Multiply the numbers in matching positions, then add the results. A big result means a good match, like two shoppers who like the same items.

**A tiny example.** Let the query be `[1, 2]`. Compare it with two keys:

- key `[3, 1]`: 1 × 3 + 2 × 1 = 5
- key `[0, 1]`: 1 × 0 + 2 × 1 = 2

The first key matches the query better (5 against 2). In words: multiply in pairs and add.

**Why this session needs it.** Attention scores in [Transformer architecture](/docs/bits/conversational-ai/session-2/transformer-architecture) are dot products between a query and keys.

**Check yourself.**

<details>
<summary><strong>Q.</strong> What is the dot product of `[2, 0]` and `[5, 7]`?</summary>

2 × 5 + 0 × 7 = 10.

</details>

### Matrix times vector

**In simple words.** A matrix is a grid of numbers. Multiplying it by a vector (a list) produces a new list: each new number is the dot product of one grid row with the list. It is a recipe card that remixes the inputs into new ones.

**A tiny example.** Take the grid with rows `[1, 0]` and `[2, 1]` and the list `[3, 4]`:

- row 1: 1 × 3 + 0 × 4 = 3
- row 2: 2 × 3 + 1 × 4 = 10

The result is `[3, 10]`.

**Why this session needs it.** The query, key and value vectors of a token, and the split into heads, come from matrices applied to the embedding; see [Transformer architecture](/docs/bits/conversational-ai/session-2/transformer-architecture).

**Check yourself.**

<details>
<summary><strong>Q.</strong> Multiply rows `[1, 1]` and `[0, 2]` by the list `[3, 4]`.</summary>

`[7, 8]`: 3 + 4 = 7 and 0 + 8 = 8.

</details>

### Probability and softmax

**In simple words.** A probability says how likely something is, between 0 and 1, and all the options together make 1 (like slices of one pie). Softmax is a recipe that turns any list of scores into such slices. Raise e (about 2.718) to each score, then divide each result by the total.

**A tiny example.** Scores `[2, 1, 0]` give e to the powers 7.389, 2.718 and 1. Their total is 11.107, so the probabilities are 0.665, 0.245 and 0.090. They sum to 1. In words: a higher score takes a bigger slice, but no option drops to zero.

**Why this session needs it.** [How an LLM generates, how it is built, and where it fails](/docs/bits/conversational-ai/session-2/generation-training-and-limits) picks the next token from such probabilities, and attention weights in chapter 1 use the same recipe.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Can softmax output the values 0.7, 0.5 and 0.3?</summary>

No. They sum to 1.5, and probabilities must sum to 1.

</details>

### Temperature and sampling

**In simple words.** Sampling means drawing at random, weighted by probability, like a raffle where likelier tokens hold more tickets. Greedy decoding always takes the biggest slice. Temperature changes the slices before the draw: divide every score by the temperature, then apply softmax.

**A tiny example.** Take the same scores `[2, 1, 0]`. At temperature 1 the probabilities are 0.665, 0.245, 0.090. At temperature 0.5 the scores become `[4, 2, 0]` and the probabilities 0.867, 0.117, 0.016. A low temperature sharpens the choice; a high one flattens it.

**Why this session needs it.** The sampling section of [How an LLM generates](/docs/bits/conversational-ai/session-2/generation-training-and-limits) and the temperature part of [Structured outputs and design patterns](/docs/bits/conversational-ai/session-2/structured-outputs-and-design) rest on this.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Does a lower temperature make the top token more or less likely?</summary>

More likely, as the example shows (0.665 rises to 0.867).

</details>

### Cumulative probability and top_p

**In simple words.** Cumulative means a running total. Top_p sorts the options from most to least likely, keeps adding until the total reaches p, then throws away the rest. It is like ordering from the most popular dishes until they cover most of the diners.

**A tiny example.** Probabilities 0.50, 0.30, 0.10, 0.07, 0.03 and p = 0.75. The running total goes 0.50, then 0.80, which passes 0.75, so only the first two stay. Rescale them to sum to 1: 0.50 / 0.80 = 0.625 and 0.30 / 0.80 = 0.375.

**Why this session needs it.** [Structured outputs and design patterns](/docs/bits/conversational-ai/session-2/structured-outputs-and-design) compares temperature with top_p as response controls.

**Check yourself.**

<details>
<summary><strong>Q.</strong> With p = 0.5 in the same example, how many options stay?</summary>

One, because 0.50 already reaches 0.5.

</details>

### Learning by error

**In simple words.** Training is a loop: guess, measure how wrong the guess is, nudge each parameter in the direction that shrinks the error, repeat. The error measure is the loss. The slope that says which way to nudge and by how much is the gradient, found with a derivative (a rate of change).

**A tiny example.** Model: `prediction = w × x`, with `w = 2`, `x = 3` and target 9. The prediction is 6, the error is -3 and the loss (squared error) is 9. The gradient of the loss with respect to `w` is 2 × (6 - 9) × 3 = -18. With a step size of 0.05, `w` becomes 2 - 0.05 × (-18) = 2.9. The new prediction is 8.7 and the loss falls to 0.09.

**Why this session needs it.** [How an LLM generates, how it is built, and where it fails](/docs/bits/conversational-ai/session-2/generation-training-and-limits) describes pretraining as updating parameters.

**Check yourself.**

<details>
<summary><strong>Q.</strong> In the example, why did `w` go up?</summary>

The prediction was too low, so the gradient was negative, and subtracting a negative step raises `w`.

</details>

### Trees, breadth first and depth first

**In simple words.** A tree is a set of choices that branch, like a family tree or a menu with sub-menus. Breadth first search (BFS) visits everything on one level before going deeper. Depth first search (DFS) follows one branch to the end, then backs up.

**A tiny example.** Root has children A and B. A has A1 and A2. B has B1.

- BFS order: Root, A, B, A1, A2, B1
- DFS order: Root, A, A1, A2, B, B1

**Why this session needs it.** The tree-of-thought and Game of 24 example in [Prompting techniques](/docs/bits/conversational-ai/session-2/prompting-techniques) chooses which reasoning branch to expand.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Which search reaches A1 before B?</summary>

Depth first.

</details>

### JSON and JSON Schema

**In simple words.** JSON writes labelled data as text. A schema is a checklist for it, like a form that says which fields are required and what values are allowed. A program can then accept or reject a reply automatically.

**A tiny example.** The schema says `unit` must be `"C"` or `"F"`:

```json
{"type": "object", "properties": {"unit": {"enum": ["C", "F"]}}, "required": ["unit"]}
```

The reply `{"unit": "C"}` passes. `{"unit": "kelvin"}` and `{}` both fail.

**Why this session needs it.** [Structured outputs and design patterns](/docs/bits/conversational-ai/session-2/structured-outputs-and-design) uses schemas as the contract between the model and the application.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Why does `{}` fail the schema?</summary>

The required field `unit` is missing.

</details>

## Words you will meet in this session

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Self attention | Each token looks at the others in its own sequence | "bank" looks at "river" |
| Query, key, value | What I look for, what I offer, what I hand over | The query of "bank" matches the key of "river" |
| Multi-head attention | Several attention heads in parallel | 4 heads of width 16 for a vector of 64 |
| Causal mask | Hides future tokens | When "I" is processed, "love" is blocked |
| Autoregressive | One token at a time, feeding its output back in | "I", then "love", then "cats" |
| Greedy decoding | Always take the most probable token | Always "from" |
| Foundation model | Pretrained only; completes text | Does not follow orders |
| Few-shot | Two or more examples inside the prompt | Three labelled reviews |
| Chain-of-thought | Step-by-step reasoning in the answer | "Let's think step by step" |
| Constrained sampling | Only legal tokens are allowed | Only positive, negative or neutral |

## Quick self-test

<details>
<summary><strong>Q1.</strong> Dot product of `[1, 3]` and `[2, 2]`?</summary>

1 × 2 + 3 × 2 = 8.

</details>

<details>
<summary><strong>Q2.</strong> Do softmax outputs always sum to 1?</summary>

Yes, that is the point of dividing by the total.

</details>

<details>
<summary><strong>Q3.</strong> What does top_p = 0.75 keep for probabilities 0.5, 0.3, 0.2?</summary>

The first two (running total 0.8 passes 0.75).

</details>

<details>
<summary><strong>Q4.</strong> What does greedy decoding do?</summary>

Always picks the highest-probability token.

</details>

<details>
<summary><strong>Q5.</strong> What is a loss?</summary>

A number measuring how wrong the prediction is; training tries to shrink it.

</details>

<details>
<summary><strong>Q6.</strong> Why is a causal mask needed when generating?</summary>

While generating, the future tokens do not exist yet, so each token may use only earlier ones.

</details>

## Start here

- First chapter: [Transformer architecture](/docs/bits/conversational-ai/session-2/transformer-architecture).
- Revision sheet for the whole session: [Session 2 cheatsheet](/docs/bits/conversational-ai/session-2/cheatsheet).
