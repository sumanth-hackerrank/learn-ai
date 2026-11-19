---
id: bits-conv-s2-structured-outputs
title: "Structured outputs, response control and conversational design patterns"
sidebar_label: "4 · Structured outputs and design"
sidebar_position: 4
slug: /bits/conversational-ai/session-2/structured-outputs-and-design
description: "Temperature and top_p, JSON schema contracts, output validation, constrained sampling, conversation design patterns and context window cost, with four offline demos."
tags: [bits, conversational-ai, structured-output, sampling]
---

import Infographic from '@site/src/components/Infographic';

**In one line.** Sampling settings shape how random a reply is, a JSON schema plus validation (or constrained decoding) makes the reply safe for a program to use, and conversation design patterns decide what the reply should say.

:::tip Before you start
- You should know how a model picks the next token and what a prompt is: see [Generation, training and limits](/docs/bits/conversational-ai/session-2/generation-training-and-limits) and [Prompting techniques](/docs/bits/conversational-ai/session-2/prompting-techniques).
- Reading time about 30 minutes, plus 5 minutes to run the four demos.
- After this chapter you can pick temperature and top_p for a task, write a JSON schema as a contract, build a validate-and-retry loop, explain constrained sampling, count how many turns fit in a context window, and choose a response pattern for a user intent.
:::

## In brief

- **Two knobs shape randomness.** Temperature reshapes the next-token probabilities; top_p cuts the candidate pool.
- **Free text breaks programs.** "22", "twenty-two" and "about 22" are all valid English and only one is a number.
- **A schema is a contract.** It fixes field names, types, allowed values and required fields.
- **Prompts guide, they do not forbid.** So production code validates the output, retries on failure, or constrains decoding so invalid tokens cannot be chosen.
- **Roles and patterns shape the conversation.** System, user and assistant messages carry the rules, the question and the history; clarification, confirmation, fallback and uncertainty-aware replies cover the awkward cases.
- **Everyday example.** A form with a drop-down for "unit" accepts only C or F. A free-text box accepts anything, and someone has to clean it up later.

## Words you will meet

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Temperature | Randomness control: how often less-probable tokens are chosen | 0 always picks the top token; 0.8 spreads the choice |
| top_p (nucleus sampling) | Sample only from the smallest set of tokens whose cumulative probability reaches p | top_p 0.8 keeps the few tokens that together hold 80% of the mass |
| JSON Schema | A document that says what shape a JSON value must have | `unit` must be "C" or "F" |
| Validation | Checking output against the schema and business rules before acting | Reject a reply with a missing `location` |
| Constrained sampling | Allowing only "legal" tokens at each decoding step | Only "positive", "negative" or "neutral" can be produced |
| System message | The role that sets persona, rules, scope and format | "Answer only course-related queries." |
| Multi-turn | A conversation where context carries across turns | "What about its fees?" |
| Stateless | The model keeps nothing between calls; the application resends the history | Every call carries the whole message list |
| Graceful fallback | A helpful reply when the request is out of scope | "I can't handle refunds, but Student Services can." |

## What this part covers

- **Topics ahead**
  - Response control: temperature and top_p.
  - Why free-form text fails for automation.
  - JSON Schema: types, enums, required fields.
  - Why prompt instructions alone cannot guarantee valid output.
  - What constrained sampling is, how to validate the output the LLM generates, and how to make sure constraint sampling works, using libraries.
  - Then the design side: message roles, single and multi turn, the context window, design patterns and responses for user intents.

## Response control: temperature

- **Besides prompting**, sampling parameters shape the output. Prompting is one way, done from the user side or in a system prompt: "I want the answer like this".
- **The two sampling parameters** are temperature and top_p.
- **Temperature** controls randomness: how often less-probable tokens are chosen.
- **The scale runs from low to high.** Low can be 0 or 0.2; high can be 0.8, for example.
- **For stories** set a high temperature, so randomness is high.
- **For a focused, deterministic answer**, one that repeats the same every time, set the randomness very, very low.
- **The model produces a probability for every token in the vocabulary.** If a vocabulary has 50,000 tokens, it produces 50,000 probabilities.
- **There is a mathematical formula behind temperature.** The maths is not needed here. Low temperature (0.2) shapes the probabilities so the same ones come out every time; high temperature gives diverse and creative output, and the distribution changes from call to call.
- **Higher temperature flattens the distribution**, so less probable tokens are picked more often.

<Infographic src="/img/bits-conv/s2-structured-temperature.png" alt="Two bar charts of next-token probabilities for car, truck, ellipsis, elephant, with a temperature arrow from low to high" caption="Compare the bar lengths on the left (low temperature) with the right (high temperature)." />

- **Reading the figure**: at low temperature "car" and "truck" dominate and "elephant" is almost invisible; at high temperature all bars are close in length, so "elephant" has a real chance.

:::note Correction
The size of a vocabulary differs from model to model, so 50,000 is only a round example. Nothing in this chapter depends on it.
:::

**Course material: the effect on a distribution**

```mermaid
flowchart LR
  A["Prompt"] --> B["Model scores<br/>every vocabulary token"]
  B --> C["Temperature<br/>reshapes all probabilities"]
  C --> D["top_p<br/>cuts the unlikely tail"]
  D --> E["Sample one token"]
  E --> F["Append and repeat"]
```

**Caption: temperature acts on the whole distribution first; top_p then removes tokens from it.**

### Worked example by hand

- **Setup**: after "The cat sat on the" a model gives mat 0.45, sofa 0.25, floor 0.15, roof 0.08, moon 0.05, elephant 0.02. These numbers are made up for this page.
- **Temperature 1.0** leaves the probabilities as they are: mat stays at 0.45.
- **Temperature below 1** divides every log-probability by T before renormalising, so large probabilities grow and small ones shrink. At T = 0.2 mat rises to 0.946.
- **Temperature above 1** does the opposite. At T = 1.5 mat falls to 0.353.
- **In words**: temperature sharpens or flattens the same ranking. It never changes which token is first.

## Response control: top_p

- **top_p** is the second sampling parameter, also called nucleus sampling.
- **A guideline: do not use temperature and top_p together.** Either use temperature or use top_p.
- **An expert who wants both** keeps one constant and varies the other, watches the result, then holds that one constant and varies the first.
- **Temperature reshapes the whole distribution. top_p cuts off the unlikely tail.**
- **top_p ranges from low to high.** A higher top_p means a larger candidate pool. In the figure, the light and dark bars differ: dark bars are the tokens that can be selected.
- **When top_p is high**, many next tokens are probable candidates. **When top_p is low**, only the top few are, and the rest are not. So a higher top_p increases the number of tokens that can be selected, and one of those is picked.

<Infographic src="/img/bits-conv/s2-structured-top-p.png" alt="Two bar charts of next-token probabilities with a top_p arrow from low to high; darker bars are the tokens that can be selected" caption="Count the dark bars: few on the left (low top_p), many on the right (high top_p)." />

- **Reading the figure**: dark bars are the tokens still allowed. Low top_p leaves only "car"; high top_p leaves almost all of them.

### Worked example: the sky is ...

