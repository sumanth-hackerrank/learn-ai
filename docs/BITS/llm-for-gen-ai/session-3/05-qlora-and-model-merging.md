---
id: bits-llm-qlora-merging
title: "QLoRA, quantisation and model merging"
sidebar_label: "5 · QLoRA and merging"
sidebar_position: 5
slug: /bits/llm-for-gen-ai/session-3/qlora-and-model-merging
description: "How storing a frozen model in 4 bits makes LoRA fit on one GPU (NF4, double quantisation, paged optimisers), and how model merging combines fine-tuned models into one without extra inference cost."
tags: [bits, llm]
---

import Infographic from '@site/src/components/Infographic';

> **Source:** BITS AIMLCZG536, Module 2 (Pre-training and fine-tuning)

**In one line.** QLoRA keeps the frozen base model in 4 bits and trains small LoRA matrices in 16 bits on top, and model merging averages the weights of fine-tuned models into one model that costs the same to run as a single one.

:::tip Before you start

- What LoRA adds to a frozen weight matrix, and why B starts at 0 ([LoRA](/docs/bits/llm-for-gen-ai/session-3/lora)).
- Why full fine-tuning is too costly and what the PEFT families are ([PEFT and adapters](/docs/bits/llm-for-gen-ai/session-3/peft-and-adapters)).
- Why a pre-trained model is a set of weight matrices ([Pre-training recipes](/docs/bits/llm-for-gen-ai/session-2/pre-training-recipes)).

Reading time: about 35 minutes. After this chapter you can:

- compute the memory of a model at 32, 16, 8 and 4 bits, and the overhead of the scale constants;
- explain what NF4, double quantisation and paged optimisers each fix, and how the QLoRA forward and backward pass runs;
- merge two fine-tuned models by weight averaging or SLERP, and say when it works and when it does not.

:::

## In 30 seconds

A big model is like a huge atlas that will not fit in your bag. You can photocopy every page at lower quality and the atlas now fits, and you can still find your way. That is quantisation. QLoRA keeps the low-quality atlas frozen and lets you add sticky notes (the LoRA matrices) in full quality. Only the notes change. Model merging is a different trick: you have two people who each annotated the same atlas for a different trip, and you blend their notes into one atlas. You carry one book, not two.

:::note Not covered yet in class
The class stopped after LoRA, adapters and a short answer about model merging. QLoRA (quantisation and the 4-bit flow) was left for the next session, and the hands-on part is taught in a later lab session ("webinar 2"). The QLoRA material below comes from the course slides, and the experiments were added for this site.
:::

## Words you will meet

| Term | Plain meaning | Tiny example |
| --- | --- | --- |
| Quantisation | Storing each weight with fewer bits to cut size and latency | FP32 (32 bits) to INT8 (8 bits) |
| NF4 | 4-bit NormalFloat: 16 levels placed at the quantiles of a normal distribution | More levels near 0, where most weights sit |
| Block | A group of weights (64) that share one scale constant | One FP32 scale per 64 weights |
| Double quantisation | Quantising the scale constants themselves to 8 bits | Overhead falls from 0.5 to about 0.127 bits per weight |
| Paged optimiser | Optimiser state that moves to CPU memory when the GPU runs short | A long sequence causes a memory spike |
| BF16 | A 16-bit floating-point format with the range of FP32 | The LoRA matrices are trained in it |
| Dequantise | Convert 4-bit values back to BF16 for one matrix multiplication | Done on the fly, then discarded |
| Model merging | Combining several compatible fine-tuned models or adapters into one model | Average two models layer by layer |
| SLERP | Spherical linear interpolation: blend two weight vectors along an arc | A merge method listed on community model cards |
| Model soup | The average of the weights of several fine-tuned models | Better accuracy, same inference time |

```mermaid
flowchart LR
  B["Pre-trained model<br/>16-bit"] --> Q["Quantise to 4-bit NF4<br/>frozen"]
  Q --> L["Add LoRA A and B<br/>BF16, trainable"]
  L --> T["Fine-tune<br/>only A and B update"]
  T --> M["Optionally merge<br/>with other fine-tunes"]
  M --> D["One deployable model"]
```

## The idea in plain words

LoRA already shrinks what we train. The frozen base model, however, still sits in memory in 16 bits. For a 65B model that is 130 GB before any training step. QLoRA attacks that second cost. It stores the frozen weights in 4 bits, so they take a quarter of the space, and keeps the small trainable part in 16 bits so the learning stays accurate.

Merging answers a different question. After fine-tuning you may hold several models that share one base: a chat model, a code model, a maths model. Running all of them and combining answers (an ensemble) costs several times the compute. Merging combines the weights once, and inference runs a single model.

## Worked example, step by step

