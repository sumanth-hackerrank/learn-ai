---
id: bits-conv-s2-prompting
title: "Prompting techniques: structure, examples and reasoning"
sidebar_label: "3 · Prompting techniques"
sidebar_position: 3
slug: /bits/conversational-ai/session-2/prompting-techniques
description: "Prompt engineering from basic and instruction prompts to the structure framework, in-context learning, chain-of-thought, tree-of-thought and automatic prompt engineering."
tags: [bits, conversational-ai]
---

import Infographic from '@site/src/components/Infographic';

**In one line.** Prompt engineering steers an LLM toward the output you want by designing its input (instructions, context, format, examples and reasoning steps) without changing a single weight.

:::tip Before you start
- You should know how a model generates the next token: see [Generation, training and limits](/docs/bits/conversational-ai/session-2/generation-training-and-limits).
- You should know what a token and a context window are: see [Tokenization and context windows](/docs/bits/conversational-ai/session-1/tokenization-and-context-windows).
- Reading time about 55 minutes, plus 5 minutes to run the three offline demos.
- After this chapter you can write a prompt with persona, instruction, context, format, audience and tone, choose between zero-, one- and few-shot, add step-by-step reasoning, explain tree-of-thought and APE, pick a technique for a task, and check a Game of 24 answer by brute force.
:::

## In brief

- **Prompt engineering** is designing the input so the model produces the output you actually want. It is immediate, needs no retraining, works with any LLM and is cheap.
- **A basic prompt** has no instruction ("The sky is"), so the model only continues the text.
- **An instruction prompt** has an instruction (what to do) and data (what to apply it to), like a sentiment task on "This is a great movie".
- **The structure framework** is a standard recipe: persona, style and tone, error handling, content and output format. Its goal is clarity, consistency and control.
- **Examples beat descriptions**: instead of describing a task, show the model one or a few worked cases (one-shot, few-shot).
- **Choosing a technique**: zero-shot for simple tasks, few-shot for formats, chain-of-thought for multi-step reasoning, tree-of-thought for search and planning, APE when the wording is unclear. Cost and latency decide.
- **Reasoning prompts** make the model write its steps (chain-of-thought) or explore several paths (tree-of-thought). Everyday example: a student who shows the working gets the sum right more often than one who blurts out a number.

## Words you will meet

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Prompt | The input text given to the model | "The sky is" |
| System prompt / user prompt | Instructions set by the builder versus text typed by the user | Persona and fallback in the system prompt, the question in the user prompt |
| Reasoning model | A model made to think before it answers | "Think before you speak" |
| BFS / DFS | Search orders over a tree: level by level, or one branch deep | Choosing which Game of 24 thought to expand |
| Instruction | What the model should do | "Classify the text into negative or positive" |
| Data | What the instruction is applied to | "This is a great movie" |
| Persona (priming) | The role the model is told to play | "You are a financial analyst" |
| Fallback (error handling) | What to say when the request is out of scope | "Politely decline" |
| In-context learning | Teaching the task by examples inside the prompt | Gigamuru and screeg sentences |
| Zero-, one-, few-shot | No example, one example, two or more examples | Sentiment with 0, 1 or 3 labelled reviews |
| Chain-of-thought (CoT) | Showing or asking for step-by-step reasoning | "Let's think step by step" |
| Tree-of-thought (ToT) | Exploring and pruning several reasoning paths | Game of 24 |
| Chat template | The special tokens that wrap each message | the markers user and end, each written between angle brackets and pipes |
| APE | Automatic Prompt Engineer: an LLM writes and scores prompts | Pick the best of 10 candidate instructions |

## Prompt engineering

- **Prompt engineering** means designing the input given to an LLM so that it produces the output we actually want, the desired output.
- **Why it matters**
  - Immediate: there is no retraining.
  - It works with any LLM.
  - Low cost.
- **Challenges**
  - You should know how to prompt.
  - It needs experimentation, prompts may not transfer across tasks or models, and the result is bounded by what the model can do.
- **The levers**: clear instructions, relevant context, output format, few-shot examples and step-by-step reasoning. The sections below take each in turn.
- **No weight update**: prompting never touches the model, unlike training and fine-tuning.

## Basic prompting

- **A basic prompt** can be just three words: "The sky is". It is not a query.
- **The LLM generates some output**: "The sky is blue."
- **There is literally no instruction.** Nobody says "answer this" or "fill in the blank", so the LLM completes the sentence. That is text completion.
- **From those three words only**, the model generates the next word, "blue".
- **At its core an LLM is a text-prediction machine.** Based on the input, the prompt, it predicts the words that might follow it.
- **A prompt does not need to be more than a few words.** It can be a question, a statement or an instruction.
- **Without any instruction the model is simply completing text.**

<Infographic src="/img/bits-conv/s2-prompting-basic.png" alt="A basic prompt 'The sky is' goes into an LLM and the generated text is 'blue.'" caption="Input at the top, the LLM in the middle, generated text at the bottom." />

- **Reading the figure**: the blue box is the input, the pink box is the model, and the grey box is the generated continuation.

## Instruction-based prompting

- **Give an instruction**, for example "fill in the blank", and then give "The sky is" and the model fills it.
- **A second example**: the instruction is "classify the text into negative or positive", and the query is "This is a great movie". This kind of prompt is an instruction prompt.
- **You give the instruction very clearly.** The definition holds: designing the input prompt to steer an LLM toward the desired output. Here the desired output is the sentiment of that sentence.
- **Instruction-based prompting** asks the LLM to answer a question or perform a specific task.
- **Two parts**: the **instruction** is what to do, and the **data** is what to apply it to.

<Infographic src="/img/bits-conv/s2-prompting-instruction.png" alt="An instruction prompt with an instruction box (classify the text into negative or positive), a data box (This is a great movie) and the LLM output 'The text is positive.'" caption="Green is the instruction, blue is the data, and the output is at the bottom." />

- **Reading the figure**: the instruction and data are sent together, and the output states the sentiment.

## Prompt structure framework

- **This is advanced prompt engineering.** A prompt structure framework is essentially a standard recipe for writing prompts, so the LLM knows:
  - who it should behave as;
  - how it should respond;
  - what information it should use;
  - what to do when it cannot answer (error handling);
  - what output format to use.
- **Output format**: you can ask for a paragraph, bullets or a table.

| Part | What it sets |
| --- | --- |
| Priming (persona) | Define the LLM's role |
| Style and tone | Clarity, language level and tone |
| Error handling | How to decline out-of-scope requests |
| Content | The query, examples and data, static, dynamic or both |
| Output format | The structure the application expects (bullets, table, JSON) |

### Persona

- **Tell the LLM its role**: you are a research assistant, a storyteller, a summariser.
- **Set the persona**: "Act as an experienced ML architect", "act as an experienced Python coder".
- **You are instructing the LLM** that it should act like this.

### Style and tone

