# Unit 5 — Minimising harm: study notes

**Independent, AI-assisted study notes based on BlueDot Technical AI Safety.** This is not official BlueDot material. Summaries distinguish the original authors' findings from interpretive study notes, and link to the original works.  
**Evidence snapshot:** 10 December 2026  
**Public edition prepared:** 11 December 2026

This edition covers all nine listed readings, the classifier-efficiency article, four embedded pathway pages and supporting primary sources. It contains resource summaries and conceptual explanations. Source-access limitations are retained, including the distinction between a verified transcript and video playback.

## Contents

1. [Quick revision and the main distinctions](#1-quick-revision-and-the-main-distinctions)
2. [Control and filtering resource notes](#2-control-and-filtering-resource-notes)
3. [Threat-pathway resource notes](#3-threat-pathway-resource-notes)
4. [Embedded pathway links and their changed destinations](#4-embedded-pathway-links-and-their-changed-destinations)
5. [Additional resources worth including](#5-additional-resources-worth-including)
6. [Source register and access notes](#6-source-register-and-access-notes)

## 1. Quick revision and the main distinctions

### How Unit 5 connects the course

Units 1–4 examined why AI can be unsafe, how training can improve behaviour, how evaluations detect problems, and what internal evidence can reveal. **Unit 5 asks how to limit the consequences when those measures are insufficient.** The [course introduction][U5-intro] and [introductory video][U5-intro-video] frame this as the remaining technical defences around an already trained model.

A useful organising question is: **Which harmful action can still happen, through which route, and what independently stops or limits its consequences?** This is an interpretive study framework, not a quotation from the course.

### Eight points to remember

1. **Control is a property of a deployment arrangement.** It concerns models, permissions, reviewers, tools and responses to failures. It should be evaluated under a stated threat model [A50].
2. **A trusted monitor is assumed not to deliberately subvert the protocol.** It can still be mistaken, overloaded or vulnerable to misleading inputs. Its competence needs separate evidence [U5-R2].
3. **Content filtering and action authorisation solve different problems.** A system can produce acceptable-looking text while requesting an impermissible action. Inspect the relevant action before it takes effect.
4. **An alert needs an effective response.** Detection must reach someone or something with the authority, information and time to intervene.
5. **A kill chain is a model of a pathway.** Every transition needs an explanation; drawing an arrow does not establish its probability or inevitability.
6. **A bottleneck must cover alternative routes.** Removing one tool permission does not remove influence through human operators or another service.
7. **Several safeguards can share one failure.** Measure their joint behaviour rather than multiplying headline success rates.
8. **Recovery is part of harm reduction.** Isolation, usable backups and rehearsed restoration can matter after prevention fails; physical-process safety remains a separate consideration [A51]; [A52].

Points 3–7 are interpretive synthesis. They describe principles to evaluate, not demonstrated guarantees.

### Vocabulary and practical distinctions

| Term | Working meaning | What needs checking? |
| --- | --- | --- |
| AI control | A protocol for getting useful work while limiting harm from a potentially adversarial model. | What attacker, access, budget and deployment does the claim cover? |
| Trusted monitor | A checker assumed not to deliberately undermine the protocol. | Whether it actually detects the relevant problems. |
| Untrusted monitor | A checker whose deliberate collusion with the acting model must be considered. | Collusion, shared failures and the assumptions behind the evaluation. |
| Trusted editing | A trusted component revises an untrusted model's output before use. | Whether the revision removes the harmful effect while preserving usefulness. |
| Deferral | Handing a task or consequential decision to a different, more trusted process. | Whether the fallback has sufficient ability, information and capacity. |
| Input/output filtering | Classifying requests or responses against a content policy. | Coverage, mistaken refusals, evasion and uninspected channels. |
| Task decomposition | Dividing work into smaller parts with constrained context or authority. | Whether the combined result creates a hazard absent from each part. |
| Least privilege | Granting only the permissions needed for an approved task. | Credentials, indirect authority and permissions that persist after the task. |
| Complete mediation | Checking every relevant consequential action at the enforcement boundary. | Routes that bypass the boundary or reuse stale approval. |
| Blast radius | The extent of harm a failure can cause before it is contained. | Shared dependencies, scale of access and how quickly limits take effect. |
| Resilience | Ability to maintain or restore useful service despite disruption. | Independent operation, restoration tests and safe recovery conditions. |

These explanations combine the control readings [U5-R2], [U5-control-paper], [A50] with operational-security guidance [A52]. The table is a study aid, not a formal specification of a deployment.

### What a result must tell you

Keep **detection**, **blocking**, **deployment-level failure**, **ordinary task success**, **review load**, **compute/latency**, and **recovery** separate. A study may measure only some of them. Ask whether an adversary adapts to the defence and whether the experiment permits access or feedback unavailable in deployment. The recent control papers and evaluator account make these differences explicit [A44]; [A49].

## 2. Control and filtering resource notes

### R1. Using Dangerous AI, But Safely?

**Robert Miles · 15 November 2024.** [Assigned video](https://www.youtube.com/watch?v=0pgEMWy70Qk). [Community-posted rough transcript](https://www.lesswrong.com/posts/TBLztZivgMbpYCPvt/using-dangerous-ai-but-safely); [underlying primary paper](https://arxiv.org/abs/2312.06942).

**Access:** YouTube metadata verified; no playback or creator-published transcript verified. The community linkpost is dated 16 November 2024 and explicitly calls its transcript rough. It also contains an AI-formatted derivative, which should not be treated as an authoritative transcript. Use the raw transcript for argument order and the primary paper for technical claims.

- **Framing:** Control studies how to obtain useful work while allowing that the model might deliberately undermine safeguards.
- **Experimental story:** A coding task compares human auditing, trusted-model monitoring, fallback to a trusted model, and monitoring by an untrusted model.
- **Trade-off:** Review thresholds change both safety and usefulness; reviewers also need to be evaluated.
- **Qualification:** The video presents a bounded research setup, not a general deployment guarantee. Its final argument is that control could help during a transitional period; it does not establish reliable control of arbitrarily capable systems.

### R2. Introduction to AI Control

**Sarah Hastings-Woodhouse · 26 April 2025.** [Assigned BlueDot article](https://blog.bluedot.org/p/ai-control). Full text accessed.

- **Motivation:** Control aims to limit harm even if alignment is uncertain, potentially allowing useful safety work under constraints.
- **Methods:** The article introduces trusted monitoring and editing, untrusted monitoring, approval requirements, and task decomposition.
- **Assumptions:** A trusted monitor is assumed not to collude or deliberately undermine the protocol; this does not make its judgments error-free.
- **Limits:** Adoption, cost, oversight capability and increasingly capable adversaries constrain the approach. Treat “controlled systems cannot harm us” as an aspiration requiring evidence, and claims about the limits of superintelligence control as forecasts rather than definitions or impossibility proofs.

### R3. What is input/output filtering in AI safety?

**Sarah Hastings-Woodhouse · 12 June 2025.** [Assigned BlueDot article](https://blog.bluedot.org/p/input-output-filtering). Full text accessed.

- **Mechanism:** Input classifiers inspect requests; output classifiers inspect generated content before it reaches the user. This adds a deployment-time safeguard to training.
- **Example:** Constitutional Classifiers supply a concrete case; keep their study-specific results attached to the conditions described in R4.
- **Limitations:** Adversarial changes, biased labels, mistaken refusals and disputed content boundaries can all matter.
- **Qualification:** A content label does not itself establish factual truth, and a filter enforces a chosen policy rather than deciding which policy society should adopt. Its coverage depends on which inputs, outputs and actions actually pass through it.

### R4. Constitutional Classifiers: Defending against universal jailbreaks

**Mrinank Sharma and colleagues · announcement 3 February 2025; public-demo update 13 February.** [Assigned article, current location][U5-R4]; [primary paper][U5-R4-paper].

- **Policy and data:** Rules specifying permitted and restricted content generate synthetic examples for input and output classifiers.
- **Automated evaluation:** On 10,000 synthetic jailbreak prompts against Claude 3.5 Sonnet, October 2024, success fell from **86% to 4.4%**.
- **Costs:** Estimated refusals rose **0.38 percentage points** in 5,000 sampled conversations, not statistically significantly; inference compute rose **23.7%**.
- **Human tests:** The earlier prototype resisted universal success across ten questions; the later public demo yielded one universal strategy across eight.
- **Interpretation:** These are distinct systems and tests. The reported rates do not measure everyday misuse or catastrophe probability; “universal” refers to a defined challenge.

### O1. Buck Shlegeris on controlling AI that wants to take over — so we can use it anyway

**Robert Wiblin interviewing Buck Shlegeris · published 4 April 2025; recorded 21 February 2025.** [Assigned episode and official transcript](https://80000hours.org/podcast/episodes/buck-shlegeris-ai-control-scheming/). Official transcript accessed; no playback claimed.

- **Threat distinction:** The conversation separates acute, conspicuous failures from chronic sabotage or degraded work.
- **Practical proposals:** Monitoring, escalation, fallback actions and limits on permissions are discussed as ways to reduce exposure while retaining useful work.
- **Adoption:** Costs, organisational incentives and the response after detecting a problem affect whether a safeguard helps.
- **Qualification:** These are the interviewee's research judgments and forecasts. Claims about easy deployment or future capability limits should not replace evidence from a specified system. Preventing an individual action and establishing that a model is scheming are different objectives.

### B1. Cost-Effective Constitutional Classifiers via Representation Re-use

**Hoagy Cunningham and colleagues · June 2025**, verified by the [official research index](https://alignment.anthropic.com/) under “Model-Internals Classifiers”; no exact publication day displayed on the article. [Embedded article](https://alignment.anthropic.com/2025/cheap-monitors/). Full article accessed.

- **Scope:** This study classifies prompts, before seeing the generated answer.
- **Methods:** Reuse existing activations through linear probes or a separately trained final-layer branch; combine cheap first-stage checks with a stronger second stage.
- **Finding:** These approaches improve the measured cost/performance trade-off on held-out inputs and attacks generated against other systems.
- **Limit:** The study does not test adaptive attacks against these detectors. Reported compute figures include illustrative assumptions because architectural details are withheld. Low model-compute overhead also does not establish negligible latency, operational cost or adversarial risk.

### Supporting foundation: the original AI Control paper

**Ryan Greenblatt and colleagues · first submitted 12 December 2023; v5 revised 23 July 2024.** [Primary paper][U5-control-paper]; [ICML proceedings][U5-control-proceedings].

The original experiment's safety numbers describe estimated success over a simulated deployment, not per-action detection. For example, the **92% trusted-editing result** uses a **20% editing threshold** and a simulated **5,000-problem deployment**, resampled from generated work on **1,500 problems**. Keep safety and usefulness separate, and retain the assumptions of the game when citing its results. This is the empirical foundation behind the video, rather than an additional assigned resource.

## 3. Threat-pathway resource notes

### T1. AI-Enabled Coups: How a Small Group Could Use AI to Seize Power

**Tom Davidson, Lukas Finnveden and Rose Hadshar · 15 April 2025.** [Primary report](https://www.forethought.org/research/ai-enabled-coups-how-a-small-group-could-use-ai-to-seize-power). Assigned reading: **Section 4**, especially the distinction between §§4.1 and 4.2. Full report accessible.

- **Section 4 setup:** The authors connect concentrated access, exclusive loyalty and concealed loyalties to prospective loss of political accountability.
- **Section 4.1:** Autonomous military systems could weaken the human cooperation on which control of force currently depends.
- **Section 4.2:** AI could also strengthen conventional authoritarian backsliding without fully autonomous military deployment.
- **Interpretation:** These are scenarios and arguments about future capabilities, not observations of an AI-enabled coup. Alignment to an individual decision-maker does not settle whether that person's use of the system serves the public. The defensive question is which institutional checks remain effective as capabilities grow.

### T2. Gradual Disempowerment Summary

**Aniket Chakravorty and Dewi Erwan · 17 October 2025.** [Assigned summary](https://blog.bluedot.org/p/gradual-disempowerment-summary). [Underlying primary paper](https://arxiv.org/abs/2501.16946), Kulveit and colleagues, first submitted **28 January 2025**, revised **29 January 2025**. Summary accessed; primary abstract and metadata checked.

- **Starting point:** Human influence currently depends partly on society needing human work, participation and judgment.
- **Automation pressure:** The authors consider economic, cultural and state systems separately, then describe interactions among them.
- **Failure pathway:** Repeated useful delegation could erode people's practical ability to redirect those systems, even without one malicious actor or a sudden takeover.
- **Open questions:** How would we measure declining influence, preserve effective participation and maintain alternatives?
- **Interpretation:** This is a conceptual risk argument. Its scenarios and strong claims about future institutions are hypotheses; the summary does not establish a measured probability or inevitability of permanent disempowerment.

### T3. How AI could enable catastrophic pandemics

**Will Saunter · 16 October 2025; page says it was updated for the November 2025 Opus release.** [Assigned article](https://blog.bluedot.org/p/how-ai-could-enable-catastrophic-pandemics). Article accessed. Its model comparisons describe a 2025 snapshot, not December 2026 capabilities.

- **Motivation:** Beneficial biological research and potential misuse share some tools and knowledge.
- **Two AI roles:** The article distinguishes general-purpose assistance from specialised biological design systems.
- **Necessary barriers:** Information access, practical execution, resources and access to the physical world are different parts of the risk; a knowledge score alone does not establish an end-to-end ability to cause a pandemic.
- **Defensive reading:** Ask what each evaluation measures, which barriers remain, and which protections cover them.
- **Interpretation:** Preserve uncertainty around model uplift and real-world feasibility. Avoid treating a precautionary safeguard classification as proof that a model has demonstrated catastrophic harm.

### T4. How AI could enable critical infrastructure collapse

**Li-Lian Ang · 15 October 2025.** [Assigned article](https://blog.bluedot.org/p/how-ai-could-enable-critical-infrastructure-collapse). Full article accessed; selected historical interpretation checked against a primary source below.

- **Starting point:** Essential services depend on digital systems as well as physical equipment.
- **Expertise and time:** The article argues that AI could reduce some skill and coordination barriers, and shorten defenders' response windows.
- **Defensive AI:** Greater reliance on automated defenders creates additional dependencies that require evaluation.
- **Interpretation:** This connects established service-disruption risks to prospective AI amplification. Controlled cyber-task results do not directly measure the probability of infrastructure catastrophe. Distinguish ordinary enterprise networks, operational technology and physical processes, and ask what enables a local failure to spread or persist.

### Comparing the four pathways

The source notes explain the authors' arguments. The defensive priorities here are our suggested analysis, not a ranking of overall expected risk.

| Pathway | Central question | Useful defensive focus |
| --- | --- | --- |
| Power concentration | Who can exercise consequential power, and who can challenge them? | Independent authorisation, accountability and limits on delegated authority. |
| Gradual disempowerment | Can people still redirect or reverse accumulated delegation? | Retained competence, meaningful choice, alternatives and reversibility. |
| Catastrophic pandemics | What changes an actor's real-world ability to cause severe biological harm? | Layered misuse safeguards, appropriate screening, detection and public-health resilience. |
| Critical infrastructure collapse | Can unsafe digital actions disrupt essential services and defeat recovery? | Permission boundaries, independent safety functions, containment and tested restoration. |

The first three pathways cannot be reduced to content moderation. Their social, organisational and physical dependencies remain important even when models follow their immediate operators' instructions. The comparison does not establish an objective ranking of the pathways by expected risk.

### A historical example that needs precise wording

The FBI's account of Colonial Pipeline describes ransomware affecting billing and IT systems, followed by a precautionary shutdown; the fuel-transport operational systems were not directly compromised. This illustrates service disruption through organisational dependencies. It does not demonstrate AI-caused disruption or direct compromise of physical controls [U5-FBI].

## 4. Embedded pathway links and their changed destinations

These living pages were checked on **10 December 2026**. Several no longer match the labels in the supplied list. The four specific articles in Section 3 remain the assigned pathway readings.

| ID and supplied label | Current destination | How to use it here |
| --- | --- | --- |
| B2 — Power concentration | [Authoritarianism][U5-B2] | Wider framing of concentrated power and accountability; context for T1. |
| B3 — Critical infrastructure collapse | [Loss of Control][U5-B3] | Broader control concerns. It is no longer an infrastructure-specific overview; use T4 for that topic. |
| B4 — Catastrophic pandemics | [Biological Misuse][U5-B4] | Updated framing and defensive reading links; keep T3's historical model snapshot distinct. |
| B5 — Gradual disempowerment | [Loss of Control][U5-B5] | Wider discussion of control and reversibility; T2 is the closer source for gradual disempowerment. |

The revised biological-misuse page already links newer defensive literature. Consequently, the additions below are recommendations for **this supplied reading list**, not a claim that BlueDot's current course omits every relevant new source. Page titles and reading lists are contextual evidence, not primary demonstrations of the risks they discuss.

## 5. Additional resources worth including

**Research cut-off: 10 December 2026.** These ten additions retain the cross-course identifiers **A43–A52**. They update control research, monitoring evaluation and recovery. Publication, revision and system-evaluation dates are kept distinct. The final two entries supply operational context for infrastructure safety; they are not AI-control experiments.

| ID | Resource and date | Why include it? | Evidence boundary |
| --- | --- | --- | --- |
| A43 | [Next-generation Constitutional Classifiers / Constitutional Classifiers++][A43] — Cunningham and colleagues, **9 January 2026**. | Directly updates R4 and B1 with conversation-aware checks, inexpensive initial screening and selective escalation. | Developer-reported robustness and cost results. Escalation and refusal have different costs; unsuccessful attack search does not prove impossibility. |
| A44 | [Evaluating Control Protocols for Untrusted AI Agents][A44] — Kutasov and colleagues, **4 November 2025**. | Compares protocols and tests how results change with attacker capabilities and access. | Environment, attacker affordances and implementation determine the claim. Simulated safety is not a universal deployment probability. |
| A45 | [Adaptive Attacks on Trusted Monitors Subvert AI Control Protocols][A45] — Terekhov and colleagues, **10 October 2025**, v2 **2 March 2026**. | Makes the monitor itself a tested part of the defence. Useful for examining trust boundaries around its inputs. | Failures concern tested model pairs, protocols and benchmarks; they do not establish an impossibility theorem for control. |
| A46 | [SLEIGHT-Bench: Finding Blind Spots in AI Monitors][A46] — Najt and colleagues, **19 May 2026**. | Provides deliberately difficult cases for measuring monitoring coverage and trade-offs at a calibrated false-positive rate. | Synthetic stress cases do not estimate the frequency of independently discovered attacks in deployment. |
| A47 | [Red-Teaming Auto Mode][A47] — Anthropic, **22 October 2026**, evaluating a **September 2026 snapshot**. | Connects blocking monitors with real system integration and distinguishes replay from interactive testing. | Assumes trusted monitors and does not test monitor collusion. Keep historical results attached to their tested system version. |
| A48 | [When can we trust untrusted monitoring?][A48] — Gardner-Challis and colleagues, **24 February 2026**, v2 **21 September**. | Makes a safety argument and its assumptions explicit for one untrusted model checking another. | The authors identify gaps including incomplete red teaming, simplifying statistical assumptions and omitted direct monitor attacks. |
| A49 | [How our Control Red Team is stress-testing frontier monitors][A49] — UK AI Security Institute, **23 July 2026**. | Adds an external evaluator's account of weaknesses and how to interpret attack findings. | Some tests give adversaries feedback unavailable in deployment. Finding a weakness does not directly estimate its real-world probability. |
| A50 | [ControlArena: Intro to Control][A50] and [official framework repository][A50-code] — living documentation, checked **10 December 2026**. | Bridges conceptual protocols and a reproducible, contained practical experiment. | A framework does not validate a threat model. Environments, permissions, trust and budgets still require justification. |
| A51 | [NIST SP 1339: OT Backup Quick Start Guide][A51] — final **17 June 2026**. | Adds the recovery layer: integrate backups with changes and exercise restoration. | Guidance rather than an AI-control evaluation. Possessing a backup does not demonstrate successful or safe recovery. |
| A52 | [NIST SP 800-82 Rev. 3: Guide to Operational Technology Security][A52] — final **28 September 2023**. | Grounds infrastructure discussions in physical safety, reliability and operational requirements. | The official index lists Rev. 4 as a **draft, 21 September 2026** [U5-NIST-index]. Neither version certifies a particular AI integration. |

### Suggested order and existing resources to revisit

Start with **A43** for updated filtering, **A44** for protocol comparison, and **A49** for interpreting real monitoring assessments. Read **A45–A48** when investigating monitor robustness. Use **A50** for implementation after checking prerequisites, and **A51–A52** for recovery and operational assumptions in infrastructure discussions. These priorities are our study suggestions.

Relevant earlier additions remain useful: **A3** on agent security, **A4** on METR's OpenAI-monitoring assessment, **A14** on classifier-training-data poisoning, **A18** on long-horizon models, and **A33–A34** on activation classifiers and reasoning monitorability. They retain their existing IDs and are not counted as new Unit 5 additions.

## 6. Source register and access notes

| Material | Evidence basis and limitation |
| --- | --- |
| Unit introduction | Course text and accessible official course page; no video playback or full transcript claimed. |
| Robert Miles video | Metadata plus a community-posted rough transcript for argument order; technical claims checked against the original control paper. No verified creator transcript or playback. |
| BlueDot and Anthropic control articles | Accessible article text and underlying primary research where needed. Study-specific conditions are retained. |
| Buck Shlegeris interview | Official transcript; no claim of listening to the entire episode. |
| Four threat readings | Accessible articles; Forethought's assigned Section 4 included. Conceptual arguments remain distinct from empirical findings. |
| Embedded pathway links | Destinations checked on 10 December 2026; link drift documented in Section 4. |
| Additional readings | Primary reports, papers and official documentation; versions and dates stated. NIST guidance is not an AI-control experiment. |

The course introduction motivates the subject; it is not evidence that every model deceives evaluations. Control aims should not be converted into a guarantee that a controlled system cannot cause harm. The notes distinguish observations, assumptions, forecasts and interpretation. No new experiment was performed for this edition.

Named links identify the assigned works. Reference definitions below support cross-references and the additional-reading register. The source-check date remains 10 December 2026; the public-edition date does not imply that all living pages were checked again.

### Reference links

[U5-intro]: https://bluedot.org/courses/technical-ai-safety/5/1
[U5-intro-video]: https://www.youtube.com/watch?v=RMB-7p_cOnM
[U5-R2]: https://blog.bluedot.org/p/ai-control
[U5-R4]: https://www.anthropic.com/research/constitutional-classifiers
[U5-R4-paper]: https://arxiv.org/abs/2501.18837
[U5-control-paper]: https://arxiv.org/abs/2312.06942
[U5-control-proceedings]: https://proceedings.mlr.press/v235/greenblatt24a.html
[U5-B2]: https://bluedot.org/courses/agi-strategy/3/3
[U5-B3]: https://bluedot.org/courses/future-of-ai/3/4
[U5-B4]: https://bluedot.org/courses/agi-strategy/3/4
[U5-B5]: https://bluedot.org/courses/agi-strategy/3/2
[U5-FBI]: https://www.fbi.gov/news/speeches-and-testimony/fbi-partnering-with-private-sector-to-counter-the-cyber-threat-032222
[U5-NIST-index]: https://csrc.nist.gov/Projects/operational-technology-security/publications
[A43]: https://www.anthropic.com/research/next-generation-constitutional-classifiers
[A44]: https://arxiv.org/abs/2511.02997
[A45]: https://arxiv.org/abs/2510.09462
[A46]: https://alignment.anthropic.com/2026/sleight-bench/
[A47]: https://alignment.anthropic.com/2026/red-teaming-auto-mode/
[A48]: https://arxiv.org/abs/2602.20628
[A49]: https://www.aisi.gov.uk/blog/how-our-new-control-red-team-is-stress-testing-frontier-monitors
[A50]: https://control-arena.aisi.org.uk/intro-to-control.html
[A50-code]: https://github.com/UKGovernmentBEIS/control-arena
[A51]: https://csrc.nist.gov/pubs/sp/1339/final
[A52]: https://www.nist.gov/publications/guide-operational-technology-ot-security