First, memory by hand. A weight in FP32 takes 32 bits = 4 bytes. A 7B model has 7 x 10^9 weights.

1. FP32: 7 x 10^9 x 4 bytes = 28 GB.
2. BF16 (16 bits = 2 bytes): 14 GB.
3. INT8 (1 byte): 7 GB.
4. 4-bit (0.5 byte): 3.5 GB.

In words: memory is the number of weights times the bits per weight divided by 8, so each halving of the bits halves the model.

Next, quantise one block of four weights to 4 bits. The weights are 0.10, -0.04, 0.02 and -0.20.

5. The largest absolute value is 0.20. Divide every weight by it: 0.5, -0.2, 0.1, -1.0. The 0.20 is the scale constant we must store.
6. A 4-bit code has 16 levels. Spread them evenly over -1 to 1 and the gap is 2 / 15 = 0.1333.
7. Snap each scaled weight to the nearest level: 0.5 goes to 0.4667 (level 11), -0.2 is exactly level 6, 0.1 goes to 0.0667 (level 8), -1.0 is level 0.
8. Multiply back by 0.20: 0.0933, -0.04, 0.0133, -0.20. The errors are -0.0067, 0, -0.0067 and 0.

In words: we keep a small integer per weight plus one scale per block, and rebuild an approximation when we need the number.

Last, the scale constants. With a block of 64 weights and one FP32 scale (32 bits) per block, the overhead is 32 / 64 = 0.5 bits per weight.

9. Quantise those scales to 8 bits: 8 / 64 = 0.125 bits per weight.
10. The 8-bit scales need their own FP32 constants. Using one per 256 scales adds 32 / (64 x 256) = 0.002 bits. Total about 0.127.

```mermaid
flowchart TD
  W["Weights in a block of 64"] --> S["Find absmax = scale"]
  S --> C["Snap scaled values<br/>to 16 levels"]
  C --> I["Store 4-bit indices<br/>plus the scale"]
  I --> R["Dequantise when needed<br/>index times scale"]
```

## Quantisation: what it is

- Quantisation is the process of reducing the precision of a model's parameters, for example from 32-bit floating point to 8-bit integer, to reduce model size and latency.
- Fewer bits per weight means a smaller file, less memory traffic and often faster inference.
- The price is rounding error, as the four-weight example showed. Everything below is about keeping that error small.
- The whole model can be quantised for serving. QLoRA uses it for training, and only on the frozen part.

## QLoRA: LoRA on a 4-bit base model

- QLoRA is LoRA on a 4-bit quantised base model: store the frozen base model in 4 bits, and train LoRA adapters in 16 bits (BF16).
- Compute happens in 16 bits. The 4-bit weights are dequantised to BF16 on the fly for each matrix multiplication, and gradients flow through them into the LoRA weights.
- Result: a 65B model can be fine-tuned on a single 48 GB GPU, matching 16-bit fine-tuning performance (the claim of the QLoRA paper; the experiments below do not test it).
- Three techniques make this work: NF4, double quantisation and paged optimisers.

### 4-bit NormalFloat (NF4)

- Weights are roughly normally distributed: most are small, a few are large.
- So the 16 levels are placed at normal-distribution quantiles. There are more levels near zero, where most weights are, and fewer in the tails.
- Compare with an even grid, which spends as many levels on rare large values as on the crowded middle.

### Double quantisation

- Each block of 64 weights needs an FP32 scale constant. That costs 0.5 bits per parameter.
- Quantising these constants to 8 bits cuts the overhead to about 0.127 bits per parameter.
- That saves about 3 GB on a 65B model.

### Paged optimisers

- Optimiser states (for example the running averages Adam keeps) use CUDA unified memory.
- When GPU memory spikes, for example on a long sequence, those states move to CPU RAM, and come back when needed.
- This prevents out-of-memory crashes.

## QLoRA fine-tuning flow

- Compression: the pre-trained base model is stored frozen in 4-bit NF4 format.
- LoRA matrices: small trainable matrices A and B are added in higher precision, BF16 by default, or FP16 on GPUs without BF16 support (for example a T4).
- Forward pass: 4-bit weights are dequantised on the fly to BF16 for each matrix multiplication, then discarded. Only the 4-bit copy stays in memory.
- Backward pass: gradients flow through the frozen weights, but only the LoRA weights A and B are updated.
- Benefit: memory-efficient fine-tuning with performance close to 16-bit LoRA or full fine-tuning.
- QLoRA is LoRA with a 4-bit quantised base model. The LoRA matrices are identical to standard LoRA and are kept in BF16. The layer output is h = W x + B A x, with W in 4-bit NF4 and frozen, B = 0 at the start, and A drawn from a normal distribution with a small variance.

