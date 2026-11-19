---
id: bits-conv-s1-prereqs
title: "Before you start: from chatbots to agents, tokens and context"
sidebar_label: "0 · Before you start"
sidebar_position: 0
slug: /bits/conversational-ai/session-1/before-you-start
description: "Plain-language background on models, text as numbers, JSON, APIs, statelessness and token costs, so session 1 holds no surprises."
tags: [bits, prerequisites]
---

**In one line.** This page explains, in simple words, the small ideas that session 1 takes for granted, so you can read its chapters without stopping to look things up.

:::tip Before you start
Reading time: about 20 minutes. No earlier session is needed.

After this page you can:
- explain what a model, a parameter and a token ID are in everyday words;
- read a small piece of JSON and a Python dictionary;
- say why a model "forgets" between calls and what a call costs.
:::

:::note Added for this site
The background here is added to support the session. It is not class material.
:::

## What the session builds on

```mermaid
flowchart LR
  A["A model is a learned function"] --> E["Agents and tool calls<br/>chapters 2 to 4"]
  B["Text as numbers"] --> G["Tokenization and embeddings<br/>chapter 6"]
  C["Lists of numbers<br/>and lookup tables"] --> G
  D["JSON and dictionaries"] --> E
  F["HTTP APIs and keys"] --> E
  H["Stateless calls"] --> E
  I["Cost per million tokens"] --> G
  E --> J["Protocols and production<br/>chapter 5"]
```

| Prerequisite | One line | Where it is taught |
| --- | --- | --- |
| A model is a learned function | Numbers learned from examples turn an input into an output | General background |
| Text as numbers | Computers store every character as a number | General background |
| Lists and lookup tables | A vector is a list of numbers; a table holds one row per item | General background |
| JSON and dictionaries | Labelled data written as text | General background |
| HTTP APIs and keys | One program asks another over the network, with a secret pass | General background |
| Stateless calls | A server forgets you the moment it answers | General background |
| Cost per million tokens | A bill is a count times a price | General background |

### A model is a learned function

**In simple words.** A function takes an input and gives an output, like a vending machine: press B3, get crisps. A model is a function whose inner settings were not typed in by a person. They were adjusted by showing the model many examples. Those settings are called parameters (or weights).

**A tiny example.** Suppose the examples are sizes and prices: 1 gives 3, 2 gives 6, 3 gives 9. A model with one parameter `w` and the rule `price = w × size` ends up with `w = 3`. Ask it about size 5 and it answers 5 × 3 = 15, although it never saw 5. A large language model is the same idea with billions of parameters.

**Why this session needs it.** [What is conversational AI](/docs/bits/conversational-ai/session-1/what-is-conversational-ai) and [Building blocks](/docs/bits/conversational-ai/session-1/building-blocks-and-llm-limits) talk about LLMs having learned from data and having limits.

**Check yourself.**

<details>
<summary><strong>Q.</strong> In the price example, what is the parameter?</summary>

The number `w` (equal to 3). It was learned from the examples, not typed in as a fact.

</details>

### Text as numbers

**In simple words.** A computer cannot store a letter, only a number. So every character has an agreed code number, like a locker number for each letter. A model goes one step further and gives numbers to whole chunks of text.

**A tiny example.** The word `hug` has three characters. In the standard character table (Unicode, a worldwide list of character codes) they are 104, 117 and 103. A tokenizer, which chops text into chunks, might instead give `hug` the single ID 7. Either way the model only ever sees numbers.

```python
print([ord(c) for c in "hug"])
```

This prints `[104, 117, 103]`.

**Why this session needs it.** [Tokenization and context windows](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows) builds a vocabulary and token IDs from this idea.

**Check yourself.**

<details>
<summary><strong>Q.</strong> What does the model receive when you type "hug"?</summary>

A list of numbers (token IDs), never the letters themselves.

</details>

### Lists of numbers and lookup tables

**In simple words.** A vector is just a list of numbers, like the coordinates (3, 4) of a spot on a map. A table (a matrix) stacks several such lists, one per row, like a hotel board with one row per room. To look something up, you jump to its row number.

**A tiny example.** A table of three tokens, each described by two numbers:

| Row | Numbers |
| --- | --- |
| 0 | 0.1, 0.9 |
| 1 | 0.4, 0.2 |
| 2 | 0.7, 0.5 |

Looking up row 1 gives the list `[0.4, 0.2]`. That is all an embedding lookup does: token ID in, one row of numbers out.

**Why this session needs it.** The "static embedding" section of [Tokenization and context windows](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows) uses exactly this table.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Using the table above, what do you get for token ID 2?</summary>

The row `[0.7, 0.5]`.

</details>

### JSON and dictionaries

**In simple words.** JSON is a way of writing labelled information as plain text, like a form with field names and answers. A Python dictionary is the same thing inside a program: a set of labels (keys) and what they point to (values). Programs trade JSON because both sides can read it.

**A tiny example.** A request to run a weather function:

```json
{"name": "get_weather", "arguments": {"city": "Mumbai"}}
```

The label `name` points to the text `get_weather`. The label `arguments` points to a smaller form holding `city`. In Python the same data is `{"name": "get_weather", "arguments": {"city": "Mumbai"}}`, and `call["arguments"]["city"]` is `"Mumbai"`.

