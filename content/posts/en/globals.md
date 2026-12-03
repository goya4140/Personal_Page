A model that counts five oysters as six may have failed to use visual information already available to it. This paper puts extra inference computation inside the network: it executes a previously trained Transformer window again, giving the current hidden state another opportunity to read visual evidence.

This reading covers **Test-Time Latent Computation to Improve Visual Perception in Multimodal Large Language Models**, by Chen Yang, Zheng Fang, Wenqi Fan, and Jun Xia. Our primary source is the 15-page paper PDF, corresponding to [arXiv v1, November 23, 2026](https://arxiv.org/abs/2611.30480v1). The method is **Lobals: Look Back in the Latent Space**. It updates no weights but changes the inference execution path and adds computation and latency.

## 1. Topic: using visual evidence more fully before answering

Typical multimodal models encode images into visual tokens and feed them into a language model alongside the question. During generation, the current token's hidden state reads image and context information through attention, progressively forming the next-token prediction.

At least two failures are possible: the visual encoder may discard a critical detail, or the answer-generation process may underuse detail retained in the representation. The former may require a better encoder, higher resolution, or a crop; the latter motivates changing how existing representations are processed.

The question is: **with weights and input images fixed, can targeted internal computation make answers depend more on actual visual evidence?** Extra computation can generate more text or repeatedly transform hidden states. The latter increases effective computational depth without first producing a readable reasoning trace.

It does not automatically increase image resolution or recover information the encoder has already discarded. Task outcomes and mechanism analyses must establish which failures it addresses.

## 2. Related work: where does the intervention happen?

| Work | Main idea | Difference from Lobals |
| --- | --- | --- |
| [VCD](https://arxiv.org/abs/2311.16922) | Contrast output distributions under original and distorted images to reduce language-prior dependence | Operates through contrasting output distributions |
| [PAI](https://arxiv.org/abs/2407.21771) | Amplify image-token attention and use differences between text-only and multimodal predictions to reduce text inertia | Directly intervenes on attention and decoding distributions |
| [ClearSight / VAF](https://arxiv.org/abs/2503.13107) | Strengthen visual signals in middle-layer visual perception heads | Selectively adjusts visual attention |

These methods share a concern about image use. Lobals intervenes in **layer execution order**: attention selects an existing window, through which the current hidden state is processed again. Attention guides selection, but the method does not directly multiply visual attention weights by an enhancement coefficient.

The paper also follows recurrent-layer and latent-reasoning research in language models. Some approaches train recurrent structures; others investigate direct reuse of frozen layers. Lobals extends this question to multimodal models and adds visually guided window selection.

## 3. Questions: where to revisit, how to select, and at what cost?

We organize the paper around three questions; these are our reading synthesis.

1. **Which layers tolerate repeated execution without disrupting generation?** Returning a later hidden state to earlier layers changes their input distribution and can cause garbled or repetitive output.
2. **Where within a reusable region should extra computation go?** Does visual-attention-guided selection outperform arbitrary windows?
3. **Does the complete method improve tasks, and are gains worth the cost?** Overall comparisons should precede window ablations, attention analysis, and runtime measurements.

## 4. Method: establish a reusable region, then revisit per token

![Standard forward computation versus latent-space revisit](../assets/img/blog/globals/overview.png "Figure 1. Original Figure 1, PDF page 2. Purple marks the reusable region; orange marks the selected window. After normal computation, the penultimate-layer state returns to the window start; the refined state then enters the final layer. Rendered from the authors' original vector figure without redrawing.")

### Step 1: establish each model's reusable layer interval

For each model, the authors sample **500 COCO images**, request image descriptions, and test start–end revisit combinations. **GPT-5.1 judges linguistic fluency**. A combination is considered disruptive if any sampled output is non-fluent.

The resulting intervals are **[4, 27]** for Qwen3-VL-2B, **[8, 35]** for Qwen3-VL-8B, **[8, 63]** for Qwen3-VL-32B, and **[8, 39]** for InternVL3.5-14B, using one-based layer numbers. The 32B model participates in this analysis, not the main Table 2 evaluation.

![Fluency under different revisit ranges in four models](../assets/img/blog/globals/fluency-analysis.png "Figure 2. Original Figure 2, PDF page 3. The axes specify end and start layers. Yellow means all sampled outputs were fluent; blue means at least one was not. This tests generation stability rather than factual correctness. Original figure rendered as PNG without redrawing.")

The region starts near the first layer showing an **attention sink**, where generated tokens allocate substantial attention to the first sequence token. It ends at the penultimate layer. The authors use this observation as a localization rule. It is empirical across the models studied, with neither a guarantee for every architecture nor a universal automatic threshold for an arbitrary model.

For Qwen3-VL-8B, average cosine similarity between original and revisited hidden states is **0.996** inside the reusable region, **0.671** when returned to layer 7, and **0.277** across earlier-region revisits. This supports relatively small perturbations in middle-to-late regions. High similarity does not establish correct perception: stability primarily means no observed collapse of linguistic generation.

### Step 2: run the current token normally and measure visual attention

At every generation step, the model first performs a normal forward pass. For each reusable layer, sum the current token's attention to visual-token positions, then average across heads:

\[
\alpha_t^{(\ell)}=\frac{1}{H}\sum_{h=1}^{H}\sum_{j\in V}A_{t,h,j}^{(\ell)}.
\]

Here \(V\) contains visual-token positions. This measures total attention mass assigned to image positions, not whether a particular region is the correct evidence.

### Step 3: choose the contiguous window with maximum visual attention

Given length \(k\), sum attention across every contiguous window within the reusable interval and choose the largest:

\[
W_t^*=\arg\max_{W\subseteq R,\,|W|=k}\sum_{\ell\in W}\alpha_t^{(\ell)}.
\]

Qwen3-VL-8B has 36 layers, a reusable interval of layers 8–35, and a default window of nine layers. One step might select layers 13–21; the next can change. These are nine consecutive layers, rather than the nine individually highest-scoring layers anywhere in the model.

### Step 4: return the current penultimate-layer state to that window

The revisit input is the **penultimate-layer hidden state from normal computation**. It traverses the selected window, then the final layer and output head. With window [13, 21], the core path is “layer-35 state → layers 13–21 → layer 36 → next token.” It neither starts from the original layer-13 state nor subsequently traverses layers 22–35 again.

Existing parameters and context are reused. No retraining, crop tool, or higher-resolution image re-encoding is involved.

### Step 5: refine the current prediction while retaining the normal persistent cache

Appendix A states that the persistent KV cache comes from normal computation. Revisit-generated keys and values are not added to it. The refined state affects the current next-token prediction; the resulting token affects later text, without treating temporary layer revisits as extra sequence positions.

We statically inspected the [official Qwen implementation](https://github.com/wuycM/Lobals/blob/f62ed125fe4c7eae80964dfe5aa53cdddc0de2b4/lmms_eval/models/simple/qwen3_vl_reforward_visual_attention_after_layer.py). Normal computation establishes the cache; revisits use temporary per-layer history caches, and the normal cache is returned. Attention extraction currently requires eager attention. Deployment therefore needs access to internal layers in an open-weight runtime; a prompt sent to an ordinary chat API cannot implement this mechanism. We did not run model reproduction experiments.

## 5. Experiments: start with complete-method performance

### Main evaluation: three models, six benchmarks, and three training-free alternatives

Table 2 compares **Qwen3-VL-2B, Qwen3-VL-8B, and InternVL3.5-14B**, each with baseline decoding, VCD, PAI, VAF, and Lobals. Default revisit lengths are **3, 9, and 9**, respectively. Decoding is deterministic, with temperature zero and top-p 1.0; hardware is NVIDIA H200.

RealWorldQA, MMStar, and MME test general multimodal understanding. POPE asks whether named objects exist, averaging the random, popular, and adversarial MS-COCO splits. MMHal-Bench evaluates correctness, informativeness, and hallucination in open answers. MMVP tests easily confused visual details.

LMMS-EVAL is used except for MMHal-Bench. The paper states that **GPT-5.5 receives images when judging MMHal**. This is automatic evaluation, not human review. Actual evaluated and valid-judgment sample counts are not enumerated per benchmark; we retain reported metrics rather than converting percentages into assumed error counts.

First compare baseline decoding against Lobals. Hallucination rate is lower-is-better; every other column is higher-is-better.

| Model, Base → Lobals | RealWorldQA | MMStar | MME | POPE | MMHal score | MMHal hallucination | MMVP |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3-VL-2B | 63.92 → 64.71 | 53.46 → 54.64 | 2019.80 → 2032.10 | 89.96 → 89.97 | 3.58 → 3.93 | 44.21% → 35.53% | 71.67 → 74.33 |
| Qwen3-VL-8B | 69.02 → 69.93 | 63.59 → 64.22 | 2368.80 → 2409.30 | 88.90 → 89.26 | 4.53 → 4.62 | 30.53% → 29.47% | 79.00 → 82.33 |
| InternVL3.5-14B | 69.02 → 69.93 | 67.03 → 67.09 | 2379.20 → 2389.40 | 85.88 → 85.99 | 4.25 → 4.30 | 23.96% → 21.88% | 80.67 → 80.67 |

*Source: original Table 2, PDF page 6. Accuracies use percentage scales; MME and MMHal retain their original score units.*

Every reported metric improves or ties its baseline, but magnitudes differ. The 2B MMHal hallucination rate drops **8.68 percentage points**, while POPE gains only **0.01 percentage points**. InternVL's MMVP does not change. These are consistent observed directions, not evidence that every difference is statistically significant; the table supplies no corresponding intervals or tests.

For comparisons with other complete methods, the authors normalize MME by 2800 and MMHal score by six, convert them to percentage scales, and average them with the four remaining benchmark scores. **Hallucination rate is not included as a seventh component.** Recalculating from the table reproduces the rounded averages.

| Method | Qwen3-VL-2B average | Qwen3-VL-8B average | InternVL3.5-14B average |
| --- | ---: | ---: | ---: |
| Base | 68.47 | 76.77 | 76.40 |
| VCD | 70.29 | 78.04 | 76.46 |
| PAI | 68.53 | 76.83 | 75.60 |
| VAF | 69.29 | 77.75 | 76.02 |
| Lobals | 70.29 | 78.13 | 76.78 |

Lobals ties VCD on 2B and has the highest averages on 8B and InternVL. Improvements over Base are **1.82, 1.36, and 0.38 points**. This normalized cross-task aggregate is neither pooled sample accuracy nor a cost-adjusted score.

Alternatives still win individual metrics. On 2B MMVP, VAF scores **78.33** versus Lobals' **74.33**. On 8B MMHal hallucination, VAF achieves **26.04%** versus **29.47%**. Lobals offers a competitive overall trade-off without observed regression against Base in these settings, rather than universal metric leadership.

### Reproduction boundary: the paper and public grading script need reconciliation

Appendix A describes image-conditioned MMHal judging, but the inspected commit's [MMHal grading function](https://github.com/wuycM/Lobals/blob/f62ed125fe4c7eae80964dfe5aa53cdddc0de2b4/lmms_eval/tasks/mmhal_bench/utils.py) sends a text message containing object descriptions, the question, reference answer, and model answer, without attaching an image in that request. It also excludes unparsed judgments before averaging valid scores and hallucination indicators.

This does not establish that the paper used that particular script. It means **the current public implementation alone does not confirm the reported image-conditioned grading protocol**. Reproduction should obtain the actual grading script, judge version, valid sample counts, and per-example logs before comparing results. Different grading protocols should not be mixed.

### Ablation: how much does visually guided selection contribute?

On Qwen3-VL-8B / POPE, the authors compare equal-length window-selection strategies. Random results average three runs; other rows use the specified strategy.

| Window strategy | Accuracy ↑ | F1 ↑ |
| --- | ---: | ---: |
| Fixed start | 89.08 | 88.44 |
| Fixed middle | 89.01 | 88.45 |
| Fixed end | 88.26 | 87.32 |
| Random | 89.17 | 88.63 |
| Visually guided | 89.26 | 88.75 |

*Source: Table 3, PDF page 6. Base accuracy is 88.90.*

Visual selection wins, but only by **0.09 percentage points** over random. Across Table 4's nine settings, it exceeds random in eight. The exception is 8B MME: random scores **2416.61**, versus **2409.30** for Lobals. Expanded Table 6 also reveals regressions from fixed or random selection: the 2B fixed-end window lowers RealWorldQA from **63.92 to 56.99**.

These support two distinctions: the reusable region creates an opportunity for extra computation, and visual selection reduces unsuitable allocations in the tested settings. Its advantage is not uniformly large or statistically established as universal.

### Length and mechanism: more repeated computation is not always better

Window-length tests on POPE-GQA favor approximately **k = 3** for Qwen 2B and **k = 9** for 8B. Longer windows do not yield monotonic gains. More latent computation should not be interpreted as unlimited performance scaling; an independent tuning set and the complete selection procedure are not clearly specified.

![Attention during normal computation, the revisit window, and the final layer](../assets/img/blog/globals/revisit-attention.png "Figure 3. Original Figure 6, PDF page 8. R13–R21 are revisited layers; pink tracks visual tokens and blue the first token. Visual attention increases during revisiting, then falls again at the final layer. Rendered from the original vector figure without redrawing.")

In this analysis, average first-token attention drops to **15.6%** in the revisit window, while visual attention rises to **51.7%**. This is consistent with renewed access to image information. The authors explicitly caution that attention mass is not a causal measure of visual grounding. The plot alone neither establishes attention to the right evidence nor replaces task evaluation.

Appendix results extend the backbone coverage to LLaVA-NeXT-13B, including RealWorldQA **55.82 → 57.78** and POPE **86.92 → 88.20**. Checks on 50 TextVQA and 50 Mantis-Eval examples establish continued fluency only, not improved OCR or multi-image accuracy.

### Cases: corrected counting and more restrained inference

![Lobals responses on oyster counting and weather questions](../assets/img/blog/globals/case-study-qwen.png "Figure 4. Original Figure 4, PDF page 7. The upper case concerns oyster counting; the lower concerns weather descriptions. These are two selected qualitative examples and cannot estimate overall success. Original source illustration retained without redrawing.")

In the counting case, the 8B baseline answers six and invents an additional background oyster; Lobals answers five and enumerates positions. In the weather case, the 2B baseline infers possible rain after observing cloudy conditions. Lobals removes that inference but still says it is possibly cool. The example therefore shows one unsupported inference being reduced, not the elimination of every speculation.

### Cost: roughly 28% more layer evaluations, but a larger latency increase

The implementation finishes normal computation, then executes the selected window and final layer again. Each token therefore adds approximately \(k+1\) layer evaluations. With 36 Qwen3-VL-8B layers and k of nine, the authors estimate **46 / 36 ≈ 1.28 times** the layer computation. This is not an exact model of total FLOPs or end-to-end latency.

| Qwen3-VL-8B / MMHal / H200 | Latency per sample, seconds ↓ | Output tokens/s ↑ |
| --- | ---: | ---: |
| Base | 2.53 | 40.08 |
| Lobals | 4.30 | 25.56 |

*Source: Table 5, PDF page 12.*

Measured latency is about **1.70 times** baseline, retaining **63.8%** of throughput. Attention extraction, temporary caches, implementation choices, and output length may affect measurements. The paper does not decompose their contributions, so the increase cannot be attributed entirely to one factor. Deployment comparisons should include quality, latency, memory, and matched-time or matched-cost alternatives.

## 6. Our reflections

### Topic: what this field is studying

The work moves inference-budget allocation inside the network. Reordering layer computation over an existing multimodal representation can alter evidence use. Effective depth becomes an inference-time variable, while producing explanations and fully using visual evidence remain different capabilities.

### Limitations: what remains unresolved

First, fluency-defined stability guarantees neither unchanged meaning nor relevant evidence under maximum visual attention. Second, gains are often small, without intervals, paired significance analysis, or clearly independent tuning; the public MMHal grading protocol also needs reconciliation. Third, latency increases substantially, and the comparison against equal-budget resolution increases, cropping, or alternative decoding remains unresolved.

### Directions: how these questions could be tested

For the first issue, occlude the target region or replace irrelevant backgrounds, checking whether revisit gains disappear with relevant evidence; compare attention with more direct causal selection signals. For the second, select windows on fixed independent validation data, release per-example outcomes, valid-judgment counts and protocols, then conduct paired tests and human audits. For the third, trigger revisits only for uncertain tokens and compare them with cropping, higher resolution, and extra candidate generation under matched end-to-end budgets, reporting both outcomes and error types. These are our proposed experiments.

*Sources: the 15-page paper PDF, checked against [arXiv v1](https://arxiv.org/abs/2611.30480v1), plus static inspection of official code commit f62ed125fe4c7eae80964dfe5aa53cdddc0de2b4. Our Figures 1–3 reproduce original Figures 1, 2, and 6 by Chen Yang, Zheng Fang, Wenqi Fan, and Jun Xia under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), converted to PNG without redrawing. Tables preserve reported results; additional differences and aggregate-score checks are our calculations.*
