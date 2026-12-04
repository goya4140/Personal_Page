Important action may occupy only a small part of a video frame. Processing the entire frame finely is expensive; shrinking it uniformly can erase objects, text, or motion details. Can previous observations tell us where to concentrate the next observation's limited sampling density?

This post reads **Ocula: Active Sparse Perception Makes Better Visual Encoders**, by Bixing Wu, Chenghan Yang, Lihe Yang, Yujia Zhang, Xiaoyang Wu, and Hengshuang Zhao, based on [arXiv v1, December 1, 2026](https://arxiv.org/abs/2612.02359v1). Ocula changes spatial sampling before visual encoding, preserving local detail around learned gaze while covering the whole frame. It trains visual adapters and a gaze predictor. Input and representation budgets decrease; actual speed requires separate measurement.

## 1. Topic: detail, frequency, and duration in video understanding

Video models face competing demands to see finely, frequently, and for long periods. Under a fixed budget, increasing spatial resolution may reduce frame coverage; increasing temporal frequency may require coarser views.

**Input patches processed by a visual encoder and visual tokens delivered to a language model are different costs.** Dense encoding followed by pruning shortens the language-model sequence but has already paid for dense vision computation. Reducing sampling before encoding can save that work, provided useful detail is retained.

Active perception introduces feedback: current observations guide later sampling, which determines future evidence. The difficulty is that decisions rely on incomplete information. An early omission may remain unknown to the policy, and changing scenes may prevent reacquisition.

## 2. Related work: from selecting encoded tokens to allocating observations

| Work | Budget mechanism | Relation to Ocula |
| --- | --- | --- |
| [DivPrune](https://arxiv.org/abs/2503.02175) | Select a diverse subset of encoded visual tokens | Reduces downstream input without removing completed dense encoding |
| [AutoGaze](https://arxiv.org/abs/2603.12254) | Learn autoregressive multiscale patch selection with a reconstruction objective | Also selects before encoding; its selector inspects the current frame being compressed |
| [OneVision-Encoder](https://arxiv.org/abs/2602.08683v3) | Organize sparse processing using codec information such as motion and residual signals | Provides an input-selection route informed by the current frame's coding signals |

Ocula instead uses **the main encoder's already acquired sparse observations to predict the next sampling location**. It does not send another dense observer to inspect the upcoming frame before choosing that frame's gaze. Gaze is a model-generated two-dimensional location, not a live human eye-tracking signal.

The intervention also differs from our earlier [Lobals reading](../blog/globals.html): Lobals recomputes existing hidden states, whereas Ocula allocates detail before acquiring visual representations. They address different budget decisions; this paper does not evaluate their combination.

## 3. Questions: how can limited observations guide future observations?

These are our organizing questions.

1. **How can a fixed patch count preserve local detail and global context?** A small crop alone can discard context, motivating continuous spatial allocation.
2. **How can gaze be predicted without downstream questions or future pixels?** The policy must use acquired sparse evidence and limited memory.
3. **Does learned placement improve the representation?** Evaluate the complete system first, then isolate placement using shared-encoder center and random controls, alongside measured costs.

## 4. Method: sample, encode, and predict the next gaze

![Ocula's video acquisition and gaze feedback pipeline](../assets/img/blog/ocula/pipeline.png "Figure 1. Original Figure 2, PDF page 3. Current gaze controls pre-encoding spatial sampling. The same encoder pass supplies video representations and features for predicting the next gaze. The feedback arrow controls the next observation. Original author vector figure rendered as PNG without redrawing.")

### Step 1: follow a fixed schedule and observe frame pairs

To match Qwen3-VL's visual input, each observation contains two temporally ordered frames sharing one gaze point. Frames are sampled every 0.3 seconds by default and paired consecutively, giving a nominal 0.6-second observation interval. A clip retains at most 256 frames; longer sequences are subsampled over the full clip, so actual intervals need not remain 0.6 seconds.

Episodes contain at most 16 frame pairs, starting with reset predictor state and centered gaze. Predictor memory resets, but all episode outputs remain in the clip representation. Timing is predefined: the present method learns spatial placement, not when to observe.

### Step 2: sample densely near gaze while retaining peripheral coverage

The warp nonuniformly resamples the full source image onto a regular output grid. Near gaze, an output patch covers a smaller source region and retains finer detail. Peripheral patches cover larger regions at coarser resolution. This is neither a gaze-only crop nor post-encoding token deletion.

![Spatial sampling under different warp strengths](../assets/img/blog/ocula/warp.png "Figure 2. Original Figure 3, PDF page 3. Gaze and patch budget remain fixed. Increasing alpha from 0.26 to 0.60 concentrates sampling near gaze and coarsens the periphery. The grid depicts source-image sampling, not a larger total patch count. Original figure rendered as PNG without redrawing.")

Density combines a uniform background and a gaze-centered Cauchy profile, with default strength alpha = 0.43 and boundary compensation. A boundary-preserving density flow constructs the mapping; footprint-adapted antialiasing reduces artifacts from coarse sampling.

The default is a **nominal spatial grid of 64 input patches per frame pair**. Joint embedding of the frames followed by 2 × 2 spatial merging produces **16 main-stream LLM visual tokens**. The dense reference uses 256 patches and 64 tokens. These counts refer to different stages and are not interchangeable.

### Step 3: one encoder pass forms both representations and the next gaze

Zero-indexed visual blocks 8 and 14 supply intermediate features. The predictor combines these with source positions, patch extents, current gaze, timing, and gaze history.

The 8B predictor has approximately **2.72 million parameters** and four recurrent memory slots with time-conditioned updates. Geometry matters because the same warped-grid location can represent different source positions and levels of detail.

The predictor scores source-space patch boxes, selects one, and predicts a continuous point inside it. Offsets are anchored to current gaze, permitting small adjustments or longer movements by selecting distant boxes. In compact form:

\[
(F_t,Z_t)=\operatorname{Enc}_{\theta}(\mathcal W(I_t;g_t)),\qquad
(g_{t+1},s_t)=P_{\vartheta}(F_t,\Gamma_t,s_{t-1}).
\]

The temporal distinction matters: observing \(I_t\) enables prediction of \(g_{t+1}\). Inspecting future-frame details first would be a different acquisition protocol.

### Step 4: acquire a representation once and reuse it across questions

Visual outputs, source positions, and timestamps form the video representation, including Qwen's auxiliary DeepStack streams. Acquisition sees neither downstream questions nor answer options. The frozen language model subsequently answers from the retained representation.

Multiple questions therefore share visual-acquisition cost. Questions and options still require processing; it does not mean all questions are answered with a single language-model execution. This gathers evidence for potential questions rather than searching online for the current question's answer region.

### Step 5: adapt the visual encoder, then train the gaze predictor

Stage one trains visual LoRA using video multiple-choice QA to adapt to sparse, warped inputs. Views mix stored preliminary-predictor trajectories and random locations. Stage two freezes the adapted encoder and trains the final gaze predictor. The language model stays frozen throughout.

| Stage | Training volume | Trainable components and key settings |
| --- | --- | --- |
| Visual adaptation | 13,091 videos, 142,108 questions | 17.7M LoRA parameters, rank 32; present each question group once at each of two warp strengths |
| Gaze learning | 8,934 videos, 385,246 labeled decisions | 2.72M predictor parameters, 10,000 updates; 16 episodes per update |

*Source: Appendix A.4, PDF pages 14–15. Video counts are within each stage; overlap prevents summing them as independent videos. Both 8B stages use four NVIDIA L20X GPUs. Complete GPU duration and expenditure are not reported.*

The offline teacher is **GPT-6.1-Sol**. It receives up to three recent higher-resolution past/current frames, a low-resolution current view, and the next observation's timestamps. It receives neither future pixels nor downstream questions and proposes up to three ranked candidate locations.

Training retains multiple acceptable targets. Target mass supervises box routing, while a weighted target density supervises coordinates within boxes, rather than first averaging positions. Two valid objects on opposite sides might otherwise average to irrelevant space in the middle; this is our teaching example for the loss motivation.

Teacher forcing decreases from 0.5 to zero during the first half of training. The second half continues supervised learning on observations induced by the predictor's own choices. Inference needs no teacher, but the method requires training; richer offline teacher views should not be confused with student-visible online evidence.

## 5. Experiments: overall effectiveness before component contributions

### Main evaluation: video multiple-choice QA on eight benchmarks

The main backbone is Qwen3-VL-8B-Instruct, evaluated on **12,993 clips and 39,141 questions**. Answers select the option letter with the highest next-token logit. Results are multiple-choice accuracies, not human preference ratings. Video-MME uses no subtitles. The paper checks disjoint training/evaluation video identifiers, but training splits from some benchmarks are used; not every benchmark represents an entirely unseen domain.

Table 1 compares complete methods. All entries below are accuracy percentages, higher-is-better. A nominal 1× budget corresponds to 16 LLM visual tokens per frame pair.

| Method | Input patches | LLM tokens | HRVideoBench | MME-VideoOCR | Perception Test | TOMATO | MotionBench | TempCompass | NExT-QA | Video-MME |
| --- | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Dense Uniform | 256 | 4× | 51.50 | 56.32 | 69.05 | 33.56 | 57.75 | 72.59 | 81.78 | 68.26 |
| Average Pooling | 256 | 1× | 48.50 | 46.98 | 62.89 | 30.39 | 53.12 | 71.39 | 78.58 | 62.96 |
| Medoid Selection | 256 | 1× | 50.50 | 49.93 | 66.18 | 31.20 | 55.14 | 70.70 | 79.75 | 63.96 |
| Random Drop | 256 | 1× | 51.50 | 49.66 | 66.93 | 29.51 | 53.95 | 69.18 | 79.51 | 64.15 |
| EVS | 256 | 1× | 52.50 | 53.02 | 66.54 | 30.12 | 54.42 | 69.11 | 79.34 | 66.19 |
| DivPrune | 256 | 1× | 53.00 | 50.55 | 66.51 | 30.80 | 55.07 | 69.18 | 79.57 | 65.48 |
| V-CAST | 256 | 1× | 53.50 | 49.73 | 66.83 | 30.73 | 54.54 | 69.81 | 79.17 | 64.33 |
| AutoGaze | 144 | 1× | 49.50 | 43.20 | 58.06 | 25.00 | 48.34 | 58.42 | 76.33 | 53.85 |
| OneVision | 64 | 1× | 48.00 | 44.51 | 60.31 | 28.37 | 52.65 | 69.30 | 79.26 | 58.96 |
| Ocula | 64 | 1× | 50.50 | 49.31 | 68.53 | 34.57 | 56.46 | 70.25 | 80.09 | 62.30 |

*Source: Table 1, PDF page 6. AutoGaze and OneVision patch counts are normalized to nominal token budgets. They use their released backbones and acquisition pipelines under per-video token caps, not a fully shared-backbone ablation.*

Ocula exceeds every tested token-pruning method on **Perception Test, TOMATO, MotionBench, and NExT-QA**, but not the other four benchmarks. For example, EVS scores **53.02%** on OCR versus **49.31%**, and **66.19%** on Video-MME versus **62.30%**. Ocula beats both patch-selection systems on all eight benchmarks, but those differences compare entire systems rather than gaze alone.

The strongest near-dense result is Perception Test: **68.53% versus 69.05%**, a **0.52-percentage-point** gap with roughly 75% fewer nominal input patches and LLM visual tokens. This does not establish preserved quality everywhere at one-quarter budget: Video-MME remains **5.96 points** below dense encoding.

### Placement controls: which gains come from learned gaze?

The next table combines Table 2 with evaluation denominators. Counts refer to questions, not videos.

| Benchmark | Questions | Uniform | Center | Random | Ocula |
| --- | ---: | ---: | ---: | ---: | ---: |
| HRVideoBench | 200 | 51.00 | 49.00 | 48.00 | 50.50 |
| MME-VideoOCR | 1,456 | 45.47 | 46.36 | 48.28 | 49.31 |
| Perception Test | 19,140 | 62.22 | 66.79 | 66.78 | 68.53 |
| TOMATO | 1,484 | 30.59 | 33.83 | 33.69 | 34.57 |
| MotionBench | 4,017 | 53.02 | 55.64 | 55.76 | 56.46 |
| TempCompass | 1,580 | 69.75 | 69.49 | 70.76 | 70.25 |
| NExT-QA | 8,564 | 76.93 | 79.16 | 79.19 | 80.09 |
| Video-MME | 2,700 | 62.44 | 61.37 | 61.96 | 62.30 |

**Uniform uses original pretrained weights. Center, Random, and Ocula share the adapted encoder, warp, schedule, and budget.** Differences from Uniform combine adaptation, spatial warping, and placement. Center and Random more directly test learned placement.

Ocula beats Uniform on six benchmarks and loses on two. It beats Center on all eight and Random on seven, losing by **0.51 points** on TempCompass. Equal-weight benchmark means improve **1.30 and 0.95 points** over Center and Random, respectively; these are not pooled-question improvements.

Effects vary by subtask. Explanatory Perception Test questions gain **11.99 points** over Uniform, still including adaptation effects; predictive questions tie Uniform. A separately trained 4B model beats Center on seven benchmarks and ties one, while beating Random on eight. This extends to another size in the same family, not every visual architecture. Accuracy-difference intervals and significance tests are not reported.

### Cost: 75.5% fewer visual FLOPs does not imply matching acquisition speedup

Measurements use RTX 4090, bfloat16, and batch size one: 12 videos per benchmark, one question each, for 96 questions with three timed passes. **Video decoding is excluded.** Vision includes sampling and encoding; Selector is per-pair selection or gaze prediction; Answer includes per-question LLM prefill and option scoring. Per-pair and per-question units cannot be added directly.

| Method | GFLOPs per pair | Vision, ms/pair | Selector, ms/pair | Answer, ms/question |
| --- | ---: | ---: | ---: | ---: |
| Dense Uniform | 226.7 | 16.4 | — | 355 |
| Average Pooling | 226.7 | 16.4 | 0.5 | 141 |
| Medoid Selection | 226.7 | 16.3 | 0.7 | 141 |
| Random Drop | 226.7 | 16.3 | 0.4 | 140 |
| EVS | 226.7 | 16.4 | — | 150 |
| DivPrune | 226.7 | 16.3 | 1.6 | 141 |
| V-CAST | 226.7 | 16.2 | — | 168 |
| Uniform | 55.3 | 13.7 | — | 142 |
| Ocula | 55.5 | 17.9 | 0.9 | 141 |

*Source: Table 3, PDF page 7, and Appendix B.5. Dashes follow the source and do not justify independently assigning zero cost to work fused into other stages.*

The change from **226.7 to 55.5 GFLOPs** saves approximately **75.5%**. Yet Ocula acquisition takes about **17.9 + 0.9 = 18.8 ms/pair**, roughly **5.1 ms** more than sparse Uniform's 13.7 ms and not faster than the 16.4-ms dense vision stage. The appendix notes underutilization in small-batch ViT execution; warp layout and antialiased resampling alone account for about 4.0 ms.

Ocula's 141-ms answer stage is shorter than Dense Uniform's 355 ms because the LLM receives fewer tokens. **That is not a demonstrated 2.5-times speedup of the entire video system.** Total time also depends on frame pairs, questions, and reuse of acquisition.

### Diagnostic: does allocating detail near evidence recover answers?

From ViCaS questions outside the visual QA adaptation set, the authors select cases that dense uniform sampling answers correctly and sparse uniform sampling misses. Decodability and usable evidence requirements leave **2,000 questions from 1,735 source videos**. All conditions share the adapted encoder, warp, and sparse budget.

| Placement | Uses question-specific evidence annotations? | Recovered / 2,000 | Recovery |
| --- | --- | ---: | ---: |
| Random | No | 733 | 36.65% |
| Center | No | 799 | 39.95% |
| Ocula | No | 823 | 41.15% |
| Off, away from evidence | Yes | 699 | 34.95% |
| On, near evidence | Yes | 918 | 45.90% |

*Source: Appendix D.2, Table D.1, PDF page 23.*

On recovers **219 more answers, or 10.95 points**, than Off. This supports the influence of allocating fine sampling near relevant regions in the same frames. Without question or evidence annotations, Ocula recovers **90 more answers than Random, or 4.50 points**, and **24 more than Center, or 1.20 points**.

This diagnostic is selected for sparse-uniform failures. **41.15% is not full-dataset accuracy.** On and Off use privileged evidence, not deployable question-independent acquisition policies. Off still covers the whole frame coarsely and need not make evidence completely invisible.

![Local detail and answer examples under different gaze placements](../assets/img/blog/ocula/recovery.png "Figure 3. Original Figure 8, PDF page 8. Selected cases where Ocula is correct and all three other policies are wrong. Insets compare sampling of the same source region. Multipliers denote local linear sampling density, not total token growth or accuracy gains. Original figure rendered as PNG without redrawing.")

### Budgets and variants: stronger focus is not always better

At the same nominal token rate, the authors compare pair allocations of “32 patches / 0.3 seconds,” “64 / 0.6 seconds,” and “128 / 1.2 seconds.” More patches with fewer observations improve all eight benchmarks in these settings. Frequent coarse views do not fully compensate for lost detail. Actual token counts vary with grid rounding and frame caps; these are not equal-FLOPs or equal-latency experiments.

Increasing alpha from 0.43 to 0.60 raises MotionBench by **1.02 points** but lowers HRVideoBench by **2.00 points**, with smaller changes elsewhere. Focusing more tightly sacrifices peripheral detail and offers no universal gain. Preliminary-trajectory versus final-predictor comparisons also change supervision and features, so they do not independently isolate recurrent memory or one loss term.

## 6. Our reflections

### Topic: what this field is studying

The object of study is information acquisition: letting previous evidence guide limited sampling before a representation is formed. Its value is making evidence acquisition a learned decision while retaining information useful for multiple future questions.

### Limitations: what remains unresolved

First, question-independent acquisition enables reuse but can miss a later question's needed region, with no second chance in a changing scene. Second, adaptation and placement need separate evaluation; existing controls do not isolate every internal component, and statistical uncertainty remains unreported. Third, lower FLOPs do not translate proportionally into latency benefits; warping and deployment concurrency affect the trade-off.

### Directions: how these issues could be tested

For the first issue, add question-triggered observations to a general representation and estimate evidence sufficiency, testing brief targets that disappear before revisiting. For the second, fix adaptation and training data while removing memory, geometry, or ranked supervision individually; report paired effects and source-video-clustered uncertainty. For the third, compare spatial and temporal allocations under matched latency and energy across batches, devices, and multi-question reuse. These are our proposed investigations.

*Sources: [paper v1](https://arxiv.org/abs/2612.02359v1), author source files, [project page](https://ocula-asp.github.io/), and the [official repository](https://github.com/hku-sail/Ocula/tree/382884a97447f563446ad729a15f989944c7a443) overview and architecture documentation. No model training or benchmark rerun was performed. Our Figures 1–3 reproduce original Figures 2, 3, and 8 by Bixing Wu and colleagues and relevant video rights holders, without redrawing, for scholarly explanation. The arXiv v1 uses a non-exclusive distribution license; paper figures are not labeled as Apache-2.0 merely because the code repository uses that license.*
