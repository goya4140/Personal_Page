A 7B model's BF16 weights occupy roughly a dozen GiB. Why can reinforcement-learning training require several large-memory GPUs? Training also retains gradients, optimizer states, intermediate activations, and generation caches. Separate generation and training weight copies add further overhead.

This post reads Stephen Chung and Wenyu Du's **PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090**, based on [arXiv v1, November 27, 2026](https://arxiv.org/abs/2611.37942v1). Activation-guided gradient compression, low-bit rounding remainders, and shared weights make reinforcement-learning post-training of existing mathematical models fit consumer GPUs. **The 7.3 hours and $4.71 describe one configured post-training run, excluding pretraining from scratch, separate evaluation, and research-development costs.**

## 1. Topic: why does reinforcement learning consume memory and time?

Reinforcement learning with verifiable rewards, or RLVR, generates answers, checks them programmatically, and updates the model from rewards. An update typically includes multiple answer generations, grading, learning-signal calculation, backpropagation, and parameter updates.

Unlike supervised fine-tuning that reads prepared answers, online RLVR repeatedly generates long responses. One update may require dozens or hundreds of answers first. Long sequences also enlarge KV caches, activations, and backward computation.

Memory has persistent components, such as weights and Adam moments, and workload-dependent components, such as activations, temporary tensors, and generation caches. Reducing persistent state can enable single-GPU training without guaranteeing that every context length or batch size fits.

The question is **whether effective weight updates can be preserved while compressing training state and avoiding duplicate models, making RLVR experiments accessible to small teams**. This reduces post-training barriers without paying again for the foundation model's original pretraining.

## 2. Related work: compressing parameters versus compressing gradients