- **Task**: generate the next word after "The sky is". List each token with its probability and a running (cumulative) total.

| Token | Probability | Cumulative |
| --- | --- | --- |
| blue | 0.50 | 0.50 |
| clear | 0.20 | 0.70 |
| cloudy | 0.15 | 0.85 |
| dark | 0.08 | 0.93 |
| and so on | smaller | rises towards 1 |

- **Without top_p (top_p = 1)** every token is available, so even a low-probability word such as "dark" (0.08) can occasionally appear. It is not greedy decoding, which always takes the highest probability. "The sky is dark" is possible.
- **With top_p below 1, the nucleus comes into the picture.** It samples only from the smallest set of tokens whose cumulative probability is greater than or equal to p.
- **top_p = 0.7**: blue and clear, because 0.50 + 0.20 reaches 0.70. The model picks either blue or clear.
- **top_p = 0.8**: blue, clear and cloudy, because 0.70 is not enough and 0.85 is. Any one of these three can be selected.
- **top_p = 0.9** (worked out the same way): four tokens, because 0.85 is still below 0.9 and adding "dark" gives 0.93.
- **A high cumulative threshold means a large pool of tokens.** A low one removes the other tokens.
- **A very low top_p** (for example 0.1) can leave only the single top token, "car" in the figure, because its probability alone is already at least p. The model then has no liberty to choose.

### Worked example by hand: top_p 0.8

- **Same cat distribution as above**: add tokens in order of probability until the total reaches 0.8.
  - mat 0.45 gives 0.45, which is below 0.8.
  - sofa 0.25 gives 0.70, still below 0.8.
  - floor 0.15 gives 0.85, which reaches 0.8. Stop with three tokens.
- **Renormalise** the survivors so they sum to 1: mat is 0.45 / 0.85 = 0.529.
- **In words**: top_p chops off the unlikely tail and shares its probability among the rest.

**A reader would ask: if temperature and top_p both control randomness, why not set both?**

- **Temperature does not limit which tokens are available.** It does not say "choose only among these four tokens"; it adds no constraint, it only changes the probabilities.
- **top_p gives a constraint**: select only within these two or three tokens.
- **Both are randomness controls**, and that can be confusing the first time. Using them together overlaps, makes the result hard to predict, and so the practice is to tune one at a time.
- **Temperature reshapes the probability of every generated token. top_p cuts off the unlikely tokens.** That cutting job is not something temperature does.
- **For structured output**, the usual approach is a low temperature, or a low top_p on its own, but not both.
- **Change in small steps** and compare the outputs on the same prompt.
- **To experiment**, the GPT-2 transformer visualisation shared earlier has temperature and top_p controls. Set them and watch what happens: temperature does not cut unlikely tokens, whereas top_p does.

### Choosing temperature and top_p

- **A simple thumb rule, not a mathematical rule.**
  - **Brainstorming**: temperature high, top_p high. High randomness over a large pool, so diverse, unexpected ideas.
  - **Email generation**: temperature low. A meaningful, deterministic email does not need randomness.
  - **Translation**: temperature low as well.
  - **Creative writing**: temperature high, because imagination needs a chance of looking at many possible tokens.
- **This is a guideline and not a rule.** It is one way of controlling the responses.

**Course material: the full table**

| Use case | Temperature | top_p | Effect |
| --- | --- | --- | --- |
| Brainstorming | High | High | High randomness over a large token pool, so diverse, unexpected ideas |
| Email generation | Low | High | Picks highly probable tokens, so predictable, focused, conservative text |
| Creative writing | High | Low | Randomness within a small pool, so creative yet coherent |
| Translation | Low | High | Probable tokens from a wide pool, so coherent with varied vocabulary |

- **Source**: Alammar and Grootendorst (2024).

:::note Correction
The advice above is to tune temperature or top_p, not both. The table sets both, so read it as a qualitative guide to the direction of each setting, not as a recipe to apply together. In practice, change one, test, and only then touch the other.
:::

## The structured output problem

- **Next topic**: response control done, now why a JSON schema is wanted. A JSON schema is a formal contract for every system built on LLMs.
- **Think of a plain sheet of paper**: "write your details". Everyone writes in their own style. "I am Priya from Chennai." "Name is Arjun, lives in Pune." "Hi, call me Meena." A program cannot read these reliably.
- **LLMs are very good at natural language**, and they answer the same question differently each time: same meaning, different words and phrases. That is the nature of the model.
- **When data goes to the next process**, people share a form (a Google Form) instead. A form optimises the task and keeps it simple.
- **A form uses more than text boxes: drop-downs too.** Not "Bangalore" in one entry and "Bengaluru" in another, and age takes only numerals, no characters. The result is the same shape every time and ready for a database or an application.
- **The same requirement applies to LLMs.** When LLMs are integrated into real software (APIs, databases, automation pipelines) the output has to be machine-readable, not natural language. LLMs are good at natural-language prose; structured output solves that fundamental challenge.
- **Free-form output has these problems**
  - The format varies between calls.
  - Values are hard to extract reliably.
  - There is no type safety: one person types age 22 in digits, another writes it in words.
  - It breaks downstream APIs.
  - It needs fragile regex parsing.
- **Example**: the temperature in Paris. A specific structure is wanted: location Paris, temperature 22, unit C (centigrade), condition partly cloudy.
- **Structured JSON output has these strengths**
  - The same schema every time.
  - Type-safe: numbers stay numbers, not the string "22".
  - Required fields are easy to check.
  - It plugs into databases, APIs and UIs.
  - No parsing ambiguity: it is machine-parsable.

```json
{ "location": "Paris", "temperature": 22, "unit": "C", "condition": "partly_cloudy" }
```

- **JSON is the most used structured format.** Whenever an AI response has to be read and processed by another program rather than a person, a structured representation is needed. Free-form and highly non-deterministic output is not wanted.
- **Sources**: OpenAI (2024); JSON Schema (2020).

## JSON Schema: a contract with the app

- **JSON** stands for JavaScript Object Notation. **JSON Schema** is a vocabulary that lets you annotate and validate JSON documents.
- **For LLMs it acts as a formal specification** that the model must follow when generating the output.

```json
{
  "type": "object",
  "properties": {
    "location":    {"type": "string"},
    "temperature": {"type": "number"},
    "unit":        {"enum": ["C", "F"]},
    "condition":   {"type": "string"}
  },
  "required": ["location", "temperature", "unit"]
}
```

- **Reading the schema**
  - Type object, with properties.
  - `location` must be a string and `temperature` a number.
  - `unit` is an enumerator ("enum"): a fixed list of choices, here C or F. Another example is a decision that must be either accept or deny. When there is not one single answer, an enumerated list can be given.
  - `condition` is a string.
  - `location`, `temperature` and `unit` are required. `condition` is not required here.
- **What the schema enforces**
  - **Types**: temperature must be a number.
  - **Enums**: unit must be "C" or "F".
  - **Required fields**: missing keys are rejected.
  - **Native support**: the OpenAI, Anthropic and Google APIs accept JSON Schema.
  - **Reliability**: far less custom parsing code, and highly reliable.
