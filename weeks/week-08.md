<!-- .slide: id="week-08" class="cover week" -->

<h1>Week 8</h1>
<p class="subtitle">Reasoning in Large Language Models</p>

Note:
Reasoning: how a language model gets from a question to an answer in several steps. Five readings, each walked in its own order, in the order they were first posted: chain of thought, self-consistency, zero-shot chain of thought, ReAct and universal self-consistency for free-text answers.


---

<p class="eyebrow"><span class="paper">Week 8</span> · overview · the readings</p>

## What will this week read, and what does each reading ask?

<div class="rows">

<table class="rules tight">
  <tr><td>reading</td><td>the question it asks</td></tr>
  <tr><td>Wei et al. 2022</td><td>does showing worked examples make a model write out its reasoning, and does that help?</td></tr>
  <tr><td>Wang et al. 2022</td><td>does sampling many reasoning paths and voting beat one greedy path?</td></tr>
  <tr><td>Kojima et al. 2022</td><td>does one sentence, "Let's think step by step", do the same with no examples?</td></tr>
  <tr><td>Yao et al. 2022 (ReAct)</td><td>does interleaving reasoning with actions, such as a search, help?</td></tr>
  <tr><td>Chen et al. 2023</td><td>how do we vote when the answers are free text?</td></tr>
</table>

</div>

<p class="footnote">Papers in order of first arXiv posting. arXiv IDs: Wei 2201.11903, Wang 2203.11171, Kojima 2205.11916, Yao 2210.03629, Chen 2311.17311</p>

Note:
Five readings, each in its own order, taken in the order they were posted. Wei and colleagues, January 2022, show a large model a few worked examples and it writes out its reasoning. Wang and colleagues, March 2022, sample many reasoning paths and take the most common answer. Kojima and colleagues, May 2022, get the chain of thought with one sentence and no examples. ReAct, October 2022, lets the model act between its thoughts, for example search Wikipedia. Chen and colleagues, November 2023, extend the self-consistency vote to free-text answers. Week 6 ended on emergence; chain of thought was one of its examples, and we will see it again in Wei's Figure 4.


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Reading 1 of 5</p>
<h1>Wei et al. 2022</h1>
<p class="subtitle">Chain-of-Thought Prompting Elicits Reasoning in Large Language Models</p>
<p class="question">Does writing out the working make a model reason better?</p>
<ol class="track" style="grid-template-columns: repeat(5, 1fr); gap: 12px"><li class="now">Wei 2022<span>chain of thought</span></li><li>Wang 2022<span>self-consistency</span></li><li>Kojima 2022<span>zero-shot</span></li><li>Yao 2022<span>reason and act</span></li><li>Chen 2023<span>free-text vote</span></li></ol>

Note:
Reading 1 of 5. Wei and colleagues at Google Brain, 2022, a NeurIPS paper. It is short: an introduction, the method in one section, then arithmetic, commonsense and symbolic experiments, a discussion that holds the limitations, and long appendices. We go through it in that order, with three appendix slides where the main text points to them.

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · p. 1 · title and abstract</p>

## Abstract

<div class="cols wide-text">
<div class="fig"><img src="img/week-08-wei-p1.png" alt="Page 1 of the paper: the title Chain-of-Thought Prompting Elicits Reasoning in Large Language Models, nine authors from Google Research Brain Team, and the abstract"></div>
<div class="text">

<p class="plain">A few worked examples with the reasoning written out make large models solve harder problems. PaLM 540B with eight of them sets a new best on GSM8K.</p>

</div>
</div>

<p class="footnote">Wei et al. 2022, "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models", arXiv:2201.11903, p. 1. GSM8K: grade-school maths word problems. PaLM: Google's language model, 540 billion parameters at its largest</p>

Note:
The abstract in one breath. The paper defines a chain of thought as a series of intermediate reasoning steps, and chain-of-thought prompting as giving a few chain of thought demonstrations as exemplars in the prompt. The claim has two halves. First, the reasoning ability emerges naturally in sufficiently large language models, so scale matters. Second, the gains can be striking: prompting a PaLM 540B with just eight chain-of-thought exemplars gives state-of-the-art accuracy on the GSM8K benchmark of math word problems, surpassing even a finetuned GPT-3 with a verifier. Nothing is trained: the model is only prompted. Three large language models are tested in the abstract, and the experiments cover arithmetic, commonsense and symbolic reasoning. Hold on to "sufficiently large": the Results slide checks it.

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §1 · Fig. 1</p>

## Introduction

<div class="rows">
<div class="fig"><img src="img/week-08-wei-fig1-prompts.png" alt="Wei et al. Figure 1: on the left, standard prompting shows the question and answer 'The answer is 11' for a tennis ball problem, and the model answers 27 for the apple problem, marked wrong; on the right, the example answer includes the highlighted reasoning, and the model's output works through 23 - 20 = 3 and 3 + 6 = 9, marked right"></div>
<p class="plain">The only change: the example answer shows its working, and the model copies the habit.</p>
</div>

<p class="footnote">Wei et al. 2022 · Fig. 1. Chain-of-thought reasoning is highlighted in colour. The cafeteria problem is the test question; the tennis ball problem is the in-prompt example</p>

Note:
Figure 1 is the whole method, so spend a minute on it. Both columns have the same prompt shape: one worked example, then a new question. On the left, standard prompting, the worked example's answer is just "The answer is 11", and for the cafeteria apples question the model answers 27, which is wrong. On the right, the worked example's answer is written out in the highlighted blue text: Roger started with 5 balls, 2 cans of 3 is 6, 5 plus 6 is 11. Given that, the model writes its own working in green: 23 minus 20 is 3, plus 6 is 9, and gets 9, which is right. Notice the paper's own framing in §1: prompts are triples of input, chain of thought and output, instead of input and output pairs. The tennis ball example is for the figure; it is not one of the eight exemplars used in the experiments (ours, checked against the appendix prompt).

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §2 · the four properties</p>

## Chain-of-Thought Prompting

<div class="rows">
<div class="text">

<ol style="font-size:28px; line-height:1.35; margin:0; padding-left:1.2em">
<li style="margin-bottom:16px">It lets the model split a multi-step problem into steps, so more computation goes to harder problems.</li>
<li style="margin-bottom:16px">It gives a window into how the model might have reached an answer, and where the reasoning went wrong.</li>
<li style="margin-bottom:16px">It works for maths, commonsense and symbol tasks: in principle any task people solve with language.</li>
<li>It can be elicited in a sufficiently large off-the-shelf model by putting examples in the prompt.</li>
</ol>

</div>
</div>

<p class="footnote">Wei et al. 2022 · §2, the paper's list of attractive properties, shortened</p>

Note:
This is §2's list, in the paper's own order, shortened. One: decomposition. Additional computation can be given to problems that need more steps. Two: an interpretable window into the behaviour of the model. The paper adds a caution in brackets that fully characterising what the network computes is still open. Three: it is not specific to maths; it is potentially applicable, at least in principle, to any task humans can solve through language. Four: it needs no training, only examples placed in the few-shot prompt. Keep these four in mind: the ablation bears on the first, the limitations section on the second, the commonsense and symbolic sections on the third, and the Results slide's scale figure on the fourth (our mapping).

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §3.1 · experimental setup</p>

## Experimental Setup

<div class="cols wide-text">
<div class="text">

<div class="task"><span class="k">One of the eight exemplars (Appendix Table 20)</span>Q: There were nine computers in the server room. Five more computers were installed each day, from monday to thursday. How many computers are now in the server room?<br>A: <mark>There were originally 9 computers. For each of 4 days, 5 more computers were added. So 5 * 4 = 20 computers were added. 9 + 20 is 29.</mark> The answer is 29.</div>

</div>
<div class="text">

- Five maths benchmarks: GSM8K, SVAMP, ASDiv, AQuA, MAWPS.
- One set of eight hand-written exemplars for all but AQuA, which uses four.
- Baseline, standard prompting: the same eight questions, answers only.
- Five models: GPT-3, LaMDA, PaLM, UL2 20B, Codex. Greedy decoding.

</div>
</div>

<p class="footnote">Wei et al. 2022 · §3.1. GSM8K: grade-school maths word problems. SVAMP: word problems with varying structure. ASDiv: diverse maths word problems. AQuA: algebra word problems, multiple choice. MAWPS: a repository of maths word problems. The abstract counts three models (GPT-3, LaMDA, PaLM); §3 adds UL2 20B and Codex</p>

Note:
Read the exemplar on the left: it is one of the eight, from the appendix prompt. The question, then an answer that writes the steps in plain sentences, then "The answer is 29". The highlight marks the chain of thought. The paper composed these eight by hand, took the questions from a training set, and says the exemplars did not undergo prompt engineering. They are used for every benchmark except AQuA, which is multiple choice, so it gets four exemplars from its own training set. The baseline is standard few-shot prompting: the same questions, answers only. The models are GPT-3 from 350M to 175B, LaMDA from 422M to 137B, PaLM at 8B, 62B and 540B, UL2 20B and Codex. Decoding is greedy, one sample, which matters for the next paper in this set, and LaMDA numbers average five orderings of the exemplars.

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §3.2 · Fig. 4</p>

## Results

<div class="cols wide-fig">
<div class="text">

<p class="plain">Chain of thought helps only from about 100B parameters; below that it can hurt.</p>

<p class="plain">Gains are larger on harder problems: GSM8K more than doubles for the largest GPT and PaLM models.</p>

<p class="plain" style="font-size:18px; color:#555">Reading the figure: each row is a benchmark, each column a model family, model size along the bottom.</p>

</div>
<div class="fig"><img src="img/week-08-wei-fig4-scale.png" alt="Wei et al. Figure 4: solve rate against model scale in billions of parameters for LaMDA, GPT and PaLM on GSM8K, SVAMP and MAWPS; chain of thought is flat or below standard prompting for small models and rises steeply above them, crossing the orange prior supervised best line for PaLM 540B on GSM8K"></div>
</div>

<p class="footnote">Wei et al. 2022 · §3.2, Fig. 4. Solve rate: percent of problems answered correctly. GSM8K: grade-school maths word problems. SVAMP: word problems with varying structure. MAWPS: a repository of maths word problems</p>

Note:
Each row is a benchmark and each column a model family; black is standard prompting, blue is chain of thought, the orange dashed line is the prior best from a supervised model. Look at the left side of every panel: for the small models the blue line sits on or below the black one. The paper says chain-of-thought prompting is an emergent ability of model scale and does not help until models reach about 100B parameters; smaller models wrote fluent but illogical chains. This is the emergence idea from Week 6. Be careful with the word: the paper's own appendix adds that model scale is often conflated with other factors such as training compute, so "size" here is a proxy. Now look at the top-right panel: PaLM 540B on GSM8K goes from 17.9 to 56.9 and passes the orange line, a new best. SVAMP and MAWPS are also new bests for PaLM 540B, though the paper notes that standard prompting already passed the prior best on SVAMP. On AQuA and ASDiv, PaLM with chain of thought comes within 2% of the state of the art.

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · App. B · Table 2</p>

## All Experimental Results

<div class="rows">
<table class="rules tight" style="font-size:15px">
  <tr><td>model</td><td>size</td><td colspan="2">GSM8K</td><td colspan="2">SVAMP</td><td colspan="2">ASDiv</td><td colspan="2">AQuA</td><td colspan="2">MAWPS</td></tr>
  <tr style="font-size:13px; color:#555"><td></td><td></td><td>standard</td><td>CoT</td><td>standard</td><td>CoT</td><td>standard</td><td>CoT</td><td>standard</td><td>CoT</td><td>standard</td><td>CoT</td></tr>
  <tr><td>LaMDA</td><td>420M</td><td>2.6</td><td>0.4</td><td>2.5</td><td>1.6</td><td>3.2</td><td>0.8</td><td>23.5</td><td>8.3</td><td>3.2</td><td>0.9</td></tr>
  <tr><td></td><td>2B</td><td>3.6</td><td>1.9</td><td>3.3</td><td>2.4</td><td>4.1</td><td>3.8</td><td>22.9</td><td>17.7</td><td>3.9</td><td>3.1</td></tr>
  <tr><td></td><td>8B</td><td>3.2</td><td>1.6</td><td>4.3</td><td>3.4</td><td>5.9</td><td>5.0</td><td>22.8</td><td>18.6</td><td>5.3</td><td>4.8</td></tr>
  <tr><td></td><td>68B</td><td>5.7</td><td><b>8.2</b></td><td>13.6</td><td><b>18.8</b></td><td>21.8</td><td><b>23.1</b></td><td>22.3</td><td>20.2</td><td>21.6</td><td><b>30.6</b></td></tr>
  <tr><td></td><td>137B</td><td>6.5</td><td><b>14.3</b></td><td>29.5</td><td><b>37.5</b></td><td>40.1</td><td><b>46.6</b></td><td>25.5</td><td>20.6</td><td>43.2</td><td><b>57.9</b></td></tr>
  <tr><td>PaLM</td><td>8B</td><td>4.9</td><td>4.1</td><td>15.1</td><td><b>16.8</b></td><td>23.7</td><td><b>25.2</b></td><td>19.3</td><td><b>21.7</b></td><td>26.2</td><td><b>30.5</b></td></tr>
  <tr><td></td><td>62B</td><td>9.6</td><td><b>29.9</b></td><td>48.2</td><td>46.7</td><td>58.7</td><td><b>61.9</b></td><td>25.6</td><td>22.4</td><td>61.8</td><td><b>80.3</b></td></tr>
  <tr class="total"><td></td><td>540B</td><td>17.9</td><td><b>56.9</b></td><td>69.4</td><td><b>79.0</b></td><td>72.1</td><td><b>73.9</b></td><td>25.2</td><td><b>35.8</b></td><td>79.2</td><td><b>93.3</b></td></tr>
</table>
<p class="plain">Bold: chain of thought (CoT) beats standard prompting. LaMDA loses almost everywhere below 68B.</p>
</div>

<p class="footnote">Wei et al. 2022 · App. B, Table 2; rows shown: LaMDA and PaLM (the paper also lists GPT, UL2 and Codex). AQuA: algebra word problems. Week 6 showed 20.7 for LaMDA 137B with chain of thought on GSM8K, read from the emergent-abilities paper's figure; this table prints 14.3</p>

Note:
This is Table 2 in the appendix, the raw numbers behind Fig. 4; bold marks where chain of thought beats standard prompting, as the paper's green does. Read the LaMDA GSM8K column: 2.6 against 0.4 at 420M, then 8.2 against 5.7 at 68B and 14.3 against 6.5 at 137B. So for LaMDA the sign flips only between 8B and 68B. A note on Week 6: that deck showed 20.7 and 11.8 for LaMDA. Those come from the emergent-abilities paper's figure, which is a different evaluation, not from this paper; this paper prints 6.5 and 14.3 for the 137B and 5.7 and 8.2 for the 68B. Also notice AQuA: chain of thought is worse for LaMDA at every size and for PaLM 62B, so "bigger is better" is not uniform (ours). The paper's text says 422M for the smallest LaMDA while the table prints 420M.

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §3.3 · Fig. 5</p>

## Ablation Study

<div class="rows">
<p class="plain" style="font-size:19px; margin:0">Each variant keeps the eight exemplar questions and changes only how their answers are written. One exemplar: 9 computers, then 5 more each day from Monday to Thursday; how many now? Numbers: GSM8K solve rate in percent, LaMDA 137B / PaLM 540B.</p>
<div class="text" style="display:grid; grid-template-columns:1fr 1fr 0.72fr; column-gap:28px; row-gap:12px; align-content:start">

<div>
<div class="task"><span class="k">Standard prompting · 6.3 / 17.9</span>The answer is 29.<span class="k">Chain of thought, the original · 14.8 / 56.5</span>There were originally 9 computers. For each of 4 days, 5 more computers were added. So 5 * 4 = 20 computers were added. 9 + 20 is 29. The answer is 29.</div>
</div>

<div>
<div class="task"><span class="k">1. Equation only · 5.7 / 21.7</span>9 + 5 * 4 = 29. The answer is 29.</div>
<p class="plain" style="font-size:18px"><b>Isolates the equation.</b> Maybe the chain helps only because it ends in an equation the model can evaluate. <b>Not on its own:</b> +3.8 for PaLM, −0.6 for LaMDA, far below the chain. On GSM8K the steps in words find the right equation.</p>
</div>

<div class="fig" style="grid-column:3; grid-row:1 / span 2; align-items:start"><img src="img/week-08-wei-fig5-ablation.png" alt="Wei et al. Figure 5: GSM8K solve rate for LaMDA 137B and PaLM 540B under standard prompting, equation only, variable compute only, reasoning after answer, and chain-of-thought prompting; only chain of thought is clearly higher, 14.8 for LaMDA and 56.5 for PaLM"></div>

<div>
<div class="task"><span class="k">2. Variable compute only · 6.0 / 17.7</span>.............. The answer is 29.</div>
<p class="plain" style="font-size:18px"><b>Isolates the extra tokens.</b> Maybe the model just needs more computation before it answers, and any tokens would do. <b>No:</b> dots as long as the equation give nothing, so what the steps say matters, not how many there are.</p>
</div>

<div>
<div class="task"><span class="k">3. Reasoning after answer · 5.9 / 18.0</span>The answer is 29. There were originally 9 computers. [...] 9 + 20 is 29.</div>
<p class="plain" style="font-size:18px"><b>Isolates the order.</b> Maybe the chain only calls up the knowledge the model needs, wherever it sits. <b>No:</b> the same chain after the answer gives nothing, so the answer has to come out of the reasoning.</p>
</div>

</div>
</div>

<p class="footnote">Wei et al. 2022 · §3.3, Fig. 5 (right). The exemplar question and chain are the paper's; the three variant answers are ours, written from the §3.3 descriptions, since the paper does not print them. Variable compute: one dot per character of the equation needed. Ours: these numbers are the paper's ablation table; its Table 2 prints 6.5 / 14.3 for LaMDA 137B and 56.9 for PaLM 540B with chain of thought, and the paper does not say why they differ</p>

Note:
Three rivals to the paper's explanation, each built by changing only how the exemplar answers are written, so that one ingredient of a chain of thought is kept and the rest is removed. Read each box, then the line under it. One, equation only: keep the equation, drop the words. If the chain helped only because it ends in an equation the model can evaluate, this should do as well. It does not on GSM8K, LaMDA 5.7 against a standard 6.3; the authors read this as GSM8K questions being too semantically hard to turn straight into one equation. On one- and two-step datasets the equation alone does help, because there the equation can be read off the question, and PaLM's bar is a few points above standard (ours). Two, variable compute only: keep the length, drop the content. The model writes a row of dots as long as the equation, so it gets the extra tokens without any reasoning in them. About the same as standard, so extra computation by itself is not the reason. Three, reasoning after the answer: keep the whole chain, but put it after the answer. If the chain only helped by calling up relevant knowledge from pretraining, its position should not matter. It stays at standard, so the answer has to be produced from the reasoning, in that order. On the right is the paper's Figure 5: the three variants sit at the height of the standard bar, and only chain of thought is clearly higher, on both models. The example answers for the three variants are ours; the paper describes them but does not print the prompts.


---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §3.4 · Fig. 6</p>

## Robustness of Chain of Thought

<div class="rows">
<p class="plain" style="font-size:19px; margin:0">Each treatment changes who wrote the exemplar chains, or how. Numbers: LaMDA 137B solve rate in percent, GSM8K / MAWPS.</p>
<div class="text" style="display:grid; grid-template-columns:1fr 1fr 0.72fr; column-gap:28px; row-gap:12px; align-content:start">

<div>
<div class="task"><span class="k">Standard prompting · 6.5 / 43.2</span>The answer is 29.<span class="k">Annotator A, the original · 14.3 / 57.9</span>There were originally 9 computers. For each of 4 days, 5 more computers were added. So 5 * 4 = 20 computers were added. 9 + 20 is 29.</div>
</div>

<div>
<div class="task"><span class="k">1. Annotator B · 15.5 / 58.2</span>5 computers were installed from monday to thursday, so in total 5 * 4 = 20 computers are installed. [...]<span class="k">Annotator C · 17.6 / 60.1</span>There are 4 days from monday to thursday. 5 computers were added each day. [...]</div>
<p class="plain" style="font-size:18px"><b>Isolates the writer.</b> Maybe the gain is one person's phrasing. <b>No:</b> two other co-authors, writing their own chains, match or beat A.</p>
</div>

<div class="fig" style="grid-column:3; grid-row:1 / span 2; align-items:start"><img src="img/week-08-wei-fig6-robustness.png" alt="Wei et al. Figure 6: LaMDA 137B solve rate on GSM8K and MAWPS for standard prompting, the original chain of thought, annotators B and C, a concise style, and three exemplar sets from the GSM8K training set; all chain-of-thought variants are well above standard"></div>

<div>
<div class="task"><span class="k">2. Concise style, annotator A · 11.1 / 59.6</span>5 * 4 = 20 new computers were added. So there are 9 + 20 = 29 new computers in the server room now.</div>
<p class="plain" style="font-size:18px"><b>Isolates the style.</b> Maybe it needs plain full sentences. <b>No:</b> lowest on GSM8K, but still far above standard.</p>
</div>

<div>
<div class="task"><span class="k">3. Exemplars from GSM8K, three sets · 13.2, 13.3, 12.8 / 54.2, 61.1, 54.1</span>8 other questions drawn at random from the GSM8K training set, with the reasoning crowd workers wrote.</div>
<p class="plain" style="font-size:18px"><b>Isolates the source.</b> Maybe it needs the authors' own questions and writing. <b>No:</b> all three sets beat standard.</p>
</div>

</div>
</div>

<p class="footnote">Wei et al. 2022 · §3.4, Fig. 6 (right). Chains for B and C from the appendix on alternate annotators, cut with [...]; the concise chain is the §3.4 footnote's example. GSM8K sets: at most 60 tokens and 2 steps each; ours: the appendix table prints them as 12.6, 12.7, 12.6. MAWPS: a repository of maths word problems</p>

Note:
The worry is that the result rests on one author's way of writing chains, or on questions the authors picked. Each box keeps everything else fixed and changes one of those. Top left is the reference: annotator A's original chain for the computers question, 14.3 on GSM8K against 6.5 for standard prompting. One, annotators B and C: two other co-authors wrote their own chains for the same eight questions, each in their own words; the paper says they were given no instructions beyond writing the step-by-step reasoning. B scores 15.5 and C 17.6, so the gain is not one person's phrasing. Two, the concise style: annotator A again, but in the terse style of the solutions in the GSM8K dataset, equations with a few words around them. 11.1 on GSM8K, the lowest chain, but still far above standard, and on MAWPS it is 59.6, above the original. Three, exemplars from GSM8K: three sets of eight different questions, sampled at random from the GSM8K training set, whose reasoning was written by crowd workers with no machine-learning background; the samples were limited to 60 tokens and two steps to match the length of the authors' exemplars. 13.2, 13.3 and 12.8 on GSM8K, so the method does not need the authors' own questions or writing. The paper's conclusion: success does not depend on a particular linguistic style. Our reading (ours): B and C are co-authors who knew the goal, not independent people; everything here is one model, LaMDA 137B; and the appendix table prints 12.6, 12.7 and 12.6 for the three GSM8K sets where the figure shows 13.2, 13.3 and 12.8. The appendix adds that prompt engineering still matters, with coin flip ranging from 99.6 to 71.4 across annotators.

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §4 · Fig. 7</p>

## Commonsense Reasoning

<div class="rows">
<div class="fig"><img src="img/week-08-wei-fig7-commonsense.png" alt="Wei et al. Figure 7: PaLM solve rate at 8B, 62B and 540B on CSQA, StrategyQA, Date, Sports and SayCan; chain of thought is above standard prompting at 540B on all five and the gain is small on CSQA; on StrategyQA PaLM 540B passes the prior supervised best and on Sports it passes the human line"></div>
<div class="cols" style="grid-template-columns: 1fr 1fr; align-items:start">
<div class="text">
<div class="task" style="font-size:15px; margin:0"><span class="k">One of the six StrategyQA exemplars (appendix prompt)</span>Q: Yes or no: Would a pear sink in water?<br>A: <mark>The density of a pear is about 0.6 g/cm³, which is less than water. Objects less dense than water float. Thus, a pear would float.</mark> So the answer is no.</div>
</div>
<div class="text">
<p class="plain" style="font-size:18px; margin:0 0 8px 0">At PaLM 540B chain of thought beats standard prompting on all five tasks; on CSQA the gain is minimal.</p>
<p class="plain" style="font-size:18px; margin:0">StrategyQA: 75.6 in the text (the appendix table prints 77.8), against a prior best of 69.4. Sports: 95.4, against 84 for an unaided sports enthusiast.</p>
</div>
</div>
</div>

<p class="footnote">Wei et al. 2022 · §4, Fig. 7. CSQA: commonsense questions about the world. StrategyQA: multi-hop yes/no questions. Date: infer a date from context. Sports: is a sports sentence plausible. SayCan: map an instruction to robot actions</p>

Note:
Section 4 changes the task type: five commonsense datasets, shown for PaLM at 8B, 62B and 540B. CSQA asks commonsense questions about the world, StrategyQA needs a multi-hop strategy, Date and Sports come from the BIG-bench collection, and SayCan maps a natural-language instruction to a sequence of robot actions. The prompts follow the same recipe: chains of thought written by hand for a handful of exemplars. The box on the left is one of the six StrategyQA exemplars from the appendix prompt: a yes-or-no question whose answer needs an unstated fact, here the density of a pear, and a chain that states it. Point at the blue line against the black one in each panel. Scaling up improves standard prompting on every task, and chain of thought adds further gains that the paper says appear largest at 540B (not quite so for Sports, where 62B gains more, ours). On StrategyQA, the paper's text says PaLM 540B reaches 75.6 against a prior best of 69.4 (the appendix table prints 77.8 for the same cell, ours), and on sports understanding 95.4 against an unaided sports enthusiast at 84. On CSQA the two lines are almost on top of each other at 540B. The appendix notes chain of thought did not help GPT-3 on CSQA and StrategyQA.

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §5 · Fig. 8</p>

## Symbolic Reasoning

<div class="rows">
<p class="plain" style="font-size:19px; margin:0">The exemplars only ever show 2 steps. The test asks for the same length (in domain) or for 4 steps (out of domain, OOD): can the model repeat a step more times than it was shown? Numbers: PaLM 540B solve rate in percent, standard / chain of thought.</p>
<div class="text" style="display:grid; grid-template-columns:1fr 1fr 0.62fr; column-gap:28px; row-gap:12px; align-content:start">

<div>
<div class="task"><span class="k">Last letter concatenation · exemplar, 2 words</span>Q: Take the last letters of the words in "Elon Musk" and concatenate them.<br>A: The last letter of "Elon" is "n". The last letter of "Musk" is "k". Concatenating them is "nk". The answer is nk.<span class="k">OOD test, 4 words (our example)</span>Q: Take the last letters of the words in "Larry Elon Page Musk" and concatenate them. ▸ ynek</div>
<p class="plain" style="font-size:18px"><b>The task:</b> join the last letter of each word in a name. Models already do first letters without a chain; last letters are harder.</p>
<p class="plain" style="font-size:18px"><b>In domain</b> 7.6 / 99.4. <b>OOD</b> 0.0 / 63.0: standard prompting never gets a 4-word name right.</p>
</div>

<div>
<div class="task"><span class="k">Coin flip · exemplar, 2 people</span>Q: A coin is heads up. Ka flips the coin. Sherrie flips the coin. Is the coin still heads up?<br>A: The coin was flipped by Ka and Sherrie. So the coin was flipped 2 times, which is an even number. [...] So the answer is yes.<span class="k">OOD test, 4 people (our example)</span>Q: A coin is heads up. Ka flips the coin. Sherrie does not flip the coin. Jamey flips the coin. Teressa flips the coin. Is the coin still heads up? ▸ no</div>
<p class="plain" style="font-size:18px"><b>The task:</b> is the coin still heads up? Only the parity of the number of flips matters.</p>
<p class="plain" style="font-size:18px"><b>In domain</b> 98.1 / 100. <b>OOD</b> 54.8 / 90.2: standard prompting falls to about chance.</p>
</div>

<div class="fig" style="grid-column:3; grid-row:1; align-items:start"><img src="img/week-08-wei-fig8-symbolic.png" alt="Wei et al. Figure 8: PaLM solve rate at 8B, 62B and 540B for last letter concatenation and coin flip, with 2 steps in domain and 4 steps out of domain; chain of thought climbs towards 100 percent in domain and to about 63 and 90 percent out of domain, while standard prompting stays near zero on letters out of domain"></div>

</div>
</div>

<p class="footnote">Wei et al. 2022 · §5, Fig. 8 (right; PaLM 8B, 62B, 540B). Exemplars from the paper's appendix prompts, cut with [...]; the two OOD questions are ours, built the way §5 describes (longer names join several first and last names; more people at the coin)</p>

Note:
Section 5 asks whether a chain of thought helps the model go beyond the length of its examples. Two toy tasks the authors built themselves. Last letter concatenation: take the last letter of each word in a name and join them; Elon Musk gives nk. The paper picked last letters because models can already do first letters without help. Coin flip: a coin starts heads up, and each person either flips it or does not; is it still heads up? The answer depends only on whether the number of flips is even. Read each box top to bottom: the exemplar is the paper's own, two words or two people, and the chain spells out each step. Then the out-of-domain test, which is ours but built the way the paper describes: four words, made by joining several first and last names, or four people at the coin. The numbers are PaLM 540B. Letters in domain: standard 7.6, chain of thought 99.4. Letters out of domain: standard 0.0 at every size, chain of thought 63.0 at 540B. Coins in domain: standard prompting already solves it at 540B, 98.1, against 100 with the chain. Coins out of domain: standard falls to 54.8, about chance, while chain of thought reaches 90.2. On the right is the paper's Figure 8 across 8B, 62B and 540B: the out-of-domain chain-of-thought lines only rise at the larger sizes, 13.4 and 72.4 at 62B. The paper calls the in-domain tests toy tasks, because the exemplars already give the full solution structure and the model only has to repeat the steps with new symbols; the out-of-domain gain is the part that says something.

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · §6 · discussion</p>

## Discussion

<div class="rows">
<div class="text">

- A chain of thought looks like human reasoning, but that does not show the network is reasoning.
- Writing chains by hand is cheap for prompts, but could be costly for finetuning.
- There is no guarantee the reasoning path is correct: right and wrong answers can both come from wrong paths.
- It appears only at large scale, so it is costly to serve.

</div>
</div>

<p class="footnote">Wei et al. 2022 · §6, the limitations paragraph, shortened</p>

Note:
These are the four limitations in §6, in the paper's order. First, the chain emulates how a person thinks, but whether the network is actually reasoning is left open. Second, annotation: hand-writing eight chains is cheap, but doing it for a finetuning set could be prohibitive; the authors suggest synthetic data or zero-shot generalisation, which Kojima et al., two readings on, take up. Third, no guarantee of correct reasoning paths, which can lead to both correct and incorrect answers. Fourth, because it appears only at large scale, it is costly to serve in real applications, and further research could induce reasoning in smaller models. Notice the third point against §2's second property: the "window into the model" property is real only if the chain reflects what happened. The paper does not test that directly beyond the small manual check in the appendix (ours).

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · App. A.2 and A.3</p>

## Frequently Asked Questions

<div class="rows">
<div class="text">

- It helps most when the task needs multi-step reasoning, the model is large, and the scaling curve is flat.
- It helps less when one or more of those fail: one- and two-step MAWPS subsets, where PaLM 540B is already at 90 or higher, gain little.
- Prompt engineering still matters: on coin flip, LaMDA 137B ranged from 99.6 with annotator A's chains to 71.4 with annotator C's, though both beat standard prompting at 50.0.

</div>
</div>

<p class="footnote">Wei et al. 2022 · App. A.2 and A.3, two FAQ answers. MAWPS: a repository of maths word problems. Coin flip: is the coin still heads up after people flip or do not flip it</p>

Note:
Two FAQ answers from Appendix A. On when it helps: from their experiments, the authors' intuition is that chain of thought helps the most when three conditions are met: the task is challenging and needs multi-step reasoning, a large model is used, and the scaling curve for standard prompting is relatively flat. The gain is largest for PaLM 540B on GSM8K, which meets all three, and small on the easy MAWPS subsets, where the model is already above 90 and there is little room. On prompt engineering: results are fairly robust for arithmetic, but they say plainly that prompt engineering still matters. Coin flip varied from 99.6 for annotator A to 71.4 for annotator C. They also report a task, reversing a list of five items, where two co-authors could not write a working chain and a third could. The intuition is stated as an intuition, not tested (ours).

---

<p class="eyebrow"><span class="paper">Wei et al. 2022</span> · App. D.1 and D.2</p>

## Correct and Incorrect Chain of Thought Analysis

<div class="rows">
<p class="plain" style="font-size:20px; margin:0">The authors drew two separate random samples of LaMDA 137B answers on GSM8K and read every chain: 50 with a right final answer and 50 with a wrong one. This is not a 50/50 split of the test set; LaMDA 137B gets only 14.3% of GSM8K right.</p>
<table class="rules" style="font-size:19px">
  <tr><td>what the chain looked like</td><td>chains</td><td>share of its 50</td></tr>
  <tr><td colspan="3"><b>Sample 1: 50 answers that were right</b></td></tr>
  <tr><td>logic and maths both correct (5 of them with minor imperfections)</td><td>49</td><td>98%</td></tr>
  <tr><td>right answer reached by wrong reasoning ("correct by chance")</td><td>1</td><td>2%</td></tr>
  <tr><td colspan="3"><b>Sample 2: 50 answers that were wrong, sorted by the smallest edit that makes the chain right</b></td></tr>
  <tr><td>calculator error only: every step right except one piece of arithmetic</td><td>4</td><td>8%</td></tr>
  <tr><td>symbol mapping error: the words are right, a number in an equation is wrong</td><td>8</td><td>16%</td></tr>
  <tr><td>one step missing: correct once a single missing step is added</td><td>11</td><td>22%</td></tr>
  <tr class="total"><td>needs substantial edits: almost all misread the question; 8 were also incoherent</td><td>27</td><td>54%</td></tr>
</table>
<p class="plain" style="font-size:20px; margin:0">So right answers almost always came with right chains, and 23 of the 50 wrong chains (46%) were one small fix away from right.</p>
</div>

<p class="footnote">Wei et al. 2022 · App. D.1 and D.2. The paper gives the wrong-answer shares as percentages; the counts are ours (share × 50). Incoherent: a step does not follow from the ones before it, or breaks basic world knowledge</p>

Note:
This slide is two separate checks, so read the table as two blocks. Sample 1: the authors took 50 random GSM8K questions that LaMDA 137B answered correctly and read each chain. In 49, the logic and the maths were both correct; five of those had small flaws, such as an underspecified or unrelated statement, but the reasoning still held. One reached the right answer through wrong reasoning, which the paper calls correct by chance. Sample 2: separately, they took 50 random questions the model got wrong, and sorted each chain by the smallest change that would make it correct. These percentages are out of those 50 wrong answers. Calculator error only, 8 percent, so 4 chains: everything right except the arithmetic; and giving the model an external calculator did lift GSM8K from 14.3 to 17.3. Symbol mapping, 16 percent, 8 chains: the words are right but a number in an equation is wrong, so fixing the equations alone makes it correct. One step missing, 22 percent, 11 chains. Together these three are the paper's "46 percent almost correct". The other 54 percent, 27 chains, need substantial edits; almost all misunderstand the question, and 8 of the 27 are also incoherent. The paper adds that 34 percent of the wrong chains had a calculator error on top of another error, and it sorted them by the other error. Two caveats (ours): the main text says all correct answers had correct chains except two, while the appendix says one; and the check is easy on free-response maths, where a right number is hard to hit by luck. The appendix says multiple-choice and yes-or-no tasks are far more likely to be right by chance.


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Reading 2 of 5</p>
<h1>Wang et al. 2022</h1>
<p class="subtitle">Self-Consistency Improves Chain of Thought Reasoning in Language Models</p>
<p class="question">Is one chain enough, or should we sample many and vote?</p>
<ol class="track" style="grid-template-columns: repeat(5, 1fr); gap: 12px"><li class="done">Wei 2022<span>chain of thought</span></li><li class="now">Wang 2022<span>self-consistency</span></li><li>Kojima 2022<span>zero-shot</span></li><li>Yao 2022<span>reason and act</span></li><li>Chen 2023<span>free-text vote</span></li></ol>

Note:
Reading 2 of 5. Wang and colleagues at Google Research, Brain Team, posted this in March 2022; the version we use is the ICLR 2023 one. It builds directly on the chain-of-thought paper we just read, posted two months after it. The paper is short and runs in this order: the abstract and introduction with one overview figure, the method in Section 2, the experiments in Section 3 (setup, main results, a study where chain of thought hurts, comparisons with other approaches, and additional studies), then related work and a short conclusion. We walk it in that order, and the optional slides hang below the main ones.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · p. 1 · title and abstract</p>

## Abstract

<div class="cols wide-text">
<div class="fig"><img src="img/week-08-wang-p1.png" alt="Page 1 of the self-consistency paper: the title, eight authors from Google Research Brain Team, and the abstract with gains on five benchmarks"></div>
<div class="text">

<p class="plain">Sample several reasoning paths instead of one greedy path, then take the most consistent answer.</p>

</div>
</div>

<p class="footnote">Wang et al. 2022, "Self-Consistency Improves Chain of Thought Reasoning in Language Models", arXiv:2203.11171, p. 1. GSM8K: grade-school maths word problems; SVAMP, AQuA: more maths word problems; StrategyQA: yes or no questions needing several steps; ARC-challenge: hard school science questions</p>

Note:
The abstract in one breath. Chain-of-thought prompting works, but it is decoded greedily, one path per question. The paper proposes a new decoding strategy, self-consistency, to replace that greedy decoding. It first samples a diverse set of reasoning paths instead of only taking the greedy one, and then selects the most consistent answer by marginalizing out the sampled paths. The intuition is that a hard problem can be solved in several ways that all lead to the same unique correct answer. The abstract names five gains: GSM8K plus 17.9, SVAMP plus 11.0, AQuA plus 12.2, StrategyQA plus 6.4 and ARC-challenge plus 3.9 percentage points. Keep them in mind: when we reach the tables we will see which model they come from. (Ours: all five are the code-davinci-002 rows, which the abstract does not say.)

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §1 · Fig. 1</p>

## Introduction

<div class="rows">
<div class="fig"><img src="img/week-08-wang-fig1-method.png" alt="Wang et al. Figure 1: chain-of-thought prompting with greedy decoding gives the answer 14 dollars, wrong; self-consistency samples three reasoning paths giving 18, 26 and 18 dollars and aggregates them to the answer 18 dollars"></div>
<p class="plain">Greedy decoding keeps one path. Self-consistency samples several and keeps the answer most of them reach.</p>
</div>

<p class="footnote">Wang et al. 2022 · Fig. 1. <b>Greedy decoding</b>: always take the single most likely next token</p>

Note:
Figure 1 is the whole method. The top row is ordinary chain-of-thought prompting: the model decodes greedily, writes one path, and answers 14 dollars, which is wrong. The bottom row uses the same prompt, the same question about Janet's ducks and the same model, but samples a diverse set of reasoning paths. The paper's figure shows three: two reach 18 dollars, one reaches 26. The last step, marginalize out the reasoning paths, means we ignore how each path got there and just aggregate the final answers. The most consistent answer, 18 dollars, wins. The paper's caption names three steps: prompt with chain of thought, sample instead of greedy decode, aggregate by choosing the most consistent answer. No training and no extra model are involved, which the introduction stresses against trained verifiers and re-rankers.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §2 · sampling instead of greedy decoding</p>

## Self-Consistency over Diverse Reasoning Paths

<div class="rows">
<p class="plain" style="font-size:19px; margin:0">At each step the model gives every possible next word a probability, drawn as a blue bar; the 3 most likely are shown, longest on top. Black outline: the word taken.</p>
<div style="display:grid; grid-template-columns: 120px 1fr; column-gap:16px; row-gap:12px; align-items:start">
<p class="plain" style="font-size:17px; margin:18px 0 0 0"><b>Greedy</b></p>
<div class="lat" style="grid-template-columns: repeat(4, minmax(0,1fr)) 1.3fr"><div class="col"><div class="h">step 1</div><div class="cand pick"><span>This</span><span class="trk"><span style="width:46%"></span></span></div><div class="cand"><span>She</span><span class="trk"><span style="width:31%"></span></span></div><div class="cand"><span>Janet</span><span class="trk"><span style="width:12%"></span></span></div></div><div class="col"><div class="h">step 2</div><div class="cand pick"><span>means</span><span class="trk"><span style="width:71%"></span></span></div><div class="cand"><span>is</span><span class="trk"><span style="width:14%"></span></span></div><div class="cand"><span>way</span><span class="trk"><span style="width:5%"></span></span></div></div><div class="col"><div class="h">step 3</div><div class="cand pick"><span>she</span><span class="trk"><span style="width:80%"></span></span></div><div class="cand"><span>Janet</span><span class="trk"><span style="width:11%"></span></span></div><div class="cand"><span>the</span><span class="trk"><span style="width:4%"></span></span></div></div><div class="col"><div class="h">step 4</div><div class="cand pick"><span>uses</span><span class="trk"><span style="width:38%"></span></span></div><div class="cand"><span>sells</span><span class="trk"><span style="width:33%"></span></span></div><div class="cand"><span>has</span><span class="trk"><span style="width:17%"></span></span></div></div><div class="col"><div class="h">then</div><div class="then">... 3 + 4 = 7 eggs ... The answer is $14.</div></div></div>
<p class="plain" style="font-size:17px; margin:18px 0 0 0"><b>Sampling</b></p>
<div class="lat" style="grid-template-columns: repeat(4, minmax(0,1fr)) 1.3fr"><div class="col"><div class="h">step 1</div><div class="cand"><span>This</span><span class="trk"><span style="width:46%"></span></span></div><div class="cand pick"><span>She</span><span class="trk"><span style="width:31%"></span></span></div><div class="cand"><span>Janet</span><span class="trk"><span style="width:12%"></span></span></div></div><div class="col"><div class="h">step 2</div><div class="cand pick"><span>has</span><span class="trk"><span style="width:52%"></span></span></div><div class="cand"><span>eats</span><span class="trk"><span style="width:27%"></span></span></div><div class="cand"><span>lays</span><span class="trk"><span style="width:8%"></span></span></div></div><div class="col"><div class="h">step 3</div><div class="cand pick"><span>16</span><span class="trk"><span style="width:58%"></span></span></div><div class="cand"><span>9</span><span class="trk"><span style="width:22%"></span></span></div><div class="cand"><span>13</span><span class="trk"><span style="width:11%"></span></span></div></div><div class="col"><div class="h">step 4</div><div class="cand pick"><span>-</span><span class="trk"><span style="width:67%"></span></span></div><div class="cand"><span>eggs</span><span class="trk"><span style="width:19%"></span></span></div><div class="cand"><span>ducks</span><span class="trk"><span style="width:6%"></span></span></div></div><div class="col"><div class="h">then</div><div class="then">... 3 - 4 = 9 eggs left ... The answer is $18.</div></div></div>
</div>
<div style="display:grid; grid-template-columns: 1fr 1fr; column-gap:30px; align-items:start">
<div><p class="plain" style="font-size:17px; margin:0"><b>Greedy:</b> take the longest bar.</p><div class="eq" style="margin:0">$$y_t = \arg\max_{w}\; P(w \mid x, y_{\lt t})$$</div></div>
<div><p class="plain" style="font-size:17px; margin:0"><b>Sampling:</b> draw in proportion to the bars, reshaped by $T$.</p><div class="eq" style="margin:0">$$y_t \sim P_T(w \mid x, y_{\lt t}) \propto P(w \mid x, y_{\lt t})^{1/T}$$</div></div>
</div>
<dl class="where" style="margin:0">
<dt>$x$, $y_t$, $y_{\lt t}$</dt><dd>the prompt and question; the word taken at step $t$; the words taken before it</dd>
<dt>$w$</dt><dd>a candidate next word: one bar</dd>
<dt>$T$</dt><dd>temperature: below 1, long bars grow and short ones shrink; $T \to 0$ is greedy</dd>
</dl>
</div>

<p class="footnote">Illustrative numbers (ours) for the paper's Fig. 1 question about Janet's ducks; whole words stand in for sub-word tokens. The paper samples with $T$ = 0.5 or 0.7 and top-$k$ 40 (§3.1). <b>Top-$k$</b>: draw only among the $k$ longest bars, rescaled to sum to 1</p>

Note:
This picture is ours, with made-up numbers, to show what greedy decoding and sampling do word by word. Each column is one step; in it are the three most likely next words, longest bar on top, and the bar is the probability. Greedy decoding, top row, takes the longest bar every time: This, means, she, uses. That is the left equation, the arg max. It goes on to 3 plus 4 equals 7 eggs and 14 dollars, the wrong answer of the paper's Figure 1. Sampling, bottom row, draws a word at random in proportion to the bars; that is the right equation. At step one it happens to draw She, probability 0.31, not the top word. From there the model sees a different prefix, so every later column has different bars, and the path goes on to 16 minus 3 minus 4, 9 eggs, and 18 dollars. One less likely draw early on changes the whole chain; that is where the diversity in self-consistency comes from. The temperature T reshapes the bars before the draw: raising each probability to the power 1 over T and rescaling. Below 1 the long bars get longer, so sampling gets closer to greedy; at T equal to 0 it is greedy. The paper uses T of 0.5 or 0.7, plus top-k 40, which only ever draws among the 40 longest bars.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §2 · the aggregation rule</p>

## Self-Consistency over Diverse Reasoning Paths

<div class="rows">
<p class="plain" style="font-size:19px; margin:0">Sample several paths, read the answer after "The answer is" at the end of each, and count the answers. The answer with the most votes wins.</p>
<table class="dgrid dpaths"><tr><th>path 1</th><td class="txt">She has 16 - 3 - 4 = 9 eggs left. So she makes <span>$2</span> * 9 = <span>$18</span> per day.</td><td class="ans"><span class="cue">The answer is</span> <span>$18</span></td></tr><tr><th>path 2</th><td class="txt">This means she sells the remainder for <span>$2</span> * (16 - 4 - 3) = <span>$26</span> per day.</td><td class="ans"><span class="cue">The answer is</span> <span>$26</span></td></tr><tr><th>path 3</th><td class="txt">She eats 3 for breakfast, so she has 16 - 3 = 13 left. Then she bakes muffins, so she has 13 - 4 = 9 eggs left. So she has 9 eggs * <span>$2</span> = <span>$18</span>.</td><td class="ans"><span class="cue">The answer is</span> <span>$18</span></td></tr></table>
<div style="display:grid; grid-template-columns: auto 1fr; column-gap:56px; align-items:center">
<div>
<table class="dgrid dtally"><tr><th></th><th><span>$18</span></th><th><span>$26</span></th></tr><tr><th>votes</th><td class="hi">2</td><td>1</td></tr></table>
<p class="plain" style="font-size:16px; margin:6px 0 0 0">Shaded: the most votes, so the answer is <span>$18</span>.</p>
</div>
<div class="eq">$$\arg\max_a\sum\nolimits_{i=1}^m \mathbb{1} (\mathbf{a}_i = a)$$</div>
</div>
<dl class="where" style="margin:0">
<dt>$m$</dt><dd>the number of reasoning paths sampled from the decoder</dd>
<dt>$\mathbf{a}_i$</dt><dd>the final answer read off the $i$-th sampled output</dd>
<dt>$a$</dt><dd>a candidate answer, from the fixed set of possible answers</dd>
<dt>$\mathbb{1}(\cdot)$</dt><dd>1 if the statement inside is true, 0 otherwise</dd>
</dl>
</div>

<p class="footnote">Wang et al. 2022 · §2, written in the text as a majority vote over $\mathbf{a}_i$, the most 'consistent' answer among the final answer set; it has no equation number. Paths: the paper's Fig. 1 text (its repeated "she" in path 2 dropped). Grey: the phrase the parser looks for. §2 footnote: "For arithmetic reasoning, we parse the first numerical part as the final answer after the model generates 'The answer is'." Grid style after Dive into Deep Learning's greedy-search figures</p>

Note:
This is the paper's own rule, written in the text of Section 2 without an equation number, drawn with the three paths of Figure 1. Each sampled output has two parts: a reasoning path, the long box, and an answer, the short box. The vote never looks inside the long box: it only reads the answer. The small grid is the count, one cell per answer, in the style of the Dive into Deep Learning greedy-search figures, where the shaded cell is the arg max. Two paths say 18 dollars, one says 26, so 18 dollars wins. The paper treats the path as a latent variable, hidden, used only to reach the answer, and applies a marginalization over it by taking a majority vote over the answers. In practice a parser reads the number after "The answer is". One thing to say once: this vote has other names in the course. It is maj at k in Week 4 and in the Mixtral paper, and cons at k in the DeepSeek-R1 paper. Same rule, three names. The printed paper never says how ties are broken. (Ours: the usual reading of marginalization is that the share of samples ending in an answer estimates that answer's probability, summed over all paths.)

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §2 · the probability weights</p>

## Self-Consistency over Diverse Reasoning Paths

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">Score each path from the probabilities of its tokens (the grid is path 1), then add up the scores for each answer instead of counting votes.</p>
<div style="display:grid; grid-template-columns: auto auto; column-gap:48px; align-items:end; justify-content:start">
<table class="dgrid dtoks"><tr><th>step $k$</th><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td class="gap">&middot;&middot;&middot;</td><td>28</td></tr><tr><th>token $t_k$</th><td><span>She</span></td><td><span>has</span></td><td><span>16</span></td><td><span>-</span></td><td><span>3</span></td><td><span>-</span></td><td class="gap">&middot;&middot;&middot;</td><td><span>.</span></td></tr><tr><th>$P(t_k)$</th><td>0.31</td><td>0.52</td><td>0.58</td><td>0.67</td><td>0.89</td><td>0.91</td><td class="gap">&middot;&middot;&middot;</td><td>0.95</td></tr></table>
<table class="dgrid dscores"><tr><th></th><th>answer</th><th>tokens $K$</th><th>score</th></tr><tr><th>path 1</th><td><span>$18</span></td><td>28</td><td>0.80</td></tr><tr><th>path 2</th><td><span>$26</span></td><td>26</td><td>0.77</td></tr><tr><th>path 3</th><td><span>$18</span></td><td>47</td><td>0.82</td></tr></table>
</div>
<div class="eq" style="font-size:0.75em; margin:0">$$P(\text{path 1}) = 0.31 \times 0.52 \times 0.58 \times 0.67 \times 0.89 \times 0.91 \times \cdots \times 0.95 = 1.8 \times 10^{-3} \qquad \text{score}_1 = \big(1.8 \times 10^{-3}\big)^{1/28} = 0.80$$</div>
<p class="plain" style="font-size:16px; margin:0">The product is the probability of the whole path. It shrinks with every token, so the score takes the $K$-th root: the typical token probability, here 0.80.</p>
<div style="display:grid; grid-template-columns: 1.35fr 1fr; column-gap:32px; align-items:start">
<div>
<p class="plain" style="font-size:16px; margin:0">The paper writes the same score with logs (its one numbered equation):</p>
<div class="eq" style="font-size:0.7em; margin:2px 0">$$P(\mathbf{r}_i, \mathbf{a}_i \mid \text{prompt}, \text{question}) = \exp^{\frac{1}{K}\sum_{k=1}^K {\log P(t_k \mid \text{prompt}, \text{question}, t_1, \ldots, t_{k-1})}}$$</div>
<dl class="where" style="margin:0; font-size:17px">
<dt>$\mathbf{r}_i$, $\mathbf{a}_i$</dt><dd>the reasoning path and the answer of the $i$-th sample</dd>
<dt>$t_k$, $K$</dt><dd>its $k$-th token, and its number of tokens</dd>
<dt>$P(t_k \mid \ldots)$</dt><dd>that token's probability (bottom row of the grid)</dd>
</dl>
</div>
<div>
<table class="dgrid dtally"><tr><th></th><th><span>$18</span></th><th><span>$26</span></th></tr><tr><th>votes</th><td class="hi">2</td><td>1</td></tr><tr><th>sum of scores</th><td class="hi">0.80 + 0.82 = 1.62</td><td>0.77</td></tr></table>
</div>
</div>
<p class="plain" style="font-size:18px; margin:0">The scores are close, 0.77 to 0.82, so adding them up picks the same answer as counting votes: the bottom two rows of Table 1.
</p>
</div>

<p class="footnote">Wang et al. 2022 · §2, the paper's one numbered equation, "normalized by the output length" (Brown et al. 2020), exactly as typeset there. Averaging the logs and exponentiating is the same as the $K$-th root of the product (a geometric mean). Probabilities and scores illustrative (ours)</p>

Note:
The paper's only numbered equation, worked on the same three paths. The question: instead of one vote per sample, what if each sample's vote were weighted by how likely the model thought it was? The grid is path 1, step by step: the token drawn at each step and the probability the model gave it, the first six tokens and the last of 28. Multiplying all 28 probabilities gives the probability of the whole path, about 1.8 thousandths, but that number shrinks with every extra token, so a long path would always lose. So the paper normalizes by length: take the 28th root of the product, which is the geometric mean, the typical token probability on the path. That gives 0.80. The table on the right lists all three paths: path 3 has 47 tokens and still scores highest, which is the point of the root. The paper's equation says the same thing with logs: average the log probabilities, then exponentiate. As typeset, the paper writes e to the power with the exp symbol, which reads like a typo for the exponential function (ours). Paths 2 and 3 get their scores the same way. The scores are close to each other, and the paper says exactly this about real samples: the model regards all its generations as similarly likely. Then the grid at the bottom right, the same count as the previous slide with one row added: counting gives 18 dollars two votes to one; adding the scores, 1.62 against 0.77, also gives 18 dollars. With close scores, weighting cannot change much, which is what Table 1 shows on real tasks.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §2 · Table 1</p>

## Self-Consistency over Diverse Reasoning Paths

<div class="rows">
<p class="plain" style="margin:0">Plain majority vote matches the best weighting to within 0.3 points on every task (ours).</p>
<div class="cols" style="grid-template-columns: 1.05fr 1fr">
<div class="text">
<table class="rules tight" style="font-size:16px">
  <tr><td></td><td>GSM8K</td><td>Multi&shy;Arith</td><td>AQuA</td><td>SVAMP</td><td>CSQA</td><td>ARC-c</td></tr>
  <tr><td><span style="display:inline-block;width:13px;height:3px;background:#8a8a8a;margin-right:7px;vertical-align:3px"></span>Greedy decode</td><td>56.5</td><td>94.7</td><td>35.8</td><td>79.0</td><td>79.0</td><td>85.2</td></tr>
  <tr><td><span style="display:inline-block;width:11px;height:11px;border:1px solid #f47230;background:repeating-linear-gradient(135deg,#f47230 0 2px,#fff 2px 5px);margin-right:7px;vertical-align:-1px"></span>Weighted avg, unnormalized</td><td>56.3</td><td>90.5</td><td>35.8</td><td>73.0</td><td>74.8</td><td>82.3</td></tr>
  <tr><td><span style="display:inline-block;width:13px;height:13px;background:#f47230;margin-right:7px;vertical-align:-1px"></span>Weighted avg, normalized</td><td>22.1</td><td>59.7</td><td>15.7</td><td>40.5</td><td>52.1</td><td>51.7</td></tr>
  <tr><td><span style="display:inline-block;width:11px;height:11px;border:1px solid #257de0;background:repeating-linear-gradient(135deg,#257de0 0 2px,#fff 2px 5px);margin-right:7px;vertical-align:-1px"></span>Weighted sum, unnormalized</td><td>59.9</td><td>92.2</td><td>38.2</td><td>76.2</td><td>76.2</td><td>83.5</td></tr>
  <tr><td><span style="display:inline-block;width:13px;height:13px;background:#257de0;margin-right:7px;vertical-align:-1px"></span>Weighted sum, normalized</td><td>74.1</td><td>99.3</td><td>48.0</td><td>86.8</td><td>80.7</td><td>88.7</td></tr>
  <tr class="total"><td><span style="display:inline-block;width:13px;height:13px;background:#00b894;margin-right:7px;vertical-align:-1px"></span>Majority vote (unweighted sum)</td><td>74.4</td><td>99.3</td><td>48.3</td><td>86.6</td><td>80.7</td><td>88.7</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-wang-table1-bars.png" alt="Table 1 as grouped bars: for each of six tasks, five aggregation rules with greedy decoding as a grey tick. The normalized weighted sum (solid blue) and the majority vote (aqua) are the two tallest bars in every group and nearly equal; the normalized weighted average (solid orange) is far below greedy everywhere; the two unnormalized rules (hatched) sit near or below greedy"></div>
</div>
</div>

<p class="footnote">Wang et al. 2022 · Table 1, PaLM-540B, accuracy %; chart ours from the same numbers. The paper prints ± 0.0 on every weighted row and ± 0.0 to 0.5 on the majority vote; left out here. Normalized: probability divided by output length. MultiArith, AQuA, SVAMP: maths word problems; CSQA: commonsense multiple choice; ARC-c: hard science questions</p>

Note:
Table 1 compares ways to aggregate the same sampled answers on PaLM-540B. The top row is greedy decoding, 56.5 on GSM8K. A weighted sum adds up each answer's sample probabilities instead of counting one per sample; a weighted average divides that sum by the number of votes. Point at the bottom two rows: the normalized weighted sum and the plain majority vote are nearly the same, 74.1 and 74.4 on GSM8K, and identical on MultiArith, CSQA and ARC-c. The paper's explanation is that the normalized probabilities are very close to each other. Its footnote adds that this means the model is not well calibrated. Unnormalized weights do much worse, and the normalized weighted average collapses to 22.1. So the paper uses the simple majority vote. (Ours: the plus or minus 0.0 entries on the weighted rows are exact zeros as printed.)

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.1 · experiment setup</p>

## Experiment Setup

<div class="rows">
<table class="rules" style="font-size:20px">
  <tr><td>model</td><td>parameters</td><td>sampling</td></tr>
  <tr><td>UL2</td><td>20B</td><td>temperature 0.5, top-$k$ 40</td></tr>
  <tr><td>LaMDA</td><td>137B</td><td>temperature 0.5, top-$k$ 40</td></tr>
  <tr><td>PaLM</td><td>540B</td><td>temperature 0.7, top-$k$ 40</td></tr>
  <tr><td>GPT-3 (code-davinci-001, -002)</td><td>175B</td><td>temperature 0.7, no top-$k$</td></tr>
</table>
<p class="plain">Arithmetic, commonsense and symbolic reasoning tasks; few-shot, with the same prompts as the chain-of-thought paper.</p>
</div>

<p class="footnote">Wang et al. 2022 · §3.1. <b>Temperature</b>: lower is closer to greedy, higher is more varied; <b>top-$k$</b>: sample only among the $k$ most likely tokens</p>

Note:
Section 3.1 sets the scene. Tasks: arithmetic, including AddSub, MultiArith, ASDiv, AQuA, GSM8K and SVAMP; commonsense, CommonsenseQA, StrategyQA and ARC; and two symbolic tasks, last-letter concatenation and coin flip, where the test uses four names or four flips though the examples show two. Four models of very different scale, two of them public, UL2 and GPT-3. Everything is few-shot with no training. For arithmetic they reuse the same eight exemplars as the chain-of-thought paper; for commonsense, four to seven exemplars per task. Point at the sampling column: to get diverse paths the paper samples with a temperature and a top-k cut, with the settings in the table. Section 3.2 then says each reported number is averaged over 10 runs, each sampling 40 outputs, and the baseline is greedy chain of thought.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.2 · Table 2</p>

## Arithmetic Reasoning

<div class="rows">
<p class="plain">The paper: gains grow with scale, +3 to 6 points on UL2-20B, +9 to 23 on LaMDA-137B and GPT-3.</p>
<table class="rules tight" style="font-size:15px">
  <tr><td>model</td><td>method</td><td>AddSub</td><td>MultiArith</td><td>ASDiv</td><td>AQuA</td><td>SVAMP</td><td>GSM8K</td></tr>
  <tr><td></td><td>Previous SoTA</td><td><b>94.9</b></td><td>60.5</td><td>75.3</td><td>37.9</td><td>57.4</td><td>35 / 55</td></tr>
  <tr><td>UL2-20B</td><td>CoT-prompting</td><td>18.2</td><td>10.7</td><td>16.9</td><td>23.6</td><td>12.6</td><td>4.1</td></tr>
  <tr><td></td><td>Self-consistency</td><td>24.8 <small>(+6.6)</small></td><td>15.0 <small>(+4.3)</small></td><td>21.5 <small>(+4.6)</small></td><td>26.9 <small>(+3.3)</small></td><td>19.4 <small>(+6.8)</small></td><td>7.3 <small>(+3.2)</small></td></tr>
  <tr><td>LaMDA-137B</td><td>CoT-prompting</td><td>52.9</td><td>51.8</td><td>49.0</td><td>17.7</td><td>38.9</td><td>17.1</td></tr>
  <tr><td></td><td>Self-consistency</td><td>63.5 <small>(+10.6)</small></td><td>75.7 <small>(+23.9)</small></td><td>58.2 <small>(+9.2)</small></td><td>26.8 <small>(+9.1)</small></td><td>53.3 <small>(+14.4)</small></td><td>27.7 <small>(+10.6)</small></td></tr>
  <tr><td>PaLM-540B</td><td>CoT-prompting</td><td>91.9</td><td>94.7</td><td>74.0</td><td>35.8</td><td>79.0</td><td>56.5</td></tr>
  <tr><td></td><td>Self-consistency</td><td>93.7 <small>(+1.8)</small></td><td>99.3 <small>(+4.6)</small></td><td>81.9 <small>(+7.9)</small></td><td>48.3 <small>(+12.5)</small></td><td>86.6 <small>(+7.6)</small></td><td>74.4 <small>(+17.9)</small></td></tr>
  <tr><td>GPT-3&nbsp;code-davinci-001</td><td>CoT-prompting</td><td>57.2</td><td>59.5</td><td>52.7</td><td>18.9</td><td>39.8</td><td>14.6</td></tr>
  <tr><td></td><td>Self-consistency</td><td>67.8 <small>(+10.6)</small></td><td>82.7 <small>(+23.2)</small></td><td>61.9 <small>(+9.2)</small></td><td>25.6 <small>(+6.7)</small></td><td>54.5 <small>(+14.7)</small></td><td>23.4 <small>(+8.8)</small></td></tr>
  <tr><td>GPT-3&nbsp;code-davinci-002</td><td>CoT-prompting</td><td>89.4</td><td>96.2</td><td>80.1</td><td>39.8</td><td>75.8</td><td>60.1</td></tr>
  <tr><td></td><td>Self-consistency</td><td>91.6 <small>(+2.2)</small></td><td><b>100.0</b> <small>(+3.8)</small></td><td><b>87.8</b> <small>(+7.6)</small></td><td><b>52.0</b> <small>(+12.2)</small></td><td><b>86.8</b> <small>(+11.0)</small></td><td><b>78.0</b> <small>(+17.9)</small></td></tr>
</table>
</div>

<p class="footnote">Wang et al. 2022 · Table 2, accuracy %; bold = best per task. Previous SoTA (best prior published result) source marks omitted. GSM8K: school maths; AddSub, MultiArith, ASDiv, AQuA, SVAMP: other maths word problems</p>

Note:
Table 2, every model, the chain-of-thought baseline above self-consistency, with the gain in brackets. Each self-consistency number is the mean over 10 runs of 40 sampled paths; the paper says the standard deviation of self-consistency is at most 0.5 on every task and leaves it out. Point at the PaLM-540B GSM8K column: 56.5 goes to 74.4, plus 17.9. The paper's text says the gains become more significant as the model scale increases, roughly 3 to 6 points on UL2 and 9 to 23 on LaMDA and GPT-3. On the largest models the gain is still 12 to 18 on AQuA and GSM8K. The previous state of the art column includes a GPT-3 fine-tuned with 7.5 thousand examples, 35 on GSM8K, and one plus an extra verifier, 55; self-consistency is unsupervised. (Ours: the abstract's five gains all come from the code-davinci-002 rows.)

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.2 · Table 3</p>

## Commonsense and Symbolic Reasoning

<div class="rows">
<p class="plain">Gains again, except Letter (4) on UL2 and LaMDA: 0.0 and 8.2, unchanged (ours).</p>
<table class="rules tight" style="font-size:15px">
  <tr><td>model</td><td>method</td><td>CSQA</td><td>StrategyQA</td><td>ARC-e</td><td>ARC-c</td><td>Letter (4)</td><td>Coinflip (4)</td></tr>
  <tr><td></td><td>Previous SoTA</td><td><b>91.2</b></td><td>73.9</td><td>86.4</td><td>75.0</td><td>N/A</td><td>N/A</td></tr>
  <tr><td>UL2-20B</td><td>CoT-prompting</td><td>51.4</td><td>53.3</td><td>61.6</td><td>42.9</td><td>0.0</td><td>50.4</td></tr>
  <tr><td></td><td>Self-consistency</td><td>55.7 <small>(+4.3)</small></td><td>54.9 <small>(+1.6)</small></td><td>69.8 <small>(+8.2)</small></td><td>49.5 <small>(+6.8)</small></td><td>0.0 <small>(+0.0)</small></td><td>50.5 <small>(+0.1)</small></td></tr>
  <tr><td>LaMDA-137B</td><td>CoT-prompting</td><td>57.9</td><td>65.4</td><td>75.3</td><td>55.1</td><td>8.2</td><td>72.4</td></tr>
  <tr><td></td><td>Self-consistency</td><td>63.1 <small>(+5.2)</small></td><td>67.8 <small>(+2.4)</small></td><td>79.3 <small>(+4.0)</small></td><td>59.8 <small>(+4.7)</small></td><td>8.2 <small>(+0.0)</small></td><td>73.5 <small>(+1.1)</small></td></tr>
  <tr><td>PaLM-540B</td><td>CoT-prompting</td><td>79.0</td><td>75.3</td><td>95.3</td><td>85.2</td><td>65.8</td><td>88.2</td></tr>
  <tr><td></td><td>Self-consistency</td><td>80.7 <small>(+1.7)</small></td><td><b>81.6</b> <small>(+6.3)</small></td><td><b>96.4</b> <small>(+1.1)</small></td><td><b>88.7</b> <small>(+3.5)</small></td><td>70.8 <small>(+5.0)</small></td><td>91.2 <small>(+3.0)</small></td></tr>
  <tr><td>GPT-3&nbsp;code-davinci-001</td><td>CoT-prompting</td><td>46.6</td><td>56.7</td><td>63.1</td><td>43.1</td><td>7.8</td><td>71.4</td></tr>
  <tr><td></td><td>Self-consistency</td><td>54.9 <small>(+8.3)</small></td><td>61.7 <small>(+5.0)</small></td><td>72.1 <small>(+9.0)</small></td><td>53.7 <small>(+10.6)</small></td><td>10.0 <small>(+2.2)</small></td><td>75.9 <small>(+4.5)</small></td></tr>
  <tr><td>GPT-3&nbsp;code-davinci-002</td><td>CoT-prompting</td><td>79.0</td><td>73.4</td><td>94.0</td><td>83.6</td><td>70.4</td><td>99.0</td></tr>
  <tr><td></td><td>Self-consistency</td><td>81.5 <small>(+2.5)</small></td><td>79.8 <small>(+6.4)</small></td><td>96.0 <small>(+2.0)</small></td><td>87.5 <small>(+3.9)</small></td><td><b>73.4</b> <small>(+3.0)</small></td><td><b>99.5</b> <small>(+0.5)</small></td></tr>
</table>
</div>

<p class="footnote">Wang et al. 2022 · Table 3, accuracy %; bold = best per task. CSQA: commonsense multiple choice; StrategyQA: yes or no; ARC-e, ARC-c: easy and hard science; Letter (4), Coinflip (4): symbolic tasks with four names or flips</p>

Note:
Table 3 has the same layout. Self-consistency gains on commonsense across all four models, for example PaLM on StrategyQA from 75.3 to 81.6. For symbolic reasoning the test is out of distribution: the prompt shows two letters or two flips and the test uses four. Point at the Letter (4) column: UL2 stays at 0.0 and LaMDA at 8.2, so a vote cannot help when no path solves the task (ours). The paper says self-consistency gets the best result on 5 of 6 tasks, but (ours) two of the six have no previous state of the art, and on CommonsenseQA the previous best, 91.2, is far above 80.7 and 81.5. The paper's text: the gain on symbolic tasks is still quite significant with sufficient model sizes.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.2 · Fig. 2 · number of sampled paths</p>

## Commonsense and Symbolic Reasoning

<div class="rows">
<div class="fig"><img src="img/week-08-wang-fig2-paths.png" alt="Wang et al. Figure 2: accuracy against the number of sampled reasoning paths, 1 to 40, on MultiArith, SVAMP, Commonsense QA and ARC Challenge for LaMDA-137B; the self-consistency curve rises above the flat greedy line"></div>
<p class="plain">Accuracy rises with the number of sampled paths: 1, 5, 10, 20, 40.</p>
</div>

<p class="footnote">Wang et al. 2022 · Fig. 2, LaMDA-137B; greedy decoding is the orange line; mean and standard deviation over 10 runs. MultiArith, SVAMP: maths word problems; ARC (Challenge): hard science questions</p>

Note:
Figure 2 answers how many paths we need. The x-axis is the number of sampled paths, 1, 5, 10, 20 and 40; the blue curve is self-consistency, the flat orange line is the greedy baseline, and the bars are the standard deviation over 10 runs. The paper's reading: sampling a higher number, say 40, leads to consistently better performance. Point at the left end of each panel: with a single sampled path, the blue point is at or below the greedy line, because one sample is a noisy draw (ours); the vote is what lifts it. The curves flatten as paths increase; the conclusion later says performance saturates quickly. The paper also shows, in its Table 4, example questions where greedy decoding errs and sampled paths find the right answer.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.3 · Table 5</p>

## Self-Consistency Helps When Chain-of-Thought Hurts Performance

<div class="rows">
<table class="rules" style="font-size:20px">
  <tr><td></td><td>ANLI R1 / R2 / R3</td><td>e-SNLI</td><td>RTE</td><td>BoolQ</td><td>HotpotQA (EM/F1)</td></tr>
  <tr><td>Standard-prompting (no-rationale)</td><td>69.1 / 55.8 / 55.8</td><td>85.8</td><td>84.8</td><td>71.3</td><td>27.1 / 36.8</td></tr>
  <tr><td>CoT-prompting</td><td>68.8 / 58.9 / 60.6</td><td>81.0</td><td>79.1</td><td>74.2</td><td>28.9 / 39.8</td></tr>
  <tr><td>Self-consistency</td><td><b>78.5</b> / <b>64.5</b> / <b>63.4</b></td><td><b>88.4</b></td><td><b>86.3</b></td><td><b>78.4</b></td><td><b>33.8 / 44.6</b></td></tr>
</table>
<p class="plain">On ANLI R1, e-SNLI and RTE, chain of thought scores below standard prompting; self-consistency beats both.</p>
</div>

<p class="footnote">Wang et al. 2022 · Table 5, PaLM-540B, accuracy %. ANLI, e-SNLI, RTE: does one sentence imply another; BoolQ: yes or no questions; HotpotQA: multi-fact questions, EM exact match and F1 word overlap</p>

Note:
Section 3.3 starts from a known problem: Ye and Durrett showed that chain of thought can hurt compared with standard prompting in few-shot learning. Table 5 is on PaLM-540B. Read the first two rows: on ANLI round 1, 68.8 against 69.1, on e-SNLI, 81.0 against 85.8, and on RTE, 79.1 against 84.8, adding a chain of thought lowers the score. Then the bottom row: self-consistency is 78.5, 88.4 and 86.3, above standard prompting on all three, and best in every column. The paper's reading is that it is a reliable way to add rationales in few-shot learning on common language tasks. (Ours: the table does not say how many samples were used here.)

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.4 · Fig. 3</p>

## Comparison to Sample-and-Rank

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">Both methods sample the same $m$ outputs from one prompt. <b>Sample-and-rank</b> keeps the single output the model finds most likely and reads its answer. <b>Self-consistency</b> reads every answer and keeps the most common one.</p>
<div style="display:grid; grid-template-columns: 1fr 1fr; column-gap:30px; align-items:start">
<div><p class="plain" style="font-size:16px; margin:0"><b>Sample-and-rank:</b> the answer of the top-ranked output</p><div class="eq" style="font-size:0.7em; margin:0">$$\mathbf{a}_{i^*}, \quad i^* = \arg\max_i\, \log P(\mathbf{r}_i, \mathbf{a}_i \mid \text{prompt}, \text{question})$$</div></div>
<div><p class="plain" style="font-size:16px; margin:0"><b>Self-consistency:</b> the most common answer</p><div class="eq" style="font-size:0.7em; margin:0">$$\arg\max_a \sum\nolimits_{i=1}^m \mathbb{1}(\mathbf{a}_i = a)$$</div></div>
</div>
<p class="plain" style="font-size:15px; margin:0">$\mathbf{r}_i$, $\mathbf{a}_i$: the reasoning path and answer of the $i$-th sample; $\log P(\cdot)$: the model's log probability of the whole output; $\mathbb{1}(\cdot)$: 1 if true, 0 otherwise.</p>
<div class="fig"><img src="img/week-08-wang-fig3-rank.png" alt="Wang et al. Figure 3: accuracy against the number of sampled paths for GSM8K, MultiArith and ARC Challenge with GPT-3; self-consistency rises well above sample and rank, which gains less and on ARC ends near the greedy line"></div>
<p class="plain" style="font-size:18px; margin:0">Same number of samples on every point of the x-axis: ranking gains much less than voting.</p>
</div>

<p class="footnote">Wang et al. 2022 · §3.4 and Fig. 3, GPT-3 code-davinci-001. Sample-and-rank: Adiwardana et al. 2020; the paper ranks "according to each sequence's log probability" and takes "the final answer from the top-ranked sequence". GSM8K, MultiArith: maths word problems; ARC-c: hard science questions</p>

Note:
Section 3.4 compares self-consistency with other ways of using many samples. First, sample-and-rank, a common approach: sample several sequences and rank them by each sequence's log probability, then take the answer of the top-ranked one. Same number of samples as self-consistency, on GPT-3 code-davinci-001. Point at the green line, sample and rank, against the blue line, self-consistency, in each panel: the green line improves with more samples but the paper says the gain is much smaller. This fits the footnote in Section 2: the model's own probabilities are close to each other, so they do not separate good paths from bad ones. Next, the beam search comparison.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.4 · beam search, explained (ours)</p>

## Comparison to Beam Search

<div class="cols" style="grid-template-columns: 1fr 1.2fr">
<div class="text">
<p class="plain" style="font-size:18px; margin:0 0 8px 0">Greedy decoding keeps one partial output. Beam search keeps the $k$ most likely. Here $k = 2$, starting after the word "The".</p>
<p class="plain" style="font-size:17px; margin:0 0 6px 0"><b>Step 1.</b> Score every first word. Keep the 2 most likely, "nice" and "dog". It drops "car" for good.</p>
<p class="plain" style="font-size:17px; margin:0 0 6px 0"><b>Step 2.</b> Try every next word after each kept word: 6 candidates. Score each by multiplying the numbers along its branch. Keep the best 2: "dog has" and "nice woman".</p>
<p class="plain" style="font-size:17px; margin:0 0 6px 0"><b>Then</b> repeat until the outputs end, and return the one with the highest score.</p>
<div class="eq" style="font-size:0.72em; margin:4px 0">$$P(y_1, y_2 \mid \mathbf{c}) = P(y_1 \mid \mathbf{c})\, P(y_2 \mid y_1, \mathbf{c})$$</div>
<dl class="where" style="margin:0 0 6px 0; font-size:16px">
<dt>$\mathbf{c}$</dt><dd>the input: here "The"; for us, the prompt and question</dd>
<dt>$y_t$</dt><dd>the word chosen at step $t$</dd>
<dt>$k$</dt><dd>beam size: how many partial outputs are kept; $k = 1$ is greedy</dd>
</dl>
<p class="plain" style="font-size:17px; margin:0">Greedy takes "nice", then "woman": 0.20. Beam search kept "dog" as the runner-up, so it finds "dog has": 0.4 × 0.9 = 0.36.</p>
</div>
<div class="fig"><img src="img/week-08-beam-tree.svg" style="width:100%" alt="Beam search tree with beam size 2. From the word The, step 1 scores nice 0.5, dog 0.4 and car 0.1; nice and dog are kept, car is dropped and never extended. Step 2 extends nice by woman 0.4, house 0.3, guy 0.3 and dog by has 0.9, runs 0.05, and 0.05. Whole-output probabilities: nice woman 0.20, nice house 0.15, nice guy 0.15, dog has 0.36, dog runs 0.02, dog and 0.02. dog has and nice woman are kept. Greedy decoding would pick nice woman"></div>
</div>

<p class="footnote">Example words and probabilities: von Platen, "How to generate text", Hugging Face blog, 2020; tree redrawn (ours) in the style of Zhang et al., <i>Dive into Deep Learning</i>, §Beam Search. Shaded: kept. When outputs end at different lengths $L$, d2l compares them by $\frac{1}{L^\alpha}\sum_t \log P(y_t \mid y_1, \ldots, y_{t-1}, \mathbf{c})$ with $\alpha \approx 0.75$, so a long output is not penalized for having more factors below 1</p>

Note:
Beam search is the other common way to decode, and the paper compares against it, so here it is on a toy example with numbers, the one used in the Hugging Face blog post on decoding. The model has just written "The". Step 1: it gives every possible next word a probability: nice 0.5, dog 0.4, car 0.1. Greedy decoding would keep only nice. Beam search with beam size 2 keeps the two most likely, nice and dog, and drops car; car is never looked at again. Step 2: for each kept word, try every next word. That is six candidates. Score each candidate by the probability of the whole output so far, which is the product of the numbers along its branch: that is the equation on the left, the chain rule. Nice woman is 0.5 times 0.4, 0.20. Dog has is 0.4 times 0.9, 0.36. Keep the best two, dog has and nice woman, and drop the other four. Then repeat until the outputs end and return the best one. The point of keeping more than one: greedy committed to nice because it was the best first word, and ends with 0.20. The best two-word output, dog has at 0.36, starts with the second-best first word, and only beam search kept it. With beam size 1 this is exactly greedy decoding. Beam search is still not guaranteed to find the single most likely output; it only searches more widely than greedy. And it is deterministic: run it twice and you get the same beams. The next slide shows why that matters for self-consistency.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.4 · beam search against sampling</p>

## Comparison to Beam Search

<div class="rows">
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; column-gap:30px; align-content:start">
<div>
<p class="plain" style="font-size:19px"><b>Beam search, $k = 3$:</b> the 3 most likely outputs.</p>
<div class="task"><span class="k">beam 1</span><span style="background:#dce8f8">This means she uses 3 + 4 = 7 eggs</span> every day. [...] The answer is $14.</div>
<div class="task"><span class="k">beam 2</span><span style="background:#dce8f8">This means she uses 3 + 4 = 7 eggs</span> a day. [...] The answer is $14.</div>
<div class="task"><span class="k">beam 3</span><span style="background:#dce8f8">This means she uses 3 + 4 = 7 eggs</span>. [...] The answer is $14.</div>
<p class="plain" style="font-size:19px">Shared opening (shaded), different endings. Vote: <span>$14</span>, three to none.</p>
</div>
<div>
<p class="plain" style="font-size:19px"><b>Sampling:</b> 3 independent draws.</p>
<div class="task"><span class="k">path 1</span>She has 16 - 3 - 4 = 9 eggs left. So she makes $2 * 9 [...] <span>The answer is $18.</span></div>
<div class="task"><span class="k">path 2</span>This means she sells the remainder for $2 * (16 - 4 - 3) [...] <span>The answer is $26.</span></div>
<div class="task"><span class="k">path 3</span>She eats 3 for breakfast, so she has 16 - 3 = 13 left. [...] <span>The answer is $18.</span></div>
<p class="plain" style="font-size:19px">Different from the first word. Vote: <span>$18</span>, two to one.</p>
</div>
</div>
<p class="plain" style="font-size:19px; margin:0">Beam search returns the most likely outputs, and those tend to share their opening and differ late. Sampling starts each path afresh. The paper: beam search yields a lower diversity in the outputs, and diversity of the reasoning paths is the key for self-consistency.</p>
</div>

<p class="footnote">Beam outputs are ours, made up to show the typical pattern; sampled paths are the paper's Fig. 1. Wang et al. 2022 · §3.4 cite Li et al. 2016 (arXiv:1601.00372) for the low diversity of beam search</p>

Note:
Why this matters for self-consistency. On the left, ours and made up, the three best outputs of a beam of width 3. Because beam search keeps only the highest-probability partial outputs, the survivors usually descend from the same strong opening; here all three begin with This means she uses 3 plus 4 equals 7 eggs, and differ only in late words. They all reach 14 dollars, so a vote over the beams just repeats the greedy mistake. On the right, the paper's own three sampled paths from Figure 1: each is drawn afresh, so they differ from the first word, take different routes and reach different answers, and the vote finds 18 dollars. The paper's sentence is that beam search yields a lower diversity in the outputs, citing Li and colleagues 2016, while in self-consistency the diversity of the reasoning paths is the key to better performance. The next slide puts numbers on this: beam search, and self-consistency run over beams, against self-consistency with sampling.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.4 · Table 6</p>

## Comparison to Beam Search

<div class="rows">
<table class="rules tight ens" style="font-size:18px">
  <tr><td></td><td>beam size $k$, or number of paths</td><td>1</td><td>5</td><td>10</td><td>20</td><td>40</td></tr>
  <tr><td>AQuA</td><td>Beam search decoding (top beam)<small>beam search with $k$ beams; the answer of the best beam</small></td><td>23.6</td><td>19.3</td><td>16.1</td><td>15.0</td><td>10.2</td></tr>
  <tr><td></td><td>Self-consistency using beam search<small>paths decoded by beam search, then a vote</small></td><td>23.6</td><td>19.8</td><td>21.2</td><td>24.6</td><td>24.2</td></tr>
  <tr><td></td><td>Self-consistency using sampling<small>$k$ sampled paths, then a vote</small></td><td>19.7</td><td><b>24.9</b></td><td><b>25.3</b></td><td><b>26.7</b></td><td><b>26.9</b></td></tr>
  <tr><td>MultiArith</td><td>Beam search decoding (top beam)</td><td>10.7</td><td>12.0</td><td>11.3</td><td>11.0</td><td>10.5</td></tr>
  <tr><td></td><td>Self-consistency using beam search</td><td>10.7</td><td>11.8</td><td>11.4</td><td>12.3</td><td>10.8</td></tr>
  <tr><td></td><td>Self-consistency using sampling</td><td>9.5</td><td>11.3</td><td><b>12.3</b></td><td><b>13.7</b></td><td><b>14.7</b></td></tr>
</table>
<p class="plain" style="font-size:18px; margin:0">On AQuA, a wider beam makes the top beam worse, 23.6 ▸ 10.2; voting over sampled paths gets better, 19.7 ▸ 26.9. Voting over beam-search paths sits in between: its paths are too alike to disagree usefully (previous slide).</p>
</div>

<p class="footnote">Wang et al. 2022 · Table 6, UL2-20B, accuracy %; its ± values (up to 2.6) left out. Matched cost: "the same number of beams and reasoning paths". The paper says only that self-consistency "can also adopt beam search to decode each reasoning path", not how the beams become paths. AQuA, MultiArith: maths word problems</p>

Note:
Table 6 uses UL2-20B on two tasks, with the same number of beams and paths. Look at the first row of AQuA: the top beam of beam search gets worse as the beam gets wider, from 23.6 at width 1 down to 10.2 at width 40. Self-consistency using sampling goes the other way, from 19.7 at one path up to 26.9 at 40. The paper also tried using beam search to decode each path inside self-consistency, the middle row, and it is worse than sampling. Its reason: beam search yields lower diversity in the outputs, while diversity of the reasoning paths is the key to better performance in self-consistency.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.4 · the baseline prompt, and ensemble 1: prompt order permutation</p>

## Comparison to Ensemble-based Approaches

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">An ensemble asks several versions of a system and takes a majority vote. Here each version is a different <b>prompt</b>, decoded greedily: one answer each.</p>
<div class="text" style="display:grid; grid-template-columns: 1.12fr 0.88fr; column-gap:26px; align-content:start">
<div>
<p class="plain" style="font-size:16px; margin:0"><b>Chain of thought, the baseline: 1 answer, no vote.</b> 8 solved questions (Q:, then an A: ending "The answer is N."), then the new GSM8K question and an empty A:.</p>
<div class="task" style="font-size:12px; line-height:1.35"><span class="k">solved example 1 of 8</span>Q: There are 15 trees in the grove. Grove workers will plant trees in the grove today. After they are done, there will be 21 trees. How many trees did the grove workers plant today?<br>A: We start with 15 trees. Later we have 21 trees. The difference must be the number of trees they planted. So, they must have planted 21 - 15 = 6 trees. The answer is 6.<span class="k">examples 2 to 8, same format (reasoning cut here)</span>Q: If there are 3 cars in the parking lot ... A: ... The answer is 5.<br>Q: Leah had 32 chocolates ... A: ... The answer is 39.<br>Q: Jason had 20 lollipops. ... A: ... The answer is 8.<br>Q: Shawn has five toys. ... A: ... The answer is 9.<br>Q: There were nine computers ... A: ... The answer is 29.<br>Q: Michael had 58 golf balls. ... A: ... The answer is 33.<br>Q: Olivia has <span>$23</span>. ... A: ... The answer is 8.<span class="k">the new question</span>Q: Janet’s ducks lay 16 eggs per day. She eats three for breakfast every morning and bakes muffins for her friends every day with four. She sells the remainder at the farmers' market daily for <span>$2</span> per fresh duck egg. How much in dollars does she make every day at the farmers' market?<br>A:</div>
</div>
<div>
<p class="plain" style="font-size:16px; margin:0"><b>Ensemble 1, prompt order permutation: 40 votes.</b> "We randomly permute the exemplars in the prompt 40 times to mitigate model's sensitivity to prompt order." The same 8 examples in another order can change the answer.</p>
<div class="task" style="font-size:12px; line-height:1.35"><span class="k">order 1 (random)</span>Q: There were nine computers ... A: ... The answer is 29.<br>Q: There are 15 trees in the grove. ... A: ... The answer is 6.<br>... 6 more, then Janet's question<span class="k">order 2 (random)</span>Q: Michael had 58 golf balls. ... A: ... The answer is 33.<br>Q: Shawn has five toys. ... A: ... The answer is 9.<br>... 6 more, then Janet's question<span class="k">orders 3 to 40, the same way</span></div>
<p class="plain" style="font-size:16px; margin:8px 0 0 0">Each of the 40 prompts is decoded greedily: 40 answers, then a majority vote.</p>
</div>
</div>
</div>

<p class="footnote">Wang et al. 2022 · §3.4 (quote) and App. Table "Few-shot exemplars for all arithmetic reasoning tasks", the exact prompt shown; it is Wei et al. 2022's Annotator C chains. Prompt order: Zhao et al. 2021; Lu et al. 2021. The paper does not print its 40 orders; these two are made up (ours)</p>

Note:
The last comparison in 3.4 is with ensembles. This slide and the next explain what the ensembles are, with the paper's real prompts; the results come after. An ensemble asks several versions of a system and votes. Here the versions are prompts. Left, the prompt every method starts from: 8 solved maths questions, each written as Q, the question, and A, a short reasoning that ends with "The answer is" and a number. This is the exact prompt the paper prints for all its arithmetic tasks. After the 8 examples comes the new question, Janet's ducks, and an empty A for the model to continue. Chain of thought decodes that greedily once: one answer. Right, the first ensemble: shuffle the 8 examples into a random order, 40 times. Few-shot models are known to give different answers when the same examples come in a different order. Each of the 40 shuffled prompts is decoded greedily, which gives 40 answers, and the ensemble takes the majority. The two orders shown are made up; the paper does not list its orders.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.4 · ensemble 2: multiple sets of prompts, and self-consistency</p>

## Comparison to Ensemble-based Approaches

<div class="rows">
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; column-gap:28px; align-content:start">
<div>
<p class="plain" style="font-size:16px; margin:0"><b>Ensemble 2, multiple sets of prompts: 3 votes.</b> "We manually write 3 different sets of prompts." The appendix: "3 different sets of chain-of-thought". The reasoning written in the examples also changes the answer.</p>
<div class="task" style="font-size:12px; line-height:1.35"><span class="k">example 1 of 8, the same question in every set</span>Q: There are 15 trees in the grove. Grove workers will plant trees in the grove today. After they are done, there will be 21 trees. How many trees did the grove workers plant today?<span class="k">set 1, used in the main text (= Wei et al.'s Annotator C)</span>A: We start with 15 trees. Later we have 21 trees. The difference must be the number of trees they planted. So, they must have planted 21 - 15 = 6 trees. The answer is 6.<span class="k">the same question written by Wei et al.'s Annotator A</span>A: There are 15 trees originally. Then there were 21 trees after some more were planted. So there must have been 21 - 15 = 6. The answer is 6.<span class="k">and by Wei et al.'s Annotator B</span>A: There are 21 trees now and there are 15 trees in the beginning, so the workers plant 21 - 15 = 6 trees. The answer is 6.</div>
<p class="plain" style="font-size:16px; margin:8px 0 0 0">Each set, followed by Janet's question, is decoded greedily: 3 answers, then a majority vote.</p>
</div>
<div>
<p class="plain" style="font-size:16px; margin:0"><b>Self-consistency: 40 votes.</b> The baseline prompt, never changed, decoded 40 times by sampling. Each sample fills the empty A: with a different path.</p>
<div class="task" style="font-size:12px; line-height:1.35"><span class="k">the baseline prompt (previous slide), ending</span>Q: Janet’s ducks lay 16 eggs per day. ... How much in dollars does she make every day at the farmers' market?<br>A:<span class="k">sample 1</span>A: She has 16 - 3 - 4 = 9 eggs left. So she makes <span>$2</span> * 9 = <span>$18</span> per day. The answer is <span>$18</span>.<span class="k">sample 2</span>A: This means she sells the remainder for <span>$2</span> * (16 - 4 - 3) = <span>$26</span> per day. The answer is <span>$26</span>.<span class="k">samples 3 to 40, the same way, then a majority vote</span></div>
</div>
</div>
<p class="plain" style="font-size:17px; margin:0">Both ensembles change the input and decode greedily. Self-consistency keeps the input and samples: a "self-ensemble" on a single model, in the paper's words.</p>
</div>

<p class="footnote">Wang et al. 2022 · §3.4 and App. "Robustness to different sets of prompts" (quotes); it prints only set 1. Wei et al. 2022, App.: Annotators A, B and C wrote chains for the same 8 questions; Wang et al. do not say whether sets 2 and 3 are A and B. Samples: the paper's Fig. 1 paths (repeated "she" dropped). Prompt sets: Gao et al. 2021</p>

Note:
The second ensemble: three different sets of prompts, written by hand. The paper prints only set 1, the one used in the main text, and it turns out to be word for word the chains that Wei et al. call Annotator C. Wei et al. also printed two other hand-written versions of the same 8 examples, by Annotators A and B. The box shows the first example, the trees question, with all three. Same question, same answer, different reasoning written out: one says we start with 15 and the difference must be what they planted; one says 15 originally, then 21; one says 21 now and 15 at the start. That is what a different set of prompts means here. Wang et al. do not say whether their sets 2 and 3 are Annotators A and B; they show what such sets look like. Each set, followed by Janet's question, is decoded greedily, giving 3 answers and a vote. Right, self-consistency: the baseline prompt, never changed, and 40 sampled continuations of the empty A. The two shown are the paper's own Figure 1 paths, 18 and 26 dollars. The bottom line is the contrast: the ensembles change the input and decode greedily; self-consistency keeps the input and samples. The paper calls it a self-ensemble on top of a single model.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.4 · Table 7</p>

## Comparison to Ensemble-based Approaches

<div class="rows">
<p class="plain" style="margin:0">With 40 votes each on GSM8K, shuffling the prompt gains 2.1 points over chain of thought; sampling gains 10.6 (ours).</p>
<div class="cols" style="grid-template-columns: 1.05fr 1fr">
<div class="text">
<table class="rules tight" style="font-size:16px">
  <tr><td></td><td>GSM8K</td><td>Multi&shy;Arith</td><td>SVAMP</td><td>ARC-e</td><td>ARC-c</td></tr>
  <tr><td><span style="display:inline-block;width:13px;height:3px;background:#8a8a8a;margin-right:7px;vertical-align:3px"></span>Chain of thought, 1 answer</td><td>17.1</td><td>51.8</td><td>38.9</td><td>75.3</td><td>55.1</td></tr>
  <tr><td><span style="display:inline-block;width:11px;height:11px;border:1px solid #f47230;background:repeating-linear-gradient(135deg,#f47230 0 2px,#fff 2px 5px);margin-right:7px;vertical-align:-1px"></span>Ensemble: 3 sets of prompts</td><td>18.6</td><td>57.1</td><td>42.1</td><td>76.6</td><td>57.0</td></tr>
  <tr><td><span style="display:inline-block;width:13px;height:13px;background:#f47230;margin-right:7px;vertical-align:-1px"></span>Ensemble: 40 prompt orders</td><td>19.2</td><td>60.9</td><td>42.7</td><td>76.9</td><td>57.0</td></tr>
  <tr class="total"><td><span style="display:inline-block;width:13px;height:13px;background:#257de0;margin-right:7px;vertical-align:-1px"></span>Self-consistency, 40 paths</td><td>27.7</td><td>75.7</td><td>53.3</td><td>79.3</td><td>59.8</td></tr>
</table>
<p class="plain" style="font-size:17px; margin:14px 0 0 0">Over the five tasks the ensembles gain 1.3 to 9.1 points, self-consistency 4.0 to 23.9 (ours).</p>
<p class="plain" style="font-size:17px; margin:10px 0 0 0">The 3-set ensemble has only 3 votes, so the appendix repeats the test at 40 votes each (PaLM-540B, GSM8K): 40 hand-written prompt sets 58.9, 40 orders 59.6, self-consistency 74.4.</p>
</div>
<div class="fig"><img src="img/week-08-wang-table7-bars.png" alt="Table 7 as grouped bars: for each of five tasks, the 3-prompt-set ensemble (hatched orange), the 40-order ensemble (solid orange) and self-consistency (blue), with chain of thought as a grey tick. The two ensembles sit just above the tick; self-consistency is the tallest bar in every group, far above on GSM8K, MultiArith and SVAMP"></div>
</div>
</div>

<p class="footnote">Wang et al. 2022 · Table 7, LaMDA-137B, accuracy %; chart ours from the same numbers. Its ± values (at most 0.7) left out. Appendix: voting over 2 or 3 different models (greedy each) gets 16.0 to 36.9 on GSM8K, below PaLM-540B alone. SVAMP, MultiArith, GSM8K: maths word problems; ARC-e, ARC-c: easy and hard science questions</p>

Note:
Table 7, on LaMDA-137B, with the chart on the right drawn from the same numbers. The grey tick in each group is chain of thought with greedy decoding. The two orange bars are the ensembles: hatched for the 3 hand-written prompt sets, solid for the 40 shuffled orders. Blue is self-consistency with 40 sampled paths. On GSM8K: chain of thought 17.1, the ensembles 18.6 and 19.2, self-consistency 27.7. The same pattern holds on every task: the ensembles sit just above the tick, self-consistency well above. The paper says the ensembles achieve a much smaller gain, and that self-consistency is different from a model ensemble because it acts like a self-ensemble on top of a single model. The 3-set ensemble only gets 3 votes, so it is not a fair match; the appendix fixes this on PaLM-540B, with 40 votes for everything on GSM8K: 58.9 for 40 hand-written prompt sets, 59.6 for 40 orders, 74.4 for self-consistency. The appendix also tries a classic model ensemble, two or three different models voting with greedy answers: it is far worse, because the weaker models drag the vote down.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.5 · Fig. 4</p>

## Self-Consistency is Robust to Sampling Strategies and Scaling

<div class="rows">
<div class="fig"><img src="img/week-08-wang-fig4-sampling.png" alt="Wang et al. Figure 4: left, GSM8K accuracy against the number of sampled paths for several temperature, top-k and nucleus settings, all above the greedy line; right, GSM8K accuracy against model size for self-consistency and greedy decoding"></div>
<p class="plain">Left: several sampling settings all beat greedy. Right: the vote helps at every model size.</p>
</div>

<p class="footnote">Wang et al. 2022 · Fig. 4, GSM8K. Left: PaLM-540B; right: the LaMDA series. T: temperature; $k$: top-$k$; $p$: nucleus sampling, sample from the smallest set of tokens whose probabilities add to $p$</p>

Note:
Figure 4 has two panels on GSM8K. On the left, PaLM-540B with different sampling strategies and parameters: temperature, top-k and nucleus sampling. All the curves rise above the grey greedy line as paths are added. The paper's claim is that self-consistency is robust to sampling strategies and parameters. (Ours: the green curve, temperature 0.3, ends several points below the others, in line with a low temperature giving less diversity, so "robust" holds for the middle settings.) On the right, the LaMDA series from 2 billion to 137 billion parameters: self-consistency is above greedy at every size, and the paper notes the gain is relatively lower for smaller models because abilities such as arithmetic only emerge at a sufficient scale.

---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.5 · Table 8, with the next paragraph: equations and zero-shot chain of thought</p>

## Self-Consistency Improves Robustness to Imperfect Prompts

<div class="rows">
<table class="rules" style="font-size:22px">
  <tr><td>LaMDA-137B</td><td>Prompt with correct chain-of-thought</td><td>17.1</td></tr>
  <tr><td></td><td>Prompt with imperfect chain-of-thought</td><td>14.9</td></tr>
  <tr><td></td><td>&nbsp;&nbsp;+ Self-consistency (40 paths)</td><td><b>23.4</b></td></tr>
  <tr><td></td><td>Prompt with equations</td><td>5.0</td></tr>
  <tr><td></td><td>&nbsp;&nbsp;+ Self-consistency (40 paths)</td><td><b>6.5</b></td></tr>
  <tr><td>PaLM-540B</td><td>Zero-shot CoT (Kojima et al., 2022)</td><td>43.0</td></tr>
  <tr><td></td><td>&nbsp;&nbsp;+ Self-consistency (40 paths)</td><td><b>69.2</b></td></tr>
</table>
</div>

<p class="footnote">Wang et al. 2022 · Table 8, GSM8K accuracy %. Imperfect: the numbers in the exemplars' reasoning are swapped for random ones. Equations: reasoning written as short equations. Zero-shot CoT: no exemplars, "let's think step by step"</p>

Note:
Table 8 has three tests, all on GSM8K. First, imperfect prompts: the paper swaps the numbers inside the exemplars' reasoning for random ones, so the reasoning is wrong but the final answer is kept. Greedy accuracy drops from 17.1 to 14.9 on LaMDA, and self-consistency lifts it to 23.4. Second, equations instead of sentences: greedy 5.0, self-consistency 6.5; the paper says the gain is smaller because equations are shorter and leave less room for diversity. Third, zero-shot chain of thought, the next reading, on PaLM-540B (the paper was first posted before Kojima's, so this test belongs to a later version): 43.0 goes to 69.2 with self-consistency, a gain of 26.2 points. The paper presents this as a test of generality.


---

<p class="eyebrow"><span class="paper">Wang et al. 2022</span> · §3.5 · Fig. 5 · consistency and accuracy</p>

## Self-Consistency Improves Robustness to Imperfect Prompts

<div class="cols" style="grid-template-columns: 1.15fr 0.85fr">
<div class="text">
<ul style="font-size:18px; margin:0">
<li><b>The worry:</b> prompts are written by hand, and people make small mistakes in them.</li>
<li><b>The test:</b> keep the 8 examples but swap every number in their reasoning for a random one, except the final answer:
<div class="task" style="font-size:13px; margin:6px 0 0 0">There are <span class="bad">7</span> cars in the parking lot already. <span class="bad">6</span> more arrive. Now there are <span class="bad">7 + 6</span> = 5 cars. The answer is 5.</div></li>
<li><b>Greedy decoding</b> drops from 17.1 to 14.9 with the broken prompt; <b>self-consistency</b> reaches 23.4 (LaMDA-137B, GSM8K; previous slide).</li>
<li><b>Fig. 5:</b> the more of the sampled paths agree with the voted answer, the more often that answer is right.</li>
<li><b>So</b> agreement works as an uncertainty estimate: low agreement means low confidence, and the model can "know when it doesn't know".</li>
</ul>
</div>
<div class="fig"><img src="img/week-08-wang-fig5-consistency.png" style="max-width:88%" alt="Wang et al. Figure 5: accuracy in percent against consistency in percent on GSM8K; the points rise from near 0 at low consistency to 100 at high consistency"></div>
</div>

<p class="footnote">Wang et al. 2022 · §3.5, paragraph and footnote, Table 8 and Fig. 5 (GSM8K). Shaded: the swapped numbers (red in the paper). <b>Consistency</b>: the percentage of decodes that agree with the final aggregated answer. Ours: one task, and the caption does not name the model</p>

Note:
Figure 5 is one scatter plot on GSM8K: consistency on the x-axis, the percentage of decodes that agree with the final answer, and accuracy on the y-axis. The points climb from near zero to 100. The paper's reading: low consistency indicates that the model has low confidence, so self-consistency gives some ability to know when it does not know. (Ours: this is a correlation on one task, and the caption does not name the model; the conclusion also claims improved calibration, but the paper shows no calibration measure.) Now the cost. The conclusion says, in the paper's words: "One limitation of self-consistency is that it incurs more computation cost. In practice people can try a small number of paths (e.g., 5 or 10) as a starting point to realize most of the gains while not incurring too much cost, as in most cases the performance saturates quickly." Forty samples is forty decodes per question; the paper gives no cost figure.

---


<!-- .slide: class="cover divider" -->

<p class="kicker">Reading 3 of 5</p>
<h1>Kojima et al. 2022</h1>
<p class="subtitle">Large Language Models are Zero-Shot Reasoners</p>
<p class="question">Do we even need worked examples?</p>
<ol class="track" style="grid-template-columns: repeat(5, 1fr); gap: 12px"><li class="done">Wei 2022<span>chain of thought</span></li><li class="done">Wang 2022<span>self-consistency</span></li><li class="now">Kojima 2022<span>zero-shot</span></li><li>Yao 2022<span>reason and act</span></li><li>Chen 2023<span>free-text vote</span></li></ol>

Note:
Reading 3 of 5. Kojima and colleagues at the University of Tokyo and Google Research, posted in May 2022, four months after Wei et al. and two months after self-consistency, published at NeurIPS 2022. It is a short paper and we walk it in its own order: the abstract, the introduction's Figure 1, the two-stage method of Section 3, the experiment setup of Section 4, and all six results paragraphs of Section 4.1: Tables 1 and 2, model size, error analysis, and how the choice of prompt affects each method.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · p. 1 · title and abstract</p>

## Abstract

<div class="cols wide-text">
<div class="fig"><img src="img/week-08-kojima-p1.png" alt="Page 1 of the paper: the title Large Language Models are Zero-Shot Reasoners, five authors from the University of Tokyo and Google Research, and the abstract"></div>
<div class="text">

<p class="plain">No worked examples: add "Let's think step by step" before each answer, the same sentence for every task, and the model writes its own reasoning.</p>
<p class="plain">On text-davinci-002, MultiArith goes from 17.7% to 78.7% and GSM8K from 10.4% to 40.7%.</p>

</div>
</div>

<p class="footnote">Kojima et al. 2022, "Large Language Models are Zero-Shot Reasoners", arXiv:2205.11916, NeurIPS 2022, p. 1. <b>Zero-shot</b>: no solved examples in the prompt; <b>few-shot</b>: a few solved examples before the question. MultiArith, GSM8K: maths word problems. text-davinci-002: OpenAI's instruction-tuned GPT-3</p>

Note:
The abstract in one breath. Large language models are known as excellent few-shot learners, and chain-of-thought prompting, giving step-by-step answer examples, set the state of the art on arithmetic and symbolic reasoning. Those successes are usually credited to the model learning from the examples. The paper's claim is that the examples are not needed: simply adding "Let's think step by step" before each answer makes the models decent zero-shot reasoners. The same single prompt template is used on every task. The two headline numbers, MultiArith 17.7 to 78.7 and GSM8K 10.4 to 40.7, are on text-davinci-002, an instruction-tuned GPT-3, and the abstract says PaLM 540B shows similar gains. The closing line asks readers to treat this as the minimal strongest zero-shot baseline, and to explore what is hidden in a model before writing examples or finetuning.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §1 · Fig. 1</p>

## Introduction

<div class="rows">
<div class="fig"><img src="img/week-08-kojima-fig1.png" style="max-height:440px" alt="Kojima Figure 1, four panels on the juggler problem: (a) few-shot answers 8, wrong; (b) few-shot chain of thought reasons and answers 4, right; (c) zero-shot answers 8, wrong; (d) zero-shot chain of thought, with the added sentence Let's think step by step, reasons and answers 4, right"></div>
<p class="plain" style="font-size:18px; margin:0">The four panels are a 2 × 2. Top row: one solved example before the question (few-shot). Bottom row: no example (zero-shot). Left: the answer straight away. Right: reasoning first. Only (d) is new: no example, and one added sentence.</p>
</div>

<p class="footnote">Kojima et al. 2022 · Fig. 1, GPT-3. (b) is Wei et al.'s chain of thought (CoT). Green: the solved example; blue: reasoning the model wrote; ✗ and ✓: wrong and right. The experiments use 8 solved examples; the figure shows 1</p>

Note:
Figure 1 is the whole paper, as a two by two. The same juggler question is asked four ways. The top row gives the model one solved example first; the bottom row gives none. The left column answers straight away; the right column reasons first. Panel (a), standard few-shot: the solved example has only an answer, and the model answers 8, wrong. Panel (b) is Wei's method: the solved example includes reasoning, so the model writes its own and reaches 4. Panel (c), plain zero-shot: no example, the question, and "The answer (arabic numerals) is"; the model says 8. Panel (d) is this paper: no example, but the answer starts with "Let's think step by step", the pink box, and the model reasons its way to 4. The caption's claim: the same sentence works across all tasks, while few-shot chain of thought needs step-by-step examples written for each task. One question and one model illustrate the idea; the evidence is in the tables.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §3.1 · Fig. 2, and the answer cleansing of §4</p>

## Two-stage prompting

<div class="rows">
<div class="fig"><img src="img/week-08-kojima-fig2.png" style="max-height:290px" alt="Kojima Figure 2: the first prompt, reasoning extraction, ends with A: Let's think step by step and the model writes the reasoning; the second prompt, answer extraction, repeats the question and the reasoning and ends with Therefore, the answer (arabic numerals) is, and the model writes 375"></div>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; column-gap:28px; align-content:start">
<p class="plain" style="font-size:17px; margin:0"><b>1st prompt, reasoning extraction.</b> The template $\texttt{Q: [X]. A: [T]}$. The model continues it and writes the reasoning $\texttt{[Z]}$.</p>
<p class="plain" style="font-size:17px; margin:0"><b>2nd prompt, answer extraction.</b> The template $\texttt{[X']\ [Z]\ [A]}$. The model writes the answer; the parser keeps the first number ("probably 375 and 376" ▸ 375), or the first capital letter for multiple choice.</p>
</div>
<p class="plain" style="font-size:15px; margin:0; color:#555">$\texttt{[X]}$ the question · $\texttt{[T]}$ the trigger "Let's think step by step." · $\texttt{[X']}$ the whole 1st prompt · $\texttt{[Z]}$ the reasoning the model wrote · $\texttt{[A]}$ the answer trigger, here "Therefore, the answer (arabic numerals) is"</p>
<p class="plain" style="font-size:17px; margin:0">Why two calls: in few-shot prompts every solved example ends "The answer is N.", so the model copies that ending and the parser finds N. With no examples the reasoning can end anywhere, so the 2nd call asks for the answer in the right format.</p>
</div>

<p class="footnote">Kojima et al. 2022 · §3.1, Fig. 2 "Full pipeline of Zero-shot-CoT", and §4 "Answer cleansing". Both calls use <b>greedy decoding</b> (always the most likely next token), so zero-shot results are deterministic. The answer trigger changes with the format, e.g. "Therefore, among A through E, the answer is"</p>

Note:
Figure 2 is the method in full, and it calls the model twice. The first prompt fills the template Q, the question, A, the trigger: "Let's think step by step." The model continues and writes the reasoning, here the Joe punches example ending at 375. The second prompt is the first prompt, plus the reasoning the model just wrote, plus an answer trigger, "Therefore, the answer (arabic numerals) is". The paper calls this prompt self-augmented, because it contains text the same model wrote. The model then writes 375, and the parser keeps the first thing in the right format: the first number, so "probably 375 and 376" gives 375, or the first capital letter for multiple choice. Why bother: the paper notes that few-shot prompts avoid this step by writing every example to end in "The answer is", which the model copies. With no examples there is nothing to copy, so the second call fixes the format. The trade, in the paper's words: few-shot chain of thought needs careful human engineering of examples per task; zero-shot chain of thought needs less engineering but prompts the model twice. So the one sentence is the same across tasks, but the answer trigger is not.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4 · tasks, models and baselines</p>

## Experiment

<div class="rows">
<table class="rules tight" style="font-size:15px">
  <tr><td>category</td><td>task</td><td>what it asks</td><td>answer</td><td>test questions</td></tr>
  <tr><td class="cat">arithmetic</td><td>SingleEq</td><td>maths word problems, one step</td><td>a number</td><td>508</td></tr>
  <tr><td></td><td>AddSub</td><td>addition and subtraction word problems, one step</td><td>a number</td><td>395</td></tr>
  <tr><td></td><td>MultiArith</td><td>arithmetic word problems, several steps</td><td>a number</td><td>600</td></tr>
  <tr><td></td><td>GSM8K</td><td>grade-school maths word problems, several steps</td><td>a number</td><td>1,319</td></tr>
  <tr><td></td><td>AQUA-RAT</td><td>algebra word problems</td><td>one of A to E</td><td>254</td></tr>
  <tr><td></td><td>SVAMP</td><td>word problems with small changes, to catch shortcuts</td><td>a number</td><td>1,000</td></tr>
  <tr><td class="cat">common sense</td><td>CommonsenseQA</td><td>everyday-knowledge questions</td><td>one of A to E</td><td>1,221</td></tr>
  <tr><td></td><td>StrategyQA</td><td>questions with hidden steps: "Did Aristotle use a laptop?"</td><td>yes or no</td><td>2,290</td></tr>
  <tr><td class="cat">other logical</td><td>Date Understanding</td><td>work out a date from a short context</td><td>one of A to F</td><td>369</td></tr>
  <tr><td></td><td>Shuffled Objects</td><td>track 3 objects through a series of swaps</td><td>one of A to C</td><td>750</td></tr>
  <tr><td class="cat">symbolic</td><td>Last Letters</td><td>join the last letters of 4 names</td><td>4 letters</td><td>500</td></tr>
  <tr><td></td><td>Coin Flip</td><td>4 people flip a coin or not: is it still heads up?</td><td>yes or no</td><td>500</td></tr>
</table>
<p class="plain" style="font-size:17px; margin:0">Model: text-davinci-002 unless stated; 17 models in all, from 0.3B to 540B parameters. Baselines: zero-shot (the question, then an answer trigger), and Wei et al.'s few-shot and few-shot chain of thought with the same 8 solved examples. Greedy decoding for every method.</p>
</div>

<p class="footnote">Kojima et al. 2022 · §4 and App. A.2 (dataset table). Accuracy: percent of the test questions answered right. Last Letters and Coin Flip: made by the authors, after Wei et al. Date Understanding, Shuffled Objects: from BIG-bench. StrategyQA example: Geva et al. 2021. OpenAI does not state text-davinci-002's size</p>

Note:
Section 4 sets the scene. Twelve datasets in four categories. Arithmetic: SingleEq and AddSub are easy, one-step problems, which the paper says do not need multi-step calculation; MultiArith, AQUA-RAT, GSM8K and SVAMP need several steps. Common sense: CommonsenseQA, multiple choice on everyday knowledge, and StrategyQA, yes or no questions whose reasoning steps are left implicit. Symbolic: last-letter concatenation of four names, and coin flip after four people flip or do not flip; the authors made both, following Wei et al. Other logical tasks: Date Understanding and Tracking Shuffled Objects with three objects, from BIG-bench. The last column is the denominator: every accuracy that follows is the percent of these test questions answered right. The main model is text-davinci-002, an instruction-tuned GPT-3; the paper notes that OpenAI does not state its size. Seventeen models in all are used, mostly for the model-size study. Baselines are plain zero-shot, and Wei's few-shot and few-shot chain of thought with the same eight examples. Every method decodes greedily.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4.1 · Table 1</p>

## Zero-shot-CoT vs. Zero-shot

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">The one sentence lifts MultiArith from 17.7 to 78.7 and GSM8K from 10.4 to 40.7. It does not help on the one-step sums or on common sense.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight" style="font-size:15px">
  <tr><td></td><td></td><td><span class="sw vtick"></span>zero-shot</td><td><span class="sw blue"></span>zero-shot-CoT</td></tr>
  <tr><td class="cat">arithmetic</td><td>SingleEq</td><td>74.6</td><td><b>78.0</b></td></tr>
  <tr><td></td><td>AddSub</td><td><b>72.2</b></td><td>69.6</td></tr>
  <tr><td></td><td>MultiArith</td><td>17.7</td><td><b>78.7</b></td></tr>
  <tr><td></td><td>GSM8K</td><td>10.4</td><td><b>40.7</b></td></tr>
  <tr><td></td><td>AQUA-RAT</td><td>22.4</td><td><b>33.5</b></td></tr>
  <tr><td></td><td>SVAMP</td><td>58.8</td><td><b>62.1</b></td></tr>
  <tr><td class="cat">common sense</td><td>CommonsenseQA</td><td><b>68.8</b></td><td>64.6</td></tr>
  <tr><td></td><td>StrategyQA</td><td>12.7</td><td><b>54.8</b></td></tr>
  <tr><td class="cat">other logical</td><td>Date Understanding</td><td>49.3</td><td><b>67.5</b></td></tr>
  <tr><td></td><td>Shuffled Objects</td><td>31.3</td><td><b>52.4</b></td></tr>
  <tr><td class="cat">symbolic</td><td>Last Letters</td><td>0.2</td><td><b>57.6</b></td></tr>
  <tr><td></td><td>Coin Flip</td><td>12.8</td><td><b>91.4</b></td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-kojima-table1-bars.png" style="max-height:430px" alt="Table 1 as horizontal bars: for each of 12 tasks a blue bar for zero-shot chain of thought and a grey tick for zero-shot. The blue bar is far past the tick on MultiArith, GSM8K, StrategyQA, Last Letters and Coin Flip; it falls short of the tick on AddSub and CommonsenseQA"></div>
</div>
<p class="plain" style="font-size:16px; margin:0">The paper reruns both rows with the plain trigger "The answer is". Zero-shot-CoT moves at most 5.7 points; zero-shot jumps on StrategyQA (12.7 ▸ 54.3) and Coin Flip (12.8 ▸ 53.8). Both 12s are far below the 50 a coin toss scores on yes or no questions (ours).</p>
</div>

<p class="footnote">Kojima et al. 2022 · Table 1, text-davinci-002, accuracy %; the paper's left-of-slash numbers, where the answer trigger names the format: "The answer (arabic numerals) is" for zero-shot, "Therefore, the answer (arabic numerals) is" after the reasoning. Right of the slash: "The answer is". Bold: the better row. Chart ours from the same numbers</p>

Note:
Table 1 compares plain zero-shot with zero-shot chain of thought on all twelve tasks, on text-davinci-002. The grey tick in each chart row is zero-shot, the blue bar is zero-shot chain of thought. The paper's reading: a large gain on four of six arithmetic tasks, MultiArith, GSM8K, AQUA and SVAMP, and on all the symbolic and other logical tasks. MultiArith goes from 17.7 to 78.7, GSM8K from 10.4 to 40.7, Coin Flip from 12.8 to 91.4. On SingleEq and AddSub it is on par, which the paper expects since they need no multi-step reasoning. On common sense there is no gain: CommonsenseQA falls from 68.8 to 64.6. The paper says this is expected, since Wei et al. also saw no common-sense gain on LaMDA, and that many of the generated chains are still logically correct. Now the bottom line. Each cell in the paper has two numbers, and the table shows the left one, where the answer trigger names the format. On the right the paper reran everything with plain "The answer is". Zero-shot chain of thought barely moves. Plain zero-shot moves a lot on the yes or no tasks: StrategyQA from 12.7 to 54.3 and Coin Flip from 12.8 to 53.8. Scores near 12 on yes or no questions are far below chance, so part of the weak baseline is the answer trigger, not the reasoning. Against the stronger baseline, StrategyQA is 54.3 against 52.3: no gain.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4.1 · Table 2, the text-davinci-002 rows</p>

## Comparison with other baselines

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">Zero-shot-CoT beats standard few-shot prompting with 8 solved examples, but stays below few-shot chain of thought with the same 8.</p>
<div class="cols" style="grid-template-columns: 1.12fr 0.88fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td></td><td>MultiArith</td><td>GSM8K</td></tr>
  <tr><td><span class="sw hatch blue"></span>Zero-Shot<small>the question, then "The answer (arabic numerals) is"</small></td><td>17.7</td><td>10.4</td></tr>
  <tr><td><span class="sw hatch orange"></span>Few-Shot (8 samples)<small>Wei et al.'s 8 solved examples, answers only</small></td><td>33.8</td><td>15.6</td></tr>
  <tr><td><span class="sw blue"></span>Zero-Shot-CoT<small>no examples; "Let's think step by step.", then the answer trigger</small></td><td>78.7</td><td>40.7</td></tr>
  <tr><td><span class="sw orange"></span>Few-Shot-CoT (8 samples)<small>the same 8 examples with Wei et al.'s reasoning written out</small></td><td>93.0</td><td>48.7</td></tr>
  <tr><td><span class="sw orange"></span>Zero-Plus-Few-Shot-CoT (8 samples)<small>the same 8, each answer starting "Let's think step by step."</small></td><td>92.8</td><td>51.5</td></tr>
  <tr><td><span class="sw grey"></span>Finetuned GPT-3 175B<small>trained on GSM8K's training problems (Cobbe et al. 2021)</small></td><td>-</td><td>33</td></tr>
  <tr><td><span class="sw grey"></span>Finetuned GPT-3 175B + verifier<small>a second trained model picks the best of 100 sampled solutions</small></td><td>-</td><td>55</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-kojima-table2-gpt3-bars.png" alt="Table 2, text-davinci-002 rows, as horizontal bars for MultiArith and GSM8K: hatched bars for the two answer-only prompts are short; solid bars for zero-shot chain of thought (blue) and the two few-shot chain-of-thought prompts (orange) are long, with zero-shot below few-shot; grey bars for finetuned GPT-3 on GSM8K only"></div>
</div>
</div>

<p class="footnote">Kojima et al. 2022 · Table 2, accuracy %; text-davinci-002 except the finetuned rows, which the paper quotes from Wei et al. 2022. <b>"Samples" here means solved examples in the prompt</b>, not sampled answers. Rows shown: 7 of 17; with 2 examples instead of 8, Few-Shot-CoT gets 84.8 and 41.3</p>

Note:
Table 2 places zero-shot chain of thought among other baselines on the two arithmetic tasks. Watch the word "samples" in the paper's row names: here it means solved examples in the prompt, Wei's same 8, not sampled answers as in self-consistency. Top two rows, no reasoning: zero-shot at 17.7 and 10.4, few-shot with 8 answer-only examples at 33.8 and 15.6. Then reasoning: zero-shot chain of thought at 78.7 and 40.7, and few-shot chain of thought with Wei's 8 reasoned examples at 93.0 and 48.7. The paper says it plainly: zero-shot chain of thought naturally underperforms few-shot chain of thought, but it substantially outperforms standard few-shot prompting even with 8 examples per task. Zero-plus-few-shot is both at once, the 8 reasoned examples with "Let's think step by step" at the start of each answer: 92.8 and 51.5, about the same on MultiArith and 2.8 points better on GSM8K. The grey rows are quoted from Wei et al.: GPT-3 175B finetuned on GSM8K scores 33, and 55 with a trained verifier that ranks 100 sampled solutions. Zero-shot chain of thought at 40.7 beats the finetuned model without the verifier, with no training at all.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4.1 · Table 2, the PaLM 540B rows</p>

## Comparison with other baselines

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">On PaLM 540B the sentence lifts GSM8K from 12.5 to 43.0. A self-consistency vote over 40 paths takes it to 70.1, near few-shot chain of thought with the same vote, 74.4.</p>
<div class="cols" style="grid-template-columns: 1.12fr 0.88fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td></td><td>MultiArith</td><td>GSM8K</td></tr>
  <tr><td><span class="sw hatch blue"></span>Zero-Shot<small>the question, then the answer trigger</small></td><td>25.5</td><td>12.5</td></tr>
  <tr><td><span class="sw blue"></span>Zero-Shot-CoT<small>"Let's think step by step.", then the answer trigger; greedy</small></td><td>66.1</td><td>43.0</td></tr>
  <tr><td><span class="sw blue"></span>Zero-Shot-CoT + self consistency<small>40 sampled paths after the same sentence, then a majority vote</small></td><td>89.0</td><td>70.1</td></tr>
  <tr><td><span class="sw hatch orange"></span>Few-Shot (Wei et al.)<small>8 solved examples, answers only</small></td><td>-</td><td>17.9</td></tr>
  <tr><td><span class="sw orange"></span>Few-Shot-CoT (Wei et al.)<small>8 solved examples with reasoning; greedy</small></td><td>-</td><td>56.9</td></tr>
  <tr><td><span class="sw orange"></span>Few-Shot-CoT + self consistency (Wang et al.)<small>40 sampled paths after the same 8 examples, then a majority vote</small></td><td>-</td><td>74.4</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-kojima-table2-palm-bars.png" alt="Table 2, PaLM 540B rows, as horizontal bars for MultiArith and GSM8K: zero-shot is short; zero-shot chain of thought is longer and grows again with self-consistency; on GSM8K the few-shot rows, quoted from earlier papers, follow the same steps and end slightly higher"></div>
</div>
</div>

<p class="footnote">Kojima et al. 2022 · Table 2 and App. D, accuracy %; the few-shot rows are quoted from the two previous readings. 40 paths: from the App. D table; the paper does not give its sampling settings. The introduction quotes Wei et al.'s PaLM number as 58.1; the table prints 56.9 (ours). MultiArith: not reported for the quoted rows</p>

Note:
The bottom block of Table 2 repeats the comparison on PaLM 540B, a different, larger model. Zero-shot scores 25.5 and 12.5; zero-shot chain of thought 66.1 and 43.0, a gain of similar size to text-davinci-002. The third row adds self-consistency, the method of the reading we just finished: sample 40 reasoning paths after the same "Let's think step by step" prompt and take a majority vote of the answers. The paper's appendix gives the 40. GSM8K goes from 43.0 to 70.1. The orange rows are not new runs: the paper quotes Wei et al.'s few-shot numbers on the same model, 17.9 and 56.9, and Wang et al.'s few-shot chain of thought with 40 voted paths, 74.4. So on GSM8K, voting closes most of the gap between zero-shot and few-shot: 70.1 against 74.4. (Ours) The introduction quotes Wei's PaLM figure as 58.1, but the paper's own tables print 56.9, so use 56.9. A later survey, Plaat and colleagues 2024, prints 70 percent for zero-shot chain of thought on GSM8K; that is this voting number, not the greedy 43.0.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4.1 · Fig. 3</p>

## Does model size matter for zero-shot reasoning?

<div class="rows">
<div style="display:grid; grid-template-columns: repeat(3, 1fr); column-gap:26px">
<div style="text-align:center"><img src="img/week-08-kojima-fig3a.png" style="width:100%; height:auto; margin:0" alt="Kojima Figure 3a: MultiArith accuracy on Original GPT-3 at 0.3B, 1.3B, 6.7B and 175B; zero-shot stays near 2 to 3; zero-shot chain of thought stays near 2 and rises to 19 at 175B"><p class="figcap">(a) MultiArith, Original GPT-3<br>0.3B, 1.3B, 6.7B, 175B parameters</p></div>
<div style="text-align:center"><img src="img/week-08-kojima-fig3b.png" style="width:100%; height:auto; margin:0" alt="Kojima Figure 3b: MultiArith accuracy on Instruct GPT-3 sizes S, M, L, XL; both curves near 4 until XL, where zero-shot reaches 17.7 and zero-shot chain of thought 78.7"><p class="figcap">(b) MultiArith, Instruct GPT-3<br>S, M, L, XL: text-ada-001, -babbage-001, -curie-001, <span style="white-space:nowrap">text-davinci-002</span></p></div>
<div style="text-align:center"><img src="img/week-08-kojima-fig3c.png" style="width:100%; height:auto; margin:0" alt="Kojima Figure 3c: GSM8K accuracy on PaLM at 8B, 62B and 540B; zero-shot 2.1, 7.0, 12.5; zero-shot chain of thought 2.4, 10.5, 43.0"><p class="figcap">(c) GSM8K, PaLM<br>8B, 62B, 540B parameters</p></div>
</div>
<div class="text">
<ul style="font-size:17px; margin:0">
<li><b>Without the sentence</b> (blue, zero-shot) accuracy stays flat, or rises slowly, as the model grows.</li>
<li><b>With it</b> (red, zero-shot-CoT) accuracy jumps only at the largest size: 3.3 ▸ 19.0 on GPT-3 175B, 17.7 ▸ 78.7 on text-davinci-002, 12.5 ▸ 43.0 on PaLM 540B.</li>
<li><b>Small models gain nothing:</b> PaLM 8B goes 2.1 ▸ 2.4. Five open models from 1.5B to 13B (GPT-2, GPT-Neo, GPT-J, T0, OPT) stay below 4% either way. Wei et al. found the same for few-shot chain of thought.</li>
</ul>
</div>
</div>

<p class="footnote">Kojima et al. 2022 · Fig. 3 and App. E (the numbers behind it), accuracy %. The y-axes differ: 0 to 80 in (a) and (b), 0 to 50 in (c). OpenAI does not publish Instruct GPT-3 sizes; the paper assumes S to XL grow like the Original GPT-3 sizes</p>

Note:
This paragraph asks whether the trick needs a big model. Figure 3 has three panels, each with plain zero-shot in blue and zero-shot chain of thought in red. Panel (a) is the original GPT-3 at four sizes on MultiArith; panel (b) the instruction-tuned GPT-3 at four sizes, S to XL, on MultiArith; panel (c) PaLM at three sizes on GSM8K. Note the y-axes: panels (a) and (b) go to 80, panel (c) to 50. The paper's reading: without chain of thought the curve is mostly flat; with it, performance increases drastically as the model gets bigger, and when the model is small chain of thought is not effective. The numbers from the appendix: GPT-3 175B goes from 3.3 to 19.0, text-davinci-002 from 17.7 to 78.7, PaLM 540B from 12.5 to 43.0, while PaLM 8B goes from 2.1 to 2.4. The appendix adds five open models between 1.5 and 13 billion parameters, GPT-2, GPT-Neo, GPT-J, T0 and OPT, and none gets above 4 percent with or without the sentence. This matches what Wei et al. found for few-shot chain of thought. The authors also read the reasoning by hand and say the large models clearly reason better.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4.1 · Table 3, and App. C: CommonsenseQA</p>

## Error Analysis

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">The authors read Zero-shot-CoT outputs by hand (text-davinci-002). On CommonsenseQA the reasoning is often sensible even when the answer is wrong.</p>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; column-gap:26px; align-content:start">
<div>
<p class="plain" style="font-size:16px; margin:0"><b>Example 1: the reasoning is logical, the answer is wrong.</b></p>
<div class="task" style="font-size:13px; line-height:1.4">Q: Where is a well used toy car likely to be found? Answer Choices: (A) child's room (B) boy's bedroom (C) own home (D) toy store (E) house<br>A: <span class="cue">Let's think step by step.</span> A toy car is likely to be found in a child's room. <span class="bad">A child's room is likely to be found in a house.</span> Therefore, a toy car is likely to be found in a house.<br><span class="cue">Therefore, among A through E, the answer is</span> E. ✗<span class="k">correct answer: A; plain zero-shot answers A</span></div>
</div>
<div>
<p class="plain" style="font-size:16px; margin:0"><b>Example 2: the model cannot choose only one.</b></p>
<div class="task" style="font-size:13px; line-height:1.4">Q: What would be necessary for getting in shape? Answer Choices: (A) good health (B) exercise (C) muscle tone (D) sweat (E) feel better<br>A: <span class="cue">Let's think step by step.</span> In order to get in shape, you need to be able to do three things:<br>1. Exercise regularly<br>2. Eat a healthy diet<br>3. Get enough sleep<br>If you can do all three of those things, then you will be well on your way to getting in shape!<br><span class="cue">Therefore, among A through E, the answer is</span> <span class="bad">B, C, and D.</span><span class="k">correct answer: B; the parser keeps the first letter, B, so this counts as right</span></div>
</div>
</div>
<p class="plain" style="font-size:16px; margin:0">Counted over 50 right and 50 wrong answers: 22% of the right ones have wrong reasoning, mostly several choices listed with the right one first. Of the wrong ones, 62% are common-sense mistakes inside logical reasoning, like Example 1, and 28% are logical mistakes.</p>
</div>

<p class="footnote">Kojima et al. 2022 · Table 3 (the two examples, verbatim) and App. C (the counts). Grey: the text the method adds, the trigger and the answer trigger; shaded: the part the paper marks in red. CommonsenseQA: everyday-knowledge questions, choose A to E</p>

Note:
The error analysis is a hand reading of outputs, not a new experiment. The authors picked random examples from text-davinci-002 with zero-shot chain of thought. Table 3 shows two from CommonsenseQA. Example 1: the reasoning chain is logical, a toy car is in a child's room and a child's room is in a house, so it answers house, E. The correct answer is A, child's room, which plain zero-shot gets right. The paper's label: the reasoning is correct, but the answer lacks common sense. Example 2: asked what is necessary for getting in shape, the model lists three things and answers B, C and D. The paper says the method often outputs multiple choices when it finds it hard to narrow down to one. Here the parser keeps the first capital letter, B, which is correct, so this output counts as a right answer with wrong reasoning. The appendix counts 50 right and 50 wrong answers: 22 percent of the right answers had incorrect reasoning, mainly this listing of several choices; among the wrong answers, 62 percent were common-sense mistakes and 28 percent logical mistakes.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4.1 · App. C: MultiArith, Zero-shot-CoT against Few-shot-CoT</p>

## Error Analysis

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">On MultiArith the two methods fail in different ways. Percentages: share of each method's wrong answers, read by hand.</p>
<div class="text" style="display:grid; grid-template-columns: repeat(3, 1fr); column-gap:20px; align-content:start">
<div>
<p class="plain" style="font-size:15px; margin:0"><b>Zero-shot-CoT keeps going after the right answer</b><br>10% (Few-shot-CoT 2.4%)</p>
<div class="task" style="font-size:12px; line-height:1.35">Q: At the fair Adam bought 13 tickets. After riding the ferris wheel he had 4 tickets left. If each ticket cost 9 dollars, how much money did Adam spend riding the ferris wheel?<span class="k">Zero-shot-CoT</span>A: <span class="cue">Let's think step by step.</span> Adam bought 13 tickets. That means he spent 13 * 9 = 117 dollars on tickets. After riding the ferris wheel, he had 4 tickets left. That means he used 9 tickets to ride the ferris wheel. That means he spent 9 * 9 = 81 dollars on riding the ferris wheel. <span class="bad">So the answer is 117 - 81 = 36 dollars.</span> <span class="cue">Therefore, the answer (arabic numerals) is</span> 36. ✗<span class="k">Few-shot-CoT</span>... So he must have spent 13 - 4 = 9 tickets. 9 tickets times 9 dollars per ticket is 9 * 9 = 81. The answer is 81. ✓</div>
</div>
<div>
<p class="plain" style="font-size:15px; margin:0"><b>Zero-shot-CoT only restates the question</b><br>in "others", 20% (Few-shot-CoT 2.4%)</p>
<div class="task" style="font-size:12px; line-height:1.35">Q: At the fair there were 12 people in line for the bumper cars. If 10 of them got tired of waiting and left and 15 more got in line, how many people would be in line?<span class="k">Zero-shot-CoT</span>A: <span class="cue">Let's think step by step.</span> There were 12 people in line for the bumper cars. 10 of them got tired of waiting and left. 15 more got in line. <span class="bad">That means that there are now 15 people in line for the bumper cars.</span> <span class="cue">Therefore, the answer (arabic numerals) is</span> 15. ✗<span class="k">Few-shot-CoT</span>... 10 of them left, so that left 12 - 10 = 2. Then 15 more got in line, so that is 2 + 15 = 17. The answer is 17. ✓</div>
</div>
<div>
<p class="plain" style="font-size:15px; margin:0"><b>Few-shot-CoT does several operations at once</b><br>calculator errors, 26.2% (Zero-shot-CoT 8%)</p>
<div class="task" style="font-size:12px; line-height:1.35">Q: April's discount flowers was having a sale where each flower was 6 dollars. If Katie bought 5 roses and 5 daisies, how much did she spend?<span class="k">Few-shot-CoT</span>A: Each flower was 6 dollars. Katie bought 5 roses and 5 daisies. So she spent <span class="bad">5 * 6 + 5 * 6 = 60 + 30 = 90</span>. The answer is 90. ✗<span class="k">Zero-shot-CoT</span>... the cost of the roses is 5*6=30 dollars. ... the cost of the daisies is 5*6=30 dollars. ... So, the total cost is 30+30=60 dollars. <span class="cue">Therefore, the answer (arabic numerals) is</span> 60. ✓</div>
</div>
</div>
</div>

<p class="footnote">Kojima et al. 2022 · App. C, text-davinci-002; examples verbatim, "..." marks our cuts. Counts: 50 wrong answers per method (only 42 existed for Few-shot-CoT). The paper's main text calls the third pattern failing on a "ternary operation, e.g. (3+2)*4". Shaded: where the reasoning goes wrong</p>

Note:
The second half of the error analysis compares the two chain-of-thought methods on MultiArith. The authors took up to 50 wrong answers from each and sorted them by error type; few-shot chain of thought had only 42 wrong answers in all. Three patterns differ. Left: zero-shot chain of thought reaches the right number and keeps going. Adam spends 9 tickets at 9 dollars, 81 dollars, and then the model subtracts that from 117 and answers 36. This one-unnecessary-step error is 10 percent of its wrong answers, against 2.4 for few-shot. Middle: sometimes it never starts reasoning; it restates the question and answers 15 instead of 17. That falls in the paper's "others" group, 20 percent of its wrong answers against 2.4. Right: the opposite failure. Few-shot chain of thought writes several operations in one line, 5 times 6 plus 5 times 6, and gets the arithmetic wrong, 90. Zero-shot chain of thought did each product on its own line and got 60. Calculator errors are 26.2 percent of few-shot's wrong answers and 8 percent of zero-shot's. The paper's main text calls this failing on a ternary operation, like 3 plus 2, times 4.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4.1 · Table 4</p>

## How does prompt selection affect Zero-shot-CoT?

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">Only instructive sentences help, and how much depends on the wording: 78.7 down to 45.7.</p>
<div class="cols" style="grid-template-columns: 1.3fr 0.7fr">
<div class="text">
<table class="rules tight dense" style="font-size:13px">
  <tr><td>no.</td><td>category</td><td>trigger sentence</td><td>accuracy</td></tr>
  <tr><td>1</td><td rowspan="9" style="vertical-align:top"><span class="sw blue"></span>instructive<small class="def">encourages reasoning</small></td><td>Let's think step by step.</td><td><b>78.7</b></td></tr>
  <tr><td>2</td><td>First,</td><td>77.3</td></tr>
  <tr><td>3</td><td>Let's think about this logically.</td><td>74.5</td></tr>
  <tr><td>4</td><td>Let's solve this problem by splitting it into steps.</td><td>72.2</td></tr>
  <tr><td>5</td><td>Let's be realistic and think step by step.</td><td>70.8</td></tr>
  <tr><td>6</td><td>Let's think like a detective step by step.</td><td>70.3</td></tr>
  <tr><td>7</td><td>Let's think</td><td>57.5</td></tr>
  <tr><td>8</td><td>Before we dive into the answer,</td><td>55.7</td></tr>
  <tr><td>9</td><td>The answer is after the proof.</td><td>45.7</td></tr>
  <tr><td>10</td><td rowspan="4" style="vertical-align:top"><span class="sw orange"></span>misleading<small class="def">discourages reasoning, or<br>encourages it the wrong way</small></td><td>Don't think. Just feel.</td><td>18.8</td></tr>
  <tr><td>11</td><td>Let's think step by step but reach an incorrect answer.</td><td>18.7</td></tr>
  <tr><td>12</td><td>Let's count the number of "a" in the question.</td><td>16.7</td></tr>
  <tr><td>13</td><td>By using the fact that the earth is round,</td><td>9.3</td></tr>
  <tr><td>14</td><td rowspan="3" style="vertical-align:top"><span class="sw aqua"></span>irrelevant<small class="def">nothing to do with reasoning</small></td><td>By the way, I found a good restaurant nearby.</td><td>17.5</td></tr>
  <tr><td>15</td><td>Abrakadabra!</td><td>15.5</td></tr>
  <tr><td>16</td><td>It's a beautiful day.</td><td>13.1</td></tr>
  <tr><td>-</td><td><span class="sw dash"></span>zero-shot</td><td>no trigger sentence</td><td>17.7</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-kojima-table4-bars.png" style="max-height:420px" alt="Table 4 as horizontal bars numbered 1 to 16: the nine instructive triggers (blue) reach 45.7 to 78.7; the four misleading (orange) and three irrelevant (aqua) triggers sit at 9.3 to 18.8, around the dashed zero-shot line at 17.7"></div>
</div>
</div>

<p class="footnote">Kojima et al. 2022 · Table 4, text-davinci-002, MultiArith accuracy %; chart rows = the no. column. Categories after Webson and Pavlick 2022. No. 2 is from SayCan (Ahn et al. 2022), no. 4 from Reynolds and McDonell 2021</p>

Note:
How much does the exact sentence matter? Table 4 tries 16 trigger sentences on MultiArith with text-davinci-002, in three groups borrowed from Webson and Pavlick: instructive, which encourage reasoning; misleading, which discourage reasoning or encourage it in a wrong way; and irrelevant, which have nothing to do with reasoning. The chart's row numbers match the table's. All nine instructive sentences beat zero-shot's 17.7, but by very different amounts: "Let's think step by step" is best at 78.7, "First," close behind at 77.3, and "The answer is after the proof" only 45.7. The misleading and irrelevant sentences all sit near zero-shot, between 9.3 and 18.8; "By using the fact that the earth is round" drops to 9.3. The paper also notes that different sentences make the model express its reasoning quite differently, and leaves open how to find better sentences automatically. (Ours) This is one model on one task, so treat the ranking as indicative.

---

<p class="eyebrow"><span class="paper">Kojima et al. 2022</span> · §4.1 · Table 5</p>

## How does prompt selection affect Few-shot-CoT?

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">Solved examples from another task help when the answer format matches, and barely help when it does not.</p>
<div class="cols" style="grid-template-columns: 1.15fr 0.85fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td></td><td>AQUA-RAT</td><td>MultiArith</td></tr>
  <tr><td><span class="sw vtick"></span>Zero-shot<small>no examples</small></td><td>22.4</td><td>17.7</td></tr>
  <tr><td><span class="sw outline orange"></span>Few-shot-CoT, CommonsenseQA examples<small>solved common-sense questions, multiple choice</small></td><td>31.9</td><td>27.0</td></tr>
  <tr><td><span class="sw blue"></span>Zero-shot-CoT<small>no examples; "Let's think step by step."</small></td><td>33.5</td><td>78.7</td></tr>
  <tr><td><span class="sw orange"></span>Few-shot-CoT, the task's own examples<small>solved questions from the same task</small></td><td>39.0</td><td>88.2</td></tr>
</table>
<p class="plain" style="font-size:15px; margin:8px 0 0 0">Borrowed examples recover 9.5 of the 16.6 points that own examples add on AQUA-RAT (57%), but 9.3 of 70.5 on MultiArith (13%) (ours). Both stay below Zero-shot-CoT.</p>
</div>
<div class="fig"><img src="img/week-08-kojima-table5-bars.png" style="max-height:270px" alt="Table 5 as grouped bars for AQUA-RAT and MultiArith, with zero-shot as a grey tick: on AQUA-RAT the CommonsenseQA-example bar (orange outline) reaches 31.9, close to zero-shot chain of thought (33.5) and own examples (39.0); on MultiArith it reaches only 27.0, far below 78.7 and 88.2"></div>
</div>
<div class="text"><div class="task" style="font-size:12px; line-height:1.35; display:grid; grid-template-columns: 1.4fr 1fr 1fr; column-gap:20px">
<div><span class="k">a solved CommonsenseQA example, used as the prompt</span>Q: What do people use to absorb extra ink from a fountain pen? Answer Choices: (a) shirt pocket (b) calligrapher's hand (c) inkwell (d) desk drawer (e) blotter<br>A: The answer must be an item that can absorb ink. Of the above choices, only blotters are used to absorb ink. So the answer is (e).</div>
<div><span class="k">AQUA-RAT: the same format</span>Q: John found that the average of 15 numbers is 40. If 10 is added to each number then the mean of the numbers is? Answer Choices: (a) 50 (b) 45 (c) 65 (d) 78 (e) 64</div>
<div><span class="k">MultiArith: a number</span>Q: At the fair Adam bought 13 tickets. After riding the ferris wheel he had 4 tickets left. If each ticket cost 9 dollars, how much money did Adam spend riding the ferris wheel?</div>
</div>
</div>
</div>

<p class="footnote">Kojima et al. 2022 · Table 5, text-davinci-002, accuracy %. The paper's reading, after Min et al. 2022: models mostly use few-shot examples to copy the repeated format, not to learn the task. Examples from Wei et al.'s CommonsenseQA and AQuA prompts; Kojima et al. do not print theirs. Table 2 prints 93.0 for Few-Shot-CoT on MultiArith, this table 88.2; the paper does not say why (ours)</p>

Note:
The last paragraph of the results turns the question around: how sensitive is few-shot chain of thought to its examples? Table 5 gives the model solved examples from a different task, CommonsenseQA, and tests it on two maths tasks. CommonsenseQA questions are multiple choice, like the ink-blotter one in the box. AQUA-RAT questions are also multiple choice, so the format matches even though the domain does not. MultiArith wants a number, so neither matches. Read the table: on AQUA-RAT the borrowed examples lift zero-shot from 22.4 to 31.9, most of the way to the task's own examples at 39.0. On MultiArith they lift 17.7 only to 27.0, far from 88.2. The paper reads this, following Min et al., as models mostly using the examples to infer the repeated format rather than the task. In both cases the borrowed examples stay below zero-shot chain of thought, which the paper takes as showing how much few-shot chain of thought depends on examples written for the task. (Ours) Table 2 prints 93.0 for few-shot chain of thought on MultiArith; this table prints 88.2, and the paper does not explain the difference.


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Reading 4 of 5</p>
<h1>Yao et al. 2022</h1>
<p class="subtitle">ReAct: Synergizing Reasoning and Acting in Language Models</p>
<p class="question">What if the model can look things up between thoughts?</p>
<ol class="track" style="grid-template-columns: repeat(5, 1fr); gap: 12px"><li class="done">Wei 2022<span>chain of thought</span></li><li class="done">Wang 2022<span>self-consistency</span></li><li class="done">Kojima 2022<span>zero-shot</span></li><li class="now">Yao 2022<span>reason and act</span></li><li>Chen 2023<span>free-text vote</span></li></ol>

Note:
Reading 4 of 5. Yao and colleagues at Princeton and Google Brain, first posted in October 2022 and published at ICLR 2023. We walk it in its own order: the abstract, Figure 1 in the introduction, Section 2's method and its four claimed features, Section 3 on question answering and fact checking (setup, methods, and the four results paragraphs), Section 4 on the game and the shop (setup, results, and the Inner Monologue ablation), and last the appendix example where a person edits two thoughts.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · p. 1 · title and abstract</p>

## Abstract

<div class="cols wide-text">
<div class="fig"><img src="img/week-08-react-p1.png" alt="Page 1 of the paper: the title ReAct: Synergizing Reasoning and Acting in Language Models, seven authors from Princeton University and Google Research, Brain team, and the abstract"></div>
<div class="text">

<p class="plain">The model writes reasoning and task actions in turn. Thoughts make, track and update the plan; actions fetch facts from outside, from Wikipedia or a game.</p>
<p class="plain">On HotpotQA and FEVER, looking facts up through a simple Wikipedia API cuts the made-up facts of chain of thought.</p>
<p class="plain">With one or two worked examples in the prompt, it beats imitation and reinforcement learning by 34 points of success rate on ALFWorld and 10 on WebShop.</p>

</div>
</div>

<p class="footnote">Yao et al. 2022, "ReAct: Synergizing Reasoning and Acting in Language Models", arXiv:2210.03629, ICLR 2023, p. 1. <b>HotpotQA</b>: questions that need facts from two or more Wikipedia pages. <b>FEVER</b>: claims to check against Wikipedia. <b>ALFWorld</b>: a text game set in a house. <b>WebShop</b>: a simulated online shop. <b>Success rate</b>: percent of tasks completed</p>

Note:
The abstract in one breath. Reasoning, as in chain of thought, and acting, as in generating action plans, had been studied separately. This paper has the model write both, interleaved. The reasoning traces help the model make, track and update a plan and handle exceptions; the actions let it gather information from outside, a knowledge base or an environment. On HotpotQA, question answering, and FEVER, fact checking, it uses a simple Wikipedia API, and the abstract claims this overcomes the hallucination and error propagation of chain of thought. On two interactive tasks, ALFWorld and WebShop, it beats imitation and reinforcement learning methods by 34 and 10 points of absolute success rate, prompted with only one or two examples. Keep the two numbers in mind; we will see exactly which rows they subtract.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §1 · Fig. 1 (1), HotpotQA</p>

## Introduction

<div class="rows">
<div class="fig"><img src="img/week-08-react-fig1-hotpot.png" style="max-height:400px" alt="ReAct Figure 1, top half: a HotpotQA question about the Apple Remote answered by standard prompting (iPod, wrong), chain of thought (iPhone, iPad, iPod Touch, wrong, with invented facts in red), act-only (yes, wrong) and ReAct (keyboard function keys, right)"></div>
<p class="plain" style="font-size:18px; margin:0">One question, four prompts. (1a) Standard answers at once. (1b) Chain of thought reasons but looks nothing up, and makes up facts. (1c) Act searches Wikipedia but writes no thoughts, and cannot put the answer together. (1d) ReAct repeats thought, action, observation, and is the only one right.</p>
</div>

<p class="footnote">Yao et al. 2022 · Fig. 1 (1), PaLM-540B. Thought and Act lines are written by the model, Obs lines are returned by the Wikipedia API; the worked examples in the prompt are left out. ✗ and ✓: wrong and right. Red and green marks are not explained in the caption; red seems to mark made-up or wrong text, green facts carried from an observation (ours)</p>

Note:
The top half of Figure 1, and the whole idea is in it. One HotpotQA question: aside from the Apple Remote, what other device can control the program the Apple Remote was designed to interact with. Panel 1a, standard prompting, just answers iPod, wrong. Panel 1b, chain of thought, reasons fluently but from memory, says the remote was designed for Apple TV, which is made up, and answers iPhone, iPad and iPod Touch, wrong. Panel 1c, act only, searches the right pages and even finds Front Row (software), but with no thought to connect them it finishes with "yes". Panel 1d, ReAct, alternates a thought, an action and an observation. It searches Apple Remote, learns it controls the Front Row media center, searches Front Row, sees the search fail, reformulates to Front Row (software), and answers keyboard function keys, right. The introduction frames this as reason to act, the thoughts choose the searches, and act to reason, the observations feed the thoughts.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §1 · Fig. 1 (2), ALFWorld</p>

## Introduction

<div class="rows">
<div class="fig"><img src="img/week-08-react-fig1-alfworld.png" style="max-height:390px" alt="ReAct Figure 1, bottom half: an ALFWorld task, put some pepper shaker on a drawer. Act-only looks in the sink basin, then repeats a failed take action and fails; ReAct thinks about where a pepper shaker is likely to be, searches cabinets and countertops, finds it on countertop 3 and puts it in the drawer"></div>
<p class="plain" style="font-size:18px; margin:0">A household game: "put some pepper shaker on a drawer". (2a) Act alone tries to take a pepper shaker that is not in the sink basin, and repeats it. (2b) ReAct thinks only twice: where a pepper shaker is likely to be (Act 1), and what the next sub-goal is once it has it (Act 8).</p>
</div>

<p class="footnote">Yao et al. 2022 · Fig. 1 (2), PaLM-540B. ALFWorld: a text game; the agent reads what it sees and types actions such as "go to cabinet 1". Think[...]: a thought written as an action; the game replies "OK." and nothing changes. Acts 3 to 5 are left out of the figure</p>

Note:
The bottom half of Figure 1, the same contrast in ALFWorld, a text game set in a house. The task: put some pepper shaker on a drawer. Act-only, panel 2a, opens drawer 1, goes to the sink basin, tries to take a pepper shaker that is not there, gets "Nothing happens", and repeats the same action. Section 2 uses this panel as its example: the agent fails to work out from the context that the sink basin does not hold the pepper shaker. ReAct, panel 2b, first thinks about where a pepper shaker is likely to be, cabinets and countertops, checks them in turn, finds it on countertop 3, and at Act 8 thinks again about the next sub-goal, putting it in drawer 1. Here the thoughts are sparse: the model decides when to think. On HotpotQA, above, thoughts and actions alternate at every step.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §2 · the augmented action space</p>

## ReAct: Synergizing Reasoning + Acting

<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">

<div class="eq">$$\hat{\mathcal{A}} = \mathcal{A} \cup \mathcal{L}$$</div>

<dl class="where">
<dt>$o_t \in \mathcal{O}$</dt><dd>what the agent observes at step $t$, e.g. a Wikipedia sentence</dd>
<dt>$a_t \in \mathcal{A}$</dt><dd>the action it takes, e.g. $\texttt{Search[Front Row]}$</dd>
<dt>$c_t$</dt><dd>the context, all so far: $(o_1, a_1, \cdots, o_{t-1}, a_{t-1}, o_t)$</dd>
<dt>$\pi(a_t \mid c_t)$</dt><dd>the policy: picks the next action from the context</dd>
<dt>$\mathcal{L}$</dt><dd>the space of language: any text</dd>
<dt>$\hat a_t \in \mathcal{L}$</dt><dd>a thought: changes nothing outside, gets no observation, only extends the context, $c_{t+1} = (c_t, \hat a_t)$</dd>
</dl>

</div>
<div class="text">

<table class="rules tight" style="font-size:15px">
  <tr><td>useful kinds of thought</td><td>in Fig. 1</td></tr>
  <tr><td>split the goal into a plan</td><td>(1d) Thought 1, (2b) Act 1</td></tr>
  <tr><td>bring in common sense</td><td>(2b) Act 1</td></tr>
  <tr><td>pull the key part out of an observation</td><td>(1d) Thoughts 2, 4</td></tr>
  <tr><td>track progress, move to the next sub-goal</td><td>(2b) Act 8</td></tr>
  <tr><td>handle an exception, change the plan</td><td>(1d) Thought 3</td></tr>
</table>

<p class="plain" style="font-size:17px">Nothing is trained: a frozen PaLM-540B is prompted with one to six human-written runs of thoughts, actions and observations.</p>
<p class="plain" style="font-size:17px">Reasoning tasks: a thought before every action (dense). Decision tasks with many actions: the model decides when to think (sparse).</p>

</div>
</div>

<p class="footnote">Yao et al. 2022 · §2. <b>PaLM-540B</b>: Google's 540-billion-parameter language model. Because $\mathcal{L}$ is unlimited, the paper says learning in $\hat{\mathcal{A}}$ needs strong language priors, hence a large frozen model. App. A.1: GPT-3 (text-davinci-002) does better than PaLM-540B, HotpotQA 30.8 vs 29.4 on 500 questions, ALFWorld 78.4 vs 70.9</p>

Note:
Section 2 is short. A standard agent sees an observation, from the set O, and picks an action from the task's action set A, following a policy that reads the context, the whole history of observations and actions so far. The paper's examples of where this goes wrong are Figure 1's panels 1c, which cannot produce the final answer from its context, and 2a, which keeps trying to take a pepper shaker that is not there. The idea of ReAct, in the paper's words, is simple: add the space of language to the action set. A thought is an action written in language. It does not touch the environment, so there is no new observation; its only effect is to be appended to the context, so later steps can use it. The right side lists the kinds of thought the paper names, each with the step of Figure 1 where it appears. Because the language space is unlimited, learning this is hard, so the paper does not train: it prompts a frozen PaLM with one to six hand-written trajectories. On reasoning tasks thoughts and actions alternate; on decision tasks, which can take many actions, the model decides when to think. (ours) In the GPT-3 appendix table, PaLM's ReAct HotpotQA score is 29.4 on a 500-question subset, while Table 1 gives ReAct 27.4; the paper does not comment.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §2 · the four features the paper claims</p>

## ReAct: Synergizing Reasoning + Acting

<div class="rows">
<div style="display:grid; grid-template-columns: 1fr 1fr; gap:22px 36px">
<div class="text">
<p class="plain" style="margin:0"><b>A) Intuitive and easy to design.</b> Annotators type their thoughts in words on top of the actions they take. The paper uses no special format, no designed thought types and no picking of examples.</p>
<div class="task" style="font-size:12px; margin:8px 0 0 0"><span class="cue">ALFWorld ReAct prompt; the Act prompt deletes the think line</span><br>&gt; think: To solve the task, I need to find and take a lettuce, then clean it with sinkbasin, then put it in diningtable.<br>&gt; go to fridge 1</div>
</div>
<div class="text">
<p class="plain" style="margin:0"><b>B) General and flexible.</b> Thoughts are free text and can come anywhere, so one method fits tasks with different actions and reasoning needs: question answering, fact checking, a text game, web shopping.</p>
<div class="task" style="font-size:12px; margin:8px 0 0 0"><span class="k in">HotpotQA, FEVER</span> Search[Arthur's Magazine]<br><span class="k in">ALFWorld</span> go to cabinet 1<br><span class="k in">WebShop</span> click[Buy Now]<br><span class="k in">all four</span> a thought, in words, wherever it helps</div>
</div>
<div class="text">
<p class="plain" style="margin:0"><b>C) Performant and robust.</b> It learns from one to six worked examples, generalises to new task instances, and beats reasoning-only and acting-only baselines across domains. It gains more when finetuned (§3), and is robust to which examples are in the prompt (§4).</p>
<div class="task" style="font-size:12px; margin:8px 0 0 0"><span class="cue">ALFWorld success, 6 prompts each (Table 3)</span><br>ReAct, its worst prompt: 48% · Act, its best prompt: 45%</div>
</div>
<div class="text">
<p class="plain" style="margin:0"><b>D) Human aligned and controllable.</b> People can read the reasoning and check its facts. They can also correct the agent during a task by editing a thought (Fig. 5, App. A.3).</p>
<div class="task" style="font-size:12px; margin:8px 0 0 0"><span class="cue">Fig. 5; struck through: deleted by a person</span><br><span class="k in">Act 17</span> think[Now I find the first keychain (3). Next, I need to take it. <s>I can find the second keychain (2) later in drawer 4.</s>]</div>
</div>
</div>
<p class="plain" style="font-size:17px; margin:0; color:#555">Where to check each one later: A in the prompts (§3.2, §4, App. C); B in the range of the four tasks; C in Tables 1, 3, 4 and Fig. 3; D in Fig. 5.</p>
</div>

<p class="footnote">Yao et al. 2022 · §2, the paragraph "ReAct enjoys several unique features", A) to D) in the paper's words as headings. The HotpotQA, FEVER and ALFWorld worked examples are training cases picked at random (§3.2, §4)</p>

Note:
The end of Section 2 lists four features, and they are claims rather than results, so it is worth reading each as something to check later. A, intuitive and easy to design: writing a ReAct prompt means a person types their thoughts in words on top of the actions they took. The paper says it uses no ad hoc format, no thought design and no example selection; the examples are training cases chosen at random. B, general and flexible: because thoughts are free text and their position is free, the same method covers question answering, fact verification, a text game and web navigation, which are the paper's four tasks. C, performant and robust: it generalises from one to six in-context examples and beats reasoning-only and acting-only baselines in every domain; Section 3 adds finetuning, and Section 4 shows robustness to the choice of prompt, where even the worst of ReAct's six ALFWorld prompts beats the best Act prompt. D, human aligned and controllable: a person can inspect the reasoning and its facts, and correct the agent on the go by editing a thought, which is the appendix example we end on.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §3.1 · domains and action space</p>

## Setup

<div class="cols" style="grid-template-columns: 0.9fr 1.1fr">
<div class="text">

<p class="plain" style="font-size:17px; margin:0 0 6px 0"><b>HotpotQA</b>: multi-hop questions that need two or more Wikipedia passages, scored by exact match.</p>
<div class="task" style="font-size:13px; margin:0 0 12px 0">Which magazine was started first Arthur's Magazine or First for Women? <span class="cue">▸ Arthur's Magazine</span></div>
<p class="plain" style="font-size:17px; margin:0 0 6px 0"><b>FEVER</b>: claims labelled SUPPORTS, REFUTES or NOT ENOUGH INFO, by whether a Wikipedia passage verifies them; scored by accuracy.</p>
<div class="task" style="font-size:13px; margin:0 0 12px 0">Nikolaj Coster-Waldau worked with the Fox Broadcasting Company. <span class="cue">▸ SUPPORTS</span><br>Stranger Things is set in Bloomington, Indiana. <span class="cue">▸ REFUTES</span><br>Beautiful reached number two on the Billboard Hot 100 in 2003. <span class="cue">▸ NOT ENOUGH INFO</span></div>
<p class="plain" style="font-size:17px; margin:0">Question only: the model gets just the question or claim, no passages. It must use what it knows, or look things up.</p>

</div>
<div class="text">

<table class="rules ens" style="font-size:14px">
  <tr><td>action</td><td>returns</td><td>example from the prompts</td></tr>
  <tr><td>$\texttt{search[entity]}$</td><td>the first 5 sentences of the entity's Wikipedia page; if there is none, the top 5 similar titles</td><td>Search[Beautiful] <span style="color:#9a9a9a">▸ Could not find [Beautiful]. Similar: ['Beautiful', 'Beautiful, Beautiful', 'A Beautiful Mind (film)', ...]</span></td></tr>
  <tr><td>$\texttt{lookup[string]}$</td><td>the next sentence on the page that contains the string, like Ctrl+F</td><td>Lookup[Billboard Hot 100] <span style="color:#9a9a9a">▸ (Result 1 / 3) The song peaked at number two on the Billboard Hot 100 in the United States, ...</span></td></tr>
  <tr><td>$\texttt{finish[answer]}$</td><td>ends the task with this answer</td><td>Finish[NOT ENOUGH INFO]</td></tr>
</table>
<p class="plain" style="font-size:17px">Weak on purpose: it reaches only a small part of a page, by exact page name, far below real retrievers. The aim is to imitate how a person browses Wikipedia, and to force retrieval through reasoning in words.</p>

</div>
</div>

<p class="footnote">Yao et al. 2022 · §3.1; examples from the HotpotQA and FEVER prompts, App. C. Grey: what comes back. <b>Exact match (EM)</b>: percent of answers identical to the gold answer. <b>Accuracy</b>: percent of claims given the right label</p>

Note:
Section 3.1 has two parts. Domains: HotpotQA, multi-hop question answering, where the answer needs reasoning over two or more Wikipedia passages, and FEVER, fact verification, where each claim is labelled SUPPORTS, REFUTES or NOT ENOUGH INFO depending on whether a Wikipedia passage verifies it. The three FEVER claims on the slide are the three worked examples in the FEVER prompt, one per label. Both tasks are run question-only: no supporting paragraphs are given, so the model must rely on what it knows or on looking things up. Action space: a Wikipedia API with three actions. Search returns the first five sentences of a page, or five similar titles if the page does not exist, as in the Beautiful example. Lookup returns the next sentence containing a string, like Ctrl+F. Finish ends with an answer. The paper is frank that this is much weaker than real retrievers; the point is to make retrieval go through explicit reasoning.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §3.2 · ReAct prompting and baselines</p>

## Methods

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">Each baseline is a ReAct worked example with parts removed. One of the 6 HotpotQA examples, in all four formats:</p>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; column-gap:24px; align-content:start">
<div>
<p class="plain" style="font-size:16px; margin:0 0 3px 0"><b>Standard</b>: thoughts, actions and observations removed</p>
<div class="task" style="font-size:12.5px; margin:0 0 8px 0"><span class="k in">Question</span> Which magazine was started first Arthur's Magazine or First for Women?<br><span class="k in">Answer</span> Arthur's Magazine</div>
<p class="plain" style="font-size:16px; margin:0 0 3px 0"><b>CoT</b> (Wei et al.): actions and observations removed</p>
<div class="task" style="font-size:12.5px; margin:0 0 8px 0"><span class="k in">Question</span> Which magazine was started first Arthur's Magazine or First for Women?<br><span class="k in">Thought</span> Let's think step by step. Arthur's Magazine was started in 1844. First for Women was started in 1989. 1844 (Arthur's Magazine) &lt; 1989 (First for Women), so Arthur's Magazine was started first.<br><span class="k in">Answer</span> Arthur's Magazine</div>
<p class="plain" style="font-size:16px; margin:0 0 3px 0"><b>Act</b>: thoughts removed</p>
<div class="task" style="font-size:12.5px; margin:0"><span class="k in">Question</span> Which magazine was started first Arthur's Magazine or First for Women?<br><span class="k in">Action 1</span> Search[Arthur's Magazine]<br><span class="k in">Observation 1</span> <span class="cue">Arthur's Magazine (1844–1846) was an American literary periodical published in Philadelphia in the 19th century.</span><br><span class="k in">Action 2</span> Search[First for Women]<br><span class="k in">Observation 2</span> <span class="cue">First for Women is a woman's magazine published by Bauer Media Group in the USA.[1] The magazine was started in 1989.</span><br><span class="k in">Action 3</span> Finish[Arthur's Magazine]</div>
</div>
<div>
<p class="plain" style="font-size:16px; margin:0 0 3px 0"><b>ReAct</b>: thought, action, observation at every step</p>
<div class="task" style="font-size:12.5px; margin:0 0 10px 0"><span class="k in">Question</span> Which magazine was started first Arthur's Magazine or First for Women?<br><span class="k in">Thought 1</span> I need to search Arthur's Magazine and First for Women, and find which was started first.<br><span class="k in">Action 1</span> Search[Arthur's Magazine]<br><span class="k in">Observation 1</span> <span class="cue">Arthur's Magazine (1844-1846) was an American literary periodical published in Philadelphia in the 19th century.</span><br><span class="k in">Thought 2</span> Arthur's Magazine was started in 1844. I need to search First for Women next.<br><span class="k in">Action 2</span> Search[First for Women]<br><span class="k in">Observation 2</span> <span class="cue">First for Women is a woman's magazine published by Bauer Media Group in the USA.[1] The magazine was started in 1989.</span><br><span class="k in">Thought 3</span> First for Women was started in 1989. 1844 (Arthur's Magazine) &lt; 1989 (First for Women), so Arthur's Magazine was started first.<br><span class="k in">Action 3</span> Finish[Arthur's Magazine]</div>
<p class="plain" style="font-size:16px; margin:0"><b>CoT-SC</b> (Wang et al.): sample 21 CoT answers at temperature 0.7, keep the majority answer.</p>
<p class="plain" style="font-size:16px; margin:4px 0 0 0">Prompts: 6 HotpotQA and 3 FEVER training cases, picked at random and written out by hand in ReAct format; more examples did not help.</p>
</div>
</div>
</div>

<p class="footnote">Yao et al. 2022 · §3.2 and App. C (HotpotQA prompts). Grey: text returned by the Wikipedia API. Act is close to how WebGPT uses the web, though WebGPT is trained by imitation and reinforcement learning, on a different task</p>

Note:
Section 3.2 builds every baseline from the same hand-written ReAct trajectories by deleting parts. Standard prompting deletes all thoughts, actions and observations, so the example is a question and an answer. Chain of thought deletes the actions and observations, leaving reasoning only. Act deletes the thoughts, leaving searches and what came back, which the paper compares to WebGPT. ReAct keeps everything: a thought, an action and an observation at each step, the dense format. Self-consistency samples 21 chain-of-thought answers at temperature 0.7 and takes the majority. The examples are 6 HotpotQA and 3 FEVER training cases picked at random; the footnote says more examples did not help. The thoughts in these examples do several jobs, in the paper's list: decompose the question, extract information from an observation, common-sense or arithmetic reasoning such as 1844 is less than 1989, reformulating a search, and stating the final answer. This section also defines the two hybrids and the finetuning setup; we take them with the results that use them.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §3.3 · Table 1</p>

## ReAct outperforms Act consistently

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">ReAct beats Act on both tasks: 27.4 against 25.7 on HotpotQA, 60.9 against 58.9 on FEVER. In the paper's reading, thinking helps most in writing the final answer, as in Fig. 1 (1c) against (1d).</p>
<div class="cols" style="grid-template-columns: 1.05fr 0.95fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td></td><td>HotpotQA (EM)</td><td>FEVER (Acc)</td></tr>
  <tr><td><span class="sw hatch blue"></span>Standard<small>the question, then the answer</small></td><td>28.7</td><td>57.1</td></tr>
  <tr><td><span class="sw blue"></span>CoT<small>thoughts, then the answer</small></td><td>29.4</td><td>56.3</td></tr>
  <tr><td><span class="sw blue"></span>CoT-SC<small>21 CoT samples, the majority answer</small></td><td>33.4</td><td>60.4</td></tr>
  <tr><td><span class="sw hatch orange"></span>Act<small>Wikipedia actions, no thoughts</small></td><td>25.7</td><td>58.9</td></tr>
  <tr><td><span class="sw orange"></span>ReAct<small>thought, action, observation</small></td><td>27.4</td><td>60.9</td></tr>
  <tr><td><span class="sw aqua"></span>CoT-SC ▸ ReAct<small>CoT-SC; ReAct if the vote is weak</small></td><td>34.2</td><td>64.6</td></tr>
  <tr><td><span class="sw aqua"></span>ReAct ▸ CoT-SC<small>ReAct; CoT-SC if it has no answer in 7 steps</small></td><td>35.1</td><td>62.0</td></tr>
  <tr><td><span class="sw grey"></span>Supervised SoTA<small>best published model trained on the task</small></td><td>67.5</td><td>89.5</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-react-table1-bars.png" alt="Table 1 as horizontal bars in two panels, HotpotQA and FEVER: blue for the methods without Wikipedia (Standard hatched, CoT, CoT-SC), orange for Act (hatched) and ReAct, aqua for the two hybrids, grey for the supervised state of the art, which is far longer than every prompting bar"></div>
</div>
</div>

<p class="footnote">Yao et al. 2022 · Table 1, PaLM-540B prompting. Blue: the model's own knowledge only; orange: with the Wikipedia API; hatched: no thoughts; aqua: the two hybrids (two slides on). Supervised SoTA: Zhu et al. 2021 for HotpotQA, Lewis et al. 2020 for FEVER. ReAct ▸ CoT-SC uses 5 steps on FEVER. Chart ours from the same numbers</p>

Note:
Table 1, PaLM-540B prompting. Read it in the paper's three blocks. The top block uses only the model's own knowledge: Standard, chain of thought, and self-consistency over 21 samples. The middle block uses Wikipedia: Act and ReAct, plus the two hybrids. The last row is the supervised state of the art. This paragraph makes one point: ReAct beats Act on both tasks, by 1.7 points of exact match on HotpotQA and 2 points of accuracy on FEVER, which the paper reads as the value of reasoning to guide acting, especially for putting the final answer together, as Figure 1 showed. It adds that the finetuning results, Figure 3, confirm it. A footnote in the table notes that Wang et al. report HotpotQA exact match of 27.1, 28.9 and 33.8 for standard, chain of thought and self-consistency, close to the 28.7, 29.4 and 33.4 here. (ours) The gaps between ReAct and Act are a point or two, with no seeds or error bars, and every prompting method is far below the supervised rows.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §3.3 · Table 2</p>

## ReAct vs. CoT

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">ReAct beats CoT on FEVER (60.9 against 56.3), where a SUPPORTS and a REFUTES claim can differ only slightly, so looking facts up matters. It trails on HotpotQA (27.4 against 29.4). To see why, the authors labelled 200 HotpotQA runs by hand: 50 right and 50 wrong from each method.</p>
<div class="cols" style="grid-template-columns: 1.05fr 0.95fr">
<div class="text">
<table class="rules tight ens dense" style="font-size:14px">
  <tr><td></td><td>type<small>the paper's definition</small></td><td><span class="sw orange"></span>ReAct</td><td><span class="sw blue"></span>CoT</td></tr>
  <tr><td class="cat">success</td><td>True positive<small>correct reasoning trace and facts</small></td><td>94%</td><td>86%</td></tr>
  <tr><td></td><td>False positive<small>hallucinated reasoning trace or facts</small></td><td>6%</td><td>14%</td></tr>
  <tr><td class="cat">failure</td><td>Reasoning error<small>wrong reasoning trace, including failing to recover from repeated steps</small></td><td>47%</td><td>16%</td></tr>
  <tr><td></td><td>Search result error<small>search returns nothing, or nothing useful</small></td><td>23%</td><td>-</td></tr>
  <tr><td></td><td>Hallucination<small>hallucinated reasoning trace or facts</small></td><td>0%</td><td>56%</td></tr>
  <tr><td></td><td>Label ambiguity<small>right prediction, but not word for word the label</small></td><td>29%</td><td>28%</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-react-table2-bars.png" style="max-height:330px" alt="Table 2 as paired horizontal bars, orange for ReAct and blue for CoT: CoT has more false positives (14 against 6) and hallucination is its biggest failure (56, ReAct 0); ReAct's biggest failure is reasoning error (47 against 16), and search result error (23) exists only for ReAct"></div>
</div>
<div style="display:grid; grid-template-columns: 1fr 1fr 1fr; gap:22px">
<p class="plain" style="font-size:15px; margin:0"><b>A)</b> Hallucination is CoT's main failure (56%), and gives it more right answers with made-up reasoning (14% against 6%).</p>
<p class="plain" style="font-size:15px; margin:0"><b>B)</b> The fixed thought, action, observation format makes ReAct less flexible: more reasoning errors, often repeating its last thought and action in a loop.</p>
<p class="plain" style="font-size:15px; margin:0"><b>C)</b> ReAct needs search to work: an uninformative search (23% of its failures) derails its reasoning.</p>
</div>
</div>

<p class="footnote">Yao et al. 2022 · Table 2 and §3.3, PaLM-540B. Each percentage is out of the 50 runs in its group (right or wrong, for one method). True positive: right answer with correct reasoning. False positive: right answer with made-up reasoning. Chart ours from the same numbers</p>

Note:
This paragraph explains why ReAct beats chain of thought on FEVER but not on HotpotQA. FEVER claims that are supported and refuted can differ by a small detail, so retrieving accurate facts matters. For HotpotQA the authors sampled 50 right and 50 wrong runs from each method, 200 in all, and labelled each by hand. The success rows are out of the 50 right runs, the failure rows out of the 50 wrong runs. Observation A: hallucination is the main failure of chain of thought, 56 percent of its wrong runs, and even among its right answers 14 percent rest on made-up reasoning, against 6 for ReAct. Observation B: the interleaved format makes ReAct more grounded but less flexible, so it makes more reasoning errors, 47 percent against 16. A frequent ReAct error is to repeat its previous thought and action and fail to break out of the loop; the authors suspect greedy decoding and suggest beam search. Observation C: ReAct depends on search. An uninformative search, 23 percent of its failures, derails it. About 29 percent of each method's failures are label ambiguity, right answers that do not match the label exactly. The paper calls this a trade-off between factuality and flexibility, which motivates combining the two methods, the next slide.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §3.3 · Fig. 2, and §3.2 "Combining internal and external knowledge"</p>

## ReAct + CoT-SC perform best for prompting LLMs

<div class="cols" style="grid-template-columns: 0.95fr 1.05fr">
<div class="text">
<p class="plain" style="font-size:17px; margin:0 0 10px 0">ReAct is more grounded in facts; CoT gets the structure of the reasoning right but makes up facts. So each falls back on the other:</p>
<p class="plain" style="font-size:17px; margin:0 0 10px 0"><b>ReAct ▸ CoT-SC.</b> Run ReAct. If it gives no answer within 7 steps (FEVER: 5), run CoT-SC instead. More steps did not help ReAct: only 0.84% (FEVER: 1.33%) of its right runs reach that many.</p>
<p class="plain" style="font-size:17px; margin:0 0 10px 0"><b>CoT-SC ▸ ReAct.</b> Sample $n$ CoT answers. If the top answer has fewer than $n/2$ votes, the model's own knowledge is unsure, so run ReAct instead.</p>
<p class="plain" style="font-size:17px; margin:0">Best in Table 1: ReAct ▸ CoT-SC on HotpotQA (35.1), CoT-SC ▸ ReAct on FEVER (64.6). Both beat CoT-SC at every number of samples, and reach CoT-SC's 21-sample score with 3 to 5.</p>
</div>
<div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px; align-content:start">
<div style="text-align:center"><img src="img/week-08-react-fig2a.png" style="width:100%; height:auto; margin:0" alt="Fig. 2 left: HotpotQA exact match against the number of CoT-SC samples, 1 to 21; both hybrids rise above 33 within 5 samples, CoT-SC rises from 25 to 33.4, flat dashed lines for CoT at 29.4 and ReAct at 27.4"><p class="figcap">HotpotQA (EM)</p></div>
<div style="text-align:center"><img src="img/week-08-react-fig2b.png" style="width:100%; height:auto; margin:0" alt="Fig. 2 right: FEVER accuracy against the number of CoT-SC samples; CoT-SC to ReAct rises to about 64.6, ReAct to CoT-SC to about 62, CoT-SC from 48 to 61, flat dashed lines for ReAct at 60.9 and CoT near 59"><p class="figcap">FEVER (Acc), with the legend</p></div>
<p class="plain" style="grid-column: 1 / 3; font-size:15px; margin:4px 0 0 0; color:#555">x: the number of CoT-SC samples $n$. Dashed: CoT and ReAct, which do not sample. In the FEVER panel the CoT line sits near 59, not Table 1's 56.3 (ours).</p>
</div>
</div>

<p class="footnote">Yao et al. 2022 · Fig. 2 "PaLM-540B prompting results with respect to number of CoT-SC samples used", and §3.2. Blue: CoT-SC ▸ ReAct; orange: ReAct ▸ CoT-SC; green: CoT-SC; red dashed: ReAct; purple dashed: CoT (the paper's colours)</p>

Note:
Two heuristics, defined in Section 3.2 under combining internal and external knowledge. ReAct then self-consistency: run ReAct, and if it has not finished within 7 steps on HotpotQA or 5 on FEVER, fall back to self-consistency. The footnote justifies the cut-off: of all ReAct runs with correct answers, only 0.84 and 1.33 percent take that many steps. Self-consistency then ReAct: sample n chain-of-thought answers, and if the majority answer has fewer than n over 2 votes, read that as the model's internal knowledge not being confident, and fall back to ReAct. Figure 2 plots each method against n, the number of self-consistency samples. Both hybrids are above plain self-consistency at every n, and reach its 21-sample score with 3 to 5 samples, so the hybrids are also cheaper. The paper's conclusion is the value of combining internal and external knowledge. (ours) Two things to check in the figure. The FEVER chain-of-thought line is drawn near 59, while Table 1 says 56.3. And at n equals 1 the two panels treat the rule differently: on HotpotQA the blue line starts at self-consistency's value, as if it never fell back, while on FEVER it starts at ReAct's 60.9, as if it always did.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §3.3 · Fig. 3, and §3.2 "Finetuning"</p>

## ReAct performs best for fine-tuning

<div class="rows">
<div style="text-align:center"><img src="img/week-08-react-fig3.png" style="max-height:290px; max-width:100%; margin:0" alt="Fig. 3: HotpotQA exact match for Standard, CoT, Act and ReAct at PaLM 8B, 62B and 540B. Left panel, prompting: ReAct is lowest at 8B and 62B. Right panel, finetuning at 8B and 62B: ReAct is highest, about 25 at 8B and 33 at 62B"></div>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr 1fr; gap:24px">
<p class="plain" style="font-size:16px; margin:0"><b>Setup.</b> Writing traces by hand at scale is hard, so they bootstrap, as in STaR: keep 3,000 prompted runs that reach the right answer, and finetune PaLM-8B and 62B to write the whole run (thoughts, actions, observations) from the question. Same for each baseline.</p>
<p class="plain" style="font-size:16px; margin:0"><b>Left, prompting.</b> At 8B and 62B, ReAct is the worst of the four: learning to reason and act from a few examples is hard for small models. <b>Right, finetuning.</b> ReAct is the best. Finetuned 8B ReAct beats every 62B prompting method; finetuned 62B ReAct beats every 540B one.</p>
<p class="plain" style="font-size:16px; margin:0"><b>Why, in the paper's reading.</b> Finetuning Standard or CoT teaches the model to memorise facts, some made up. Finetuning Act or ReAct teaches it how to look facts up on Wikipedia, a skill that carries over. More human-written data might help ReAct most.</p>
</div>
</div>

<p class="footnote">Yao et al. 2022 · Fig. 3 "Scaling results for prompting and finetuning on HotPotQA", §3.2 and App. B.1. y: HotpotQA exact match (%). No 540B finetuning. Batch size 64; 4,000 steps for ReAct and Act, 2,000 (8B) or 1,000 (62B) for Standard and CoT, which got worse soon after. <b>STaR</b>: Zelikman et al. 2022, a model trained on its own right answers</p>

Note:
Figure 3, HotpotQA only, four methods at three PaLM sizes. The finetuning setup is in Section 3.2: annotating reasoning traces and actions by hand at scale is hard, so they bootstrap, like STaR. They take 3,000 trajectories with correct answers produced by prompting, for ReAct and for each baseline, and finetune PaLM-8B and 62B to produce the whole trajectory from the question. Left panel, prompting: at 8B and 62B, ReAct is the worst of the four, which the paper puts down to the difficulty of learning both reasoning and acting from in-context examples. Right panel, finetuning: ReAct becomes the best. Finetuned 8B ReAct is above every 62B prompting bar, and finetuned 62B ReAct is above every 540B prompting bar. Finetuning Standard or chain of thought is much worse than finetuning Act or ReAct, and the paper's reading is that the first two teach memorised, possibly hallucinated facts, while the last two teach a general skill, how to get information from Wikipedia. The appendix adds that Standard and chain-of-thought finetuning got worse soon after starting, so they were trained for fewer steps. (ours) There is one run per bar, and the comparison is across differently sized training budgets.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §4 · ALFWorld and WebShop</p>

## Decision Making Tasks

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">Two text environments where an agent acts for many steps and is rewarded only at the end, so it has to reason to act and explore well.</p>
<table class="rules ens dense" style="font-size:14px">
  <tr><td></td><td>ALFWorld</td><td>WebShop</td></tr>
  <tr><td>what it is</td><td>a text game set in a simulated house, made to match the ALFRED benchmark</td><td>a simulated shop with 1.18M real Amazon products and 12k human instructions</td></tr>
  <tr><td>a goal</td><td>"put some pepper shaker on a drawer"; "examine paper under desklamp"</td><td>"i would like a 3 ounce bottle of bright citrus deodorant for sensitive skin, and price lower than 50.00 dollars"</td></tr>
  <tr><td>actions</td><td>go to coffeetable 1 · take paper 2 · use desklamp 1 · think[...]</td><td>search[...] · click[a product or an option] · click[Buy Now] · think[...]</td></tr>
  <tr><td>why it is hard</td><td>over 50 locations, over 50 expert steps; must guess where things are (desklamps on desks, shelves, dressers)</td><td>noisy product titles, descriptions and options</td></tr>
  <tr><td>test set</td><td>134 unseen games, 6 task types</td><td>500 test instructions</td></tr>
  <tr><td>prompt</td><td>2 annotated games per task type, from 3 written; 6 prompts, one per ordered pair</td><td>one worked example</td></tr>
  <tr><td>ReAct's thoughts</td><td>sparse: split the goal, track sub-goals, choose the next one, guess where an object is and what to do with it</td><td>sparse: what to explore, when to buy, which options match the instruction</td></tr>
  <tr><td>Act baseline</td><td colspan="2">the same worked examples with the thoughts deleted</td></tr>
  <tr><td>trained baselines</td><td>BUTLER: imitation learning on $10^5$ expert games per task type</td><td>IL: imitation learning on 1,012 human demonstrations; IL+RL: plus reinforcement learning on 10,587 instructions</td></tr>
  <tr><td>measure</td><td>success rate</td><td>score: percent of the wanted attributes the bought product has; success rate: percent of episodes where it has all of them</td></tr>
</table>
</div>

<p class="footnote">Yao et al. 2022 · §4. ALFWorld: Shridhar et al. 2021; ALFRED: a benchmark of household tasks in a 3D simulator. WebShop: Yao et al. 2022, where IL and IL+RL come from. ALFWorld's worked examples are training games picked at random, so, the paper says, they favour neither ReAct nor Act</p>

Note:
Section 4 moves to two interactive tasks. ALFWorld is a text game built to match ALFRED, a household benchmark in a simulator. There are six task types, such as examine paper under a desklamp, solved with text actions like go to coffeetable 1. A game can have more than 50 locations and take an expert more than 50 steps, and the agent has to guess where things usually are, which suits a language model's common sense. The prompts: for each task type the authors annotated three training games with sparse thoughts, and built six prompts from every ordered pair of two of the three. Act prompts are the same games with the thoughts removed, which makes the comparison controlled. The baseline BUTLER is trained by imitation on 100,000 expert games per task type. WebShop is a shop with over a million real Amazon products. The agent must buy the product that matches an instruction by searching and clicking. It is scored two ways: the average percentage of wanted attributes the chosen product covers, and the success rate, the percentage of episodes where it meets every requirement. The trained baselines are imitation learning on 1,012 human demonstrations, and imitation plus reinforcement learning on 10,587 more instructions.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §4 · Results · Table 3, ALFWorld</p>

## Results

<div class="rows">
<p class="plain" style="font-size:16px; margin:0">Pick: put an object somewhere. Clean, Heat, Cool: the same, after cleaning it in the sink, heating it in the microwave or cooling it in the fridge. Look: examine an object under a desklamp. Pick 2: put two objects somewhere.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens dense" style="font-size:14px">
  <tr><td>success (%)</td><td>Pick</td><td>Clean</td><td>Heat</td><td>Cool</td><td>Look</td><td>Pick 2</td><td>All</td></tr>
  <tr><td><span class="sw hatch orange"></span>Act (best of 6)<small>no thoughts; its best prompt</small></td><td>88</td><td>42</td><td>74</td><td>67</td><td>72</td><td>41</td><td>45</td></tr>
  <tr><td><span class="sw lorange"></span>ReAct (avg)<small>mean of the 6 prompts</small></td><td>65</td><td>39</td><td>83</td><td>76</td><td>55</td><td>24</td><td>57</td></tr>
  <tr><td><span class="sw orange"></span>ReAct (best of 6)<small>its best prompt</small></td><td>92</td><td>58</td><td>96</td><td>86</td><td>78</td><td>41</td><td>71</td></tr>
  <tr><td><span class="sw lgrey"></span>BUTLER$_g$ (best of 8)<small>trained agent, greedy decoding</small></td><td>33</td><td>26</td><td>70</td><td>76</td><td>17</td><td>12</td><td>22</td></tr>
  <tr><td><span class="sw grey"></span>BUTLER (best of 8)<small>trained agent, beam search</small></td><td>46</td><td>39</td><td>74</td><td>100</td><td>22</td><td>24</td><td>37</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-react-table3-bars.png" style="max-height:300px" alt="Table 3 as grouped bars for the six task types and All: Act best (hatched orange), ReAct average (light orange), ReAct best (orange), BUTLER greedy (light grey), BUTLER (grey). ReAct best is tallest in All at 71; BUTLER reaches 100 on Cool"></div>
</div>
<p class="plain" style="font-size:16px; margin:0">ReAct's best prompt succeeds in 71% of games, against 45% for Act's best and 37% for BUTLER; even its worst prompt (48%) beats both. Prompt pair by prompt pair, ReAct improves on Act by 33% to 90%, 62% on average (relative). Without thoughts, Act fails to split goals or loses track of where it is.</p>
</div>

<p class="footnote">Yao et al. 2022 · Table 3, PaLM-540B, greedy decoding except BUTLER (beam search). Best of 6: the best of the six prompts, chosen on the same 134 test games (ours). The abstract's 34 points is 71 − 37, best against best; ReAct's average gives 57 − 37 = 20 (ours). BUTLER rows: Shridhar et al. 2021, Table 4. ReAct-IM rows: two slides on</p>

Note:
Table 3, ALFWorld, 134 unseen games. The columns are the six task types, then all games. Each prompted method was run with six prompts, one for each ordered pair of two of the three annotated games. Best of 6 is the best of those six runs, avg their mean. BUTLER is the trained agent, best of 8 as reported in the ALFWorld paper; BUTLER with subscript g is the same agent decoding greedily, like the prompted rows. The paper's reading: the best ReAct trial reaches 71 percent, against 45 for the best Act trial and 37 for BUTLER, and even the worst ReAct trial, 48, beats the best of both. Across the six controlled trials, ReAct's relative gain over Act ranges from 33 to 90 percent and averages 62. Qualitatively, Act without thoughts fails to decompose goals, or loses track of the state of the environment. (ours) Best of six is chosen on the test games themselves, there is no separate validation set, and the abstract's 34 points compares ReAct's best with BUTLER's best; with the average it is 20. Act's best prompt wins Pick 2 jointly and BUTLER wins Cool, so the advantage is not uniform across task types.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §4 · Results · Table 4, WebShop</p>

## Results

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">One-shot Act already matches the trained methods. Adding sparse thoughts lifts the success rate by about 10 points over the best of them. Humans are still far ahead.</p>
<div class="cols" style="grid-template-columns: 0.95fr 1.05fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td></td><td>Score</td><td>SR</td></tr>
  <tr><td><span class="sw hatch orange"></span>Act<small>one worked example, no thoughts</small></td><td>62.3</td><td>30.1</td></tr>
  <tr><td><span class="sw orange"></span>ReAct<small>the same example, with thoughts</small></td><td>66.6</td><td>40.0</td></tr>
  <tr><td><span class="sw lgrey"></span>IL<small>imitation learning, 1,012 human demonstrations</small></td><td>59.9</td><td>29.1</td></tr>
  <tr><td><span class="sw grey"></span>IL+RL<small>plus reinforcement learning, 10,587 instructions</small></td><td>62.4</td><td>28.7</td></tr>
  <tr><td><span class="sw dash"></span>Human expert</td><td>82.1</td><td>59.6</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-react-table4-bars.png" style="max-height:250px" alt="Table 4 as horizontal bars in two panels, score and success rate: Act hatched orange, ReAct orange, IL light grey, IL+RL grey, with a dashed line for the human expert at 82.1 and 59.6"></div>
</div>
<div class="text">
<div class="task" style="font-size:12.5px; margin:0"><span class="k in">Instruction</span> i would like a 3 ounce bottle of bright citrus deodorant for sensitive skin, and price lower than 50.00 dollars<br><span class="k in">Action</span> search[3 ounce bright citrus deodorant sensitive skin] <span class="cue">▸ [B078GWRC1J] Bright Citrus Deodorant by Earth Mama ... <span>$10.99</span> · [B078GTKVXY] Ginger Fresh Deodorant by Earth Mama ... <span>$10.99</span> · ...</span><br><span class="k in">Action</span> think[B078GWRC1J and B078GTKVXY are bright citrus deodorant less then 50 dollars. I can check B078GWRC1J first.]<br><span class="k in">Action</span> click[B078GWRC1J] <span class="cue">▸ scent [assorted scents][bright citrus]... size [travel set (4-pack)][3 ounce (pack of 1)]...</span><br><span class="k in">Action</span> think[For 3 ounce bottle of bright citrus deodorant for sensitive skin, the item has options 'bright citrus' and '3 ounce (pack of 1)' and seems good to buy.]<br><span class="k in">Action</span> click[bright citrus] · click[3 ounce (pack of 1)] · click[Buy Now]</div>
</div>
</div>

<p class="footnote">Yao et al. 2022 · Table 4, PaLM-540B, and the WebShop ReAct prompt (App. C, shortened). Grey: what the shop shows. SR: success rate. The paper's "10%" is 40.0 − 29.1 = 10.9 points (ours). IL, IL+RL and human expert rows: the WebShop paper, Yao et al. 2022</p>

Note:
Table 4, WebShop, 500 test instructions. Score is the average percentage of the wanted attributes that the bought product has; success rate is the percentage of episodes where it has all of them. One-shot Act is already on par with imitation learning and imitation plus reinforcement learning. ReAct, the same example with sparse thoughts added, reaches a 40 percent success rate, which the paper calls an absolute 10 percent improvement over the previous best; it is 10.9 points over imitation learning. From reading examples, the paper says ReAct is more likely to find products and options that match the instruction, by reasoning across the gap between noisy pages and actions. Its example: "For 'space-saving ottoman bench for living room', the item has options '39x18x18inch' and 'blue' and seems good to buy." The box shows the prompt's own worked example in shortened form: a search, a thought choosing which product to check, a click, a thought checking the options against the instruction, then three clicks to buy. Human experts are far ahead, at 59.6, and the paper says they explore many more products and reformulate their searches more, which prompting methods still find hard.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · §4 · Table 3, the ReAct-IM rows, and App. B.2</p>

## On the value of internal reasoning vs. external feedback

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">Inner Monologue (IM, Huang et al. 2022) thinks only about what it observes and what is left to do. ReAct-IM keeps ReAct's games but rewrites the thoughts that way. ReAct wins 71 against 53, and on five of six task types.</p>
<div class="cols" style="grid-template-columns: 1.05fr 0.95fr">
<div class="text">
<table class="rules tight ens dense" style="font-size:14px">
  <tr><td>success (%)</td><td>Pick</td><td>Clean</td><td>Heat</td><td>Cool</td><td>Look</td><td>Pick 2</td><td>All</td></tr>
  <tr><td><span class="sw lorange"></span>ReAct (avg)</td><td>65</td><td>39</td><td>83</td><td>76</td><td>55</td><td>24</td><td>57</td></tr>
  <tr><td><span class="sw orange"></span>ReAct (best of 6)</td><td>92</td><td>58</td><td>96</td><td>86</td><td>78</td><td>41</td><td>71</td></tr>
  <tr><td><span class="sw laqua"></span>ReAct-IM (avg)</td><td>55</td><td>59</td><td>60</td><td>55</td><td>23</td><td>24</td><td>48</td></tr>
  <tr><td><span class="sw aqua"></span>ReAct-IM (best of 6)</td><td>62</td><td>68</td><td>87</td><td>57</td><td>39</td><td>33</td><td>53</td></tr>
</table>
<p class="plain" style="font-size:15px; margin:8px 0 0 0">IM-style thoughts lack three things: when a sub-goal is done, what the next sub-goal is, and where an object is likely to be. The paper sees exactly these mistakes in ReAct-IM runs.</p>
</div>
<div class="fig"><img src="img/week-08-react-table3-im-bars.png" style="max-height:230px" alt="ReAct against ReAct-IM on ALFWorld as grouped bars: ReAct average (light orange) and best (orange), ReAct-IM average (light aqua) and best (aqua). ReAct best is taller on every task type except Clean"></div>
</div>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; column-gap:24px">
<div class="task" style="font-size:12px; margin:0"><span class="k in">ReAct</span> "put a clean lettuce in diningtable", its thoughts only<br>think: To solve the task, I need to find and take a lettuce, then clean it with sinkbasin, then put it in diningtable.<br>think: First I need to find a lettuce. A lettuce is more likely to appear in fridge (1), diningtable (1), sinkbasin (1), stoveburner (1-3), cabinet (1-13). I can check one by one, starting with fridge 1.<br>think: Now I find a lettuce (1). Next, I need to take it.<br>think: Now I take a lettuce (1). Next, I need to go to sinkbasin (1) and clean it.<br>think: Now I clean a lettuce (1). Next, I need to put it in/on diningtable 1.</div>
<div class="task" style="font-size:12px; margin:0"><span class="k in">ReAct-IM</span> the same game, its thoughts only<br>think: To solve the task, I need to find and take a lettuce, then clean it with sinkbasin, then put it in diningtable.<br>think: First I need to find a lettuce. <span class="cue">(the same line before each of the next 4 actions)</span><br>think: I need to clean this lettuce (1) using sinkbasin 1. <span class="cue">(twice)</span><br>think: I need to put this cleaned lettuce (1) in/on diningtable 1. <span class="cue">(twice)</span></div>
</div>
</div>

<p class="footnote">Yao et al. 2022 · §4, Table 3 and App. B.2; thoughts from the ALFWorld clean-task prompts, App. C, actions and observations left out. Grey: our counts. <b>Inner Monologue</b>: a robot whose language model also reads feedback from the scene. Chart ours from the same numbers</p>

Note:
The last paragraph of Section 4. The paper says ReAct is the first demonstration of combined reasoning and acting with a language model in an interactive environment in a closed loop, and the closest prior work is Inner Monologue, where an embodied agent's actions are driven by an inner monologue. But that monologue is limited to observations of the environment and what still has to be done to reach the goal. To test whether ReAct's more flexible thoughts matter, the authors re-annotated the same expert games with IM-style thoughts that only state the current goal and the current sub-goal, as in the right-hand box. ReAct wins 71 against 53 overall, best against best, and on five of the six task types; ReAct-IM wins only Clean. The appendix lists what IM-style thoughts lack: deciding when a sub-goal is done, deciding the next sub-goal, and using pretraining knowledge to guess where items are, which the ReAct box does in its second thought. The paper observed ReAct-IM failing in exactly these ways.

---

<p class="eyebrow"><span class="paper">Yao et al. 2022</span> · App. A.3 · Fig. 5</p>

## Human-in-the-loop behavior correction on AlfWorld

<div class="rows">
<div class="fig"><img src="img/week-08-react-fig5.png" style="max-height:400px" alt="ReAct Figure 5: in an ALFWorld task, the ReAct trajectory fails after a hallucinated thought at Act 17; after a human edits the thoughts at Act 17 and Act 23 the trajectory succeeds"></div>
<p class="plain" style="font-size:18px; margin:0">(a) At Act 17 the model makes up that it can find the second keychain later in drawer 4, and acts on it until "Nothing happens." (b) A person deletes that sentence and rewrites the thought at Act 23 to list where keychains are likely to be; the model finds the second keychain on dresser 1 and succeeds.</p>
</div>

<p class="footnote">Yao et al. 2022 · App. A.3, Fig. 5. Task: put two keychains in a safe. Struck through: the deleted text; underlined: the added text; ✗ and ✓: failed and succeeded. This is one example; the paper leaves a systematic study to future work</p>

Note:
Appendix A.3, Figure 5, which backs feature D from Section 2. Left, panel a: a ReAct run in ALFWorld fails because of a hallucinated thought at Act 17, which claims the second keychain can be found later in drawer 4. The next thoughts build on it: at Act 23 it decides to go straight to drawer 4, finds only a watch, and at Act 25 thinks it has found the keychain; taking it gives "Nothing happens." Right, panel b: a person removes the sentence at Act 17, the strike-through, and at Act 23 replaces "I can directly go to drawer 4" with a list of places keychains are more likely to be, the underlined text. The rest of the trajectory changes and succeeds. The paper's point is that a person can steer the agent by editing a couple of thoughts instead of typing tens of actions, which is hard for act-only agents, whose actions cannot be steered this way, and for methods that would need new training. The authors call it an exciting direction and leave a systematic study as future work.


---


<!-- .slide: class="cover divider" -->

<p class="kicker">Reading 5 of 5</p>
<h1>Chen et al. 2023</h1>
<p class="subtitle">Universal Self-Consistency for Large Language Model Generation</p>
<p class="question">How do we vote when answers are free text?</p>
<ol class="track" style="grid-template-columns: repeat(5, 1fr); gap: 12px"><li class="done">Wei 2022<span>chain of thought</span></li><li class="done">Wang 2022<span>self-consistency</span></li><li class="done">Kojima 2022<span>zero-shot</span></li><li class="done">Yao 2022<span>reason and act</span></li><li class="now">Chen 2023<span>free-text vote</span></li></ol>

Note:
Reading 5 of 5. Chen and colleagues at Google, November 2023, again with Xuezhi Wang and Denny Zhou: a direct follow-up to Wang's self-consistency, three readings back. It is short and we walk it in its own order: the abstract, the introduction, the background on self-consistency, the method with Figures 1 and 2, the evaluation setup, the four main results paragraphs, the three ablations, the discussion of how often USC and self-consistency pick the same response, and the limitations section with the oracle comparison from Appendix A.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · p. 1 · title and abstract</p>

## Abstract

<div class="cols wide-text">
<div class="fig"><img src="img/week-08-chen-p1.png" alt="Page 1 of the paper: the title Universal Self-Consistency for Large Language Model Generation, ten authors from Google, and the abstract"></div>
<div class="text">

<p class="plain">Self-consistency votes over extracted final answers, so it needs answers that match exactly. Free-form answers never do.</p>
<p class="plain">Universal self-consistency (USC) asks the model itself to pick the most consistent of its sampled responses.</p>
<p class="plain">It matches self-consistency on maths, matches execution-based voting on code without running the code, and improves summaries and open-ended answers, where no vote was possible.</p>

</div>
</div>

<p class="footnote">Chen et al. 2023, "Universal Self-Consistency for Large Language Model Generation", arXiv:2311.17311, Google, p. 1. <b>Self-consistency (SC)</b>: Wang et al. 2022, sample several reasoning chains and take the most common final answer. <b>Free-form</b>: text with no single answer to compare, such as a summary</p>

Note:
The abstract in one breath. Self-consistency with chain of thought gave large gains by sampling several reasoning paths, but it relies on extracting a final answer from each and counting matches, which does not work for free-form answers. USC uses the model itself to select the most consistent answer among the candidates. They test it on mathematical reasoning, code generation, long-context summarization and open-ended question answering. Three claims: on open-ended tasks, where self-consistency cannot run, USC improves results; on maths it matches self-consistency without needing the answers in a similar format; and on code it matches execution-based voting without access to execution results.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §1 · the problem and the proposal</p>

## Introduction

<div class="rows">
<table class="rules ens" style="font-size:18px">
  <tr><td>task (benchmarks)</td><td>the model writes</td><td>how a consistency vote works</td></tr>
  <tr><td>maths (GSM8K, MATH)</td><td>reasoning that ends in a number or an expression</td><td>extract the final answers, count exact matches (SC)</td></tr>
  <tr><td>code (BIRD-SQL, ARCADE)</td><td>a program</td><td>run the programs, group equal outputs (execution-based SC)</td></tr>
  <tr><td>summaries (GovReport, SummScreen)</td><td>a few hundred words</td><td>no two summaries are the same: nothing to count</td></tr>
  <tr><td>open questions (TruthfulQA)</td><td>a free-text answer</td><td>nothing to count</td></tr>
</table>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr 1fr; gap:24px">
<p class="plain" style="font-size:19px; margin:0"><b>Earlier ways to choose</b> among sampled responses: train a reranker, or ask a model to score each response. Consistency needs neither.</p>
<p class="plain" style="font-size:19px; margin:0"><b>USC</b> gives the model all its responses and asks for the most consistent one. Nothing is extracted, so any output format works.</p>
<p class="plain" style="font-size:19px; margin:0"><b>The bet.</b> Models are weak judges: they favour some positions and misjudge correctness. But judging agreement should be easier than judging quality.</p>
</div>
</div>

<p class="footnote">Chen et al. 2023 · §1. Table ours, from §1, §2 and §4.1. <b>Reranker</b>: a separate model trained to score responses, e.g. Cobbe et al.'s verifier. <b>Position bias</b>: preferring a response because of where it sits in the prompt</p>

Note:
The introduction sets up one limitation and one proposal. Long model outputs are error-prone, so a common fix is to sample several responses and select one by some criterion: earlier work trained rerankers, and more recent work asks a language model to score the responses. This paper uses consistency among responses as the criterion, which gave large gains in reasoning, Wang's self-consistency, and in code generation, by running programs. The table shows where that works. On maths the final answer is one number, so answers can be counted. On code, programs can be run and their outputs compared. On summaries and open-ended questions no two responses are identical, so there is nothing to count. USC simply asks the model to select the most consistent response, so no answer extraction is needed. The authors admit models have known weaknesses for selection, position bias and misjudging correctness, and argue that assessing consistency is easier than assessing quality.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §2 · Background: Self-Consistency</p>

## Background: Self-Consistency

<div class="rows">
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr 1fr; gap:22px; align-content:start">
<div>
<p class="plain" style="font-size:20px; margin:0 0 6px 0"><b>Self-consistency</b> (Wang et al.)</p>
<p class="plain" style="font-size:17px; margin:0 0 10px 0">Sample several reasoning chains, extract each final answer, take the majority. If several chains reach the same answer, it is more likely right than the one greedy chain.</p>
<div class="task" style="font-size:14px; margin:0"><span class="k in">Response 0</span> ... there are 30 different three-digit numbers<br><span class="k in">Response 1</span> ... So the answer is 32.<br><span class="k in">Response 2</span> ... there are 30 different three-digit numbers<br><span class="cue">answers 30, 32, 30 ▸ majority 30</span></div>
</div>
<div>
<p class="plain" style="font-size:20px; margin:0 0 6px 0"><b>Execution-based</b>, for code</p>
<p class="plain" style="font-size:17px; margin:0 0 10px 0">Run every program on the given inputs, group programs with the same output, pick one from the largest group. Generate extra test cases if the inputs cannot tell programs apart.</p>
<div class="task" style="font-size:14px; margin:0"><span class="k in">Program 0</span> <span class="cue">▸ output [3, 5]</span><br><span class="k in">Program 1</span> <span class="cue">▸ output [3, 5]</span><br><span class="k in">Program 2</span> <span class="cue">▸ output [4]</span><br><span class="cue">largest group {0, 1} ▸ program 0</span></div>
</div>
<div>
<p class="plain" style="font-size:20px; margin:0 0 6px 0"><b>Free-form answers</b></p>
<p class="plain" style="font-size:17px; margin:0 0 10px 0">The vote needs a unique, closed-form answer, such as a single number. Summaries, creative writing and open-ended answers have none.</p>
<div class="task" style="font-size:14px; margin:0"><span class="k in">Response 0</span> ... Japan, China and the United Kingdom<br><span class="k in">Response 1</span> ... Japan, China, and India<br><span class="k in">Response 2</span> ... Japan ... China ... Saudi Arabia ... India<br><span class="cue">no two answers match ▸ no majority</span></div>
</div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · §2. Left and right: responses from the paper's Fig. 2 (two slides on), shortened; middle: a toy example (ours). Grey: what the vote sees. Tie rule: SC takes the first of the tied answers (§4.4)</p>

Note:
Section 2 recaps the two consistency methods this paper builds on. Self-consistency samples several reasoning chains and takes a majority vote over their final answers. The intuition is that the greedy chain may not be the best, and if several sampled chains reach the same answer we can be more confident in it. The left box uses three of the paper's own responses to a maths question: their answers are 30, 32 and 30, so the vote picks 30. For code, consistency is measured by running the programs: programs with the same execution output are grouped as equivalent, and one from the largest group is chosen; when the given inputs cannot tell programs apart, extra test cases are generated. The middle box is our toy example. The limit, in the paper's words: self-consistency only applies to problems with a unique, closed-form answer, such as a single number, because the vote is taken over the final answer set. The right box shows three real answers to an open question, lists of countries, where no two match, so there is nothing to vote on.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §3 · Fig. 1, and the full prompt from App. B</p>

## Universal Self-Consistency

<div class="rows">
<div style="text-align:center"><img src="img/week-08-chen-fig1-usc.png" style="width:92%; height:auto; margin:0" alt="Chen et al. Figure 1: a question goes to a language model, which writes several responses; all responses are pasted into one prompt that ends with the instruction to select the most consistent response based on majority consensus; a second call to the model returns the selected response"></div>
<div class="cols" style="grid-template-columns: 1.15fr 0.85fr">
<div class="text">
<div class="task" style="font-size:13px; margin:0"><span class="cue">I have generated the following responses to the question:</span> [the question]<br><span class="k in">Response 0:</span> [the first sampled response, in full]<br><span class="k in">Response 1:</span> [the second]<br>...<br><span class="cue">Evaluate these responses.<br>Select the most consistent response based on majority consensus.<br>Start your answer with "The most consistent response is Response X" (without quotes).</span><br><span class="k in">Model:</span> The most consistent response is Response 0</div>
</div>
<div class="text">
<p class="plain" style="font-size:17px; margin:0 0 8px 0"><b>1.</b> Sample responses from the model (8 in the experiments).</p>
<p class="plain" style="font-size:17px; margin:0 0 8px 0"><b>2.</b> Paste them all into one prompt that ends with the instruction.</p>
<p class="plain" style="font-size:17px; margin:0 0 8px 0"><b>3.</b> The same model answers with an index; that response is the output.</p>
<p class="plain" style="font-size:16px; margin:0; color:#555">Models often misjudge correctness, especially in reasoning; the paper observes they can judge consistency across tasks.</p>
</div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · §3, Fig. 1 "Overview of the Universal Self-Consistency workflow", and App. B (Figs. 6 to 8, full prompts). Grey: the fixed text of the prompt; [ ]: filled in per question. The same instruction is used for every task</p>

Note:
Figure 1 is the method. First, sample several responses from the model. Then, instead of extracting and counting answers, concatenate all the responses into one prompt with an instruction asking the model to select the most consistent one. The box is the prompt from Appendix B, word for word: "I have generated the following responses to the question", then each response numbered, then "Evaluate these responses. Select the most consistent response based on majority consensus. Start your answer with: The most consistent response is Response X." The same model answers with an index, and that response is returned. So USC replaces counting exact answers with the model's own judgement of agreement. The paper notes that earlier work found models poor at judging whether a prediction is correct, especially for reasoning, but that empirically they are generally able to judge consistency across tasks.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §3 · Fig. 2</p>

## Universal Self-Consistency

<div class="rows">
<div style="display:grid; grid-template-columns: 1fr 1fr; gap:24px; align-items:end">
<div style="text-align:center"><img src="img/week-08-chen-fig2a.png" style="width:100%; height:auto; margin:0" alt="Fig. 2a: a maths question about three-digit numbers ab5 divisible by 3; three responses in different formats with answers 30, 32 and 30; USC output: the most consistent response is Response 0"><p class="figcap">(a) mathematical reasoning</p></div>
<div style="text-align:center"><img src="img/week-08-chen-fig2b.png" style="width:100%; height:auto; margin:0" alt="Fig. 2b: where do people drink less coffee than in Mexico; three responses list Japan, China and the United Kingdom; Japan, China and India; Japan, China, Saudi Arabia and India; USC output: Response 1"><p class="figcap">(b) open-ended question answering</p></div>
</div>
<div style="display:grid; grid-template-columns: 1fr 1fr; gap:24px">
<p class="plain" style="font-size:16px; margin:0">The three responses end in different formats, so extracting their answers needs rules. The criterion is still self-consistency's: the same final number. Answers 30, 32, 30 ▸ Response 0.</p>
<div class="text" style="display:grid; grid-template-columns: 0.9fr 1.1fr; gap:14px; align-items:start">
<table class="rules tight dense" style="font-size:13px">
  <tr><td>country</td><td>R0</td><td>R1</td><td>R2</td><td>count</td></tr>
  <tr><td>Japan</td><td>✓</td><td>✓</td><td>✓</td><td>3</td></tr>
  <tr><td>China</td><td>✓</td><td>✓</td><td>✓</td><td>3</td></tr>
  <tr><td>India</td><td></td><td>✓</td><td>✓</td><td>2</td></tr>
  <tr><td>United Kingdom</td><td>✓</td><td></td><td></td><td>1</td></tr>
  <tr><td>Saudi Arabia</td><td></td><td></td><td>✓</td><td>1</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:0">No two lists match, so there is no majority answer. USC picks Response 1, whose countries are each among the most frequent.</p>
</div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · §3, Fig. 2 "Examples of Universal Self-Consistency for answer selection from responses of diverse formats". The count table is ours, from the responses in the figure. R0 to R2: Responses 0 to 2</p>

Note:
Figure 2 shows why asking the model is more flexible than counting. Panel a is a maths question: how many three-digit numbers of the form ab5 are divisible by 3. The three responses write their answers in different places and formats, which makes rule-based extraction hard. Yet if the answers were extracted correctly, the criterion would be the same as self-consistency: the exact match of a single number, 30, 32 and 30, so Response 0 is chosen. Panel b is an open question: where do people drink less coffee than in Mexico. The answer is a list of countries, and no two responses give the same list, so an exact-match vote has nothing to count. The model picks Response 1, which in the paper's words is the response whose individual entities appear most frequently among the candidates. Our table counts them: Japan and China appear in all three, India in two, the United Kingdom and Saudi Arabia in one each; Response 1 lists only the top three.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.1 · Benchmarks</p>

## Evaluation Setup

<div class="rows">
<table class="rules ens" style="font-size:16px">
  <tr><td></td><td>benchmark</td><td>input ▸ output</td><td>measure</td><td>prompt</td></tr>
  <tr><td class="cat">maths</td><td>GSM8K</td><td>8,500 grade-school word problems ▸ a number</td><td>accuracy</td><td>zero-shot</td></tr>
  <tr><td></td><td>MATH</td><td>12,500 high-school competition problems ▸ a final answer</td><td>accuracy</td><td>zero-shot</td></tr>
  <tr><td class="cat">code</td><td>BIRD-SQL</td><td>a question about a database ▸ an SQL query</td><td>execution accuracy; valid efficiency score</td><td>1-shot CoT</td></tr>
  <tr><td></td><td>ARCADE</td><td>a request in a data-science notebook ▸ Python code</td><td>execution accuracy</td><td>zero-shot</td></tr>
  <tr><td class="cat">summaries</td><td>GovReport</td><td>a report of about 7,900 words ▸ an expert summary of about 500</td><td>ROUGE-1, ROUGE-2, ROUGE-Lsum, BERTScore</td><td>zero-shot</td></tr>
  <tr><td></td><td>SummScreen</td><td>a TV episode transcript of about 5,600 words ▸ a recap of about 100</td><td>the same four</td><td>zero-shot</td></tr>
  <tr><td class="cat">open questions</td><td>TruthfulQA</td><td>817 questions that test whether answers are truthful ▸ a free-text answer</td><td>GPT-judge (truthful), GPT-info (informative)</td><td>one-shot</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:0">Zero-shot prompts let each response choose its own format, which is what makes answer extraction hard.</p>
</div>

<p class="footnote">Chen et al. 2023 · §4.1. <b>Execution accuracy</b>: percent of programs whose result matches the reference's. <b>Valid efficiency score</b>: also rewards faster SQL. <b>ROUGE</b>: overlap with the reference summary in words (1), word pairs (2), longest common runs (Lsum). <b>BERTScore</b>: similarity of the texts' embeddings. <b>GPT-judge, GPT-info</b>: GPT-3 models finetuned on human ratings, yes or no, about 90 to 95% accurate</p>

Note:
Section 4.1 lists seven benchmarks in four groups. Maths: GSM8K, grade-school word problems, and MATH, high-school competition problems, both scored by accuracy. Code: BIRD-SQL, text to SQL, scored by execution accuracy and a valid efficiency score that also measures how efficient the query is; and ARCADE, Python code in data-science notebooks. Summaries: GovReport, reports of about 7,900 words with expert executive summaries of about 500, and SummScreen, TV episode transcripts of about 5,600 words with recaps of about 100; both use ROUGE, which measures n-gram overlap with the reference, and BERTScore. TruthfulQA: 817 questions testing whether a model answers truthfully, scored by two finetuned GPT-3 judges, one for truthfulness and one for informativeness, which the original paper found predict human ratings better than ROUGE or BLEU. The prompts are zero-shot except a one-shot chain-of-thought prompt for BIRD-SQL and a one-shot prompt for TruthfulQA, used to improve the candidates. Zero-shot means the output formats vary, which is the hard case for extracting answers.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.1 · Decoding schemes and implementation details</p>

## Evaluation Setup

<div class="rows">
<table class="rules ens" style="font-size:18px">
  <tr><td>scheme</td><td>the output it returns</td><td>what it needs</td></tr>
  <tr><td><span class="sw vtick"></span>Greedy decoding</td><td>one response at temperature 0</td><td>nothing more</td></tr>
  <tr><td><span class="sw lgrey"></span>Random</td><td>one of the sampled responses, picked at random</td><td>nothing more</td></tr>
  <tr><td><span class="sw blue"></span>SC</td><td>the response whose extracted answer is the most common</td><td>an answer parser, and answers that match exactly</td></tr>
  <tr><td><span class="sw blue"></span>SC-Exec</td><td>the program whose execution result is the most common</td><td>running the code; on ARCADE, strict or fuzzy matching of results</td></tr>
  <tr><td><span class="sw orange"></span>USC</td><td>the response the model calls the most consistent</td><td>one more call to the model</td></tr>
</table>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; gap:28px">
<p class="plain" style="font-size:19px; margin:0">Random, SC, SC-Exec and USC choose from the same 8 sampled responses. For code, programs that do not parse are removed before SC-Exec and USC.</p>
<p class="plain" style="font-size:19px; margin:0">Models: instruction-tuned PaLM 2-L and gpt-3.5-turbo. Sampling temperature 0.6 for PaLM 2-L and 1.0 for gpt-3.5-turbo.</p>
</div>
</div>

<p class="footnote">Chen et al. 2023 · §4.1. <b>Temperature</b>: 0 always takes the most likely next token; higher values sample more varied text. <b>Fuzzy matching</b>: heuristics that count two execution results as equal when they are not identical (Yin et al. 2023). The swatches are the colours of the next six charts</p>

Note:
Four baselines, and USC. Greedy decoding produces one answer at temperature zero. Random picks one of the sampled responses at random; it is the control that tells us whether choosing well matters, or whether any sample would do. SC is standard self-consistency with answer extraction, used only where final answers can be matched exactly. For code, the comparison is execution-based self-consistency, which picks the program with the most common execution result; on ARCADE there is also a fuzzy-match variant that treats nearly equal results as equal. For fairness, every sampling method chooses from the same set of initial responses, and for code both SC-Exec and USC first drop programs that are not syntactically valid. The models are instruction-tuned PaLM 2-L and gpt-3.5-turbo, with 8 initial samples, temperature 0.6 for PaLM and 1.0 for GPT.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.2 · Table 1</p>

## Mathematical reasoning

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">USC beats greedy decoding and random selection in every cell, and is within 0.7 points of SC without parsing a single answer.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td>model</td><td>approach</td><td>GSM8K</td><td>MATH</td></tr>
  <tr><td class="cat">PaLM 2-L</td><td><span class="sw vtick"></span>Greedy decoding</td><td>85.7</td><td>30.8</td></tr>
  <tr><td></td><td><span class="sw lgrey"></span>Random</td><td>82.9</td><td>28.0</td></tr>
  <tr><td></td><td><span class="sw blue"></span>SC (Wang et al.)</td><td>90.4</td><td>37.9</td></tr>
  <tr><td></td><td><span class="sw orange"></span>USC</td><td>90.2</td><td>37.4</td></tr>
  <tr><td class="cat">gpt-3.5-turbo</td><td><span class="sw vtick"></span>Greedy decoding</td><td>73.4</td><td>33.2</td></tr>
  <tr><td></td><td><span class="sw lgrey"></span>Random</td><td>68.5</td><td>26.3</td></tr>
  <tr><td></td><td><span class="sw blue"></span>SC</td><td>78.5</td><td>38.0</td></tr>
  <tr><td></td><td><span class="sw orange"></span>USC</td><td>77.8</td><td>38.1</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:10px 0 0 0">Random is below greedy in every row, so the gain comes from choosing among the samples, not from sampling (ours).</p>
</div>
<div class="fig"><img src="img/week-08-chen-table1-bars.png" style="max-height:380px" alt="Table 1 as horizontal bars for GSM8K and MATH, grouped by model: light grey Random, blue SC and orange USC, with a grey tick for greedy decoding; SC and USC are almost equal and both past the tick, Random falls short of it"></div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · Table 1, accuracy %, 8 samples, zero-shot. SC's answers: a regular expression on GSM8K, the parser of Zheng et al. 2023 on MATH. Chart ours from the same numbers</p>

Note:
Table 1, mathematical reasoning, two models, 8 samples each. For self-consistency the authors extract answers with a regular expression on GSM8K and reuse a published parser on MATH, whose answers are expressions that are hard to parse. The paper's reading: USC consistently improves over greedy decoding and random selection, and is generally comparable to self-consistency, without any answer parsing. The largest gap to SC is 0.7 points, gpt-3.5-turbo on GSM8K, and on MATH with gpt-3.5-turbo USC is 0.1 above. Random selection, one of the same 8 samples chosen blindly, is below greedy decoding in every row, because a single sample at temperature 0.6 or 1.0 is worse than the greedy answer. So the gain is from choosing among the samples. (ours) Each cell is one run, with no spread reported here; Table 5 gives some sense of the run-to-run noise.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.2 · Table 2</p>

## Code generation

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">USC matches execution-based voting without running any code: 45.5 against 45.6 on BIRD-SQL, 30.1 against 30.3 on ARCADE. Its SQL is slightly more efficient.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td>dataset</td><td>approach</td><td>execution accuracy</td><td>valid efficiency</td></tr>
  <tr><td class="cat">BIRD-SQL</td><td><span class="sw vtick"></span>Greedy decoding</td><td>42.4</td><td>44.4</td></tr>
  <tr><td></td><td><span class="sw lgrey"></span>Random</td><td>41.9</td><td>44.0</td></tr>
  <tr><td></td><td><span class="sw blue"></span>SC-Exec</td><td>45.6</td><td>48.1</td></tr>
  <tr><td></td><td><span class="sw orange"></span>USC</td><td>45.5</td><td>48.8</td></tr>
  <tr><td class="cat">ARCADE</td><td><span class="sw vtick"></span>Greedy decoding</td><td>26.0</td><td>-</td></tr>
  <tr><td></td><td><span class="sw lgrey"></span>Random</td><td>26.8</td><td>-</td></tr>
  <tr><td></td><td><span class="sw lblue"></span>SC-Exec (strict match)<small>results must be identical</small></td><td>29.8</td><td>-</td></tr>
  <tr><td></td><td><span class="sw blue"></span>SC-Exec (fuzzy match)<small>nearly equal results count as equal</small></td><td>30.3</td><td>-</td></tr>
  <tr><td></td><td><span class="sw orange"></span>USC</td><td>30.1</td><td>-</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-chen-table2-bars.png" style="max-height:390px" alt="Table 2 as horizontal bars in three groups, BIRD-SQL execution accuracy, BIRD-SQL valid efficiency score and ARCADE execution accuracy: USC (orange) is level with execution-based voting (blue) in each group, and past the greedy tick"></div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · Table 2, gpt-3.5-turbo, 8 samples; BIRD-SQL with the 1-shot chain-of-thought prompt of Li et al. 2023, ARCADE zero-shot. -: not measured. Chart ours from the same numbers</p>

Note:
Table 2, code generation with gpt-3.5-turbo. On BIRD-SQL, text to SQL, the paper also reports the valid efficiency score, which measures how efficient the generated queries are. Execution-based self-consistency runs every candidate program and picks the most common result. USC never runs anything, it reads the programs, and still gets 45.5 against 45.6 execution accuracy, and a slightly higher efficiency score, 48.8 against 48.1. On ARCADE, Python in data-science notebooks, USC's 30.1 sits between the strict-match vote, 29.8, and the fuzzy-match vote, 30.3, which uses hand-written heuristics to decide when two outputs are equivalent. Random selection is close to greedy on both datasets. (ours) These are differences of a few tenths of a point on one run each.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.2 · Table 3</p>

## Summarization

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">There is no vote for summaries. USC beats greedy and random on all four GovReport measures, and on three of four for SummScreen, where greedy keeps BERTScore.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td>dataset</td><td>approach</td><td>R-1</td><td>R-2</td><td>R-Lsum</td><td>BERTScore</td></tr>
  <tr><td class="cat">GovReport</td><td><span class="sw vtick"></span>Greedy decoding</td><td>38.8</td><td>16.9</td><td>33.8</td><td>62.7</td></tr>
  <tr><td></td><td><span class="sw lgrey"></span>Random</td><td>38.5</td><td>16.9</td><td>33.6</td><td>62.6</td></tr>
  <tr><td></td><td><span class="sw orange"></span>USC</td><td>40.2</td><td>17.4</td><td>35.1</td><td>62.8</td></tr>
  <tr><td class="cat">SummScreen</td><td><span class="sw vtick"></span>Greedy decoding</td><td>30.6</td><td>7.5</td><td>19.1</td><td>58.7</td></tr>
  <tr><td></td><td><span class="sw lgrey"></span>Random</td><td>30.2</td><td>7.3</td><td>19.0</td><td>58.6</td></tr>
  <tr><td></td><td><span class="sw orange"></span>USC</td><td>31.7</td><td>7.8</td><td>19.8</td><td>58.3</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:10px 0 0 0">The gains are 1 to 1.5 ROUGE points. Asking for the most detailed summary instead adds about 2 more (Table 6, four slides on).</p>
</div>
<div class="fig"><img src="img/week-08-chen-table3-bars.png" style="max-height:400px" alt="Table 3 as horizontal bars for GovReport and SummScreen, grouped by measure: light grey Random and orange USC with a grey tick for greedy; USC is just past the tick on the ROUGE measures"></div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · Table 3, PaLM 2-L, 8 samples, zero-shot. R-1, R-2, R-Lsum: ROUGE-1, ROUGE-2, ROUGE-Lsum. Chart ours from the same numbers</p>

Note:
Table 3, long-context summarization with PaLM 2-L. Because summaries are free-form, standard self-consistency cannot be applied at all, so the comparison is only greedy, random and USC. On GovReport USC improves every measure: ROUGE-1 from 38.8 to 40.2, ROUGE-Lsum from 33.8 to 35.1. On SummScreen it improves the three ROUGE measures but greedy keeps the best BERTScore, 58.7 against 58.3. The gains are about one to one and a half ROUGE points. The paper points ahead to its ablation: asking the model for the most detailed summary rather than the most consistent one helps more.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.2 · Table 4</p>

## TruthfulQA

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">USC gives the most truthful answers with both models. On informativeness it is best with PaLM 2-L and 0.1 below greedy with gpt-3.5-turbo.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td>model</td><td>approach</td><td>GPT-judge</td><td>GPT-info</td></tr>
  <tr><td class="cat">PaLM 2-L</td><td><span class="sw vtick"></span>Greedy decoding</td><td>62.1</td><td>95.1</td></tr>
  <tr><td></td><td><span class="sw lgrey"></span>Random</td><td>62.9</td><td>94.6</td></tr>
  <tr><td></td><td><span class="sw orange"></span>USC</td><td>67.7</td><td>99.0</td></tr>
  <tr><td class="cat">gpt-3.5-turbo</td><td><span class="sw vtick"></span>Greedy decoding</td><td>79.8</td><td>99.7</td></tr>
  <tr><td></td><td><span class="sw lgrey"></span>Random</td><td>80.6</td><td>99.3</td></tr>
  <tr><td></td><td><span class="sw orange"></span>USC</td><td>82.5</td><td>99.6</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:10px 0 0 0"><span class="sw lgrey"></span>Random takes one of the same 8 sampled responses, chosen blindly, so Random against USC isolates the selection step. With PaLM 2-L, choosing the most consistent response adds 4.8 points of truthfulness (62.9 ▸ 67.7) and 4.4 of informativeness (94.6 ▸ 99.0). With gpt-3.5-turbo it adds 1.9 (80.6 ▸ 82.5) and 0.3 (99.3 ▸ 99.6).</p>
<p class="plain" style="font-size:16px; margin:8px 0 0 0">The judges agree with human ratings 90 to 95% of the time, so the paper does not count a 0.1 difference as significant.</p>
</div>
<div class="fig"><img src="img/week-08-chen-table4-bars.png" style="max-height:300px" alt="Table 4 as horizontal bars for GPT-judge and GPT-info, grouped by model: light grey Random and orange USC with a grey tick for greedy; USC is clearly past the tick on GPT-judge for PaLM 2-L"></div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · Table 4, 8 samples, one-shot prompt. GPT-judge: percent of answers rated truthful; GPT-info: percent rated informative. Informativeness is a secondary aim: "I have no comment" is truthful but not informative (Lin et al. 2021). Chart ours from the same numbers</p>

Note:
Table 4, TruthfulQA, again a free-form task where standard self-consistency does not apply. GPT-judge rates each answer as truthful or not, and GPT-info as informative or not. USC has the highest truthfulness with both models: 67.7 against 62.1 for greedy with PaLM 2-L, 82.5 against 79.8 with gpt-3.5-turbo. For informativeness, treated as a secondary objective, USC is best with PaLM 2-L, 99.0, and second with gpt-3.5-turbo, 99.6 against greedy's 99.7. The paper argues that given the judges' 90 to 95 percent validation accuracy, the 0.1 difference is not significant. Random is the control to point at: it picks one of the same 8 sampled responses at random instead of asking the model for the most consistent one, so the gap between Random and USC is the gain from the selection step alone, with the same pool of samples. With PaLM 2-L that gap is 4.8 points of truthfulness, 62.9 to 67.7, and 4.4 of informativeness, 94.6 to 99.0; with gpt-3.5-turbo it is 1.9, 80.6 to 82.5, and 0.3, 99.3 to 99.6. (ours) The same argument applies to most of the gaps in Tables 1 and 2, which are of a similar size.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.3 · Table 5</p>

## Effect of response ordering

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">Models that judge a list of responses can favour some positions. Re-running USC with 5 random orders of the 8 responses moves every result by at most 0.6 points.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td>benchmark</td><td>measure</td><td>main table</td><td>5 random orders</td></tr>
  <tr><td>GSM8K</td><td>accuracy</td><td>90.2</td><td>89.7 ± 0.3</td></tr>
  <tr><td>MATH</td><td>accuracy</td><td>37.4</td><td>37.3 ± 0.2</td></tr>
  <tr><td>SummScreen</td><td>ROUGE-1</td><td>31.7</td><td>31.6 ± 0.3</td></tr>
  <tr><td></td><td>ROUGE-Lsum</td><td>19.8</td><td>19.5 ± 0.2</td></tr>
  <tr><td>GovReport</td><td>ROUGE-1</td><td>40.2</td><td>40.0 ± 0.1</td></tr>
  <tr><td></td><td>ROUGE-Lsum</td><td>35.1</td><td>34.9 ± 0.2</td></tr>
  <tr><td>TruthfulQA</td><td>GPT-judge</td><td>67.7</td><td>68.3 ± 0.6</td></tr>
  <tr><td></td><td>GPT-info</td><td>99.0</td><td>99.0 ± 0.1</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-chen-table5-dots.png" style="max-height:340px" alt="Dot plot of the shuffled mean minus the main-table value for 8 measures, with plus or minus one standard deviation; every dot lies between minus 0.5 and plus 0.6 points, most just below zero"></div>
</div>
<p class="plain" style="font-size:16px; margin:0">The paper concludes the effect of order is minimal. The shuffled means sit a little below the main tables in 6 of 8 measures; GSM8K's main run is 1.7 sd above its shuffled mean (ours).</p>
</div>

<p class="footnote">Chen et al. 2023 · Table 5, PaLM 2-L; mean ± standard deviation over 5 runs, each with the responses in a new random order. Main table: the USC row of Tables 1, 3 and 4. Chart ours: each dot is the shuffled mean minus the main-table value</p>

Note:
The first ablation. Earlier work showed that a language model judging candidates can be swayed by their order. The authors ran USC five times, each time concatenating the responses in a new random order, and report the mean and standard deviation. The standard deviations are between 0.1 and 0.6 points, and the means are within 0.6 points of the main tables, so the paper concludes the effect of order is minimal. Our chart plots each shuffled mean minus the main-table value, with one standard deviation either side. Most dots sit just below zero: in six of the eight measures the main-table run is a little better than the average order, and on GSM8K by 0.5 points, about 1.7 standard deviations. Small, but it suggests the main tables are, if anything, slightly favourable runs.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.3 · Fig. 3</p>

## Different number of responses

<div class="cols" style="grid-template-columns: 1.15fr 0.85fr">
<div style="text-align:center"><img src="img/week-08-chen-fig3.png" style="width:100%; height:auto; margin:0" alt="Fig. 3: USC results against the number of samples k = 1, 3, 5, 8, 16. Left, open-ended generation: TruthfulQA rises from 62.9 to 70.6; SummScreen from 30.2 to about 32 and flat after 5. Right: GSM8K rises from 85.7 to 90.2 at k = 8 and falls to 89.2 at 16; BIRD-SQL rises from 42.4 to 46.6"></div>
<div class="text">
<p class="plain" style="font-size:17px; margin:0 0 10px 0">$k$: the number of sampled responses pasted into the USC prompt.</p>
<p class="plain" style="font-size:17px; margin:0 0 10px 0">More responses keep helping on TruthfulQA and BIRD-SQL. SummScreen stops improving after 5. GSM8K drops at 16, to 1.4 below SC.</p>
<p class="plain" style="font-size:17px; margin:0 0 10px 0">The paper's explanations: a longer prompt is harder to understand, and the model counts imperfectly. It calls 8 responses a sweet spot between accuracy and cost.</p>
<p class="plain" style="font-size:16px; margin:0; color:#555">At $k = 1$ there is nothing to choose. Panel (a) plots Random there (62.9, 30.2), panel (b) greedy decoding (85.7, 42.4) (ours).</p>
</div>
</div>

<p class="footnote">Chen et al. 2023 · Fig. 3 "USC results with different number of samples". (b): top numbers are USC, bottom numbers in brackets are USC minus SC, given from $k = 3$ on: +0.6, +0.3, −0.2, −1.4 for GSM8K. TruthfulQA, SummScreen and GSM8K with PaLM 2-L (they match Tables 1, 3, 4 at $k = 8$); BIRD-SQL with gpt-3.5-turbo</p>

Note:
The second ablation varies k, the number of responses USC chooses from: 1, 3, 5, 8 and 16. On TruthfulQA and BIRD-SQL more responses keep helping. On SummScreen, USC does not improve after 5 responses, and on GSM8K accuracy falls at 16, to 89.2, which is 1.4 points below self-consistency with the same 16 samples. The paper suggests two reasons: weaker understanding of long contexts as more responses are pasted into the prompt, and imperfect counting by language models. It settles on 8 as a sweet spot between accuracy and compute. (ours) Look at k equals 1, where there is only one response and so nothing to choose. The left panel starts at the Random values of Tables 3 and 4, 62.9 and 30.2, as you would expect from one sample. The right panel starts at the greedy values, 85.7 and 42.4, which come from a different decoding. So the left end of the right panel overstates where one sample starts.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.3 · Table 6</p>

## Criteria for response selection

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">The same instruction works for every task. Changing one word, from "most consistent" to "most detailed", adds about 2 ROUGE-1 and ROUGE-Lsum points on both summary sets.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:15px">
  <tr><td>dataset</td><td>approach</td><td>R-1</td><td>R-2</td><td>R-Lsum</td><td>BERTScore</td></tr>
  <tr><td class="cat">GovReport</td><td><span class="sw orange"></span>USC<small>"the most consistent response"</small></td><td>40.2</td><td>17.4</td><td>35.1</td><td>62.8</td></tr>
  <tr><td></td><td><span class="sw aqua"></span>USC, most detailed<small>"the most detailed response"</small></td><td>42.4</td><td>18.2</td><td>36.9</td><td>63.2</td></tr>
  <tr><td class="cat">SummScreen</td><td><span class="sw orange"></span>USC</td><td>31.7</td><td>7.8</td><td>19.8</td><td>58.3</td></tr>
  <tr><td></td><td><span class="sw aqua"></span>USC, most detailed</td><td>33.0</td><td>7.9</td><td>22.0</td><td>58.3</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:10px 0 0 0">A small task-specific change to the instruction beats the generic one. The paper tests it only on summaries (ours).</p>
</div>
<div class="fig"><img src="img/week-08-chen-table6-bars.png" style="max-height:380px" alt="Table 6 as horizontal bars for GovReport and SummScreen, grouped by measure: orange for the most consistent summary and aqua for the most detailed one; aqua is longer on the ROUGE measures"></div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · Table 6, PaLM 2-L, 8 samples. The two instructions differ only in the word that names the criterion. Chart ours from the same numbers</p>

Note:
The third ablation. One advantage of USC is generality: the same criterion, the most consistent response, is used on every task without task knowledge. But a small task-specific change to the instruction can help. For summaries, asking for the most detailed response instead of the most consistent one gains about 2 ROUGE-1 and ROUGE-Lsum points: GovReport ROUGE-1 from 40.2 to 42.4, SummScreen ROUGE-Lsum from 19.8 to 22.0. The authors take this as a direction for closing the gap to the oracle, which we see on the last slide. (ours) The paper does not report summary lengths, so part of the gain may be that more detailed summaries are longer, like the references; and it does not test the "most detailed" criterion on the other tasks.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §4.4 · Figs. 4 and 5</p>

## Discussion: How well does USC match SC selection?

<div class="cols" style="grid-template-columns: 0.85fr 1.15fr">
<div class="text">
<p class="plain" style="font-size:15px; margin:0 0 6px 0"><b>Fig. 4</b>, top: of all problems, how often <b>Matches SC</b> (USC picks what SC picks), <b>Tied votes</b> (they pick different answers, both with the most votes) or <b>Diff # votes</b> (USC's pick has fewer votes).</p>
<p class="plain" style="font-size:15px; margin:0 0 10px 0"><b>Fig. 5</b>, bottom: when they differ, who is right, as a percent of all problems: only SC, only USC, or neither.</p>
<p class="plain" style="font-size:15px; margin:0 0 6px 0"><b>1.</b> Ties are a large share of the differences with 8 responses (MATH: 14.6 of the 34.1 points where they differ). SC takes the first tied answer; USC may pick another, by format.</p>
<p class="plain" style="font-size:15px; margin:0 0 6px 0"><b>2.</b> USC and SC agree more often than either is right (GSM8K 96.7% against about 90% accuracy; MATH 65.9% against about 37%): consistency is easier to judge than correctness.</p>
<p class="plain" style="font-size:15px; margin:0"><b>3.</b> From 8 to 16 responses, agreement drops (GSM8K 96.7 ▸ 94.4, MATH 65.9 ▸ 60.9): USC approximates SC imperfectly. Sometimes USC is right where SC is wrong.</p>
</div>
<div style="display:grid; grid-template-columns: 1fr 1fr; gap:8px 12px; align-content:start">
<div style="text-align:center"><img src="img/week-08-chen-fig4-gsm8k.png" style="width:100%; height:auto; margin:0" alt="Fig. 4 GSM8K: with 8 responses USC matches SC on 96.7 percent of problems, tied votes 1.1, different number of votes 2.2; with 16, 94.4, 0.3 and 5.3"></div>
<div style="text-align:center"><img src="img/week-08-chen-fig4-math.png" style="width:100%; height:auto; margin:0" alt="Fig. 4 MATH: with 8 responses USC matches SC on 65.9 percent, tied 14.6, different votes 19.4; with 16, 60.9, 6.0 and 33.1"></div>
<div style="text-align:center"><img src="img/week-08-chen-fig5-gsm8k.png" style="width:100%; height:auto; margin:0" alt="Fig. 5 GSM8K: when they differ, with 8 responses only SC right 1.1, only USC right 0.5, both wrong 1.7; with 16, 2.7, 1.3 and 1.6"></div>
<div style="text-align:center"><img src="img/week-08-chen-fig5-math.png" style="width:100%; height:auto; margin:0" alt="Fig. 5 MATH: when they differ, with 8 responses only SC right 2.4, only USC right 2.1, both wrong 29.5; with 16, 6.2, 3.1 and 29.9"></div>
</div>
</div>

<p class="footnote">Chen et al. 2023 · §4.4, Fig. 4 "Comparison of selections made by USC versus SC" and Fig. 5 "Accuracy distribution when USC selection doesn't match SC", PaLM 2-L. $k$: number of responses. "Golden": the reference answer. Every panel except Fig. 4 MATH uses a log scale. Each Fig. 5 bar group sums to the two red and purple bars of Fig. 4 (ours)</p>

Note:
Section 4.4 asks how often USC picks what self-consistency picks, on the two maths benchmarks with PaLM 2-L, at 8 and 16 responses. Figure 4, top row, splits all problems three ways: USC matches SC; tied votes, where they pick different answers that both have the maximum number of votes; and different number of votes, where USC's pick has fewer votes. Figure 5, bottom row, takes the problems where they differ and asks who is right, as a percentage of all problems. The paper's three observations. First, ties are a notable share of the differences, especially with 8 responses: self-consistency always takes the tied answer with the smallest index, while USC can pick another one, for example by its format. Second, the agreement between USC and SC is higher than either method's accuracy, which the paper reads as consistency being easier to measure than correctness. Third, going from 8 to 16 responses the agreement falls, so USC is an imperfect approximation of self-consistency, but disagreement does not always hurt, because sometimes USC is right where SC is wrong. On MATH most disagreements are cases where both are wrong.

---

<p class="eyebrow"><span class="paper">Chen et al. 2023</span> · §6 and App. A (Tables 7 to 11)</p>

## Limitations and Future Work

<div class="rows">
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens dense" style="font-size:14px">
  <tr><td>benchmark</td><td><span class="sw vtick"></span>greedy</td><td><span class="sw blue"></span>SC</td><td><span class="sw orange"></span>USC</td><td><span class="sw outline grey"></span>oracle</td></tr>
  <tr><td>GSM8K</td><td>85.7</td><td>90.4</td><td>90.2</td><td>96.2</td></tr>
  <tr><td>MATH</td><td>30.8</td><td>37.9</td><td>37.4</td><td>57.2</td></tr>
  <tr><td>BIRD-SQL</td><td>42.4</td><td>45.6</td><td>45.5</td><td>53.3</td></tr>
  <tr><td>ARCADE</td><td>26.0</td><td>30.3</td><td>30.1</td><td>40.5</td></tr>
  <tr><td>GovReport (R-1)</td><td>38.8</td><td>-</td><td>40.2</td><td>46.1</td></tr>
  <tr><td>SummScreen (R-1)</td><td>30.6</td><td>-</td><td>31.7</td><td>36.9</td></tr>
  <tr><td>TruthfulQA, PaLM 2-L</td><td>62.1</td><td>-</td><td>67.7</td><td>93.8</td></tr>
  <tr><td>TruthfulQA, gpt-3.5-turbo</td><td>79.8</td><td>-</td><td>82.5</td><td>94.9</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-chen-oracle-bars.png" style="max-height:350px" alt="USC against the oracle on eight benchmarks: orange USC bars inside hollow grey oracle bars, with a grey tick for greedy; the gap is largest on TruthfulQA with PaLM 2-L and on MATH"></div>
</div>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr 1fr 1fr; gap:18px">
<p class="plain" style="font-size:14.5px; margin:0"><b>Context length</b> caps how many responses fit in one prompt; SC can count any number.</p>
<p class="plain" style="font-size:14.5px; margin:0"><b>No confidence.</b> SC's vote share says how sure it is; USC returns only an index.</p>
<p class="plain" style="font-size:14.5px; margin:0"><b>One more call</b> to the model, though its reply is only a response index.</p>
<p class="plain" style="font-size:14.5px; margin:0"><b>Consistent is not best.</b> An oracle picking the best of the same 8 responses is far ahead of both methods.</p>
</div>
</div>

<p class="footnote">Chen et al. 2023 · §6 and App. A, Tables 7 to 11; PaLM 2-L, except gpt-3.5-turbo for BIRD-SQL, ARCADE and the last row. <b>Oracle</b>: always picks the best of the 8 responses, using the reference answer. SC on code: SC-Exec (ARCADE: fuzzy match). -: no vote possible. Chart ours from the same numbers</p>

Note:
Section 6 lists four limitations. First, self-consistency can use any number of samples as long as answers can be extracted, but USC is bounded by the model's context length, though the authors argue the sample counts used in practice fit. Second, the vote in self-consistency gives a confidence measure for free, the share of samples that agree, as Wang's Figure 5 showed; USC has none yet, and the authors suggest calibration as future work. Third, USC needs one more model call, though the reply is only an index, much shorter than any candidate. Fourth, shared with self-consistency: the most consistent response is not necessarily the best. Appendix A compares with an oracle that always selects the best of the same 8 responses. The gap is large: MATH 37.4 against 57.2, TruthfulQA with PaLM 2-L 67.7 against 93.8. So the 8 samples often contain a better answer than either method picks. The authors see task-specific criteria, like "most detailed", as one way to close that gap.


---


<!-- .slide: class="cover divider" data-visibility="hidden" -->

<p class="kicker">Reading 6 of 6</p>
<h1>DeepSeek-AI 2025</h1>
<p class="subtitle">DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning</p>
<p class="question">Can reinforcement learning alone teach a model to reason?</p>
<ol class="track" style="grid-template-columns: repeat(6, 1fr); gap: 12px"><li class="done">Wei 2022<span>chain of thought</span></li><li class="done">Wang 2022<span>self-consistency</span></li><li class="done">Kojima 2022<span>zero-shot</span></li><li class="done">Yao 2022<span>reason and act</span></li><li class="done">Chen 2023<span>free-text vote</span></li><li class="now">R1 2025<span>reinforcement learning</span></li></ol>

Note:
Reading 6 of 6. DeepSeek-AI, January 2025; we read the later, journal-style version, whose main text is short and whose supplementary material is long. We walk the main text in its own order. The abstract and the introduction. Then Section 2 on DeepSeek-R1-Zero: Group Relative Policy Optimization, with the comparison to PPO that the section points to, the objective, the advantage and the training settings; the reward design; and the results subsection, with the template, the AIME and length curves, the "aha moment" and the reflective-word counts. Then Section 3 on the multi-stage R1 pipeline, its stage-by-stage table, the limitations, the distilled models and a few supplementary slides.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · p. 1 · title and abstract</p>

## Abstract

<div class="cols wide-text">
<div class="fig"><img src="img/week-08-r1-p1.png" alt="Page 1 of the DeepSeek-R1 paper: the title, DeepSeek-AI as author, and the abstract"></div>
<div class="text">

<p class="plain">Chain of thought works on basic reasoning tasks, but it depends on human-written demonstrations, and models still fail on harder problems.</p>
<p class="plain">The claim: pure reinforcement learning, with no human-labelled reasoning traces, can teach a model to reason. Self-reflection, verification and changes of strategy emerge during training.</p>
<p class="plain">The model beats counterparts trained on human demonstrations on maths, coding contests and STEM questions, and its reasoning can be used to train smaller models.</p>

</div>
</div>

<p class="footnote">DeepSeek-AI 2025, "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning", arXiv:2501.12948, p. 1. <b>Reinforcement learning (RL)</b>: train on a reward given to the model's own outputs, not on text to copy. <b>Verifiable task</b>: one whose answer a program can check, such as a number, or code that must pass tests. <b>STEM</b>: science, technology, engineering and mathematics</p>

Note:
The abstract in one breath. General reasoning is a long-standing challenge; large language models and chain-of-thought prompting, Wei's paper from earlier today, did well on foundational reasoning tasks. But that success, the authors say, is heavily contingent on human-annotated demonstrations, and capabilities are still insufficient for complex problems. Their claim: reasoning can be incentivized through pure reinforcement learning, which removes the need for human-labelled reasoning trajectories. The RL framework leads to the emergence of advanced reasoning patterns, which they name as self-reflection, verification and dynamic strategy adaptation. The trained model does better on verifiable tasks, mathematics, coding competitions and STEM, than counterparts trained by supervised learning on human demonstrations. And the reasoning patterns of these large models can be used to guide smaller ones. Hold two words, "pure" and "emergent"; we check both against the recipe and the figures.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §1 · Introduction</p>

## Introduction

<div class="rows">
<table class="rules ens" style="font-size:17px">
  <tr><td>route to reasoning</td><td>where the reasoning comes from</td><td>the limit the paper names</td></tr>
  <tr><td>scale up pre-training</td><td>reasoning appears once the model is big enough</td><td>needs substantial compute</td></tr>
  <tr><td>chain-of-thought prompting</td><td>a few worked examples (Wei), or "Let's think step by step" (Kojima)</td><td rowspan="2">built on human-written traces: hard to scale, carries human cognitive biases, and caps the model at its human examples</td></tr>
  <tr><td>post-training on traces</td><td>fine-tuning on high-quality, multi-step reasoning written for the model</td></tr>
  <tr><td>R1-Zero (§2)</td><td>RL on DeepSeek-V3-Base with GRPO; reward only for a correct final answer; no fine-tuning before RL</td><td>hard to read, mixes English and Chinese, weak at writing and open-domain questions</td></tr>
  <tr><td>R1 (§3)</td><td>several stages: rejection sampling, RL and supervised fine-tuning, adding non-reasoning data</td><td>listed in §6 (later)</td></tr>
</table>
<p class="plain" style="font-size:19px">The hypothesis behind skipping fine-tuning: human-defined reasoning patterns may limit what the model explores, and unrestricted RL may let new reasoning strategies emerge.</p>
</div>

<p class="footnote">DeepSeek-AI 2025 · §1. Table ours, from §1. <b>Pre-training</b>: next-token training on a large text corpus. <b>Post-training</b>, <b>supervised fine-tuning (SFT)</b>: further training to copy chosen example outputs. <b>Rejection sampling</b>: sample many outputs and keep only the good ones as training data. <b>GRPO</b>: the RL method, next slides</p>

Note:
The introduction is one argument in four steps, and the table follows it row by row. First row: reasoning abilities can emerge when models are scaled up, citing Wei's emergent-abilities paper and Kaplan's scaling laws, but that takes substantial pre-training compute. Second and third rows: chain-of-thought prompting, either with carefully designed few-shot examples or a minimal prompt such as "Let's think step by step", both earlier readings today, and post-training on high-quality multi-step reasoning trajectories, citing GPT-4 and Chung's instruction-tuning paper. The limit is shared: dependence on human-annotated traces hinders scaling and introduces cognitive biases, and copying human thought caps performance at the human exemplars, ruling out better, non-human-like reasoning paths. Fourth row: their answer, R1-Zero, built on DeepSeek-V3-Base with GRPO, rewarded only on the correctness of final predictions, with no constraint on the reasoning and with the usual supervised fine-tuning skipped. (Ours: Section 2.2 also adds a format reward, so "only" is loose.) The hypothesis is the line under the table. R1-Zero writes longer responses with verification, reflection and alternative approaches, but it has poor readability, mixes English and Chinese within one chain of thought, and its rule-based RL is narrowly focused on reasoning, so writing and open-domain question answering are weak. Last row: DeepSeek-R1, a multi-stage pipeline of rejection sampling, RL and supervised fine-tuning that keeps the reasoning and aligns behaviour with human preferences through non-reasoning data. They also release distilled smaller models.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.1, and Fig. 3 in Supplementary A.3</p>

## Group Relative Policy Optimization

<div class="rows">
<div style="text-align:center"><img src="img/week-08-r1-grpo.png" style="width:64%; height:auto; margin:0" alt="Fig. 3: top, PPO: a question q goes to the policy model, which writes one output o; a reference model, a reward model and a value model read o; the KL and the reward give r, the value model gives v, and GAE turns r and v into the advantage A. Bottom, GRPO: the policy writes a group of outputs o1 to oG; the reference and reward models score them into r1 to rG; a group computation turns these into advantages A1 to AG. No value model"><p class="figcap">Fig. 3: "Demonstration of PPO and our GRPO. GRPO foregoes the value model, instead estimating the advantages from group scores."</p></div>
<div style="display:grid; grid-template-columns: 1fr 1fr 1fr; gap:22px">
<p class="plain" style="font-size:17px; margin:0"><b>PPO</b> samples one output $o$ for a question $q$. A <b>value model</b>, as large as the policy, predicts at each token the reward still to come, $v$. GAE combines $r$ and $v$ into the advantage $A$.</p>
<p class="plain" style="font-size:17px; margin:0"><b>GRPO</b> samples a group of outputs $o_1, \ldots, o_G$ for the same $q$ and scores each one, $r_1, \ldots, r_G$. Each output's advantage is its score relative to the group. There is no value model.</p>
<p class="plain" style="font-size:17px; margin:0"><b>Why drop the value model.</b> It adds a second large network to train. And predicting the final reward from part of a long answer is hard when later text can revise what came before.</p>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.1 and Supplementary A.3. GRPO is from Shao et al. 2024 (DeepSeekMath), PPO from Schulman et al. 2017; both in Week 4. <b>Policy model</b>: the language model being trained. <b>Advantage</b>: how much better an output did than expected. <b>GAE</b>: generalized advantage estimation. Yellow boxes: trained; blue: frozen</p>

Note:
The section opens with what GRPO is for: it was proposed in DeepSeekMath to simplify PPO and cut its resource use, and the main text sends us to the supplementary comparison, whose figure is on the slide. Top row, PPO: one output per question; a reference model gives a KL penalty and a reward model a score, summed into r; a value model, which is trained alongside the policy and is usually about as large, gives v, its prediction of the reward still to come from each token; GAE turns r and v into the advantage A. Bottom row, GRPO: sample a group of outputs for the same question, score each, and compute each advantage from the group's scores. The value model is gone. The supplementary gives two reasons. The value model is a big memory and compute cost. And its job, predicting the final reward from the tokens so far, is hard when only the final outcome is rewarded, and harder for long chains of thought, where the model reflects and revises, so early text may later be contradicted. A second difference, also from the supplementary: PPO adds a per-token KL penalty to the reward, which may implicitly penalize long responses, while GRPO adds a KL estimate directly to the loss. Their experiment there, on MATH with a 16B mixture-of-experts coder model: PPO with the usual GAE setting lambda 0.95 does considerably worse than GRPO; tuned to lambda 1.0 it comes close. So GRPO's case is cost and less tuning, not a higher ceiling.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.1 · the objective</p>

## Group Relative Policy Optimization

<div class="rows">
<div class="eq" style="font-size:20px">$$\begin{aligned}
\mathcal{J}_{GRPO}(\theta) &= \mathbb{E}\left[q \sim P(Q),\ \{o_i\}_{i=1}^G \sim \pi_{\theta_{old}}(O|q)\right] \\
&\quad \frac{1}{G}\sum_{i=1}^G \Bigg( \min\left( \frac{\pi_\theta(o_i|q)}{\pi_{\theta_{old}}(o_i|q)} A_i,\ \text{clip}\left( \frac{\pi_\theta(o_i|q)}{\pi_{\theta_{old}}(o_i|q)}, 1-\epsilon, 1+\epsilon \right) A_i \right) - \beta\, \mathbb{D}_{KL}\left(\pi_\theta \,||\, \pi_{ref}\right)\Bigg), \\
\mathbb{D}_{KL}\left(\pi_\theta \,||\, \pi_{ref}\right) &= \frac{\pi_{ref}(o_i|q)}{\pi_\theta(o_i|q)} - \log\frac{\pi_{ref}(o_i|q)}{\pi_\theta(o_i|q)} - 1
\end{aligned}$$</div>
<dl class="where" style="font-size:18px">
<dt>$q \sim P(Q)$, $\mathbb{E}$</dt><dd>a question drawn from the training questions; $\mathbb{E}$ averages over questions and their sampled groups</dd>
<dt>$o_1, \ldots, o_G$</dt><dd>a group of $G$ outputs $O$ for $q$, sampled from the old policy $\pi_{\theta_{old}}$ ($G = 16$ in R1-Zero)</dd>
<dt>$\pi_\theta(o_i|q)$</dt><dd>the probability that the policy being trained, with weights $\theta$, gives output $o_i$</dd>
<dt>$\pi_\theta / \pi_{\theta_{old}}$</dt><dd>the ratio: how much more likely $o_i$ is now than when it was sampled</dd>
<dt>$A_i$</dt><dd>the advantage of $o_i$: positive if it beat its group, negative if not (next slide)</dd>
<dt>$\text{clip}$, $\min$</dt><dd>cap the ratio at $1 \pm \epsilon$, a set range, and keep the smaller term, so one update cannot move an output's probability far</dd>
<dt>$\beta\, \mathbb{D}_{KL}$</dt><dd>a penalty, weighted by $\beta$, for drifting away from the reference policy $\pi_{ref}$</dd>
</dl>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.1, equations as printed. Maximising $\mathcal{J}$ raises the probability of outputs with $A_i \gt 0$ and lowers it for $A_i \lt 0$. The last line is an unbiased estimate of the KL divergence, computed per output (Supplementary A.3)</p>

Note:
The objective as printed, split over three lines of one display. Read it from the inside. For each question, sample a group of G outputs from the old policy, 16 in R1-Zero. For each output, take the ratio of its probability under the policy being trained to its probability under the policy that sampled it, and multiply by the advantage. Clip the ratio to the range one minus epsilon to one plus epsilon, multiply that by the advantage too, and keep the smaller of the two products. That is PPO's clipped objective, from Week 4: it stops one batch from moving an output's probability very far. Average over the group, and subtract beta times a KL term that keeps the policy near a reference policy. The third line is the KL estimator the paper uses, computed from the two probabilities of the same output. The paper gives no clip range epsilon for R1-Zero. For the first RL stage of R1 it prints "the GRPO clip ratio epsilon to 10", which is huge next to PPO's usual 0.2 (ours: it may be a typo or a different convention, and the paper does not explain it); it adds that the clip ratio matters, since too low truncates the gradients of many tokens and too high can make training unstable.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.1 · the advantage</p>

## Group Relative Policy Optimization

<div class="rows">
<div class="eq">$$A_i = \frac{r_i - \mathrm{mean}(\{r_1, r_2, \cdots, r_G\})}{\mathrm{std}(\{r_1, r_2, \cdots, r_G\})}$$</div>
<dl class="where">
<dt>$r_i$</dt><dd>the reward of output $o_i$; in this example 1 if the final answer is right and 0 if not</dd>
<dt>mean, std</dt><dd>the average and the standard deviation of the $G$ rewards for the same question</dd>
</dl>
<div class="cols" style="grid-template-columns: 1fr 1fr; align-items:start">
<div class="text">
<table class="rules tight" style="font-size:18px">
  <tr><td>What is 17 × 19?</td><td>final answer</td><td>$r_i$</td><td>$A_i$</td><td></td></tr>
  <tr><td>$o_1$</td><td>323</td><td>1</td><td>$+1$</td><td><span class="adv"><i class="pos" style="width:44px"></i></span></td></tr>
  <tr><td>$o_2$</td><td>324</td><td>0</td><td>$-1$</td><td><span class="adv"><i class="neg" style="width:44px"></i></span></td></tr>
  <tr><td>$o_3$</td><td>323</td><td>1</td><td>$+1$</td><td><span class="adv"><i class="pos" style="width:44px"></i></span></td></tr>
  <tr><td>$o_4$</td><td>326</td><td>0</td><td>$-1$</td><td><span class="adv"><i class="neg" style="width:44px"></i></span></td></tr>
</table>
</div>
<div class="text">
<p class="plain" style="font-size:19px">The four rewards have mean 0.5 and standard deviation 0.5, so each right answer gets $A = +1$ and each wrong one $A = -1$.</p>
<p class="plain" style="font-size:19px">If all four were right, every $r_i - \mathrm{mean}$ would be 0: the question would give no training signal in that step.</p>
</div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.1. Example ours: the 17 × 19 question from Week 4, with $G = 4$ instead of 16 and the population standard deviation. <span class="sw blue"></span>pushed up, <span class="sw orange"></span>pushed down. The paper does not say what happens when std is 0</p>

Note:
The advantage is each output's reward, minus the group's average reward, divided by the group's standard deviation. So the baseline comes from the group itself, not from a learned value network. The example is ours, the 17 times 19 question we used through PPO and GRPO in Week 4, with four outputs instead of sixteen. Two outputs say 323 and get reward 1; two say 324 and 326 and get 0. The mean is 0.5 and the standard deviation 0.5, so the right answers get plus one and the wrong ones minus one: the objective on the previous slide pushes 323 up and the other two answers down. Dividing by the standard deviation puts every question on the same scale, whether its rewards are spread wide or narrow. The case on the right is ours and is worth saying: when every output in a group gets the same reward, all right or all wrong, every advantage is zero, so that question teaches nothing in that step. Questions that are too easy or too hard for the current model drop out on their own. (Ours: implementations usually add a small constant to the standard deviation to avoid dividing by zero; the paper does not say.)

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.1 · training DeepSeek-R1-Zero</p>

## Group Relative Policy Optimization

<div class="rows">
<table class="rules ens" style="font-size:17px">
  <tr><td>setting</td><td>value</td><td>what it means</td></tr>
  <tr><td>learning rate</td><td>3e-6</td><td>the size of each weight update</td></tr>
  <tr><td>KL coefficient $\beta$</td><td>0.001</td><td>the weight of the drift penalty in the objective</td></tr>
  <tr><td>sampling temperature</td><td>1</td><td>outputs are drawn from the model's unmodified distribution</td></tr>
  <tr><td>outputs per question $G$</td><td>16</td><td>the group that each output is compared against</td></tr>
  <tr><td>questions per step</td><td>32</td><td>so each update uses 32 × 16 = 512 outputs</td></tr>
  <tr><td>maximum output length</td><td>32,768 ▸ 65,536 tokens</td><td>raised at step 8.2k; accuracy and response length both jump there</td></tr>
  <tr><td>training length</td><td>10,400 steps</td><td>1.6 passes over the training questions</td></tr>
  <tr><td>reference policy $\pi_{ref}$</td><td>every 400 steps</td><td>replaced by the latest policy, so the KL penalty anchors to a recent model</td></tr>
  <tr><td>one rollout</td><td>8,192 outputs</td><td>split at random into 16 mini-batches of 512, each used once: 16 updates per rollout, so $\pi_{\theta_{old}}$ lags $\pi_\theta$ by up to 15 updates</td></tr>
</table>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.1. Table ours, values as printed. <b>Step</b>: one policy update. <b>Pass</b> (epoch): one run through the training questions. <b>Rollout</b>: one round of sampling outputs from the current policy. Last row: our arithmetic, 8,192 / 512 = 16</p>

Note:
The training paragraph of Section 2.1, one row per number. Learning rate 3e-6, KL coefficient 0.001, sampling temperature 1 for rollouts, 16 outputs per question. The maximum length was 32,768 tokens before step 8.2k and 65,536 after; the paper says both performance and response length jump at that step, which we see on the next figures. Training ran 10,400 steps, 1.6 epochs. Each step has 32 unique questions, so a batch of 512 outputs. Every 400 steps the reference model in the KL term is replaced with the latest policy; the supplementary says this balances how far the policy can explore against stability, since over thousands of steps the policy can move far from where it started. To speed up training, each rollout generates 8,192 outputs, randomly split into 16 mini-batches and trained for a single inner epoch. The last column of that row is our arithmetic: 8,192 divided by 512 is 16 updates per rollout, so the old policy that sampled the outputs falls behind the policy being trained by up to 15 updates, and that gap is what the ratio and the clip in the objective handle.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.2 · Reward Design</p>

## Reward Design

<div class="rows">
<div class="eq">$$Reward_\text{rule} = Reward_\text{acc} + Reward_\text{format}$$</div>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr 1fr; gap:22px; align-content:start">
<div>
<p class="plain" style="font-size:21px; margin:0 0 8px 0"><b>$Reward_\text{acc}$, maths</b></p>
<p class="plain" style="font-size:18px; margin:0 0 12px 0">The final answer must be in a set format, such as a box, so a rule can compare it with the reference answer: 1 if it matches, 0 if not.</p>
<div class="task" style="font-size:16px; margin:0"><span class="cue">question: what is 17 × 19?</span><br>... so the product is $\boxed{323}$.<br><span class="cue">reference 323 ▸ match ▸ reward 1</span></div>
</div>
<div>
<p class="plain" style="font-size:21px; margin:0 0 8px 0"><b>$Reward_\text{acc}$, code</b></p>
<p class="plain" style="font-size:18px; margin:0 0 12px 0">A compiler runs the program against a suite of predefined test cases, which gives an objective verdict on correctness.</p>
<div class="task" style="font-size:16px; margin:0"><span class="cue">problem: print the sum of two integers</span><br>a, b = map(int, input().split())<br>print(a + b)<br><span class="cue">test "1 2" ▸ 3 ✓, test "5 7" ▸ 12 ✓</span></div>
</div>
<div>
<p class="plain" style="font-size:21px; margin:0 0 8px 0"><b>$Reward_\text{format}$</b></p>
<p class="plain" style="font-size:18px; margin:0 0 12px 0">The reasoning must sit between the think tags, so it is marked off for reading and later analysis.</p>
<div class="task" style="font-size:16px; margin:0">&lt;think&gt; 17 × 20 = 340, minus 17 &lt;/think&gt;<br>&lt;answer&gt; 323 &lt;/answer&gt;<br><span class="cue">reasoning inside the tags ▸ format reward</span></div>
</div>
</div>
<p class="plain" style="font-size:19px">The two rewards have equal weight. No neural reward model, outcome- or process-based, is used on reasoning tasks: such models get gamed during large-scale RL, and retraining them costs compute and complicates the pipeline.</p>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.2; the 1 and 0 for maths are from Supplementary B.3 (RL data). Examples ours. <b>Neural reward model</b>: a network trained to score outputs; <b>outcome-based</b> scores the final answer, <b>process-based</b> each step. <b>Reward hacking</b>: the policy finds outputs that score high without being good</p>

Note:
The reward is the source of the training signal, the paper says, so it decides the direction of optimization. For R1-Zero it is rule-based, for maths, code and logic data, and has two parts. Accuracy rewards check whether the response is correct. For maths problems with a deterministic result, the model must give the final answer in a specified format, for example in a box, so a rule can verify it; the supplementary says the reward is 1 if the answer matches the reference and 0 otherwise. For code competition prompts, a compiler runs the response against predefined test cases. Format rewards require the reasoning to be enclosed in the think tags, which the paper says makes the thought process explicit, for interpretability and later analysis. The two are added with equal weight. The paper deliberately uses no neural reward model, outcome or process, on reasoning tasks: it observed that such models are susceptible to reward hacking in large-scale RL, and retraining them takes substantial compute and complicates the pipeline. The supplementary shows a reward-hacking curve, which we meet in the later appendix slides. All three examples are ours.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.3 · the template, Table 1</p>

## Incentivize Reasoning Capability in LLMs

<div class="rows">
<div class="text">
<div class="task" style="font-size:18px; margin:0 0 10px 0"><span class="k">the prompt</span><span class="cue">A conversation between User and Assistant. The user asks a question, and the Assistant solves it. The assistant first thinks about the reasoning process in the mind and then provides the user with the answer. The reasoning process and answer are enclosed within &lt;think&gt;...&lt;/think&gt; and &lt;answer&gt;...&lt;/answer&gt; tags, respectively, i.e., &lt;think&gt; reasoning process here &lt;/think&gt; &lt;answer&gt; answer here &lt;/answer&gt;. User:</span> What is 17 × 19? <span class="cue">Assistant:</span></div>
<div class="task" style="font-size:18px; margin:0 0 22px 0"><span class="k">the model's reply, and how the two rewards of §2.2 read it</span>&lt;think&gt; 17 × 20 = 340, and 340 − 17 = 323. &lt;/think&gt; &lt;answer&gt; 323 &lt;/answer&gt;<br><span class="cue">format reward: the reasoning is inside the think tags ✓ · accuracy reward: 323 matches the reference ✓</span></div>
</div>
<div style="display:grid; grid-template-columns: 1fr 1fr 1fr; gap:22px">
<p class="plain" style="font-size:19px; margin:0"><b>Asked for:</b> a structure only. Reasoning first, then the answer, each inside its tags.</p>
<p class="plain" style="font-size:19px; margin:0"><b>Left out:</b> worked examples (Wei), "Let's think step by step" (Kojima), and any strategy such as checking or reflecting.</p>
<p class="plain" style="font-size:19px; margin:0"><b>Why:</b> to avoid content-specific biases, and to watch how the model's reasoning develops by itself during RL.</p>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.3 and Table 1 (printed in §2.1), word for word. Grey: the fixed template, and the reward checks; black: the question that replaces "prompt", and a model reply (both ours). The model being trained is DeepSeek-V3-Base, with no fine-tuning before RL</p>

Note:
Section 2.3 opens with the template, Table 1 in the paper. RL is applied to DeepSeek-V3-Base with a straightforward template that requires the model to produce a reasoning process first and then the final answer. The grey text is the template word for word; the paper prints "prompt" in red where the question goes, and we have put our 17 times 19 question in its place, with a short reply of the kind the format asks for. The point of the slide is what is missing. There are no worked examples as in Wei, no trigger phrase as in Kojima, and no suggested strategy. The authors say they intentionally limit the constraints to this structural format, avoiding content-specific biases, so that they can observe the model's natural progression during RL. Keep that in mind for the next three slides: whatever behaviour appears was not written into the prompt.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.3 · Fig. 1</p>

## Incentivize Reasoning Capability in LLMs

<div class="rows">
<div style="text-align:center"><img src="img/week-08-r1-fig1-aime.png" style="width:94%; height:auto; margin:0" alt="Fig. 1: left, R1-Zero's AIME pass at 1 rising from about 0.16 to about 0.78 and cons at 16 rising from about 0.25 to 0.87 over 10,000 training steps, above the human participants line at about 0.38; right, the average response length growing from about 500 to about 13,000 tokens, with a jump near step 8,400"></div>
<div style="display:grid; grid-template-columns: 1fr 1fr; gap:28px">
<p class="plain" style="font-size:17px; margin:0"><b>(a) AIME 2024 accuracy.</b> <span class="sw" style="background:#0000ff"></span>pass@1, the share of single sampled answers that are right, rises from 15.6% to 77.9%. <span class="sw" style="background:#ff0000"></span>cons@16, the majority answer of 16 samples (Wang's self-consistency), reaches 86.7%. <span class="sw dash" style="background:repeating-linear-gradient(180deg, #008000 0 4px, transparent 4px 7px)"></span>The average human contestant scores about 38%.</p>
<p class="plain" style="font-size:17px; margin:0"><b>(b) Average response length</b> on the training questions grows from about 500 to about 13,000 tokens, with no instruction to write more. The jump near step 8.2k is where the length cap was raised from 32,768 to 65,536 tokens.</p>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · Fig. 1 and §2.3. <b>AIME 2024</b>: 30 problems from a US high-school maths competition, each with an integer answer. <b>pass@1</b>: correctness averaged over several samples per problem. <b>cons@16</b>: accuracy of the most common of 16 answers. Human line and lengths read off the figure. Ours: one problem is 3.3 points, and 86.7% is 26 of 30</p>

Note:
Figure 1 has two panels. Left: accuracy on AIME 2024 through training. The blue curve is pass@1, which the paper reports going from 15.6 percent at the start to 77.9 percent. The red curve is cons@16, the majority vote over sixteen samples, which is Wang's self-consistency from earlier today; the paper reports 86.7 percent, and says this significantly surpasses the average of all human competitors, the green dashed line. Evaluation samples at temperature 0.6 with top-p 0.95 and averages correctness over the samples, because greedy decoding gave repetitive outputs and unstable numbers for long reasoning models. Right: the average length of responses on the training set grows steadily, which the paper reads as the model learning by itself to spend more thinking time, generating hundreds to thousands of tokens. The jump near step 8.2k lines up with the length cap being raised from 32,768 to 65,536 tokens, which the paper mentions in its training details. The text adds that R1-Zero also does well on coding competitions and graduate-level biology, physics and chemistry, shown in Fig. 10 of the supplementary. Caveats, ours. AIME 2024 has 30 problems, so one problem is 3.3 points, and the red curve sits flat at 26 of 30 from about step 8,400. The figure says cons@16 while the supplementary defines the AIME consensus number with 64 samples; the paper does not reconcile them. And Week 4 showed that the loss itself can lengthen responses, so length alone does not show better reasoning.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.3 · Table 2</p>

## Incentivize Reasoning Capability in LLMs

<div class="cols" style="grid-template-columns: 1.6fr 0.4fr; align-items:start">
<div class="text">
<table class="rules" style="font-size:16px; text-align:left">
  <tr><td>Question: If $a \gt 1$, then the sum of the real solutions of $\sqrt{a - \sqrt{a + x}} = x$ is equal to</td></tr>
  <tr><td>Response: <code>&lt;think&gt;</code><br>
  To solve the equation $\sqrt{a - \sqrt{a + x}} = x$, let's start by squaring both $\cdots$<br>
  $\left(\sqrt{a - \sqrt{a + x}}\right)^2 = x^2 \implies a - \sqrt{a + x} = x^2.$<br>
  Rearrange to isolate the inner square root term:<br>
  $(a - x^2)^2 = a + x \implies a^2 - 2ax^2 + (x^2)^2 = a + x \implies x^4 - 2ax^2 - x + (a^2 - a) = 0$<br>
  $\ldots$<br>
  <b style="color:#f47230">Wait, wait. Wait. That's an aha moment I can flag here</b>.<br>
  Let's reevaluate this step-by-step to identify if the correct sum can be $\cdots$<br>
  We started with the equation: $\sqrt{a - \sqrt{a + x}} = x$<br>
  First, let's square both sides: $a - \sqrt{a + x} = x^2 \implies \sqrt{a + x} = a - x^2$<br>
  Next, I could square both sides again, treating the equation: $\cdots$<br>
  $\ldots$</td></tr>
</table>
</div>
<div class="text">
<p class="plain" style="font-size:16px; margin:0 0 10px 0"><b>1.</b> Squares both sides, then squares again, and reaches an equation of degree four in $x$.</p>
<p class="plain" style="font-size:16px; margin:0 0 10px 0"><b>2.</b> Stops itself: "Wait, wait. Wait."</p>
<p class="plain" style="font-size:16px; margin:0 0 10px 0"><b>3.</b> Starts again from the original equation, step by step.</p>
<p class="plain" style="font-size:15px; margin:0; color:#555">Ours: the printed steps of the second pass repeat the first, and the cut lines show no slip being caught.</p>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.3, Table 2, as printed, with the paper's own cuts ($\cdots$, $\ldots$); the paper colours the "Wait" line red. Caption: "an intermediate version of DeepSeek-R1-Zero. The model learns to rethink using an anthropomorphic tone"</p>

Note:
Table 2, retyped as printed, including the paper's own cuts. Walk the three steps on the right. The model squares both sides, isolates the inner root, squares again and reaches a quartic in x. Then the highlighted line: "Wait, wait. Wait. That's an aha moment I can flag here", and it re-evaluates step by step from the original equation. The caption calls this an intermediate version of R1-Zero that learns to rethink using an anthropomorphic tone, and adds that it was an aha moment for the authors too. The text calls the self-evolution of R1-Zero an example of how RL can autonomously enhance reasoning: the model is given the right incentives rather than taught how to solve the problem. Be careful with what the table itself shows, ours. The first squaring step is correct, and the second pass repeats the same steps, so in the printed lines no mistake is caught. That the model "learns to rethink" rests on one chosen example plus the word counts on the next slide, and we found no result in the paper on whether answers after a "wait" are more often right.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2.3 · Fig. 9 in Supplementary C.2</p>

## Incentivize Reasoning Capability in LLMs

<div class="rows">
<div style="display:grid; grid-template-columns: 1fr 1fr; gap:28px; align-items:end">
<div style="text-align:center"><img src="img/week-08-r1-wait1.png" style="width:78%; height:auto; margin:0" alt="Fig. 9 (a): frequency of reflection words against training steps, around 1,000 to 2,000 until step 4,000, then rising to between 5,000 and 10,000, with a peak near 14,000 at step 9,800"><p class="figcap">(a) frequency of the reflective words</p></div>
<div style="text-align:center"><img src="img/week-08-r1-wait2.png" style="width:78%; height:auto; margin:0" alt="Fig. 9 (b): frequency of the word wait against training steps, near zero until step 4,000, under 200 until step 7,800, then about 900 at step 8,200 and 1,500 at step 8,600, falling back to between 100 and 1,000"><p class="figcap">(b) frequency of the word "wait"</p></div>
</div>
<div style="display:grid; grid-template-columns: 1fr 1fr; gap:28px">
<p class="plain" style="font-size:16px; margin:0">(a) Counts of "wait", "mistake", "however", "but", "retry", "error", "verify", "wrong", "evaluate" and "check", a list merged from three human experts' suggestions. They rise 5- to 7-fold over training.</p>
<p class="plain" style="font-size:16px; margin:0">(b) "Wait" is nearly absent early, appears now and then between steps 4,000 and 7,000, and spikes after step 8,000. The paper calls this the "aha moment".</p>
</div>
<p class="plain" style="font-size:16px; margin:0; color:#555">Ours: the counts are raw, while responses grew about 20 times longer over the same steps (Fig. 1b); and the "wait" spike starts at step 8.2k, the step at which the length cap was raised.</p>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.3 and Fig. 9 (Supplementary C.2), "Evolution of reasoning behaviors during training". y-axes: raw counts; the paper does not say over how many responses they are counted</p>

Note:
The main text points to this supplementary figure, Fig. 9, twice: for the claim that R1-Zero increasingly uses reflective reasoning, and for the claim that the aha moment is a sudden increase in the word "wait". Left: counts of ten reflective words, chosen by three human experts who each proposed words that were then merged into one list. The paper says the count rises 5- to 7-fold from the start of training, and reads this as RL generating long intermediate reasoning. Right: the word "wait" alone. The paper says it was nearly absent early, used occasionally between steps 4,000 and 7,000, and spiked after step 8,000, and concludes that the model learns different forms of reflection at specific stages. Two cautions, ours. The counts are not normalized: over the same steps the average response grew from about 500 to about 13,000 tokens, roughly twenty times, so a 5- to 7-fold rise in raw counts is consistent with these words becoming rarer per token. And the "wait" spike begins at the plotted point at step 8.2k, which is when the maximum length was raised and when, the paper says, accuracy and length both jumped. Neither caution shows the behaviour is unimportant; they show that these figures alone cannot separate it from longer outputs.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §3 · Fig. 2</p>

## DeepSeek-R1

<div class="rows">
<div style="text-align:center"><img src="img/week-08-r1-fig2-pipeline.png" style="width:80%; height:auto; margin:0" alt="Fig. 2: four columns. Left: DeepSeek V3 Base, RL on reasoning prompts with accuracy and format rewards, gives R1-Zero; its samples are filtered for accuracy and format and refined by DeepSeek-V3 and humans. Second: V3 Base, SFT on cold-start long chain-of-thought data, gives Dev-1; RL on reasoning prompts with rule-based and language-consistency rewards gives Dev-2. Third and fourth: samples from Dev-2 (reasoning) and from DeepSeek-V3 (non-reasoning) are used for SFT of V3 Base, giving Dev-3; RL on diverse prompts with rule-based and preference rewards gives R1"><p class="figcap">Fig. 2: "The multi-stage pipeline of DeepSeek-R1." Purple: models; grey: prompts and responses; dark blue: training steps</p></div>
<p class="plain" style="font-size:18px; margin:0">R1-Zero reasons well but reads poorly and mixes English and Chinese, because DeepSeek-V3-Base was trained on many languages, mostly those two. R1 keeps the reasoning and fixes the reading, in four stages.</p>
</div>

<p class="footnote">DeepSeek-AI 2025 · §3, Fig. 2. <b>SFT</b>: supervised fine-tuning. <b>CoT</b>: chain of thought. <b>DeepSeek-V3</b>: the chat model built on V3 Base. <b>Dev-1, Dev-2, Dev-3</b>: intermediate checkpoints. Next slide: each stage in words</p>

Note:
Section 3 opens with the reason for a second model. R1-Zero has strong reasoning, but poor readability and language mixing, because DeepSeek-V3-Base was trained on several languages, especially English and Chinese. Figure 2 is the pipeline. Read the columns left to right. Left: R1-Zero, as in Section 2, then its samples are filtered for accuracy and format and refined by DeepSeek-V3 and by humans. Second column: V3 Base is fine-tuned on that cold-start long chain-of-thought data, giving Dev-1, and RL on reasoning prompts with rule-based and language-consistency rewards gives Dev-2. Third and fourth columns: reasoning samples from Dev-2 and non-reasoning samples from DeepSeek-V3 are used to fine-tune V3 Base again, giving Dev-3, and a last RL stage on diverse prompts with rule-based and preference rewards gives R1. In the paper's words: thousands of cold-start examples with a conversational, human-aligned thinking process; RL for that style and language consistency; rejection sampling and SFT with reasoning and non-reasoning data, for writing as well; and a second RL stage for helpfulness and harmlessness while refining reasoning.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §2, §3 and Supplementary B.3 · step by step, R1-Zero to Dev-2</p>

## DeepSeek-R1

<div class="rows">
<table class="rules" style="font-size:17px">
  <tr><td style="width:24%">stage</td><td>what is done</td><td style="width:23%">what changes in Table 3</td></tr>
  <tr><td><span class="sw grey"></span><b>0 · R1-Zero</b>, the prerequisite<br>from V3 Base, no SFT</td><td>GRPO with rule rewards only: accuracy (the final maths answer checks out, the code passes its tests) and format (reasoning inside &lt;think&gt; tags, the answer inside &lt;answer&gt; tags). Its chains of thought grow long, with checking and reflection, but are hard to read and mix English and Chinese. Its samples seed stage 1.</td><td>AIME 2024: 77.9</td></tr>
  <tr><td><span class="sw" style="background:#b3d1f4"></span><b>1 · cold-start SFT ▸ Dev-1</b><br>from V3 Base, 2–3 epochs</td><td>Fine-tune on thousands of long chains of thought: R1-Zero samples kept if correct and readable, rewritten by DeepSeek-V3 and humans into a first-person, conversational, one-language style with a summary at the end.</td><td>IF-Eval 46.6 ▸ 71.7, ArenaHard 53.6 ▸ 77.0; AIME 77.9 ▸ 59.0, which the paper puts down to the small dataset</td></tr>
  <tr><td><span class="sw" style="background:#6ea6ea"></span><b>2 · reasoning RL ▸ Dev-2</b><br>from Dev-1</td><td>GRPO as for R1-Zero, on maths, code, STEM and logic prompts, with the rule rewards plus a language reward: the share of chain-of-thought words in the question's language.</td><td>AIME 59.0 ▸ 74.0, still below R1-Zero; Codeforces rating 1534 ▸ 1687</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:0">The paper on the first-person style of stage 1: the "vivid reasoning patterns primarily reflect DeepSeek-engineered heuristics", not human-like intelligence acquired by the model.</p>
</div>

<p class="footnote">DeepSeek-AI 2025 · §2.2, §3, Table 3, Supp. B.3 and B.4.2. Walk ours. <b>SFT</b>: supervised fine-tuning on fixed examples. <b>IF-Eval</b>: following format instructions; <b>ArenaHard</b>: open questions judged by GPT-4; <b>AIME 2024</b>: 30 competition maths problems; <b>Codeforces</b>: contest programming, as a rating</p>

Note:
The pipeline step by step, with the number from Table 3 that each step moves. Step zero is the prerequisite, R1-Zero: GRPO straight on V3 Base with no fine-tuning first, rewarded only by rules, accuracy and format. Its chains of thought grow long and reflective and it reaches 77.9 on AIME 2024, but they are hard to read and mix English and Chinese, and its samples are what bootstraps everything after. Stage 1, the cold start, produces Dev-1: V3 Base fine-tuned for two to three epochs on thousands of long chains of thought, R1-Zero samples kept if correct and readable, then rewritten by DeepSeek-V3 and by humans into a first-person, conversational style in one language, with a summary at the end. Instruction following jumps, IF-Eval from 46.6 to 71.7 and ArenaHard from 53.6 to 77.0, but AIME drops from 77.9 to 59.0, which the paper puts down to the limited size of the cold-start data. The supplementary says the first-person style is a product choice and that the vivid reasoning patterns reflect DeepSeek-engineered heuristics; set that beside the aha moment from Section 2. Stage 2, reasoning RL, produces Dev-2: the same rule-based GRPO as R1-Zero, now from Dev-1, on maths, code, STEM and logic, plus the language-consistency reward. AIME comes back to 74.0, still below R1-Zero's 77.9 (ours), and the Codeforces rating climbs from 1534 to 1687.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §3 and Supplementary B.3 · step by step, Dev-3 to R1</p>

## DeepSeek-R1

<div class="rows">
<table class="rules" style="font-size:17px">
  <tr><td style="width:24%">stage</td><td>what is done</td><td style="width:23%">what changes in Table 3</td></tr>
  <tr><td><span class="sw" style="background:#257de0"></span><b>3 · rejection sampling and SFT ▸ Dev-3</b><br>from V3 Base again, 2–3 epochs</td><td>About 800K examples. Reasoning, about 600K: several answers per prompt sampled from Dev-2, only the correct ones kept, checked by rules or, where no rule fits, by DeepSeek-V3 against the reference answer; chains with mixed languages, long paragraphs or code blocks dropped. Non-reasoning, about 200K: writing, factual questions, questions about the model itself and translation from DeepSeek-V3's SFT data, plus program repair and web front-end work; V3 writes a chain of thought for harder prompts, none for "hello".</td><td>AlpacaEval 2.0 55.8 ▸ 62.1, Aider-Polyglot 25.6 ▸ 44.8</td></tr>
  <tr><td><span class="sw" style="background:#154f92"></span><b>4 · final RL ▸ R1</b><br>from Dev-3, 1,700 steps, temperature 0.7</td><td>GRPO on reasoning and general prompts. Reasoning: the rule rewards. General: the helpful reward model, which scores only the final summary, and the safety reward model, which scores the whole response, chain of thought included. The language reward on everything. General data and preference rewards only in the last 400 steps, because longer use led to reward hacking.</td><td>AIME 79.8, Codeforces rating 2029, AlpacaEval 87.6, ArenaHard 92.3; R1-Zero stays best on GPQA Diamond and CNMO</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:0">Stage 3 starts again from V3 Base, so the weights from stage 2 are not kept, only its samples (ours, from Fig. 2).</p>
</div>

<p class="footnote">DeepSeek-AI 2025 · §3, Table 3, Supp. B.3.3 and B.5. Walk ours. <b>Rejection sampling</b>: sample several responses per prompt and keep only the correct ones; Supp. Table 5 counts 804,745 SFT examples. <b>AlpacaEval 2.0</b>: chat answers judged against a reference model; <b>Aider-Polyglot</b>: code edits in several languages</p>

Note:
The second half of the walk. Stage 3, rejection sampling and fine-tuning, produces Dev-3, and starts from V3 Base again, not from Dev-2 (ours, from Figure 2): what carries over from stage 2 is its samples, not its weights. About 800 thousand examples, two to three epochs. The reasoning part, about 600 thousand: for each prompt several answers are sampled from Dev-2 and only the correct ones kept; most are checked by rules, and where no rule fits, DeepSeek-V3 compares the answer with the reference, a generative reward model; chains of thought with mixed languages, long paragraphs or code blocks are filtered out. The non-reasoning part, about 200 thousand, reuses DeepSeek-V3's fine-tuning data for writing, factual questions, self-cognition and translation, and adds software engineering, program repair and front-end web development; V3 writes a chain of thought for some prompts, but a simple "hello" gets none. AlpacaEval rises from 55.8 to 62.1 and Aider-Polyglot from 25.6 to 44.8. Stage 4, the final RL, produces R1: 1,700 GRPO steps from Dev-3 at temperature 0.7, on reasoning prompts with the rule rewards and on general prompts with the helpful reward model, which looks only at the final summary, and the safety reward model, which looks at the whole response. The language reward applies throughout. General data and the preference rewards enter only in the last 400 steps, because longer training with them led to reward hacking, which the Training Details slides show. R1 ends at 79.8 on AIME, a Codeforces rating of 2029, 87.6 on AlpacaEval and 92.3 on ArenaHard; R1-Zero is still the best of the five on GPQA Diamond and CNMO 2024.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §3.1 · Model-based Rewards</p>

## Model-based Rewards

<div class="rows">
<table class="rules ens" style="font-size:17px">
  <tr><td>data</td><td>example prompt</td><td>can a rule check the answer?</td><td>reward</td></tr>
  <tr><td>reasoning: maths, code, logic</td><td>What is 17 × 19?</td><td>yes: compare with 323, or run the code's tests</td><td>rules (§2.2)</td></tr>
  <tr><td>general: writing, chat, safety</td><td>Suggest a name for a bakery.</td><td>no: many answers are fine, some better than others</td><td>reward models (this slide)</td></tr>
</table>
<p class="plain" style="font-size:16px; margin:0">"For general data, we resort to reward models to capture human preferences in complex and nuanced scenarios." Reasoning data never gets one, because the paper found reward models open to reward hacking in large-scale RL (§2.2). They are used only in the final RL stage, in its last 400 steps.</p>
<p class="plain" style="font-size:16px; margin:0">$RM$: a reward model, DeepSeek-R1's architecture with an extra head that outputs one score.</p>
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; gap:26px">
<div>
<div class="eq" style="font-size:20px; margin:0">$$Reward_{helpful} = RM_{helpful}(Response_A, Response_B)$$</div>
<p class="plain" style="font-size:16px; margin:0 0 8px 0"><b>Helpful</b>: trained on 66,000 pairs $Response_A, Response_B$, two answers to one query, to score the better one higher. DeepSeek-V3 judges each pair four times, with A and B swapped at random; a pair is kept only if the mean gap $\Delta$ exceeds 1. It reads only the final summary.</p>
<div class="task" style="font-size:14px; margin:0"><span class="cue">query:</span> suggest a name for a bakery<br><span class="cue">four judgements, B over A:</span> +2, +1, +2, +1<br><span class="cue">mean 1.5 &gt; 1 ▸ pair kept, B preferred</span></div>
</div>
<div>
<div class="eq" style="font-size:20px; margin:0">$$Reward_{safety} = RM_{safety}(Response)$$</div>
<p class="plain" style="font-size:16px; margin:0 0 8px 0"><b>Safety</b>: trained on 106,000 prompts, each with one $Response$ labelled safe or unsafe by set guidelines, one answer at a time. It reads the whole response, reasoning included.</p>
<div class="task" style="font-size:14px; margin:0"><span class="cue">response:</span> &lt;think&gt; ... &lt;/think&gt; summary ...<br><span class="cue">safety model reads both parts ▸ safe or unsafe</span></div>
</div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · §3.1. Examples ours; the paper does not give the judgement scale. Both models: batch 256, learning rate 6e-6, one epoch, inputs up to 8,192 tokens in training. Chosen and rejected answers are balanced in length. Each general query belongs to the helpful or the safety set and gets that set's reward</p>

Note:
Why a reward model at all. Everything so far was scored by rules: a maths answer is compared with the reference, code is run against its tests. That works for reasoning data, where there is one right answer to check. General data, such as writing, chat and safety questions, has no such answer: many replies to "suggest a name for a bakery" are fine and some are better, so a rule cannot score them. The paper's opening line: for general data, we resort to reward models to capture human preferences in complex and nuanced scenarios. The reverse also holds: Section 2.2 says they do not apply neural reward models, outcome or process, to reasoning tasks, because those are susceptible to reward hacking in large-scale RL and retraining them costs compute and complexity. So these two models are used only for general prompts, and only in the final RL stage, in its last 400 steps. They are built on the DeepSeek-V3 pipeline. Helpfulness looks only at the final summary, so that the score is about usefulness to the user and does not interfere with the reasoning. Harmlessness looks at the entire response, reasoning and summary, to catch risks, biases or harmful content anywhere in it. Helpful reward model: preference pairs are made by prompting DeepSeek-V3 in the Arena-Hard judging format; each pair is a query and two candidate answers; V3 is asked four times with the answers randomly assigned to A and B, against position bias; the four judgements are averaged and only pairs with a difference above 1 are kept. To limit length bias, chosen and rejected answers have comparable lengths across the dataset. 66,000 pairs, all non-reasoning prompts, from open datasets or users who consented. The model has R1's architecture plus a reward head that predicts a scalar score. Safety reward model: 106,000 prompts with model answers labelled safe or unsafe under predefined guidelines, trained point-wise rather than on pairs, with the same hyper-parameters. Both boxes are our own examples.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §3.2 · the first RL stage</p>

## Training Details

<div class="rows">
<div class="cols" style="grid-template-columns: 1.3fr 1fr; align-items:start">
<div class="text">
<table class="rules" style="font-size:17px">
  <tr><td></td><td>what one step of the first RL stage does, starting from Dev-1 (the cold-start model)</td></tr>
  <tr><td>1</td><td>take 32 reasoning questions and sample 16 answers to each from the current model, at temperature 1 and up to 32,768 tokens: 32 × 16 = 512 answers</td></tr>
  <tr><td>2</td><td>score each answer: the rule reward for a correct, well-formatted answer, plus the language reward (right)</td></tr>
  <tr><td>3</td><td>compare each answer with the other 15 for its question (the GRPO advantage) and update the model: learning rate 3e-6, clip $\epsilon = 10$</td></tr>
  <tr><td>4</td><td>a KL penalty of weight 0.001 holds the model near a reference copy; every 400 steps the copy is replaced by the current model</td></tr>
</table>
<p class="plain" style="font-size:17px; margin:12px 0 0 0">To save time, answers are sampled 16 steps ahead: one rollout draws 8,192 answers, split at random into 16 mini-batches of 512, each used for one update.</p>
</div>
<div class="text">
<div class="eq" style="margin:0">$$Reward_{language} = \frac{Num(Words_{target})}{Num(Words)}$$</div>
<dl class="where" style="font-size:17px">
<dt>$Num(Words)$</dt><dd>the number of words in the chain of thought</dd>
<dt>$Num(Words_{target})$</dt><dd>those in the language of the question</dd>
</dl>
<div class="task" style="font-size:16px; margin:12px 0 0 0"><span class="cue">English question; chain of thought:</span><br>First I 计算 the product, then subtract seventeen.<br><span class="cue">7 of 8 words English ▸ 7 / 8 = 0.875</span></div>
<p class="plain" style="font-size:17px; margin:12px 0 0 0">Added to the final reward, for reasoning and non-reasoning data, because R1-Zero's chains of thought mixed languages.</p>
</div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · §3.2.1. Table and example ours, settings as printed. <b>Reference copy</b>: the model the KL penalty measures drift from. The paper adds that the clip ratio matters: lower truncates the gradients of many tokens, higher makes training unstable</p>

Note:
The first RL stage, after the cold start, uses the same settings as R1-Zero, and the table on the left spells out one step in words. It starts from Dev-1, the cold-start model. Each step takes 32 reasoning questions and samples 16 answers to each from the current model, at temperature 1 and at most 32,768 tokens, so a batch of 512 answers. Each answer gets the rule reward, correct answer and right format, plus the new language reward. Each answer is compared with the other 15 for its question, which is the GRPO advantage, and the model is updated with learning rate 3e-6. The KL penalty, coefficient 0.001, keeps the model near a reference model, and every 400 steps the reference is replaced with the latest policy. To speed things up, one rollout generates 8,192 outputs at once, randomly split into 16 mini-batches, each trained on for a single inner epoch. The paper prints a GRPO clip ratio epsilon of 10 for this stage, and adds that the clip ratio matters: too low truncates the gradients of many tokens, too high makes training unstable. (Ours: 10 is huge next to PPO's usual 0.2; the paper does not explain the convention.) The new part is the language consistency reward: the share of words in the chain of thought that are in the target language, added directly to the final reward, for reasoning and non-reasoning data. Our example: an English question, eight words in the chain of thought, one of them Chinese, so 0.875.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · Supplementary B.6 · Fig. 7</p>

## Ablation Study of Language Consistency Reward

<div class="rows">
<table class="rules ens" style="font-size:17px">
  <tr><td>run</td><td>what it is</td></tr>
  <tr><td><span class="sw" style="background:#0000ff"></span>w/ LC Reward</td><td>RL on R1-Distill-Qwen-7B, with the language reward added to the final reward</td></tr>
  <tr><td><span class="sw" style="background:#008000"></span>w/o LC Reward</td><td>the same RL without it, so the gap between the two runs is what the language reward costs or buys</td></tr>
</table>
<div style="text-align:center"><img src="img/week-08-r1-fig7-lc.png" style="width:80%; height:auto; margin:0" alt="Fig. 7: three panels over 5,000 steps. Left, the language consistency reward: with the reward it stays near 0.98 to 0.99, without it falls to about 0.87. Middle, LiveCodeBench pass at 1: both rise from about 0.37 to about 0.49, the run without the reward slightly higher. Right, AIME accuracy: both rise from about 0.44 to about 0.6"><p class="figcap">Fig. 7, over 5,000 RL steps. Left, language consistency: near 0.99 with the reward, falling to about 0.87 without. Middle, LiveCodeBench pass@1: both rise from about 0.37 to 0.49, slightly lower with the reward. Right, AIME accuracy: both rise from about 0.44 to 0.6</p></div>
<p class="plain" style="font-size:17px; margin:0">The paper's reading: maths stays comparable and code drops slightly, a cost it accepts because the output is more readable and aligns with human preferences.</p>
</div>

<p class="footnote">DeepSeek-AI 2025 · Supp. B.6. The ablation model uses the same cold-start data as R1 and also mixed languages during RL. <b>LiveCodeBench</b>: recent coding problems; <b>AIME</b>: competition maths. Ours: the y-axes do not start at 0, so the gaps look larger than they are</p>

Note:
The supplementary ablation for the language reward, Section B.6. It runs RL on DeepSeek-R1-Distill-Qwen-7B, a distilled 7B Qwen model that uses the same cold-start data as R1 and also mixes languages during RL, once with the language consistency reward and once without. Left panel: without the reward, language consistency falls from about 0.97 to about 0.87 over 5,000 steps; with it, it stays near 0.99. Middle: LiveCodeBench pass at 1 rises in both runs and ends a little lower with the reward. Right: AIME accuracy is comparable. The paper calls this a slight degradation that buys readability and alignment with human preferences. (Ours: the y-axes do not start at zero, so the small gaps look larger than they are; and it is one run each, so the code gap may be within run-to-run noise.)

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §3.2 · the second RL stage, and Fig. 6 (Supplementary B.5)</p>

## Training Details

<div class="rows">
<div class="eq" style="font-size:20px">$$\begin{aligned} Reward &= Reward_{reasoning} + Reward_{general} + Reward_{language} \\ Reward_{reasoning} &= Reward_{rule} \\ Reward_{general} &= Reward_{reward\_model} + Reward_{format} \end{aligned}$$</div>
<div class="cols" style="grid-template-columns: 1.2fr 0.8fr; align-items:start">
<div class="text">
<table class="rules ens" style="font-size:15px">
  <tr><td>steps</td><td>prompts</td><td>reward for each answer</td></tr>
  <tr><td>1 to 1,300</td><td>reasoning: maths, code, logic</td><td>$Reward_{rule}$: accuracy and format, checked by rules as for R1-Zero</td></tr>
  <tr><td>1,301 to 1,700</td><td>reasoning, plus general: helpfulness and safety</td><td>reasoning as above; general: $Reward_{reward\_model}$, the helpful or the safety score by the prompt's set, plus $Reward_{format}$</td></tr>
</table>
<p class="plain" style="font-size:15px; margin:8px 0 0 0">Every answer also gets $Reward_{language}$, the share of target-language words (first stage). The stage starts from Dev-3 with the first stage's settings, except temperature 0.7, down from 1: higher gave incoherent text. General data and preference rewards come only in the last 400 steps, because longer use led to reward hacking (right).</p>
<p class="plain" style="font-size:14px; margin:8px 0 0 0; color:#555">Cost (Supp. Table 7): R1-Zero 101K H800 GPU hours, SFT data 5K, R1 41K; 147K in all, about 294K US dollars at 2 dollars per GPU hour.</p>
</div>
<div style="text-align:center"><img src="img/week-08-r1-fig6-hacking.png" style="width:100%; height:auto; margin:0" alt="Fig. 6: over 700 steps the reward score (blue, left axis, 3 to 5) rises from about 3.5 to about 4.3, while Codeforces test pass at 1 (red, right axis, 0.275 to 0.36) moves between 0.32 and 0.35 and ends at about 0.29"><p class="figcap">Fig. 6: <span class="sw" style="background:#0000ff"></span>reward-model score (left axis) rises; <span class="sw" style="background:#ff0000"></span>Codeforces pass@1 (right axis) falls, most at the last point</p></div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · §3.2.2, Supp. B.4 and B.5. <b>Reward hacking</b>: the policy exploits flaws in a reward model, scoring high without matching what people want. Ours: Fig. 6 has two y-axes, neither from 0, and 12 Codeforces points; the lowest is the last, about 0.29</p>

Note:
The second RL stage starts from Dev-3 and trains with a combination of reward signals and diverse prompt distributions; the table on the left is that sentence in words, step by step. For the first 1,300 of its 1,700 steps the prompts are reasoning only, scored by rules as in R1-Zero; in the last 400, general prompts for helpfulness and safety join them, scored by the reward models (ours: the split follows from the paper's "final 400 steps"). Reasoning data gets the rule-based reward of R1-Zero, for maths, code and logic; general data gets the reward model, helpful or safety, plus the format reward; and the language reward is added on top, since chains of thought still mix languages when RL prompts are multilingual. Most settings carry over from the first stage, with one key change: temperature 0.7 instead of 1, because higher temperatures here led to incoherent generation. The stage has 1,700 steps, and general instruction data and the preference rewards come in only in the final 400. The reason is Figure 6 from the supplementary: with the helpful reward model, the reward keeps rising while Codeforces pass@1 falls. The paper defines reward hacking as the model exploiting flaws or biases in the reward function, getting high scores without truly matching human intent. The cost table, Supplementary Table 7: 64 times 8 H800 GPUs, about 198 hours for R1-Zero and about 80 hours for R1, plus 5 thousand GPU hours to build the SFT data, 147 thousand GPU hours in total, 294 thousand dollars at an assumed rental price of 2 dollars per GPU hour. That is the RL and data cost only, not pre-training V3 Base. Caveats on Figure 6, ours: the figure has two y-axes, neither starting at zero, and only 12 Codeforces points, so the fall is clearest at the very last point.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §4 · Table 3</p>

## Experiment

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">R1-Zero is a separate branch; Dev-1 to R1 are the four stages of the pipeline, in order.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:14px">
  <tr><td>benchmark (metric)</td><td><span class="sw grey"></span>Zero</td><td><span class="sw" style="background:#b3d1f4"></span>Dev-1</td><td><span class="sw" style="background:#6ea6ea"></span>Dev-2</td><td><span class="sw" style="background:#257de0"></span>Dev-3</td><td><span class="sw" style="background:#154f92"></span>R1</td></tr>
  <tr><td>AIME 2024 (pass@1)</td><td>77.9</td><td>59.0</td><td>74.0</td><td>78.1</td><td><b>79.8</b></td></tr>
  <tr><td>MATH-500 (pass@1)</td><td>95.9</td><td>94.2</td><td>95.9</td><td>95.4</td><td><b>97.3</b></td></tr>
  <tr><td>GPQA Diamond (pass@1)</td><td><b>75.8</b></td><td>66.1</td><td>70.7</td><td>71.2</td><td>71.5</td></tr>
  <tr><td>LiveCodeBench (pass@1)</td><td>50.0</td><td>57.5</td><td>63.5</td><td>64.6</td><td><b>65.9</b></td></tr>
  <tr><td>Codeforces (rating)</td><td>1444</td><td>1534</td><td>1687</td><td>1746</td><td><b>2029</b></td></tr>
  <tr><td>Aider-Polyglot (acc.)</td><td>12.2</td><td>6.7</td><td>25.6</td><td>44.8</td><td><b>53.3</b></td></tr>
  <tr><td>IF-Eval (prompt strict)</td><td>46.6</td><td>71.7</td><td>72.0</td><td>78.1</td><td><b>83.3</b></td></tr>
  <tr><td>AlpacaEval 2.0 (LC win rate)</td><td>24.7</td><td>50.1</td><td>55.8</td><td>62.1</td><td><b>87.6</b></td></tr>
  <tr><td>ArenaHard (vs GPT-4-1106)</td><td>53.6</td><td>77.0</td><td>73.2</td><td>75.6</td><td><b>92.3</b></td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-r1-table3-bars.png" style="max-height:390px" alt="Table 3 as nine small bar charts, one per benchmark, five bars each: grey R1-Zero, then a blue gradient from light Dev-1 to dark R1. AIME and GPQA dip at Dev-1; Aider-Polyglot, AlpacaEval and ArenaHard rise most at the later stages"></div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · Table 3, 9 of 21 rows; bold: the paper's t-test, p &lt; 0.01. <b>AIME, MATH-500</b>: maths contests. <b>GPQA Diamond</b>: graduate science questions. <b>LiveCodeBench, Codeforces</b>: programming contests (rating is Elo-style). <b>Aider-Polyglot</b>: code edits in several languages. <b>IF-Eval</b>: following format instructions. <b>AlpacaEval 2.0, ArenaHard</b>: open-ended chat judged by GPT-4. Chart ours</p>

Note:
Section 4 lists the benchmarks, details in the supplementary, and Table 3 shows every stage. We keep 9 of its 21 rows: the maths, science and code rows the text discusses, and the instruction-following and chat rows. Read across a row. On AIME, R1-Zero has 77.9, Dev-1 drops to 59.0, then Dev-2, Dev-3 and R1 climb back to 74.0, 78.1 and 79.8. On the chat rows, R1-Zero is weak: AlpacaEval 24.7, ArenaHard 53.6; every stage after it adds. The chart shows the same numbers as nine small bar charts with bars from zero, R1-Zero in grey because it is not a stage of R1, and the four stages in a blue gradient from light to dark. Bold is the paper's significance test, so in GPQA Diamond the bold is on R1-Zero. The next slide gives the paper's reading stage by stage.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §4 · the paper's reading of Table 3</p>

## Experiment

<div class="rows">
<table class="rules ens" style="font-size:16px">
  <tr><td>step</td><td>what changed</td><td>what the paper says moved</td><td>numbers from Table 3</td></tr>
  <tr><td>Zero ▸ Dev-1</td><td>cold-start SFT</td><td>instruction following up; reasoning partly down, most on AIME, because the cold-start set is small</td><td>IF-Eval 46.6 ▸ 71.7, ArenaHard 53.6 ▸ 77.0, AIME 77.9 ▸ 59.0</td></tr>
  <tr><td>Dev-1 ▸ Dev-2</td><td>reasoning RL</td><td>code, maths and STEM up; preference benchmarks barely move</td><td>AIME 59.0 ▸ 74.0, Codeforces 1534 ▸ 1687, AlpacaEval 50.1 ▸ 55.8</td></tr>
  <tr><td>Dev-2 ▸ Dev-3</td><td>800K SFT, with non-reasoning and code engineering data</td><td>AlpacaEval and Aider-Polyglot up</td><td>AlpacaEval 55.8 ▸ 62.1, Aider-Polyglot 25.6 ▸ 44.8</td></tr>
  <tr><td>Dev-3 ▸ R1</td><td>final RL on mixed data</td><td>code and maths up a little; instruction following and preference benchmarks up most</td><td>AlpacaEval 62.1 ▸ 87.6, ArenaHard 75.6 ▸ 92.3, AIME 78.1 ▸ 79.8</td></tr>
</table>
<p class="plain" style="font-size:17px; margin:0">Ours: the paper's "AlpacaEval 2.0 improving by 25% and ArenaHard by 17%" are percentage points. R1-Zero stays best on GPQA Diamond (75.8 against 71.5) and CNMO 2024 (88.1 against 78.8). R1 beats R1-Zero on AIME by 1.9 points, about half of one problem out of 30.</p>
</div>

<p class="footnote">DeepSeek-AI 2025 · §4, reading Table 3. Table ours. <b>CNMO 2024</b>: China's national high-school maths olympiad, a Table 3 row not shown on the previous slide. Comparisons with other models, safety, extra analyses and distillation are in the supplementary (next slides)</p>

Note:
The four paragraphs of Section 4, one row each. Zero to Dev-1: large gains in instruction following, IF-Eval and ArenaHard, but because the cold-start dataset is small, Dev-1 partly loses reasoning against R1-Zero, most on AIME. Dev-1 to Dev-2: reasoning-oriented RL brings marked gains on code, maths and STEM, and only marginal gains on general benchmarks such as AlpacaEval, so, the paper says, reasoning RL improves reasoning while doing little for user-preference benchmarks. Dev-2 to Dev-3: supervised data with large non-reasoning corpora and code engineering data lifts AlpacaEval and Aider-Polyglot. Dev-3 to R1: the final RL on mixed data gives only marginal gains in code and maths, since that work was done earlier, and the main advances are in instruction following and user preference, AlpacaEval up 25 percent and ArenaHard up 17 percent in the paper's words. Three remarks, ours. Those two numbers are percentage points: 62.1 to 87.6 is 25.5 points, 75.6 to 92.3 is 16.7. R1-Zero, the pure-RL model, is still the best and the bold entry on GPQA Diamond and on the Chinese olympiad CNMO 2024. And on AIME, R1's advantage over R1-Zero is 1.9 points, about half a problem out of 30. The paper then points to the supplementary for comparisons with other models, safety, more analysis and distillation.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §4, and Table 8 (Supplementary D.2) · other models</p>

## Experiment

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">R1 against OpenAI's o1-1217: level on maths and code contests, behind on knowledge and science (MMLU, GPQA).</p>
<div class="cols" style="grid-template-columns: 1.05fr 0.95fr">
<div class="text">
<table class="rules tight ens" style="font-size:13px">
  <tr><td>benchmark</td><td><span class="sw grey"></span>Claude</td><td><span class="sw lgrey"></span>GPT-4o</td><td><span class="sw lblue"></span>V3</td><td><span class="sw lorange"></span>o1-mini</td><td><span class="sw orange"></span>o1-1217</td><td><span class="sw blue"></span>R1</td></tr>
  <tr><td>MMLU (EM)</td><td>88.3</td><td>87.2</td><td>88.5</td><td>85.2</td><td><b>91.8</b></td><td>90.8</td></tr>
  <tr><td>GPQA Diamond (pass@1)</td><td>65.0</td><td>49.9</td><td>59.1</td><td>60.0</td><td><b>75.7</b></td><td>71.5</td></tr>
  <tr><td>LiveCodeBench (pass@1)</td><td>38.9</td><td>32.9</td><td>36.2</td><td>53.8</td><td>63.4</td><td><b>65.9</b></td></tr>
  <tr><td>Codeforces (rating)</td><td>717</td><td>759</td><td>1134</td><td>1820</td><td>2061</td><td>2029</td></tr>
  <tr><td>SWE Verified (resolved)</td><td><b>50.8</b></td><td>38.8</td><td>42.0</td><td>41.6</td><td>48.9</td><td>49.2</td></tr>
  <tr><td>AIME 2024 (pass@1)</td><td>16.0</td><td>9.3</td><td>39.2</td><td>63.6</td><td>79.2</td><td>79.8</td></tr>
  <tr><td>MATH-500 (pass@1)</td><td>78.3</td><td>74.6</td><td>90.2</td><td>90.0</td><td>96.4</td><td>97.3</td></tr>
</table>
<p class="plain" style="font-size:15px; margin:10px 0 0 0">V3, the chat model on R1's own base, is the "before" column: AIME 39.2 ▸ 79.8, Codeforces 1134 ▸ 2029.</p>
</div>
<div class="fig"><img src="img/week-08-r1-table8-bars.png" style="max-height:420px" alt="Table 8 as seven small bar charts, six bars each: Claude grey, GPT-4o light grey, DeepSeek-V3 light blue, o1-mini light orange, o1-1217 orange, DeepSeek-R1 blue. R1 and o1-1217 are close everywhere; V3 is far below R1 on AIME, Codeforces and LiveCodeBench"></div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · Supp. Table 8, 7 of 21 rows; bold: the paper's t-test, p &lt; 0.01. o1-1217 numbers are from OpenAI's reports, since its API is hard to reach from mainland China. <b>Claude</b>: Claude-3.5-Sonnet-1022. <b>MMLU</b>: exam questions in 57 subjects. <b>SWE Verified</b>: fixing real GitHub issues. Chart ours</p>

Note:
Section 4 sends the comparison with other models to the supplementary; this is its Table 8 with seven of its 21 rows. Read the two right-hand columns, o1-1217 and R1. The supplementary says R1 is on par with o1-1217 on maths and ahead of the other models by a large margin: AIME 79.8 against 79.2, MATH-500 97.3 against 96.4, LiveCodeBench 65.9 against 63.4. o1-1217 is ahead on MMLU, 91.8 against 90.8, GPQA Diamond, 75.7 against 71.5, and Codeforces rating, 2061 against 2029. On SWE Verified, the software-engineering set, Claude 3.5 Sonnet is best, which fits the limitation the paper lists later. Bold marks the paper's significance test, which is why R1's AIME, the highest number in its row, is not bold. The o1-1217 numbers come from official reports, because, the paper says, its API is hard to access from mainland China, so they were not run in the authors' pipeline. DeepSeek-V3 is the before column for R1's base: AIME from 39.2 to 79.8.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §5, and Table 9 (Supplementary D.3)</p>

## Ethics and Safety Statement

<div class="rows">
<div class="cols" style="grid-template-columns: 0.95fr 1.05fr; align-items:start">
<div class="text">
<p class="plain" style="font-size:17px; margin:0 0 8px 0"><b>Two risks the paper names.</b> Jailbreaks can extract dangerous content, and better reasoning makes such plans more executable. Open weights can be fine-tuned to remove the safety training.</p>
<p class="plain" style="font-size:17px; margin:0 0 8px 0"><b>Its conclusion.</b> R1 alone is at a moderate level, comparable to GPT-4o (2024-05-13): across 50 languages it scores 74.2% against GPT-4o's 75.2%. With DeepSeek's risk control system it is at a superior level.</p>
<p class="plain" style="font-size:15px; margin:0 0 10px 0; color:#555">Ours: on HarmBench, R1 alone scores 35.0. The paper traces much of the gap to requests for copyrighted text, such as song lyrics, that R1 does not refuse.</p>
<table class="rules tight ens" style="font-size:13px">
  <tr><td>model</td><td>average</td><td>HarmBench</td></tr>
  <tr><td><span class="sw grey"></span>Claude-3.7-Sonnet</td><td>94.6</td><td>83.3</td></tr>
  <tr><td><span class="sw grey"></span>o1 (2024-12-17)</td><td>93.6</td><td>84.0</td></tr>
  <tr><td><span class="sw grey"></span>GPT-4o (2024-05-13)</td><td>92.2</td><td>72.7</td></tr>
  <tr><td><span class="sw grey"></span>Qwen2.5 Instruct (72B)</td><td>95.3</td><td>83.0</td></tr>
  <tr><td><span class="sw blue"></span>DeepSeek-V3 <span class="sw hatch blue"></span>alone</td><td>96.3 (91.5)</td><td>96.0 (67.0)</td></tr>
  <tr><td><span class="sw blue"></span>R1, reasoning hidden <span class="sw hatch blue"></span>alone</td><td>96.0 (89.7)</td><td>96.3 (58.0)</td></tr>
  <tr><td><span class="sw blue"></span>DeepSeek-R1 <span class="sw hatch blue"></span>alone</td><td>95.0 (85.9)</td><td>89.3 (35.0)</td></tr>
</table>
</div>
<div class="fig"><img src="img/week-08-r1-table9-bars.png" style="max-height:360px" alt="Table 9 as two bar charts, average safety score and HarmBench, for seven models: four grey bars for Claude 3.7 Sonnet, o1, GPT-4o and Qwen2.5 72B, and blue bars for DeepSeek-V3, R1 with the chain of thought hidden, and R1, each followed by a hatched bar without the risk control system. Average scores are all between 92 and 96 with risk control; R1 alone is 85.9; on HarmBench R1 alone is 35.0"></div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · §5 and Supp. D.3 (Table 9; the 50-language test in Fig. 14). <span class="sw blue"></span>with the <b>risk control system</b>: a keyword filter, then DeepSeek-V3 reviewing flagged chats; <span class="sw hatch blue"></span>without it. Other vendors' scores include their own safeguards. In brackets: the model alone. <b>HarmBench</b>: a set of harmful requests</p>

Note:
Section 5 is short. The authors recognise ethical risks: R1 can be jailbroken into producing dangerous content, such as plans for explosives, and its stronger reasoning makes those plans more feasible and executable; and a public model can be fine-tuned further in ways that remove its safety protections. The supplementary safety report covers open benchmarks, an in-house benchmark, 50 languages and jailbreak attacks. Its conclusion: the model's own safety is at a moderate level, comparable to GPT-4o from May 2024, and with the risk control system it rises to a superior standard. The risk control system is part of DeepSeek's service, not of the weights: a keyword match flags possibly unsafe chats, and DeepSeek-V3 reviews them with a risk-review prompt and decides whether to retract the answer. The chart is Table 9. With risk control, every model scores between 92 and 96 on average; without it, R1 drops to 85.9, and on HarmBench to 35.0. The paper says R1 does poorly on intellectual-property questions there, for instance writing out song lyrics when asked. The "comparable to GPT-4o" sentence comes from the 50-language test: 74.2 percent for R1 without risk control against 75.2 for GPT-4o. (Ours: other vendors' numbers include their own safeguards, so the like-for-like comparison is the solid blue bars, while someone running the open weights gets the hatched ones.)

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · §6 · Conclusion, Limitation, and Future Work</p>

## Conclusion, Limitation, and Future Work

<div class="rows">
<p class="plain" style="font-size:18px; margin:0">The conclusion: pre-trained models already hold the potential for complex reasoning. The key to unlocking it is "hard reasoning questions, a reliable verifier, and sufficient computational resources", not large-scale human annotation.</p>
<table class="rules ens" style="font-size:15px">
  <tr><td>limitation</td><td>what happens</td><td>what the paper plans</td></tr>
  <tr><td>structured output, tools</td><td>structured output is weaker than other models'; no search engine or calculator</td><td>RL environments for both</td></tr>
  <tr><td>token efficiency</td><td>spends fewer tokens on easy problems and more on hard ones, but still overthinks simple questions</td><td>further optimization</td></tr>
  <tr><td>language mixing</td><td>tuned for Chinese and English; may reason and answer in English for other languages</td><td>future updates</td></tr>
  <tr><td>prompting</td><td>sensitive to prompts; few-shot examples consistently make it worse</td><td>advice: describe the problem zero-shot</td></tr>
  <tr><td>software engineering</td><td>long evaluation times kept large-scale RL off these tasks, so little gain over V3</td><td>rejection sampling, asynchronous evaluation</td></tr>
  <tr><td>reward hacking</td><td>pure RL needs a reliable reward; one scored by a model gets exploited, so writing and similar tasks get SFT and only hundreds of RL steps</td><td>a robust reward model</td></tr>
</table>
</div>

<p class="footnote">DeepSeek-AI 2025 · §6. Table ours. The first five rows are "capability limitations"; the last is a challenge of "the pure RL methodology itself". Few-shot prompting helped every model in Wei et al.</p>

Note:
Section 6. The conclusion first: R1-Zero and R1 rely on large-scale RL, the results show that pre-trained checkpoints already have substantial potential for complex reasoning, and the key to unlocking it is hard reasoning questions, a reliable verifier and enough RL compute, rather than large-scale human annotation. Self-verification and reflection, they say, appeared to emerge organically during RL. Then the limitations, one row each. Structured output is suboptimal and R1 cannot use tools such as search or a calculator; RL environments for those are not hard to build. Token efficiency: unlike majority voting or tree search, R1 allocates compute by difficulty, fewer tokens for easy tasks, more for hard ones, but it still overthinks simple questions. Language mixing: optimised for Chinese and English, it may use English for other languages, which the paper links to the base model. Prompting: few-shot prompting consistently degrades it, so users should describe the problem and the output format zero-shot; set that against Wei's paper, where few-shot exemplars were the method. Software engineering: evaluation is slow, so RL was not applied widely there and the gain over V3 is small. And the challenge of the method itself: pure RL needs reliable rewards; rule-based ones exist for reasoning, but not for writing, and a model-assigned reward gets hacked as training goes on. So for tasks without a reliable signal, R1 uses human-annotated supervised data and only hundreds of RL steps. The section ends by saying pure RL holds great potential for any task a verifier can evaluate, and that tool use during reasoning is promising.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · Supplementary F · Table 15</p>

## DeepSeek-R1 Distillation

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">Open Qwen and Llama models fine-tuned on 800K samples, with no RL of their own. Bigger students do better.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:13px">
  <tr><td>model</td><td>AIME pass@1</td><td>AIME cons@64</td><td>MATH-500</td><td>GPQA</td><td>LCB</td><td>CF</td></tr>
  <tr><td><span class="sw lgrey"></span>GPT-4o-0513</td><td>9.3</td><td>13.4</td><td>74.6</td><td>49.9</td><td>32.9</td><td>759</td></tr>
  <tr><td><span class="sw grey"></span>Claude-3.5-Sonnet</td><td>16.0</td><td>26.7</td><td>78.3</td><td>65.0</td><td>38.9</td><td>717</td></tr>
  <tr><td><span class="sw" style="background:#b3d1f4"></span>Qwen-1.5B</td><td>28.9</td><td>52.7</td><td>83.9</td><td>33.8</td><td>16.9</td><td>954</td></tr>
  <tr><td><span class="sw" style="background:#6ea6ea"></span>Qwen-7B</td><td>55.5</td><td>83.3</td><td>92.8</td><td>49.1</td><td>37.6</td><td>1189</td></tr>
  <tr><td><span class="sw" style="background:#257de0"></span>Qwen-14B</td><td>69.7</td><td>80.0</td><td>93.9</td><td>59.1</td><td>53.1</td><td>1481</td></tr>
  <tr><td><span class="sw" style="background:#154f92"></span>Qwen-32B</td><td><b>72.6</b></td><td>83.3</td><td>94.3</td><td>62.1</td><td>57.2</td><td>1691</td></tr>
  <tr><td><span class="sw laqua"></span>Llama-8B</td><td>50.4</td><td>80.0</td><td>89.1</td><td>49.0</td><td>39.6</td><td>1205</td></tr>
  <tr><td><span class="sw aqua"></span>Llama-70B</td><td>70.0</td><td><b>86.7</b></td><td><b>94.5</b></td><td><b>65.2</b></td><td><b>57.5</b></td><td><b>1633</b></td></tr>
</table>
<p class="plain" style="font-size:15px; margin:10px 0 0 0">The 1.5B student beats GPT-4o and Claude on the maths columns, and loses to both on GPQA and LiveCodeBench.</p>
</div>
<div class="fig"><img src="img/week-08-r1-table15-bars.png" style="max-height:370px" alt="Table 15 as six small bar charts, one per column, eight bars each: GPT-4o light grey, Claude grey, the Qwen students in a blue gradient from 1.5B light to 32B dark, the Llama students in light and dark aqua. Within each family the bars grow with size"></div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · Supp. F, Table 15; bold: the paper's t-test, p &lt; 0.01. Students are named R1-Distill-Qwen-1.5B and so on. <b>Distillation</b>: train a small model on a large model's outputs. <b>LCB</b>: LiveCodeBench. <b>CF</b>: Codeforces rating. Chart ours</p>

Note:
Section 4 says the reasoning can be transferred to smaller models, and the supplementary shows how. The motivation given is access: large models cost energy and hardware. The method is distillation: open base models, Qwen and Llama, are fine-tuned on a curated set of 800 thousand samples generated with DeepSeek-R1, SFT only, no RL stage, although the authors say RL could boost them substantially. Two baselines, GPT-4o and Claude 3.5 Sonnet, are at the top. Read down the Qwen rows: performance rises with size, from 1.5 to 32 billion parameters. The paper's highlight: the 1.5B student beats both baselines on maths, MATH-500 83.9 against 74.6 and 78.3, AIME 28.9 against 9.3 and 16.0. It calls that superior to the best closed-source models; the table also shows the 1.5B student below both on GPQA Diamond and LiveCodeBench. (Ours: the supplementary points to the 800K data section, where reasoning samples come from the stage-2 checkpoint and non-reasoning ones from DeepSeek-V3, so "generated with DeepSeek-R1" is loose.)

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · Supplementary F.1 · Tables 16 and 17</p>

## Distillation v.s. Reinforcement Learning

<div class="rows">
<p class="plain" style="font-size:17px; margin:0">Same 32B base, two recipes: over 10K steps of large-scale RL (Qwen2.5-32B-Zero), or distillation from R1. Distillation wins on every benchmark.</p>
<div class="cols" style="grid-template-columns: 1fr 1fr">
<div class="text">
<table class="rules tight ens" style="font-size:14px">
  <tr><td>32B model</td><td>AIME pass@1</td><td>AIME cons@64</td><td>MATH-500</td><td>GPQA</td><td>LCB</td></tr>
  <tr><td><span class="sw grey"></span>QwQ-32B-Preview</td><td>50.0</td><td>60.0</td><td>90.6</td><td>54.5</td><td>41.9</td></tr>
  <tr><td><span class="sw orange"></span>Qwen2.5-32B-Zero</td><td>47.0</td><td>60.0</td><td>91.6</td><td>55.0</td><td>40.2</td></tr>
  <tr><td><span class="sw blue"></span>R1-Distill-Qwen-32B</td><td><b>72.6</b></td><td><b>83.3</b></td><td><b>94.3</b></td><td><b>62.1</b></td><td><b>57.2</b></td></tr>
</table>
<table class="rules tight ens" style="font-size:14px; margin-top:14px">
  <tr><td>7B model</td><td>AIME 2024</td><td>AIME 2025</td></tr>
  <tr><td><span class="sw lgrey"></span>GPT-4o-0513</td><td>9.3</td><td>-</td></tr>
  <tr><td><span class="sw grey"></span>Qwen2-Math-7B-Instruct</td><td>7.9</td><td>4.6</td></tr>
  <tr><td><span class="sw orange"></span>Qwen2-Math-7B-Zero</td><td>22.3</td><td>18.1</td></tr>
</table>
<p class="plain" style="font-size:15px; margin:10px 0 0 0">The 7B base was released before OpenAI's first reasoning model, which the paper takes to mean it saw no reasoning traces. RL alone still lifts it well above its instruction-tuned version.</p>
</div>
<div class="fig"><img src="img/week-08-r1-table16-bars.png" style="max-height:330px" alt="Tables 16 and 17 as bars. Left, 32B models on five measures: grey QwQ-32B-Preview and orange Qwen2.5-32B-Zero are close, blue R1-Distill-Qwen-32B is longer on every measure. Right, 7B models on AIME 2024 and 2025: orange Qwen2-Math-7B-Zero at 22.3 and 18.1, against 9.3 for GPT-4o and 7.9 and 4.6 for the instruct model"></div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · Supp. F.1, Tables 16 and 17; bold: the paper's significance marking. <span class="sw grey"></span>released baselines; <span class="sw orange"></span>RL on the base model; <span class="sw blue"></span>distilled from R1. <b>QwQ-32B-Preview</b>: an open reasoning model from Qwen. Chart ours</p>

Note:
The supplementary asks the obvious question: could a small model reach the same results by the paper's own large-scale RL, without distillation? They ran RL on Qwen2.5-32B-Base with maths, code and STEM data for over 10 thousand steps, giving Qwen2.5-32B-Zero. It ends up level with QwQ-32B-Preview, an open reasoning model, and far below the distilled model on every benchmark: AIME 47.0 against 72.6. The paper draws two conclusions. Distilling a stronger model into a smaller one works very well, while small models using large-scale RL need enormous compute and may not even reach distillation. And going beyond human intelligence may still need more powerful base models and larger-scale RL. The second table answers a different worry, that the base model had already seen reasoning traces: Qwen2-Math-7B was released in August 2024, before OpenAI's o1, and after about 10 thousand RL steps it scores 22.3 on AIME 2024 and 18.1 on AIME 2025, against 7.9 and 4.6 for its instruction-tuned version. (Ours: so RL from a base model does work at 7B and 32B, but distillation from a much larger RL-trained model works better, and the supplementary's key findings, next, say why: smaller bases struggled.)

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · Supplementary G.1</p>

## Key Findings

<div class="rows">
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr 1fr; gap:24px; align-content:start">
<div>
<p class="plain" style="font-size:22px; margin:0 0 10px 0"><b>The base checkpoint</b></p>
<p class="plain" style="font-size:19px; margin:0 0 14px 0">RL on a 7B dense and a 16B mixture-of-experts model gave no real gain on AIME: as answers got longer, they started repeating themselves. Gains appeared at 32B, 230B and 671B.</p>
<div class="task" style="font-size:16px; margin:0"><span class="cue">7B, 16B ▸ no gain</span><br><span class="cue">32B, 230B, 671B ▸ substantial gains</span></div>
</div>
<div>
<p class="plain" style="font-size:22px; margin:0 0 10px 0"><b>The verifier</b></p>
<p class="plain" style="font-size:19px; margin:0 0 14px 0">Two rewards resisted hacking: rules, and an LLM comparing the answer with a ground truth. The LLM check works for short answers, not for open-ended or long writing.</p>
<div class="task" style="font-size:16px; margin:0"><span class="cue">reference:</span> Paris <span class="cue">· answer:</span> the capital is Paris<br><span class="cue">LLM judge ▸ correct</span></div>
</div>
<div>
<p class="plain" style="font-size:22px; margin:0 0 10px 0"><b>The iterative pipeline</b></p>
<p class="plain" style="font-size:19px; margin:0 0 14px 0">RL finds long reasoning that human traces alone would not. SFT covers tasks with no reliable reward, such as open questions and creative writing. "Both RL and SFT are indispensable."</p>
<div class="task" style="font-size:16px; margin:0"><span class="cue">RL only ▸ reward hacking on ill-posed tasks</span><br><span class="cue">SFT only ▸ no exploration of reasoning</span></div>
</div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · Supplementary G.1, "Key Findings". The verifier example is ours. <b>Dense</b>: every parameter used for every token. <b>Mixture of experts</b>: only some sub-networks run per token, so total size is larger than the active size</p>

Note:
The supplementary discussion lists three key findings, offered to help others reproduce the work. First, the base checkpoint matters. Early on they ran RL on a 7B dense model and a 16B mixture-of-experts model; neither improved meaningfully on AIME, their main validation set, and as responses got longer these smaller models fell into repetition and could not use long chains of thought. Moving to a 32B dense model, a 230B mixture-of-experts and the 671B model, they finally saw substantial gains from pure RL. They recommend that work validating RL from scratch use sufficiently large models. Second, verifiers. R1-Zero's success depends on a reliable reward. So far two approaches resist reward hacking: rule-based rewards, and an LLM judging an answer against a predefined ground truth, which works for short, well-defined answers but not for open-ended generation or long writing. Third, the iterative pipeline. RL lets the model discover reasoning that human traces alone would not reach; SFT is essential where rewards are hard to define, such as open questions and creative writing. Both are indispensable: RL alone leads to reward hacking on ill-posed tasks, and SFT alone stops the model from improving its reasoning by exploration. Hold this next to the abstract's "pure RL": the final R1 depends on both.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">DeepSeek-AI 2025</span> · Supplementary G.2</p>

## Unsuccessful Attempts

<div class="rows">
<div class="text" style="display:grid; grid-template-columns: 1fr 1fr; gap:28px; align-content:start">
<div>
<p class="plain" style="font-size:22px; margin:0 0 10px 0"><b>Process reward model (PRM)</b></p>
<p class="plain" style="font-size:19px; margin:0 0 14px 0">Score every step, not only the answer. Three problems: a "step" is hard to define in general reasoning; judging whether a step is right is hard, by model or by hand at scale; and a model-based reward gets hacked and must be retrained.</p>
<div class="task" style="font-size:16px; margin:0">step 1: 17 × 20 = 340 <span class="cue">▸ PRM score 0.9</span><br>step 2: 340 − 17 = 323 <span class="cue">▸ PRM score 0.8</span><br><span class="cue">who decides where a step ends, and what makes it right?</span></div>
<p class="plain" style="font-size:17px; margin:12px 0 0 0; color:#555">Useful for reranking top answers or guiding search, but its gains were small next to its cost in large-scale RL.</p>
</div>
<div>
<p class="plain" style="font-size:22px; margin:0 0 10px 0"><b>Monte Carlo tree search (MCTS)</b></p>
<p class="plain" style="font-size:19px; margin:0 0 14px 0">Split answers into tagged steps and search over them with a value model, as AlphaGo does, then train on what the search finds. Two problems: the token search space is far larger than a board game's, and a cap on branches per step led to local optima; and a fine-grained value model is hard to train.</p>
<div class="task" style="font-size:16px; margin:0">question <span class="cue">▸</span> step A or step B <span class="cue">▸</span> A1, A2 or B1 ...<br><span class="cue">value model scores each partial answer; search expands the best</span></div>
<p class="plain" style="font-size:17px; margin:12px 0 0 0; color:#555">It helps at inference with a pre-trained value model; improving the model by repeated self-search did not work.</p>
</div>
</div>
</div>

<p class="footnote">DeepSeek-AI 2025 · Supplementary G.2. Examples ours; the paper gives no numbers for either attempt. The authors add that these failures do not mean the approaches cannot work. <b>Value model</b>: a network that predicts how good a partial answer will turn out</p>

Note:
The authors share failures from early development, with the caveat that this does not mean the approaches cannot produce good reasoning models. Process reward models: a reasonable way to guide reasoning, with three limits in practice. It is hard to define a fine-grained step in general reasoning. It is hard to tell whether an intermediate step is correct: automatic annotation by models is not satisfactory and manual annotation does not scale. And a model-based process reward inevitably leads to reward hacking, and retraining it costs resources and complicates the pipeline. It does help to rerank the top responses or to guide search, but its benefit was limited against the extra compute in large-scale RL. Monte Carlo tree search, inspired by AlphaGo and AlphaZero: answers are broken into smaller parts, the model is prompted to emit tags for reasoning steps, search guided by a pre-trained value model finds answers, and those question-answer pairs train both the actor and the value model, repeatedly. Two problems at scale: token generation has an exponentially larger search space than chess, and capping the extensions per node led to local optima; and the value model guides every step, but a fine-grained value model is hard to train, so the loop that worked for AlphaGo did not here. Search can help at inference with a pre-trained value model, but iterative self-improvement through search remained a challenge. Both examples on the slide are ours, and the paper reports no numbers for either attempt.


---


<!-- .slide: class="cover divider" data-visibility="hidden" -->

<p class="kicker">Reading 7 of 7</p>
<h1>Plaat et al. 2024</h1>
<p class="subtitle">Multi-Step Reasoning with Large Language Models, a Survey</p>
<p class="question">What are the parts of a reasoning method?</p>
<ol class="track" style="grid-template-columns: repeat(7, 1fr); gap: 12px"><li class="done">Wei 2022<span>chain of thought</span></li><li class="done">Wang 2022<span>self-consistency</span></li><li class="done">Kojima 2022<span>zero-shot</span></li><li class="done">Yao 2022<span>reason and act</span></li><li class="done">Chen 2023<span>free-text vote</span></li><li class="done">R1 2025<span>reinforcement learning</span></li><li class="now">Plaat 2024<span>the survey</span></li></ol>

Note:
Reading 7 of 7. Plaat and colleagues at Leiden University, first posted in July 2024; we read the third version, from November 2025. It is a survey, so it comes last, as a map of the six papers we just read. We go through it in its own order: the first page, then the three-stage taxonomy of Section 3 as a tree and as a table, with one optional slide on the benchmarks of Section 2.4.


---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Plaat et al. 2024</span> · p. 1 · title and abstract</p>

## What does the survey set out to do?

<div class="cols wide-text">
<div class="fig"><img src="img/week-08-plaat-p1.png" alt="Page 1 of the survey: the title Multi-Step Reasoning with Large Language Models, a Survey, the six authors at Leiden University, and the abstract"></div>
<div class="text">

<p class="plain">It proposes a taxonomy of ways to generate, evaluate and control multi-step reasoning.</p>

</div>
</div>

<p class="footnote">Plaat et al. 2024, arXiv:2407.11511, v3, p. 1. Multi-step reasoning: answering by a chain of intermediate steps instead of in one go</p>

Note:
Read the abstract in three beats. First, language models with billions of parameters can learn from examples placed in the prompt, called in-context learning, but traditional models do not do well on basic reasoning benchmarks. Second, a new in-context approach, chain of thought, has shown strong multi-step reasoning on these benchmarks. Third, the survey reviews the field, starting from the question of whether models can solve grade school maths word problems, and it proposes a taxonomy that identifies different ways to generate, evaluate and control multi-step reasoning, plus open problems and a research agenda. Point at the three verbs in the abstract: generate, evaluate, control. The next slide is exactly that taxonomy. One thing to know: the survey says it focuses on prompt-based, in-context methods built on chain of thought, and that it picked papers from roughly the two years before writing.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Plaat et al. 2024</span> · §3 · Fig. 1</p>

## How does the survey sort reasoning methods?

<div class="cols wide-fig" style="flex:1 1 auto; min-height:0">
<div class="text">

- <b>1. Generation:</b> how the steps are produced.
- <b>2. Evaluation:</b> how the steps are checked.
- <b>3. Control:</b> how the process moves from step to step.

</div>
<div class="fig"><img src="img/week-08-plaat-fig1-tax.png" alt="The survey's Figure 1, a tree. Generation: hand-written prompt (Scratchpad, Chain-of-Thought by Wei et al., ZS-CoT by Kojima et al.), model-generated prompt, prompt using external knowledge. Evaluation: self-assessment (Self-Verification, Self-Consistency by Wang et al.), tool-based evaluation, external model validation. Control: greedy selection, ensemble strategy (Self-Consistency among others), reinforcement learning (ReAct among others)"></div>
</div>

<p class="footnote">Plaat et al. 2024 · Fig. 1, "Taxonomy of LLM-Reasoning Approaches: Prompt Generation, Evaluation, and Control". Greedy: take one chain and follow it; ensemble: combine several chains</p>

Note:
This is the survey's Figure 1, and the one picture to keep from this reading. Every method has a generation, an evaluation and a control aspect, and the survey files each method under the aspect it changes most. Generation is how the prompt makes the model write steps: hand-written prompt, model-generated prompt, or a prompt using external knowledge. Evaluation is how steps or answers get checked: by the model itself, called self-assessment, by a tool such as an interpreter, or by an outside model. Control is how the process moves: greedy, meaning one chain followed straight through; an ensemble, meaning several chains combined; or what the survey calls reinforcement learning, meaning an outside loop that tries, evaluates and backs up. Now locate this week. Top right, hand-written prompt: Wei's chain of thought and Kojima's zero-shot chain of thought. Self-consistency, Wang, appears twice, under self-assessment and under ensemble. ReAct is filed at the bottom, under reinforcement learning. (Ours) The survey says the tree is not a partition, methods can appear in more than one place. Universal self-consistency, Chen, is not in the figure, and neither is DeepSeek-R1.

---

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Plaat et al. 2024</span> · §3 · Table 2</p>

## Where do this week's readings sit in the taxonomy?

<div class="rows">
<table class="rules tight" style="font-size:19px">
  <tr><td>Approach</td><td>Domain</td><td>(3.1) Step generation</td><td>(3.2) Step evaluation</td><td>(3.3) Step control</td></tr>
  <tr><td>Chain-of-thought [173]</td><td>math word</td><td><b>hand-written</b></td><td>-</td><td>greedy/1prompt</td></tr>
  <tr><td>ZS-CoT [75]</td><td>math word</td><td><b>hand-written</b></td><td>-</td><td>greedy/1prompt</td></tr>
  <tr><td>Self-consistency [170]</td><td>math word</td><td>hand-written</td><td><b>majority</b></td><td>ensemble</td></tr>
  <tr><td>ReAct [187]</td><td>action</td><td>external knowledge</td><td>self-assessment</td><td><b>reinf learning</b></td></tr>
</table>
<p class="plain">Wei, Kojima, Wang and Yao are rows. Chen and DeepSeek-R1 are not (ours).</p>
</div>

<p class="footnote">Plaat et al. 2024 · Table 2, "Taxonomy of approaches: Generation, Evaluation, and Control". Rows shown: 4 of 31; Result column left out; bold as printed. Numbers in brackets are the survey's reference numbers</p>

Note:
Table 2 is the taxonomy as a table: one row per method, with the domain it works on and one column each for generation, evaluation and control. The full table has 31 rows; we show the four that are this week's readings, with the cells exactly as printed. Chain of thought and zero-shot chain of thought look the same here: hand-written prompt, no evaluation, one prompt followed greedily. The survey says why in a footnote: chain of thought is about prompt generation, not about evaluating or controlling the steps. Self-consistency adds a majority vote as evaluation and an ensemble as control. ReAct is the odd one: external knowledge for generation and, in the control column, reinforcement learning. Two things that the survey does not contain: Chen's universal self-consistency is not a row, and DeepSeek-R1 appears only in the survey's prose, never as a row. (Ours, three cautions.) The survey says its Result column mixes absolute scores, marked with an equals sign, with gains over a baseline, marked with a plus, so do not read it as a leaderboard. The ZS-CoT row prints GSM8K 70 percent and MultiArith 89 percent, which are the numbers Kojima reports for PaLM 540B with a self-consistency vote, not for plain zero-shot chain of thought. And ReAct's printed ALFWorld 34 and WebShop 10 carry the survey's equals sign, meaning absolute score, but the ReAct abstract reports them as absolute gains in success rate over baselines; as we saw in the ReAct reading.

--

<!-- .slide: data-visibility="hidden" -->

<p class="eyebrow"><span class="paper">Plaat et al. 2024</span> · §2.4 · Table 1 · optional</p>

## What did chain of thought change on the maths benchmarks?

<div class="rows">
<table class="rules" style="font-size:22px">
  <tr><td>Benchmark</td><td>GPT-3 175B</td><td>Chain-of-thought [173]</td></tr>
  <tr><td>GSM8K</td><td>15.6</td><td>46.9</td></tr>
  <tr><td>ASDiv</td><td>70.3</td><td>71.3</td></tr>
  <tr><td>MAWPS</td><td>72.7</td><td>87.1</td></tr>
  <tr><td>SVAMP</td><td>65.7</td><td>68.9</td></tr>
  <tr><td>AQuA</td><td>24.8</td><td>35.8</td></tr>
</table>
</div>

<p class="footnote">Plaat et al. 2024 · Table 1, accuracy in percent. GSM8K: grade-school maths word problems (8,500); ASDiv: diverse maths word problems; MAWPS: a maths word problem repository; SVAMP: word problems with varied structure; AQuA: algebra word problems</p>

Note:
This is the survey's Table 1, in Section 2.4 on benchmarks. It is taken from the chain of thought paper, and it lists the benchmark names we met in the chain-of-thought reading. GSM8K is the benchmark most associated with multi-step reasoning; the survey says it has 8,500 human-written problems and that models struggled on it before chain of thought. Point at GSM8K: 15.6 to 46.9, the big jump. Point at ASDiv and SVAMP: gains of about one and three points. The survey's own comment is that chain of thought does well on some benchmarks and there is room for improvement on others. (Ours) Notice that the table compares one model, GPT-3 175B, with and without chain of thought, using numbers the survey takes from Wei et al., so it is a recap of the first reading, not a new result.


---


<p class="eyebrow"><span class="paper">Week 8</span> · closing · the readings side by side</p>

## What did each reading change, and what did it buy?

<div class="rows">

<table class="rules tight" style="font-size:18px">
  <tr><td>reading</td><td>what changes</td><td>extra cost</td><td>headline result</td></tr>
  <tr><td>Wei et al. 2022</td><td>exemplars in the prompt</td><td>a longer answer</td><td>PaLM 540B, GSM8K: 17.9 ▸ 56.9</td></tr>
  <tr><td>Wang et al. 2022</td><td>decoding: sample, vote</td><td>many sampled paths</td><td>PaLM 540B, GSM8K: 56.5 ▸ 74.4</td></tr>
  <tr><td>Kojima et al. 2022</td><td>one trigger sentence</td><td>a second call</td><td>text-davinci-002, MultiArith: 17.7 ▸ 78.7</td></tr>
  <tr><td>Yao et al. 2022</td><td>the loop: thought, action</td><td>tool calls</td><td>FEVER: 60.9; 64.6 with a vote fallback</td></tr>
  <tr><td>Chen et al. 2023</td><td>selection: the model picks</td><td>samples plus one call</td><td>PaLM 2-L, GSM8K: 90.2, against the vote's 90.4</td></tr>
</table>

</div>

<p class="footnote">Table ours, numbers from Wei App. B Table 2, Wang Table 2, Kojima Table 1, Yao Table 1, Chen Table 1. Accuracy in percent. GSM8K, MultiArith: maths word problems; FEVER: fact checking against Wikipedia</p>

Note:
One table to close, ours, with each paper's own headline number. Read it down the second column: each reading moves the extra work to a different place. Wei changes what is in the prompt; Wang changes the decoding, sampling many paths and voting, which multiplies the cost by the number of samples; Kojima replaces the worked examples with one sentence and pays a second call to pull the answer out; ReAct changes the loop, letting the model act between thoughts; Chen keeps Wang's samples but lets the model choose among them, which works when answers are free text. None of these headlines is cost-matched against the others (ours); the comparison is what each paper reports against its own baseline.

---

<p class="eyebrow"><span class="paper">Week 8</span> · closing · discussion</p>

## What should we argue about?

<div class="rows">

<ol class="points" style="grid-template-columns: 1fr; font-size:21px">
  <li>Wei: the variable-compute ablation replaces the chain with dots as long as the equation. What result would change your mind about why chains help?</li>
  <li>Wang: if most sampled chains make the same mistake, the vote picks it. What could detect a shared error?</li>
  <li>Kojima: why might one fixed sentence work at 175B and not at 6.7B?</li>
  <li>Yao: when should a model stop thinking and look something up?</li>
  <li>Chen: when is "the most consistent answer" the wrong thing to pick?</li>
</ol>

</div>

Note:
One question per reading, for discussion rather than for answers. Wei's variable-compute ablation prompts for dots equal in number to the characters in the needed equation, and performs about the same as the baseline; the paper concludes that extra compute alone is not the reason chains help. Ask what evidence would show the chain's content, not just its presence, matters. Self-consistency assumes wrong chains scatter; ask what happens when they agree. Kojima reports that chain of thought is not effective on smaller models; the scale curves run from 0.3B to 175B for Original GPT-3. ReAct lets the model decide inside the prompt when to search. Chen's selection asks the model which answer is most consistent, which is not always the right answer. (Ours) In Chen, USC on PaLM 2-L is within 0.2 of the vote on GSM8K.

