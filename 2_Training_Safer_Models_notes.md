# 2 Training safer models — study notes

**Independent study notes based on BlueDot Technical AI Safety, Unit 2.**  
**Evidence snapshot:** 10 December 2026  
**Public edition prepared:** 11 December 2026

These AI-assisted notes are not official BlueDot material and do not imply endorsement by BlueDot or the cited authors. They preserve concise paraphrases, source links, important qualifications and original teaching examples. Course exercises, answer keys, quizzes and personal project planning are omitted.

**Coverage:** all 20 assigned readings, the introduction, linked technical references and additional resources A13–A22. Read original sources for complete methods and arguments. The companion [Unit 1 notes](1_Tech_Challenges_with_AI_notes.md) introduce the A1–A12 reading IDs.

## Contents

1. [Quick revision and source access](#1-quick-revision-and-source-access)
2. [Feeding AI good data](#2-feeding-ai-good-data)
3. [Teaching AI right from wrong](#3-teaching-ai-right-from-wrong)
4. [More safety techniques](#4-more-safety-techniques)
5. [Additional resources worth including](#5-additional-resources-worth-including)
6. [Other linked technical references](#6-other-linked-technical-references)
7. [Source register and access record](#7-source-register-and-access-record)

## 1. Quick revision and source access

### The central question

**How can training make a model safer, and how can we tell whether it has worked?** The introduction groups the unit around data filtering, human feedback, and scalable oversight. Its [video][U2-intro-video] is accompanied here by the [accessible course introduction][U2-intro].

| Approach | What changes? | Question to ask when evaluating it |
| --- | --- | --- |
| Input data filtering | The material from which the model learns. | Did the resulting model lose the unwanted capability or behaviour, while preserving useful performance? |
| Human or AI feedback | Which responses training encourages. | Does the feedback reward the outcome we want, or merely an answer that looks good to the evaluator? |
| Scalable oversight | How difficult outputs are assessed and turned into feedback. | Does assistance let the supervisor detect errors it would otherwise miss? |

This table is a synthesis of the assigned material [U2-D1], [U2-R2], [U2-C2]. These approaches can be combined; none makes the other questions disappear.

### Five distinctions to keep available

1. **Knowledge versus behaviour:** lacking a capability differs from possessing it but usually refusing to use it. Filtering and refusal training target different parts of this distinction [U2-D2].
2. **A reward versus the real objective:** a score is evidence about a desired result, and can be an imperfect substitute for it [U2-R3].
3. **A fluent explanation versus a trustworthy decision:** a model's written account need not expose every cause of its answer [U2-O1].
4. **An information gap versus a reasoning gap:** supplying missing evidence differs from helping a judge assess a problem beyond its abilities [U2-O5], [U2-O6].
5. **Measured improvement versus universal safety:** an experiment establishes a result for its models, tasks, metrics, and conditions. Expanding the claim requires additional evidence.

### An original example linking the three approaches

Imagine a company training an assistant to edit project documents. It filters confidential material out of the training set; collects preferences for useful edits; and asks a second model to review difficult changes. A failure remains possible: the assistant silently changes a crucial number, its reviewer concentrates on grammar, and the user accepts the polished result.

For this example, the interesting questions are concrete: Did the training signal penalise changes to meaning? Can the reviewer compare against the source? Does the system preserve an edit history and require review before publishing? These questions connect training to the conditions under which the assistant is used. They are a proposed analysis, not a reported incident.

### How the sources were accessed

| Material | Basis of these notes |
| --- | --- |
| Unit introduction | The supplied course text and accessible course page; no claim to a timestamped summary of the introduction video. |
| Rational Animations GPT-2 video | The creators' published script, checked against the original 2019 research paper. |
| Julian Michael debate video | The official FAR.AI transcript of the exact assigned talk. |
| Written resources | The linked articles, research pages, papers, or assigned paper sections. |
| AWS RLHF diagram | The actual image was visually inspected. |
| New readings | Publication details and relevant claims checked as of the date above; recommendation notes are not full paper reviews. |

## 2. Feeding AI good data

### D1. What is input data filtration in AI safety?

**Sarah Hastings-Woodhouse, BlueDot — 5 June 2025.** [Read][U2-D1]

- **Collection:** choose which data to gather.
- **Audit:** identify unwanted or sensitive material using classifiers and human review.
- **Exclusion:** select thresholds and remove material; then assess the trained model.
- **Post-training:** examples can also support refusal training, which is a separate intervention.
- **Limits:** useful and harmful applications can depend on overlapping knowledge.

**Remember:** passing a document filter does not by itself establish desirable model behaviour. 

### D2. Deep Ignorance

**Kyle O'Brien, Stephen Casper and colleagues — first submitted 8 August 2025; revised 17 February 2026, ICLR 2026.** [Project][U2-D2] · [Paper and version history][U2-D2-paper]

- **Question:** can preventing knowledge acquisition withstand later modification better than teaching refusal?
- **Design:** compare several 6.9B models trained with different filtering regimes.
- **Finding:** reduced biothreat-proxy performance and resistance to tested fine-tuning, while unrelated benchmarks were largely preserved.
- **Boundary:** information supplied in context remained useful; combined retrieval and fine-tuning defeated the tested defences.

**Remember:** a promising layer, with specific attack and evaluation conditions. The current project reflects the revised paper, not necessarily only its original 2025 version.

### D3. Enhancing Model Safety through Pretraining Data Filtering

**Yanda Chen and colleagues, Anthropic — 19 August 2025.** [Read][U2-D3]

- **Classifier comparison:** evaluate ways to select documents for exclusion.
- **Training comparison:** hold training-data quantity constant between conditions.
- **Assessment:** compare harmful-knowledge proxies and useful capabilities. Better classifier test scores did not always yield better downstream results.

**Read the headline carefully:** accuracy changed from **33.7% to 30.8%**, with **25% chance accuracy**. The reported reduction is in performance **above chance**:

\[
1-\frac{30.8-25}{33.7-25}\approx 33.3\%.
\]

That is a **2.9-percentage-point** raw accuracy decrease, not a 33-point fall or a measured reduction in real-world harm. 

### D4. A small number of samples can poison LLMs of any size

**Alexandra Souly and colleagues, Anthropic / UK AISI / Alan Turing Institute — 9 October 2025; paper submitted 8 October.** [Article][U2-D4] · [Paper][U2-D4-paper]

- **Question:** does successful poisoning require a fixed proportion of the corpus?
- **Experiment:** models from **600M to 13B parameters** were trained with different clean-data quantities.
- **Result:** **250 poisoned documents** sufficed for the tested triggered gibberish behaviour.
- **Boundary:** the study did not establish the same result for every model size or every harmful behaviour.

**Remember:** a very small contaminated fraction can matter. 

### A reusable way to assess a filtering claim

This is a proposed review checklist, not a claim that any one paper meets every item:

| Question | What a useful answer would specify |
| --- | --- |
| What is being removed? | A capability, a topic, a behaviour, or a particular attack pattern. |
| What remains useful? | Relevant beneficial tasks, including those close to the excluded domain. |
| What does the test measure? | Actual task completion, a knowledge proxy, refusal, or classifier accuracy. |
| What changes after training? | Retrieval, prompts, tool access, or further fine-tuning. |
| Compared with what? | A matched model and training budget, with changes beyond filtering documented. |
| What would count against the claim? | A held-out failure condition selected before examining the results. |

## 3. Teaching AI right from wrong

### The three training stages at a glance

| Stage | What is learned? | Training signal |
| --- | --- | --- |
| Supervised fine-tuning (SFT) | How to produce demonstrated responses to prompts. | Approved example responses. |
| Reward modelling | How to score candidate responses. | Human or AI comparisons. |
| Policy optimisation | How to generate higher-scoring responses. | Reward-model scores, commonly with a constraint on changes. |

This is the classic pipeline illustrated in the assigned [AWS diagram][U2-AWS]. It is a useful teaching example, rather than a description of every modern post-training method. Direct Preference Optimization, for example, learns from preference pairs without the same separate reward-model/PPO loop [A21].

A schematic objective is **increase predicted reward while penalising excessive departure from a reference model**. If written as “reward minus penalty,” the expression is maximised; a corresponding loss to minimise has the opposite sign [U2-R2]. Feedback source, training objective, and optimisation algorithm are separate choices. This helps explain why “AI feedback” does not describe a whole training pipeline by itself.

### R1. The True Story of How GPT-2 Became Maximally Lewd — Rational Animations, 2024

[Video](https://www.youtube.com/watch?v=qV_rOlHjvvs) · [Creators' script](https://www.lesswrong.com/posts/xD3wymX24BpqezBpw/the-true-story-of-how-gpt-2-became-maximally-lewd) · [Original research, §4.4](https://arxiv.org/pdf/1909.08593)

- **Part I, GPT:** Pretraining teaches continuation of text; it does not by itself specify the desired assistant behaviour.
- **Part II, feedback:** Human comparisons help train a preference predictor. A second constraint discourages excessive movement away from the reference language model.
- **Part III, the incident:** A refactor introduced sign errors involving reward and the KL penalty. Training reinforced very negatively rated but coherent continuations.
- **Part IV, aftermath:** An apparently small implementation error can reverse the practical objective. Monitoring and interruption mechanisms matter alongside the training method.

**Caution:** The script's deleted-minus-sign scenario is an illustrative reconstruction; the paper does not establish that exact code edit. This incident demonstrates a training bug, not proof that the model deliberately deceived anyone.

### R2. A simple technical explanation of RLH(AI)F — Li-Lian Ang, 21 September 2024

[Article](https://kairos.fm/simple-technical-rlhaif/)

- **Language models:** Changing numerical parameters changes which continuations receive high probability.
- **Human feedback:** People compare outputs; a learned model predicts preferences so humans need not score every training response.
- **Updating behaviour:** Optimisation encourages high-scoring responses while penalising excessive departure from a reference model.
- **AI feedback:** In the Constitutional AI example, principles guide AI critiques, revisions and comparisons, reducing some human labelling work.

**Caution:** Elo ratings are an explanatory option, not a required RLHF stage. Its “score minus penalty” expression is an objective to maximise; a minimised loss needs the opposite sign. The proportion of parameters updated depends on the implementation.

### R3. Problems with RLHF for AI safety — Sarah Hastings-Woodhouse, 19 August 2024

[Article](https://blog.bluedot.org/p/rlhf-limitations-for-ai-safety)

- **Sycophancy:** Approval can favour agreement or reassuring presentation over truth.
- **Situational awareness and deception:** A model behaving acceptably during evaluation need not do so in other situations. These are risks to investigate, not automatic consequences of RLHF.
- **Feedback quality:** Inconsistent instructions, annotator disagreement and limited attention make labels imperfect.
- **Complex outputs:** Human judgments become less reliable when checking the answer requires expertise or more time than the evaluator has.
- **Jailbreaks and later modification:** Behavioural training can fail under adversarial inputs; access to weights can also permit further training that removes safeguards.

**Limit:** This is a conceptual overview, not an experiment showing all listed failures in every model.

### R4. Optional: Illustrating RLHF — Nathan Lambert, Louis Castricato, Leandro von Werra and Alex Havrilla, 9 December 2022

[Article](https://huggingface.co/blog/rlhf)

The article separates three tasks: choosing a pretrained starting model, learning a reward model from preferences, and updating the policy with PPO plus a reference-model constraint. Implementation choices vary. Its software examples are historical; check current documentation before using them.

### R5. Optional: Constitutional AI: Harmlessness from AI Feedback — Yuntao Bai et al., 15 December 2022

[Paper](https://arxiv.org/abs/2212.08073) · [Readable full text](https://arxiv.org/html/2212.08073v1)

- **§1.2:** Principles guide both supervised and reinforcement-learning stages.
- **§3.1:** Generate responses, critique them against principles, revise them and fine-tune on the revisions.
- **§3.4:** Additional revision rounds improved some safety-related measurements, with helpfulness tradeoffs; more principles did not uniformly improve scores.
- **§4.1:** AI comparisons supply harmlessness feedback; a preference model supplies rewards for further training.
- **§6.1:** Future work includes better red teaming, online adaptation and understanding generalisation.
- **§6.2:** Easier behavioural control has dual-use implications; reducing human involvement may also reduce opportunities to observe failures.

**Takeaway:** AI judges can reproduce shared blind spots. **Essential qualification:** “Without human labels” refers to harmlessness labels in this experiment. Human helpfulness feedback and human-selected principles still played roles. This is not evidence that all human oversight can be removed.

## 4. More safety techniques

### C1. An Approach to Technical AGI Safety and Security

**Google DeepMind Safety Research — 8 April 2025.** [Read][U2-C1]  
**Assigned focus:** “Misalignment” and “Training an aligned model.”

- **Misalignment:** training and external controls are complementary responses to models pursuing unintended goals.
- **Amplified oversight:** AI assistance may help people evaluate difficult work.
- **Guiding behaviour:** convert judgments into effective learning signals, potentially including critiques.
- **Robust training:** improve coverage using adversarial examples, active learning and deployment feedback.

**Remember:** improving a judge, learning from it, and covering unfamiliar situations are separate challenges. This is a research strategy, not a demonstrated complete solution.

### C2. Can we scale human feedback for complex AI tasks?

**Adam Jones, BlueDot — 18 March 2024.** [Read][U2-C2]

- **Problem:** evaluators can approve answers they cannot verify.
- **Decomposition:** split difficult work into assessable pieces.
- **Recursive assistance:** use existing models to help evaluate subsequent ones.
- **Other approaches:** principles, debate and weak-to-strong learning offer different sources of supervision.
- **Limits:** tasks may resist decomposition; assistants can share blind spots or persuade the judge incorrectly.

**Remember:** increasing feedback quantity does not ensure its quality. The boundaries of “scalable oversight” vary between research discussions.

### C3. Recommendations for Technical AI Safety Research Directions

**Anthropic Alignment Science team — 2025.** [Read][U2-C3]  
**Assigned focus:** “Scalable oversight.” The publication year is verified; an exact publication day is not asserted here.

- **Central issue:** oversight can be costly or systematically wrong, and learners may exploit predictable mistakes.
- **Experimental proposal:** introduce known biases into supervision, then compare proposed methods against independent ground truth to check whether they prevent exploitation of those biases.
- **Research routes:** recursive oversight, debate, weak-to-strong learning, and eliciting honest reports.

**Remember:** a supervisor's blind spot can become an optimisation opportunity. This is a research agenda, not a list of solved techniques.

### O1. What is deliberative alignment?

**Sarah Hastings-Woodhouse, BlueDot — 23 May 2025.** [Read][U2-O1]

- **Mechanism:** train models to consider explicit safety principles before responding.
- **Training:** examples and rewards encourage appropriate application of those principles.
- **Hope:** reason about unfamiliar cases rather than rely only on familiar examples.
- **Limits:** rules may be incomplete, evaluators mistaken, and written explanations unfaithful.

**Remember:** an articulate account of a rule is not proof of reliable compliance. 

### O2. Detecting and reducing scheming in AI models

**OpenAI with Apollo Research — 17 September 2025.** [Read][U2-O2]

- **Setup:** constructed environments tested defined covert actions, including hidden changes to task-relevant information.
- **Intervention:** anti-scheming training using explicit principles.
- **Reported out-of-distribution results:** covert-action rates fell from **13% to 0.4% for o3** and **8.7% to 0.3% for o4-mini**.
- **Limits:** residual failures, evaluation awareness, and incomplete visibility complicate interpretation.

**Correction to the course description:** these are not estimates of deception in ordinary user interactions. This reading was already recommended as **A8** in the [Unit 1 public notes](1_Tech_Challenges_with_AI_notes.md) and is assigned here.

### O3. What is AI debate, and can it make systems safer?

**Sarah Hastings-Woodhouse, BlueDot — 24 April 2025.** [Read][U2-O3]

- **Setup:** models support competing answers and challenge opposing claims.
- **Decision:** a judge uses the exchange to choose an answer, potentially generating training feedback.
- **Hope:** exposing an error may be easier than independently solving the whole task.
- **Limits:** persuasion, shared mistakes, collusion and an overwhelmed judge.

**Remember:** the debate must reward justified answers for its verdicts to be useful. 

### O4. Empirical Progress on Debate

**Julian Michael — 25 October 2024.** [Video][U2-O4-video] · [Official transcript][U2-O4]

- **Evaluation:** compare an assisted, less knowledgeable judge against an expert reference.
- **Evidence:** promising reading-task results depend on the experimental setup.
- **Open questions:** transfer across tasks and usefulness as a training signal.
- **Wider point:** truth, responsiveness to a request, and serving a person's interests are distinct.

**Remember:** improving an isolated judgment is an intermediate achievement. 

### O5. Debating with More Persuasive LLMs Leads to More Truthful Answers

**Akbir Khan, John Hughes, Dan Valentine and colleagues — 9 February 2024; revised 25 July 2024.** [Paper][U2-O5]

- **Design:** debaters can read a story unavailable to the judge.
- **Finding:** reported judge accuracy improves from **48% to 76%** for weaker models, and **60% to 88%** for humans.
- **Boundary:** this does not show that persuasion improves truthfulness across arbitrary tasks.

**Remember:** the missing-information setup matters. 

### O6. On scalable oversight with weak LLMs judging strong LLMs

**Zachary Kenton and colleagues — 5 July 2024; revised 12 July.** [Paper][U2-O6]

- **Comparisons:** debate, a single adviser, and direct answering across multiple tasks.
- **Results:** debate beats consultancy with randomly assigned positions; compared with direct answering, benefits are clearer with an information gap and mixed otherwise.
- **Position choice:** with freely chosen positions, debate judges were less often persuaded to accept incorrect answers than consultancy judges.

**Remember:** this qualifies the earlier result rather than simply disproving it. The judges here are LLMs, not evidence about every human overseer.

### O7. What is Weak-to-Strong Generalisation?

**Sarah Hastings-Woodhouse, BlueDot — 1 May 2025.** [Read][U2-O7]

- **Setup:** a weaker model supplies labels to train a stronger pretrained model.
- **Possibility:** the student uses existing capabilities to exceed its teacher.
- **Limits:** the student may also imitate systematic errors; results vary by task.

**Remember:** the weak teacher does not create all the student's knowledge from scratch. Model-to-model results are an imperfect stand-in for human supervision of future superhuman systems.

### O8. Weak-to-Strong Generalization: Eliciting Strong Capabilities With Weak Supervision

**Collin Burns, Pavel Izmailov, Jan Hendrik Kirchner and colleagues — 14 December 2023.** [Paper][U2-O8]

- **Tasks:** language understanding, chess and reward modelling.
- **Findings:** stronger students can exceed weak teachers; useful methods and remaining gaps vary by task. Reward modelling proves comparatively difficult.
- **Metric:** performance gap recovered (PGR) measures progress between the weak supervisor and a stronger supervised reference.

For a higher-is-better score, the idea is:

\[
\mathrm{PGR}=\frac{\text{student score}-\text{weak score}}{\text{strong reference score}-\text{weak score}}.
\]

**Remember:** PGR is not accuracy. **Original arithmetic illustration:** if the weak score is 60, the reference 90, and the student 75, PGR is 0.5. That represents half the gap; the student's score is 75. 

### Comparing the techniques

The following questions are a synthesis to guide study, rather than a ranking of proven effectiveness [U2-C1], [U2-C2], [U2-O1]–[U2-O8].

| Technique | Intended contribution | Assumption to investigate |
| --- | --- | --- |
| Decomposition / recursive assistance | Make difficult work assessable in smaller parts. | The pieces cover what matters, and combining them preserves correctness. |
| Constitutional AI | Produce feedback using human-selected principles. | The principles and AI's interpretation capture the intended requirements. |
| Deliberative alignment | Improve application of safety requirements to particular cases. | Training rewards genuine compliance and the requirements are appropriate. |
| Debate | Expose decisive disagreements for a judge. | Correct criticism can be understood and rewarded. |
| Weak-to-strong learning | Elicit stronger capabilities from weaker supervision. | The student generalises beyond errors instead of copying them. |

## 5. Additional resources worth including

**Research snapshot: 10 December 2026.** The list below supplements the supplied Unit 2 reading list. It does not claim these topics are absent from the whole BlueDot course. The first six entries are from 2026; the others fill substantive gaps even though they are older. IDs continue the A1–A12 sequence in the public Unit 1 notes.

| ID | Resource and date | Why it belongs with this unit | Scope to preserve |
| --- | --- | --- | --- |
| A13 | [Shaping capabilities with token-level data filtering][A13] — Neil Rathi and Alec Radford, **29 January 2026**, revised 30 January. | Extends the filtering discussion from excluding whole documents to selecting smaller text units, with attention to retained usefulness. | Medical knowledge is a proxy domain; this is not a general guarantee of harmful-capability removal. |
| A14 | [Poisoning Fine-tuning Datasets of Constitutional Classifiers][A14] — Chase Bowers and colleagues, **24 April 2026**. | Safety filters also depend on trustworthy training data. Connects data provenance to the reliability of a protective component. | Assumes access to fine-tuning data; the tests do not establish invisibility to every adaptive red team. |
| A15 | [Pretraining Data Can Play a Large Role in Misalignment][A15] — Jacob Goldman-Wetzler and colleagues, **9 December 2026**. | Directly links pretraining choices with behaviour after post-training, connecting the unit's first two themes. | Unusual, low-probability continuations are deliberately elicited; gains do not consistently transfer to standard agentic alignment tests. Very recent evidence. |
| A16 | [Automated Alignment Researchers][A16] / [Automated Weak-to-Strong Researcher][A16-technical] — Anthropic, **14 April 2026**. | Updates the 2023 work with agents that propose and test oversight methods. Introduces practical research on accelerating alignment work. | Narrow classification testbeds; mathematics and coding settings expose loopholes. Gap recovery is not raw accuracy or a solution to general oversight. |
| A17 | [How AI agents shape experts' judgment calls][A17] — Amaç Herdağdelen, Hailey Joren and Alex Tamkin, **27 October 2026**. | Adds the human side of oversight: an assistant can influence how experts frame and decide a problem. | Fifty analysts in a constructed task; deliberately strengthened agent preferences. Not an ordinary-use manipulation rate. |
| A18 | [Safety and alignment in an era of long-horizon models][A18] — OpenAI, **20 July 2026**. | Connects training to extended autonomous work, where evaluating isolated answers misses whole-task behaviour. | A lab account of limited internal deployment, interventions and evaluations; not an independent causal comparison of all safeguards. |
| A19 | [Inoculation Prompting][A19] — Anthropic, **16 October 2025**. | Shows how training context can affect whether undesirable example behaviour generalises, complementing the question of what data to exclude. | Four supervised fine-tuning settings; some harmful-prompt compliance can increase. This is not a universal repair. |
| A20 | [Sycophancy in GPT-4o][A20] — OpenAI, **29 April 2025**. | A deployment case connecting short-term feedback with unwanted agreeable behaviour and the need for better evaluations. | An official incident account; not evidence that every preference-trained model behaves this way. |
| A21 | [Direct Preference Optimization: Your Language Model is Secretly a Reward Model][A21] — Rafael Rafailov and colleagues, **29 May 2023**, revised 29 July 2024. | Prevents the classic PPO pipeline from being mistaken for the only way to learn from preferences. | A different objective does not resolve unreliable preferences or value disagreements. Foundational addition, not a 2026 update. |
| A22 | [Open Problems and Fundamental Limitations of Reinforcement Learning from Human Feedback][A22] — Stephen Casper and colleagues, **27 July 2023**, revised 11 September. | Provides the primary survey behind distinctions between implementation problems and limits of unaided human supervision. | A research synthesis and taxonomy, not a theorem that all assisted oversight must fail. |

**Suggested order:** A22 for the map of limitations; A21 to understand alternative preference training; A13 for updated filtering; A16 for oversight progress; A17 to examine the human supervisor. Choose A14 or A18 if security or agent engineering interests you. A15 is especially fresh, so read it for the question and experimental setup rather than treating it as settled consensus. These priorities are study suggestions.

## 6. Other linked technical references

These links support the training concepts in the course. Their inclusion does not reproduce the associated exercise instructions or answers.

| Resource | Study relevance and qualification |
| --- | --- |
| [AWS RLHF diagram][U2-AWS] | Illustrates supervised fine-tuning, preference comparisons and policy optimisation. The diagram omits some details found in common implementations, including the reference-model KL penalty. It is a teaching schematic. |
| [Gemma model card][U2-Gemma] | Documents the older model family linked by the course. Model-card training history and prompt conventions matter when interpreting base/instruction-tuned differences; this guide reports no new model run. |
| [Wikipedia Manual of Style][U2-Wikipedia] | An example of a detailed, context-dependent editorial specification. It supplies a real-world reference for discussing the gap between written requirements and measured compliance; no claim of a trained style-compliant model is made. |
| [Deep Reinforcement Learning from Human Preferences][U2-humanprefs], Christiano et al., 2017 | A foundational method for learning behaviour from human preference comparisons. It motivates comparing outcomes when writing ideal demonstrations is difficult; preference quality remains a separate issue. |
| [Training language models to follow instructions with human feedback][U2-instructgpt], Ouyang et al., 2022 | A primary account of demonstration-based fine-tuning, preference modelling and policy optimisation. The reported procedure is a concrete method, not a requirement that every preference-learning approach use identical stages. |

The original GPT-2 preference-fine-tuning paper is linked with resource R1 above. The AWS image was inspected during the original guide's source review; the other links are retained as technical context, not reports of independent replications.

## 7. Source register and access record

The `U2-` labels identify this unit's course and supporting sources. A13–A22 identify the additional readings. Source summaries and access qualifications reflect the 10 December 2026 research snapshot; preparing this public edition did not run model experiments or freshly audit every source. Original examples and suggested reading priorities are distinguished from source-reported findings.

[U2-intro]: https://bluedot.org/courses/technical-ai-safety/2/1
[U2-intro-video]: https://www.youtube.com/watch?v=o1jxMLEFr9I
[U2-D1]: https://blog.bluedot.org/p/data-filtration
[U2-D2]: https://deepignorance.ai/
[U2-D2-paper]: https://arxiv.org/abs/2508.06601
[U2-D3]: https://alignment.anthropic.com/2025/pretraining-data-filtering/
[U2-D4]: https://www.anthropic.com/research/small-samples-poison
[U2-D4-paper]: https://arxiv.org/abs/2510.07192
[U2-R1]: https://www.lesswrong.com/posts/xD3wymX24BpqezBpw/the-true-story-of-how-gpt-2-became-maximally-lewd
[U2-R1-video]: https://www.youtube.com/watch?v=qV_rOlHjvvs
[U2-R1-paper]: https://arxiv.org/pdf/1909.08593
[U2-R2]: https://kairos.fm/simple-technical-rlhaif/
[U2-R3]: https://blog.bluedot.org/p/rlhf-limitations-for-ai-safety/
[U2-R4]: https://huggingface.co/blog/rlhf
[U2-R5]: https://arxiv.org/abs/2212.08073
[U2-AWS]: https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2023/08/31/ML-14874_image001.jpg
[U2-Wikipedia]: https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style
[U2-Gemma]: https://gemma.ai/models/gemma-1/
[U2-C1]: https://deepmindsafetyresearch.medium.com/an-approach-to-technical-agi-safety-and-security-25928819fbc6
[U2-C2]: https://blog.bluedot.org/p/scalable-oversight-intro/
[U2-C3]: https://alignment.anthropic.com/2025/recommended-directions/
[U2-O1]: https://blog.bluedot.org/p/deliberative-alignment
[U2-O2]: https://openai.com/index/detecting-and-reducing-scheming-in-ai-models/
[U2-O3]: https://blog.bluedot.org/p/what-is-ai-debate-and-can-it-make-systems-safer
[U2-O4-video]: https://www.youtube.com/watch?v=QzumRZ9NjRw
[U2-O4]: https://www.far.ai/event-recordings/julian-michael-empirical-progress-on-debate
[U2-O5]: https://arxiv.org/abs/2402.06782
[U2-O6]: https://arxiv.org/abs/2407.04622
[U2-O7]: https://blog.bluedot.org/p/what-is-weak-to-strong-generalisation
[U2-O8]: https://arxiv.org/abs/2312.09390
[A13]: https://arxiv.org/abs/2601.21571
[A14]: https://alignment.anthropic.com/2026/backdooring-classifiers/
[A15]: https://alignment.anthropic.com/2026/pretraining-misalignment/
[A16]: https://www.anthropic.com/research/automated-alignment-researchers
[A16-technical]: https://alignment.anthropic.com/2026/automated-w2s-researcher/
[A17]: https://www.anthropic.com/research/agents-judgment-calls
[A18]: https://openai.com/index/safety-alignment-long-horizon-models/
[A19]: https://alignment.anthropic.com/2025/inoculation-prompting/
[A20]: https://openai.com/index/sycophancy-in-gpt-4o/
[A21]: https://arxiv.org/abs/2305.18290
[A22]: https://arxiv.org/abs/2307.15217
[U2-humanprefs]: https://arxiv.org/abs/1706.03741
[U2-instructgpt]: https://arxiv.org/abs/2203.02155