```mermaid
flowchart LR
  X["Input x"] --> W4["W: 4-bit NF4<br/>frozen"]
  X --> A["A: BF16<br/>trainable"]
  W4 -->|"dequantise to BF16"| H["Add: h"]
  A --> Bm["B: BF16<br/>starts at 0"]
  Bm --> H
```

```mermaid
flowchart TD
  F["Forward pass<br/>dequantise W, multiply"] --> L["Loss"]
  L --> G["Backward pass<br/>gradient through frozen W"]
  G --> U["Update A and B only"]
  U --> F
```

## Where adapters take their input

A question that came up while adapters were discussed is worth keeping here, because QLoRA depends on it.

- With adapter fine-tuning we are updating the weights of the adapter layer, so the adapter's input is whatever the layer before it produces.
- Wherever you insert the adapter, its input is what comes from its previous place. If it is inserted after the fully connected layer, it receives that layer's output.
- You do not write this from scratch. A ready library lets you name which layers should get the adapter, and it does the wiring (taught in the lab session).
- The community also publishes LoRA and QLoRA adapters on model hubs. Search there before you train something someone has already shared. The filters on the left of a model page show how each model was created.

## Model merging

- Merging came up as a question about the "merges" tag on community model pages. There are many mathematical algorithms for merging two models, and people keep inventing new ones. One of them, seen on a model card, is the merge method SLERP.
- Only the basic idea is needed here: model merging combines two or more compatible fine-tuned models or adapters into a single model.
- It is most effective when the models share the same base architecture, and often the same base checkpoint.
- Unlike ensembling, merging produces one deployable model, so inference cost does not scale with the number of source models.
- A simple example is linear weight averaging: corresponding parameters from multiple fine-tuned models are averaged.
- The Model Soups paper showed that averaging multiple fine-tuned models can improve accuracy and robustness without increasing inference time.
- Community model cards often say which models were merged and with which tool and settings. Models published this way are community contributed, so you can publish yours too.

<Infographic
  src="/img/bits-llm/s3-s23-1.jpg"
  alt="Two models each have layers with weight matrices; the merged model's matrices are the alpha 0.5 weighted combination of the matching matrices, for example 0.12 and 0.06 give 0.09"
  caption="Look at the matching entries: each merged weight is the alpha-weighted mix of the matching weights"
/>

<Infographic
  src="/img/bits-llm/s3-s23-2.png"
  alt="Three 7B models, Llama 2 chat, Llemma and CodeLlama, are merged into one 7B chat, code and maths model"
  caption="Three specialists of the same size go in; one model of the same size comes out"
/>

```mermaid
flowchart LR
  M1["Chat model"] --> MG["Merge<br/>average the weights"]
  M2["Code model"] --> MG
  M3["Maths model"] --> MG
  MG --> OUT["One model<br/>same size, same latency"]
```

```mermaid
flowchart TD
  Q["Merge these models?"] --> S{"Same base<br/>architecture?"}
  S -->|"no"| N["Do not merge<br/>shapes differ"]
  S -->|"yes"| P{"Same base<br/>checkpoint?"}
  P -->|"yes"| G["Merge is most likely to work"]
  P -->|"no"| R["Possible but risky<br/>test it"]
```

:::note Added for this site
The slide's figure shows alpha = 0.5 for two models. The merged value is alpha x model 1 + (1 - alpha) x model 2, so 0.5 x 0.12 + 0.5 x 0.06 = 0.09, matching the picture. The slide shows 0.08 where 0.5 x 0.07 + 0.5 x 0.10 = 0.085, so it has truncated rather than rounded.
:::

## Code you can run

All five blocks ran in one Python 3.12 environment with PyTorch 2.15.0 and NumPy 2.5.4, offline, on CPU, on 15 November 2026. No real 4-bit library was used (bitsandbytes needs a GPU), so the quantiser is written by hand with the same idea.

### Quantise one block by hand, in code

We reproduce steps 5 to 8 of the worked example so the code and the pencil agree.

```python
import numpy as np

block = np.array([0.10, -0.04, 0.02, -0.20])
scale = np.abs(block).max()
scaled = block / scale
levels = np.linspace(-1, 1, 16)
idx = np.abs(scaled[:, None] - levels).argmin(axis=1)
restored = levels[idx] * scale

print("scale (absmax):", scale)
print("scaled to [-1, 1]:", np.round(scaled, 4))
print("level spacing:", round(float(levels[1] - levels[0]), 4))
print("level indices:", idx)
print("restored:", np.round(restored, 4))
print("errors:", np.round(restored - block, 4))
```

Output:

```text
scale (absmax): 0.2
scaled to [-1, 1]: [ 0.5 -0.2  0.1 -1. ]
level spacing: 0.1333
level indices: [11  6  8  0]
restored: [ 0.0933 -0.04    0.0133 -0.2   ]
errors: [-0.0067  0.     -0.0067  0.    ]
```