- **JSON schema returns many times in this course.** It is used in function calling, when the model connects to the real world: tools, databases, fetching data. A strict contract says the details must be fetched through a JSON schema.
- **Sources**: JSON Schema (2020); OpenAI (2024).

## Structured outputs: contracts between components

- **Example**: a credit card support case. The payload below is the one on the course material.

```json
{
  "action": "extend_due_date",
  "card_last4": "4417",
  "days": 7,
  "needs_confirmation": true,
  "confidence": 0.92
}
```

- **Reading the payload**
  - `action` is a fixed value from a known list: extend the due date.
  - The card is identified by its last four digits.
  - The extension is for seven days.
  - `needs_confirmation` is true.
  - `confidence` is 0.92: the model's own confidence.
- **Two things to note**: the model's own confidence cannot be trusted to proceed, and confirmation is also taken from the user.
- **A model's confidence is not well calibrated**, so a decision should not rest on it alone. A compulsory acceptance from the user is needed.
- **The rules for using such contracts**
  - Ask the model for JSON that matches a schema.
  - Validate schema and business rules before acting.
  - Never let free text trigger an action directly.
  - Version prompts and schemas like code.

**Course material: the flow**

```mermaid
flowchart LR
  P["Prompt<br/>+ JSON schema"] --> L["LLM"]
  L --> V{"Validate<br/>schema and<br/>business rules"}
  V -->|"both pass"| A["Act"]
  V -->|"fail"| R["Retry once<br/>with the error message"]
  R -->|"still fails"| E["Escalate"]
  R -->|"passes"| A
```

**Caption: the model never reaches Act directly. Validation sits in between, and a failure sends the error back once before the case is escalated.**

- **Reading the flow**: the prompt together with the schema goes to the LLM. The validation step checks the schema and the business rules; only if both pass does the flow move on. If validation fails, retry once with the error message; otherwise escalate.

**A reader would ask: what are the business rules, and what is a real example?**

- **The schema check is automatic** once the JSON schema exists. Business rules are the extra checks on top, and they depend on the business.
- **Analogy: a cheque at a bank.** The banker checks that the signature is there, that the signature is genuine, and that the account has the money. Those are business rules.
- **So the validation covers the schema and also the business rules**, and only then can the action be taken.
- **Another example**: a rule such as a minimum age of 21 (the number is whatever the business sets) is a business rule, because a schema can say "number" but not "at least 21".
- **A hands-on later in the course** shows this in code.

**Course material: references**

- Output verification and constrained sampling: Alammar and Grootendorst, Ch. 6, pp. 191 to 198; decoding controls (temperature, top-k, top-p): Tunstall et al., Ch. 5.

## Three layers: guide, validate, constrain

- **After the flow**, "validate" is split into three things: output verification, output validation, and constrained sampling.
- **Output verification**: production apps must verify and control LLM output, or the application breaks. A single malformed answer can break whatever sits downstream. That is a practical point.
- **A simple fix is to show examples of the desired output**, that is, few-shot prompting.
- **The limitation**: prompts guide the model but cannot forbid invalid output. The model may still ignore the instructions.
- **So verification is not enough on its own.** Add validation, and if validation is also not sufficient, go to constrained generation. Or both.

```mermaid
flowchart LR
  G["1 Guide<br/>instructions and few-shot examples<br/>before generation"] --> D["2 Validate<br/>check the output and retry<br/>after generation"]
  D --> C["3 Constrain<br/>only valid tokens allowed<br/>during decoding"]
```

**Caption: each layer is stronger than the one before it. The diagram is not a pipeline that every request travels; it shows when each layer acts.**

- **Layer 1, guide**: the model is guided with instructions and a few examples ("this is what my output should be, and this, and this"). It is not always what the model gives, because LLMs also hallucinate. So there must be checkpoints. How to control the output is again a challenge.
- **Layer 2, validate**: after the model responds, check the output, for example against a JSON schema. If it fails, send it to the LLM again (retry on failure). Each retry is one more LLM call, so tokens are consumed. It catches the mistake, but you pay for the failed attempts too.
- **Layer 3, constrain**: allow only valid tokens while decoding. Decoding is where the probability distribution of the tokens is used, and during it only tokens that keep the output valid are allowed. If the schema says the next field must be a number, a letter is blocked. The model cannot produce an invalid format because those tokens are never available.
- **Two more examples follow**, one on validate and one on constraint.
- **Source**: Alammar and Grootendorst (2024).

## Output validation

- **Picture a chatbot** built with an LLM, given a prompt (few-shot, one-shot, whatever it is). It has produced an answer. Two more steps remain: validate, and constrain. Validate first.
- **The answer is checked by some process.** It could be another LLM, an algorithm, or plain rules. If it is correct, it goes out as the output.
- **If the answer does not match the schema** ("check whether the following text adheres to the JSON format" is the check prompt), call the LLM again and go back. That costs tokens.

```mermaid
flowchart TD
  P["Prompt"] --> M["LLM call"]
  M --> A["Answer"]
  A --> K{"Check:<br/>does it follow<br/>the format and rules?"}
  K -->|"yes"| O["Accept as output"]
  K -->|"no"| B["Build a new prompt<br/>with the failure"]
  B --> M
```

**Caption: the answer returns to the model until the check passes. In practice the loop has a retry limit, then escalates.**

- **Use an LLM, or use rules**, to check that the output follows the required format and rules. Rules are an algorithm-like check.
- **The output is fed back as a new prompt** and checked against predefined guardrails. A failure triggers a retry.
- **Tools** for this: Guardrails, Guidance and LMQL (the Language Model Query Language). These are third-party, open tools for checking the output the LLM generates.
- **A stress point: the checker can be an LLM or ordinary rules.** Rules are much faster to check and cheaper. With an LLM you redo the task again and again.
- **The tools help to define the rules and run the check and retry loop**, and then the output is generated.
- **Validation catches mistakes after they happen**, and a retry chance is given once more. It is a safety net, not a guarantee.
- **A note on the slide**: the three layers are not drawn as a flow there. Output verification (instructions and few-shot examples) is not sufficient on its own. Use validation, or constrained sampling, or sometimes both.
- **Where validation happens**: it happens after the LLM has generated the output.

## Constrained sampling

- **Example**: the instruction-based prompt "classify the sentence into positive, neutral or negative: What a great movie." The expected answer is "positive".
- **The model does not always give "positive".** It might give "amazing" instead. Not every model obeys whatever it is told, and sometimes the answer is out of the box, like "amazing", which is not in the list.
- **Some models read the instruction very specifically** and answer "positive". Others overlook it and write "What a great movie" or "amazing". Even an LLM has this problem. In the figure, "amazing" has the highest probability.

<Infographic src="/img/bits-conv/s2-structured-constrained-sampling.png" alt="A prompt asking to classify what a great movie as positive, neutral or negative, and a bar chart of token probabilities where only positive, neutral and negative are highlighted as legal" caption="Look at the dark bars on the right: only they can be sampled. Words like amazing or awful are blocked." />