- **Tell it the style.** Suppose you have a financial document to describe to a non-financial reader. Tell the model what kind of language to use.
- **A storyteller example**: if you want the LLM to write a story, say "you are a storyteller for a five-year-old".
  - Use simple words.
  - The tone should be soft and funny, because it is a story for a small child.
  - Use funny words.

### Error handling (fallback)

- **Say how to decline** an out-of-scope request. This is a fallback mechanism.
- **Say how to respond** when it does not have the information: "I do not have the information about that."

### Content

- **Content matters** because it is very important whenever we build any conversational system.
- **The LLM can understand natural language and generate it.** In what format it generates is in our hands.

### Output format

- **Choose the format**: JSON, bullets or a table.
- **If you are building an AI application**, the output is given to another component, and you want it in a standard structured format such as JSON.

### Why use a framework

- **The goal is clarity, consistency and control.**
- **Without it** LLMs are very good at hallucination and their output is highly unpredictable. The structure controls how the response is generated.

### A worked example: financial analyst

- **Persona (priming)**: "You are a financial analyst."
  - You set a goal for the LLM: behave like this.
  - LLMs are very good at reasoning and have a very wide span of knowledge, so you set the role: act only as a financial analyst.
- **Style and tone**: use clear, concise language and avoid financial jargon. Explain concepts for a non-expert. Keep a formal, objective tone.
- **Error handling (fallback)**: if the request is unrelated to quarterly earnings reports, politely decline and say it is outside your expertise.
- **Output format**: a summary.
- **Content**: the user asks, "Can you summarise the main points of Apple's Q3 2024 earnings report and explain its significance?" The answer must follow the structure above.

```text
Priming: You are a financial analyst specializing in summarizing quarterly earnings reports for technology companies.
Style and tone: Use clear, concise language and avoid financial jargon. Explain concepts for a non-expert. Keep a formal, objective tone.
Error handling: If a request is unrelated to quarterly earnings reports, politely decline and say it is outside your expertise.
Output format: Format your answer as: Summary: <your response>
Content (user): Can you summarize the main points of Apple's Q3 2024 earnings report and explain its significance?
```

- **How to use this as an end user**: a hands-on notebook was prepared covering different prompting techniques. It is self-explanatory and covers the various prompt structures. The notebook section below follows it.
- **Course note**: there is no class the next week, so go through the notebook in that time.

## In-context learning (start)

- **The tagline**: actions speak louder than words.
- **Instead of instructing** "do this, perform like this", give an example: this is the input, this is the output, this is the input, this is the output.
- **Instead of describing the task, demonstrate it.** Show the demonstration to the model; do not just instruct it.
- **Shots**: zero-shot is the basic one (no example). One-shot and few-shot come under this idea.
- **The shot counts continue below**: zero-shot, one-shot and few-shot, with the figure, follow in the continuation of this topic.

**A reader would ask: my rule-based chatbot calls a tool correctly, but when I ask about "call drop" it gives a general answer. Why?**

- **The question was raised at the end of the class** (a rule-based chatbot, pattern matching on keywords, tool invoked inside the application).
- **It was not answered in class**: it was postponed to a one-to-one conversation outside the session.
- **Useful hint from this chapter**: a pure pattern match has no fallback. A prompt with a persona, a fallback rule and a format, as above, is the usual way to handle a question outside the patterns.


## Where the rest of this part goes

- **Still to cover in this part**: what chain-of-thought and tree-of-thought are, and the automatic prompt engineer (APE).
- **After that**: how to control the responses LLMs generate, which is a very important idea when building a conversation system. That means getting structured outputs: why we need them, how to control the response, temperature and top-p again, JSON, a schema, validation and constrained generation, shown with one of the available APIs.
- **Then**: the design patterns for conversation systems, what exists already and how to adapt each one to the requirement.

```mermaid
flowchart LR
    A["Prompt basics<br/>structure, in-context learning"] --> B["Reasoning prompts<br/>chain-of-thought, tree-of-thought"]
    B --> C["Automatic prompt<br/>engineer (APE)"]
    C --> D["Choosing a technique"]
    D --> E["Structured outputs<br/>and control"]
    E --> F["Design patterns"]
```

**Roadmap of the rest of the part.**

## Recap: basic and instruction prompts

- **A basic prompt has no instruction.** "The sky is" is a query, and the query itself is the prompt.
- **The LLM completes the sentence**, because an LLM is built to predict the next word in the sequence: "The sky is blue."
- **An instruction prompt** says "classify the text into negative or positive": we want the sentiment of a paragraph or a sentence, and the model returns it.
- **It has data and an instruction**, so it is called instruction-based prompting.

## Prompt structure: system prompt and user prompt

- **You rarely see the prompt structure framework**, because it works behind the screen. When you build a chatbot on an LLM, you define how the model should act.
- **What you can set**
  - A persona for the LLM, for example "you are a researcher".
  - The style and tone: a funny text, a text for a kid, a text for a doctor.
  - The language level and the clarity.
  - How to handle the fallback, for example when the model does not know the answer.
- **System prompt or user prompt**: in the instruction example above, the user gives the instruction and the user gives the data. That is the user prompt, and the user can set these things in it.
  - If you talk to an existing chatbot, the system can also set them in the background. It is our choice.
  - Even when you converse with Claude, ChatGPT or Gemini, you can give the chatbot a persona. Error-handling rules generally live on the system side.
  - Style and tone can also sit in a user prompt: you can ask ChatGPT to write a story for a five-year-old and tell it the style and tone.

```mermaid
flowchart TB
    S["System prompt<br/>persona, fallback, format<br/>(set by the builder)"] --> M["LLM"]
    U["User prompt<br/>instruction + data<br/>(typed by the user)"] --> M
    M --> O["Response that follows<br/>both prompts"]
```

**Where each part of the structure usually lives.**

### The financial analyst example, again

- **Priming**: "You are a financial analyst specializing in summarizing quarterly earnings reports for technology companies." This could be a system prompt.
- **Style and tone**: the analyst's report goes to non-financial people in the other parts of the organisation. So use clear, concise language, avoid financial jargon, explain concepts to a non-expert and keep a formal, objective tone.
- **Error handling**: if a request is unrelated to quarterly earnings reports, we tell the model how to answer: politely decline and say it is outside your expertise.
- **Output format**: bullets, a paragraph or point by point. Here: "Format your answer as: Summary: your response."
- **Content**: the user asks, "Can you summarize the main points of Apple's Q3 earnings report and explain its significance?"

```mermaid
flowchart LR
    P["Priming<br/>financial analyst"] --> F["Final prompt"]
    T["Style and tone<br/>plain, formal"] --> F
    E["Error handling<br/>decline politely"] --> F
    O["Output format<br/>Summary: ..."] --> F
    C["Content<br/>user question"] --> F
    F --> L["LLM"]
    L --> R["Summary for a<br/>non-expert reader"]
```

**Course material: the five parts are joined into one prompt.** Each box is one line of the prompt shown earlier.

## In-context learning, continued