**Reading the output.** The indices 11, 6, 8 and 0 match the hand steps. The two errors of -0.0067 are the rounding cost of 4 bits. A wrong implementation that forgot the scale would give indices near the middle for every weight.

**Line by line.**

- `np.abs(block).max()` is the scale. The largest weight maps exactly to level 0 or 15, so it has no error.
- `scaled[:, None] - levels` builds a 4 by 16 table of distances, and `argmin(axis=1)` picks the nearest level per weight.
- `levels[idx] * scale` is the dequantise step: index, then scale.

### Memory and scale overhead

This block prints the memory table and the double-quantisation arithmetic, so we know what fits where.

```python
params_b = {"7B": 7e9, "65B": 65e9}
bits = {"FP32": 32, "BF16": 16, "INT8": 8, "NF4 (4-bit)": 4}

for name, n in params_b.items():
    print(name)
    for fmt, b in bits.items():
        gb = n * b / 8 / 1e9
        print(f"  {fmt:12s} {gb:7.1f} GB")

block = 64
single = 32 / block
second_block = 256
double = 8 / block + 32 / (block * second_block)
print("scale overhead, bits per weight")
print("  one level (FP32 scale per 64 weights):", round(single, 3))
print("  two levels (8-bit scale, FP32 per 256 scales):", round(double, 3))
saved = (single - double) * 65e9 / 8 / 1e9
print("  saved on 65B:", round(saved, 2), "GB")

total_bits = 4 + double
print("effective bits per weight with NF4 + double quant:", round(total_bits, 3))
print("65B weights at that rate:", round(65e9 * total_bits / 8 / 1e9, 1), "GB")
```

Output:

```text
7B
  FP32             28.0 GB
  BF16             14.0 GB
  INT8              7.0 GB
  NF4 (4-bit)       3.5 GB
65B
  FP32            260.0 GB
  BF16            130.0 GB
  INT8             65.0 GB
  NF4 (4-bit)      32.5 GB
scale overhead, bits per weight
  one level (FP32 scale per 64 weights):  0.5
  two levels (8-bit scale, FP32 per 256 scales): 0.127
  saved on 65B: 3.03 GB
  effective bits per weight with NF4 + double quant: 4.127
65B weights at that rate: 33.5 GB
```

**Reading the output.** The 7B column matches the hand numbers (28, 14, 7 and 3.5 GB). The saving of 3.03 GB on 65B agrees with the slide's "about 3 GB". The 65B model in 4 bits needs 33.5 GB for weights alone, which leaves room inside a 48 GB card for the LoRA matrices, their optimiser state and activations. We did not measure that total, so treat the "single 48 GB GPU" claim as the paper's, not ours.

**Line by line.**

- `n * b / 8 / 1e9` converts bits to bytes, then to gigabytes (10^9 bytes).
- `32 / (block * second_block)` is the cost of the second-level constants: one FP32 value shared by 64 x 256 weights.

### NF4 against an even grid

Does placing levels at normal quantiles really help? We quantise normally distributed weights with both grids, block size 64.

```python
import numpy as np
from statistics import NormalDist

rng = np.random.default_rng(0)
w = rng.normal(0, 0.02, size=64 * 4096).astype(np.float32)
blocks = w.reshape(-1, 64)

uniform = np.linspace(-1, 1, 16)

nd = NormalDist()
probs = (np.arange(16) + 0.5) / 16
q = np.array([nd.inv_cdf(float(p)) for p in probs])
nf = q / np.abs(q).max()

def quantise(blocks, levels):
    scale = np.abs(blocks).max(axis=1, keepdims=True)
    scaled = blocks / scale
    idx = np.abs(scaled[..., None] - levels).argmin(axis=-1)
    return levels[idx] * scale

for name, levels in [("uniform 16 levels", uniform), ("normal-quantile 16 levels", nf)]:
    deq = quantise(blocks, levels)
    err = deq - blocks
    print(name)
    print("  mean squared error: %.3e" % np.mean(err ** 2))
    print("  mean absolute error: %.3e" % np.mean(np.abs(err)))

print("levels near zero (normal-quantile):", np.round(nf[6:10], 3))
print("levels near zero (uniform):", np.round(uniform[6:10], 3))
print("share of weights with |w| below 1 sigma:", round(float(np.mean(np.abs(w) < 0.02)), 3))
```

Output:

```text
uniform 16 levels
  mean squared error: 4.070e-06
  mean absolute error: 1.712e-03
normal-quantile 16 levels
  mean squared error: 3.362e-06
  mean absolute error: 1.451e-03
levels near zero (normal-quantile): [-0.127 -0.042  0.042  0.127]
levels near zero (uniform): [-0.2   -0.067  0.067  0.2  ]
share of weights with |w| below 1 sigma: 0.682
```

