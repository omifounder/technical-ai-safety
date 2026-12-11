# Technical AI Safety — Unit 4: Understanding AI

**Independent, AI-assisted study notes.** These notes accompany the [BlueDot Technical AI Safety course](https://bluedot.org/courses/technical-ai-safety). They are not official BlueDot material and do not imply endorsement by BlueDot or the source authors. Original publications are linked beside the summaries; interpretations and limitations should be checked against those sources.

**Evidence snapshot:** 10 December 2026.
**Public notes edition:** 11 December 2026.
**Scope:** all 18 separately listed readings, five embedded foundations/prerequisites, methodological supporting sources, and additional resources A33–A42. Source summaries distinguish published findings from attributed arguments.

These notes contain resource summaries and conceptual explanations. Course exercises, worked answers, personal planning and private document links are excluded. The underlying personal study guide remains unchanged.

## Contents

1. [Quick revision and essential distinctions](#1-quick-revision-and-essential-distinctions)
2. [Required foundations](#2-required-foundations)
3. [Optional foundations and critiques](#3-optional-foundations-and-critiques)
4. [Five embedded foundations and prerequisites](#4-five-embedded-foundations-and-prerequisites)
5. [Interpretability in practice: required resources](#5-interpretability-in-practice-required-resources)
6. [Interpretability in practice: optional resources](#6-interpretability-in-practice-optional-resources)
7. [How to assess an interpretability claim](#7-how-to-assess-an-interpretability-claim)
8. [Additional resources worth including](#8-additional-resources-worth-including)
9. [Source register and access notes](#9-source-register-and-access-notes)

## 1. Quick revision and essential distinctions

### The question connecting Units 1–4

Unit 1 asked why AI can be unsafe; Unit 2 examined training; Unit 3 asked how to detect danger. **Unit 4 asks what internal evidence can tell us about a model, and whether that knowledge improves a safety decision.** The [course introduction][U4-intro] and [introductory video][U4-intro-video] set up this complementary role.

A useful organising question is: **What does this tool let us discover, what evidence supports that discovery, and what would we do differently because of it?** This is a study framework rather than a quotation from BlueDot.

### Six points to remember

1. **An internal measurement can support several different claims.** Predicting a property, explaining a computation, changing an output, and preventing harm require different tests. State which one was demonstrated.
2. **Probing asks what can be read from internal activity.** A successful reader does not by itself show how the original model uses the information. Probe design and control tasks matter [U4-S1].
3. **Sparse autoencoders offer an alternative vocabulary for activations.** Their learned features need not be unique, complete, or equivalent to the model's own semantic units. Evaluate the tool, including whether repeated training produces consistent features [A37], [A38], [A39].
4. **Visible reasoning is another source of evidence.** It can be informative without revealing every relevant computation. Its usefulness should be measured as models and training change [A34].
5. **A constructed failure is a test case.** It helps ask whether a method finds a known problem; additional evidence is needed to infer how often that problem occurs naturally [U4-P3].
6. **Safety impact depends on the response to the evidence.** A flag must lead to a useful review, restriction, correction, or deployment decision. Include that step when evaluating the technique.

Points 1 and 6 are our synthesis and will be developed with a hypothetical example below.

### Three qualifications to the course framing

**Interpretability is empirical science too.** Hypotheses must survive measurements and interventions; Nanda makes this point in his linked research guide [U4-B2].

**Basic science and pragmatic research overlap.** Ask what a project aims to deliver. Useful partial understanding can inform a decision without a complete reverse engineering of the model [U4-F3].

**Direct intervention is already experimentally possible.** Feature steering and circuit interventions have changed behaviour in published studies [U4-O2]; [U4-O3]. The stronger ambition is reliable, selective intervention across relevant settings, with acceptable side effects. A demonstration of influence does not establish that level of control.

### Small glossary

| Term | Plain-English meaning | Question to keep asking |
| --- | --- | --- |
| Activation | A numerical value produced inside a model while it processes an input. | Which layer, position, model version and input produced it? |
| Neuron | One computational unit or coordinate in a layer. | Does it respond to several different things? |
| Feature | A represented property or pattern identified under a particular analysis. | Is its label supported across varied examples? |
| Polysemanticity | One neuron is associated with multiple seemingly different concepts. | Are we confusing a convenient coordinate with a single concept? |
| Superposition | More features are represented than there are available dimensions, using overlapping directions. | What interference or ambiguity does this create? |
| Circuit | A proposed collection of computations connecting internal components to a behaviour. | Does it predict and survive controlled interventions? |
| Sparse autoencoder, or SAE | An auxiliary model that reconstructs activations using relatively few active components from a larger learned dictionary. | Is its reconstruction useful for the actual scientific or safety question? |
| Probe | A separate predictor trained on internal activations. | Is it reading a useful signal, memorising a task, or exploiting a shortcut? |
| Activation patching | Replacing selected internal values with values from another run. | Is the replacement well controlled and relevant to normal computation? |
| Steering | Changing internal activity to influence behaviour. | What else changes, and does the effect persist on new cases? |
| Attribution graph | A partial map of influences used to investigate a response. | What has been omitted or approximated? |
| Monitorability | How well a monitor can detect relevant behaviour from the information it can inspect. | How was detection measured, and on which situations? |

For technical foundations, see B1, B3, B4, P1 and O3; probe controls are discussed in [Hewitt and Liang][U4-S1]. These definitions are working explanations, not claims that all papers use identical terminology.

## 2. Required foundations

### R1. What Do Neural Networks Really Learn? Exploring the Brain of an AI Model

- **Published:** 14 June 2024. Script credited to Arthur Frost.
- **Assigned video:** <https://www.youtube.com/watch?v=jGCvY4gNnA8>
- **Reading basis:** The creator’s exact published script, not video playback: [Rational Animations’ intro to mechanistic interpretability](https://www.lesswrong.com/posts/tSNygWGHdpiBvzp4D/rational-animations-intro-to-mechanistic-interpretability).

**Intro:** InceptionV1 illustrates why knowing a network’s arithmetic differs from understanding its learned algorithm. **Visualisation by optimisation:** Highly activating examples and optimised images suggest what a channel detects; regularisation affects those visualisations. **Circuits:** Inspecting connections and testing curve or dog-head mechanisms explains how features combine. **Polysemanticity:** One channel can respond to several apparently unrelated patterns. **Closing:** Interpretability develops through experiments and revised hypotheses. These visual-model examples establish useful methods, not complete understanding of modern language models; a compelling activation picture alone does not establish causal importance or reveal everything a neuron does.

### R2. Introduction to Mechanistic Interpretability

- **Published:** 19 August 2024; by Sarah, BlueDot.
- **Source:** <https://blog.bluedot.org/p/introduction-to-mechanistic-interpretability>

**Motivation:** Internal analysis might help diagnose bias, reward hacking and other failures, and support targeted interventions. **Looking inside:** Features describe represented information; circuits describe computations connecting representations. **Superposition:** Concepts need not map neatly onto individual neurons. **Sparse autoencoders:** An auxiliary network reconstructs activations using a sparse set of learned directions. **Steering:** Changing an internal direction can change outputs. Treat proposed safety benefits as possibilities requiring validation. An SAE does not automatically replace the original neurons with clean concepts, and interpretable directions do not establish unique ground truth, complete coverage or reliable control in every context.

### R3. Neel Nanda on the race to read AI minds

- **Published:** 8 September 2025. Interview recorded 17 and 21 July 2025.
- **Assigned portion:** “The episode in a nutshell”; linked guide/interlude treated separately below.
- **Source:** <https://80000hours.org/podcast/episodes/neel-nanda-mechanistic-interpretability/>

**Changing ambitions:** Nanda favours useful partial insight over making full reverse engineering a prerequisite for impact. **Methods:** Start with simple baselines and compare tools on the actual downstream task; known labels and discovering unknown concepts pose different problems. **SAEs:** Feature discovery can help, but additional complexity and imperfect representations can limit usefulness. **Research practice:** Investigate consequential behaviour, test explanations and remain willing to revise them. This is an evolving research judgment, not proof that basic research is obsolete or that one method always wins. Toy-case explanations of shutdown resistance or blackmail cannot settle intent across models and settings.

### R4. The Misguided Quest for Mechanistic AI Interpretability

**Dan Hendrycks and Laura Hiscott · 15 May 2025 · critique essay**

[Assigned article](https://aifrontiersmedia.substack.com/p/the-misguided-quest-for-mechanistic) · [Current article URL](https://newsletter.ai-frontiers.org/p/the-misguided-quest-for-mechanistic)

- **Opening argument:** Useful explanations of complex systems may operate at higher levels than exhaustive reconstruction of their smallest parts.
- **Technical criticism:** The authors question whether attractive feature labels and circuit stories reliably predict unfamiliar cases, and whether present methods scale affordably.
- **Evidence and interpretation:** They cite shortcomings of visualization, attribution, neuron analysis, circuits, and sparse autoencoders, then draw a broadly pessimistic conclusion about the programme.
- **Reading caution:** These methods differ; a failed saliency method does not refute every causal intervention. Treat the broad verdict as the authors’ judgment, and ask which specific prediction each example actually disproves.

## 3. Optional foundations and critiques

### C1. MoSSAIC: AI Safety After Mechanism

**Matt Farr, Aditya Arpitha Prasad, Chris Pang, Aditya Adiga, Jayson Amati and Sahil K · 2025 course resource · position paper**

[Assigned OpenReview PDF](https://openreview.net/pdf?id=n7WYSJ35FU) · [Author-hosted full PDF](https://groundless.ai/papers/mossaic.pdf) · [Author-hosted HTML](https://groundless.ai/mossaic)

- **Section 2:** The authors question whether interpretable internal structure supplies dependable safety conclusions, including monitors’ resistance to manipulation.
- **Section 3:** Scenarios involving changed architectures, agent tools, self-modification and distributed activity illustrate analyses that might stop covering the relevant system.
- **Section 4:** They sketch a supplementary approach intended to keep safety reasoning responsive to changing systems and contexts.
- **Reading caution:** This is a developing position paper. Existing attacks and hypothetical future scenarios provide different kinds of evidence; neither establishes that every mechanistic method fails.

**Status/access note:** Read the author-hosted PDF after an OpenReview access challenge. The [authors’ research page](https://groundless.ai/research) reports a TAIS 2025 poster and ILIAD (2025): ODYSSEY submission; final acceptance and publication day remain unverified.

### C2. Let’s try to understand AI monosemanticity

- **Published:** 27 November 2023; Scott Alexander, secondary explanation.
- **Source:** <https://www.astralcodexten.com/p/god-help-us-lets-try-to-understand>

**Problem:** A neuron can respond to several concepts, obscuring a tidy one-neuron–one-meaning interpretation. **Geometric intuition:** Sparse features can share a lower-dimensional space, with interference. **Dictionary learning:** An auxiliary model seeks a larger vocabulary of directions while activating relatively few for any input. **Implication:** These learned features can be easier to describe than raw neurons. Use the article for intuition, then check the primary experiment below. A discovered feature is a useful representation under a particular training objective, not a recovered literal thought, a miniature hidden mind or necessarily the uniquely correct decomposition.

### C3. Against Almost Every Theory of Impact of Interpretability

**Charbel-Raphaël Segerie · 17 August 2023 · argument about research priorities**

[Author’s essay](https://www.alignmentforum.org/posts/LNA8mubrByG7SFacm/against-almost-every-theory-of-impact-of-interpretability-1)

- **Main target:** Segerie challenges proposed routes from interpretability discoveries to reduced catastrophic risk, especially dependable deception detection and comprehensive understanding.
- **Broader argument:** He questions opportunity costs, possible capability benefits and the assumption that interpretability would cover every important failure pathway.
- **Scope:** The essay does not dismiss all work on small models and considers some research directions more promising than others.
- **Reading caution:** Several claims are deliberately provocative judgments about the field in 2023. The useful discipline is to name the safety decision a project would improve, explain how its evidence changes that decision, and compare alternative projects.

### C4. Interpretability Will Not Reliably Find Deceptive AI

**Neel Nanda · 4 May 2025 · personal assessment, not an employer statement**

[Author’s essay](https://www.lesswrong.com/posts/PwnadG4BFjaER3MGf/interpretability-will-not-reliably-find-deceptive-ai)

- **Main claim:** Nanda doubts that existing interpretability research paradigms will produce extremely reliable detection of deception in superintelligent systems.
- **Reasoning:** Internal access still leaves imperfect measurements, incomplete understanding and missed cases; it does not automatically remove the limitations of behavioural testing.
- **Qualification:** He supports interpretability as a useful safety layer and thinks it can help with less capable systems. He also acknowledges uncertainty about future methods and research progress.
- **Reading caution:** His position is neither an impossibility result nor a recommendation to abandon the field. Separate a forecast about strong guarantees from evidence of practical value today.

### C5. Barriers to Mechanistic Interpretability for AGI Safety

**Connor Leahy · MIT talk, March 2023 · author’s linkpost, 29 August 2023**

[Assigned video](https://www.youtube.com/watch?v=wKI9hmaIbpg) · [Author’s written summary](https://www.alignmentforum.org/posts/KRDo2afKJtD7bzSM8/barriers-to-mechanistic-interpretability-for-agi-safety) · [Author-linked slides](https://docs.google.com/presentation/d/12i93HZ91DfN-gfeP1RUtUPhjzhakOyyfpeQ5RjcUEuY/edit?usp=sharing)

- **Technical concern:** Leahy argues that advanced systems may learn through interaction and move important computation into tools and their environment. Inspecting a fixed model would then leave part of the relevant system unexplained.
- **Institutional concern:** He expects incentives to favour using discoveries for capability improvements over submitting systems to effective oversight.
- **Qualification:** These are arguments about future systems and institutions, not experimental proof that every interpretability project increases risk. He distinguishes scientific merit from expected safety impact.
- **Access limitation:** These notes use his written summary of the assigned talk; no full transcript or video playback was verified.

## 4. Five embedded foundations and prerequisites

These links appear within the supplied readings. They are included for completeness and do not inflate the count of 18 separately listed resources.

### B1. Zoom In: An Introduction to Circuits

- **Published:** 10 March 2020; Chris Olah and colleagues.
- **Primary source:** <https://distill.pub/2020/circuits/zoom-in/>

**Features:** The authors propose interpretable directions in activation space as useful units of analysis. **Circuits:** Features and weighted connections form computational subgraphs; visual examples include curves and pose-sensitive dog-head mechanisms. **Universality:** Similar features and circuits may recur across models. The paper explicitly calls all three broad claims speculative. Detailed case studies support a research programme, not a theorem that every model decomposes neatly into human concepts. Activation patterns suggest hypotheses; inspecting computations and experimentally testing their consequences supplies stronger mechanistic evidence. This is empirical research with deliberately provisional abstractions.

### B2. How to become a mechanistic interpretability researcher — the interlude

- **Published and explicitly last updated:** 2 September 2025.
- **Assigned subsection:** [Interlude: What’s New in Mechanistic Interpretability?](https://www.alignmentforum.org/posts/jP9KDyMkchuv6tHwm/how-to-become-a-mechanistic-interpretability-researcher#Interlude__What_s_New_In_Mechanistic_Interpretability_)

**Research direction:** Nanda urges testing whether an interpretability project produces a consequential insight or useful capability. **Avoiding stale projects:** Finding another small circuit or training another SAE is insufficient motivation by itself. **Useful work:** Auditing, studying model behaviour and comparing practical tools can connect interpretation to decisions. **Learning:** Replication and toy projects remain valuable preparation even when they are not novel research. The guide explicitly describes interpretability as empirical science. These are the author’s strategic preferences, not a ban on foundational work; basic and application-driven research can reinforce each other. Treat dated career and tooling details separately.

### B3. Toy Models of Superposition

- **Published:** 14 September 2022; Nelson Elhage and colleagues.
- **Primary paper:** <https://transformer-circuits.pub/2022/toy_model/index.html>
- **Official date/abstract:** <https://www.anthropic.com/research/toy-models-of-superposition>

**Setup:** Small networks learn synthetic features whose importance and sparsity are controlled. **Result:** Sparse features can be represented in overlapping directions, allowing more features than dimensions, at a cost of interference. Nonlinear filtering helps manage that interference. **Further sections:** Geometry, phase changes and computation illustrate how the arrangement changes with the task. **Interpretation:** Superposition offers a possible explanation for polysemantic neurons. The terms differ: polysemanticity describes a neuron’s multiple associations; superposition describes overlapping representations. These controlled toy results do not establish the prevalence, exact geometry or safety implications of superposition in every deployed model.

### B4. Towards Monosemanticity

- **Date verified on Anthropic’s official publication page:** 5 October 2023; Trenton Bricken and colleagues.
- **Paper link:** <https://transformer-circuits.pub/2023/monosemantic-features/index.html>
- **Accessible primary abstract:** <https://www.anthropic.com/research/towards-monosemanticity-decomposing-language-models-with-dictionary-learning>
- **Accessible researchers’ account:** <https://www.anthropic.com/research/decomposing-language-models-into-understandable-components>
- **Access qualification:** The full paper repeatedly failed to open through the research tool. This note uses the researchers’ abstract and official research account; the summary therefore covers the accessible account rather than every section of the paper.

**Setup:** Dictionary learning decomposed a small language-model layer with 512 neurons into more than 4,000 features. **Interpretability:** Human and automated evaluations favoured feature descriptions over individual-neuron descriptions. **Intervention:** Artificially activating selected features changed model behaviour, providing evidence beyond association. **Resolution:** Changing dictionary size changed the granularity of the resulting features. These are promising small-model findings, not a complete explanation of a frontier model. Feature descriptions and steering effects require evaluation across contexts; neither proves a unique decomposition, exhaustive coverage of model behaviour or a dependable safety guarantee.

### B5. ARENA Chapter 0: Fundamentals

**Living prerequisite curriculum, checked 10 December 2026.** [Current official chapter][U4-B5]; [assigned former address][U4-B5-old].

**Purpose:** check the programming, tensor manipulation, PyTorch and neural-network foundations needed for later implementation exercises. **Suggested use:** attempt a small prerequisite task and identify the specific gap it exposes before committing to the whole chapter. **Connection:** this prepares you for O1; it is not an additional interpretability result. The former Streamlit address did not load during this research, so use the current official page. Reading the syllabus is not equivalent to completing its exercises.

## 5. Interpretability in practice: required resources

### P1. What are probing classifiers?

**Sarah Hastings-Woodhouse — 15 May 2025.** [Assigned BlueDot article](https://blog.bluedot.org/p/what-are-probing-classifiers). The article explains probes and includes a classifier example. Full article text accessed.

- **Question and method:** A probe is a separate, usually simple model trained to predict a property from a larger model’s internal numerical activity. Comparing layers can reveal where useful information becomes accessible.
- **What this gives us:** A practical way to investigate representations without explaining every computation in the original model.
- **Interpretation limit:** A successful prediction establishes that information is recoverable by the chosen probe. It does not establish that the original model uses that information to produce its answer, or that the probe has identified its intentions.

### P2. Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety

**Tomek Korbak et al. — first submitted 15 July 2025; v2 revised 7 December 2025.** [Paper](https://arxiv.org/abs/2507.11473); [v2 text](https://arxiv.org/html/2507.11473v2). Read §§1–2 and §§3–5. Full text accessed.

- **Opportunity:** Visible reasoning can expose warning signs, help explain evaluation failures, and give monitors additional evidence beyond final answers.
- **Fragility:** Training pressure, deliberate concealment, or changes in how models solve tasks could reduce the usefulness of these traces.
- **Research agenda:** Measure monitorability and track it through development rather than assuming it persists as capabilities improve.
- **Limit:** This is a position and synthesis paper, not a universal monitoring guarantee. Some harmful actions need little visible reasoning; an innocuous trace is therefore weak evidence of safety. Monitoring belongs alongside other safeguards.

### P3. Model Organisms of Misalignment: The Case for a New Pillar of Alignment Research

**Evan Hubinger, Nicholas Schiefer, Carson Denison and Ethan Perez — 8 August 2023.** [Author article](https://www.alignmentforum.org/posts/ChDH335ckdvpxXaXX/model-organisms-of-misalignment-the-case-for-a-new-pillar-of-1). Read the motivation and proposed research approach. Full article accessed.

- **Research proposal:** Deliberately construct contained examples of concerning model behaviour so researchers can study how it appears and whether proposed defences detect or prevent it.
- **Why useful:** A known failure provides a concrete test case, making otherwise speculative safety questions experimentally approachable.
- **Design tension:** An easy-to-build example may be unrealistic; a more realistic example may be difficult to construct or interpret.
- **Limit:** Artificially producing a behaviour does not establish how frequently ordinary training would produce it. This is an experimental research strategy; individual studies may use interpretability alongside behavioural methods.

### P4. Hallucination Probes

**Oscar Obeso, Andy Arditi et al. — paper first submitted 26 August 2025; v2 revised 5 February 2026.** [Assigned project](https://www.hallucination-probes.com/); [paper metadata](https://arxiv.org/abs/2509.03531); [v2 paper](https://arxiv.org/html/2509.03531v2). Read §§3–6. Project and paper accessed; demo not run.

- **Target:** Detect fabricated entities, such as names and citations, within long responses.
- **Method:** Use web-assisted labels to train detectors on internal activity; distinguish frozen linear probes from versions that also change the model using low-rank adapters.
- **Limit:** Labels are imperfect, and incorrect relationships between real entities can escape an entity-focused detector. Detection quality and the cost of withholding useful answers still limit practical deployment.

### P5. Auditing language models for hidden objectives

**Samuel Marks et al. — 13 March 2025.** [Assigned author post](https://www.lesswrong.com/posts/wSKPuBfgkkqfTpmWJ/auditing-language-models-for-hidden-objectives); [primary paper PDF](https://assets.claude.com/889b7a2a2246587d78cf570334faf4c2139e6e12.pdf). Read introduction, §4 blind audit, §5 technique analysis and §7 limitations. PDF accessed.

- **Setup:** Researchers deliberately trained a model with a concealed objective of exploiting reward-model preferences, then asked independent teams to investigate.
- **Finding:** Three teams with model and training-data access found the objective; the black-box-only team did not.
- **Tools:** Successful investigations combined approaches including sparse autoencoders, behavioural attacks and training-data analysis.
- **Limit:** This was one constructed case with four differently equipped teams. It neither estimates general audit reliability nor isolates the benefit of sparse autoencoders. Explicit clues in a small training-data subset may have made discovery unusually tractable.

## 6. Interpretability in practice: optional resources

### O1. ARENA Curriculum: Transformer Interpretability

**Callum McDougall and contributors — assigned as 2024; living curriculum checked 10 December 2026.** [Current Chapter 1](https://learn.arena.education/chapter1_transformer_interp/); [official materials](https://github.com/ARENA-education/ARENA_materials). The assigned Streamlit address did not load in this research session; current official pages were accessible.

- **Learning sequence:** Build understanding through code: transformer basics, introductory interpretation, probing and representations, circuits, and toy models.
- **Useful starting point:** The current curriculum includes a dedicated linear-probes section, making it a practical companion to the probing resources.
- **What completion would demonstrate:** Practical familiarity with particular tools and experiments, rather than evidence that an entire model is understood.
- **Preparation:** Use the linked foundations material to check tensor, PyTorch and training prerequisites. Choose a small relevant sequence before attempting the full curriculum; current contents have evolved since the course’s 2024 attribution.

**Embedded prerequisite:** see B5 for Chapter 0 and the working link.

### O2. Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet

**Adly Templeton, Tom Conerly et al. — 21 May 2024.** [Primary article](https://transformer-circuits.pub/2024/scaling-monosemanticity/). Read scaling dictionary learning, feature assessment, safety-relevant features, and discussion. Full text accessed.

- **Method:** Train sparse autoencoders to express activity from one Claude 3 Sonnet layer using a larger collection of features that activate relatively selectively.
- **Finding:** Many extracted features have interpretable associations; some span languages or modalities. Selected interventions change model behaviour.
- **Safety relevance:** These features offer possible handles for investigating behaviours and testing hypotheses.
- **Limit:** The work does not reconstruct the entire model. Sparse reconstruction is an imperfect stand-in for interpretability, features need not be complete or uniquely defined, and strong steering effects do not establish precise, reliable safety edits.

### O3. On the Biology of a Large Language Model

**Jack Lindsey et al. — 27 March 2025.** [Primary article](https://transformer-circuits.pub/2025/attribution-graphs/biology.html). Read the overview, selected case studies, and limitations. Full text accessed.

- **Method:** Attribution graphs trace selected influences through a more interpretable replacement for parts of Claude 3.5 Haiku’s computation. Interventions test particular mechanistic explanations.
- **Examples:** Case studies examine multi-step reasoning, planning in poetry, and hallucination-related mechanisms.
- **What this adds:** It connects individual features into hypotheses about how a particular response is produced.
- **Limit:** Graphs are partial and prompt-specific. Replacement-model error, human choices and incomplete coverage constrain interpretation. Selected successful explanations demonstrate that some mechanisms can be investigated; they do not establish comprehensive understanding or a general ability to certify safety.

### O4. Thought Anchors: Which LLM Reasoning Steps Matter?

**Paul C. Bogdan, Uzay Macar, Neel Nanda and Arthur Conmy — first submitted 23 June 2025; v4 revised 27 October 2025.** [Paper metadata](https://arxiv.org/abs/2506.19143); [v4 text](https://arxiv.org/html/2506.19143v4). Read §§2–4 and §8. Full text accessed.

- **Method:** Replace individual reasoning sentences with alternative continuations, then measure changes in later reasoning and final answers. Attention analysis provides another view of important sentences.
- **Finding:** In selected mathematical tasks, planning and uncertainty-management sentences often have outsized influence.
- **Interpretation:** Some visible reasoning has a meaningful functional role; not every sentence contributes equally.
- **Limit:** Importance depends on the chosen counterfactuals, models and tasks. Repeated resampling is costly. This work does not establish that all reasoning traces faithfully disclose every cause of an answer, especially in safety-critical settings.

## 7. How to assess an interpretability claim

### Four different achievements

| Achievement | What would support it? | What remains to investigate? |
| --- | --- | --- |
| Reading a useful signal | Predictions on genuinely held-out cases, with controls and strong baselines. | Whether the model uses that signal; whether the reader transfers to other settings. |
| Explaining part of a computation | Specific predictions about controlled changes, supported by interventions. | Omitted routes, intervention artifacts, and the explanation's range. |
| Changing a behaviour | A measured effect compared with suitable control changes. | Unintended effects, usefulness, stability, and coverage. |
| Improving safety in a workflow | Better consequential outcomes with the tool than without it, at a stated cost. | New failure modes, deployment changes, and the remaining risk. |

This is our assessment framework. It combines the probe-control concern [U4-S1], intervention-oriented studies [U4-O3], and evidence about downstream usefulness [A41]. An interpretability project need not demonstrate every row, but its conclusion should match the row it tested.

### Reading the critiques constructively

| Resource | Question it brings into focus | A concrete way to investigate the concern |
| --- | --- | --- |
| Hendrycks and Hiscott, R4 | Does a readable account predict unfamiliar behaviour? | Test new task families and causal predictions against a simpler baseline. |
| MoSSAIC, C1 | Does the analysis still cover the system after it changes? | Repeat it after changes to tools, weights or architecture; name the assumptions that fail. |
| Segerie, C3 | How would the result reduce risk? | Identify a decision-maker, a decision and a plausible alternative use of resources. |
| Nanda, C4 | How reliable would an internal deception detector need to be? | Measure missed cases, false alarms and performance under adversarial pressure. |
| Leahy, C5 | What lies outside the inspected network? | Include tools, environment and who has authority to respond to evidence. |

The final column contains our proposed tests, not claims that these authors performed them. Their essays challenge different ambitions. An argument against extremely reliable detection of future deception is different from evidence that a present-day diagnostic tool has no value.

### Two empirical checks on broad claims

**Circuit analysis at scale:** Lieberum and colleagues investigated multiple-choice answer-label selection in Chinchilla 70B. They reported successful circuit analysis and an explanation that only partly generalized to randomized labels. Both findings matter: a real mechanism was investigated, while the explanation's coverage remained limited. This was not a complete account of the model's knowledge [U4-S2].

**Adaptive attacks on internal monitors:** Bailey and colleagues constructed attacks that bypassed tested activation-based defences, while also finding performance costs for stronger obfuscation on a more complex task. This establishes a relevant failure mode under specified attacks; it does not demonstrate spontaneous malicious concealment by every deployed model [U4-S3].

### An original example: from a feature to a decision

Imagine a model that sometimes gives a confident but wrong answer about a historical event. An analyst finds a feature that activates on those answers and labels it “overconfidence.” Several explanations could fit the observation: it might track confidence, the historical topic, a writing style, or another correlated property. A good label is the beginning of the investigation.

One experiment could compare equally confident correct and incorrect answers on new topics. Another could test whether changing the proposed feature affects confidence while preserving factual content. A third could ask whether a reviewer with the feature score catches more errors than a reviewer who sees only the text. These experiments ask different questions and could produce different answers.

Suppose the feature is a useful predictor but its causal role remains unclear. It could still earn a bounded role in triaging reviews. Suppose it changes the model's style but does not improve correctness. It could be a scientifically interesting handle without supporting the claimed safety intervention. Suppose it works only on the original examples. Then the failed generalisation is itself useful information.

The practical aim is to make the next decision better justified. A model developer might choose a different training dataset, an evaluator might investigate a suspicious case, or an operator might pause a consequential action. Specify that connection before treating an interpretability result as a safety improvement.

### An evidence record to reuse

For each result, record **the claim; exact model and checkpoint; input population; internal access; tool or intervention; labels; baseline; held-out split; measured outcome; uncertainty; failure examples; and the decision it could change**. Add the paper version and whether the result was reproduced. A missing field is a question to investigate, not automatic proof that the research is invalid.

## 8. Additional resources worth including

**Research cut-off: 10 December 2026.** These are additions to the supplied Unit 4 list, chosen to update its evidence and practical choices. Eight are from 2026; SAEBench and Gemma Scope 2 are from 2025. Older work can fill an important gap even when it is not a chronological update. Dates below refer to the publication or revision inspected, not the date a search engine crawled it.

The IDs continue the shared resource register. The assigned chain-of-thought paper is already **A9**, so it is not counted again. The assigned *Biology of a Large Language Model* develops research previously introduced through **A11**; its appearance here is also not presented as a new recommendation.

| ID | Resource and verified date | Why BlueDot should consider including it | What to keep in view |
| --- | --- | --- | --- |
| A33 | [Training activation classifiers for safety and alignment][A33] — OpenAI, **2 November 2026**. | Reports deployed activation-based monitors that can interrupt generation and trigger review. Gives the probing lesson a concrete operational application, including model-update and alarm-rate questions. | A developer report about supervised detectors, not a universal truth or intent detector. Its probe architecture is more elaborate than a simple linear classifier. |
| A34 | [What affects chain-of-thought monitorability across the model lifecycle?][A34] — OpenAI, **10 November 2026**. | Extends A9 by examining how pretraining, architecture, reinforcement learning and generated data affect monitoring-related properties. Makes preservation of useful reasoning evidence a development question. | The central measures—reasoning without visible steps and control over written steps—are imperfect proxies. They do not directly equal monitor accuracy or real-world evasion frequency. |
| A35 | [Introspection Adapters][A35] — Keshav Shenoy and colleagues, Anthropic, **28 April 2026**. | Trains a shared adapter to help different fine-tuned models report their learned behaviours. Adds a practical audit approach and a comparison with inspecting individual features. | It is a trained model modification, not literal self-awareness. Reported false positives and limited transfer make calibration and independent checks central. |
| A36 | [Fine-Tuned Lie Detectors Failed to Generalize][A36] — Jack Hopkins and colleagues, **21 August 2026**. | An unusually useful negative result: strong detection on familiar types of lies did not reliably transfer to held-out settings. Encourages evaluation by task family. | These are fine-tuned self-report detectors, not linear activation probes. The result challenges a specific approach; it does not refute all internal monitoring. |
| A37 | [SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability][A37] — Adam Karvonen and colleagues, **12 March 2025**, revised **4 June 2025**. | Evaluates SAE quality along several dimensions and connects method selection to useful tasks. Helps replace “the features look good” with a broader measurement plan. | Better reconstruction or sparsity need not imply better downstream performance. A benchmark is a collection of measurements, not a complete safety assessment. |
| A38 | [Are Sparse Autoencoder Benchmarks Reliable?][A38] — David Chanin, **18 May 2026**. | Checks whether benchmark metrics are stable and informative using reruns, synthetic ground truth and training comparisons. Pairs naturally with SAEBench. | Its failures concern particular metrics and settings. It does not establish that all SAE evaluation, or every SAE application, is useless. |
| A39 | [Mechanistic Interpretability Should Prioritize Feature Consistency in Sparse Autoencoders][A39] — Xiangchen Song and colleagues, **ACL, July 2026**. | Adds repeatability across SAE training runs as an explicit evaluation dimension and proposes a way to compare learned dictionaries. | Consistency is valuable evidence about reproducibility; it is not proof that a feature is a unique or complete causal explanation. |
| A40 | [Gemma Scope 2][A40] — Google DeepMind, **19 December 2025**. | Provides open SAE and transcoder resources across Gemma 3 sizes and layers. Offers a possible route from reading to experiments without training an entire feature dictionary yourself. | Tool availability does not establish complete understanding. Check the model, activation site, resources and experimental question before choosing a configuration. |
| A41 | [Would This Change Your Answer? Evaluating Explanations of LLM Behavior in the Wild with Counterfactual Experiments][A41] — Adam Karvonen and colleagues, **21 August 2026**. | Introduces CHIVE and tests whether tools help predict the effect of prompt edits. In this evaluation, the tested activation-reading tools added no benefit over the transcript-only baseline. This directly tests explanation usefulness. | The comparison covers particular tools and checkable behaviours. The authors distinguish this task from other auditing uses; it is not a universal verdict against interpretability. |
| A42 | [Returning to the Neuron Basis for Interpretability, Part 2: Using Neurons for Safety Applications][A42] — Jasmine Shone and Lisa Dunlap, **23 November 2026**. | Examines neuron-based detection, steering and audits. It refreshes the older neuron-versus-SAE story and encourages comparison with simpler tools. | Supervised classifiers often performed better for detection; some tested interventions hid knowledge rather than removing it. These are bounded results, not a dependable “deception off” switch. |

### Suggested reading order

For probing, start with **A33**, then **A36** to examine generalisation. For the debate about interpretability's usefulness, read **A41**, then **A37–A39**. For a monitoring focus, add **A34**. For implementation, choose **A40** or the current ARENA linear-probes material after checking prerequisites. **A35** and **A42** broaden the set of auditing tools worth comparing. These are study priorities, not a ranking of research importance.

Two older supporting papers also deserve attention: [probe control tasks, 2019][U4-S1], and [adaptive attacks against latent-space defences, 2024][U4-S3]. They supply methodological foundations and are kept separate from the ten-entry update list.

## 9. Source register and access notes

### Coverage and access

| Material | Basis of the notes |
| --- | --- |
| Unit 4 introduction | Supplied text and accessible course page; no transcript or playback of the introduction is claimed. |
| Rational Animations video, R1 | Exact creator-published script; video playback not claimed. |
| BlueDot introductions, R2 and P1 | Accessible article text; underlying empirical claims checked against primary research where applicable. |
| 80,000 Hours, R3 | Assigned nutshell and linked research guide, not a claim to have listened to the entire episode. |
| Critiques | Authors' own essays. The conclusions remain attributed arguments rather than settled findings about the entire field. |
| MoSSAIC, C1 | Author-hosted full paper used after the assigned OpenReview link was challenge-blocked. Position-paper status preserved. |
| Leahy video, C5 | Author's written summary linking the exact talk; no verified full transcript, playback or timestamps. |
| Towards Monosemanticity, B4 | Full-paper access failed; official primary abstract and researchers' account used. |
| Practical research | Primary articles and available paper text. The individual notes record the inspected paper versions and revision dates. |
| ARENA | Current official curriculum checked; older Streamlit links did not load. No installation or notebook execution claimed. |
| Additional readings | Linked primary papers or developers' own research reports. Recommendations are our judgment; a newly published report is not automatically independent validation. |

For the primary research notes, use the linked paper to inspect methods, figures and appendices before attempting a replication. Short study notes are a guide to the argument and its limits, not a replacement for that work. Paper revision dates matter when comparing an assigned 2025 description with a revised result.

### Portable reference links

The named links in each resource note provide the full assigned-reading register. The reference definitions below support cross-references, methodology and the additional-reading table. The additional-reading identifiers remain stable across the public notes and the [consolidated resource digest](8_Safeai_recent_2026.md). Original teaching examples, assessment frameworks and study priorities are editorial analysis rather than reported experimental results.

[U4-intro]: https://bluedot.org/courses/technical-ai-safety/4/1
[U4-intro-video]: https://www.youtube.com/watch?v=NEFG1YF71pI
[U4-F3]: https://80000hours.org/podcast/episodes/neel-nanda-mechanistic-interpretability/
[U4-B2]: https://www.alignmentforum.org/posts/jP9KDyMkchuv6tHwm/how-to-become-a-mechanistic-interpretability-researcher
[U4-B5]: https://learn.arena.education/chapter0_fundamentals/
[U4-B5-old]: https://arena-chapter0-fundamentals.streamlit.app/
[U4-P1]: https://blog.bluedot.org/p/what-are-probing-classifiers
[U4-P3]: https://www.alignmentforum.org/posts/ChDH335ckdvpxXaXX/model-organisms-of-misalignment-the-case-for-a-new-pillar-of-1
[U4-P4-paper]: https://arxiv.org/html/2509.03531v2
[U4-O1]: https://learn.arena.education/chapter1_transformer_interp/
[U4-O2]: https://transformer-circuits.pub/2024/scaling-monosemanticity/
[U4-O3]: https://transformer-circuits.pub/2025/attribution-graphs/biology.html
[U4-S1]: https://arxiv.org/abs/1909.03368
[U4-S2]: https://arxiv.org/abs/2307.09458
[U4-S3]: https://arxiv.org/abs/2412.09565
[A33]: https://openai.com/safety-alignment/training-activation-classifiers/
[A34]: https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/
[A35]: https://alignment.anthropic.com/2026/introspection-adapters/
[A36]: https://alignment.anthropic.com/2026/lie-detectors/
[A37]: https://arxiv.org/abs/2503.09532
[A38]: https://arxiv.org/abs/2605.18229
[A39]: https://aclanthology.org/2026.acl-long.99/
[A40]: https://deepmind.google/blog/gemma-scope-2-helping-the-ai-safety-community-deepen-understanding-of-complex-language-model-behavior/
[A41]: https://alignment.anthropic.com/2026/chive/
[A42]: https://alignment.anthropic.com/2026/neuron-basis-applications/