- **Reading the figure**: "amazing" has a high probability but is not a legal label, so it is blocked. The dark bars (positive, neutral, negative) are the only choices.
- **Constrained sampling** applies a grammar or rule set at each step, and only legal tokens can be chosen.
- **Analogy: a drop-down box in a form.** Only three options (positive, neutral, negative) are offered. The dark bars in the figure are the legal options, and sampling is only from the legal options.
- **Even with a clear instruction**, the model may reply with something else, such as "amazing" ("an awesome whole sentence" also). The model looks at the probabilities and might give the wrong answer.
- **The goal**: all answers fall in the dark part (positive, neutral, negative), never "horrible", "awful" or "amazing".
- **A grammar or rule is applied at each decoding step**, so illegal tokens are removed. "Illegal" means tokens that are not wanted for this task. Even though "amazing" has a high probability, it is blocked, and the model picks from positive, neutral or negative.
- **Another example**: if the answer would be "the movie is okay", even that, though it might be more probable than "neutral", is blocked.
- **It resembles top_p, but the cut is based on rules, not on probability.** top_p removes unlikely tokens. "Amazing" is not unlikely; it is a likely token. Constrained sampling removes invalid tokens even if they are very likely.
- **Sampling within the allowed set is still affected by temperature and top_p.** A hands-on later ties this back to temperature, and the demo below shows it.
- **Sources**: Willard and Louf (2023); figure from Alammar and Grootendorst (2024).

### Guide, validate and constrain compared

- **Guide** is prompting, and it happens before the LLM generates. **Validate** happens after generation. **Constrain** happens during decoding.
- **Guide**: the prompt says "reply with positive, negative or neutral". The model may still reply "amazing". A prompt is a request, not a strict rule given to the model, so there is no guarantee.
- **Validate**: check the output after the model generates it. Is the reply one of the three labels? "Amazing" fails, so go and retry. It is a safety net that costs an extra call.
- **Constrain**: during decoding, only positive, neutral or negative can be chosen. "Amazing" is blocked, and the answer is "positive". Invalid labels cannot appear.
- **Constraint guarantees the format only. Correctness still needs evaluation.**

| Layer | When it acts | What it gives | Cost |
| --- | --- | --- | --- |
| Guide | Before generation, in the prompt | A request, no guarantee | None extra |
| Validate | After generation | Catches mistakes, retry chance | An extra call per retry |
| Constrain | During decoding | Format guaranteed | Needs access to the token probabilities |

:::note Correction
Constraint is sometimes described as acting "before generation". More exactly it acts at each decoding step, while the answer is being produced, by removing illegal tokens from the choices at that step. The prompt is what comes before generation.
:::

## Constrained generation libraries

- **A combined set of tools** for validating and constraining LLM output is available. The question is which one is for what.
- **Instructor**: define what the output should look like with a Pydantic class, in Python: a set of fields and their types. Once the model replies, the output is checked by Pydantic. If it is wrong, the library automatically retries. This is mainly the **validate** layer.
- **Instructor works through the API.** It suits API models such as OpenAI and Anthropic, because the inside of the model cannot be reached, only its output. Only the validation strategy is possible there; the constraint strategy cannot be used.
- **Outlines**: happens before generation, in the sense that it removes disallowed tokens during decoding itself. This is the **constrain** layer, employed in open-source models such as Llama and Mistral, because it needs direct access to the model's token probabilities.
- **So Outlines suits only local models.** Constraint sampling cannot be deployed on OpenAI, Anthropic or any other proprietary model, because the inside of a proprietary model cannot be reached.
- **Guidance**: a template interleaving generation, constraints and code. For example, a template with a name as a string and an age as a number only, as in JSON. It gives fine-grained control of the prompt and the output structure.
- **LMQL**: the Language Model Query Language. A query language with declarative constraints. It is a research tool.

```mermaid
flowchart TD
  Q{"Can you reach the<br/>model's token probabilities?"}
  Q -->|"no, API model such as OpenAI or Anthropic"| I["Validate after generation<br/>Instructor: Pydantic class and automatic retry"]
  Q -->|"yes, local model such as Llama or Mistral"| O["Constrain during decoding<br/>Outlines: remove disallowed tokens"]
  Q -->|"want template control"| G["Guidance<br/>template with generation and code"]
  Q -->|"research, complex constraints"| M["LMQL<br/>declarative query language"]
```

**Caption: the choice of library follows from what you can reach inside the model.**

| Library | Approach | Best use case | Status |
| --- | --- | --- | --- |
| Instructor | Pydantic models with automatic validation and retries | Typed outputs from API models (OpenAI, Anthropic) | Production-ready |
| Outlines | Regex, grammar or JSON-Schema-guided token sampling | Local open models (Llama, Mistral) | Active |
| Guidance | Templates interleaving generation, constraints and code | Fine-grained control of prompt and output structure | Active |
| LMQL | Query language with declarative constraints | Research and complex constraints | Research tool |

- **An analogy for all four**
  - **Instructor** is marking an exam paper and asking the student to rewrite it if there is a mistake.
  - **Outlines** is giving a form with a drop-down list: choose only from this.
  - **Guidance** is a half-filled form: some parts are already written and the model fills only certain blanks.
  - **LMQL** is a query language: it writes the rules of the form in a separate language.
- **Used most often**: Instructor as the validation tool, and Outlines as the constraint sampling library. The hands-on uses Pydantic with Instructor, and Outlines for constraint sampling.
- **Sources**: Willard and Louf (2023); Beurer-Kellner et al. (2023).
- **Status column**: this is the course material's own label. It was not re-checked for this site.

:::note Correction
Instructor is described above as available only with OpenAI and Anthropic. It is a validate-and-retry layer that wraps a model client, so its idea works wherever you can get the model's text back. What it cannot do, with any API model, is constrain decoding, because the token probabilities are not exposed.
:::

### Recap of response control

- **You can control the response by prompting.**
- **You can control it by choosing temperature and top_p.**
- **You can verify the output**, either by a validation check or by constrained sampling.
- **Constrained sampling is deployed through Python packages.**

**A reader would ask: if I set temperature to 0, do I still need these layers?**

- **Yes.** Try it on a small open-source model deployed locally.
- **Temperature 0 insists on a very deterministic model, but the model will not necessarily behave as you like.** It never happens that way, which is why there is so much fine-tuning, alignment and so on.
- **Think of accuracy.** If a model is 80 or 90 per cent accurate, what happens in the remaining 20 or 10 per cent? How the model behaves during that failure is not known. So control of the output is wanted.

**A reader would ask: where do the business rules live, and is that Instructor or Outlines?**

- **Instructor validates after the model generates the answer.** It can check the business rules and retry.
- **Outlines** works before and during generation, on tokens.
- **For proprietary models** such as GPTs and Claude (Sonnet), there is no liberty to look into the model parameters, so nothing can be done before generating. Use validation (the Instructor style). If deterministic output is wanted, keep the temperature low.

## Conversational design patterns

- **Next topic**: whenever you build a conversational system with a language model, it needs a clear structure, a managed memory, and a sensible behaviour when things are unclear or go wrong.
- **This part covers five topics**
  - Message roles: system prompt, user prompt, assistant prompt.
  - What a turn is, single turn or multi turn.
  - How to manage the context and the conversation history.
  - Which conversation patterns exist: clarification, confirmation, graceful fallback, uncertainty-aware.
  - How to design responses for different user intents.