- **Why "in context"**: the model has a context window, and we specify the instructions inside it. Whether the prompt is one-shot or few-shot, the examples sit in the context window.
- **The phrase to remember**: actions speak louder than words. Rather than only instructing, give an example.
- **Zero-shot**: the instruction is "classify the text into neutral, negative or positive" and the data is "I think the food was okay." We instruct the model to give the answer, and we want a constrained output: one of neutral, negative or positive.
  - A zero-shot prompt is the same thing as instruction-based prompting.
- **Few-shot**: give a couple of examples, like a model question paper with solutions: this is a query and this should be the answer, another query and its answer, and so on. Then give the real query, "I think the food was okay", and the model predicts the sentiment.
  - Prompting with more than one example is a few-shot prompt.
  - With only one example it is a one-shot prompt.
- **The purpose**: help the model understand the task and answer it.

<Infographic src="/img/bits-conv/s2-prompting-shots.png" alt="Zero-shot, one-shot and few-shot prompts for classifying the sentiment of 'I think the food was okay.'" caption="Left column: zero-shot above, one-shot below. Right column: few-shot with three labelled examples." />

**Course material: zero-, one- and few-shot.**

- **Give the LLM examples** of exactly what you want. Zero-shot: no examples. One-shot: one example. Few-shot: two or more.
- **The figure's task**: classify the text into neutral, negative or positive. The text is "I think the food was okay."
- **Reading the figure**: the one-shot prompt shows one labelled review (alright, Neutral); the few-shot prompt shows three (alright, Neutral; great, Positive; horrible, Negative). All three end with the same unlabelled review and an empty "Sentiment:" for the model to complete.

```mermaid
flowchart LR
    I["Instruction<br/>classify the text"] --> P["Prompt"]
    X["0, 1 or 3 labelled<br/>examples"] --> P
    Q["Query<br/>I think the food was okay."] --> P
    P --> M["LLM"]
    M --> A["Sentiment:<br/>Neutral"]
```

**What goes into a zero-, one- or few-shot prompt.** The examples box is empty for zero-shot.

## Reasoning prompts: chain-of-thought

- **Next goal**: make the LLM a reasoning model.
  - **Reasoning model** means one that understands, interprets and thinks, so it gets reasons before it answers, before it generates the response.
  - Making the model think first is called chain-of-thought prompting.
- **A link to agents**: there is a framework called ReAct, and it is a base for AI agents.
- **The idiom**: think before you speak. Do not give the answer directly.
- **Reasoning is a core component of human intelligence**, and it is often compared to the emergent behaviour of LLMs, which often resembles reasoning.
- **Chain-of-thought prompting** is a technique to improve LLM performance on tasks whose answer needs multiple reasoning steps: arithmetic, logic, symbolic reasoning or common-sense reasoning.
- **In simple terms**: instead of asking the model only for the final answer, encourage it to work through the problem step by step.
  - **Analogy**: in maths they give step marks. We want the model to work step by step instead of giving the answer directly.
- **Technically**: CoT prompting gives the model a sequence of intermediate reasoning steps, which helps it break a complex problem into smaller operations. When we do that, these kinds of errors can be reduced, because a model that jumps straight to the answer misses the steps.

### The standard prompt and the CoT prompt

- **Standard prompting**: the example is "Roger has five tennis balls. He buys two more cans of tennis balls. Each can has three tennis balls. How many tennis balls does he have now?" The example answer is "11".
  - This is one-shot prompting: one model question and answer, plain instruction prompting, and the model is made to answer directly.
- **The new question** needs step-by-step reasoning: "The cafeteria had 23 apples. If they used 20 to make lunch and bought 6 more, how many apples do they have?" The model's output was 27, which is wrong.
  - The right working: 23 minus 20 is 3, then add 6 and you get 9. Step 1 is 23 minus 20 giving 3. Step 2 is adding 6 giving 9.
- **The CoT prompt**: give the steps in the example. Roger had 5 balls. Two cans of three tennis balls each is 6. The original was 5, and 5 plus 6 is 11.
  - We insist that the model shows the step procedure before the answer.
  - Now it works step by step on the cafeteria question. We are asking the model to work the problem step by step. That is chain-of-thought prompting.
  - **We are pulling out the reasoning capability of the model.**

```mermaid
flowchart LR
    subgraph STD["Standard prompting"]
        direction LR
        Q1["Example:<br/>question and answer 11"] --> M1["LLM"]
        M1 --> W["Answer 27<br/>(wrong)"]
    end
    subgraph COT["Chain-of-thought prompting"]
        direction LR
        Q2["Example: question,<br/>steps and answer 11"] --> M2["LLM"]
        M2 --> S1["23 - 20 = 3"]
        S1 --> S2["3 + 6 = 9"]
        S2 --> R["Answer 9<br/>(right)"]
    end
```

**Same cafeteria question, with and without worked steps in the example.**

<Infographic src="/img/bits-conv/s2-prompting-cot.png" alt="Standard prompting gives the answer 27, which is wrong; chain-of-thought prompting shows the working and gives 9" caption="Left: the standard prompt and its wrong answer 27. Right: the same question with a worked example, answered correctly as 9." />

**Course material: chain-of-thought (CoT).**

- **Think before answering**: show worked reasoning in the examples so the model reasons step by step.
- **Helps with** arithmetic, commonsense and symbolic reasoning.
- **Sources**: Wei et al. (2022) and Nye et al. (2021).
- **Reading the figure**: both sides ask about 23 apples. The standard prompt's example gives only "The answer is 11", and the model answers 27, which is wrong. The CoT example spells out the steps (highlighted), so the model writes 23 - 20 = 3, then 3 + 6 = 9.

### Where CoT came from, and zero-shot CoT

- **This is very popular**: it was developed by Wei et al. in 2022, and there is an amplified version called zero-shot chain-of-thought.
- **The standard CoT prompt above is one-shot**: one question with one reasoning step, then the real question.
- **What it showed**: LLMs are already good reasoning models, and this paper demonstrated it.
- **Zero-shot CoT**: we give the question, and there is no model question-and-answer pair. There are no examples. We only add one statement, "Let's think step by step", after the question.
  - It primes the model to write out its reasoning before the answer.
  - This is also a paper (Kojima et al., 2022).
- **The claim made**: they showed empirically that there is no need to go to few-shot or one-shot chain-of-thought, because zero-shot chain-of-thought works better once you insist the model thinks step by step.

:::note Correction
The paper showed that adding "Let's think step by step" to a plain zero-shot prompt improves reasoning a lot without any examples. It did not show that zero-shot CoT always beats few-shot CoT. Worked examples often still help, so test both on your task.
:::

<Infographic src="/img/bits-conv/s2-prompting-zero-shot-cot.png" alt="Zero-shot chain-of-thought: the question, then 'Let's think step-by-step', then a reasoning process ending in the answer 9" caption="Top to bottom: the instruction, the priming phrase, then the model's reasoning and answer." />

**Course material: zero-shot chain-of-thought.**