**Why this session needs it.** [Hands-on: a simple conversational agent](/docs/bits/conversational-ai/session-1/weather-agent-hands-on) describes tools and tool calls as JSON.

**Check yourself.**

<details>
<summary><strong>Q.</strong> In the example, how do you reach "Mumbai"?</summary>

Go to `arguments`, then to `city`.

</details>

### HTTP requests, APIs and API keys

**In simple words.** An API (application programming interface) is a restaurant menu for programs: you may order only what is listed. An HTTP request is the order slip you hand over, and the response is the plate that comes back. An API key is a secret pass, like a membership card, that tells the kitchen who is ordering and whom to bill.

**A tiny example.** An order slip and its reply (the numbers here are made up for illustration):

```text
GET /weather?city=Mumbai
reply: {"temperature_c": 31}
```

`GET` means "give me something". `city=Mumbai` is the detail of the order. Keep an API key out of shared code, because anyone holding it can order on your bill.

**Why this session needs it.** The weather agent in [Hands-on: a simple conversational agent](/docs/bits/conversational-ai/session-1/weather-agent-hands-on) calls an outside API, and [Protocols and production](/docs/bits/conversational-ai/session-1/protocols-and-production) is about how agents agree on such messages.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Why is an API key like a membership card?</summary>

It identifies you to the service and your usage is billed to you, so it must stay private.

</details>

### Stateless calls

**In simple words.** Imagine a waiter with no memory who forgets you the moment he walks away. Each time you call him, you must repeat everything. A stateless service works like that: it keeps nothing between calls. A chat that seems to remember you only does so because the application resends the earlier messages.

**A tiny example.** Call 1 sends `["My name is Asha"]`. Call 2 sends only `["What is my name?"]`, and the model cannot answer. Call 2 sent as `["My name is Asha", "What is my name?"]` works, because the history travelled with it.

**Why this session needs it.** [Building blocks: components, LLMs and their limits](/docs/bits/conversational-ai/session-1/building-blocks-and-llm-limits) explains that LLMs are stateless and why memory has to be built around them.

**Check yourself.**

<details>
<summary><strong>Q.</strong> A new chat window knows nothing about your last chat. Why?</summary>

Nothing is stored in the model; only what the application sends in the current call exists for it.

</details>

### Cost per million tokens

**In simple words.** A bill is a count multiplied by a price, like a taxi fare: distance times rate. Language models count tokens (chunks of text) and quote a price for every million of them. Tokens you send and tokens the model writes are priced separately.

**A tiny example.** Use the course prices of \$2.50 per 1M input tokens and \$10 per 1M output tokens. A call with 2,000 input and 500 output tokens costs:

- input: 2,000 / 1,000,000 × 2.50 = \$0.005
- output: 500 / 1,000,000 × 10 = \$0.005
- total: \$0.01

In words: divide the count by a million, then multiply by the price.

**Why this session needs it.** The token economics example in [Tokenization and context windows](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows) uses this arithmetic.

**Check yourself.**

<details>
<summary><strong>Q.</strong> What do 4,000 input tokens cost at \$2.50 per 1M?</summary>

4,000 / 1,000,000 × 2.50 = \$0.01.

</details>

## Words you will meet in this session

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Turn | One user query plus one response | "Block my card" and "Done" |
| Intent, entity | What the user wants; the thing it applies to | Intent: block a card. Entity: credit card |
| Agent | An LLM that plans, acts, observes and revises | A bot that tries three cities until it finds stock |
| RAG | Fetching relevant text, then answering from it | An HR bot reading the policy file |
| Tool call | The model asks for an outside function to run | `get_weather` with `city` |
| Hallucination | A confident answer that is false | A made-up fact stated without doubt |
| Guardrail | A check that limits bad behaviour at one stage | Blocking a prompt injection at the input |
| MCP, A2A | Standard ways to reach tools and data, and for agents to talk to agents | One interface to a database and a file |
| Token, vocabulary | The unit the model reads; the set of all units it knows | `ug`, `hug` |
| Context window | The tokens the model can see at once | 128K, 200K, 1M |

## Quick self-test

<details>
<summary><strong>Q1.</strong> What is a parameter?</summary>

A number inside a model that was adjusted by training on examples.

</details>

<details>
<summary><strong>Q2.</strong> What is the vector for row 0 of the lookup table above?</summary>

`[0.1, 0.9]`.

</details>

<details>
<summary><strong>Q3.</strong> Why does a chatbot resend earlier messages on each call?</summary>

The model is stateless, so history only exists if the application sends it again.

</details>

<details>
<summary><strong>Q4.</strong> What would 500 output tokens cost at \$10 per 1M?</summary>

\$0.005.

</details>

<details>
<summary><strong>Q5.</strong> What is the difference between an intent and an entity?</summary>

The intent is what the user wants; the entity is the thing it applies to.

</details>

<details>
<summary><strong>Q6.</strong> What does a tool call look like as data?</summary>

A JSON object with a function name and its arguments.

</details>

## Start here

- First chapter: [What is conversational AI](/docs/bits/conversational-ai/session-1/what-is-conversational-ai).
- Revision sheet for the whole session: [Session 1 cheatsheet](/docs/bits/conversational-ai/session-1/cheatsheet).
