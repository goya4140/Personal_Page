A multimodal model can see the hands on a clock and still answer a question about it incorrectly. To complete “It is … past six,” the model has to identify the relevant hands and use their positions to decide on an answer. PlaM measures where in the decoder visual access helps on these tasks, then merges in selected weights from the corresponding language model. The procedure operates on existing checkpoints without gradient training.

## 1. Background: How Visual Evidence Reaches an Answer

A vision encoder and projector turn an image into visual tokens that a language decoder can process. The decoder receives those tokens alongside the written question. It has to recognize details and use the question to decide which details matter. “What time is it?” and “Which number does the minute hand point to?” refer to the same clock but require different judgments.

Image information can reach the answer along two paths. The model can attend directly to visual tokens as it generates the answer. Earlier layers can also write visual cues into the hidden states of the question tokens, which later layers can read. Either route can support a correct answer. Cutting off direct access at different depths offers a way to test how much that access contributes.

## 2. Related Work: Diagnose Visual Information Flow Before Editing Weights

| Work | Connection to PlaM |
| --- | --- |
| Visual information knockout by Kaduri et al. | Uses attention interventions to trace how images influence generation through question tokens and identifies the importance of middle layers for cross-modal information flow. [CVPR 2025 project page](https://vision-of-vlm.github.io/) |
| Training-free merging by Ratzlaff et al. | Compares LLaVA language backbones on eight text-only tasks before and after multimodal tuning, finds backbone- and task-dependent changes, and uses merging to mitigate some degradation. [Paper](https://arxiv.org/abs/2412.03467) |
| Model Soups | Shows how averaging the parameters of fine-tuned checkpoints can produce a single deployable model. [ICML 2022 paper](https://proceedings.mlr.press/v162/wortsman22a.html) |

PlaM connects layer-level diagnosis to weight merging. It uses visual masking curves to choose where to merge and compares that choice with early-, middle-, and full-layer alternatives.

## 3. Research Questions: Which Layers Should Be Merged?

Sections 3 through 6 can be read as addressing three questions.

1. Which layers materially improve benchmark scores when allowed to read visual tokens, and when does the benefit level off?
2. Does merging language weights starting near the plateau improve the original multimodal checkpoint, and how does that choice compare with other layer ranges?
3. How does merging change the way question and answer tokens allocate attention to the image, and how much can those changes explain about the resulting answers?

## 4. Method: Sweep the Masking Cutoff, Then Merge Late Attention Weights

### Step one: move the visual-access cutoff through the decoder

Choose a cutoff layer \(k\). Layers before \(k\) process vision and text as usual. Starting at \(k\), the attention mechanism excludes image token positions from its keys and values. Visual information written into text hidden states by earlier layers can still propagate. For a model with \(L\) layers, \(k=L+1\) recovers the original unmasked model.

Varying \(k\) and evaluating the model yields a score curve as a function of direct visual-access depth. Many curves show modest gains early, a steeper rise in the middle, and a plateau late. On the plateau, extending direct visual access by several layers changes the benchmark score little under this intervention. This is consistent with visual information already being available through other hidden states.

![Benchmark scores for five models as the visual masking cutoff moves through the decoder](../assets/img/blog/plam/masking-curves.png "Original Figure 2 · Moving right gives more layers direct access to visual tokens. Each panel retains the scale of its own benchmark. Cropped from page 5 of the ACL proceedings PDF.")

### Step two: choose a merge start near the plateau

The paper calls the elbow where the curve flattens \(k^\star\). The authors test nearby starting layers \(k_0\) and merge from \(k_0\) through the final layer. Appendix Table 2 gives settings for each model and benchmark. For the 36-layer Qwen2.5-VL-3B, merging starts at layer 27 for RealWorldQA and layer 22 for MMStar.

### Step three: mix only the Q, K, V, and O projections in the selected layers

For each corresponding, compatible self-attention projection in the selected range, take its weights from the language checkpoint \(W_{\rm LM}\) and the vision-language checkpoint \(W_{\rm VL}\). The merged weight is \(W_{\rm merged}=\lambda_1 W_{\rm LM}+\lambda_2 W_{\rm VL}\). The coefficients can be chosen independently, and appendix settings include pairs whose sum differs from 1. Section 4 describes a 0.0–1.0 search range, while Appendix Table 2 lists coefficients above 1. The two statements differ in a way that matters for reproduction. The vision encoder, visual projector, and decoder parameters outside the selected projections keep their multimodal weights.

The result is a single checkpoint for inference. Masking is used to choose the layers, and the deployed checkpoint retains access to visual tokens. The method saves the cost of backpropagation and optimizer updates. Masking evaluations and the search for a layer range and coefficients still require computation.

## 5. Experimental Design and Results

### Main experiment: overall performance across five backbones

The study compares the original multimodal checkpoint, early-layer merging, middle-layer merging, full-layer merging, and PlaM. The five backbones come from LLaVA, Qwen2.5-VL, and Qwen3-VL and range from 3B to 8B. The authors use lmms-eval across nine benchmark settings, counting English and Chinese MMBench separately. MME contributes cognitive and perceptual scores, for **10 reported metrics**. MMStar includes 1,500 human-curated examples and SEED-Bench-2-Plus includes about 2,300 human-annotated multiple-choice questions. People helped construct these datasets, and the reported model scores come from the respective benchmark evaluation procedures.

| Backbone | MMStar | MME-C | MME-P | MMMU | MMB-EN | MMB-CN | GQA | SEED-2-Plus | RealWorldQA | POPE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| LLaVA-v1.5-7B | +1.52 | +15.00 | +6.41 | +0.56 | +1.00 | +0.34 | +0.31 | +1.94 | +0.26 | +0.61 |
| Qwen2.5-VL-3B | +1.80 | +2.50 | +14.80 | +1.22 | +1.80 | +1.46 | +0.14 | +0.79 | +4.58 | +0.22 |
| Qwen2.5-VL-7B | +0.62 | +8.93 | +19.20 | +1.22 | +0.77 | +1.46 | +0.38 | +0.66 | +0.53 | +0.97 |
| Qwen3-VL-4B | +0.61 | +22.86 | +10.92 | +1.22 | +1.12 | +0.69 | +0.04 | +0.57 | +0.79 | +0.19 |
| Qwen3-VL-8B | +1.76 | +13.57 | +9.03 | +2.11 | +0.34 | +0.26 | +0.23 | +0.48 | +1.21 | +0.56 |

*These are PlaM's gains over the original multimodal checkpoints. Positive values indicate improvement. MME-C/P use native score points, and the other columns are differences on the paper's percentage scales. Each metric retains its own units. See [Table 1 of the preprint](https://arxiv.org/pdf/2601.07645v1#page=6).*

PlaM improves on the original checkpoint in **50 / 50** table entries. It has the sole highest score among the tested merge positions in **48 / 50**. Both exceptions occur for Qwen2.5-VL-3B. On MME-P, early-layer merging scores 1541.1841 and PlaM scores 1538.2974. On GQA, PlaM ties middle-layer merging at 60.14.

Absolute scores help put the gains in perspective. Qwen2.5-VL-3B goes from **60.13 to 64.71** on RealWorldQA, and Qwen3-VL-8B goes from **51.00 to 53.11** on MMMU. On GQA, gains across the five models range from **0.04 to 0.38**, and point estimates alone give little information about their stability. The table uses the best settings for each model and task. The paper gives no clear independent held-out evaluation of a single fixed configuration and reports no confidence intervals for these differences.

### Layer comparisons: what happens with early, middle, or full merges?

Counting entries strictly above the original checkpoint in Table 1, early, middle, and full-layer merging improve **20 / 50, 18 / 50, and 19 / 50**, respectively. On Chinese MMBench for LLaVA, the original model scores **55.5842**, full-layer merging scores **41.1512**, and PlaM scores **55.9278**. The results support the importance of merge location and are consistent with the middle layers contributing to cross-modal alignment. Equal-length random windows and equal search budgets could further isolate the value of using the plateau to guide that choice.

### Mechanistic analysis: what does the attention shift establish?

![Masking performance and attention profiles before and after merging for two backbones](../assets/img/blog/plam/merge-and-attention.png "Original Figure 3 · Red markers show the merge start in the left column. Shading on the right indicates merged layers. The blue and orange curves show where question and response tokens allocate attention before and after merging. Cropped from page 7 of the ACL proceedings PDF.")

For Qwen2.5-VL-3B on RealWorldQA, instruction-to-vision attention mass rises from roughly **0.1** to **0.3** in parts of the late stack after merging. The metric sums weights assigned to image tokens and averages over the observed query positions and attention heads. In a separate LLaVA example comparing two interlocked metal rings, the merged model's attention map is more concentrated around the ring boundaries, and its answer is correct. The curves and example support a change in how the models access visual information. Editing the relevant regions and measuring whether the answer changes as expected would test their causal influence. See [Section 6 and Figure 4 of the proceedings paper](https://aclanthology.org/2026.findings-acl.1056.pdf#page=7).

## 6. Our Reflections

### Topic: What is the field studying?

A model needs access to an image and the ability to use the right visual evidence when it answers a question. PlaM offers a layer-level diagnostic strategy. First measure which part of the decoder benefits most from direct visual access. Then test where parameter edits can be made while retaining the multimodal integration the model has already learned. Intervening and checking the resulting answers makes the hypothesis testable.

### Limitations: What remains unresolved?

- **Transfer of configurations.** The starting layer and coefficients vary by model and task. The main table leaves open how much of the gain a fixed configuration would retain on new tasks.
- **Direct measurement of language capability.** Multimodal scores and attention provide indirect evidence. Testing recovery of language reasoning requires text-only evaluations of the same checkpoints.
- **Causal use of image evidence.** A more concentrated heatmap can accompany a correct answer. The causal question is whether changing the attended region changes the answer in accordance with the visual facts.

### Directions: How could we test these questions?

- **Evaluate a fixed configuration on held-out data.** Select the layer and coefficients on calibration data, then freeze them for new tasks. Match the search budgets of early, middle, random equal-length, and plateau-guided late ranges, and record selection costs.
- **Measure language and vision together.** Compare the language, multimodal, and merged checkpoints on the same text-only tasks and on paired questions with and without images. Measure how text competence and image dependence change.
- **Use local visual counterfactuals.** Move only a clock hand or change only a ring's size. Use a background edit as a control. Measure the rate of correct answer flips and how well attention overlaps with task-relevant regions.

*The analysis follows the supplied [arXiv v1](https://arxiv.org/abs/2601.07645v1). The main table was cross-checked against the [Findings of ACL 2026 publication](https://aclanthology.org/2026.findings-acl.1056/). The cropped figures come from the proceedings paper by Zijing Wang et al., © 2026 ACL, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) as described by the [ACL Anthology copyright policy](https://aclanthology.org/faq/copyright/). The authors provide a [project repository](https://github.com/wzj1718/PlaM).*