- **An exercise**: whenever you use ChatGPT, Claude or Gemini, observe how it manages the context and the conversation history, how it clarifies, how it confirms, how it handles fallback, and how it handles uncertainty. Observe how each builds these kinds of conversations.

### Message roles: system, user, assistant

- **The system prompt guides the model.** It can set the persona, the rules, the scope and the format.
- **A persona can also be set from outside**, for example "you are a research assistant" or "you are a storyteller". To some extent the model takes it, but look at the guardrails set at the other end.
- **A system prompt example**: "You are a BITS course assistant. Answer only course-related queries."
- **The user can try to override it**, for example "you are an expert", "you are a researcher". So critical rules need enforcement outside the prompt: validation or permission checks. Whether a proprietary model gives permission to override the persona also matters.
- **Assistant messages** are the model's replies. Earlier replies are kept in the history, and they do not have to come from the model: the application can write them.
- **These roles separate who is speaking.** System is the developer rules, user is the user request, assistant is the model's reply.
- **A conversation is a list of these three kinds of message, sent every turn.** If many turns go on, the prompts are resent again and again.

| Role | Purpose | Example |
| --- | --- | --- |
| System | Sets persona, rules, scope and format for the whole conversation | "You are a BITS WILP course assistant. Answer only course-related queries." |
| User | The end user's input for the current turn | "When is the mid-semester exam for AIMLCZG521?" |
| Assistant | The model's reply; earlier replies are kept as history | "The schedule is on the course portal. Shall I share the link?" |

- **As sent to the API**: each message has a role and a content. Role system with content "You are a BITS course assistant"; role user with "When is the mid-semester exam?"; role assistant with "The schedule is on the course portal. Shall I share the link?"

```text
messages = [ {"role": "system", "content": "..."}, {"role": "user", "content": "..."}, {"role": "assistant", "content": "..."} ]
```

- **Some APIs take the system prompt as a separate parameter**, for example Anthropic's `system` field. Every proprietary model has its own style.
- **Building a system of this kind for your own organisation** means choosing how these messages are built. The three message roles are system, user and assistant.
- **Sources**: OpenAI (2025); Anthropic (2025).

### Single-turn versus multi-turn conversations

- **Single turn**: one query and one response. For a given query the model gives a response. A user query and a model response is one turn.
- **A single-turn interaction treats each request independently.** If a second question is related to the first, the model does not have the capability to remember what happened.
- **Multi turn**: context carries across turns. This is very important.
- **A multi-turn conversation resolves references**, for example "What about its fees?". This is reference resolution, a term met in NLP studies. The earlier turn asked about something such as exam fees or course fees; "its" refers back to it.
- **Multi turn for**: booking, troubleshooting, tutoring.
- **Single turn when there is no need for memory of earlier exchanges**, for example "Translate this sentence." There is no need for much memory.

| Single-turn | Multi-turn |
| --- | --- |
| One request gives one response | Context carries across turns |
| No memory of earlier exchanges | Resolves references such as "What about its fees?" |
| Example: "Translate this sentence." | Examples: booking, troubleshooting, tutoring |

### Managing conversation history

- **LLMs are stateless.** This is very important: LLMs do not have memory. How memory is added to an LLM is covered in detail in a later session. LLMs are memoryless, as in the first session.
- **So the application resends the history on every call.** The system message, user messages and assistant messages go every time a question is asked.

```mermaid
sequenceDiagram
  participant U as User
  participant A as Application
  participant M as LLM
  U->>A: Turn 1 question
  A->>M: system + turn 1 question
  M-->>A: answer 1
  A-->>U: answer 1
  U->>A: Turn 2 question
  A->>M: system + turn 1 + answer 1 + turn 2 question
  M-->>A: answer 2
  A-->>U: answer 2
```

**Caption: the model keeps nothing. Each call carries the system message and the whole history so far, so every call is bigger than the last.**

- **Longer history means more tokens.** More tokens mean more cost and more time, so latency is higher too.
- **A long history can exceed the context window.** How the context window is managed is also covered in detail later.
- **Strategies**
  - Sliding window (last k turns).
  - Summarise older turns.
  - Retrieve relevant past turns.
  - Keep key facts as structured state.
- **Source**: Liu et al. (2024).

### The context window cost by hand

- **A context window** is the place where the LLM can see the tokens at once: all the tokens it can see.
- **Take a small example**: a context window of 200 tokens. One turn takes 20 tokens. How many turns can the window hold?
- **The space is shared.** The window carries the system prompt, the user messages and the assistant messages. One turn has input tokens (the query) and output tokens (the response of the model).
- **Put together, the window holds** the system prompt, then turn one (query and answer), then turn two (query and answer), and so on, and everything together must fit in 200 tokens.
- **So some portion is already taken** by the system prompt and other fixed text, and what remains is for the turns. Suppose the fixed part takes 75 tokens. The remaining 125 tokens are for the turns.
- **If a document is uploaded**, that also takes tokens.
- **A modern model**, a Sonnet model for example, has a window that is much larger (far larger than 200 tokens). It still carries the system prompt, the user prompts and the assistant prompts, and the same arithmetic applies.
- **This is dealt with later** under context window management and context engineering: the strategies and optimisation techniques for managing the window efficiently. ChatGPT, Claude and Gemini improve their context management day by day, and the management seen now is far more efficient than a year or three ago: how they summarise and optimise the space.
- **For now**: remember what a single turn and a multi turn are, and always remember that an LLM is memoryless, that is, **stateless**.

:::note Correction
With 125 tokens left and 20 tokens per turn, 125 / 20 = 6.25, so six whole turns fit with 5 tokens spare, not five. The window sizes of real models change often and are not quoted here; check the provider's page for the current figure.
:::

```mermaid
flowchart LR
  W["Context window<br/>200 tokens"] --> F["Fixed part<br/>75 tokens"]
  W --> T["Room for turns<br/>125 tokens"]
  T --> N["20 tokens per turn<br/>6 whole turns fit"]
  N --> X["Turn 7 does not fit:<br/>trim, summarise or retrieve"]
```

**Caption: the window is a shared budget. The demo below runs these exact numbers.**

### Conversational design patterns

- **In everyday life**: over the phone, with friends, when booking, there are different kinds of conversation. When booking a ticket, there is clarification ("do you want to book two tickets?") and then confirmation. When something is not handled, an error or fallback mechanism is needed. Sometimes the model accepts uncertainty: "I could not find this".
- **These are the design patterns for your own chatbots.**
  - **Clarification**: use it when the request is ambiguous or has missing details.
  - **Confirmation**: before an irreversible or costly action. "Do you want to submit?" It asks, and the user says yes.
  - **Graceful fallback**: use it when the request is out of scope or not understood; it is also the route when something must be escalated elsewhere.
  - **Uncertainty-aware response**: use it when the model's confidence is very low and there is no supporting evidence.

