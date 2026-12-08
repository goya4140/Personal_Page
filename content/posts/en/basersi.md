A car badge in an image has been redrawn with five rings, yet the model keeps answering “four.” Even after the image is enlarged, the model can fall back on familiar brand knowledge. BaseRSI starts from failures like this, verifies external interventions, and writes two of them into a single vision-language checkpoint. A finer view goes into the visual embedding and an item-by-item counting procedure goes into the decoder. At deployment the edited model answers the original image and question in one call.

## 1. Background: How Does External Experience Become Model Capability?

Visual question answering can fail at two stages. The relevant detail may be hard to see after resizing, patching, and encoding. The model may also give familiar knowledge more weight than what the image shows. Recognizing a car brand still leaves the task of counting the rings that actually appear in the image.

A harness is the layer around the model that organizes inputs and execution. It can enlarge an image or attach a counting procedure to applicable requests. These interventions can be inspected and revised easily. At deployment, the system has to decide per request whether to apply them and provide the corresponding instructions or views. An interface without those inputs may lose the gain. Internalizing the experience into parameters poses three questions: whether the experience helps, whether its effects can be written into the model, and whether the edited model carries them over to new requests.

## 2. Related Work: From Harness Optimization to Weight Editing

| Work | Starting point |
| --- | --- |
| Meta-Harness | Searches over external harness code and uses previous candidates and execution traces to improve the next design. [Paper](https://arxiv.org/abs/2603.28052) |
| SKALD | Conditions a teacher version of the same model on a skill card and self-distills on student-generated prefixes. [Paper](https://arxiv.org/abs/2608.09826) |
| Equivalence of Context and Parameter Updates | Studies how input-dependent parameter patches can express context effects in particular Transformer blocks. [Paper](https://arxiv.org/abs/2511.17864v3) |

BaseRSI connects these ideas. It tries interventions in the harness, compares internal activations of the same model under two context conditions, and fits an edit that can be deployed as part of a checkpoint.

## 3. Research Questions: Discovery, Internalization, and Transfer

The paper's five questions can be grouped into three themes.

1. **Overall effectiveness and transfer.** How does the edited model compare with prompting, visual zoom, harness evolution, and fine-tuning? Do gains extend to benchmarks held out across the process and to other backbones?
2. **Internalization and replay.** How much of the benefit survives when the extra request context is removed? Does refitting on the answers produced by the changing student improve the edit?
3. **Signal and placement.** Are block-local activation differences more useful than output supervision? Can model behavior guide where an edit goes and how strong it should be?

## 4. Method: From Candidate Interventions to a Deployable Checkpoint

![BaseRSI's outer loop, inner loop, ReGap, and ReKey](../assets/img/blog/basersi/framework.png "Original Figure 3 · The upper panel shows how the outer loop proposes and validates interventions and how the inner loop refits on the model's own answers. ReGap measures each block's contribution and ReKey chooses the site, directions, and strength. arXiv v2 PDF page 4.")

### Step one: use development questions to choose interventions

The base model reads its own failures and proposes entries with a scope and an action. An action can attach a procedure to the prompt or change the image view. The model also routes requests, deciding from the original request whether an entry applies. Reference answers identify failures and score candidates. Proposal and validation use disjoint images. On validation questions, comparisons with the current system are paired and use equal token budgets.

A general entry must show a significant positive gain with any one scored benchmark left out. The candidate tests use Holm correction, and development validation also checks the resulting weight edits. The main experiment runs for **8 generations**, proposes **269 candidates**, and internalizes two entries: a finer view in generation one and an item-by-item counting procedure in generation two. The base model serves as proposer, router, and teacher. Development reference answers still supply correctness signals.

### Step two: measure the change each block needs with ReGap

The same model with the counting entry acts as the teacher, and the model on the original request acts as the student. Both replay **the same response** under teacher forcing. At block \(l\), hold the response-position input states fixed to the teacher's states in both conditions. Change only whether prompt-position states were computed with the entry. Let \(F_l\) be the block, \(s^c\) the teacher's response states, and \(z^c,z\) the two prompt states. Equation 6 is:

\[
g_l = F_l(s^c_{l-1};z^c_{l-1}) - F_l(s^c_{l-1};z_{l-1}).
\]

With the response states held fixed, the difference measures what this block still needs to add if upstream response states have already aligned. Subtracting the hidden states of two ordinary forward passes would also include differences propagated from earlier blocks. The paper proves that adding the **exact measured gaps** during replay reconstructs the teacher's output. The deployed low-rank fit approximates these gaps and needs separate testing on new requests.

### Step three: choose the site, fit, and strength with ReKey

ReKey measures how much output KL divergence disappears when the student's linear-attention outputs are patched with the teacher's. The authors use this diagnostic to put the two edits in different structures.

- **View edit.** Resample the visual patch kernel. For linear upsampling \(B\) and original kernel \(K\), \(K'=B^\top K\) reproduces the linear projection that first upsamples a small patch and then applies the original kernel. The deployed patch size changes from **16** to **8**, and the checkpoint carries an updated preprocessing configuration. The equivalence applies to patch projection. Inference still processes denser visual tokens.
- **Procedure edit.** For each block, ridge regression predicts \(g_l\) from the MLP input. The edit retains **64** principal directions of the predictions and adds one for the mean gap. It rewrites **65** low-activity SwiGLU neurons per block, **4,160** in total. A gate reads the current state and is fitted with response positions of in-scope requests as positives. Other responses and prompt positions are negatives. A search minimizes output KL on held-out student responses and selects a strength of **1.8** in the main experiment.

### Step four: refit on the student's own new responses

For the counting edit, round one replays teacher responses, round two adds responses from the student without this edit, and round three adds responses generated with the preceding edit. Both sides of the paired replay for the procedure use the selected view condition, so the measured difference isolates the procedure entry. Each round refits on the accumulated data and replaces the previous version of the patch. The two edits occupy separate sites and can be combined in one checkpoint.

Training-free means that the update uses forward passes, linear solves, and validation searches without backpropagation. Reproducing it still requires questions, replay, hyperparameter selection, and acceptance tests. [Paper Section 4](https://arxiv.org/html/2611.24578v2#S4) · [Official repository](https://github.com/beita6969/BaseRSI)

## 5. Experimental Design and Results

### Main experiment: does the edited model answer better on unseen images?

The main backbone is **Qwen3.8-27B**. Five in-distribution (ID) benchmarks supply **640** development questions, split by image into **270** fitting and **370** validation questions. ID testing uses **640** separate questions on disjoint images. Five out-of-distribution (OOD) benchmarks are held out from the full process and supply **640** test questions. Each benchmark contributes **128** test questions. The methods shown share a backbone, reasoning effort, token budget, and rule-based grader. The grader checks final answers, including option letters, yes/no, normalized short text, and exact numbers. The main results report the mean and sample standard deviation from three decoding runs per method, after a single improvement run. Selected group averages are shown below. Higher is better.

| Method | Mean ID accuracy (%) | Mean OOD accuracy (%) |
| --- | ---: | ---: |
| Original Qwen3.8-27B | 60.4 ± 1.3 | 64.5 ± 0.5 |
| CoT | 62.4 ± 0.9 | 67.1 ± 0.8 |
| Two-stage zoom-in | 63.4 ± 0.4 | 68.4 ± 0.5 |
| Meta-Harness | 63.1 ± 1.1 | 67.7 ± 1.4 |
| RRSI | 65.1 ± 1.3 | 68.3 ± 2.0 |
| SFT | 60.9 ± 0.7 | 65.1 ± 1.0 |
| GRPO | 61.2 ± 0.8 | 63.9 ± 0.7 |
| BaseRSI | 72.1 ± 0.4 | 70.7 ± 0.4 |

From unrounded values, the authors report gains of **11.7** and **6.1 percentage points** over the original model. BaseRSI improves all ten benchmarks over the original checkpoint, with gains of different sizes. On ID benchmarks, BabyVision rises from **39.1%** to **60.7%**, while BLINK rises from **74.0%** to **76.6%**. The two closed-source reference models use different backbones and default reasoning configurations. The authors also rerun the full process from the initial weights of Gemma-4-31B, Qwen3.6-27B, and Qwen3.5-9B, raising their OOD averages by **5.3, 4.0, and 2.4 points**. Some of the selected entries differ by model. These results test reuse of the process across backbones. Direct transfer of a fitted patch remains open. [Main results and cross-backbone discussion](https://arxiv.org/pdf/2611.24578v2#page=6) · [Appendix Table 18](https://arxiv.org/pdf/2611.24578v2#page=22)

### Ablations: how much comes from the view, the procedure, and replay?

| Setting | ID (%) | OOD (%) |
| --- | ---: | ---: |
| View edit only | 68.0 | 68.8 |
| Both entries kept in the request | 69.6 | 68.4 |
| One round of procedure fitting on top of the view edit | 70.7 | 68.9 |
| Multiple rounds on teacher responses only, on top of the view edit | 70.8 | 68.3 |
| Direct difference of states from two independent forward passes | 69.4 | 68.9 |
| Output-only distillation from the same teacher | 68.9 | 67.9 |
| Full BaseRSI | 72.1 | 70.7 |

The view edit accounts for a substantial share of the total gain. Adding the complete procedure edit at the same view raises the ID and OOD averages by **4.1** and **1.9 percentage points**, using the displayed scores. When output distillation is restricted to the same **4,160** neurons that BaseRSI edits, it reaches **69.8% / 69.1%**. This capacity-matched control supports the value of block-local supervision in this setup.

Over **28** held-out student responses, injecting exact block gaps lowers mean KL divergence from **0.0977** to **0.0003**. After three rounds, the actual fitted edit attains a mean per-response restoration fraction of **0.593**. The first experiment provides the exact measured gaps for the response at hand. The second tests whether the weights can approximate those shifts. The main improvements in the round sweep occur by round three, and OOD accuracy fluctuates as the study continues to round seven. [Paper Table 2](https://arxiv.org/pdf/2611.24578v2#page=7) · [Appendices D–F](https://arxiv.org/pdf/2611.24578v2#page=18)

![BaseRSI comparisons with the external harness, individual edits, replay rounds, other backbones, and inference costs](../assets/img/blog/basersi/experiments.png "Original Figure 4 · Panel (a) compares request-side interventions and weight edits, (c) separates KL restoration from test accuracy, (e) shows gains from rerunning the process on other backbones, and (h) compares tokens and calls per question. arXiv v2 PDF page 7.")

### Case study and cost: answering from evidence after seeing it clearly

The redrawn five-ring badge is a selected mechanism case. The base model answers correctly in **0/10** runs, the view edit in **0/5**, the procedure edit in **2/3**, and both edits together in **6/7**. A finer visual encoding can still leave the answer dominated by familiar brand knowledge. Among **266** test questions routed to the counting entry, an automated step-adherence judge marks **65.7%** of the edited model's responses as following the procedure, compared with **70.1%** for the teacher. Step adherence provides supplementary evidence, while main accuracy comes from the final answer.

The authors report **45.5 H800 GPU hours** for the improvement process. The procedure changes about **0.23%** of all model parameters, with the visual embedding edit counted separately. Figure 4(h) reports **34%** fewer tokens per question than keeping both interventions in the request. GPU hours describe the improvement stage and tokens per question describe this deployment comparison. [Paper Tables 6–7](https://arxiv.org/pdf/2611.24578v2#page=19) · [Badge case study](https://arxiv.org/pdf/2611.24578v2#page=27)

## 6. Our Reflections

### Topic: What is the field studying?

The same failure can come from visual encoding or from decision-making. BaseRSI compares one model with and without an extra condition, tests whether a finer view or counting procedure helps, and then edits different weights to preserve the effects. In our earlier Gan Jiang reading, the system saved successful procedures as callable skills. Here the checkpoint carries part of the behavior. Both approaches need verification on new examples.

### Limitations: What remains unresolved?

- **Attribution.** The view edit changes visual resolution. The aggregate gain by itself overstates the independent contribution of the procedure edit.
- **Accumulating skills.** The study primarily demonstrates one view edit and one procedure edit. More skills could produce false gate activations, overlapping computations, or degradation on general tasks.
- **Variation across replications.** The three main runs sample answers from the same improvement artifact. Estimating variation in candidate generation, selection, and fitting requires independent reruns of the full process.

### Directions: How could we test these questions?

- **Compare procedures at a fixed visual budget.** Use the same original images and visual token counts for an external counting prompt, a one-round edit, and a multi-round edit. Report question-level changes from wrong to right.
- **Add independently reversible skills one at a time.** After every edit, retest previous skills, unrelated visual tasks, and text-only reasoning. Roll back individual patches to check interactions.
- **Rerun the complete process independently.** Vary proposal and fitting seeds and the development split. Record accepted entries and paired changes across the 1,280 test questions.

*This reading follows [BaseRSI arXiv v2, 2026-12-01](https://arxiv.org/abs/2611.24578v2). The illustrations are cropped from Figures 3 and 4 by Mingda Zhang et al. under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The article discusses author-reported results and controls. The models were not rerun.*