- **No examples needed.** Adding "Let's think step by step" primes the model to write out its reasoning before the answer.
- **Reading the figure**: the green dotted box is the instruction, the purple one primes the reasoning, and the orange part of the answer is the reasoning the model writes before "The answer is 9".

```mermaid
flowchart LR
    Q["Question"] --> P["Add<br/>Let's think step by step"]
    P --> M["LLM"]
    M --> R["Writes its reasoning<br/>step by step"]
    R --> A["Final answer"]
```

**Zero-shot CoT: one added sentence, no examples.**

## Tree-of-thought: the idea

- **The next technique** in the line of chain-of-thought is tree-of-thought: an extension of CoT designed for complex problems where there may be several possible ways to reach a solution.
- **The question may be explored in multiple ways.** In the diagram there are only two ways at the first level. Dark green and light green mean the thoughts are rated: the feasible solution path is coming. Each node again has two branches, and it keeps going.
  - So the answer is explored in different ways, with different approaches.
- **What the LLM does**
  - It explores multiple reasoning paths.
  - It evaluates the intermediate thoughts: the thoughts are rated.
  - It prunes the weaker ones: where a branch does not give a result, the weak path is pruned.
- **The search strategy** can be breadth-first search or depth-first search, which you may know from algorithms.

:::note Added for this site
Breadth-first search expands every node at one level before moving down. Depth-first search follows one branch as far as it goes before backing up.
:::

### Questions at this point

**A reader would ask: we never gave steps in the first question, so what is the difference between zero-shot, one-shot and zero-shot CoT?**

- **In the standard prompt** we gave the question and the answer, and in the new question we did not insist on step by step. That is why the answer went wrong.
- **In the CoT prompt** we insist: get the answer through steps, do not give a direct answer.
- **Zero-shot** means only the instruction and then the data, and we ask the model to answer.
- **One-shot** means you give one example set: a text and its sentiment. Then you give the query and try to get the answer.
- **In chain-of-thought prompting** there is no need for one complete query and answer set. You only insist on one added line: "let's think step by step".
- **Where it goes**: CoT can be in your user prompt as well.

**A reader would ask: if the model makes a mistake in an intermediate step, does it affect the answer?**

- **Yes, it will affect it.** We have to take control of that.

**A reader would ask: in which scenario do I go for zero-shot or one-shot?**

- **It depends on the requirements.**
- **Everything is a token.** The system prompt is counted as tokens, the user prompt is tokens, and every example you add is tokens.
- **Simple questions, tokens to save**: go for zero-shot.
- **Very complicated questions, a particular type of answer needed, time to spend**: there is no other approach, so go for few-shot prompting.
- **So it is not a single decision.** Check whether you have the luxury of spending the tokens. Cost is the first thing to look at. If it is an open-source model, one-shot or few-shot is also fine.
- **In short**: depending on the complexity of the question, we have to choose the kind of prompting with reason.

### Chain versus tree

- **CoT** follows one road, one single chain.
- **Tree-of-thought**: you come to a junction and there are several possible roads. Explore them one by one, compare them and choose the best one.
- **A scheduling example**: an LLM is asked to solve a difficult scheduling problem. Instead of one reasoning path, a ToT can explore approach A (prioritise constraints), approach B (prioritise deadlines) and approach C (optimise overall cost). It evaluates the partial solutions, rejects the weak paths and continues developing the promising one.
- **Technically**: ToT represents problem solving as a tree of intermediate states, or thoughts. Each node is a possible reasoning step and different branches are alternate solutions.
  - The model generates multiple candidate thoughts, evaluates how good they are or how likely they are to lead to a solution, and searches the tree with breadth-first or depth-first search.
- **A single-prompt ToT-style example**: "I'm trying to solve [problem]. Before giving a final answer, explore at least three different approaches. For each, explain it briefly and evaluate its pros, cons and likelihood of success. Then recommend the best solution." You are asking the model to explore all the ways to get the best one.

```mermaid
flowchart TB
    subgraph CHAIN["Chain-of-thought: one road"]
        direction LR
        C0["Question"] --> C1["Step 1"] --> C2["Step 2"] --> C3["Answer"]
    end
    subgraph TREE["Tree-of-thought: several roads"]
        direction TB
        T0["Problem"] --> TA["Approach A<br/>constraints"]
        T0 --> TB1["Approach B<br/>deadlines"]
        T0 --> TC["Approach C<br/>overall cost"]
        TA --> TX["Rejected"]
        TC --> TX2["Rejected"]
        TB1 --> TS["Promising:<br/>keep developing"]
    end
```

**One road versus a junction with several roads.** Which approach wins depends on the scheduling problem; the picture only shows the shape.

```mermaid
flowchart LR
    G["Generate<br/>candidate thoughts"] --> E["Evaluate<br/>each thought"]
    E --> P["Prune<br/>weak ones"]
    P --> X["Expand<br/>the promising one"]
    X --> G
```

**The ToT loop** (generate, evaluate, prune, expand), repeated until a solution is found.

**Course material: tree-of-thought.** The slide lists the same four points (several reasoning paths as a tree, self-evaluation, pruning, and a BFS or DFS search strategy) and cites Yao et al. (2023).

## Tree-of-thought example: Game of 24

- **The example** comes from the author of the ToT paper (Yao et al.), in his own paper, and is called Game of 24.
- **The problem**: given the four numbers 4, 9, 10 and 13, use each number only once, with the arithmetic operators plus, minus, multiplication and division, to get 24.
- **The constraints**: each number is used only once, and only these operators are allowed. The numbers do not have to be used in the given order: any order is fine.
- **The tree generates thoughts in three steps.**
  - **Thought A**: 13 minus 9 is 4. Initially the set was 4, 9, 10, 13. Since 13 and 9 were used, the leftover numbers are 4 and 10. The new 4 is added to the set, so the remaining set is `{4, 4, 10}`.
  - **Thought B**: pick 10 and 4: 10 minus 4 is 6. The remaining numbers are 9 and 13 plus the new 6, so `{6, 9, 13}`.
  - **Thought C**: 4 plus 9 is 13, so the leftover numbers are 10, 13 and 13: `{10, 13, 13}`. With these numbers there is no promising solution. C does not lead to a possible solution path, so it can be pruned.
- **Evaluate the rest.**
  - **A**: with `{4, 4, 10}`, 10 minus 4 is 6, and 6 times 4 is 24. A sure solution.
  - **B**: with `{6, 9, 13}`, 13 minus 9 is 4, and 6 times 4 is 24. Also sure.
  - **C**: no combination of 10, 13, 13 reaches 24: impossible. Discard C, which is pruning.
- **Expand the promising branch**: B, with new thoughts. It could equally be A.
  - Each partial calculation becomes a node: B1, B2, B3 (and A1, A2 under A). A solution with 4 and 4 was found, and this is how tree-of-thought makes the model work in different directions to reach a promising solution.