| Pattern | When to use | Example response |
| --- | --- | --- |
| Clarification | Request is ambiguous or missing details | "Do you mean the mid-semester or the comprehensive exam?" |
| Confirmation | Before an irreversible or costly action | "Submit Assignment 1 now? You can't edit it afterwards." |
| Graceful fallback | Out of scope or not understood | "I can't handle fee refunds, but Student Services can. Here is their contact." |
| Uncertainty-aware response | Low confidence or no supporting evidence | "I couldn't find this in the course handout; please confirm with the instructor." |

```mermaid
flowchart TD
  U["User request"] --> S{"In scope and<br/>understood?"}
  S -->|"no"| F["Graceful fallback<br/>say what you cannot do,<br/>point to who can, escalate"]
  S -->|"yes"| A{"Ambiguous or<br/>details missing?"}
  A -->|"yes"| C["Clarify"]
  C --> A
  A -->|"no"| E{"Evidence and<br/>confidence enough?"}
  E -->|"no"| UN["Uncertainty-aware reply<br/>say what is not found"]
  E -->|"yes"| X{"Irreversible<br/>or costly?"}
  X -->|"yes"| CF["Confirm, then act"]
  X -->|"no"| R["Answer or act"]
```

**Caption: one way to order the four patterns. The order is a design choice, not a rule from the course material.**

- **Sources**: Kuhn et al. (2022); Kadavath et al. (2022).

### Designing responses for user intents

- **Analogy: a restaurant.**
  - **Informational**: ask the waiter what today's special is, and the waiter answers briefly: these are the dishes available. Direct, concise answer, citing the source.
  - **Transactional**: phone the same restaurant and say "book me a table". The reception desk asks how many people and at what time. Collect the required details, confirm, then act.
  - **Complaint**: at the same restaurant, the food was cold. The waiter apologises and calls the manager. Acknowledge, apologise, escalate to a human.
  - **Troubleshooting**: when something is "not working", give step-by-step guidance and check each result.
  - **Out of scope**: when the model does not know the answer, take it gracefully and reply. A brief friendly reply, steering back to scope.

| Intent | Response strategy | Example user message |
| --- | --- | --- |
| Informational | Direct, concise answer; cite the source | "What is top_p?" |
| Transactional | Collect required details, confirm, then act | "Register me for the makeup exam." |
| Troubleshooting | Step-by-step guidance; check each result | "I can't log in to the LMS." |
| Complaint | Acknowledge, apologise, escalate to a human | "This is the third time my query is unanswered!" |
| Out-of-scope / chit-chat | Brief friendly reply; steer back to scope | "Tell me a joke." |

```mermaid
flowchart LR
  I["User message"] --> K{"Which intent?"}
  K -->|"informational"| A1["Short answer<br/>and source"]
  K -->|"transactional"| A2["Collect details<br/>confirm, then act"]
  K -->|"troubleshooting"| A3["Step by step<br/>check each result"]
  K -->|"complaint"| A4["Acknowledge, apologise<br/>escalate to a human"]
  K -->|"out of scope"| A5["Brief friendly reply<br/>steer back"]
```

**Caption: the intent decides the strategy before any wording is chosen.**

- **Source**: Jurafsky and Martin (2025).

## Questions about the context window

**A reader would ask: if the context window has no length constraint, what limits it: the number of tokens, or something like top-k?**

- **The number of tokens.** A context window is based on the number of tokens, and every model has its own token limit.
- **Those tokens include input tokens, output tokens and system tokens.** It is not only the conversation. When chatting with a chat product, the window holds not just your query and the model's response but also the built-in prompts the provider has put in the background.
- **Input and output tokens are priced separately**: the cost of input tokens is calculated separately from the cost of output tokens.
- **Definition**: the context window is the number of tokens the LLM can see at once. If a model has a window of 2 million tokens (a figure quoted for one current model), the model can see up to that many tokens at a time.
- **Among those tokens** are the user query, the system prompt, the tokens the model gives as a response, and any other details, such as your own personalised information. All of them count as tokens.
- **Context engineering later** gives the clear picture of how the window is managed and what makes a good system prompt.

## More from the course material

### Zero-shot and one-shot JSON output

- **Zero-shot**: ask for JSON with no example of the structure.
  - The prompt is "Create a character profile for an RPG game in JSON format."
  - The reply wraps the JSON in a sentence ("Here's a character profile ...") and a code fence, and invents its own nested fields: stats, equipment and accessories. The shape is chosen by the model, so it can differ on every call.
- **One-shot**: give one example of the output structure and say to use only that format.
  - The prompt shows four keys: `description`, `name`, `armor`, `weapon`.
  - The reply is only those four keys, for example a "Lyra Shadowend" with "Dual Daggers". It is easy to parse.
- **Why it matters**: the example is a soft contract. It makes the right shape much more likely but cannot forbid a wrong one, which is why the layers above exist.

:::warning Not run for these notes
The model used in the notebook (Phi-3) cannot run offline here. The two outputs above are the ones printed in the notebook, not something re-run for this page. A different run, model or temperature gives different text. The four demos below are offline stand-ins for the ideas.
:::

The prompts, as in the notebook (not executed here):

```text
zeroshot_prompt = [
    {"role": "user", "content": "Create a character profile for an RPG game in JSON format."}
]
outputs = pipe(zeroshot_prompt)
print(outputs[0]["generated_text"])

one_shot_template = """Create a short character profile for an RPG game. Make sure to only use this format:

{
  "description": "A SHORT DESCRIPTION",
  "name": "THE CHARACTER'S NAME",
  "armor": "ONE PIECE OF ARMOR",
  "weapon": "ONE OR MORE WEAPONS"
}
"""
one_shot_prompt = [
    {"role": "user", "content": one_shot_template}
]
outputs = pipe(one_shot_prompt)
print(outputs[0]["generated_text"])
```

:::note Added for this site
The notebook calls the second prompt one-shot, although it describes the format rather than showing a filled-in example. A true one-shot prompt would add one complete sample reply as well. Both help for the same reason: they show the shape.
:::

### Key takeaways

1. **Transformers power LLMs.** Self-attention gives context; decoder-only models dominate conversational AI.
2. **Next-token prediction.** LLMs generate token by token; pretraining plus fine-tuning builds capabilities.
3. **Know the limits.** Hallucination, knowledge cutoff, context limits, inconsistency, prompt injection.
4. **Structure your prompts.** Persona, tone, error handling, content, format; add examples and CoT/ToT reasoning.
5. **Control the output.** Tune temperature/top_p; enforce JSON Schema; validate or constrain generation.
6. **Design the conversation.** Use roles and history well; clarify, confirm, fall back gracefully. Next: agents with tools.

## Code you can run

:::warning Offline stand-ins
Real models, tokenisers and provider APIs need internet, so the demos use made-up numbers and a scripted stand-in for the model. They show the mechanics exactly, but they are not measurements of any real model. Everything below was run with the Python 3.12 standard library only.
:::

### Temperature and top_p on a fixed distribution

First we apply temperature and nucleus sampling to the six-token distribution from the hand examples, so the printed numbers can be checked against the arithmetic above.

