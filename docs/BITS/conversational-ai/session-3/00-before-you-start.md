---
id: bits-conv-s3-prereqs
title: "Before you start: memory, architecture, model choice and cost"
sidebar_label: "0 · Before you start"
sidebar_position: 0
slug: /bits/conversational-ai/session-3/before-you-start
description: "Plain-language background on session stores, bytes and number formats, growth rates, percentiles, break-even and safe retries, plus a refresher of sessions 1 and 2."
tags: [bits, prerequisites]
---

**In one line.** This page explains, in simple words, the everyday ideas behind session 3: how a chat keeps state, how big a model is in memory, and how latency and cost are counted.

:::tip Before you start
Reading time: about 20 minutes. Sessions 1 and 2 should be done.

After this page you can:
- estimate a model's memory from its parameter count and number format;
- say why doubling the text can quadruple the work;
- read an average, a P99 and a break-even point.
:::

:::note Added for this site
The background here is added to support the session. It is not class material.
:::

## What the session builds on

```mermaid
flowchart LR
  A["Sessions 1 and 2<br/>context window, stateless,<br/>attention, generation"] --> C1["State and memory<br/>chapters 1 and 2"]
  K["Session IDs and<br/>key-value stores"] --> C1
  B["Bytes and number formats"] --> C3["Choosing models<br/>chapter 3"]
  Q["Linear versus quadratic growth"] --> C3
  A --> C3
  C3 --> C4["Serving, cost, reliability<br/>chapter 4"]
  P["Averages and percentiles"] --> C4
  BE["Break-even and discounts"] --> C4
  R["Retries and safe repeats"] --> C4
```

| Prerequisite | One line | Where it is taught |
| --- | --- | --- |
| Context window and statelessness | The model sees only what each call carries | [Session 1](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows) |
| Attention and next-token generation | Tokens look at earlier tokens; output is built one token at a time | [Session 2](/docs/bits/conversational-ai/session-2/transformer-architecture) |
| Session IDs and stores | A label that finds your saved data | General background |
| Bytes and number formats | Fewer bits per number means less memory | General background |
| Linear versus quadratic growth | Some costs grow with the square of the size | General background |
| Averages and percentiles | A mean hides rare slow cases; P99 shows them | General background |
| Break-even and discounts | Where a fixed cost beats a per-use price | General background |
| Retries and safe repeats | Resending a request must not repeat its effect | General background |

### What sessions 1 and 2 gave you

**In simple words.** The context window is the number of tokens (text chunks) a model can see in one call. The model is stateless, so anything it should remember must be sent again each time. It writes one token at a time, each chosen from probabilities over the next token.

**A tiny example.** In a 10-turn chat the application sends turn 1 to turn 10 in the call for turn 10. If the window held only 6 turns, turns 1 to 4 would not fit and the model could not use them.

**Why this session needs it.** [Conversation state, context and memory](/docs/bits/conversational-ai/session-3/conversation-state-and-memory) is about deciding what goes into that limited window; the ideas come from [Building blocks](/docs/bits/conversational-ai/session-1/building-blocks-and-llm-limits) and [How an LLM generates](/docs/bits/conversational-ai/session-2/generation-training-and-limits).

**Check yourself.**

<details>
<summary><strong>Q.</strong> Why does the model not remember turn 1 by itself?</summary>

It is stateless: only what the current call carries is visible to it.

</details>

### Attention and next-token generation

**In simple words.** In attention, each token scores every earlier token with a dot product (multiply in pairs, add up) and then blends their information by those scores. A decoder generates left to right and never looks ahead. So every new token needs the earlier tokens' work again, which is why caching comes up later.

**A tiny example.** Writing "I love cats": to write "cats" the model uses "I" and "love"; to write the token after that, it uses all three. The earlier tokens stay the same, only one new token is added.

**Why this session needs it.** [Choosing models](/docs/bits/conversational-ai/session-3/choosing-models) compares attention variants, and [Running models](/docs/bits/conversational-ai/session-3/serving-cost-and-reliability) stores earlier keys and values to avoid recomputing them. See [Transformer architecture](/docs/bits/conversational-ai/session-2/transformer-architecture) for the full account.

