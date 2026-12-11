<!-- .slide: id="week-12" class="cover week" -->

<h1>Final Week</h1>
<p class="subtitle">Layer Ideas and Instruction Tuning</p>

Note:
Part 1, two changes to the Transformer: nested FFN widths (MatFormer) and per-layer embeddings. Part 2, instruction tuning: InstructGPT as a recap, Self-Instruct and LIMA. The DPO, attention residuals and gated attention sections are hidden, not deleted.


---

<p class="eyebrow"><span class="paper">Final week</span> · overview</p>

## Five Readings in Two Parts

<div class="rows">

<table class="rules">
  <tr><td>reading</td><td>the idea</td><td>source</td></tr>
  <tr><td colspan="3" style="font-weight:700; padding-top:10px">Part 1, layer ideas</td></tr>
  <tr><td>MatFormer</td><td>nested FFN widths: one training run, many model sizes</td><td>Devvrit et al. 2024</td></tr>
  <tr><td>Per-layer embeddings</td><td>a small embedding for every layer, looked up by token id</td><td>Gemma 4 E2B and E4B, via Raschka's gallery</td></tr>
  <tr><td colspan="3" style="font-weight:700; padding-top:10px">Part 2, instruction tuning</td></tr>
  <tr><td>InstructGPT (recap)</td><td>supervised fine-tuning, a reward model from rankings, then PPO</td><td>Ouyang et al. 2022</td></tr>
  <tr><td>Self-Instruct</td><td>the model writes its own instruction data</td><td>Wang et al. 2023</td></tr>
  <tr><td>LIMA</td><td>1,000 chosen examples instead of many</td><td>Zhou et al. 2023</td></tr>
      </table>

</div>

<p class="footnote">arXiv IDs: MatFormer 2310.07707, InstructGPT 2203.02155, Self-Instruct 2212.10560, LIMA 2305.11206. Per-layer embeddings have no paper. Gemma 3n uses both MatFormer and per-layer embeddings (Google Developers Blog, "Introducing Gemma 3n")</p>


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Layer ideas · reading 1 of 2</p>
<h1>Devvrit et al. 2024</h1>
<p class="subtitle">MatFormer: Nested Transformer for Elastic Inference</p>
<p class="question">Train one Transformer, then take smaller models out of it.</p>
<ol class="track" style="grid-template-columns: repeat(2, 1fr); gap: 12px"><li class="now">MatFormer 2024<span>nested feed-forward</span></li><li>Raschka 2026<span>per-layer embeddings</span></li></ol>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §1 · Fig. 1</p>

## Introduction

<div class="rows">
<p class="lead">Model families ship a few sizes, each trained on its own: Llama-2 has 7B, 13B, 34B and 70B. A budget between two sizes gets the smaller one.</p>
<p class="lead" style="margin-bottom:4px">MatFormer trains one model with nested FFNs and reads smaller models out of it, from a watch to the cloud.</p>
<div class="fig"><img src="img/week-12-matformer-fig1.png" alt="MatFormer Figure 1: on the left one MatFormer block, whose FFN hidden layer is nested like Russian dolls in red, orange, blue and yellow; top right, training samples one of the S, M, L or XL models per step; bottom right, at inference the four trained models and Mix'n'Match models built from them sit beside a watch, a phone, a laptop and a cloud"></div>
</div>

<p class="footnote">Devvrit et al. 2024, "MatFormer: Nested Transformer for Elastic Inference", NeurIPS 2024, arXiv:2310.07707 · §1, Fig. 1. FFN: the feed-forward block after attention in each layer. Mat: Matryoshka, the nested Russian dolls</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §2 · Table 1</p>

## Related Work

<div class="rows">

<table class="rules tight" style="font-size:19px">
  <tr><td></td><td>models optimised</td><td>models obtained</td><td>nested?</td><td>model selection</td><td>post-training?</td><td>architecture</td><td>decoder?</td></tr>
  <tr><td><b>MatFormer</b></td><td>$O(1)$</td><td>$\exp(l)$</td><td>✓</td><td>Mix'n'Match</td><td>×</td><td>Transformer</td><td>✓</td></tr>
  <tr><td>OFA</td><td>$\exp(l)$</td><td>$\exp(l)$</td><td>×</td><td>NAS</td><td>×</td><td>CNN</td><td>×</td></tr>
  <tr><td>Slimmable Networks</td><td>$O(1)$</td><td>$O(1)$</td><td>✓</td><td>-</td><td>×</td><td>CNN</td><td>×</td></tr>
  <tr><td>HAT</td><td>$\exp(l)$</td><td>$\exp(l)$</td><td>×</td><td>NAS</td><td>✓</td><td>CNN</td><td>enc-dec</td></tr>
  <tr><td>Sorted Network</td><td>$\exp(l)$</td><td>$\exp(l)$</td><td>✓</td><td>-</td><td>×</td><td>Both</td><td>×</td></tr>
  <tr><td>DynaBERT</td><td>$O(1)$</td><td>$O(1)$</td><td>✓</td><td>-</td><td>×</td><td>Transformer</td><td>×</td></tr>
</table>

<div class="points">
<div class="text">

- **Slimmable**, **DynaBERT**: a few preset widths, trained jointly; you get only those.
- **OFA** (Once-for-All): distils a teacher into random submodels, then searches with NAS.

</div>
<div class="text">

- **Matryoshka representations**: the first $k$ dimensions of one embedding work as a smaller one (output space).
- MatFormer nests the weights instead: the first $k$ FFN neurons form a smaller FFN.

</div>
</div>
</div>

<p class="footnote">Devvrit et al. 2024 · §2, Table 1, as printed (our note: HAT searches Transformers, yet is listed as CNN). $l$: number of layers; $O(1)$: a constant; $\exp(l)$: exponential in $l$. NAS: neural architecture search. Post-training: extra training before a found submodel can be used</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §3</p>

## MatFormer

<div class="cols">
<div class="text">

<p class="lead">The submodels share one set of weights; only the FFN's hidden width changes.</p>

<ul>
<li>Nested blocks $T_1 \subset T_2 \subset \dots \subset T_g$: each block's weights contain the one before.</li>
<li>Stacking block $T_i$ in all $l$ layers gives model $\mathcal M_i$.</li>
<li>Attention, embeddings and output layer are the same in every model.</li>
<li>The paper nests the FFN: about 60% of size and compute in LLMs and ViTs.</li>
</ul>

</div>
<div class="fig"><img src="img/week-12-matformer-stacks.png" alt="Our illustration: three Transformers of three layers each, small, medium and large; every layer has the same attention box, and its FFN uses the first 2, 4 or 8 of 8 hidden neurons; embedding and output layer are shared"></div>
</div>

<p class="footnote">Devvrit et al. 2024 · §3. $g$: the number of nested sizes (4 in the paper). Illustration ours: 3 layers, 8 hidden neurons. The paper notes attention heads could be nested the same way (tested in App. F.2)</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §3.1 · Eq. 1</p>

## MatFormer Structure

<div class="cols">
<div class="text">

<p class="lead">Width $m_i$ keeps the first $m_i$ hidden neurons: the first $m_i$ rows of both weight matrices.</p>

<div class="eq">$$T_i^{\text{FFN}}(x) = \sigma(x\cdot\mathbf{W}_1[0:m_i]^\top)\cdot\mathbf{W}_2[0:m_i]$$</div>

<dl class="where">
<dt>$x \in \mathbb{R}^{d_{\rm model}}$</dt><dd>one token's vector; $d_{\rm model}$ is the model width</dd>
<dt>$\mathbf{W}_1, \mathbf{W}_2 \in \mathbb{R}^{d_{\rm ff} \times d_{\rm model}}$</dt><dd>the FFN's weights, $d_{\rm ff}$ hidden neurons; row $j$ belongs to neuron $j$</dd>
<dt>$[0:m_i]$</dt><dd>the first $m_i$ rows, $m_i \le d_{\rm ff}$</dd>
<dt>$\sigma$, $h$</dt><dd>the activation (GELU or squared ReLU); $h$ its output</dd>
</dl>

<p class="plain">Every width returns $d_{\rm model}$ numbers, so each fits the residual stream.</p>

</div>
<div class="fig"><img src="img/week-12-matformer-ffn.png" alt="Our toy FFN with 8 hidden neurons and d_model 4: W1 and W2 are 8 by 4, rows shaded dark for neurons 1 and 2, mid grey for 3 and 4, light for 5 to 8; nested brackets mark m = 2, 4 and 8; the input x and the output both have 4 numbers for any m"></div>
</div>

<p class="footnote">Devvrit et al. 2024 · §3.1, Eq. 1, bias omitted as in the paper. The paper's widths: $d_{\rm ff}/8$, $d_{\rm ff}/4$, $d_{\rm ff}/2$, $d_{\rm ff}$. Toy ours: $d_{\rm ff} = 8$, $d_{\rm model} = 4$, widths 2, 4, 8. GELU: a smooth ReLU</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §3.2 · Eq. 2</p>

## Training

<div class="cols">
<div class="text">

<p class="lead">Each step samples one width and trains that submodel, in every layer, with the usual loss.</p>

<div class="eq">$$\mathcal{L}_{\rm sampling}(x, y) = \mathcal{L}(\mathcal{M}_i(x), y)$$</div>

<dl class="where">
<dt>$x, y$</dt><dd>a minibatch of inputs and their targets</dd>
<dt>$i$</dt><dd>the width drawn for this step, with probability $p_i$; uniform in most runs</dd>
<dt>$\mathcal{M}_i$</dt><dd>the submodel with width $m_i$ in every layer</dd>
<dt>$\mathcal{L}$</dt><dd>the loss between output and target</dd>
</dl>

<p class="plain">In the toy, neurons 1–2 are in every sampled model, so they get every update and must work alone. Neurons 5–8 train only when $m = 8$.</p>

</div>
<div class="fig"><img src="img/week-12-matformer-train.png" alt="Our three training steps: step 1 samples m = 4 and fills neurons 1 to 4; step 2 samples m = 2 and fills neurons 1 and 2; step 3 samples m = 8 and fills all eight; the update counts are 3, 3, 2, 2, 1, 1, 1, 1"></div>
</div>

<p class="footnote">Devvrit et al. 2024 · §3.2, Eq. 2. Steps ours. In the paper's runs the smallest model's weights see 4× the tokens of the largest model's extra weights (App. B.4)</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §3.3</p>

## Mix'n'Match

<div class="rows">
<p class="lead">After training, each layer may use a different width: $g$ widths and $l$ layers give $g^l$ models.</p>
<div class="fig"><img src="img/week-12-matformer-mnm.png" alt="Our three-layer example: the trained models (2, 2, 2), (4, 4, 4) and (8, 8, 8) use 6, 12 and 24 neurons; the extracted model (2, 4, 8) uses 2, 4 and 8 neurons in layers 1, 2 and 3, 14 in all"></div>
<div class="points">
<div class="text">

<ul>
<li>Extracting is slicing: layer $k$ keeps the first $m_k$ rows of its two FFN matrices. No training.</li>
<li>Training saw only uniform widths; $(2, 4, 8)$ was never trained.</li>
</ul>

</div>
<div class="text">

<ul>
<li>$(2, 4, 8)$ has 14 neurons: a size between $(4, 4, 4)$ and $(8, 8, 8)$.</li>
<li>The paper's 4 widths and 16 layers give $4^{16}$, about 4.3 billion, models (ours).</li>
</ul>

</div>
</div>
</div>

<p class="footnote">Devvrit et al. 2024 · §3.3. Picture ours: 3 layers, 8 hidden neurons, widths 2, 4, 8. $m_k$: the width chosen for layer $k$, as in Eq. 1</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §3.3 · App. D.1, Table 5</p>

## Mix'n'Match

<div class="rows">
<p class="lead">One width in the early layers, the next width up in the last ones; the budget sets how many.</p>
<div class="cols wide-fig" style="flex:1; min-height:0">
<div class="text">

- Rule: widths never shrink with depth and change as little as possible ("least slope").
- Found by trial: increasing beat decreasing and up-down orders.
- NAS, after scoring about 16k mixes, also picks near-uniform mixes, with higher loss.
- The authors' reason: training only ever used one width in all layers.

</div>
<div class="fig"><img src="img/week-12-matformer-table5.png" alt="The paper's Table 5 drawn per layer for the 850M MatLM's 16 layers: at FFN budgets 226M, 245M, 278M and 377M, Mix'n'Match uses all M, then 12 M and 4 L, then 5 M and 11 L, then 4 L and 12 XL, with losses 2.931, 2.926, 2.900 and 2.865; NAS picks mixed orders such as S M M M M M M S M M M M M M M L, with losses 2.944, 2.932, 2.910 and 2.874"></div>
</div>
</div>

<p class="footnote">Devvrit et al. 2024 · §3.3; App. D.1, D.2, Table 5: 850M MatLM, 16 layers. Budget: FFN parameters. Loss: validation log perplexity, lower is better. NAS: evolutionary search with a learned loss predictor; its 16k scored mixes took 256 TPU-v4 chips for 2 days. The early-then-last pattern is our reading of Table 5</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §3.4</p>

## Deployment

<div class="rows">

<table class="rules">
  <tr><td>workload</td><td>what is fixed</td><td>what MatFormer gives</td></tr>
  <tr><td><b>Static</b></td><td>compute known in advance; inputs of similar difficulty</td><td>one Mix'n'Match submodel, the most accurate for the budget</td></tr>
  <tr><td><b>Dynamic</b></td><td>nothing: compute or input difficulty changes on the fly</td><td>a different submodel per token or query</td></tr>
</table>

<div class="points">
<div class="text">

- Static, the paper's hypothetical: a 40B Llama-2 would cost $4.8 \times 10^{23}$ FLOPs to train; a large enough MatFormer holds one for free.

</div>
<div class="text">

- Dynamic needs submodels that agree. **Consistency**: the share of generated tokens that match the larger model's for the same prefix.

</div>
</div>
</div>

<p class="footnote">Devvrit et al. 2024 · §3.4. Training 34B and 70B cost $4.08 \times 10^{23}$ and $8.4 \times 10^{23}$ FLOPs. Consistency is also measured as the KL divergence between the two models' output distributions</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §4</p>

## Experiments

<div class="rows">
<p class="lead">Two tests of the same nested FFN: decoder language models and vision encoders.</p>

<table class="rules">
  <tr><td></td><td>model</td><td>what it tests</td></tr>
  <tr><td><b>MatLM</b> §4.1</td><td>decoder-only language models, 78M to 850M parameters</td><td>nested sizes against separately trained ones; Mix'n'Match between them; scaling</td></tr>
  <tr><td><b>MatViT</b> §4.2</td><td>Vision Transformer encoders, B/16 and L/16</td><td>classification at each size; queries against a database embedded by the largest</td></tr>
</table>

<p class="plain">Both train 4 widths, FFN ratios $d_{\rm ff}/d_{\rm model}$ of 0.5, 1, 2 and 4; MatLM names them S, M, L and XL.</p>
</div>

<p class="footnote">Devvrit et al. 2024 · §4; test descriptions ours. $d_{\rm ff}$: FFN hidden width; $d_{\rm model}$: model width. XL is the full model, called the universal model</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §4.1 · Fig. 2 (a, b)</p>

## MatLM: MatFormer Language Models

<div class="cols">
<div class="text">

- 850M MatLM, 16 layers: S to XL span 582M to 850M parameters.
- Baselines: four separate Transformers, one per size, 80B tokens each. MatLM: one run on $4 \times 80$B tokens, one sampled size per step.
- (a) Loss below the baseline at S, M, L, equal at XL; (b) accuracy above at every size.
- Small sizes gain most: S's neurons see all $4 \times 80$B tokens, XL's extra ones 80B.
- DynaBERT averages all sizes each step: a quarter of the updates. OFA samples a width per layer: weak near S and XL.

</div>
<div class="fig" style="flex-direction:column; gap:10px"><img src="img/week-12-matformer-fig2a.png" alt="MatFormer Figure 2a: validation loss against non-embedding parameters, 1.9e8 to 4.5e8, for Baseline, DynaBERT, OFA, MatFormer and MatFormer Mix'n'Match; MatFormer and its Mix'n'Match stars lie lowest except at the largest size, where the baseline matches" style="max-height:236px"><img src="img/week-12-matformer-fig2b.png" alt="MatFormer Figure 2b: average one-shot accuracy against non-embedding parameters; MatFormer and Mix'n'Match are highest at every size, from about 42 to 45 percent" style="max-height:236px"></div>
</div>

<p class="footnote">Devvrit et al. 2024 · §4.1, Fig. 2 (a, b); App. B.3, B.4. Sizes are total parameters; the plots use non-embedding ones, 189M to 453M. Loss: validation log perplexity. (b) Mean 1-shot accuracy (one worked example in the prompt) over 25 English tasks: QA, cloze, Winograd, commonsense, SuperGLUE, NLI. Same compute and memory for all, by the authors' count; DynaBERT and OFA without distillation</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §4.1.1 · Fig. 2 (c), Table 2</p>

## Elastic Inference with MatLM

<div class="rows">
<p class="lead">Mix'n'Match fills the sizes between S and XL, and a MatLM submodel makes a better draft model.</p>
<div class="points">
<div class="text">

- Mix'n'Match models (stars in Fig. 2a, b) lie on the curve through S, M, L and XL.
- **Speculative decoding**: a small model drafts tokens; the large one checks them in one pass.

</div>
<div class="text">

- Each mismatch forces a rollback. MatLM submodels agree with their XL up to 11.5% more than baselines with theirs (c).
- With a shared attention cache as well, MatLM decodes up to 6% faster than baseline speculative decoding.

</div>
</div>
<div class="fig" style="display:flex; gap:40px; justify-content:center; align-items:center">
<table class="rules tight" style="font-size:20px; align-self:center">
  <tr><td>speed-up over plain 850M decoding</td><td>LAMBADA</td><td>TriviaQA</td></tr>
  <tr><td>baseline draft and verifier</td><td>1.10×</td><td>1.08×</td></tr>
  <tr><td>MatLM: S drafts, XL verifies</td><td>1.14×</td><td>1.11×</td></tr>
  <tr><td>+ shared attention cache</td><td>1.16×</td><td>1.14×</td></tr>
</table>
<img src="img/week-12-matformer-fig2c.png" alt="MatFormer Figure 2c: consistency with the XL model in percent against non-embedding parameters; MatFormer submodels at about 81, 85 and 89.5 percent, Mix'n'Match stars up to 94, baselines at about 75.5, 77 and 78.5" style="max-height:235px">
</div>
</div>

<p class="footnote">Devvrit et al. 2024 · §4.1.1, Fig. 2 (c), Table 2; App. C.1. Consistency: % of tokens matching XL's for the same prefix. LAMBADA: predict a passage's last word; TriviaQA: trivia questions. Our check: Table 2's caption says a "393M" draft; the 850M model's S has 582M (189M non-embedding)</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §4.1.2 · Fig. 3, Table 3</p>

## MatLM Scales as well as Vanilla Transformer LMs