**Reading the output.** Normal-quantile levels cut the mean squared error from 4.07e-06 to 3.36e-06, about 17 percent, and the mean absolute error from 1.71e-03 to 1.45e-03. The levels near zero are closer together (0.042 and 0.127 against 0.067 and 0.2), which is where 68 percent of the weights fall. The gain is modest, not dramatic.

**Line by line.**

- `probs = (np.arange(16) + 0.5) / 16` takes the middle of 16 equal slices of probability, and `inv_cdf` turns each into a normal quantile.
- `q / np.abs(q).max()` rescales the levels to -1 to 1 so they fit the absmax scaling.
- The `axis=1` and `[..., None]` shapes make every block use its own scale.

:::note Added for this site
Real NF4 uses a fixed table of 16 values that also contains an exact zero. The levels above are the plain quantile midpoints, so they show the idea but are not the exact NF4 table. The data are synthetic normal weights, and real weights have heavier tails, so the gain on a real model can differ.
:::

### One QLoRA layer: frozen 4-bit base, BF16 adapters

This block builds the layer from the slide: a 4-bit frozen W, trainable A and B in BF16, B = 0 at the start, and gradients that reach only A and B.

```python
import torch

torch.manual_seed(0)
d, k, r = 8, 8, 2
W = torch.randn(d, k) * 0.2
scale = W.abs().max()
levels = torch.linspace(-1, 1, 16)
idx = (W[..., None] / scale - levels).abs().argmin(-1)
W4 = idx.to(torch.uint8)
deq = (levels[W4.long()] * scale).to(torch.bfloat16)

A = torch.nn.Parameter((torch.randn(r, k) * 0.1).to(torch.bfloat16))
B = torch.nn.Parameter(torch.zeros(d, r, dtype=torch.bfloat16))
x = torch.randn(3, k).to(torch.bfloat16)
target = torch.randn(3, d).to(torch.bfloat16)

def forward(x):
    return x @ deq.T + (x @ A.T) @ B.T

base_out = x @ deq.T
print("stored base dtype:", W4.dtype, "| LoRA dtype:", A.dtype)
print("B = 0 output equals dequantised base:", torch.equal(forward(x), base_out))
print("quantisation error of base, max abs:", float((deq.float() - W).abs().max()))

loss = ((forward(x) - target) ** 2).mean()
loss.backward()
print("grad on A (all zero while B = 0):", bool(A.grad.abs().sum() == 0))
print("grad on B nonzero:", bool(B.grad.abs().sum() > 0))
print("base has grad:", deq.requires_grad)

with torch.no_grad():
    B -= 0.1 * B.grad
    A -= 0.1 * A.grad
print("after one update, output changed:", not torch.equal(forward(x), base_out))
print("trainable:", A.numel() + B.numel(), "of", W.numel(), "base weights")
```

Output:

```text
stored base dtype: torch.uint8 | LoRA dtype: torch.bfloat16
B = 0 output equals dequantised base: True
quantisation error of base, max abs: 0.046211183071136475
grad on A (all zero while B = 0): True
grad on B nonzero: True
base has grad: False
after one update, output changed: True
trainable: 32 of 64 base weights
```

**Reading the output.** With B = 0 the adapter adds nothing, so the layer starts exactly as the (quantised) base model. At that first step the gradient on A is zero, because A's gradient passes through B, which is zero; B gets a gradient, so after one update both move and the output changes. The base has no gradient: it is frozen. The last line is a toy size: with d = k = 8 and r = 2 the adapter is half the base. At real sizes, for example d = k = 4096 and r = 8, it is 65,536 against 16.8 million, which is 0.39 percent (computed by hand, not run).

**Line by line.**

- `idx.to(torch.uint8)` stores one small integer per weight. We keep it in a byte for clarity; real 4-bit storage packs two per byte.
- `deq` is rebuilt from the indices on every use in a real system, then discarded. Here we build it once to keep the code short.
- `(x @ A.T) @ B.T` is B A x written for row vectors.
- `base has grad: False` is the "frozen" claim, checked.

### Merging two fine-tuned models

Finally we test merging on a small regression problem. A base model is fine-tuned on task A (output depends on the first two inputs) and, separately, on task B (the last two inputs). Then we blend the weights.