**Check yourself.**

<details>
<summary><strong>Q.</strong> When a new token is added, do earlier tokens change?</summary>

No. That is what makes it worth saving their work.

</details>

### Session IDs and key-value stores

**In simple words.** A key-value store is a cloakroom: hand over a ticket (the key) and receive your coat (the value). A web service gives each conversation a session ID, which is that ticket. Because the model forgets, the application uses the ID to load the saved state before each turn.

**A tiny example.** A Python dictionary acts as the store:

```python
store = {"s42": {"destination": "Delhi", "origin": None}}
store["s42"]["origin"] = "Chennai"
print(store["s42"])
```

This prints `{'destination': 'Delhi', 'origin': 'Chennai'}`. The next message, "From Chennai", fills the empty field of session `s42` and touches no other session.

**Why this session needs it.** [Conversation state, context and memory](/docs/bits/conversational-ai/session-3/conversation-state-and-memory) fills slots in saved state, and [Context assembly and architecture](/docs/bits/conversational-ai/session-3/context-assembly-and-architecture) loads state by session ID each turn.

**Check yourself.**

<details>
<summary><strong>Q.</strong> What happens without a session ID?</summary>

Every turn would look like a brand-new conversation with empty state.

</details>

### Bits, bytes and number formats

**In simple words.** A bit is a single 0 or 1. Eight bits make a byte. A model's weights are numbers, and each number takes a fixed count of bits to store. Fewer bits means less memory but a coarser number, like rounding prices to whole rupees.

**A tiny example.** A model with 7 billion weights:

| Format | Bytes per weight | Memory |
| --- | --- | --- |
| 32-bit | 4 | 28 GB |
| 16-bit | 2 | 14 GB |
| 8-bit | 1 | 7 GB |
| 4-bit | 0.5 | 3.5 GB |

In words: memory is the number of weights times the bytes per weight.

**Why this session needs it.** The floating point and quantization sections of [Choosing models](/docs/bits/conversational-ai/session-3/choosing-models) shrink models this way, and the GPU memory estimate in [Running models](/docs/bits/conversational-ai/session-3/serving-cost-and-reliability) starts from it.

**Check yourself.**

<details>
<summary><strong>Q.</strong> How much memory do 10 billion weights need at 8 bits each?</summary>

10 billion bytes, which is 10 GB.

</details>

### Linear versus quadratic growth

**In simple words.** If work grows linearly, twice the input means twice the work. If it grows quadratically, twice the input means four times the work, because every item is paired with every other item. Handshakes in a room are the usual picture: double the guests and the handshakes roughly quadruple.

**A tiny example.** Attention compares each of n tokens with all n tokens, so the work is about n × n. For 1,000 tokens that is 1,000,000 pairs. For 2,000 tokens it is 4,000,000 pairs, four times as many. A method that carries a fixed-size summary instead grows by 2 times.

**Why this session needs it.** The quadratic complexity and state space model sections of [Choosing models](/docs/bits/conversational-ai/session-3/choosing-models) turn on this difference.

**Check yourself.**

<details>
<summary><strong>Q.</strong> What happens to quadratic work when the input triples?</summary>

It grows nine times (3 × 3).

</details>

### Averages and percentiles

**In simple words.** An average adds everything and divides by the count, so a few very slow cases can hide. A percentile sorts the results and reads off a position: P50 is the middle value, P99 is the value that 99 out of 100 requests stay under. Users who meet the slow tail notice it.

**A tiny example.** Take 100 requests, where 98 take 1 second and 2 take 10 seconds. The average is (98 × 1 + 2 × 10) / 100 = 1.18 seconds and P50 is 1 second, which looks fine. P99 is 10 seconds, so one request in fifty is painfully slow.

**Why this session needs it.** The latency section of [Running models](/docs/bits/conversational-ai/session-3/serving-cost-and-reliability) reports P50 and P99 for streamed responses.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Which number exposes the slow requests: average or P99?</summary>

P99, because the average is dragged only slightly.

</details>

### Break-even and discounts