| Work | Core choice | Question for PocketRL |
| --- | --- | --- |
| [LoRA](https://arxiv.org/abs/2106.09685) | Freeze original weights and train low-rank adapters | Can original weights be updated with compact training state? |
| [GaLore](https://arxiv.org/abs/2403.03507) | Project gradients to reduce optimizer state | Can projection directions be found without materializing a large gradient and performing expensive decomposition? |
| [LoGRA](https://arxiv.org/abs/2610.06647) | Random gradient sketches, RowAdam, and predicted-KL step control for RLVR | How much gradient do random directions discard, and can directions be selected more purposefully? |

PocketRL's **ActGRA** chooses directions from input activations. It computes compact updates and maps them back to original weights, rather than maintaining a fixed-form LoRA parameter increment. Periodically changing subspaces mean cumulative changes need not remain within one low-rank subspace. Each update is still a low-rank approximation, not an exact equivalent of full Adam.

Low-precision training addresses another issue. BF16 reduces weight storage, but small updates can vanish under rounding. Conventional mixed precision retains FP32 master weights; this method stores smaller rounding remainders instead.

## 3. Questions: can compressed training still learn well?

We organize the paper around three questions.

1. **How can a compact gradient subspace retain useful learning signal?** Avoid both large storage and first constructing the full gradient.
2. **How can BF16 weights accumulate small updates?** Saving memory is insufficient if updates disappear.
3. **Does the complete system fit, cost less, and preserve useful performance?** Establish task outcomes and matched-workload comparisons before attributing gains through ablations.

These are our reading synthesis, not questions quoted from the authors.

## 4. Method: from generated rewards to compressed updates

![ActGRA and shared-weight PocketRL training](../assets/img/blog/pocketrl/overview.png "Figure 1. Original Figure 3, PDF page 3. Left: fit a projection basis from activations, optimize in compact coordinates, and update original weights. Right: generation and training share BF16 weights with small rounding remainders. Original vector figure rendered as PNG without redrawing.")

### Step 1: generate with an existing model and obtain programmatic rewards

Main experiments use Dr. GRPO. A rollout samples **16 problems and eight answers per problem**, producing 128 candidates capped at 3,000 response tokens. A program extracts and checks final answers; group-relative rewards supply the policy-gradient signal.

This needs neither human ratings for every answer nor an LLM judge in place of mathematical checking. However, a correct final answer does not verify every reasoning step, and the reward program may have edge cases.

### Step 2: fit low-rank directions from activations without storing full gradients

For a matrix \(W\in\mathbb R^{d\times k}\), its gradient is a sum of outer products of output gradients and input activations:

\[
G=\sum_t g_tx_t^\top,\qquad
S=GQ=\sum_t g_t(Q^\top x_t)^\top.
\]

With r projection directions, S has shape d × r. The second expression permits direct accumulation from projected activations without storing d × k gradient G first. The default is **r = 128**, targeting attention and MLP weight matrices.

ActGRA collects sampled-sequence activations from the current batch, mixes them with a random Gaussian matrix, and QR-factorizes the transpose to obtain orthonormal Q. Direction selection follows observed input features rather than arbitrary directions in the whole input space.

For a uniformly random r-dimensional subspace and a fixed gradient, the expected retained squared-gradient norm is r / k. The activation-fitted bound depends on activation-spectrum concentration and upstream gradients. **It does not guarantee high retention on every task.** The theorem using all batch activations also differs from practical sampling and numerical perturbation.

### Step 3: optimize in compact coordinates, then lift the update

First moments occupy d × r entries; the RowAdam-style second moment uses one scalar per row. The compact update U is lifted through \(UQ^\top\) to change original weights, with dimension-dependent scaling.

The basis is refitted every **eight updates**. Old momentum coordinates must first be interpreted in the old basis and projected into the new one. Row-scalar second moments need no corresponding coordinate transformation. Changing orthonormal coordinates within the same subspace leaves this update invariant in theory; moving to a different subspace can still discard momentum components.

Our static inspection of the [official ActGRA implementation](https://github.com/dualverse-ai/pocketrl/blob/ab1aa2da0af22f4ac75e579440e7b3b205a6e38d/pocketrl/actgra.py) confirms hooks for projected activations and compact gradients, plus chunked lifting to bound temporary allocations. The current implementation freezes input embeddings and the output head, updating decoder linear weights and selected smaller parameters. It should not be described as training every individual model parameter.

### Step 4: retain BF16 weights plus four bits of rounding error

If an update is smaller than the BF16 representable spacing, rounding may return the old value. PocketRL saves the unapplied difference and combines it with the next update before rounding again:

\[
u_t=w_t+e_t+\Delta w_t,\qquad
w_{t+1}=\operatorname{round}_{\mathrm{BF16}}(u_t).
\]

Here e is the quantized rounding remainder. The paper expresses it relative to local BF16 spacing and stochastically rounds it into a four-bit count. This remains approximate rather than full FP32 precision. **Sixteen-bit weights plus four-bit remainders total 2.5 bytes per corresponding weight**; the model weights themselves are not four-bit.

Generation uses the same BF16 weights, avoiding an independent inference copy. Formal 1.5B main runs use **eight-bit** remainders, while 7B and 27B use four bits. Separate precision ablations test whether four bits suffice; not every main run uses four bits.

### Step 5: turn reduced state into a feasible single-GPU run

| Persistent 7B component | Standard, GiB | PocketRL, GiB |
| --- | ---: | ---: |
| Independent inference weights | 14.19 | Shared with training |
| BF16 training weights | 14.19 | 14.19 |
| FP32 master weights | 28.37 | — |
| Rounding remainder | — | 3.04 |
| Optimizer state | 56.74 | 0.61 |
| Rounded source total | 113 | 18 |

*Source: Table 1, PDF page 6.*

**The 84% reduction concerns this persistent storage budget, not arbitrary peak training memory.** The formal 7B run peaks at 22.5 GiB, leaving additional requirements for activations, generation caches, and temporary updates. Fitting a 32-GB RTX 5090 remains conditional on response length, context, and implementation settings.

## 5. Experiments: complete training before mechanism analysis

### Main evaluation: does post-training preserve mathematical performance?

Training uses **8,552 MATH level 3–5 problems**, excluding held-out problems. The 1.5B, 7B, and 27B schedules use **700, 500, and 100 updates**, with three training seeds per method. Dense, LoGRA, and ActGRA all run inside PocketRL. Dense uses standard Adam; LoGRA uses its RowAdam and predicted-KL controller, making these comparisons of complete training configurations.

Evaluation has **1,547 questions**. Official preparation code lists 500 MATH-500, 30 AIME 2024, 30 AIME 2025, 40 AMC 2023, 272 Minerva Math, and 675 OlympiadBench questions. Programmatic grading uses temperature one, top-p one, a 3,000-token response limit, and 4,096-token context.

**Avg@8 averages correctness over eight independently sampled answers per question. It is not pass@8 or best-of-eight selection.** The six-set mean weights datasets equally rather than pooling all questions. Parentheses below are standard errors across three training seeds, not response standard deviations or 95% confidence intervals.

| Model / method | MATH-500 | AIME24 | AIME25 | AMC23 | Minerva | Olympiad | Six-set mean |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1.5B Base | 21.9 | 2.5 | 1.7 | 16.3 | 5.4 | 12.6 | 10.0 |
| 1.5B Dense | 64.5 (0.3) | 13.2 (0.9) | 5.7 (0.6) | 44.5 (0.4) | 24.8 (0.3) | 29.3 (0.2) | 30.3 (0.2) |
| 1.5B LoGRA | 69.2 (0.4) | 12.1 (2.1) | 7.6 (0.5) | 45.2 (0.6) | 27.7 (0.5) | 32.8 (0.2) | 32.5 (0.2) |
| 1.5B ActGRA | 70.0 (0.5) | 10.8 (0.7) | 8.5 (0.8) | 47.5 (0.7) | 27.1 (0.3) | 33.8 (0.4) | 32.9 (0.2) |
| 7B Base | 30.2 | 10.8 | 2.5 | 20.0 | 7.2 | 9.5 | 13.4 |
| 7B Dense | 76.1 (0.4) | 22.2 (1.6) | 9.3 (0.9) | 60.6 (1.6) | 33.7 (0.6) | 38.7 (0.2) | 40.1 (0.7) |
| 7B LoGRA | 77.6 (0.4) | 24.4 (1.0) | 11.7 (0.4) | 61.7 (0.7) | 34.8 (0.8) | 40.6 (0.6) | 41.8 (0.3) |
| 7B ActGRA | 79.9 (0.6) | 23.9 (2.2) | 12.5 (0.9) | 63.2 (1.3) | 36.4 (0.5) | 42.0 (0.5) | 43.0 (0.2) |
| 27B Base | 80.8 | 25.8 | 25.4 | 66.6 | 41.2 | 47.4 | 47.9 |
| 27B ActGRA | 94.3 (0.4) | 51.1 (1.9) | 44.3 (0.4) | 86.4 (1.9) | 49.8 (0.7) | 62.5 (0.4) | 64.7 (0.3) |

*Source: Table 3, PDF page 9. Smaller backbones are Qwen2.5-Math; the 27B backbone is Qwen3.8.*

ActGRA's six-set means exceed Dense and LoGRA at 1.5B and 7B, but individual results vary. Its 1.5B AIME24 score is below Dense, and 7B AIME24 is slightly below LoGRA. Reduced overfitting to reward noise is the authors' hypothesis, not an independently established causal mechanism.

The 27B mean improves **47.9 → 64.7**, demonstrating feasibility at a larger size. No corresponding 27B Dense or LoGRA quality control establishes the methods' relative ranking there.

![Learning curves for the three training configurations](../assets/img/blog/pocketrl/curves.png "Figure 2. Original Figure 4, PDF page 8. Left: MATH-500; right: six-set mean. Top: 1.5B; bottom: 7B. Lines average three seeds and shading shows one standard error. Original vector figure rendered as PNG without redrawing.")

### Complete-run costs: what does $4.71 describe?

| Formal main run | Updates | GPU configuration | Peak GiB/GPU | Hours | Estimated USD |
| --- | ---: | --- | ---: | ---: | ---: |
| 1.5B Dense | 700 | 1 × RTX 5090 | 25.6 | 10.1 | 6.53 |
| 1.5B LoGRA | 700 | 1 × RTX 5090 | 27.4 | 8.8 | 5.66 |
| 1.5B ActGRA | 700 | 1 × RTX 5090 | 15.8 | 8.2 | 5.31 |
| 7B Dense | 500 | 2 × H100 | 74.5 | 7.8 | 46.42 |
| 7B LoGRA | 500 | 1 × RTX 5090 | 31.3 | 12.3 | 7.93 |
| 7B ActGRA | 500 | 1 × RTX 5090 | 22.5 | 7.3 | 4.71 |
| 27B ActGRA | 100 | 4 × RTX 5090 | 31.1 | 9.1 | 23.53 |

*Source: Table 3. Costs describe an individual run, not all three seeds and ablations combined.*

Prices were collected on **November 25, 2026**, with a mean RTX 5090 rate of **$0.645 per GPU-hour**. Multiplying roughly 7.3 hours by that rate approaches $4.71, allowing for rounding. Costs exclude separate evaluation, idle time, and storage, as well as pretraining and development. This is not a guaranteed current offer on arbitrary rental platforms.

The 1.5B run lasts 8.2 hours versus 7.3 for 7B, but it performs 700 rather than 500 updates. This does not mean larger-model updates are faster. The fixed-workload PocketRL/5090 benchmark takes **1.8 versus 2.2 hours** for 100 updates at 1.5B and 7B.

One rollout can generate up to 128 responses of 3,000 tokens: **384,000 generated tokens per round**, or **192,000,000** across 500 such rollouts. These are teaching upper bounds, not measured totals, and exclude evaluation. The code can also skip optimizer updates for rollouts without usable reward variation. Five hundred updates should not be mistaken for backpropagation on just 500 short examples.

### System evaluation: matched work across 100 RL updates

A separate benchmark fixes 16 prompts, eight samples each, and a 3,000-token response limit. After one warm-up update, the next ten updates' average time is extrapolated to 100. It is a workload estimate rather than a number to linearly combine with the complete-run table.

Below are all **7B / RTX 5090** configurations. Each codebase uses the smallest feasible GPU count, testing up to eight. Some use CPU offloading; PocketRL does not.

| Codebase | GPUs | CPU offload | Peak GiB/GPU | Hours / 100 updates | USD / 100 updates |
| --- | ---: | --- | ---: | ---: | ---: |
| PocketRL | 1 | No | 22.5 | 2.2 | 1.40 |
| Oat | 2 | Yes | 31.3 | 5.0 | 6.42 |
| verl | 4 | Yes | 31.4 | 4.8 | 12.45 |
| OpenRLHF | 2 | Yes | 31.2 | 5.9 | 7.58 |
| LoGRA | 4 | No | 31.0 | 3.0 | 7.63 |
| TRL | 2 | Yes | 31.4 | 12.1 | 15.67 |

*Source: Table 2, PDF page 6. LoGRA here is an external codebase; the earlier quality experiment implements LoGRA inside PocketRL.*

The next-cheapest 7B configuration across hardware choices is also Oat: $1.40 versus $6.42 saves approximately **78%**. At 27B, PocketRL on four 5090s costs **$23.59 per 100 updates**, versus the next-cheapest LoGRA on eight H100s at **$102.82**, roughly **77%** lower. Other tested codebases run out of memory on eight 5090s. The $23.59 benchmark estimate and $23.53 formal-run cost use distinct measurement scopes; both are retained rather than silently merged.

Cheaper does not mean universally faster. On H100s at 27B, PocketRL takes **4.3 hours on four GPUs**, while LoGRA takes **3.9 hours on eight**. Savings reflect GPU counts, rental rates, generation, synchronization, and optimization implementations, not one formula alone.

### Released-model comparison: competitive rather than universally best

| Same-base 7B model | MATH-500 avg@8 | Six-set mean | Estimated training USD |
| --- | ---: | ---: | ---: |
| PocketRL / ActGRA | 79.9 | 43.0 | 4.71 |
| RePO-Zero | 74.1 | 38.3 | 54 |
| Oat-Zero | 79.4 | 45.0 | 112 |
| SimpleRL-Zoo | 76.3 | 41.1 | 788 |
| PRIME-Zero | 80.8 | 42.5 | 1077 |
| ExGRPO | 82.7 | 45.2 | 944 |
| GPG-Zero | 72.9 | 40.3 | 613 |

*Source: Table 3. Released models use their respective training prompts. Cost estimates combine disclosed totals, hardware/runtime calculations, and extrapolation where required.*

$4.71 is about **8.7%** of the cheapest released comparator's $54: this is the reference behind “less than 9% of the cost.” It is not a matched-recipe cost reduction across all training libraries. PocketRL exceeds the released 7B models' mean of **42.1%**, but remains below Oat-Zero and ExGRPO overall and loses individual metrics.

At 1.5B, PocketRL averages **32.9%** versus the two released comparators' mean of **33.2%**. Oat-Zero scores **35.9%** at $99 and ExGRPO **30.4%** at $689. The supported conclusion is low cost with competitive performance, not universal superiority under identical training budgets.

### Ablations and mechanism: do directions and remainders matter separately?

![Gradient retention, projection-basis, and weight-format analyses](../assets/img/blog/pocketrl/ablation.png "Figure 3. Original Figure 5, PDF page 8; all panels analyze 1.5B. Left: retained squared-gradient norm. Middle: replacing the projection basis. Right: BF16, remainder widths, and FP32 master weights. Original figure rendered as PNG without redrawing.")

At **1.5B and rank 128**, ActGRA retains **45.5%** of squared-gradient norm versus **7.3%** for orthonormalized random directions. Measurements average three checkpoints, 42 matrices, and two batches with fitting/measurement roles swapped. This is neither the percentage of trained parameters nor an accuracy improvement; substantial gradient content is still discarded.

Replacing only ActGRA's basis with a random projection, without LoGRA's KL controller, lowers step-500 MATH-500 from **68.2% to 55.4%**, more directly supporting fitted directions. A separate precision experiment drops from **69.05% to 60.9%** without the four-bit remainder; four-bit, eight-bit, and FP32-master variants perform similarly. These are separate configurations and should not be merged with the formal three-seed endpoint of 70.0%.

Learning rate matters: ActGRA scores **68.8%** at 4e-6 versus default 1e-6, but falls to **51.7%** at 1e-5. LoRA also reaches **68.8%** at its best tested rate. It runs out of memory in the corresponding rank-128 single-GPU 7B profile and is excluded from main quality runs. This does not establish infeasibility for every LoRA rank, quantization, or target-module configuration.

## 6. Our reflections

### Topic: what this field is studying

PocketRL treats retained training state as a design variable. Gradients need not always exist as full matrices, and weights need not always have complete FP32 master copies. The key tests are whether compressed signals support task improvement and whether implementation converts storage savings into useful experimentation.

Section 6 also discloses that an rStation autonomous research agent found the core methods and initial code. The authors then reproduced and extended experiments outside the platform, added models and seeds, revised the manuscript, and restructured the code. This illustrates agent-generated candidates followed by human verification and extension, not an independent evaluation of platform success rates or fully unattended research.

### Limitations: what remains unresolved

First, evidence covers one model family and six mathematics datasets; reliability for code, long contexts, and multi-turn tool use is unknown. Second, the full method changes projection, optimization, and precision together; limited seeds and ablations do not explain every generalization effect. Third, rental quotes and short profiling extrapolations do not represent an entire research project's bill. Longer responses, low useful-reward rates, and hardware utilization can change costs.

### Directions: how these issues could be tested

For the first issue, evaluate code and long-horizon tasks under matched reward budgets, tracking layer retention, failures, and general-capability regressions. For the second, fix code paths, optimizer, and precision while changing projection selection and refresh intervals individually, with more seeds and paired comparisons. For the third, record full-run generated tokens, usable-update rates, evaluation time, peak memory, and GPU-hours, then provide costs recomputable under current rates. These are our proposed experiments.

*Sources: [paper v1](https://arxiv.org/abs/2611.37942v1) and source files, [project page](https://dualverse-ai.github.io/pocketrl/), and [official code commit](https://github.com/dualverse-ai/pocketrl/tree/ab1aa2da0af22f4ac75e579440e7b3b205a6e38d). Code was inspected statically; no training or benchmark reproduction was run. Our Figures 1–3 reproduce original Figures 3, 4, and 5 by Stephen Chung and Wenyu Du under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), rendered from original vector assets without redrawing. Tables retain source scopes; budget explanations and upper-bound calculations are our analysis.*