```python
import torch
from torch import nn

def make(seed):
    torch.manual_seed(seed)
    return nn.Sequential(nn.Linear(4, 16), nn.Tanh(), nn.Linear(16, 1))

torch.manual_seed(1)
X = torch.randn(400, 4)
task_a = X[:, 0] * 2 + X[:, 1]
task_b = X[:, 2] * 2 - X[:, 3]
Xa, ya = X[:200], task_a[:200, None]
Xb, yb = X[200:], task_b[200:, None]

def train(model, x, y, steps=300):
    opt = torch.optim.Adam(model.parameters(), lr=0.02)
    for _ in range(steps):
        opt.zero_grad()
        loss = ((model(x) - y) ** 2).mean()
        loss.backward()
        opt.step()
    return model

def mse(model, x, y):
    with torch.no_grad():
        return float(((model(x) - y) ** 2).mean())

def blend(m1, m2, alpha):
    out = make(0)
    s1, s2 = m1.state_dict(), m2.state_dict()
    out.load_state_dict({k: alpha * s1[k] + (1 - alpha) * s2[k] for k in s1})
    return out

base = train(make(0), X[:50], (task_a + task_b)[:50, None], steps=100)
fa = make(0)
fa.load_state_dict(base.state_dict())
fa = train(fa, Xa, ya, 150)
fb = make(0)
fb.load_state_dict(base.state_dict())
fb = train(fb, Xb, yb, 150)

print("task A loss: A-model %.3f  B-model %.3f" % (mse(fa, Xa, ya), mse(fb, Xa, ya)))
print("task B loss: A-model %.3f  B-model %.3f" % (mse(fa, Xb, yb), mse(fb, Xb, yb)))
mid = blend(fa, fb, 0.5)
print("same base, alpha 0.5 merge: A %.3f  B %.3f" % (mse(mid, Xa, ya), mse(mid, Xb, yb)))

other = train(make(7), Xb, yb, 250)
bad = blend(fa, other, 0.5)
print("different init, alpha 0.5 merge: A %.3f  B %.3f" % (mse(bad, Xa, ya), mse(bad, Xb, yb)))

for alpha in [0.0, 0.25, 0.5, 0.75, 1.0]:
    m = blend(fa, fb, alpha)
    print("alpha %.2f  A %.3f  B %.3f" % (alpha, mse(m, Xa, ya), mse(m, Xb, yb)))
```

Output:

```text
task A loss: A-model 0.003  B-model 10.223
task B loss: A-model 10.669  B-model 0.003
same base, alpha 0.5 merge: A 2.615  B 2.785
different init, alpha 0.5 merge: A 3.899  B 3.093
alpha 0.00  A 10.223  B 0.003
alpha 0.25  A 5.809  B 0.693
alpha 0.50  A 2.615  B 2.785
alpha 0.75  A 0.646  B 6.227
alpha 1.00  A 0.003  B 10.669
```

**Reading the output.** Each specialist scores 0.003 on its own task and above 10 on the other. The 50-50 merge scores 2.6 and 2.8: far better than the wrong specialist, but far worse than the right one (0.003). Sliding alpha trades one task for the other almost smoothly: the merged model is a compromise, not a model that is good at both. The two tasks here pull the weights in different directions and the network is tiny, which is the hard case for merging.

The different-initialisation merge (3.9 and 3.1) is worse than the same-base merge on task A, but on task B it is not far off. We did not run enough seeds to claim that different starting points always fail. The sound reading is: merging from a shared checkpoint is the safer bet, and that is why it is the recommended setting.

**Line by line.**

- `fa.load_state_dict(base.state_dict())` starts the A specialist from the same base. This shared start is the "same base checkpoint" condition.
- `blend` builds a new model whose every tensor is alpha times the first plus (1 - alpha) times the second. That is linear weight averaging.
- `other = train(make(7), ...)` is a model with a different starting point, to test the "same checkpoint" advice.

### Linear averaging against SLERP

The slide figure shows linear averaging. Community cards also list SLERP, so we compute both on two small matrices that echo the slide's values.

```python
import numpy as np

m1 = np.array([[0.12, 0.07], [0.05, 0.11]])
m2 = np.array([[0.06, 0.10], [0.13, 0.09]])
print("linear, alpha 0.5:")
print(0.5 * m1 + 0.5 * m2)

def slerp(t, a, b):
    a_flat, b_flat = a.ravel(), b.ravel()
    cos = a_flat @ b_flat / (np.linalg.norm(a_flat) * np.linalg.norm(b_flat))
    theta = np.arccos(np.clip(cos, -1, 1))
    s = np.sin(theta)
    out = (np.sin((1 - t) * theta) / s) * a_flat + (np.sin(t * theta) / s) * b_flat
    return out.reshape(a.shape), theta

mid, theta = slerp(0.5, m1, m2)
print("angle between the two weight vectors (degrees):", round(float(np.degrees(theta)), 2))
print("slerp, t 0.5:")
print(np.round(mid, 4))
print("norms: m1 %.4f  m2 %.4f  linear %.4f  slerp %.4f" % (
    np.linalg.norm(m1), np.linalg.norm(m2),
    np.linalg.norm(0.5 * m1 + 0.5 * m2), np.linalg.norm(mid)))

a = np.array([1.0, 0.0])
b = np.array([0.0, 1.0])
lin = 0.5 * a + 0.5 * b
sl, _ = slerp(0.5, a, b)
print("orthogonal unit vectors: linear norm %.4f, slerp norm %.4f" % (np.linalg.norm(lin), np.linalg.norm(sl)))
```