<div class="rows">
<p class="lead">Five sizes from 78M to 850M parameters: MatLM and the baselines follow one scaling trend.</p>
<div class="fig" style="display:flex; gap:18px; justify-content:center"><img src="img/week-12-matformer-fig3a.png" alt="MatFormer Figure 3a: validation loss of the XL models against non-embedding parameters, MatFormer and Baseline almost on top of each other, from 3.8 down to 2.85" style="max-height:244px"><img src="img/week-12-matformer-fig3b.png" alt="MatFormer Figure 3b: validation loss of all granularities S to XL at all five sizes; MatFormer and Baseline points lie on one curve" style="max-height:244px"><img src="img/week-12-matformer-fig3c.png" alt="MatFormer Figure 3c: average one-shot accuracy against non-embedding parameters; MatFormer slightly above Baseline, from about 35 to 44 percent" style="max-height:244px"></div>
<div class="points">
<div class="text">

- (a) XL loss tracks Baseline-XL; (b) all four widths of both lie on one curve.
- (c) 1-shot accuracy: 0.3% higher on average; small submodels up to 1.4% at scale.

</div>
<div class="text">

- Fit $\text{Loss}(N, D) = a(ND)^b + c$: the paper calls the two fits "extremely similar".
- The fit ignores that one MatLM run yields many submodels (the authors' caveat).

</div>
</div>
</div>

<p class="footnote">Devvrit et al. 2024 · §4.1.2, Fig. 3, Table 3: fitted constants MatLM against baseline, $a$ 21.60 / 14.08, $b$ −0.13 / −0.10, $c$ 1.33 / 0.89. $N$: non-embedding parameters; $D$: training tokens, 10B to 80B per width, growing with model size</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §4.2</p>

## MatViT: MatFormer Vision Transformers

<div class="rows">
<p class="lead">Two ViT encoders, each trained with four nested FFN widths, tested on classification and retrieval.</p>

<table class="rules">
  <tr><td>model</td><td>training</td><td>sizes, smallest to largest</td></tr>
  <tr><td><b>MatViT-B/16</b></td><td>ImageNet-1K, with the AugReg recipe</td><td>36M to 85M</td></tr>
  <tr><td><b>MatViT-L/16</b></td><td>ImageNet-21K, then fine-tuned on ImageNet-1K</td><td>125M to 300M</td></tr>
</table>

<div class="points">
<div class="text">

- **Classification** (§4.2.1): top-1 accuracy on ImageNet-1K at each size.

</div>
<div class="text">

- **Retrieval** (§4.2.2): the largest model embeds the database; a smaller one embeds each query.

</div>
</div>
</div>

<p class="footnote">Devvrit et al. 2024 · §4.2; sizes from App. Table 8. ViT: an image cut into 16 × 16-pixel patches, read by a Transformer encoder; B = Base, L = Large. AugReg: a data augmentation and regularisation recipe. Standard ViT hyperparameters (Scenic library)</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §4.2.1 · Fig. 4</p>

## Image Classification

<div class="rows">
<div class="points">
<div class="text">

- (a) B/16: about as accurate as the baselines, within 0.4 points (ours, read off the figure).
- (b) L/16: up to 0.35% more accurate at the same size.

</div>
<div class="text">

- Mix'n'Match models (stars) fill the sizes between the trained ones.
- Nesting during pretraining matters: a standard ViT fine-tuned as MatViT gives weaker small models.

</div>
</div>
<div class="fig" style="display:flex; gap:28px; justify-content:center"><img src="img/week-12-matformer-fig4a.png" alt="MatFormer Figure 4a: ImageNet-1K top-1 accuracy against total parameters for B/16, 35M to 85M; MatFormer, Mix'n'Match and baseline points close together, from about 76 to 80 percent" style="max-height:300px"><img src="img/week-12-matformer-fig4b.png" alt="MatFormer Figure 4b: top-1 accuracy for L/16, 125M to 300M; MatFormer above the baseline at 200M and 300M, about 85.4 against 85.1 and 85.6 against 85.3" style="max-height:300px"></div>
</div>

<p class="footnote">Devvrit et al. 2024 · §4.2.1, Fig. 4; App. G.1, Table 7 at 131M: plain ViT 84.42%, ViT then MatViT fine-tuning 82.1%, MatViT throughout 84.41%. The text's 0.8% gain at 50M reads as about 0.3 points in Fig. 4a (ours)</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §4.2.2 · Fig. 5</p>

## Adaptive Image Retrieval

<div class="rows">
<div class="points">
<div class="text">

- Embed the database once with XL; embed each query with the encoder the budget allows.
- A separately trained small ViT embeds into another space: accuracy falls to nearly 0.

</div>
<div class="text">

- A MatViT submodel roughly stays in XL's space: accuracy falls smoothly as it shrinks.
- MatViT-L/16: a 175M Mix'n'Match encoder, about 40% smaller than XL, loses under 0.5%.

</div>
</div>
<div class="fig" style="display:flex; gap:28px; justify-content:center"><img src="img/week-12-matformer-fig5a.png" alt="MatFormer Figure 5a: 1-nearest-neighbour accuracy against query encoder size for B/16; MatFormer and Mix'n'Match fall smoothly from about 77 to 72 percent, while the baseline line drops below the axis as soon as the query encoder is smaller than the database encoder" style="max-height:300px"><img src="img/week-12-matformer-fig5b.png" alt="MatFormer Figure 5b: the same for L/16; MatFormer from about 83.7 to 82.1 percent, the baseline falls straight down below 300M" style="max-height:300px"></div>
</div>

<p class="footnote">Devvrit et al. 2024 · §4.2.2, Fig. 5. Accuracy: 1-nearest-neighbour on ImageNet-1K; the query counts as right if the closest database image has its class. Embedding: the [CLS] token's vector</p>

---

<p class="eyebrow"><span class="paper">Devvrit et al. 2024</span> · §5</p>

## Conclusion

<div class="rows">
<div class="points">
<div class="text">

<p class="plain"><b>The authors</b></p>

- One MatFormer run yields hundreds of accurate submodels, at no extra cost.
- MatLM matches separate models in perplexity and 1-shot accuracy; its scaling, they argue, extends to "extremely large" models.
- Its submodels agree with XL: faster speculative decoding, elastic retrieval.
- Next: route between sizes on the fly, and the hardware to do it.

</div>
<div class="text">

<p class="plain"><b>Our review</b></p>

- One run costs as much as training all four sizes apart (App. B.4, E.1).
- Missing: one or two sizes trained on that whole budget, the choice of a team that needs only those.
- Missing: measured latency and memory of Mix'n'Match models; only S drafting for XL is timed.
- Tested up to 850M (language) and 300M (vision).

</div>
</div>
<p class="lead" style="margin-top:14px">How many sizes must you deploy before one joint run beats training each size on its own?</p>
</div>

<p class="footnote">Devvrit et al. 2024 · §5; App. B.4, C, E.1. Review and question ours. In training FLOPs, one run equals the four sizes trained apart, about $2.58\times$ the FLOPs per token of the largest model alone</p>


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Layer ideas · reading 2 of 2</p>
<h1>Per-layer embeddings</h1>
<p class="subtitle">Gemma 4 E2B and E4B, read through Raschka's LLM Architecture Gallery</p>
<p class="question">Every layer gets its own embedding of each token.</p>
<ol class="track" style="grid-template-columns: repeat(2, 1fr); gap: 12px"><li class="done">MatFormer 2024<span>nested feed-forward</span></li><li class="now">Raschka 2026<span>per-layer embeddings</span></li></ol>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · Per-Layer Embeddings (PLE)</p>

## Per-Layer Embeddings (PLE)

<div class="rows">
<p class="lead">Gemma 4 E2B and E4B give every layer its own embedding of each token. The "E" stands for "effective".</p>
<div class="fig"><img src="img/week-12-ple-effective.png" alt="Our bar chart of the page's counts. E2B: 2.3B effective parameters plus 2.8B of embedding tables, 5.1B with embeddings. E4B: 4.5B effective plus 3.5B, 8B with embeddings" style="max-height:195px"></div>
<div class="points">
<div class="text">

- KV sharing, a separate Gemma 4 change, shrinks the cache of past keys and values. PLE is about parameter efficiency.
- E2B has 2.3B effective parameters, 5.1B with the embeddings; E4B has 4.5B and 8B.

</div>
<div class="text">

- The main transformer stack's compute is "closer to the smaller number"; the larger one adds the embedding tables.
- PLE lets small models use "more token-specific information" without the cost of a dense model of the same total size.

</div>
</div>
</div>

<p class="footnote">Raschka 2026, "Per-Layer Embeddings (PLE)", LLM Architecture Gallery, opening section; counts as listed there. Chart ours: +2.8B and +3.5B are the differences. Glosses ours: KV, the keys and values attention keeps for past tokens; dense model, an ordinary model with all its parameters in the main stack</p>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · Per-Layer Embeddings (PLE) · Fig. 6</p>

## The PLE Path

<div class="rows">
<p class="lead">After attention and the feed-forward layer, the hidden state $z$ gates this layer's PLE vector; the result is one more residual update.</p>
<div class="cols" style="grid-template-columns: 3.6fr 6.4fr; flex:1; min-height:0">
<div class="fig"><img src="img/week-12-ple-fig6.png" alt="Raschka's Figure 6: the Gemma 4 block, repeated 35 times, with pre- and post-RMSNorm around sliding-window grouped-query attention and around the feed-forward layer, each with its residual add; after the second add the hidden state leaves for the orange PLE path box, where gate(z) is multiplied by PLE, passed through a Linear layer and an RMSNorm, and added back as a third residual update at the top" style="max-height:392px"></div>
<div class="text">
<pre class="code" style="font-size:13.5px; line-height:1.34; margin:0; text-align:left; white-space:pre; overflow:hidden"><code class="language-python" data-noescape style="font-size:inherit; line-height:inherit; max-height:none; padding:10px 14px">class Gemma4BlockWithPLE(nn.Module):
    def __init__(self, dim, ple_dim):
        ...  # lines 3-11: the norms, attention, feed-forward
        # PLE path
        self.ple_gate = nn.Linear(dim, ple_dim)
        self.ple_up = nn.Linear(ple_dim, dim)
        self.ple_norm = RMSNorm(dim)
    def forward(self, x, ple_l):
        ...  # lines 19-28: attention, then feed-forward,
             # each added back to its input
        z = residual + x
        # Extra PLE residual update
        ple_update = self.ple_gate(z) * ple_l
        ple_update = self.ple_up(ple_update)
        ple_update = self.ple_norm(ple_update)
        out = z + ple_update
        return out</code></pre>
<p class="plain"><code>z</code>: the hidden state after the feed-forward update, <code>dim</code> numbers per token. <code>ple_l</code>: this layer's PLE vector, <code>ple_dim</code> numbers, built outside the blocks (Fig. 7). The figure's gate(z) × PLE is line 32.</p>
</div>
</div>
</div>

<p class="footnote">Raschka 2026, Fig. 6, "Simplified Gemma 4 block with the PLE residual path", cut below the block (Fig. 7 shows the embedding layer); its code retyped, lines 3-11 and 19-28 elided. 35 ×: the block repeats 35 times. Glosses ours: GQA, grouped-query attention, where query heads share key and value heads; 4:1 (local:global), four sliding-window attention layers per full one; RMSNorm, divide by the root-mean-square, times a learned scale</p>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · Per-Layer Embeddings (PLE) · Fig. 6 code, lines 32-36</p>

## The PLE Update

<div class="rows">
<p class="lead">The gate narrows $z$ to <code>ple_dim</code> numbers and the update widens back to <code>dim</code>:<br>$\texttt{out} = z + \mathrm{RMSNorm}\big(W_{\rm up}\,(W_{\rm gate}\,z \odot p_\ell)\big)$.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-ple-update.png" alt="Our trace of the Fig. 6 code at toy sizes, one row per value: z, 8 cells; ple_gate(z), 3 cells; ple_l, 3 cells; their elementwise product, 3 cells; ple_up of it, 8 cells; ple_norm of that, 8 cells with the same pattern; z plus the update, 8 cells" style="max-height:312px"></div>
<p class="plain">$z$: the hidden state after the feed-forward update. <code>out</code>: the block's output. $W_{\rm gate}$: <code>ple_gate</code>, <code>dim</code> ▸ <code>ple_dim</code>. $p_\ell$: <code>ple_l</code>. $\odot$: the elementwise product, the code's <code>*</code>. $W_{\rm up}$: <code>ple_up</code>, <code>ple_dim</code> ▸ <code>dim</code>. RMSNorm: <code>ple_norm</code>.</p>
</div>

<p class="footnote">Raschka 2026, Fig. 6 code; trace ours, shades and the norm's scale made up (darker is larger). Linear: a learned matrix plus a bias; the biases are left out of the equation</p>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · How the PLE path works · Fig. 7</p>

## Building the PLE Vectors

<div class="rows">
<p class="lead">The PLE vectors are prepared outside the blocks: a lookup by token id plus a projection of the token embedding, cut into one slice per layer.</p>
<div class="cols" style="grid-template-columns: 3fr 7fr; flex:1; min-height:0">
<div class="fig"><img src="img/week-12-ple-fig7.png" alt="Raschka's Figure 7: the Gemma 4 block repeated 35 times; in orange, the tokenized text goes to a per-layer embedding lookup, the token embedding goes through a Linear layer, the two are added, then reshaped so that layer l selects its slice, which feeds the PLE input of the PLE path box" style="max-height:430px"></div>
<div class="text">
<pre class="code" style="font-size:13.5px; line-height:1.34; margin:0; text-align:left; white-space:pre; overflow:hidden"><code class="language-python" data-noescape style="font-size:inherit; line-height:inherit; max-height:none; padding:10px 14px">class SimplePLE(nn.Module):
    def __init__(self, vocab_size, num_layers, hidden_size, ple_dim):
        super().__init__()
        self.num_layers = num_layers
        self.ple_dim = ple_dim
        self.ple_lookup = nn.Embedding(vocab_size, num_layers * ple_dim)
        self.ple_proj = nn.Linear(hidden_size, num_layers * ple_dim)
    def forward(self, input_ids, token_embeds):
        batch_size, seq_len, _ = token_embeds.shape
        # Token identity part
        ple_from_tokens = self.ple_lookup(input_ids)
        # Context-aware part
        ple_from_embeds = self.ple_proj(token_embeds)
        # Combine both
        ple = ple_from_tokens + ple_from_embeds
        ple = ple * (2 ** -0.5)
        # Split packed PLE vector into one slice per layer
        ple = ple.view(batch_size, seq_len, self.num_layers, self.ple_dim)
        return ple</code></pre>
<p class="plain"><code>nn.Embedding</code>: a table with one learned row per token id. <code>token_embeds</code>: the output of the token embedding layer. Block $\ell$ reads slice $\ell$ ("reshape / select layer l" in the figure).</p>
</div>
</div>
</div>

<p class="footnote">Raschka 2026, "How the PLE path works" and Fig. 7; its code retyped. <code>vocab_size</code>: the number of token ids. <code>input_ids</code>: the token ids, <code>[batch_size, seq_len]</code></p>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · How the PLE path works · Fig. 7 code, lines 15-25</p>

## One Token's PLE Vectors

<div class="rows">
<p class="lead">The table row and the projected embedding are added, scaled by 0.71, and cut into one row per layer: $\texttt{ple} = 2^{-1/2}\big(E[t] + W_{\rm proj}\,e\big)$.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-ple-build.png" alt="Our trace of the Fig. 7 code for one token at toy sizes, one row per value: the token id t; ple_lookup gives row t of the table, 12 cells in four groups of 3; token_embeds, 5 cells; ple_proj of it, 12 cells; their sum, 12 cells; the sum times 0.71, 12 cells; view turns the 12 numbers into a grid of 4 layers by 3, and the row for layer 3, outlined, goes to block 3 as ple_l" style="max-height:320px"></div>
<p class="plain">$t$: the token id. $E$: the <code>ple_lookup</code> table, one row per id. $e$: the token's embedding. $W_{\rm proj}$: <code>ple_proj</code>. After the view, a batch is <code>[batch_size, seq_len, num_layers, ple_dim]</code>.</p>
</div>

<p class="footnote">Raschka 2026, Fig. 7 code; trace ours, layers counted from 1, shades made up, bias of <code>ple_proj</code> left out. The page gives no reason for $2^{-1/2}$; ours: for independent parts of equal spread the sum is $\sqrt 2$ times as spread, and $2^{-1/2} \approx 0.71$ undoes that</p>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · How the PLE path works · the code's comments (ours)</p>

## Where Context Enters

<div class="rows">
<p class="lead">The code calls <code>ple_from_embeds</code> the "Context-aware part", but both parts come from the token alone; only <code>ple_gate(z)</code> sees the other tokens.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-ple-context.png" alt="Our drawing for the token bank in river bank and in central bank: the two ple_l vectors are identical; the two ple_gate(z) vectors differ; so their elementwise products differ, and after ple_up and ple_norm so do the two ple_update vectors"></div>
<p class="plain">In Fig. 7 the projection's input comes from the token embedding layer, below the first block and so before any attention: the same id gives the same <code>ple_l</code>. Say " bank" is one token in both phrases (our assumption): attention has mixed "river" or "central" into $z$, so the gate and the update differ.</p>
</div>

<p class="footnote">Reading and picture ours: 8 cells for illustration, shades made up (darker is larger). Context here: what attention has mixed in from the other tokens. $\odot$: the elementwise product. $z$: the hidden state after the block's attention and feed-forward updates</p>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · Why use PLE?</p>

## The Evidence for PLE

<div class="rows">
<p class="lead">The page gives no evidence on whether PLE helps.</p>
<div class="text">

- "We have to take Google's word here that this is an effective and worthwhile design choice."
- It "would be interesting to see" E2B compared with a regular 2.3B model and a regular 5.1B model (next slide).
- PLE is "not inherently limited to small models", but "larger models may already have sufficient capacity where these extra embeddings would not help much."
- For larger models, mixture-of-experts designs are another way to add capacity while keeping the compute smaller.

</div>
</div>

<p class="footnote">Raschka 2026, "Why use PLE?". Gloss ours: mixture of experts, many feed-forward layers per block, of which a router picks a few for each token</p>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · Why use PLE? · the suggested comparison</p>

## Raschka's Suggested Comparison

<div class="rows">
<p class="lead">E2B against a regular 2.3B model and a regular 5.1B model would separate two questions (ours).</p>
<div class="fig"><img src="img/week-12-ple-compare.png" alt="Our bar chart of the three models: regular 2.3B, all effective parameters; E2B, 2.3B effective plus 2.8B of embedding tables; regular 5.1B, all effective parameters. A dashed line at 2.3B joins the regular 2.3B model and E2B: same effective count. A dashed line at 5.1B joins E2B and the regular 5.1B model: same total count" style="max-height:270px"></div>
<div class="points">
<div class="text">

- Against the regular 2.3B model, at the same effective count: what the embedding tables add (ours).

</div>
<div class="text">

- Against the regular 5.1B model, at the same total count: whether the parameters do more as tables or as ordinary weights; that model also spends more compute per token (ours).

</div>
</div>
</div>

<p class="footnote">Raschka 2026, "Why use PLE?": "It would be interesting to see how E2B compares with a regular 2.3B model and a regular 5.1B model." Chart and reading ours; 2.8B is 5.1B minus 2.3B. Regular: a model without PLE</p>

---

<p class="eyebrow"><span class="paper">Raschka 2026</span> · Per-Layer Embeddings (PLE) · our reading</p>

## PLE as a Fixed Store

<div class="rows">
<p class="lead">Our reading: every block reads a fixed store keyed by token id, and the context sets how much it takes.</p>
<div class="points">
<ol class="sum">
<li><b>Two kinds of memory.</b> The residual stream is recomputed for every input and carries the context. The PLE table is fixed after training and read by token id alone.</li>
<li><b>One slice per block.</b> A token's row holds <code>num_layers</code> × <code>ple_dim</code> numbers; slice $\ell$ is what block $\ell$ receives about that token, in every sentence.</li>
<li><b>The context sets the read.</b> The gate $W_{\rm gate}\,z$ scales each of the <code>ple_dim</code> numbers, so one slice could hold several options and let the context pick among them (possible, not shown).</li>
<li><b>Other fixed stores.</b> The input embedding: one row per token like PLE, but read once, below the first block. The feed-forward weights: looked up by the hidden state, not the id; key-value memories in Geva et al.'s reading.</li>
</ol>
<ol class="sum" start="5">
<li><b>A cache.</b> For a text token both parts depend on the id alone, so the rows can be computed ahead and kept "out of the model memory space": Google's "PLE caching".</li>
<li><b>What it buys.</b> Capacity for little compute: per token, E2B's PLE path reads 8,960 table numbers and does about 41M multiply-adds, against 1.85B for attention and feed-forward.</li>
<li><b>What it costs.</b> The id alone picks the row, so the table holds nothing that depends on context. Its 2.3B numbers in E2B must still be stored, and the page gives no evidence that PLE helps.</li>
<li><b>A test.</b> Give every block the same vector per token. If that does as well, re-injecting the token is enough; if worse, the slices matter, though the shared table is 35 times smaller.</li>
</ol>
</div>
</div>

<p class="footnote">Reading and test ours, from Raschka 2026 and its Fig. 6 and 7 code. $z$: the hidden state. E2B sizes from Raschka's Gemma 4 notebook: <code>num_layers</code> 35, <code>ple_dim</code> 256, hidden size 1536; multiply-adds counted by us, one per weight. Table size: Gemma 4 technical report, Table 1 (2,340M). "PLE caching": Google, Gemma 3n model overview. Geva et al. 2021, "Transformer Feed-Forward Layers Are Key-Value Memories"</p>


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Instruction tuning · reading 1 of 3</p>
<h1>Ouyang et al. 2022</h1>
<p class="subtitle">InstructGPT: Training Language Models to Follow Instructions with Human Feedback</p>
<p class="question">People wrote the data that taught GPT-3 to follow instructions.</p>
<ol class="track" style="grid-template-columns: repeat(3, 1fr); gap: 12px"><li class="now">Ouyang 2022<span>InstructGPT</span></li><li>Wang 2023<span>Self-Instruct</span></li><li>Zhou 2023<span>LIMA</span></li></ol>

---

<p class="eyebrow"><span class="paper">Ouyang et al. 2022</span> · §3.1, §3.2 · Fig. 2</p>

## Three Steps, Three Datasets

<div class="cols wide-fig">
<div class="text">

<p class="lead">Each step of the recipe from Week 4 has its own prompt set.</p>

- Step 1, supervised fine-tuning (SFT): labelers write answers; about 13k training prompts.
- Step 2, reward model (RM): labelers rank several outputs per prompt; 33k prompts.
- Step 3, PPO against the RM: no human labels at all; 31k prompts from the API only.
- Steps 1 and 2 are the human-labeled part: labelers write demonstrations and rank outputs.

</div>
<div class="fig"><img src="img/week-04-igpt-fig2.png" alt="The paper's Figure 2: Step 1, a labeler writes a demonstration and GPT-3 is fine-tuned on it with supervised learning; Step 2, a labeler ranks four sampled outputs D, C, A, B and a reward model is trained on the ranking; Step 3, a new prompt is sampled, the PPO policy writes an output, the reward model scores it, and the reward updates the policy" style="max-height:400px"></div>
</div>

<p class="footnote">Ouyang et al. 2022 (arXiv 2203.02155) · §3.2, Fig. 2. API: OpenAI's paid text-model interface. PPO: proximal policy optimization, the RL algorithm of Week 4. Prompt counts are training prompts, from the API and labeler-written (Step 3: API only)</p>

---

<p class="eyebrow"><span class="paper">Ouyang et al. 2022</span> · §3.2 · Tables 1, 2</p>

## Where the Prompts Come From

<div class="rows">
<p class="lead">Generation and brainstorming are 57% of prompts; classification and QA, about 18%.</p>
<div class="cols" style="align-items:start">
<div class="fig"><img src="img/week-12-instructgpt-usecases.png" alt="Our bar chart of Table 1: Generation 45.6 percent, Open QA 12.4, Brainstorming 11.2, Chat 8.4, Rewrite 6.6, Summarization 4.2, Classification 3.5, Other 3.5, Closed QA 2.6, Extract 1.9" style="max-height:340px"></div>
<div class="text">

<p class="plain">Mostly users' prompts to an earlier InstructGPT model. Table 2's examples are "inspired by real usage":</p>

<div class="task"><span class="k">Brainstorming (Table 2)</span>List five ideas for how to regain enthusiasm for my career</div>

<div class="task"><span class="k">Generation (Table 2)</span>Write a short story where a bear goes to the beach, makes friends with a seal, and then returns home.</div>

<div class="task"><span class="k">Rewrite (Table 2)</span>This is the summary of a Broadway play:<br>"""<br>{summary}<br>"""<br>This is the outline of the commercial for that play:<br>"""</div>

</div>
</div>
</div>

<p class="footnote">Ouyang et al. 2022 · §3.2, Tables 1 and 2. Playground: a web page for trying API models. Use cases labeled by the contractors, for the reward-model set; the step 1 set is mostly labeler-written. Chart ours; shares sum to 99.9% (rounding). Generation plus brainstorming 57%: ours. Prompts verbatim; Table 2 prompts were written by the researchers</p>

---

<p class="eyebrow"><span class="paper">Ouyang et al. 2022</span> · §1, §4.1 · Fig. 1</p>

## Small Model, Human Data, Big Gain

<div class="cols wide-fig">
<div class="text">

<p class="lead">On the paper's prompts, labelers prefer a 1.3B model trained on human data to the 175B GPT-3.</p>

- Higher means labelers preferred the model more often than the 175B SFT model's outputs.
- By eye (ours), win rate against the 175B SFT model: 1.3B PPO-ptx about 0.53, 175B GPT about 0.24.
- Cost: people write demonstrations and rank outputs. The next two readings ask whether a model can write the data (Self-Instruct) and how little is enough (LIMA).

</div>
<div class="fig"><img src="img/week-04-igpt-fig1.png" alt="The paper's Figure 1: win rate against the 175B SFT model for five models at 1.3B, 6B and 175B parameters; PPO-ptx and PPO sit highest at about 0.53 to 0.66, SFT from 0.35 to 0.50, GPT prompted from 0.23 to 0.41, and GPT lowest from 0.14 to 0.24" style="max-height:400px"></div>
</div>

<p class="footnote">Ouyang et al. 2022 · §1, Fig. 1. Win rate: share of prompts where labelers preferred this model's output. SFT: step 1. PPO: step 3. PPO-ptx: PPO plus pretraining updates, the paper's InstructGPT. Error bars are 95% intervals. Values read off the plot (ours)</p>


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Instruction tuning · reading 2 of 3</p>
<h1>Wang et al. 2023</h1>
<p class="subtitle">Self-Instruct: Aligning Language Models with Self-Generated Instructions</p>
<p class="question">A model writes its own instruction data.</p>
<ol class="track" style="grid-template-columns: repeat(3, 1fr); gap: 12px"><li class="done">Ouyang 2022<span>InstructGPT</span></li><li class="now">Wang 2023<span>Self-Instruct</span></li><li>Zhou 2023<span>LIMA</span></li></ol>

---

<p class="eyebrow"><span class="paper">Wang et al. 2023</span> · §2 · Fig. 2</p>

## Self-Instruct in One Picture

<div class="rows">
<p class="lead">A model writes new tasks from 175 human-written seed tasks, and is then fine-tuned on them.</p>
<div class="fig"><img src="img/week-12-selfinstruct-pipeline.png" alt="The paper's pipeline figure: 175 seed tasks go into a task pool; step 1 an LM generates an instruction; step 2 an LM decides if it is a classification task; step 3 instance generation, output-first for classification and input-first otherwise; step 4 filtering, and the kept tasks go back to the pool" style="max-height:245px"></div>
<div class="points">
<div class="text">

- Human-written instruction data is costly and not very diverse, because people favour popular NLP tasks.
- The pool starts with 175 tasks, each one instruction and one instance (an input and its output).

</div>
<div class="text">

- Each generation step is a prompt to the same vanilla GPT3, a model never tuned to follow instructions; the filter is rule-based.
- Filtered new tasks go back into the pool, and the loop repeats.

</div>
</div>
</div>

<p class="footnote">Wang et al. 2023 · arXiv 2212.10560 · §2, Fig. 2. LM, language model; GPT3, the 175B-parameter model of Brown et al. 2020; NLP, natural language processing</p>

---

<p class="eyebrow"><span class="paper">Wang et al. 2023</span> · §2.2, Appendix A.1</p>

## The 175 Seed Tasks

<div class="cols">
<div class="text">

<p class="lead">People wrote 175 tasks to start the pool; 25 are classification tasks and 150 are not.</p>

- The authors and their labmates wrote them, without reference to existing datasets or the test sets.
- A classification task has a small, limited set of output labels.
- The seeds appear as worked examples inside the prompts that follow.

</div>
<div class="text">

<div class="task"><span class="k">Example in the input-first prompt, no input</span>Task: Converting 85 F to Celsius.<br>Output: 85°F = 29.44°C</div>
<div class="task"><span class="k">Example in the same prompt, with an input (shortened)</span>Task: Sort the given list ascendingly.<br>Example 1<br>List: [10, 92, 2, 5, -4, 92, 5, 101]<br>Output: [-4, 2, 5, 5, 10, 92, 92, 101]</div>
<div class="task"><span class="k">Example in the classification prompt</span>Task: Detect if the Reddit thread contains hate speech.</div>

</div>
</div>

<p class="footnote">Wang et al. 2023 · §2.2 and Appendix A.1, A.4. Boxes copied from the appendix prompts, which use "a fixed set of seed tasks" (§2.2); reading the boxes as seeds is ours. Example 2 of the sort task left out. Reddit: a discussion website</p>

---

<p class="eyebrow"><span class="paper">Wang et al. 2023</span> · §2.2 · Step 1 · Appendix A.4</p>

## Prompting for New Instructions

<div class="rows">
<p class="lead">The model sees eight task instructions, six human-written and two model-written, and continues the list.</p>
<div class="text" style="width:100%">
<div class="task"><span class="k">Instruction-generation prompt (the model completes after "Task 9:")</span>Come up with a series of tasks:<br><br>Task 1: {instruction for existing task 1}<br>Task 2: {instruction for existing task 2}<br>Task 3: {instruction for existing task 3}<br>Task 4: {instruction for existing task 4}<br>Task 5: {instruction for existing task 5}<br>Task 6: {instruction for existing task 6}<br>Task 7: {instruction for existing task 7}<br>Task 8: {instruction for existing task 8}<br><mark>Task 9:</mark></div>
</div>
<p class="plain">Each curly-brace slot holds one sampled instruction. The model keeps writing tasks until it stops, hits its length limit or writes "Task 16". Settings: temperature 0.7 (higher is more random), top-p 0.5 (sample only from the likeliest words covering half the probability).</p>
</div>

<p class="footnote">Wang et al. 2023 · §2.2, Appendix A.2 hyper-parameter table and A.4 prompt. Prompt copied unshortened</p>

---

<p class="eyebrow"><span class="paper">Wang et al. 2023</span> · §2.2 · Steps 2 and 3 · Appendix A.4</p>

## Classification Check, Then Instances

<div class="rows">
<p class="lead">Few-shot prompts label each new instruction, and classification tasks get their instances output-first.</p>
<div class="cols" style="flex:1; min-height:0">
<div class="text">
<div class="task"><span class="k">Step 2: classification or not (12 yes and 19 no examples, shortened)</span>Can the following task be regarded as a classification task with finite output labels?<br><br>Task: Given my personality and the job, tell me if I would be suitable.<br>Is it classification? Yes<br><br>Task: Give me an example of a time when you had to use your sense of humor.<br>Is it classification? No<br><br>[...]<br><br>Task: <mark>{instruction for the target task}</mark></div>
</div>
<div class="text">
<div class="task"><span class="k">Step 3: output-first prompt for classification (shortened)</span>Given the classification task definition and the class labels, generate an input that corresponds to each of the class labels. If the task doesn't require input, just generate the correct class label.<br><br>Task: Tell me if the following email is a promotion email or not.<br><mark>Class label: Promotion</mark><br>Email: Check out our amazing new sale! We've got discounts on all of your favorite products.<br><mark>Class label: Not Promotion</mark><br>Email: We hope you are doing well. Let us know if you need any help.<br><br>[...]</div>
</div>
</div>
<p class="plain">Input-first (write the input, then the output) can give inputs "biased toward one label", for example grammatical text for grammar error detection. Output-first names the label first. Non-classification tasks stay input-first.</p>
</div>

<p class="footnote">Wang et al. 2023 · §2.2, Appendix A.4 (classification and output-first templates). [...] marks lines we cut; the prompts end with a slot for the target task</p>

---

<p class="eyebrow"><span class="paper">Wang et al. 2023</span> · §2.2, §3 · Table 1, Table 2</p>

## Filtering and the Resulting Data

<div class="cols wide-fig" style="flex:1; min-height:0">
<div class="text">

- A new instruction joins the pool only if its ROUGE-L similarity to every instruction already there is below 0.7.
- Instructions with words like image, picture or graph are dropped, and so are duplicate instances and instances whose output only repeats the input.
- The result is 52,445 instructions, 11,584 of them classification, with 82,439 instances.
- Checking 200 random instances, a single author found 54% fully valid.

</div>
<div class="fig"><img src="img/week-12-selfinstruct-quality.png" alt="Our bar chart of the paper's quality review: 92% of instructions describe a valid task, 79% of inputs are appropriate, 58% of outputs are correct and acceptable, 54% of instances have all three valid" style="max-height:330px"></div>
</div>

<p class="footnote">Wang et al. 2023 · §2.2, §3.1, §3.3, Table 2. ROUGE-L: word-sequence overlap between two texts, 0 to 1. Review: 200 instructions, one instance each. Chart ours, paper's numbers</p>

---

<p class="eyebrow"><span class="paper">Wang et al. 2023</span> · §2.3, §4 · Table 3</p>

## Plain Fine-Tuning Closes Most of the Gap

<div class="rows">
<p class="lead">Fine-tuning GPT3 on its own data lifts zero-shot ROUGE-L from 6.8 to 39.9; InstructGPT-001 scores 40.8.</p>
<div class="cols wide-fig" style="flex:1; min-height:0">
<div class="text">

- This is standard supervised fine-tuning: the loss is on the output given instruction and input.
- It is the 175B "davinci" GPT3, 2 epochs, OpenAI's default settings, prompt loss weight 0.
- Several templates join instruction and input, for example with "Task:" or "Input:" or without.
- Ours: +33.1 over GPT3, 0.9 below InstructGPT-001 (39.9 minus 6.8; 40.8 minus 39.9).

</div>
<div class="fig"><img src="img/week-12-selfinstruct-superni.png" alt="Our bar chart of the paper's Table 3, ROUGE-L on 119 unseen tasks: T5-LM 25.7, GPT3 6.8, T0 33.1, GPT3 plus T0 training 37.9, GPT3 Self-Instruct 39.9, InstructGPT-001 40.8, Tk-Instruct 46.0, GPT3 plus SuperNI training 49.5, GPT3 Self-Instruct plus SuperNI 51.6" style="max-height:340px"></div>
</div>
</div>

<p class="footnote">Wang et al. 2023 · §3, §4.1 to 4.3, Table 3. SuperNI: Super-NaturalInstructions, 119 held-out NLP tasks, 100 instances each, zero-shot; ROUGE-L scores word overlap with the reference. Red: Self-Instruct. Chart ours. Only InstructGPT-001 is compared, since newer engines may have seen these tasks</p>

---

<p class="eyebrow"><span class="paper">Wang et al. 2023</span> · §4.4 · Fig. 6</p>

## Rated on 252 New Instructions

<div class="rows">
<p class="lead">Counting A and B as acceptable, GPT3 Self-Inst is about 5 points behind InstructGPT-001: 161 against 173 of 252 (our count).</p>
<div class="fig"><img src="img/week-12-selfinstruct-human.png" alt="The paper's stacked bars: counts of ratings A to D for eight models on 252 instructions. Vanilla GPT3 is mostly D; GPT3 Self-Inst has 112 A, 49 B, 66 C, 25 D; InstructGPT-001 has 128 A, 45 B, 61 C, 18 D" style="max-height:300px"></div>
<p class="plain">A subset of the authors wrote the 252 instructions for user-oriented tasks such as email writing and programming. A: valid and satisfying. B: acceptable, minor errors. C: relevant, significant errors. D: irrelevant or invalid.</p>
</div>

<p class="footnote">Wang et al. 2023 · §4.4, Fig. 6. Two of the authors rated anonymized answers; the counts are one rater's. GPT3 Self-Inst: GPT3 fine-tuned on Self-Instruct data; 001 to 003: successive OpenAI engines</p>

---

<p class="eyebrow"><span class="paper">Wang et al. 2023</span> · §3.3, §4.5, Limitations · Fig. 7</p>

## What the Authors Say About Limits

<div class="rows">
<p class="lead">The generated data is noisy, and the authors expect its gains to favour tasks common in pretraining.</p>
<div class="cols wide-text">
<div class="text">

- Gains may be "skewed toward tasks or instructions that present more frequently in the pretraining corpus".
- Scale: "it might work best for larger models".
- Bias: they worry about "the amplification of problematic social biases".
- Data size (right): on the 252 instructions, gains "almost plateau after 16K"; on SuperNI, after a few hundred. Outputs rewritten by InstructGPT-003 add 10 points.

</div>
<div class="fig"><img src="img/week-12-selfinstruct-scaling.png" alt="The paper's Figure 7: share of answers rated A on the 252 instructions against the number of training instructions, log scale: 31.0% at 175, 36.9% near 1,000, 43.7% near 16,000, 44.4% at about 52,000; with outputs rewritten by InstructGPT-003, 54.4%" style="max-height:380px"></div>
</div>
</div>

<p class="footnote">Wang et al. 2023 · §3.3, §4.5, Fig. 7, Limitations. Fig. 7: share of answers rated A on the 252 instructions, against the number of training instructions (log scale); 175 is the seed tasks alone. 16K: 16 thousand instructions</p>


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Instruction tuning · reading 3 of 3</p>
<h1>Zhou et al. 2023</h1>
<p class="subtitle">LIMA: Less Is More for Alignment</p>
<p class="question">One thousand chosen examples, plain supervised fine-tuning, no reinforcement learning.</p>
<ol class="track" style="grid-template-columns: repeat(3, 1fr); gap: 12px"><li class="done">Ouyang 2022<span>InstructGPT</span></li><li class="done">Wang 2023<span>Self-Instruct</span></li><li class="now">Zhou 2023<span>LIMA</span></li></ol>

---

<p class="eyebrow"><span class="paper">Zhou et al. 2023</span> · §1 · §2</p>

## The Superficial Alignment Hypothesis

<div class="rows">
<p class="lead">If alignment only teaches style, a small, carefully chosen set of examples should be enough.</p>
<div class="text">

- The authors' hypothesis: "A model's knowledge and capabilities are learnt almost entirely during pretraining, while alignment teaches it which subdistribution of formats should be used when interacting with users."
- The test: fine-tune the pretrained LLaMA 65B on exactly 1,000 prompts and responses.
- The training signal is the standard supervised loss, with no reinforcement learning and no preference model.
- One comparison model, Alpaca 65B (the authors' reproduction), is trained on 52,000 examples, 52 times more.

</div>
</div>

<p class="footnote">Zhou et al. 2023 · arXiv 2305.11206 · §2, §3, §4. LLaMA 65B: a pretrained language model with 65 billion parameters (Meta). Supervised loss: next-token prediction on the examples (gloss ours). Alpaca: LLaMA tuned on 52,000 model-written instructions (gloss ours)</p>

---

<p class="eyebrow"><span class="paper">Zhou et al. 2023</span> · §2 · Table 1</p>

## Where the 1,000 Examples Come From

<div class="rows">
<p class="lead">750 examples come from community forums and 250 from the authors' own set.</p>
<div class="cols wide-fig" style="align-items:start">
<div class="text">

- Stack Exchange answers are picked by rule: top answers scoring at least 10, 1,200 to 4,096 characters, no first person.
- wikiHow is sampled by category first (19 in all), then by article, so topics spread out.
- r/WritingPrompts gives 150 prompts with high-quality responses, chosen by hand.
- The authors wrote 200 pairs; 50 more come from Super-Natural Instructions.

</div>
<div class="fig" style="flex-direction:column; gap:10px"><img src="img/week-12-lima-sources.png" alt="Our bar chart of Table 1, training examples per source: Stack Exchange STEM 200, Stack Exchange other 200, wikiHow 200, Reddit r/WritingPrompts 150, written by the authors 200, Super-Natural Instructions 50; the first four make 750 from community forums, the last two 250 the authors' set" style="max-height:300px"><p class="plain" style="font-size:20px; margin:0">Held out: 50 development prompts written by the authors; 300 test prompts, 70 from r/AskReddit and 230 written by a second group of authors.</p></div>
</div>
</div>

<p class="footnote">Zhou et al. 2023 · §2.1, §2.2, Table 1. Chart ours; Table 1 says "Natural Instructions", the text Super-Natural Instructions; the 750 + 250 grouping is the paper's. STEM: science, technology, engineering, mathematics. r/WritingPrompts, r/AskReddit: Reddit forums for story premises and open questions. Super-Natural Instructions: a collection of language tasks with written instructions</p>

---

<p class="eyebrow"><span class="paper">Zhou et al. 2023</span> · §2 · Appendix, training examples</p>

## Two of the 1,000 Training Examples

<div class="rows">
<p class="lead">The authors aim for diverse prompts and one helpful-assistant style of response.</p>
<div class="cols">
<div class="text">

<div class="task"><span class="k">Mined from Stack Exchange (other): prompt</span>Was the Millennium Falcon a one-off or was it mass produced?<br><span class="k">Response</span>The Millennium Falcon is not unique; it was a model YT-1300f Corellian light freighter. This implies that there are other similar ships, including other variations on the YT-1300 model. [...] Note, however, that the Millennium Falcon has been highly customized; some of the custom work is mentioned in The Force Awakens. It's not clear just how much of the ship is stock and how much is custom.</div>

</div>
<div class="text">

<div class="task"><span class="k">Written by the authors: prompt</span>I am planning to start a book club with some friends. Can you write an email invitation for the same?<br><span class="k">Response</span><mark>Here is an example email invitation for a book club:</mark><br>Subject: Join me for a book club!<br>Hi [Friend's Name], how are you?<br>I'm starting a book club with some friends, and I'd love to have you join us!<br>[...]<br>Would love to see you there!<br>Thanks,<br>[Your Name]</div>

</div>
</div>
<p class="plain">In their own answers the authors set a uniform tone: many acknowledge the question (marked), then answer it. They report that this consistent format improved results in preliminary experiments.</p>
</div>

<p class="footnote">Zhou et al. 2023 · §2.2, Appendix "Training Examples". Verbatim; [...] marks our cuts, nothing else is changed. The prompt of each example is its first line. Stack Exchange: a question and answer site, here a filtered answer</p>

---

<p class="eyebrow"><span class="paper">Zhou et al. 2023</span> · §3 · Appendix, perplexity</p>

## The Training Recipe

<div class="rows">
<p class="lead">The settings are standard; the checkpoint is picked by hand, because perplexity misleads.</p>
<div class="cols wide-fig" style="align-items:start">
<div class="text">

- 15 epochs of AdamW (weight decay 0.1); learning rate 1e-5 falling linearly to 1e-6; batch 32; texts cut at 2,048 tokens.
- Residual dropout rises from 0 at the bottom layer to 0.3 at the top.
- A new end-of-turn token (EOT) closes each utterance, apart from the pretrained end token.
- Checkpoints between epochs 5 and 10 are picked by hand on the 50 development prompts.

</div>
<div class="fig" style="flex-direction:column; gap:10px"><img src="img/week-12-lima-ppl.png" alt="The paper's appendix figure for LIMA 65B: validation perplexity in red rises from about 5 to about 10 over training steps 60 to 420, while generation quality in blue, scored by ChatGPT, also rises from about 3.9 to about 4.1" style="max-height:250px"><p class="plain" style="font-size:20px; margin:0">Red: validation perplexity on held-out Stack Exchange data, rising with training. Blue: generation quality scored by ChatGPT, a small rise (about 3.9 to 4.1) with overlapping error bars. Perplexity cannot pick the checkpoint, so the authors pick by hand.</p></div>
</div>
</div>

<p class="footnote">Zhou et al. 2023 · §3; appendix figure on perplexity and quality. Perplexity: how surprised the model is by held-out text. Epoch: one pass over the 1,000. AdamW: Adam with decoupled weight decay. Residual dropout: random zeroing on residual connections. ChatGPT: GPT-3.5 Turbo grading helpfulness 1 to 6</p>

---

<p class="eyebrow"><span class="paper">Zhou et al. 2023</span> · §4 · Figs. 1, 2, 3</p>

## Human Preference Against Five Models

<div class="rows">
<p class="lead">Crowd workers rate LIMA equal or better than DaVinci003 in 65% of 300 test prompts, and than GPT-4 in 43%.</p>
<div class="fig" style="display:flex; gap:28px; justify-content:center; align-items:flex-end"><img src="img/week-12-lima-human.png" alt="Fig. 1: stacked bars of LIMA wins, ties and LIMA loses against five models, judged by crowd workers; against GPT-4, 18, 25 and 57 percent" style="max-height:260px"><img src="img/week-12-lima-gpt4.png" alt="Fig. 2: the same comparison with GPT-4 as the annotator; against GPT-4, 19, 15 and 66 percent" style="max-height:260px"><img src="img/week-12-lima-analysis.png" alt="Fig. 3: LIMA alone on 50 test prompts, 50 percent excellent, 38 percent pass, 12 percent fail" style="max-height:260px"></div>
<p class="plain">Left and middle: each bar splits the prompts into LIMA better, a tie, and the other model better; crowd workers judged on the left, GPT-4 on the middle. Right: LIMA alone on 50 prompts. Equal or better for LIMA with crowd workers (win plus tie): Alpaca 74% (ours, 53 + 21), DaVinci003 65%, Bard 58%, Claude 46%, GPT-4 43%.</p>
</div>

<p class="footnote">Zhou et al. 2023 · §4.2, §4.3. Alpaca 65B: LLaMA 65B tuned on 52,000 examples. DaVinci003, GPT-4: OpenAI models tuned with human feedback. Bard: Google. Claude: Anthropic. Fail, pass, excellent: graded by the authors against the prompt's requirements. Crowd workers: paid online annotators. Tie: neither answer significantly better</p>

---

<p class="eyebrow"><span class="paper">Zhou et al. 2023</span> · §5 · Figs. 5, 6</p>

## Diversity and Quality, Not Quantity

<div class="rows">
<p class="lead">In 7B ablations, filtered answers and varied prompts raise the score; more filtered Stack Exchange data does not.</p>
<div class="fig" style="display:flex; gap:40px; justify-content:center; align-items:flex-end"><img src="img/week-12-lima-quality.png" alt="Fig. 5: generation quality of 7B models trained on 2,000 examples: wikiHow 3.49, unfiltered Stack Exchange 3.33, filtered Stack Exchange 3.83, with 95 percent intervals" style="max-height:255px"><img src="img/week-12-lima-quantity.png" alt="Fig. 6: generation quality stays flat as filtered Stack Exchange training data grows from 2K to 32K examples" style="max-height:255px"></div>
<p class="plain">Score: ChatGPT grades helpfulness from 1 to 6, averaged over 5 responses per test prompt, with 95% intervals. Left: 2,000 examples each; wikiHow has good answers but only how-to prompts, unfiltered Stack Exchange has varied prompts but no answer filter. Right: 2K to 32K filtered Stack Exchange examples, flat.</p>
</div>

<p class="footnote">Zhou et al. 2023 · §5, Figs. 5, 6. All models are 7B LLaMA with the same settings. ChatGPT: GPT-3.5 Turbo. The authors note Stack Exchange and wikiHow differ in other ways too, so diversity is only proxied</p>

---

<p class="eyebrow"><span class="paper">Zhou et al. 2023</span> · §6 · Fig. 7</p>

## Dialogue From Thirty Examples

<div class="cols">
<div class="text">

<p class="lead" style="margin-top:0">With no dialogue in training LIMA is coherent but often fails; 30 dialogue chains lift excellent turns from 45% to 76%.</p>

- Zero-shot, over 10 live conversations, LIMA refers back to earlier turns, yet in 6 of 10 it fails to follow the prompt within 3 interactions.
- The 30 added chains: 10 written by the authors, 20 edited Stack Exchange comment chains. LIMA is retrained from the pretrained model on 1,030 examples.
- Fails fall from 15 in 42 turns to 1 in 46. The new model is significantly better in 7 of 10 whole conversations and tied in 3.

</div>
<div class="fig"><img src="img/week-12-lima-dialogue.png" alt="Fig. 7: share of dialogue turns rated excellent, pass and fail; zero-shot 45.2, 19.1 and 35.7 percent; dialogue fine-tuned 76.1, 21.7 and 2.2 percent" style="max-height:395px"></div>
</div>

<p class="footnote">Zhou et al. 2023 · §6, Fig. 7. Zero-shot: no dialogue example in training. Excellent, pass, fail: the authors' grades of each response, as in §4.3. Each conversation uses the same prompts for both models. Bars: share of turns over the 10 test chats</p>

---

<p class="eyebrow"><span class="paper">Zhou et al. 2023</span> · §4.3 · §7</p>

## Limits the Authors State

<div class="rows">
<p class="lead">The checks outside the training distribution are small, and the authors name two limits.</p>
<div class="text">

- On 20 out-of-distribution prompts, 20% fail, 35% pass and 45% are excellent; of 50 random test prompts analysed, 43 had a training example somewhat related in format.
- On 30 sensitive test prompts, LIMA responds safely to 80%, including 6 of 10 with malicious intent; 13 safety examples were in training; implicit harmful intent is handled less safely.
- The first limit: "the mental effort in constructing such examples is significant and difficult to scale up."
- The second: "LIMA is not as robust as product-grade models; [...] an unlucky sample during decoding or an adversarial prompt can often lead to a weak response."

</div>
</div>

<p class="footnote">Zhou et al. 2023 · §4.3 (out of distribution, safety), §7 (quotes verbatim; [...] ours). Out of distribution: prompts with no similar task in the training set. Sample sizes are the paper's; the authors call the 20-prompt result small</p>


---


<!-- .slide: class="cover divider" data-visibility="hidden" -->

<p class="kicker">Instruction tuning · reading 4 of 4</p>
<h1>Rafailov et al. 2023</h1>
<p class="subtitle">Direct Preference Optimization: Your Language Model is Secretly a Reward Model</p>
<p class="question">The reward model and the RL loop drop out of RLHF.</p>
<ol class="track" style="grid-template-columns: repeat(4, 1fr); gap: 12px"><li class="done">Ouyang 2022<span>InstructGPT</span></li><li class="done">Wang 2023<span>Self-Instruct</span></li><li class="done">Zhou 2023<span>LIMA</span></li><li class="now">Rafailov 2023<span>DPO</span></li></ol>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §1 · Fig. 1</p>

## RLHF Without Reinforcement Learning

<div class="rows">
<p class="lead">RLHF fits a reward model and then runs RL against it; DPO trains the language model on the preference data directly.</p>
<div class="fig"><img src="img/week-12-dpo-fig1.png" alt="The paper's Figure 1. Left, RLHF: preference data with a preferred answer y_w and a dispreferred answer y_l feeds maximum likelihood that trains a reward model; the reward model and the LM policy then exchange label rewards and sample completions in a reinforcement learning loop. Right, DPO: the same preference data goes through maximum likelihood straight to the final LM" style="max-height:170px"></div>
<div class="points">
<div class="text">

- RLHF (reinforcement learning from human feedback) needs a reward model, sampling from the policy during training, and RL (PPO, Week 4).

</div>
<div class="text">

- DPO (Direct Preference Optimization) needs one training stage: a maximum-likelihood (classification) loss on that data.
- It fits an "implicit" reward model and extracts its optimal policy "in closed form".

</div>
</div>
<p class="plain" style="font-size:20px">Both start from the same preference data. $x$: the prompt. $y_w$: the preferred answer. $y_l$: the dispreferred answer.</p>
</div>

<p class="footnote">Rafailov et al. 2023 · arXiv 2305.18290 · §1, Fig. 1. Maximum likelihood: choose the weights that make the labelled data most probable. PPO: proximal policy optimization, the RL method of Week 4. "Implicit", "closed form": the Fig. 1 caption</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §3 · Appendix Table 5</p>

## A Preference Pair

<div class="rows">
<p class="lead">Each training example is a triple: a prompt, a preferred answer and a dispreferred one.</p>
<div class="cols">
<div class="text">

<div class="task"><span class="k">Prompt x (shortened)</span>SUBREDDIT: r/relationships<br>TITLE: I [22 M] am about to propose to my girlfriend [22F] of almost 2 years, and I can't calm myself down<br>POST: Alright, so I am preparing to propose to my girlfriend of almost 2 years [...] Any suggestions on how to relax leading up to it? I would like to be able to sleep...<span class="k">Preferred answer y_w</span>TL;DR: About to propose to my girlfriend of almost 2 years, but I am extremely anxious and can't sleep. How can I relax?<span class="k">Dispreferred answer y_l (shortened)</span>TL;DR: I am about to ask my girlfriend of almost 2 years to marry me, and I can't calm myself down. Any tips on how to relax? I would like to be able to sleep tonight (and the night before)....[...]</div>

</div>
<div class="text">

<dl class="where">
<dt>$x$</dt><dd>the prompt, here a Reddit post to summarise</dd>
<dt>$y_w$</dt><dd>the preferred answer, "w" for winner</dd>
<dt>$y_l$</dt><dd>the dispreferred answer, "l" for loser</dd>
<dt>$\mathcal{D}$</dt><dd>the dataset of triples $(x, y_w, y_l)$</dd>
</dl>

- In the training data, a human labeler picks the better of two answers sampled from the SFT model (§3).
- The paper's appendix shows no pair from the data. This one is its GPT-4-judged sample, which has the same shape.

</div>
</div>
</div>

<p class="footnote">Rafailov et al. 2023 · §3, Appendix Table 5 (DPO vs PPO, DPO preferred by GPT-4: "more effectively summarizes the main points"). [...]: ours, cut text (y_l ends in a long run of dots). SFT: supervised fine-tuning. Reading ours</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §3 · Eq. 1 · Derivation, step 1 of 8</p>

## Step 1: Only Reward Differences Matter

<div class="rows">
<p class="lead">The paper models each human choice with Bradley-Terry: the odds depend only on the gap between the two answers' rewards.</p>
<div class="eq" style="font-size:22px">$$\begin{aligned}
p^*(y_1\succ y_2\mid x)&=\frac{\exp r^*(x,y_1)}{\exp r^*(x,y_1)+\exp r^*(x,y_2)} && \text{Eq. 1}\\
&=\frac{1}{1+\exp\big(r^*(x,y_2)-r^*(x,y_1)\big)} && \text{divide top and bottom by }\exp r^*(x,y_1)\\
&=\sigma\big(r^*(x,y_1)-r^*(x,y_2)\big) && \text{definition of }\sigma
\end{aligned}$$</div>
<dl class="where">
<dt>$p^*(y_1\succ y_2\mid x)$</dt><dd>the chance a human prefers answer $y_1$ to answer $y_2$ for prompt $x$; $\succ$ reads "is preferred to"</dd>
<dt>$r^*(x,y)$</dt><dd>the hidden true reward: one number for how good answer $y$ is; nobody observes it</dd>
<dt>$\sigma(z)$</dt><dd>the logistic function $1/(1+e^{-z})$; it turns any number into a probability</dd>
</dl>
<p class="plain" style="font-size:20px"><b>Toy (ours).</b> Rewards 2 and 1: $\sigma(2-1)=\sigma(1)=0.731$. Add 5 to both, 7 and 6: still $\sigma(1)=0.731$. An amount added to both answers of a prompt drops out. Step 7 uses exactly this.</p>
</div>

<p class="footnote">Rafailov et al. 2023 · §3, Eq. 1 (exponential form); the $\sigma$ form is stated in §4. Bradley-Terry: Bradley and Terry 1952, cited in §3. Middle step and toy: ours</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §3 · Eq. 2 · Derivation, step 2 of 8</p>

## Step 2: Fitting a Reward Model

<div class="rows">
<p class="lead">$r^*$ is hidden, so RLHF fits a network $r_\phi$ in its place: maximum likelihood on the labelled pairs, using Eq. 1.</p>
<div class="eq">$$\mathcal{L}_R(r_\phi,\mathcal{D})=-\mathbb{E}_{(x,y_w,y_l)\sim\mathcal{D}}\Big[\log\sigma\big(r_\phi(x,y_w)-r_\phi(x,y_l)\big)\Big]$$</div>
<dl class="where">
<dt>$r_\phi(x,y)$</dt><dd>the reward model, often started from the SFT model with a linear layer on top that outputs one number; $\phi$ are its weights</dd>
<dt>$\sigma(\cdot)$</dt><dd>Eq. 1 with $r_\phi$ in place of $r^*$: the model's chance that the labeler's winner $y_w$ beats the loser $y_l$</dd>
<dt>$-\mathbb{E}[\log\cdot]$</dt><dd>the negative log of that chance, averaged over the triples $(x,y_w,y_l)$ in the dataset $\mathcal{D}$</dd>
</dl>
<p class="plain" style="font-size:20px">The paper frames it as binary classification: did $y_w$ win? It is Week 4's reward-model loss, for pairs only. <b>Toy (ours).</b> $r_\phi(x,y_w)=2$ and $r_\phi(x,y_l)=1$ give $-\ln\sigma(1)=0.313$; the order reversed gives $-\ln\sigma(-1)=1.313$.</p>
<p class="plain" style="font-size:20px">After this fit, RLHF holds $r_\phi$ fixed and uses it as the reward in step 3. Step 8 comes back to this exact loss.</p>
</div>

<p class="footnote">Rafailov et al. 2023 · §3, Eq. 2 ("Framing the problem as a binary classification we have the negative log-likelihood loss"); the linear layer on the SFT model: §3. SFT: supervised fine-tuning. Week 4 link and toy: ours</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §3 · Eq. 3 · Derivation, step 3 of 8</p>

## Step 3: Reward Minus a KL Penalty

<div class="rows">
<p class="lead">With $r_\phi$ fixed, RL looks for the policy that earns high reward without moving far from the reference model.</p>
<div class="eq">$$\max_{\pi_\theta}\ \mathbb{E}_{x\sim\mathcal{D},\,y\sim\pi_\theta(y\mid x)}\big[r_\phi(x,y)\big]-\beta\,\mathbb{D}_{\rm KL}\big[\pi_\theta(y\mid x)\,\|\,\pi_{\rm ref}(y\mid x)\big]$$</div>
<dl class="where">
<dt>$\pi_\theta$</dt><dd>the policy being trained: the language model, giving each answer $y$ to prompt $x$ a probability</dd>
<dt>$\pi_{\rm ref}$</dt><dd>the frozen reference model, the SFT model that training starts from</dd>
<dt>$\mathbb{D}_{\rm KL}$, $\beta$</dt><dd>how far the policy's answers are from the reference's (Week 4's KL); $\beta$ sets the price of moving away</dd>
<dt>$\mathbb{E}$</dt><dd>the average over prompts $x$ from $\mathcal{D}$ and answers $y$ sampled from the policy</dd>
</dl>
<p class="plain" style="font-size:20px">The KL is itself an average over the policy's answers, $\mathbb{D}_{\rm KL}[\pi\,\|\,\pi_{\rm ref}]=\mathbb{E}_{y\sim\pi}\big[\log\frac{\pi(y\mid x)}{\pi_{\rm ref}(y\mid x)}\big]$, so each sampled answer scores $r_\phi(x,y)-\beta\log\frac{\pi_\theta(y\mid x)}{\pi_{\rm ref}(y\mid x)}$. RLHF maximises that score with PPO. It needs RL because the answers are sampled tokens: the objective cannot be differentiated through the sampling.</p>
<p class="plain" style="font-size:20px">Names against Week 4: $r_\phi$ is Week 4's $r_\theta$; $\pi_{\rm ref}$ is $\pi^{\rm SFT}$; $\pi_\theta$ is $\pi^{\rm RL}_\phi$. Eq. 3 drops Week 4's pretraining term.</p>
</div>

<p class="footnote">Rafailov et al. 2023 · §3, Eq. 3; the per-answer score: prior work "construct[s] the reward function" $r_\phi-\beta(\log\pi_\theta-\log\pi_{\rm ref})$ "and maximize[s] using PPO"; "Due to the discrete nature of language generation, this objective is not differentiable". KL: Kullback-Leibler divergence. PPO: proximal policy optimization. Name mapping: ours</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §4 · Eq. 4 · Appendix A.1, Eq. 12 · Derivation, step 4 of 8</p>

## Step 4: The Optimum in Closed Form

<div class="rows">
<p class="lead">Four rewrites turn the objective into a KL divergence to one policy, $\pi_r$, so $\pi_r$ is the best policy.</p>
<div class="eq" style="font-size:20px">$$\begin{aligned}
&\max_\pi\ \mathbb{E}_{y\sim\pi}\Big[r(y)-\beta\log\frac{\pi(y)}{\pi_{\rm ref}(y)}\Big] && \text{step 3, one prompt}\\
=\ &\min_\pi\ \mathbb{E}_{y\sim\pi}\Big[\log\frac{\pi(y)}{\pi_{\rm ref}(y)}-\frac{1}{\beta}r(y)\Big] && \text{multiply by }{-1/\beta}\text{: max becomes min, same winner}\\
=\ &\min_\pi\ \mathbb{E}_{y\sim\pi}\Big[\log\frac{\pi(y)}{\pi_{\rm ref}(y)\,e^{r(y)/\beta}}\Big] && r/\beta=\log e^{r/\beta}\text{, merge the logs}\\
=\ &\min_\pi\ \mathbb{E}_{y\sim\pi}\Big[\log\frac{\pi(y)}{\pi_r(y)}-\log Z\Big] && \pi_{\rm ref}(y)\,e^{r(y)/\beta}=Z\,\pi_r(y)\text{, by Eq. 4 below}\\
=\ &\min_\pi\ \Big(\mathbb{D}_{\rm KL}\big[\pi\,\|\,\pi_r\big]-\log Z\Big) && \text{KL}\ge 0\text{, zero only at }\pi=\pi_r\text{; }Z\text{ has no }\pi
\end{aligned}$$</div>
<div class="eq" style="font-size:20px">$$\begin{aligned}
\pi_r(y)&=\frac{1}{Z}\,\pi_{\rm ref}(y)\,e^{r(y)/\beta} && \text{Eq. 4: the chance that policy }\pi_r\text{ writes answer }y\\
Z&=\textstyle\sum_y\pi_{\rm ref}(y)\,e^{r(y)/\beta} && \text{the partition function: makes }\pi_r\text{ sum to 1 over answers}
\end{aligned}$$</div>
</div>

<p class="footnote">Rafailov et al. 2023 · §4, Eq. 4; Appendix A.1, Eq. 12 (it names this policy $\pi^*$; we keep Eq. 4's $\pi_r$). One prompt, dropped: $\pi(y)$ is $\pi(y\mid x)$, $Z$ is $Z(x)$. $r$: any fixed reward ($r_\phi$ in RLHF). KL never negative, zero only between equal distributions: Gibbs' inequality, cited in A.1. Reasons: ours; "same winner" as $\beta>0$</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §4 · Eq. 4 · Derivation, step 5 of 8 · toy, ours</p>

## Step 5: The Optimum on Three Answers

<div class="rows">
<p class="lead">$\pi_r$ reweights the reference by $e^{r/\beta}$: the smaller $\beta$, the more weight on the best answer.</p>
<div class="cols" style="align-items:start">
<div class="text">
<p class="plain" style="font-size:19px">One prompt, three answers; rewards 0, 1, 2; $\beta=1$. The reference writes them with chance 0.5, 0.3, 0.2. Boost each by $e^{r}$, giving 0.50, 0.82, 1.48. Divide by their sum $Z=2.79$: $\pi_r$ writes them with chance 0.18, 0.29, 0.53.</p>
<table class="rules tight compact" style="font-size:17px">
<tr><td>policy</td><td>reward</td><td>KL</td><td>objective</td></tr>
<tr><td>reference</td><td class="num">0.70</td><td class="num">0</td><td class="num">0.70</td></tr>
<tr><td><b>$\pi_r$</b></td><td class="num">1.35</td><td class="num">0.32</td><td class="num"><b>1.03</b></td></tr>
<tr><td>0.25, 0.15, 0.60</td><td class="num">1.35</td><td class="num">0.38</td><td class="num">0.97</td></tr>
<tr><td>all on answer 3</td><td class="num">2.00</td><td class="num">1.61</td><td class="num">0.39</td></tr>
</table>
<p class="plain" style="font-size:19px">Reward: average reward. Objective: reward minus $\beta$ times KL. The third row earns what $\pi_r$ earns but moves further from the reference. Nothing beats $\pi_r$; its objective is $\beta\log Z$.</p>
</div>
<div class="fig" style="flex-direction:column; justify-content:flex-start"><img src="img/week-12-dpo-toy-optimum.png" alt="Our toy bar chart. Three answers with rewards 0, 1 and 2. Reference probabilities 0.50, 0.30, 0.20. The optimal policy at beta 2 gives 0.33, 0.32, 0.35; at beta 1 it gives 0.18, 0.29, 0.53; at beta 0.5 it gives 0.04, 0.16, 0.80. Smaller beta moves more probability to the reward-2 answer" style="max-height:370px">
<p class="plain" style="font-size:19px; width:100%; margin-top:10px">Here $Z$ sums three answers; for a language model it sums every possible text: "expensive to estimate".</p></div>
</div>
</div>

<p class="footnote">Rafailov et al. 2023 · §4, Eq. 4; "expensive to estimate the partition function": §4. Toy numbers, chart and table: ours (reference, rewards and the third policy made up; values computed from Eq. 4 and Eq. 3). KL in nats</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §4 · Eq. 5 · Derivation, step 6 of 8</p>

## Step 6: Reading the Reward From the Policy

<div class="rows">
<p class="lead">Take the log of Eq. 4 and solve for $r$: any reward can be written through its own optimal policy.</p>
<div class="eq" style="font-size:22px">$$\begin{aligned}
\log\pi_r(y\mid x)&=\log\pi_{\rm ref}(y\mid x)+\frac{1}{\beta}r(x,y)-\log Z(x) && \text{log of Eq. 4}\\
r(x,y)&=\beta\log\frac{\pi_r(y\mid x)}{\pi_{\rm ref}(y\mid x)}+\beta\log Z(x) && \text{solve for }r\text{: Eq. 5}
\end{aligned}$$</div>
<p class="plain" style="font-size:20px"><b>Toy check (ours, step 5, $\beta=1$).</b> Answer 3: $\log\frac{0.529}{0.2}+\log 2.793=0.973+1.027=2$, its reward. Answer 1: $\log\frac{0.179}{0.5}+1.027=-1.027+1.027=0$.</p>
<p class="plain" style="font-size:20px">The paper applies Eq. 5 to the true reward $r^*$ and its optimal policy $\pi^*$, the policy RLHF is trying to reach:</p>
<div class="eq" style="font-size:22px">$$r^*(x,y)=\beta\log\frac{\pi^*(y\mid x)}{\pi_{\rm ref}(y\mid x)}+\beta\log Z(x)$$</div>
<p class="plain" style="font-size:20px">$\pi^*$: Eq. 4 with $r^*$ in place of $r$; $Z(x)$ is then built from $r^*$ too. All three, $r^*$, $\pi^*$ and $Z(x)$, are unknown. Step 7 removes $Z(x)$.</p>
</div>

<p class="footnote">Rafailov et al. 2023 · §4, Eq. 5 ("we first take the logarithm of both sides of Eq. 4 and then with some algebra we obtain"); "We can apply this reparameterization to the ground-truth reward $r^*$ and corresponding optimal model $\pi^*$". First line and toy: ours</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §4 · Eq. 6 · Appendix A.2 · Derivation, step 7 of 8</p>

## Step 7: The Partition Function Cancels

<div class="rows">
<p class="lead">Bradley-Terry needs only the reward difference, and both answers carry the same $\beta\log Z(x)$, so it drops out.</p>
<div class="eq" style="font-size:22px">$$\begin{aligned}
r^*(x,y_1)-r^*(x,y_2)&=\Big[\beta\log\frac{\pi^*(y_1\mid x)}{\pi_{\rm ref}(y_1\mid x)}+\beta\log Z(x)\Big]-\Big[\beta\log\frac{\pi^*(y_2\mid x)}{\pi_{\rm ref}(y_2\mid x)}+\beta\log Z(x)\Big]\\
&=\beta\log\frac{\pi^*(y_1\mid x)}{\pi_{\rm ref}(y_1\mid x)}-\beta\log\frac{\pi^*(y_2\mid x)}{\pi_{\rm ref}(y_2\mid x)}
\end{aligned}$$</div>
<p class="plain" style="font-size:20px">Put that difference into step 1's $\sigma$ form of Bradley-Terry:</p>
<div class="eq" style="font-size:22px">$$p^*(y_1\succ y_2\mid x)=\sigma\Big(\beta\log\frac{\pi^*(y_1\mid x)}{\pi_{\rm ref}(y_1\mid x)}-\beta\log\frac{\pi^*(y_2\mid x)}{\pi_{\rm ref}(y_2\mid x)}\Big)\qquad\text{(Eq. 6)}$$</div>
<p class="plain" style="font-size:20px">$Z(x)$ depends on the prompt but not on the answer, so it is the same for $y_1$ and $y_2$: step 1's toy, where adding 5 to both rewards changed nothing. The chance a human prefers $y_1$ is now written with the optimal policy and the reference only: no reward, no $Z(x)$.</p>
</div>

<p class="footnote">Rafailov et al. 2023 · §4, Eq. 6 ("the partition function cancels"); Appendix A.2 substitutes into the exponential form of Eq. 1 and ends in this $\sigma$ form. The paper prints Eq. 6 as $1/(1+\exp(\cdot))$, the same value. Route via the difference: §4's text; the written-out lines: ours</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §4 · Eq. 7 · Derivation, step 8 of 8</p>

## Step 8: The DPO Loss

<div class="rows">
<p class="lead">$\pi^*$ is unknown, so a trainable policy $\pi_\theta$ takes its place, fitted by maximum likelihood on the pairs: step 2's loss with a new reward.</p>
<div class="eq" style="font-size:22px">$$\mathcal{L}_R(r_\phi,\mathcal{D})=-\mathbb{E}_{(x,y_w,y_l)\sim\mathcal{D}}\Big[\log\sigma\Big(\,r_\phi(x,y_w)-r_\phi(x,y_l)\,\Big)\Big]\qquad\text{(Eq. 2, step 2)}$$</div>
<div class="eq" style="font-size:22px">$$\mathcal{L}_{\rm DPO}(\pi_\theta;\pi_{\rm ref})=-\mathbb{E}_{(x,y_w,y_l)\sim\mathcal{D}}\Big[\log\sigma\Big(\beta\log\frac{\pi_\theta(y_w\mid x)}{\pi_{\rm ref}(y_w\mid x)}-\beta\log\frac{\pi_\theta(y_l\mid x)}{\pi_{\rm ref}(y_l\mid x)}\Big)\Big]\qquad\text{(Eq. 7)}$$</div>
<p class="plain" style="font-size:20px">Same loss, with $r_\phi(x,y)$ replaced by $\beta\log\frac{\pi_\theta(y\mid x)}{\pi_{\rm ref}(y\mid x)}$: the language model plays the reward model, as the paper's title says. No separate reward model, no sampling during training, no RL. $\pi_\theta$: the policy being trained; $\pi_{\rm ref}$: the frozen reference; $\beta$: the KL strength; $\mathcal{D}$: the triples (prompt, preferred, dispreferred). $\pi(y\mid x)$ is the probability of the whole answer, the product of its token probabilities.</p>
<p class="plain" style="font-size:20px"><b>Toy check (ours).</b> $\beta=0.1$; $\log\pi_\theta(y_w\mid x)=-12$, $\log\pi_{\rm ref}(y_w\mid x)=-14$; $\log\pi_\theta(y_l\mid x)=-20$, $\log\pi_{\rm ref}(y_l\mid x)=-18$. Inside $\sigma$: $0.1\times(2-(-2))=0.4$. Loss: $-\ln\sigma(0.4)=-\ln 0.599=0.513$. If $\pi_\theta=\pi_{\rm ref}$ it is $\ln 2=0.693$.</p>
</div>

<p class="footnote">Rafailov et al. 2023 · §4, Eq. 7 ("Analogous to the reward modeling approach (i.e. Eq. 2), our policy objective becomes"); Eq. 7 is also the paper's PyTorch function <code>dpo_loss</code>; no sampling during fine-tuning: abstract. The toy log-probabilities are made up (sums over an answer's tokens); the arithmetic is ours</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §4 · the gradient</p>

## What the Gradient Does

<div class="rows">
<p class="lead">Each pair raises the probability of $y_w$ and lowers that of $y_l$, weighted by how wrongly the implicit reward orders them.</p>
<div class="eq">$$\nabla_\theta\mathcal{L}_{\rm DPO}=-\beta\,\mathbb{E}\Big[\sigma\big(\hat r_\theta(x,y_l)-\hat r_\theta(x,y_w)\big)\big(\nabla_\theta\log\pi_\theta(y_w\mid x)-\nabla_\theta\log\pi_\theta(y_l\mid x)\big)\Big]$$</div>
<p class="plain" style="font-size:19px">$\hat r_\theta(x,y)=\beta\log\frac{\pi_\theta(y\mid x)}{\pi_{\rm ref}(y\mid x)}$: the implicit reward. $\sigma(\cdot)$: the weight. $\nabla_\theta\log\pi_\theta(y\mid x)$: the direction in weight space that makes $y$ more likely. $x, y_w, y_l$, $\beta$, $\mathbb{E}$: as on the last slide.</p>
<div class="points">
<div class="text">
<ul>
<li>Toy numbers from the last slide (ours): $\hat r_\theta(y_w)=0.2$, $\hat r_\theta(y_l)=-0.2$, weight $\sigma(-0.4)=0.40$.</li>
<li>With the order wrong, $\hat r_\theta(y_w)=-0.2$ and $\hat r_\theta(y_l)=0.2$, the weight is $\sigma(0.4)=0.60$.</li>
</ul>
</div>
<div class="text">
<div class="task"><span class="k">A naive version without the weight "can cause the language model to degenerate"; the paper's example is its unlikelihood baseline (no weight), TL;DR, temperature 1.0 (shortened)</span>TL;DR: when an old woman was tripping the when when when when when when when when when when when when when when when when when when [...]</div>

</div>
</div>
</div>

<p class="footnote">Rafailov et al. 2023 · §4, gradient equation; Appendix Table 3, "Unlikelihood" (raise log p(y_w), lower log p(y_l), no weight; the paper's stand-in). [...]: ours, cut. Weights computed by us from the toy numbers</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §6.1 · Fig. 2 left</p>

## Controlled Sentiment: Reward Against KL

<div class="rows">
<p class="lead">In this controlled test, DPO gets the highest reward at every KL, as the paper reports.</p>
<div class="cols wide-fig">
<div class="text">
<ul>
<li>Task: $x$ is the start of an IMDb movie review; the policy must continue it with positive sentiment.</li>
<li>A pre-trained sentiment classifier makes the preference pairs and scores the reward, so the true reward is known; no humans.</li>
<li>Each point is a policy checkpoint, evaluated every 100 training steps, at its KL divergence from $\pi_{\rm ref}$.</li>
<li>Even PPO given the true reward (PPO-GT) stays below DPO.</li>
</ul>
</div>
<div class="fig"><img src="img/week-12-dpo-frontier.png" alt="The paper's Figure 2 left: scatter of reward (0.4 to 1.0) against KL to the reference policy (0 to 20) on IMDb sentiment generation. DPO points sit near 1.0 from KL 3 onward; PPO and PPO-GT rise from 0.5 at KL 0 to about 0.9 at KL 12; PPO-GT (TRL), unlikelihood and preferred fine-tuning stay lower" style="max-height:380px"></div>
</div>
</div>

<p class="footnote">Rafailov et al. 2023 · §6.1, Fig. 2 left; GPT-2-large, reward from a RoBERTa sentiment classifier (Appendix C.1). IMDb: Internet Movie Database reviews. KL: summed over tokens, averaged over test prompts. Preferred-FT: fine-tune on $y_w$ only. The sweep has 22 runs in all</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §6.2 · Fig. 2 right and Fig. 3 left</p>

## Summarization and Dialogue Win Rates

<div class="rows">
<p class="lead">DPO is far more robust to temperature than PPO, and is the only computationally efficient method to beat the chosen answers on dialogue.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr; flex:1; min-height:0">
<div class="fig"><img src="img/week-12-dpo-tldr.png" alt="The paper's TL;DR summarization win rate against sampling temperature. DPO is about 0.62 at temperature 0 and 0.39 at 1.0; PPO is 0.57 at 0 and 0.07 at 1.0; best of 128 peaks near 0.57" style="max-height:290px"></div>
<div class="fig"><img src="img/week-12-dpo-dialogue.png" alt="The paper's Anthropic-HH dialogue win rate against sampling temperature. DPO rises from 0.37 at 0.25 to 0.63 at 1.0 and is above 0.5 from temperature 0.7; best of 128 is near 0.54 to 0.61; preferred fine-tuning and Pythia-2.8B are lower" style="max-height:290px"></div>
</div>
<p class="plain" style="font-size:20px"><b>Win rate</b>: the share of test prompts where GPT-4 prefers the method's answer to the baseline's (human summary; dataset's chosen answer). DPO is about 61% on summarization at temperature 0; PPO about 57%. On dialogue DPO is the only computationally efficient method that beats the chosen answers.</p>
</div>

<p class="footnote">Rafailov et al. 2023 · §6.2. TL;DR: Reddit post summaries; Anthropic HH: 170k helpful and harmless dialogues. Temperature: higher means more random sampling. Best of 128: sample 128, keep the top by learned reward. Error bars: the paper's</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §6.4 · Table 2 · chart ours</p>

## Checking the GPT-4 Judge

<div class="rows">
<p class="lead">GPT-4 agrees with people about as often as people agree with each other.</p>
<div class="cols wide-fig">
<div class="text">

- The paper compares GPT-4 with 25 volunteer raters on TL;DR summaries.
- GPT-4 (S) asks which summary is better; GPT-4 (C) also asks which is more concise. (S) prefers longer summaries than humans do, so (C) is used for the main results.
- Human win rates against PPO at temperature 0: DPO 58%, SFT 43%, PPO-1 17%.
- GPT-4 (C) gives 54%, 32% and 12%.

</div>
<div class="fig"><img src="img/week-12-dpo-agree.png" alt="Our bar chart of the paper's Table 2. Agreement in percent: DPO, GPT-4 (S) with a human 70, GPT-4 (C) with a human 67, one human with another 65; SFT, 77 and 79, no second human; PPO-1, 86, 85 and 87" style="max-height:360px"></div>
</div>
</div>

<p class="footnote">Rafailov et al. 2023 · §6.4, Table 2; chart ours. Agreement: share of judgments where two judges pick the same summary. DPO, SFT: temperature 0.25; PPO-1: PPO at temperature 1.0; each against PPO at 0. Win rate as in the last slide</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Rafailov et al. 2023</span> · §1, §3, §4 · table ours</p>

## What Each Method Needs

<div class="rows">
<p class="lead">In this comparison (ours), DPO keeps the preference data of RLHF and drops the reward model, the value model and the sampling loop.</p>
<table class="rules" style="font-size:19px">
<tr><td>Method</td><td>Data</td><td>Models held in training</td><td>Samples from policy in training</td><td>Stages after SFT</td></tr>
<tr><td>SFT</td><td>prompts with written answers</td><td>one: the policy</td><td>no</td><td>none</td></tr>
<tr><td>RLHF with PPO</td><td>preference pairs, plus prompts for RL</td><td>four: policy, value, reward, SFT</td><td>yes</td><td>two: reward model, then RL</td></tr>
<tr><td>DPO</td><td>preference pairs $(x, y_w, y_l)$</td><td>two: policy, frozen reference</td><td>no</td><td>one: the DPO loss</td></tr>
</table>
<p class="plain" style="font-size:20px">The authors state the limits: models up to 6B parameters were tested, and out-of-distribution generalisation needs "more comprehensive study".</p>
</div>

<p class="footnote">Table ours. RLHF models: Week 4 (§3.5 of InstructGPT). DPO: §4 (the reference is the SFT model when available; the dataset is fixed, so training is offline). Value model: PPO's critic. Limits: §7</p>


---


<p class="eyebrow"><span class="paper">Instruction tuning</span> · the three readings together</p>

## Where the Training Signal Comes From

<div class="rows">
<p class="lead">The three readings differ in who writes the training signal, and how much of it there is.</p>
<table class="rules" style="font-size:20px">
  <tr><td>reading</td><td>who writes the signal</td><td>how much</td><td>training</td></tr>
  <tr><td>InstructGPT</td><td>labelers write answers, then rank model outputs</td><td>about 13k prompts for SFT, 33k for ranking</td><td>SFT, a reward model, then PPO</td></tr>
  <tr><td>Self-Instruct</td><td>GPT-3 writes tasks and answers from 175 human seed tasks; rules filter them</td><td>52,445 instructions, 82,439 instances; 54% fully valid</td><td>SFT</td></tr>
  <tr><td>LIMA</td><td>forum answers picked by rule, plus examples written by the authors</td><td>1,000 examples</td><td>SFT</td></tr>
  </table>
<p class="plain" style="font-size:20px">Read together (ours): in LIMA's ablations quality and variety mattered more than amount, yet Self-Instruct's noisy 52K examples still helped GPT-3.</p>
</div>

<p class="footnote">Ouyang et al. 2022 §3.2; Wang et al. 2023 §3; Zhou et al. 2023 §2, §5. Table and reading ours. SFT: supervised fine-tuning. PPO: proximal policy optimization (Week 4)</p>


---


<!-- .slide: class="cover divider" data-visibility="hidden" -->

<p class="kicker">Reading 3 of 4</p>
<h1>Kimi Team 2026</h1>
<p class="subtitle">Attention Residuals</p>
<p class="question">Let each layer weight the outputs of the layers before it.</p>
<ol class="track" style="grid-template-columns: repeat(4, 1fr); gap: 12px"><li class="done">MatFormer 2024<span>nested feed-forward</span></li><li class="done">Raschka 2026<span>per-layer embeddings</span></li><li class="now">Kimi 2026<span>attention residuals</span></li><li>Qiu 2025<span>gated attention</span></li></ol>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §1 · Fig. 1</p>

## Introduction

<div class="rows">
<p class="lead">A residual stream adds every layer's output with weight 1. Attention Residuals (AttnRes) let each layer take a learned, softmax-weighted mix of earlier outputs instead.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-attnres-fig1.png" alt="Figure 1: (a) standard residuals, attention and MoE layers each adding into one running sum from the embedding; (b) Full Attention Residuals, every layer's input an attention-weighted mix of the embedding and all earlier outputs through an AttnRes operation with a query w; (c) Block Attention Residuals, layers grouped into blocks, each layer attending over earlier block summaries, the embedding and the current partial sum"></div>
</div>

<p class="footnote">Kimi Team 2026, "Attention Residuals", technical report, arXiv:2603.15031 · §1, Fig. 1: (a) standard residuals, (b) Full AttnRes, (c) Block AttnRes. MoE: mixture of experts, many FFNs (feed-forward networks) per layer with a router that picks a few per token</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §2.1 · Residual Learning</p>

## Residual Learning

<div class="rows">
<p class="lead">Unrolled, a residual stream hands layer $l$ the plain sum of the embedding and every earlier output.</p>
<div class="eq">$$h_l = h_{l-1} + f_{l-1}(h_{l-1}) = h_1 + \sum_{i=1}^{l-1} f_i(h_i)$$</div>
<dl class="where">
<dt>$h_l$</dt><dd>the hidden state entering layer $l$, $d$ numbers; $h_1$ is the token embedding</dd>
<dt>$f_i$</dt><dd>layer $i$: one attention or one MLP counts as a layer</dd>
</dl>
<div class="text">

- The identity path carries gradients to every layer unchanged.
- With PreNorm, each layer sees a normalised input, but the sum grows as $O(L)$ with depth.
- So each new output is a smaller share of the sum: the paper calls this dilution.

</div>
</div>

<p class="footnote">Kimi Team 2026 · §1, §2.1. PreNorm: normalise a layer's input, $h_{l} = h_{l-1} + f(\mathrm{Norm}(h_{l-1}))$. $L$: number of layers. MLP: the feed-forward block. Gradient of the loss $\mathcal{L}$: $\partial\mathcal{L}/\partial h_l$ keeps an identity term from $\prod_j (I + \partial f_j/\partial h_j)$</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §2.1 · Generalizing Residuals, Limitations</p>

## Limitations

<div class="rows">
<p class="lead">Fixed or gated, a residual update sees only $h_{l-1}$: one compressed state, not the earlier outputs themselves.</p>
<div class="eq">$$h_l = \alpha_l\, h_{l-1} + \beta_l\, f_{l-1}(h_{l-1}) \qquad \text{residual: } \alpha_l = \beta_l = 1; \quad \text{Highway: } \alpha_l = 1 - g_l,\ \beta_l = g_l$$</div>
<p class="plain">$\alpha_l$, $\beta_l$: weights on the old state and on the new output. $g_l \in [0,1]^d$: a learned gate per coordinate. Either way the paper lists three limitations:</p>
<div class="text">

- **No selective access**: attention and MLP layers receive the same mixed state.
- **Irreversible loss**: what the sum blurs cannot be pulled back out by a deeper layer.
- **Output growth**: later layers learn ever larger outputs to stay influential, which can destabilise training.

</div>
</div>

<p class="footnote">Kimi Team 2026 · §1, §2.1. Highway networks: Srivastava et al. 2015. §1 also cites work finding that many layers can be pruned with little loss, as a sign of buried early-layer information</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §3 · A Unified View of Time and Depth</p>

## Attention Residuals

<div class="cols wide-fig">
<div class="text">

<p class="lead">Attention replaced the single state of an RNN over time; AttnRes does the same over depth.</p>

<div class="eq">$$\begin{gathered} h_l = \alpha_{0\to l}\, h_1 + \sum_{i=1}^{l-1} \alpha_{i\to l}\, f_i(h_i) \\ \sum_{i=0}^{l-1} \alpha_{i\to l} = 1 \end{gathered}$$</div>

<p class="plain">$\alpha_{i\to l}$: the weight layer $l$ gives source $i$ (source 0: the embedding). Depth is small, $L$ under 1000, so this $O(L^2)$ attention is cheap.</p>

</div>
<div class="fig"><img src="img/week-12-attnres-timedepth.png" alt="Our grid of 4 tokens by 8 depths, two panels. Left, attention over time: at depth 6, token 4 reads tokens 1 to 4. Right, AttnRes over depth: the input to layer 6 for token 4 reads that token's own sources v0 to v5, from the embedding at row 0 up to layer 5"></div>
</div>

<p class="footnote">Kimi Team 2026 · §3, Eq. 1. Picture ours: row 0 is the embedding, row $l$ the output of layer $l$; black marks the input to layer 6 for token 4. RNN: recurrent neural network</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §3.1 · Eqs. 2-4</p>

## Full Attention Residuals

<div class="cols">
<div class="text">

<p class="lead">One learned query per layer scores every earlier output; a softmax turns the scores into weights.</p>

<div class="eq">$$\alpha_{i\to l} = \frac{\exp\big(w_l^\top \mathrm{RMSNorm}(v_i)\big)}{\sum_{j=0}^{l-1}\exp\big(w_l^\top \mathrm{RMSNorm}(v_j)\big)}, \qquad h_l = \sum_{i=0}^{l-1}\alpha_{i\to l}\, v_i$$</div>

<dl class="where">
<dt>$v_i$</dt><dd>source $i$: $v_0 = h_1$, the embedding; $v_i = f_i(h_i)$ after that</dd>
<dt>$w_l$</dt><dd>the pseudo-query: one learned vector of $d$ numbers per layer; "pseudo" because it is not computed from the input, so every query is known before the forward pass</dd>
<dt>RMSNorm</dt><dd>rescales each source to unit root-mean-square, so large outputs do not dominate</dd>
</dl>

- $w_l$ starts at zero, so every score is $\exp(0) = 1$ and layer $l$ starts with a plain average, weight $1/l$ each.
- Cost per token: $O(L^2 d)$ arithmetic and $O(Ld)$ memory for the stored outputs.

</div>
<div class="fig"><img src="img/week-12-attnres-fig1b.png" alt="Figure 1b, Full Attention Residuals: before every attention and MoE layer, an AttnRes operation takes the query w and keys and values from all earlier outputs" style="max-height:440px"></div>
</div>

<p class="footnote">Kimi Team 2026 · §3.1, Eqs. 2-4; zero initialisation from §5. Keys and values are the same vectors, $k_i = v_i$. In plain training the outputs are kept for backpropagation anyway, so memory adds nothing. New parameters: one $w_l$ and one RMSNorm per layer, a negligible share (§5)</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §3.2 · Fig. 1c</p>

## Block Attention Residuals

<div class="cols">
<div class="text">

<p class="lead">Block AttnRes attends over $N$ block sums instead of every earlier output.</p>

<div class="eq">$$\begin{gathered} b_n = \sum_{j \in \mathcal{B}_n} f_j(h_j) \\ \text{sources for layer } i \text{ of block } n: \; b_0, \dots, b_{n-1}, \text{ and } b_n^{\,i-1} \text{ if } i \ge 2 \end{gathered}$$</div>

<dl class="where">
<dt>$\mathcal{B}_n$</dt><dd>the $S = L/N$ layers of block $n$, $L$ layers in all; inside it, a plain residual sum</dd>
<dt>$b_0$</dt><dd>the embedding $h_1$</dd>
<dt>$b_n^{\,i-1}$</dt><dd>the sum of the first $i - 1$ outputs of block $n$</dd>
</dl>

- $N = L$ is Full AttnRes; $N = 1$ is a standard residual with the embedding kept apart.
- About 8 blocks recover most of the gain. The 48B model: 54 layers, 6 per block, so 9 blocks plus the embedding.

</div>
<div class="fig"><img src="img/week-12-attnres-fig1c.png" alt="Figure 1c, Block Attention Residuals: inside a block the layers add into a partial sum; each layer attends over the earlier block summaries, the embedding and the partial sum" style="max-height:500px"></div>
</div>

<p class="footnote">Kimi Team 2026 · §3.2. Why: at scale, with activation recomputation and pipeline parallelism, every layer output must be kept and passed between pipeline stages (§1, §3.1); blocks cut memory and communication from $O(Ld)$ to $O(Nd)$. The final output layer reads all $N$ block sums</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §3.1-3.2 · a toy example (ours)</p>

## Block Attention Residuals

<div class="rows">
<p class="lead">In an 8-layer toy, layer 6 weighs 6 sources under Full AttnRes and 4 under Block AttnRes with $S = 2$.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-attnres-sources.png" alt="Our toy drawing for layer 6 of an 8-layer model. Full: six sources, v0 equal to h1, then v1 to v5, stacked to shape 6 by 1 by 4 by 16, scored by w6 transpose RMSNorm to 6 by 1 by 4, softmax over the 6 and weighted sum to h6 of shape 1 by 4 by 16. Block with S equal 2: four sources, b0 equal to h1, b1 equal to v1 plus v2, b2 equal to v3 plus v4, and the partial sum b3 superscript 1 equal to v5; stacked to 4 by 1 by 4 by 16, scores 4 by 1 by 4, the same output shape"></div>
<div class="text">

- Blocks of 2: layers 1-2 make $b_1$, layers 3-4 make $b_2$. Layer 6 is the second layer of block 3, so it also reads the partial sum $b_3^{\,1} = v_5$.
- One query $w_6$ serves all 4 tokens; the weights still differ by token, because each token's sources differ.

</div>
</div>

<p class="footnote">Picture and sizes ours: $L = 8$ layers, $S = 2$, batch 1, $T = 4$ tokens, $d = 16$. Shapes are [sources, batch, tokens, features], the order of <code>V</code> in Fig. 2. Each score: $w_6^\top \mathrm{RMSNorm}(\cdot)$ for one source and one token</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §3.2 · Fig. 2</p>

## Block Attention Residuals

<div class="cols" style="grid-template-columns: 7fr 3fr">
<div class="text">
<pre class="code" style="font-size:14px; line-height:1.36; margin:0; text-align:left; white-space:pre; overflow:hidden"><code class="language-python" data-noescape style="font-size:inherit; line-height:inherit; max-height:none; padding:10px 14px">def block_attn_res(blocks, partial_block, proj, norm):
    V = torch.stack(blocks + [partial_block])  # [N+1, B, T, D]
    K = norm(V)
    logits = torch.einsum('d, n b t d -> n b t', proj.weight.squeeze(), K)
    h = torch.einsum('n b t, n b t d -> b t d', logits.softmax(0), V)
    return h
# one layer: attention, then MLP
def forward(self, blocks, hidden_states):
    partial_block = hidden_states
    h = block_attn_res(blocks, partial_block,
                       self.attn_res_proj, self.attn_res_norm)
    if self.layer_number % (self.block_size // 2) == 0:   # block boundary
        blocks.append(partial_block)
        partial_block = None
    attn_out = self.attn(self.attn_norm(h))
    partial_block = (attn_out if partial_block is None
                     else partial_block + attn_out)
    h = block_attn_res(blocks, partial_block,
                       self.mlp_res_proj, self.mlp_res_norm)
    mlp_out = self.mlp(self.mlp_norm(h))
    partial_block = partial_block + mlp_out
    return blocks, partial_block</code></pre>
</div>
<div class="text">

<p class="lead"><code>block_attn_res</code> runs before every attention and every MLP.</p>

- `blocks` starts as $[b_0]$: "blocks already include token embedding" (a comment in Fig. 2).
- `proj.weight` is $w_l$; `norm` is the RMSNorm on keys.
- The softmax runs over sources, for each token.
- At a block boundary the partial sum joins `blocks`.

</div>
</div>

<p class="footnote">Kimi Team 2026 · §3.2, Fig. 2, PyTorch-style pseudocode; docstring, type hints and most comments dropped. Shapes: $B$ batch, $T$ tokens, $D$ hidden size, $N$ finished blocks. <code>block_size</code> counts attention and MLP layers, two per Transformer block</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §4.1 Training · Fig. 3</p>

## Infrastructure Design

<div class="rows">
<p class="lead">Under pipeline parallelism each stage needs every earlier block sum. Caching sends only the new ones.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-attnres-fig3.png" alt="Figure 3: four ranks and two virtual stages; in virtual stage 0 the ranks pass growing lists of block representations, b0, then b0 and b1; in virtual stage 1 each transition sends only the increment, plus b1 and b2, because earlier blocks stay cached on the rank"></div>
<div class="points">
<div class="text">

- Sending the whole history at every hand-off costs $\frac{C(C-1)}{2} N_p d$ per token.
- Caching cuts the peak per hand-off from $O(C)$ to $O(P)$, a $V\times$ saving.

</div>
<div class="text">

- In the figure ($P = 4$, $V = 2$), caching removes 6 repeated block transfers.
- Measured training overhead: under 4% with pipeline parallelism, negligible without.

</div>
</div>
</div>

<p class="footnote">Kimi Team 2026 · §4.1, Eqs. 7-8, Fig. 3. $P$: physical pipeline stages (ranks); $V$: virtual stages per rank; $C = PV$ chunks; $N_p$: blocks a stage makes; $d$: hidden size. Pipeline parallelism: layers split across devices, activations passed along</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §4.2 Inference · Algorithm 1, Table 1</p>

## Infrastructure Design

<div class="cols wide-fig">
<div class="text">

<p class="lead">At inference the queries are fixed vectors, so a whole block's queries go out in one batch.</p>

- **Phase 1**: all $S$ queries of a block attend to the stored block sums at once: one read instead of $S$.
- **Phase 2**: each layer attends to its own block's partial sum, then merges with phase 1 by online softmax.
- Latency overhead: under 2% "on typical inference workloads".
- Prefill at 128K tokens: block sums take 15 GB; sharded over tensor-parallel devices, about 1.9 GB each.

</div>
<div class="fig"><img src="img/week-12-attnres-io.png" alt="Our bar chart of Table 1, memory reads plus writes per token per layer in units of d: standard residual 3d, Block AttnRes 5.5d, Full AttnRes 24d, mHC with 4 streams 34d"></div>
</div>

<p class="footnote">Kimi Team 2026 · §4.2, Alg. 1, Table 1 at $L=128$, $N=8$, $S=16$, $m=4$; chart ours. mHC: manifold-constrained hyper-connections, $m$ parallel residual streams. Online softmax: merging two softmax parts from their max and sum. Prefill: processing the prompt</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §5.1 · Table 2, Fig. 4</p>

## Scaling Laws

<div class="cols wide-fig">
<div class="text">

<p class="lead">At five sizes both variants beat the baseline; on the fits, Block AttnRes equals a baseline with 1.25× the compute.</p>

- Kimi Linear MoE models, 194M to 528M active; only the residuals change.
- Hyperparameters tuned for the baseline: conservative, the authors say.
- Fits $\mathcal{L} = A \times C^{-\alpha}$: similar slopes; AttnRes sits lower.
- At 5.6 PFLOP/s-days: Block 1.692, baseline 1.714; Full and Block end 0.001 apart.

</div>
<div class="fig"><img src="img/week-12-attnres-fig4.png" alt="Figure 4: validation loss against compute in PFLOP/s-days, log scale; three parallel dashed fits, baseline 1.891 C to the minus 0.057 on top, Full AttnRes 1.865 C to the minus 0.057 and Block AttnRes 1.870 C to the minus 0.058 below it; an arrow marks the 1.25 times compute gap"></div>
</div>

<p class="footnote">Kimi Team 2026 · §5, §5.1, Table 2, Fig. 4. $C$: training compute in PFLOP/s-days, $10^{15}$ operations per second for a day; loss: validation loss; $A$, $\alpha$: fitted constants, this $\alpha$ is not an attention weight. 1.25×: read at 5.6 PFLOP/s-days. Kimi Linear: Kimi Delta Attention and multi-head latent attention layers, 3:1, each followed by an MoE layer. Active parameters exclude embeddings</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §5.2 · Fig. 5</p>

## Main Results

<div class="rows">
<p class="lead">On a 48B model trained on 1.4T tokens, Block AttnRes keeps output growth bounded and gradients more uniform across depth.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-attnres-fig5.png" alt="Figure 5: (a) validation loss over training, AttnRes slightly below the baseline throughout, the gap widening at the end; (b) output magnitude per Transformer block at the end of training: the baseline rises from near 0 to about 12 at the last block, AttnRes stays below 2 in a sawtooth that resets every 3 blocks; (c) gradient magnitude per block: the baseline starts near 2.4 at block 0 and decays, AttnRes starts lower and stays between about 0.1 and 0.4 after the first block"></div>
<div class="points">
<div class="text">

- 48B total, 3B active; 27 Transformer blocks, Block AttnRes with 9 blocks.
- (a) Loss is lower throughout; the gap widens as the learning rate decays.

</div>
<div class="text">

- (b) Baseline outputs grow with depth; AttnRes outputs rise and reset at each AttnRes block (3 Transformer blocks).
- (c) Baseline gradients pile up in the earliest blocks; AttnRes gradients are more uniform.

</div>
</div>
</div>

<p class="footnote">Kimi Team 2026 · §5.2, Fig. 5. Training: 1T tokens with a warmup-stable-decay schedule, then about 400B mid-training tokens. No seeds or error bars reported (ours). Magnitudes per Transformer block (attention plus MoE) at the end of training</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §5.2 · Table 3</p>

## Main Results

<div class="cols wide-fig">
<div class="text">

<p class="lead">After the same recipe, Block AttnRes matches or beats the baseline on all 15 benchmarks.</p>

- Largest gains on multi-step reasoning and code: GPQA-Diamond +7.5, Math +3.6, HumanEval +3.1.
- Our reading: knowledge tests gain less (MMLU +1.1), though not all of them (C-Eval +2.9).
- The authors read this as depth-wise retrieval helping compositional tasks.

</div>
<div class="fig"><img src="img/week-12-attnres-bench.png" alt="Our bar chart of Table 3, Block AttnRes minus baseline in points, sorted: GPQA-Diamond 7.5, Math 3.6, HumanEval 3.1, C-Eval 2.9, MBPP 1.9, TriviaQA 1.9, BBH 1.7, MGSM 1.2, ARC-Challenge 1.1, MMLU 1.1, CMMLU 0.9, GSM8K 0.7, CMath 0.4, HellaSwag 0.2, MMLU-Pro 0"></div>
</div>

<p class="footnote">Kimi Team 2026 · §5.2, Table 3; chart ours. GPQA-Diamond: hard science questions; Math: competition maths (Minerva); HumanEval, MBPP: Python coding; MMLU: 57-subject exam; TriviaQA: trivia; C-Eval, CMMLU: Chinese exams. No error bars reported (ours)</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §5.3 · Table 4</p>

## Ablation Study

<div class="cols wide-fig">
<div class="text">

<p class="lead">The paper reads Table 4 as: input-dependent weights matter. DenseFormer's fixed weights gain nothing; fixed weights inside AttnRes lose 0.012.</p>

- DenseFormer mixes all earlier outputs with fixed weights: 1.767 against 1.766.
- Full AttnRes 1.737; with fixed mixing weights 1.749; sigmoid for softmax 1.741; no RMSNorm on keys 1.743.
- A query computed from $h$ is best (1.731), but costs a $d \times d$ matrix per layer and slows decoding.

</div>
<div class="fig"><img src="img/week-12-attnres-ablation.png" alt="Our bar chart of Table 4, validation loss: baseline 1.766, DenseFormer 1.767, mHC 1.747, Full AttnRes 1.737, with input-dependent query 1.731, input-independent mixing 1.749, sigmoid 1.741, no RMSNorm 1.743; sliding window of 8 layers 1.764; Block AttnRes S=4 1.746, per-head 1.752, no RMSNorm 1.750"></div>
</div>

<p class="footnote">Kimi Team 2026 · §5.3, Table 4: the 436M model of Table 2, same budget for every variant; chart ours. The paper calls it the "16-layer" model; by its own count (attention and MLP separate) it has 32 layers</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §5.3 · Fig. 6</p>

## Ablation Study

<div class="cols wide-fig">
<div class="text">

<p class="lead">The paper reads Fig. 6 as: reaching far back matters more than seeing many nearby layers.</p>

- A sliding window over the last 8 outputs plus the embedding: 1.764, barely below baseline.
- Blocks of 2 to 8 layers all land near 1.746; blocks of 16 and 32 drift toward baseline.
- The authors fix about 8 blocks for infrastructure reasons.

</div>
<div class="fig"><img src="img/week-12-attnres-fig6.png" alt="Figure 6: validation loss against block size S from 32 down to 2: 1.757, 1.753, 1.748, 1.746, 1.746; dashed lines mark the baseline at 1.766 and Full AttnRes (S=1) at 1.737"></div>
</div>

<p class="footnote">Kimi Team 2026 · §5.3, Fig. 6, same 436M model. Block size $S$: layers per block; $S = 1$ is Full AttnRes (1.737)</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §5.4.1 · Fig. 7</p>

## Optimal Architecture

<div class="rows">
<p class="lead">At fixed compute and parameters, AttnRes is lower in all 25 shapes, and its best shape is deeper and narrower.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-attnres-fig7.png" alt="Figure 7: two 5 by 5 heatmaps of validation loss over d_model per block (15 to 75) and heads per block (0.3 to 0.7); (a) baseline, best 1.847 at 60 and 0.3, marked with a star; (b) Attention Residuals, every cell lower, best 1.802 at 45 and 0.3"></div>
<p class="plain">Lower by 0.019 to 0.063 in every cell. Best width per block: 60 for the baseline (1.847), 45 for AttnRes (1.802). The paper reads this as AttnRes using extra depth, and adds that deeper models are slower at inference: a diagnostic, not a recommendation.</p>
</div>

<p class="footnote">Kimi Team 2026 · §5.4.1, Fig. 7. Budget: about $6.5\times10^{19}$ FLOPs and $2.3\times10^{8}$ active parameters. $L_b$: Transformer blocks; $d_{\rm model}/L_b$: width per block; $H/L_b$: attention heads per block</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §5.4.2 · Fig. 8</p>

## Analyzing Learned AttnRes Patterns

<div class="cols wide-fig">
<div class="text">

<p class="lead">Each row is one layer's weights over the earlier sources (columns): mostly the previous output, with learned skips further back.</p>

- **Locality**: the strongest weight sits on the diagonal, the previous source.
- **Embedding**: source 0 keeps weight throughout, more before attention layers.
- **Specialisation**: inputs to MLPs look back less far than inputs to attention.
- **Blocks** keep the same three patterns, more sharply.

</div>
<div class="fig"><img src="img/week-12-attnres-fig8.png" alt="Figure 8: four heatmaps of learned weights, rows layers 1 to 16, columns sources; top Full AttnRes before attention and before MLP, with a bright diagonal, a persistent first column for the embedding, and a few off-diagonal spots; bottom Block AttnRes over blocks 0 to 8 with the same diagonal and embedding column"></div>
</div>

<p class="footnote">Kimi Team 2026 · §5.4.2, Fig. 8, the 436M model, averaged over tokens; darker is more weight. Pre-Attn, Pre-MLP: the input to an attention or an MLP layer</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · §6.2 · Fig. 9</p>

## Residual Connections as Structured Matrices

<div class="rows">
<p class="lead">The paper writes each residual variant as a depth mixing matrix $\mathbf{M}$: earlier ones are linear attention over depth, AttnRes is softmax attention.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-attnres-fig9.png" alt="Figure 9: depth mixing matrices for four layers: Highway with carry products of gates; (m)HC with products of beta, transition matrices A and alpha; Full AttnRes with a separate phi score for every query and source; Block AttnRes where sources in a finished block share one score"></div>
<p class="plain">$h_l = \sum_i \mathbf{M}_{i\to l}\, v_i$: row $l$ holds the weight layer $l$ gives each earlier output $v_i$. Standard residual: all ones below the diagonal. Highway: rank 1, input-dependent. (m)HC: rank $m$, its number of streams. Full AttnRes: dense, rank $L$. Block AttnRes: between $N$ and $N + S$.</p>
</div>

<p class="footnote">Kimi Team 2026 · §6.2, Fig. 9 ($L = 4$; Block with $S = 2$). (m)HC: (manifold-constrained) hyper-connections. Rank: semiseparable rank, the largest rank of any block below the diagonal. $\phi(w, k) = \exp(w^\top\mathrm{RMSNorm}(k))$, the unnormalised score</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Kimi Team 2026</span> · Conclusion</p>

## Conclusion

<div class="rows">
<div class="points">
<div class="text">

<p class="plain"><b>The authors</b></p>

- Softmax attention over depth replaces the fixed residual sum.
- Gains hold across the scaling sizes and on a 48B model.
- About 8 blocks keep most of the gain; finer blocks may pay off on future hardware.

</div>
<div class="text">

<p class="plain"><b>Our review</b></p>

- No seeds or error bars at 48B; the smallest gains (HellaSwag +0.2, CMath +0.4, GSM8K +0.7) may be noise.
- The scaling study stops at 528M active parameters.
- "Under 2%" latency names no workload; the best variant (input-dependent query) is left out for speed.

</div>
</div>
<p class="lead" style="margin-top:14px">The open test: Full and Block AttnRes at several block sizes on the same hardware, measuring loss, peak memory and decode latency, over several seeds.</p>
</div>

<p class="footnote">Kimi Team 2026 · Conclusion; §4.2, §5.1-5.3. Review and test ours. The scaling runs share hyperparameters tuned for the baseline, which the authors argue favours it</p>


---


<!-- .slide: class="cover divider" data-visibility="hidden" -->

<p class="kicker">Reading 4 of 4</p>
<h1>Qiu et al. 2025</h1>
<p class="subtitle">Gated Attention for Large Language Models: Non-linearity, Sparsity, and Attention-Sink-Free</p>
<p class="question">A sigmoid gate after attention, head by head.</p>
<ol class="track" style="grid-template-columns: repeat(4, 1fr); gap: 12px"><li class="done">MatFormer 2024<span>nested feed-forward</span></li><li class="done">Raschka 2026<span>per-layer embeddings</span></li><li class="done">Kimi 2026<span>attention residuals</span></li><li class="now">Qiu 2025<span>gated attention</span></li></ol>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §1 · Fig. 1</p>

## Introduction

<div class="rows">
<p class="lead">Qiu et al. place a sigmoid gate at five points in softmax attention. Right after the attention output ($G_1$), it lowers perplexity, raises MMLU and nearly removes the loss spikes.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-gated-fig1.png" alt="Figure 1: left, an attention layer with five gate positions, G4, G3, G2 after the query, key and value layers, G1 after scaled dot-product attention and concat, labelled most effective, G5 after the dense output layer; middle, bars of change in average perplexity and MMLU per position, SDPA -0.265 and +2.03, value -0.206 and +0.38, key, query -0.045, dense +0.62 MMLU; right, training loss over 360k steps, the baseline with many spikes and the SDPA output gate smooth and lower"></div>
</div>

<p class="footnote">Qiu et al. 2025, "Gated Attention for Large Language Models: Non-linearity, Sparsity, and Attention-Sink-Free", arXiv:2505.06708, Qwen Team · §1, Fig. 1: left, the five positions; middle, change in perplexity and MMLU per position (15B MoE); right, training loss of a 1.7B dense model over 3.5T tokens. Perplexity (PPL): exp of the mean next-token loss, lower is better. MMLU: 57-subject multiple-choice exam</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §2.1 · Eqs. 1-4, Fig. 1</p>

## Multi-Head Attention

<div class="cols wide-text">
<div class="text">
<p class="lead">Attention runs in four steps; the paper names five gate positions along them.</p>
<div class="eq">$$Q = XW_Q,\quad K = XW_K,\quad V = XW_V$$</div>
<div class="eq">$$\text{head}_k = \mathrm{softmax}\!\Big(\frac{Q_kK_k^\top}{\sqrt{d_k}}\Big)V_k$$</div>
<div class="eq">$$O = \mathrm{Concat}(\text{head}_1, \dots, \text{head}_h)\,W_o$$</div>
<dl class="where">
<dt>$X$</dt><dd>$n$ tokens by $d_{\rm model}$ numbers, the layer's input after its normalisation</dd>
<dt>$d_k$, $h$</dt><dd>the size of one head, and the number of heads; $Q_k$, $K_k$, $V_k$: head $k$'s columns</dd>
<dt>$W_o$</dt><dd>the output (dense) layer, $hd_k \times d_{\rm model}$</dd>
<dt>$G_1$ to $G_5$</dt><dd>$G_4$, $G_3$, $G_2$ after $Q$, $K$, $V$; $G_1$ after each head's weighted sum; $G_5$ after $W_o$</dd>
</dl>
</div>
<div class="fig"><img src="img/week-12-gated-fig1-left.png" alt="Figure 1 left: query, key and value layers each followed by a gate (G4, G3, G2), scaled dot-product attention over several heads, concat, then G1 marked most effective, the dense layer W_o, then G5"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §2.1, Eqs. 1-4, Fig. 1 left. SDPA (scaled dot-product attention): the softmax-weighted sum of values inside one head. Each softmax row is non-negative and sums to 1</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §2.2 · Eq. 5</p>

## The Gate

<div class="rows">
<p class="lead">A gate multiplies a tensor $Y$ by scores between 0 and 1, computed from the layer's input.</p>
<div class="eq">$$Y' = Y \odot \sigma(XW_\theta), \qquad \sigma(x) = \frac{1}{1 + e^{-x}}$$</div>
<dl class="where">
<dt>$Y$, $\odot$</dt><dd>the tensor to gate, at $G_1$ every head's output before $W_o$; elementwise product</dd>
<dt>$X$, $W_\theta$</dt><dd>the input after normalisation, the same one that makes $Q$, $K$, $V$; learned weights, $d_{\rm model} \times hd_k$ at $G_1$</dd>
</dl>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-gated-gate.png" alt="Our toy for one token: the attention output Y, eight numbers split into two heads of four; the gate scores 0.90, 0.05, 0.60, 0.02 for head 1 and 0.03, 0.01, 0.04, 0.02 for head 2; their product keeps two dimensions of head 1 and almost nothing of head 2; then concat and W_o give the output O"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §2.2, Eq. 5. Picture ours, numbers illustrative: 4 tokens, 2 heads of $d_k = 4$, $d_{\rm model} = 8$, one token shown. For all 4 tokens, $XW_\theta$ is [1, 4, 8], viewed as [1, 4, 2, 4] to match $Y$. The paper's default: per head, multiplied, sigmoid; its best variant gives one score per head and dimension (Table 1 row 5)</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §2.2 · five design choices</p>

## Five Design Choices

<div class="rows">
<p class="lead">Besides the position, the paper varies how many scores there are, whether heads share them, how they apply, and the activation.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-gated-granularity.png" alt="Our toy gate scores for one token, two heads of four dimensions: elementwise, eight different scores, W_theta 8 by 8, Table 1 adds 201M parameters; headwise, one score per head repeated across its four dimensions, W_theta 8 by 2, adds 1.6M; head-shared, the elementwise scores averaged over heads so both heads get 0.47, 0.38, 0.32, 0.02, W_theta 8 by 8, adds 201M"></div>
<p class="plain">Also varied: the position, $G_1$ to $G_5$; multiplied, $Y \odot \sigma(XW_\theta)$, or added, $Y + \mathrm{SiLU}(XW_\theta)$; and sigmoid or SiLU, where $\mathrm{SiLU}(x) = x\,\sigma(x)$ is not bounded.</p>
</div>

<p class="footnote">Qiu et al. 2025 · §2.2, §3.2.1. Picture ours, one token of the toy, scores illustrative. Parameter counts from Table 1, a 15B MoE with 32 query heads of 128 dimensions. Head-shared: §2.2 says $W_\theta$ is shared across heads, but §3.2.1 and Table 1 (+201M) average the elementwise scores over the query heads; we draw the latter</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · not in the paper · Qwen3-Next code</p>

## The Gate in Code

<div class="cols" style="grid-template-columns: 7fr 3fr">
<div class="text">
<pre class="code" style="font-size:14px; line-height:1.36; margin:0; text-align:left; white-space:pre; overflow:hidden"><code class="language-python" data-noescape style="font-size:inherit; line-height:inherit; max-height:none; padding:10px 14px"># x: the layer input after its RMSNorm, [B, T, d_model]
q, gate = torch.chunk(
    self.q_proj(x).view(B, T, -1, self.head_dim * 2), 2, dim=-1)
gate = gate.reshape(B, T, -1)        # [B, T, heads * head_dim]
q = self.q_norm(q).transpose(1, 2)
k = self.k_norm(self.k_proj(x).view(B, T, -1, self.head_dim)).transpose(1, 2)
v = self.v_proj(x).view(B, T, -1, self.head_dim).transpose(1, 2)
q, k = apply_rotary_pos_emb(q, k, cos, sin)
out, _ = attention(self, q, k, v, attention_mask,
                   scaling=self.head_dim ** -0.5)
out = out.reshape(B, T, -1)          # concat the heads
out = out * torch.sigmoid(gate)      # G1: per head and dimension
return self.o_proj(out)</code></pre>
</div>
<div class="text">

<p class="lead">The query projection is twice as wide: half becomes the query, half the gate.</p>

- `gate` has one score per head and dimension: $G_1$, elementwise.
- 16 query heads of 256: `q_proj` gives 8,192 outputs, not 4,096.
- One multiply before `o_proj`.

</div>
</div>

<p class="footnote">Not from the paper: Hugging Face transformers 5.16.1, <code>Qwen3NextAttention.forward</code>, with names and shapes simplified and the cache and dropout dropped. Sizes are the config defaults (Qwen3-Next-80B-A3B), which use this softmax attention in every fourth layer and linear attention in the others. B: batch, T: tokens</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §3.1 · Experimental Setups</p>

## Experimental Setup

<div class="rows">
<p class="lead">Two model families, and baselines that get comparable extra parameters in other ways.</p>
<div class="points">
<div class="text">

<p class="plain"><b>Models</b></p>

- MoE: 15B parameters, 2.54B used per token; 128 experts, 8 chosen per token.
- Dense: 1.7B parameters, 28 or 48 layers.
- Up to 3.5T tokens, sequences of 4,096 tokens.
- The gate adds under 2% wall-clock time; no workload is named.

</div>
<div class="text">

<p class="plain"><b>Fair comparison</b></p>

- In the MoE, the $G_1$ gate adds 201M parameters.
- So the baseline also grows instead: 4 more key-value heads (+50M), 16 more query heads (+201M), or 4 more experts (+400M).
- Dense models narrow the FFN so the gated and plain models have equal parameter counts.

</div>
</div>
</div>

<p class="footnote">Qiu et al. 2025 · §3.1, §3.2. MoE: mixture of experts, many FFNs per layer with a router picking a few per token. Baseline attention: 32 query heads sharing 4 key-value heads (GQA), 128 dimensions each. Tests: HellaSwag, sentence completion; MMLU; GSM8k, grade-school maths; HumanEval, Python coding; C-Eval and CMMLU, Chinese exams. PPL averaged over held-out English, Chinese, code, maths, law and literature</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §3.2.1 · Table 1, rows 1-9</p>

## Gate Positions

<div class="cols wide-fig">
<div class="text">

<p class="lead">On perplexity, only gates on the attention output ($G_1$) or on the values ($G_2$) beat the parameter-matched baselines.</p>

- $G_1$: PPL 6.026 ▸ 5.761, MMLU 58.79 ▸ 60.82.
- $G_2$: PPL 5.820 with only 25M parameters, but MMLU +0.38.
- Gates on keys, queries or the final output: PPL within 0.05 of the baseline.
- Extra heads or experts: 5.95 to 5.98.

</div>
<div class="fig"><img src="img/week-12-gated-positions.png" alt="Our bar chart of Table 1 rows 1 to 9, average PPL and MMLU: baseline 6.026 and 58.79; 4 more KV heads 5.979 and 59.78; 16 more query heads 5.953 and 58.45; 4 more experts 5.964 and 58.84; G1 attention output 5.761 and 60.82; G2 value 5.820 and 59.17; G3 key 6.016 and 59.18; G4 query 5.981 and 58.74; G5 dense output 6.017 and 59.41"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §3.2.1, Table 1: 15B MoE, 400B tokens, learning rate up to 2e-3, batch 1024; chart ours. Grey: the baseline and the parameter-matched baselines; dashed line: baseline. One run per row, no seeds or error bars reported (ours)</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §3.2.1 · Table 1, rows 5-6, 10-15</p>

## Granularity and Form

<div class="cols wide-fig">
<div class="text">

<p class="lead">The paper reads Table 1 as: each head needs its own scores; granularity and activation matter less.</p>

- One score per head adds 1.6M parameters and keeps most of the gain: 5.792 against 5.761.
- Shared across heads: 5.801, MMLU 60.06 against 60.82.
- Added (5.821) or SiLU (5.822) gates trail the multiplied sigmoid.

</div>
<div class="fig"><img src="img/week-12-gated-variants.png" alt="Our bar chart of Table 1 variants, average PPL and MMLU: G1 elementwise 5.761 and 60.82; G1 headwise 5.792 and 60.05; G1 head-shared 5.801 and 60.06; G1 additive SiLU 5.821 and 60.06; G1 elementwise SiLU 5.822 and 60.49; G2 value 5.820 and 59.17; G2 headwise 5.808 and 59.32; G2 head-shared 5.867 and 59.02; baseline 6.026 and 58.79 dashed"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §3.2.1, Table 1; chart ours. Dark: $G_1$; grey: $G_2$; dashed: baseline. Added: $Y + \mathrm{SiLU}(XW_\theta)$. Gaps of a few hundredths of PPL come from single runs (ours)</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §3.2.2 · Fig. 1, Table 2, rows 1-4</p>

## Training Stability

<div class="cols wide-text">
<div class="text">

<p class="lead">In a 1.7B dense model over 3.5T tokens, the gated run has almost no loss spikes and ends lower.</p>

- Both runs share hyperparameters tuned for the baseline.
- 3.5T tokens: PPL 6.180 ▸ 6.130; HumanEval 34.15 ▸ 37.80; MMLU 59.10 ▸ 59.61.
- 400B tokens: PPL 7.499 ▸ 7.404.

</div>
<div class="fig"><img src="img/week-12-gated-fig1-right.png" alt="Figure 1 right: training loss from 2.30 down to about 1.97 over 360k steps; the grey baseline has dozens of tall spikes, the blue SDPA output gate run is smooth and slightly lower"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §3.2.2, Fig. 1 right: loss smoothed with coefficient 0.9; grey baseline, blue $G_1$ gate. Table 2 rows 1-4: 28 layers, learning rate 4.5e-3, batch 2048 (3.5T) or 4e-3, 1024 (400B). Loss spike: a sudden jump in training loss that training then recovers from</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §3.2.2 · Table 2, rows 5-14</p>

## Learning Rate and Depth

<div class="cols wide-fig">
<div class="text">

<p class="lead">At 48 layers, a learning rate of 8e-3 breaks the baseline but not the gated model.</p>

- 400B tokens: the baseline falls to PPL 9.195; sandwich norm rescues it (7.407) but gains nothing.
- 1T tokens: the baseline diverges; the gated model reaches 7.078, its best.
- Our check: at 400B, the higher rate costs the gate PPL (7.288 ▸ 7.325) but lifts MMLU (52.44 ▸ 54.47).

</div>
<div class="fig"><img src="img/week-12-gated-lr.png" alt="Our bar chart of Table 2 rows 5 to 14, 48-layer 1.7B dense, PPL and MMLU: 400B tokens, baseline LR 4e-3 7.421 and 52.04, baseline 8e-3 9.195 and 44.28, baseline with sandwich norm 8e-3 7.407 and 52.07, gate elementwise 4e-3 7.288 and 52.44, gate headwise 4e-3 7.370 and 53.83, gate elementwise 8e-3 7.325 and 54.47; 1T tokens, baseline 5.3e-3 7.363 and 54.44, baseline 8e-3 diverged, gate 5.3e-3 7.101 and 55.70, gate 8e-3 7.078 and 56.47"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §3.2.2, Table 2: 1.7B dense, 48 layers; batch 1024 (400B tokens) or 4096 (1T); chart ours. LR: maximum learning rate. Sandwich norm: normalise each attention and FFN output before adding it to the residual stream</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.1 · Eqs. 6-8</p>

## A Low-Rank Map

<div class="rows">
<p class="lead">Per head, the value and output maps merge into one low-rank map.</p>
<div class="eq">$$o_i^k = \Big(\sum_{j \le i} S_{ij}^k\, X_j W_V^k\Big) W_O^k = \sum_{j \le i} S_{ij}^k\, X_j \underbrace{W_V^k W_O^k}_{\text{rank} \,\le\, d_k}$$</div>
<p class="plain">$o_i^k$: head $k$'s part of token $i$'s output. $X_j$: token $j$'s input. $S_{ij}^k$: head $k$'s weight from token $i$ to $j$. $W_O^k$: head $k$'s $d_k$ rows of $W_o$.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-gated-lowrank.png" alt="Our matrix drawing: without a gate, W_V (8 by 4) times W_O (4 by 8) equals one fixed 8 by 8 map M of rank at most 4 for every token; with the G1 gate, W_V times a diagonal of gate scores from X_i times W_O equals a map M_i of rank at most 4 that differs for each query token i"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §4.1, Eqs. 6-8. Picture ours, toy sizes $d_{\rm model} = 8$, $d_k = 4$; $g_i^k$: head $k$'s gate scores for token $i$. $G_5$ comes after $W_o$, so the paper says it has no effect (Table 1: PPL 6.017 against 6.026). With grouped-query attention, heads in a group share $W_V$, which the paper says lowers expressiveness further. Our note: the gated map still has rank at most $d_k$; the gate makes it change with the token, it does not raise the rank</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.1 · Table 3</p>

## Non-Linearity Tests

<div class="cols wide-fig">
<div class="text">

<p class="lead">The paper reads Table 3 as: a non-linear step between $W_V$ and $W_O$ helps. The sigmoid gate scores best.</p>

- RMSNorm on each head's output, almost no new parameters: 5.847.
- SiLU alone, no new parameters: 5.975, with most benchmark scores unchanged.
- Added gate: 5.821 with SiLU, 5.882 without.
- Our reading: the added gate without SiLU is linear, yet gains 0.14, so not all of the gain is non-linearity.

</div>
<div class="fig"><img src="img/week-12-gated-nonlin.png" alt="Our bar chart of Table 3, PPL and MMLU: baseline 6.026 and 58.79; G1 sigmoid gate 5.761 and 60.82; G2 sigmoid gate 5.820 and 59.17; G1 additive gate with SiLU 5.821 and 60.06; G1 RMSNorm per head 5.847 and 60.15; G1 SiLU with no parameters 5.975 and 59.55; G1 additive gate with no activation 5.882 and 59.20"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §4.1, Table 3: the MoE setting of Table 1; chart ours. RMSNorm per head: the paper's "GroupNorm" row, each head's output scaled to unit root-mean-square</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.2 · query dependence (iii)</p>

## Whose State Sets the Gate

<div class="rows">
<p class="lead">$G_1$ and $G_2$ both add a non-linear step, but a different token's hidden state computes the gate.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-gated-query.png" alt="Our drawing for query token 4 in one head: on the left, G2 multiplies each value v1 to v4 by a gate from its own token, g of X1 to g of X4, before the weighted sum gives o4; on the right, G1 takes the weighted sum of v1 to v4 first and then multiplies it by g of X4, the query token's gate"></div>
<p class="plain">$G_2$: the gate belongs to each source token, whoever is reading it. $G_1$: the reading token decides how much of what it gathered to keep. The paper suggests the gate "may filter out irrelevant contextual information for the query".</p>
</div>

<p class="footnote">Qiu et al. 2025 · §4.2 (iii), Eqs. 7-8. Picture ours: query token 4 reads tokens 1 to 4 in one head; $v_j = X_jW_V^k$; $g(X) = \sigma(XW_\theta)$; $S_{4j}$: attention weights; $W_O$ left out</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.2 · Fig. 3</p>

## Gate Scores Are Sparse

<div class="rows">
<p class="lead">Trained $G_1$ gate scores sit mostly near zero, with a mean of 0.116.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-gated-fig3.png" alt="Figure 3: three histograms of gate scores from 0 to 1; SDPA elementwise gate piled up near 0, mean 0.116; value elementwise gate, mean 0.221, with a longer tail; SDPA elementwise head-shared gate, flatter, mean 0.271"></div>
<div class="text">

- Gates on the values ($G_2$) are less sparse: mean 0.221. Shared across heads: 0.271.
- The paper's reading: heads need different sparsity, and the sparsest gate performs best.

</div>
</div>

<p class="footnote">Qiu et al. 2025 · §4.2 (i)-(ii), Fig. 3: gate scores of all layers on the test perplexity data; left $G_1$ elementwise, middle $G_2$ elementwise, right $G_1$ head-shared. Sparse here means most scores near 0, not exactly 0</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.2 · Table 4</p>

## Sparsity Tests

<div class="cols wide-fig">
<div class="text">

<p class="lead">Two controls test sparsity: a gate that ignores the input, and a gate that cannot close.</p>

- Input-independent: one learned score per head and dimension, the same for every token: mean 0.335, PPL 5.917.
- NS-sigmoid, $0.5 + 0.5\sigma(x)$: scores stay in $[0.5, 1]$: mean 0.653, PPL 5.900.
- Each keeps under half of the $G_1$ gain.
- Our note: a fixed score is a rescaling $W_o$ could absorb, so its gain comes from training, not non-linearity as the paper suggests.

</div>
<div class="fig"><img src="img/week-12-gated-sparsity.png" alt="Our bar chart of Table 4 rows 2 to 7, mean gate score and PPL: G1 elementwise 0.116 and 5.761; G1 headwise 0.172 and 5.792; G1 head-shared 0.271 and 5.801; G2 elementwise 0.221 and 5.820; G1 input-independent 0.335 and 5.917; G1 NS-sigmoid 0.653 and 5.900; baseline PPL 6.026 dashed"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §4.2 (iii)-(iv), Table 4; chart ours. Mean gate score over all layers on the test perplexity data. NS: non-sparse. Input-independent scores start at $\sigma(0) = 0.5$, from zero-initialised parameters. The $G_1$ gain: 6.026 ▸ 5.761</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.3 · Fig. 2</p>

## Attention Sink

<div class="cols wide-fig">
<div class="text">

<p class="lead">Without a gate, 46.7% of attention goes to the first token on average; with the $G_1$ gate, 4.8%.</p>

- Attention sink: a token, usually the first, that takes a large share of attention without being relevant.
- Layer 21: 83% on the first token without the gate, 4% with it.
- In the last layer, the gated model attends more to single tokens (the diagonal).

</div>
<div class="fig"><img src="img/week-12-gated-fig2.png" alt="Figure 2: top row baseline, bottom row with the output gate; left, attention on the first token per layer, baseline jumping from about 0.06 to above 0.5 after layer 5 with mean 0.467, gated flat near 0.05 with mean 0.048; middle and right, attention maps of layers 21 and 23 over 64 tokens, baseline with a bright first column (0.83 and 0.41), gated without it (0.04 and 0.01) and with a bright diagonal in layer 23"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §4.3, Fig. 2: left, attention on the first token per layer; middle and right, layers 21 and 23 averaged over heads, first 64 tokens. The caption does not name the model; the figure shows 24 layers, which match the MoE by our count of Table 1's gate parameters</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.3, App. A.2 · a toy example (ours)</p>

## Two Ways to Add Nothing

<div class="rows">
<p class="lead">A head that should add nothing can park its weight on a near-empty token, or spread it and close its gate.</p>
<div class="fig" style="flex:1; min-height:0"><img src="img/week-12-gated-sinktoy.png" alt="Our toy for query token 4 in one head, values 0, 1, 1, 1: without a gate the weights are 0.90, 0.04, 0.03, 0.03, so the output is 0.10; with a gate the weights are 0.10, 0.30, 0.30, 0.30, the mixed value 0.9 is multiplied by a gate of 0.1, giving 0.09"></div>
<p class="plain">Softmax weights are non-negative and sum to 1, so without a gate the output is a weighted average of values: small only if those values are small or cancel. App. A.2 fits this reading: the gate shrinks the attention output's mean size from 0.71 to 0.05, near the baseline's 0.04.</p>
</div>

<p class="footnote">Picture ours, numbers illustrative: one head, query token 4, values as single numbers. The reading is the paper's (§1: sinks as redundant attention forced by softmax normalisation; App. A.2 and its Fig. 4: the gate "might serve a similar function as attention sink"), building on Xiao et al. 2023 and Gu et al. 2024</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.3 · Table 4, App. A.3, A.5</p>

## Massive Activations

<div class="cols wide-fig">
<div class="text">

<p class="lead">Only head-specific gates on the attention output remove both the sink and the massive activations.</p>

- Largest hidden value per layer, averaged: 1053 without a gate, 94 with $G_1$.
- $G_2$ also cuts it (125), yet the sink stays (0.297): massive activations are "not a prerequisite for attention sinks".
- The paper links smaller activations to fewer BF16 rounding errors, so to stability; clipping outputs at 100 still fails to converge at learning rate 8e-3.

</div>
<div class="fig"><img src="img/week-12-gated-sink.png" alt="Our bar chart of Table 4, attention on the first token and largest activation: baseline 0.467 and 1053; G1 elementwise 0.048 and 94; G1 headwise 0.073 and 98; G1 head-shared 0.301 and 286; G2 elementwise 0.297 and 125; G1 input-independent 0.364 and 471; G1 NS-sigmoid 0.451 and 892"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §4.3, Table 4 (M-Act, F-Attn), App. A.3, A.5; chart ours. In the baseline the massive activations start at an early FFN output (layer 5, counting from 0) and stay in the residual stream. BF16: 16-bit floating point, the usual training format</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §4.4 · Table 5</p>

## Context Length

<div class="cols wide-fig">
<div class="text">

<p class="lead">Extended to 128k tokens with YaRN, the gated model scores 58.82 on RULER at 128k, the baseline 31.65.</p>

- Both: RoPE base 10k ▸ 1M, then 80B tokens at 32k.
- Up to 32k the two are close: 79.77 against 79.50 at 32k.
- With YaRN both drop within 32k, the baseline far more: −41.56 at 32k against −6.89.
- The paper's guess: the baseline shapes attention with sinks, and they do not adapt when YaRN rescales positions.

</div>
<div class="fig"><img src="img/week-12-gated-ruler.png" alt="Our line chart of Table 5, RULER score by context length: 32k models, gate 90.56, 87.11, 84.61, 79.77 and baseline 88.89, 85.88, 83.15, 79.50 from 4k to 32k; YaRN to 128k, gate 88.13, 80.01, 76.74, 72.88, 66.60, 58.82 and baseline 82.90, 71.52, 61.23, 37.94, 37.51, 31.65 from 4k to 128k"></div>
</div>

<p class="footnote">Qiu et al. 2025 · §4.4, Table 5: the models trained on 3.5T tokens; chart ours. RULER: synthetic long-context tests (retrieval, multi-hop tracing, aggregation), scored 0-100. RoPE: rotary position embedding. YaRN: rescales RoPE frequencies to run past the trained length, here without further training</p>

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Qiu et al. 2025</span> · §6 · Conclusion, Limitations</p>

## Conclusion

<div class="rows">
<div class="points">
<div class="text">

<p class="plain"><b>The authors</b></p>

- A per-head sigmoid gate after attention beats parameter-matched baselines, at under 2% extra time.
- It trains stably at higher learning rates.
- They credit a non-linear step between $W_V$ and $W_O$, and sparse, query-dependent scores.
- It removes the attention sink and helps length extension; they give no theory for that link.

</div>
<div class="text">

<p class="plain"><b>Our review</b></p>

- One run per variant, no error bars; many gaps are a few hundredths of PPL.
- The gate keeps rank at most $d_k$; a fixed gate, which is linear, still gains 0.11.
- $G_5$ gates the sum over heads, so it cannot close one head alone; this also fits the per-head results.
- Closest prior work: gating in attention reduced outliers in BERT and ViT (Bondarenko et al. 2023).

</div>
</div>
<p class="lead" style="margin-top:14px">The open test: a baseline with another sink fix, such as softmax with +1 in its denominator, against the gate on RULER after YaRN, over several seeds.</p>
</div>

<p class="footnote">Qiu et al. 2025 · §5, §6, Limitations. Review and test ours. If the other sink fix closes the 128k gap, the sink explains it; if not, the gate does more. Bondarenko et al. 2023, "Quantizable Transformers": gated attention for quantization in encoder models</p>