- **Expanding B**, `{6, 9, 13}`:
  - **B1**: 13 - 9 = 4, leaving `{6, 4}`, and 6 x 4 = 24, which works.
  - **B2**: 13 + 9 = 22, leaving `{6, 22}`: 28, 16, 132 and so on, which fail.
  - **B3**: 9 - 6 = 3, leaving `{3, 13}`: 16, 10, 39 and so on, which fail.
- **Solution**: (10 - 4) x (13 - 9) = 6 x 4 = 24.
- **Even inside B1 there may be many paths.** How the model picks the numbers (6, 9 and 13), and which operator it chooses (plus, minus, multiplication or division), also matters. We cannot imagine all the combinations by hand, and only the solution path is drawn.
- **Key insight**: ToT loops generate, evaluate, prune, expand.

```mermaid
flowchart TB
    R["Start<br/>4, 9, 10, 13"] --> A["A: 13 - 9 = 4<br/>left 4, 4, 10<br/>sure"]
    R --> B["B: 10 - 4 = 6<br/>left 6, 9, 13<br/>sure"]
    R --> C["C: 4 + 9 = 13<br/>left 10, 13, 13<br/>impossible"]
    C --> X["Pruned"]
    B --> B1["B1: 13 - 9 = 4<br/>left 6, 4<br/>6 x 4 = 24"]
    B --> B2["B2: 13 + 9 = 22<br/>left 6, 22<br/>fails"]
    B --> B3["B3: 9 - 6 = 3<br/>left 3, 13<br/>fails"]
    B1 --> S["Solution<br/>(10 - 4) x (13 - 9) = 24"]
```

**The Game of 24 search tree.** C is pruned, B2 and B3 are dead ends, and B1 is the path to 24.

- **Reported result**: with GPT-4, the authors found that ToT solved 74% of Game of 24 puzzles. The slide adds that standard CoT solved 4% (Yao et al., 2023).
- **The claims are checked below** by a brute-force solver.

```python
from fractions import Fraction
from itertools import permutations

def solve(numbers, target=24):
    start = tuple((Fraction(n), str(n)) for n in numbers)
    found = set()
    def search(items):
        if len(items) == 1:
            if items[0][0] == target:
                found.add(items[0][1])
            return
        for i in range(len(items)):
            for j in range(len(items)):
                if i == j:
                    continue
                (a, ea), (b, eb) = items[i], items[j]
                rest = [items[k] for k in range(len(items)) if k not in (i, j)]
                options = [(a + b, f"({ea} + {eb})"), (a - b, f"({ea} - {eb})"), (a * b, f"({ea} * {eb})")]
                if b != 0:
                    options.append((a / b, f"({ea} / {eb})"))
                for value, expr in options:
                    search(tuple(rest + [(value, expr)]))
    search(start)
    return sorted(found)

solutions = solve([4, 9, 10, 13])
print("distinct expressions:", len(solutions))
for s in solutions[:6]:
    print(s)

def reachable(numbers, target=24):
    return len(solve(numbers, target)) > 0

print("{4,4,10} :", reachable([4, 4, 10]))
print("{6,9,13} :", reachable([6, 9, 13]))
print("{10,13,13}:", reachable([10, 13, 13]))
print("{6,4} :", reachable([6, 4]), "| {6,22}:", reachable([6, 22]), "| {3,13}:", reachable([3, 13]))
print("slide answer found:", "((10 - 4) * (13 - 9))" in solutions)
```

- **Reading the output**
  - Four numbers can reach 24 in 20 distinct bracketed expressions with this solver; the first lines are variants of (10 + 9 - 13) x 4, which is another valid solution besides the slide's.
  - `{4,4,10}` and `{6,9,13}` are `True`, matching the slide's "sure" states A and B.
  - `{10,13,13}` is `False`, matching the slide's "impossible" state C.
  - `{6,4}` is `True`, while `{6,22}` and `{3,13}` are `False`, matching the three expansions B1, B2 and B3.
  - The last line is `True`: the slide's answer (10 - 4) x (13 - 9) is among the solutions.
- **Line by line**
  - `Fraction` keeps division exact, so 24 is tested with no rounding error.
  - `search` picks any ordered pair of remaining items, combines them with each of the four operations and recurses on the shorter list. This is the same generate and evaluate loop as ToT, but exhaustive instead of guided by a model.
  - `found` is a set of expression strings, so repeats collapse.
- **What this does not show**: the 74% and 4% figures are from the paper and were not reproduced. A brute-force solver always finds a solution; the point of ToT is to find one with few model calls.

The remark that "there are so many combinations" can be counted: this block counts every first move and every complete path for the four numbers.

```python
from fractions import Fraction

def count(numbers):
    leaves = 0
    firsts = 0
    def go(items, depth):
        nonlocal leaves, firsts
        if len(items) == 1:
            leaves += 1
            return
        for i in range(len(items)):
            for j in range(len(items)):
                if i == j:
                    continue
                a, b = items[i], items[j]
                rest = [items[k] for k in range(len(items)) if k not in (i, j)]
                results = [a + b, a - b, a * b]
                if b != 0:
                    results.append(a / b)
                if depth == 0:
                    firsts += len(results)
                for r in results:
                    go(rest + [r], depth + 1)
    go([Fraction(n) for n in numbers], 0)
    return firsts, leaves

print(count([4, 9, 10, 13]))
```

- **Reading the output**: the pair is `(48, 9204)`. There are 48 possible first thoughts (12 ordered pairs of numbers times 4 operators), and 9204 complete calculation paths. A ToT model prunes most of them by judgement instead of trying all.
- **Line by line**
  - `depth == 0` counts only first moves; deeper moves are counted through the leaves.
  - Division by zero is skipped, which is why the leaf count is 9204 and not the full product 9216.

### When tree-of-thought pays off

- **Use it for** puzzles, planning and mathematical problems: whenever you have multiple complex solutions and you want the model to think in all directions.
- **For a very simple problem**, go for a zero-shot prompt.
- **Also use it** for logical reasoning, mathematics and decision making, where you want the alternative solutions and which one is better, instead of blindly following the first reasoning path.
- **These are value-based approaches** to solve the puzzle. In operational-research style problems with many paths, you make the model think in many alternative paths: what happens if I go this side, what if I go that side, compare the solutions and select the best approach.
- **Do not decide on tokens alone.** Zero-shot is the cheapest in tokens, and that is true, but the kind of problem you want to solve also matters a lot.

## Automatic prompt engineer (APE)

- **The idea** is from Zhou et al. (2023): rather than humans writing the prompts, make the LLM write the prompt itself.
- **Such tools exist today**: there are prompt-writing LLMs where you describe in words the task you want to complete, and they generate a prompt.
- **Why**: instead of humans spending time to find the perfect wording, we ask an LLM to act as a prompt engineer. The LLM writes and scores candidate prompts, and the best one is selected automatically.
- **The steps**
  - **Instruction generation**: a language model is given a task and a few examples. It generates multiple candidate prompts or instructions.
  - **Prompt evaluation**: who decides which prompt is good? The prompts are tested by running them through a target model, and the outputs are scored with performance metrics.
  - **Selection**: the best-performing prompt is selected for use.