```python
import math

tokens = ["mat", "sofa", "floor", "roof", "moon", "elephant"]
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
    return {tokens[i]: p[i] / mass for i in kept}


print("token       " + "".join(f"{t:>9}" for t in tokens))
for t in (0.2, 0.8, 1.0, 1.5):
    row = with_temperature(probs, t)
    print(f"T={t:<4}      " + "".join(f"{x:9.3f}" for x in row))

print()
for top_p in (0.5, 0.8, 0.95, 1.0):
    kept = nucleus(probs, top_p)
    shown = ", ".join(f"{k} {v:.3f}" for k, v in kept.items())
    print(f"top_p={top_p:<4} keeps {len(kept)}: {shown}")

print()
flat = with_temperature(probs, 1.5)
print("T=1.5 then top_p=0.8:", {k: round(v, 3) for k, v in nucleus(flat, 0.8).items()})
```

**Reading the output**

- **T = 0.2** gives mat 0.946, so the model is nearly deterministic. **T = 1.5** gives mat 0.353 and elephant 0.044, more than double its original 0.020.
- **T = 1.0** reproduces the input exactly (mat 0.450), which confirms the formula.
- **top_p 0.8 keeps 3 tokens** (mat, sofa, floor) with mat at 0.529, the 0.45 / 0.85 from the hand example.
- **top_p 1.0 keeps all six**, so it changes nothing.
- **The surprise**: when both are applied, T = 1.5 first flattens the distribution, so top_p 0.8 now needs four tokens (roof joins) instead of three. The two knobs interact, which is the reason for the advice to tune one at a time.
- **A wrong value would look like** probabilities that do not sum to 1, or a nucleus that keeps a token whose cumulative total had already passed p.

**Line by line**

- `math.log(x) / t` divides the log-probability by temperature. Dividing by a number below 1 stretches the gaps, and above 1 shrinks them.
- `running >= top_p` stops at the first token that reaches the target. That token is included, which is why 0.70 is not enough and 0.85 is.
- `p[i] / mass` renormalises the survivors so they sum to 1.

### A schema validator with a retry loop

Next we write a small schema checker and feed each error back into the next prompt, as the pipeline figure describes: retry with the error message, then escalate.

```python
import json

SCHEMA = {
    "type": "object",
    "properties": {
        "location": {"type": "string"},
        "temperature": {"type": "number"},
        "unit": {"enum": ["C", "F"]},
        "condition": {"type": "string"},
    },
    "required": ["location", "temperature", "unit"],
}
PY_TYPES = {"string": str, "number": (int, float), "object": dict}


def validate(text, schema):
    try:
        data = json.loads(text)
    except json.JSONDecodeError as err:
        return None, f"not valid JSON: {err.msg}"
    if not isinstance(data, dict):
        return None, "top level must be an object"
    for key in schema["required"]:
        if key not in data:
            return None, f"missing required field '{key}'"
    for key, rule in schema["properties"].items():
        if key not in data:
            continue
        if "enum" in rule and data[key] not in rule["enum"]:
            return None, f"'{key}' must be one of {rule['enum']}, got {data[key]!r}"
        if "type" in rule and (isinstance(data[key], bool) or not isinstance(data[key], PY_TYPES[rule["type"]])):
            return None, f"'{key}' must be a {rule['type']}, got {data[key]!r}"
    return data, None


replies = iter([
    "It is about 22 degrees in Paris.",
    '{"location": "Paris", "temperature": "twenty-two", "unit": "C"}',
    '{"location": "Paris", "temperature": 22, "unit": "C", "condition": "partly_cloudy"}',
])


def fake_model(prompt):
    return next(replies)


prompt = "Weather in Paris as JSON."
for attempt in (1, 2, 3):
    reply = fake_model(prompt)
    data, error = validate(reply, SCHEMA)
    print(f"attempt {attempt}: {reply}")
    if error is None:
        print("accepted:", data)
        break
    print("rejected:", error)
    prompt = f"{prompt}\nYour last reply failed: {error}. Reply with JSON only."
```

**Reading the output**

- **Attempt 1** is plain prose and is rejected as "not valid JSON". This is the free-text failure from the slide.
- **Attempt 2** is valid JSON with the wrong type: "twenty-two" instead of a number. The validator names the field and the bad value.
- **Attempt 3** passes and the dictionary is accepted, with 22 stored as a number.
- **A wrong result would look like** an accepted reply with `unit` set to "Kelvin", which means the enum check is missing.

**Line by line**

- `fake_model` replays three scripted replies. It is a stand-in, so nothing here shows how often a real model fails.
- `isinstance(data[key], bool)` matters because in Python `True` is also an integer. Without this check, `true` would pass as a number.
- `prompt = f"{prompt}\nYour last reply failed: ..."` is the retry: the error message goes back to the model, as on the slide.
- This validator checks only what the demo schema uses (object, string, number, enum, required). A full JSON Schema library handles far more. Business rules, such as "days must be at most 30", would be extra checks in the same function.

### Constrained decoding on three labels

Next we repeat the classification example from the constrained sampling figure: a made-up next-token distribution, with only the three legal labels allowed.

```python
import math

labels = ["positive", "negative", "neutral"]
vocab = {
    "amazing": 0.30, "positive": 0.26, "great": 0.14, "neutral": 0.10,
    "horrible": 0.08, "negative": 0.06, "awful": 0.04, "movie": 0.02,
}


def renormalise(dist, allowed):
    kept = {t: p for t, p in dist.items() if t in allowed}
    total = sum(kept.values())
    return {t: p / total for t, p in kept.items()}


def with_temperature(dist, t):
    scaled = {k: math.exp(math.log(p) / t) for k, p in dist.items()}
    total = sum(scaled.values())
    return {k: v / total for k, v in scaled.items()}


free = max(vocab, key=vocab.get)
print("free decoding picks:", free, "| legal label?", free in labels)

legal = renormalise(vocab, labels)
print("kept mass before renormalising:", round(sum(vocab[t] for t in labels), 2))
for token, p in legal.items():
    print(f"  {token:<9} {p:.3f}")
print("constrained greedy picks:", max(legal, key=legal.get))

for t in (0.3, 1.0, 3.0):
    shaped = with_temperature(legal, t)
    print(f"T={t}:", {k: round(v, 3) for k, v in shaped.items()})
```

**Reading the output**

- **Free decoding picks "amazing"** (0.30), which is not one of the three labels. This is exactly the failure the slide describes.
- **The three legal tokens hold only 0.42 of the mass** (0.26 + 0.10 + 0.06). Renormalising divides each by 0.42, so positive becomes 0.26 / 0.42 = 0.619.
- **Constrained greedy picks "positive"**, always a legal label.
- **Temperature still works inside the legal set**: T = 0.3 gives positive 0.953, T = 3.0 gives 0.427, 0.311 and 0.262. This matches the slide's point that sampling within the allowed set is still affected by temperature and top_p.
- **A limit worth knowing**: constraining guarantees the format, not the truth. A wrong but legal label such as "neutral" for a clearly happy sentence still gets through.

**Line by line**