**In simple words.** Break-even is the volume at which two ways of paying cost the same. A taxi charges per trip; your own car has a fixed monthly cost and cheap trips. Below the break-even point the taxi is cheaper, above it your car wins. A discount of 90% means you pay 10% of the price.

**A tiny example.** Round numbers, made up for illustration: an API charges \$2 per 1M tokens, and running your own server costs \$100 a month (extra running cost ignored). Break-even is 100 / 2 = 50M tokens a month. At 80M tokens the API costs \$160 against \$100. A cached read at 90% off turns \$2.50 per 1M into \$0.25 per 1M.

**Why this session needs it.** The prompt caching, routing and self-hosting break-even sections of [Running models](/docs/bits/conversational-ai/session-3/serving-cost-and-reliability) use these ideas.

**Check yourself.**

<details>
<summary><strong>Q.</strong> With the numbers above, what does 20M tokens a month cost on the API?</summary>

20 × \$2 = \$40, which is cheaper than \$100 self-hosted.

</details>

### Retries and safe repeats

**In simple words.** Networks fail at random, so programs try again. A retry should wait a little longer each time (back-off), for example 1, 2 then 4 seconds. An action is idempotent when doing it twice has the same effect as doing it once. Think of a lift button: pressing it twice does not call two lifts.

**A tiny example.** A payment of 500 has the request ID `pay-881`. The first arrival charges the account, taking the balance from 1,000 to 500. A retry with the same ID finds the ID already used, charges nothing and returns the same receipt. The balance stays 500. Three retries with 1, 2 and 4 second waits add 7 seconds.

**Why this session needs it.** The reliability and case study sections of [Running models](/docs/bits/conversational-ai/session-3/serving-cost-and-reliability) require safe repeats.

**Check yourself.**

<details>
<summary><strong>Q.</strong> Why is a blind retry of a card charge dangerous?</summary>

If the first attempt had succeeded, the card is charged twice.

</details>

## Words you will meet in this session

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Slot | A field the task needs filled | destination, date, tickets |
| Conversation state | What the application keeps for the session | History plus slots |
| Rolling summary | A short running summary of the history | 400 tokens however long the chat |
| Orchestrator, router | The layer that picks the next step; a step that picks a flow or model | A billing question goes to the billing path |
| Mixture of experts | Many experts; a router picks a few per token | 256 experts, 8 picked |
| Active parameters | Weights that run for one token | 37B of 671B |
| Quantization | Storing weights in fewer bits | 70B in INT8 is 70 GB |
| KV cache | Saved keys and values of earlier tokens | 1.07 GB for Llama 2 7B at 2K context |
| Prefill, decode | Process the input at once; then one new token per step | A long prompt lengthens prefill |
| Circuit breaker | Stops calling a dependency that keeps failing | A dead payment tool is skipped |

## Quick self-test

<details>
<summary><strong>Q1.</strong> What is a session ID for?</summary>

Finding the saved state of one conversation.

</details>

<details>
<summary><strong>Q2.</strong> How much memory do 7 billion weights need at 4 bits each?</summary>

3.5 GB.

</details>

<details>
<summary><strong>Q3.</strong> Quadratic work: input goes from 500 to 1,000 tokens. How many times more work?</summary>

Four times.

</details>

<details>
<summary><strong>Q4.</strong> What is P99?</summary>

The latency that 99% of requests stay under.

</details>

<details>
<summary><strong>Q5.</strong> What does idempotent mean?</summary>

Doing it twice has the same effect as doing it once.

</details>

<details>
<summary><strong>Q6.</strong> What is the difference between prefill and decode?</summary>

Prefill processes all input tokens at once; decode produces one new token per step.

</details>

<details>
<summary><strong>Q7.</strong> What does "37B active of 671B" mean?</summary>

Only 37 billion weights run for each token; the rest sit idle for that token.

</details>

## Start here

- First chapter: [Conversation state, context and memory](/docs/bits/conversational-ai/session-3/conversation-state-and-memory).
- Revision sheet for the whole session: [Session 3 cheatsheet](/docs/bits/conversational-ai/session-3/cheatsheet).