- **The pipeline in detail**: give the APE LLM input-output demonstrations, generate N candidate instructions (N could range from 10 to 50), run each candidate on a validation set with the target LLM, score each by accuracy, and deploy the highest-scoring prompt.

```mermaid
flowchart LR
    D["Input and output<br/>demonstrations"] --> G["APE LLM generates<br/>N candidate instructions<br/>(N = 10 to 50)"]
    G --> R["Run each candidate on a<br/>validation set with the target LLM"]
    R --> S["Score each one<br/>(for example accuracy)"]
    S --> B["Deploy the<br/>highest-scoring prompt"]
```

**The APE pipeline.**

<Infographic src="/img/bits-conv/s2-prompting-ape.png" alt="The APE pipeline: instruction generation, prompt evaluation and selection" caption="Follow the three blue boxes top to bottom; the left panel lists the same flow as five steps." />

**Course material: meta-prompting with APE.** The slide's three boxes are generate candidates, test them on a target model and score them (accuracy, relevance, coherence), then keep the best.

### Guidelines for the APE meta-prompt

- **What it is**: guidelines for writing an effective meta-prompt for an automatic prompt engineer, in other words, instructing one LLM to design the best possible prompt for another LLM.
- **Define the persona** for the LLM: "You are an expert prompt engineer."
- **Describe the task** with 5 to 10 high-quality demonstrations.
- **State the criteria**: clarity, specificity and the correct output format.
- **Ask for diverse candidates**: "Generate 10 distinct prompt instructions."
- **Iterate**: "Refine your best candidate using these failure cases."
- **Flow**: demonstrations go to the APE LLM, which returns an optimised prompt.
- **Key result**: APE prompts matched or beat human-written prompts on 24 of 24 Instruction Induction tasks, an empirical result published in the paper. The slide adds 17 of 21 BIG-Bench tasks (Zhou et al., 2023).

```mermaid
flowchart LR
    M["Meta-prompt<br/>role, 5 to 10 demos,<br/>criteria, 10 candidates"] --> A["APE LLM"]
    A --> C["Candidate prompts"]
    C --> T["Score on<br/>failure cases"]
    T -->|"refine best candidate"| M
    T -->|"good enough"| O["Optimised prompt"]
```

**The meta-prompt loop.** The iterate guideline turns one pass into a loop.

## Choosing the right prompting technique

- **The question that came up repeatedly**: when to choose which prompt. Here is the comparison.

| Technique | Best for | Cost | Evidence of gain | Example uses |
| --- | --- | --- | --- | --- |
| Zero-shot | Simple, familiar tasks | Low | Baseline | FAQ answers, translation |
| Few-shot | Domain formats and labels | Low | Grows with model size (Brown et al., 2020) | Review sentiment, entity extraction |
| Chain-of-thought | Multi-step reasoning | Medium | GSM8K: 18% to 57% (PaLM 540B) | Math word problems, debugging |
| Tree-of-thought | Search and planning | High (many calls) | Game of 24: 4% to 74% (GPT-4) | Puzzles, planning, crosswords |
| APE | Unclear best wording | Medium (offline) | At least as good as human prompts on 24/24 tasks | Optimising production prompts |

- **Zero-shot**: simple, familiar tasks; cost is low; the evidence of gain is the baseline; used for frequently asked questions and translation.
- **Few-shot**: for domain formats; cost is also low; used for review sentiment and entity extraction.
- **Chain-of-thought**: best for multi-step reasoning; cost is medium; maths word problems and debugging. The empirical proof is an increase from 18% to 57%.
- **Tree-of-thought**: cost is high because you need many LLM calls; found useful on Game of 24; used for puzzles, planning and crosswords.
- **APE**: when you are not clear about the wording and do not know how to instruct the prompt; cost is medium; the comparison evidence of gain is proven; used to optimise production prompts.
- **Takeaway**: no technique is always best. Match it to task complexity, cost and latency. There is no straightforward selection that fits everything.
- **Sources named on the slide**: Brown et al. (2020), Wei et al. (2022), Yao et al. (2023) and Zhou et al. (2023). The percentages are the slide's, not checked here.

```mermaid
flowchart TB
    S["New task"] --> Q1{"Simple and familiar?"}
    Q1 -->|yes| Z["Zero-shot<br/>cheapest in tokens"]
    Q1 -->|no| Q2{"Wording unclear?"}
    Q2 -->|yes| AP["APE<br/>let an LLM write the prompt"]
    Q2 -->|no| Q3{"Needs a domain format<br/>or labels?"}
    Q3 -->|yes| FS["Few-shot<br/>show examples"]
    Q3 -->|no| Q4{"Multi-step reasoning?"}
    Q4 -->|yes| CT["Chain-of-thought"]
    Q4 -->|"several paths to compare"| TT["Tree-of-thought<br/>many calls"]
```

**A decision path for choosing a technique.** It is a rule of thumb that follows the table, not a rule from a source: real tasks often combine two techniques.

### Questions on cost and control

**A reader would ask: CoT and ToT make the output tokens higher than the input tokens. Can I control that?**

- **Yes, we can control it through the prompt.**
- **For ToT in particular, we have to tell the model**: think in alternate paths, find and explore them.

**A reader would ask: do the hosted models not do this on their own?**

- **The stronger hosted models consider it automatically.** Claude, ChatGPT and Google Gemini have their own prompting strategies, which are not disclosed.
- **Here we are discussing how to build our own system**: a conversational system that we deploy ourselves, so we have to apply the techniques ourselves.
- **For few-shot you have to give the examples**: here is one question and an answer, so for a question like this I want an answer like this. Then you generate for the new question.
- **Entity extraction is a typical few-shot task**: you give a set of examples of it.
- **Course material**: a hands-on notebook is on the course portal; it is the same notebook summarised in the next section.

## Hands-on notebook: prompting with Phi-3

:::warning Needs a GPU
The notebook loads Phi-3-mini-4k-instruct with `device_map="cuda"`, so it needs a GPU and the `transformers` library. Nothing in this chapter ran it. The model outputs quoted below are the printed outputs saved in the notebook from its own run, and are not produced by the code on this page. Generation is sampled (`do_sample=True`), so your run will differ. The offline programs further down build the same prompts as plain strings and solve Game of 24 by brute force.
:::

### Loading the model

- **The notebook accompanies Chapter 6 of the book Hands-On Large Language Models** by Alammar and Grootendorst.
- **Load the model and tokeniser**, then create a text-generation pipeline.

```text
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline

model = AutoModelForCausalLM.from_pretrained(
    "microsoft/Phi-3-mini-4k-instruct",
    device_map="cuda",
    torch_dtype="auto",
    trust_remote_code=False,
)
tokenizer = AutoTokenizer.from_pretrained("microsoft/Phi-3-mini-4k-instruct")

pipe = pipeline(
    "text-generation",
    model=model,
    tokenizer=tokenizer,
    return_full_text=False,
    max_new_tokens=500,
    do_sample=True,
)
```