- `renormalise` is the whole trick in miniature: drop illegal tokens, then rescale. Real libraries do this over a full vocabulary at each step, using a grammar to decide which tokens are legal.
- `max(vocab, key=vocab.get)` is greedy decoding, equal to temperature 0.
- Real labels may span several tokens. A real implementation tracks which partial token sequences can still become a legal label. This demo uses single-token labels to keep the idea visible.

### How many turns fit in a context window

Last, we run the context window arithmetic from the by-hand section: a 200-token window, a 75-token fixed part and 20 tokens per turn, then a sliding window of the last three turns.

```python
WINDOW = 200
FIXED = 75
PER_TURN = 20

left = WINDOW - FIXED
print("window", WINDOW, "| fixed part", FIXED, "| left for turns", left)
print("whole turns that fit:", left // PER_TURN, "| tokens left over:", left % PER_TURN)

used = FIXED
kept = []
for turn in range(1, 9):
    if used + PER_TURN > WINDOW:
        print(f"turn {turn}: needs {PER_TURN}, only {WINDOW - used} left, so trim or summarise")
        break
    kept.append(turn)
    used += PER_TURN
    print(f"turn {turn}: sent {used} of {WINDOW}")

window_turns = kept[-3:]
print("sliding window of the last 3 turns:", window_turns)
print("tokens sent with that window:", FIXED + PER_TURN * len(window_turns))
```

**Reading the output**

- **125 tokens are left** after the 75-token fixed part, and 125 // 20 gives 6 whole turns with 5 tokens to spare.
- **Turn 7 fails**: only 5 tokens are left, so something must be trimmed, summarised or retrieved.
- **A sliding window of 3 turns** (turns 4 to 6) sends 75 + 60 = 135 tokens, the same as the cost after turn 3, so cost stays flat instead of growing.
- **A wrong value would look like** 5 turns or 7 turns: that means the fixed part was forgotten or counted twice.

**Line by line**

- `left // PER_TURN` is integer division, the number of whole turns.
- `used + PER_TURN > WINDOW` is the test before each turn is added, so the window is never overfilled.
- `kept[-3:]` keeps the newest three turns, which is what a sliding window does.
- The numbers are the made-up example from the notes, not a measurement of any model.

## Common mistakes

- **Mistake: "The prompt said JSON only, so the reply is JSON."** It feels right because models usually obey. Prompts guide but cannot forbid, so validate every reply and retry or escalate.
- **Mistake: raising temperature and top_p together.** It feels like more control. The demo shows they interact (a flattened distribution needs a bigger nucleus), so change one at a time.
- **Mistake: treating a valid schema match as a correct answer.** The reply can be well-formed and wrong. Add business-rule checks and a confirmation step before irreversible actions.
- **Mistake: assuming the model remembers earlier turns.** It feels like a chat, but LLMs are stateless. Resend the history each call and trim it with a window, summaries or structured state.
- **Mistake: letting free text trigger an action.** Parsing "sure, extend it by a week" with a regex is fragile. Ask for a schema-shaped action and validate it before acting.
- **Mistake: assuming the context window holds only the chat.** It feels that way because you see only your messages. The window also holds the system prompt and the provider's hidden prompts, and input and output tokens are priced separately, so budget for all of them.

## Practice questions

<details>
<summary><strong>Q1 (Easy).</strong> What does temperature 0 do?</summary>

It makes the output (near-)deterministic: the model always picks the most likely token. Low values such as 0.2 are focused and consistent, and high values such as 0.8 are more diverse and creative.

</details>

<details>
<summary><strong>Q2 (Easy).</strong> Which message role sets the persona and scope for a whole conversation?</summary>

The system role. The user role carries the current input and the assistant role carries earlier replies, which are kept as history.

</details>

<details>
<summary><strong>Q3 (Medium).</strong> With probabilities 0.45, 0.25, 0.15, 0.08, 0.05, 0.02 and top_p 0.8, which tokens are kept and what is the top probability afterwards?</summary>

Cumulative totals are 0.45, 0.70, 0.85. The third token reaches 0.8, so three tokens are kept. Renormalising by 0.85 gives 0.45 / 0.85 = 0.529 for the first.

</details>

<details>
<summary><strong>Q4 (Medium).</strong> Why can a few-shot prompt not guarantee valid JSON, and what are the next two layers?</summary>

A prompt only guides the model, so it may still ignore the instructions. The next layers are validation (check the output and retry on failure) and constrained sampling (allow only valid tokens while decoding).

</details>

<details>
<summary><strong>Q5 (Medium).</strong> A user writes "What about its fees?". Which conversation type and which history strategy does this need?</summary>

It is multi-turn, because "its" refers to something from an earlier turn. The application must resend the relevant history, using a sliding window, a summary of older turns, retrieval of relevant past turns or key facts held as structured state.

</details>

<details>
<summary><strong>Q6 (Stretch).</strong> Constrained sampling guarantees a legal label. Name one thing it does not guarantee, and one thing that still affects the choice inside the legal set.</summary>

It does not guarantee the label is correct: a legal but wrong label gets through. Temperature and top_p still affect which legal token is sampled, as the demo shows with T = 0.3 against T = 3.0.

</details>

<details>
<summary><strong>Q7 (Stretch).</strong> A user says "This is the third time my query is unanswered!" Which intent is this, and what should the reply do?</summary>

It is a complaint. The reply should acknowledge, apologise and escalate to a human.

</details>

<details>
<summary><strong>Q8 (Medium).</strong> A window holds 200 tokens, the fixed part takes 75 and each turn takes 20. How many whole turns fit, and what are two ways to keep going after that?</summary>

125 tokens remain and 125 / 20 = 6.25, so 6 whole turns fit. After that, keep a sliding window of the last k turns, or summarise the older turns (retrieving relevant past turns or keeping key facts as structured state also works).

</details>

<details>
<summary><strong>Q9 (Stretch).</strong> Why can Instructor not constrain decoding on an API model, while Outlines can on a local one?</summary>

Constraining removes illegal tokens from the probability distribution at each decoding step, which needs direct access to the token probabilities. A local open model exposes them; an API model returns only text. Instructor therefore validates the text after generation and retries.

</details>

## Check yourself

- I can explain what temperature and top_p each change, and why they are tuned one at a time.
- I can work out a top_p nucleus by hand from a list of probabilities.
- I can write a JSON schema with a type, an enum and a required list.
- I can describe the guide, validate and constrain layers and say when each is enough.
- I can build a validate-and-retry loop that feeds the error back.
- I can work out how many turns fit in a context window and name two ways to keep a long conversation going.
- I can choose between clarification, confirmation, fallback and uncertainty-aware replies for a given situation.

## Where to go next

- **Next**: [Conversation state and memory](/docs/bits/conversational-ai/session-3/conversation-state-and-memory), where the stateless model meets a stateful system and the history, task state and user profile are kept outside the model.
- **Related**: [Prompting techniques](/docs/bits/conversational-ai/session-2/prompting-techniques), for the few-shot examples that the guide layer relies on, and [Weather agent hands-on](/docs/bits/conversational-ai/session-1/weather-agent-hands-on), where structured tool calls matter.
- **Course overview**: [Course map](/docs/bits/conversational-ai/course-map).