Output:

```text
linear, alpha 0.5:
[[0.09  0.085]
 [0.09  0.1  ]]
angle between the two weight vectors (degrees): 32.23
slerp, t 0.5:
[[0.0937 0.0885]
 [0.0937 0.1041]]
norms: m1 0.1841  m2 0.1965  linear 0.1828  slerp 0.1903
orthogonal unit vectors: linear norm 0.7071, slerp norm 1.0000
```

**Reading the output.** The linear result 0.09, 0.085, 0.09, 0.10 matches the slide's figure (0.09 and 0.085 for the top row, and the slide's 0.09 for the lower left). SLERP gives slightly larger values because it follows an arc and keeps the length of the vector close to that of the inputs (0.1903 against 0.1828 for linear). For unit vectors at 90 degrees the effect is stark: linear averaging shrinks the length to 0.7071, SLERP keeps it at 1.0. We did not test whether this helps quality on a real model, so we cannot say SLERP merges are better, only that they behave differently.

**Line by line.**

- `cos` is the angle between the two weight matrices flattened into long vectors, and `theta` is that angle.
- The two sine factors are the SLERP weights. At t = 0.5 they are equal, and they sum to more than 1 when the angle is large, which restores the length.
- `np.clip(cos, -1, 1)` guards against a rounding error that would make `arccos` fail.

## When it does not help

- Quantisation cuts the memory of the base, not the work: the weights are dequantised at every matrix multiplication, so a 4-bit QLoRA step can be slower than a 16-bit LoRA step on a GPU that holds the model easily. We did not time it. If the 16-bit model fits, plain LoRA is the simpler choice.
- Rounding error is real: the toy block had errors of 0.0067 on weights of 0.02 to 0.10. QLoRA relies on the trainable BF16 adapters learning to compensate.
- Merging two specialists gives a compromise (2.6 and 2.8 against 0.003 in the run above), not a model that is as good as each one. It works best when the fine-tunes are small changes from the same base.
- Merging models with different architectures is not possible, because the weight shapes do not match.

## Common mistakes

1. **Thinking QLoRA trains a 4-bit model.** It feels right because the model is stored in 4 bits. In fact only the frozen copy is 4-bit. The trainable A and B are BF16, and gradients flow through the dequantised weights. Say "frozen 4-bit base, 16-bit adapters".
2. **Expecting QLoRA to be faster.** It feels right because the model is smaller. It saves memory, and the dequantise step adds work. Use it when the 16-bit model does not fit.
3. **Forgetting the scale constants.** It feels right to count 4 bits per weight. With 64 weights per block and an FP32 scale, the real figure is 4.5 bits, or about 4.127 with double quantisation. Count the constants.
4. **Treating merging as an ensemble.** It feels right because several models go in. An ensemble runs all of them; a merge makes one set of weights. The cost is a possible loss on each task, as the table of alphas showed.
5. **Merging unrelated checkpoints.** It feels right because the shapes match. Matching shapes only means the code runs; the weights must also line up, so start from a shared base checkpoint.

## Practice questions

<details>
<summary><strong>Q1 (Easy).</strong> How much memory do the weights of a 7B model need in BF16 and in 4 bits?</summary>

Memory is parameters times bits divided by 8. In BF16: 7 x 10^9 x 2 bytes = 14 GB. In 4 bits: 7 x 10^9 x 0.5 bytes = 3.5 GB. Add a little for the scale constants (about 0.127 bits per weight with double quantisation).

</details>

<details>
<summary><strong>Q2 (Easy).</strong> In QLoRA, which parts are 4-bit and which are trained?</summary>

The base weights W are stored in 4-bit NF4 and are frozen. The LoRA matrices A and B are kept in BF16 (FP16 on GPUs without BF16) and are the only trained parts. During a forward pass the 4-bit weights are dequantised to BF16 for the matrix multiplication and then discarded.

</details>

<details>
<summary><strong>Q3 (Medium).</strong> Why does NF4 place its levels at normal quantiles, and what did we measure?</summary>

Weights are roughly normal, so most sit near zero. Putting more levels there reduces the rounding error where most weights are. In our run on synthetic normal weights, mean squared error fell from 4.07e-06 (even grid) to 3.36e-06 (normal quantiles), about 17 percent.

</details>

<details>
<summary><strong>Q4 (Medium).</strong> A block of 64 weights has one FP32 scale. Show that quantising the scales to 8 bits saves about 0.37 bits per weight.</summary>