- **`return_full_text=False`** returns only the new text, not the prompt.
- **`max_new_tokens=500`** caps the length of the answer.
- **`do_sample=True`** turns on sampling, so answers vary.

### The first prompt and the chat template

- **A first prompt**: `{"role": "user", "content": "Create a funny joke about chickens."}`.
  - Notebook output: "Why do chickens like to share their secrets? Because they have no problems with "pecking" at the truth!" The output list has length 1.
- **The chat template** wraps the message in the model's special tokens (`apply_chat_template(messages, tokenize=False)`).
  - Notebook output: `<|user|>` then the message, then `<|end|>`, then `<|endoftext|>`.
- **Temperature**: `temperature=0.9, num_return_sequences=3` returns three different jokes (the notebook shows a library joke, a band joke and a circus joke).
- **Top-p**: `top_p=0.9, num_return_sequences=3` also returns three different jokes (a bank joke, a computer joke and a band joke).
- **Why it matters**: the same prompt produces different answers when sampling is on. The previous chapter explains temperature, top-k and top-p.

### The basic ingredients of a complex prompt

- **The prompt is built from named components** and added together:
  - **persona**: "You are an expert in Large Language models. You excel at breaking down complex papers into digestible summaries."
  - **instruction**: "Summarize the key findings of the paper provided."
  - **context**: "Your summary should extract the most crucial points that can help researchers quickly understand the most vital information of the paper."
  - **data format**: "Create a bullet-point summary that outlines the method. Follow this up with a concise paragraph that encapsulates the main results."
  - **audience**: "The summary is designed for busy researchers that quickly need to grasp the newest trends in Large Language Models."
  - **tone**: "The tone should be professional and clear."
  - **data**: "Text to summarize: " followed by the text.
- **The full prompt** is `persona + instruction + context + data_format + audience + tone + data`. Remove and add pieces to see the effect on the output.
- **The notebook also holds a long text** (a passage from an illustrated explanation of the transformer) that is meant to be summarised, but the run replaced the text with the placeholder `MY TEXT TO SUMMARIZE`.
- **Notebook output for the placeholder**: the model replied that it cannot generate a summary without the actual text and asked for it. A good result: given no data, it asked rather than invented a summary.
- **The assembled prompt and its template** are reproduced by the first offline program below.

```python
persona = "You are an expert in Large Language models. You excel at breaking down complex papers into digestible summaries.\n"
instruction = "Summarize the key findings of the paper provided.\n"
context = "Your summary should extract the most crucial points that can help researchers quickly understand the most vital information of the paper.\n"
data_format = "Create a bullet-point summary that outlines the method. Follow this up with a concise paragraph that encapsulates the main results.\n"
audience = "The summary is designed for busy researchers that quickly need to grasp the newest trends in Large Language Models.\n"
tone = "The tone should be professional and clear.\n"
text = "MY TEXT TO SUMMARIZE"
data = f"Text to summarize: {text}"

def chat_template(messages):
    out = ""
    for m in messages:
        out += f"<|{m['role']}|>\n{m['content']}<|end|>\n"
    return out + "<|endoftext|>"

query = persona + instruction + context + data_format + audience + tone + data
print(chat_template([{"role": "user", "content": query}]))
print("---")
print("characters:", len(query), "words:", len(query.split()))
for name, part in [("persona", persona), ("instruction", instruction), ("context", context), ("data_format", data_format), ("audience", audience), ("tone", tone), ("data", data)]:
    print(f"{name:12s}", len(part.split()), "words")
print("---")
one_shot = [
    {"role": "user", "content": "A 'Gigamuru' is a type of Japanese musical instrument. An example of a sentence that uses the word Gigamuru is:"},
    {"role": "assistant", "content": "I have a Gigamuru that my uncle gave me as a gift. I love to play it at home."},
    {"role": "user", "content": "To 'screeg' something is to swing a sword at it. An example of a sentence that uses the word screeg is:"},
]
print(chat_template(one_shot))
```

- **Reading the output**
  - The template output starts with `<|user|>`, the seven parts joined in order, then `<|end|>` and `<|endoftext|>`, which is the same layout the notebook printed.
  - The query is 631 characters and 100 words. The context line (21 words) and the format line (20 words) are the longest parts, the tone line (7 words) is the shortest.
  - In the one-shot prompt the roles alternate user, assistant, user, and the final message has no answer after it, so the model must write one.
- **Line by line**
  - `chat_template` writes each message as `<|role|>`, the content, then `<|end|>`, and closes with `<|endoftext|>`. This is a hand-written copy of the layout the notebook printed, not the library function.
  - The f-string for `data` keeps the placeholder text separate from the instructions, so the data can change while the instructions stay fixed.
  - The loop prints the word count of each component to show what each part costs in tokens, roughly.

### In-context learning: one example

- **The task**: use an invented word in a sentence. The first user message defines the word "Gigamuru" as a type of Japanese musical instrument and asks for a sentence using it.
- **The example answer** (an assistant message): "I have a Gigamuru that my uncle gave me as a gift. I love to play it at home."
- **The real question**: "To 'screeg' something is to swing a sword at it. An example of a sentence that uses the word screeg is:"
- **Notebook output**: "During the intense duel, the knight skillfully screeged his opponent's shield, forcing him to defend himself."
- **Reading it**: the model copied the pattern of the example and used the made-up verb correctly. That is one-shot learning.

### Chain prompting: break the problem up

- **Idea**: split a task into steps and feed the output of one prompt into the next.
- **Step 1**: "Create a name and slogan for a chatbot that leverages LLMs."
  - Notebook output: the name "ConvoBot Pro" and the slogan "Seamlessly Navigating Your Conversations with AI Expertise".
- **Step 2**: "Generate a very short sales pitch for the following product: `{product_description}`" (an f-string, so the earlier answer is pasted in).
  - Notebook output: a short pitch about effortless communication with ConvoBot Pro.

### Chain-of-thought: think before answering

- **Standard prompt** (commented out in the notebook): Roger has 5 tennis balls, buys 2 cans of 3, and the assistant answers just "11". Then the cafeteria question is asked (25 apples in that version).
- **Chain-of-thought prompt**: the example answer shows its working: "Roger started with 5 balls. 2 cans of 3 tennis balls each is 6 tennis balls. 5 + 6 = 11. The answer is 11." Then: "The cafeteria had 23 apples. If they used 20 to make lunch and bought 6 more, how many apples do they have?"
- **Notebook output**: "The cafeteria started with 23 apples. They used 20 apples to make lunch, leaving them with 23 - 20 = 3 apples. After buying 6 more apples, the cafeteria now has 3 + 6 = 9 apples. The answer is 9."
- **Check by hand**: 23 - 20 = 3, then 3 + 6 = 9. The notebook answer is right.

### Zero-shot chain-of-thought

- **No example is given.** Only add "Let's think step-by-step." to the question.
- **Notebook output**: a Step 1 (23 - 20 = 3) and a Step 2 (3 + 6 = 9), ending "The cafeteria now has 9 apples."

### Tree-of-thought in one prompt

- **The prompt**: "Imagine three different experts are answering this question. All experts will write down 1 step of their thinking, then share it with the group. Then all experts will go on to the next step, etc. If any expert realises they're wrong at any point then they leave. The question is 'The cafeteria had 23 apples ... how many apples do they have?' Make sure to discuss the results."
- **Notebook output**: three experts each listed three steps (start with 23, subtract 20, add 6) and the answer was "all experts arrive at the same conclusion: 9 apples (23 - 20 + 6 = 9)".
- **Reading it**: the experts did not disagree, because the question is easy. A single prompt can only imitate a tree: it does not run a real search.

:::note Correction
The notebook cell for this prompt carries a comment that says "Zero-shot Chain-of-Thought", but the prompt is a tree-of-thought style prompt. The label here follows the prompt.
:::

### Output verification: examples fix the format

- **Zero-shot**: "Create a character profile for an RPG game in JSON format."
  - Notebook output: a long JSON object (name Artemis, a Human Ranger of level 10, with stats, equipment, abilities and a background), wrapped in a code fence, followed by a paragraph of explanation.
  - **Reading it**: valid-looking JSON, but with extra chatty text around it and a format the program did not choose.
- **One-shot (a format template)**: the prompt shows the exact keys wanted: `description`, `name`, `armor` and `weapon`, and says "Make sure to only use this format".
  - Notebook output: a short JSON object with those four keys only (the character Lyra Shadowend with Leather Brigandine and Dual Daggers).
  - **Reading it**: showing the format gave exactly the structure and nothing else. This leads to structured outputs, the next chapter.


## Next: structured outputs and control

- **The third part of this session** is structured outputs and control.
- **Every chatbot or conversational system** has an LLM that, given the query, generates the response, and we want to control that response.
- **The two popular controls** are temperature and top-p. They were shown in the hands-on already, and are revisited in the next chapter.
- **Why structured outputs?** What is the problem with the current LLMs? The answer is a JSON schema.

```mermaid
flowchart LR
    Q["Query"] --> M["LLM"]
    M --> C["Response control<br/>temperature, top-p"]
    C --> S["Structured output<br/>JSON schema"]
    S --> V["Validation"]
```

**What the next chapter builds on the prompting techniques.**

## More from the course material

- **Figures only the slides give** (neither class said them; none were reproduced here):
  - Prompt engineering is attributed to Schulhoff et al. (2024).
  - Few-shot gain grows with model size (Brown et al., 2020).
  - On the slide, standard CoT solved 4% of Game of 24 puzzles against 74% for ToT, and CoT lifted GSM8K from 18% to 57% with PaLM 540B.
  - APE prompts matched or beat human prompts on 17 of 21 BIG-Bench tasks as well as 24 of 24 Instruction Induction tasks.
- **The evaluation scale in the Game of 24 slide**: each state is rated sure, likely or impossible. The class used sure and impossible; "likely" is for states that look plausible but are not yet proven.
- **Where the notebook's chain-of-thought and tree-of-thought prompts sit**: they are in the hands-on section above, with the notebook's saved outputs.

## Common mistakes

- **Treating a prompt as a question only.** It feels right because we ask chatbots questions. A bare phrase is just text to complete; add an instruction and the data it applies to.
- **Describing the task when an example would do.** It feels right because instructions are easier to write. Models imitate examples closely, so show one or a few (and keep the format of the examples identical to what you want back).
- **Leaving out the fallback.** It feels right to cover only the happy path. Without an error-handling line the model guesses out of scope questions; say how to decline.
- **Assuming a bigger technique is better.** It feels right that tree-of-thought beats everything. It costs many calls, and on the easy apples question three "experts" simply agreed; use the cheapest technique that works.
- **Leaving placeholder text in the data.** It feels right to test the template as is. The model asked for the text instead of summarising, so always fill the data part before judging a prompt.
- **Using tree-of-thought for a simple question.** It feels right because more thinking sounds better. It needs many LLM calls and output tokens, so use zero-shot for simple tasks and keep ToT for puzzles and planning.
- **Trusting a chain of thought blindly.** It feels right because the steps look careful. A mistake in an intermediate step carries into the answer, so check the steps.

## Practice questions

<details>
<summary><strong>Q1 (Easy).</strong> What are the two parts of a basic instruction prompt?</summary>

The instruction (what to do) and the data (what to apply it to). For example, "Classify the text into negative or positive" is the instruction and "This is a great movie" is the data.

</details>

<details>
<summary><strong>Q2 (Easy).</strong> Name the five parts of the prompt structure framework.</summary>

Priming (persona), style and tone, error handling (fallback), content, and output format.

</details>

<details>
<summary><strong>Q3 (Medium).</strong> Why does one-shot prompting help with an invented word like "screeg"?</summary>

The model has never seen the word, but the example shows the pattern: a definition, then a sentence that uses the word. The model copies the pattern and applies it to the new definition. This is in-context learning, and no weight changes.

</details>

<details>
<summary><strong>Q4 (Medium).</strong> Why does the Game of 24 solver say {10, 13, 13} is impossible while the tree-of-thought slide only says "impossible" by judgement?</summary>

The solver tries every ordering and every operation, so a False is a proof for that set. A model judges each state once, so its "impossible" label is an estimate and can be wrong. ToT prunes with the estimate to save calls.

</details>

<details>
<summary><strong>Q4b (Medium).</strong> A task has a simple question and a tight token budget. Which technique, and why?</summary>

Zero-shot. Every system prompt, user prompt and example is counted as tokens, so zero-shot spends the fewest. Move to few-shot or chain-of-thought only if the answers are wrong.

</details>

<details>
<summary><strong>Q5 (Stretch).</strong> Design a prompt for a bank assistant that answers only questions about card limits and replies in JSON.</summary>

Persona: a bank support assistant. Tone: clear and polite, no jargon. Error handling: if the question is not about card limits, decline politely and say it is outside your scope, still in JSON. Output format: a JSON object with fixed keys, shown as a one-shot example. Content: the customer's question. Test it with an in-scope and an out-of-scope question.

</details>

## Check yourself

- I can tell a basic prompt from an instruction prompt.
- I can write a prompt with persona, tone, fallback, content and format.
- I can choose between zero-, one- and few-shot for a task.
- I can add step-by-step reasoning with chain-of-thought or zero-shot chain-of-thought.
- I can explain tree-of-thought as generate, evaluate, prune and expand.
- I can describe the APE pipeline and the meta-prompt guidelines.
- I can pick a technique from task complexity, cost and latency, and say how to keep reasoning output short.
- I can tell a system prompt from a user prompt and say what usually goes in each.

## Where to go next

- Next: [Structured outputs and design](/docs/bits/conversational-ai/session-2/structured-outputs-and-design), which turns the format idea above into schemas and validation.
- Related: [Generation, training and limits](/docs/bits/conversational-ai/session-2/generation-training-and-limits) for sampling settings such as temperature and top-p.