One FP32 scale per 64 weights is 32 / 64 = 0.5 bits per weight. With 8-bit scales it is 8 / 64 = 0.125, plus about 0.002 for the second-level FP32 constants (one per 256 scales), so 0.127. The saving is 0.5 - 0.127 = 0.373 bits per weight, which is 3.03 GB on 65B weights.

</details>

<details>
<summary><strong>Q5 (Medium).</strong> Two fine-tuned models have the weight 0.12 and 0.06 at the same position. What is the merged weight at alpha = 0.5, and at alpha = 0.75 for the first model?</summary>

Merged = alpha x first + (1 - alpha) x second. At 0.5: 0.06 + 0.03 = 0.09. At 0.75: 0.75 x 0.12 + 0.25 x 0.06 = 0.09 + 0.015 = 0.105.

</details>

<details>
<summary><strong>Q6 (Stretch).</strong> Why does merging cost nothing at inference, yet an ensemble does?</summary>

A merged model is one set of weights with the same shape as each source, so one forward pass costs the same as before. An ensemble must run every member and combine the outputs, so its cost grows with the number of models. The trade-off is quality: in our toy run the 50-50 merge was much worse on each task than its specialist.

</details>

<details>
<summary><strong>Q7 (Stretch).</strong> Why is a paged optimiser needed when the base model is already in 4 bits?</summary>

The optimiser state belongs to the trainable parameters and lives next to activations and gradients. A long sequence can spike activation memory beyond what the card holds. Paging moves the optimiser state to CPU RAM at that moment, so training slows down for a step instead of crashing with out-of-memory.

</details>

## Go deeper

Titles are as given on the course slides. Exact addresses, edition details and dates were not verified for this chapter, so search for the title.

- Research papers on the course list:
  - QLORA: Efficient Finetuning of Quantized LLMs.
  - LORA: Low-Rank Adaptation of Large Language Models.
  - Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time.
  - Prefix-Tuning: Optimizing Continuous Prompts for Generation.
  - Parameter-Efficient Transfer Learning for NLP.
  - The Power of Scale for Parameter-Efficient Prompt Tuning.
  - LLaMA-Adapter: Efficient Fine-tuning of Large Language Models with Zero-initialized Attention.
  - Multitask Prompted Training Enables Zero-shot Task Generalization.
  - Cross-task generalization via natural language crowdsourcing instructions.
  - Question Answering on SQuAD 2.0 Dataset.
  - Self-Instruct: Aligning Language Models with Self-Generated Instructions.
  - Super-NaturalInstructions: Generalization via Declarative Instructions on 1600+ NLP Tasks.
- Books on the course list:
  - Hands-On Large Language Models: Language Understanding and Generation, by Jay Alammar and Maarten Grootendorst, chapter 12.
  - Speech and Language Processing, by Daniel Jurafsky and James H. Martin, chapters 7 and 10.
- Web references on the course list: the Hugging Face documentation pages on transformers training, the PEFT LoRA package reference and the TRL SFT trainer; the Sebastian Raschka magazine articles "Practical tips for finetuning LLMs" and "LLM research insights: instruction masking and more"; two Lightning AI community tutorials (on LoRA, and on Llama-Adapter); and a Lightning AI template on efficient linear model merging for LLMs, which is the source of the merging figures. The NVIDIA NeMo QLoRA documentation is the source of the QLoRA diagram. A data-curation tool from NVIDIA NeMo is also on the list.

:::warning What was not verified
The slide claims (65B on one 48 GB GPU, matching 16-bit quality, 3 GB saved) come from the course material and the QLoRA paper; only the 3.03 GB arithmetic was recomputed here. The code uses a hand-written 4-bit quantiser, not bitsandbytes, and no real model was quantised, merged or timed. The hands-on with real libraries is taught in the later lab session.
:::

## Check yourself

- I can compute the memory of a model at 32, 16, 8 and 4 bits, including the scale constants.
- I can explain NF4, double quantisation and paged optimisers in one sentence each.
- I can describe which QLoRA parts are 4-bit and frozen, and which are BF16 and trained.
- I can merge two models by linear averaging and say when merging is likely to work.
- I can explain why a merged model is not an ensemble, and what it may lose.

## Where to go next

- Back to the idea QLoRA builds on: [LoRA](/docs/bits/llm-for-gen-ai/session-3/lora).
- For the other ways of making fine-tuning cheap: [PEFT and adapters](/docs/bits/llm-for-gen-ai/session-3/peft-and-adapters).
- For the data that fine-tuning learns from: [Instruction fine-tuning](/docs/bits/llm-for-gen-ai/session-3/instruction-fine-tuning).
- The hands-on with real libraries comes in the lab session on fine-tuning and decoding.
