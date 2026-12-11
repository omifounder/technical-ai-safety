# Unit 6 — Start contributing: study notes

**Independent, AI-assisted study notes based on BlueDot Technical AI Safety.** This is not official BlueDot material. Summaries distinguish the original authors' findings from interpretive study notes, and link to the original works.  
**Evidence snapshot:** 10 December 2026  
**Public edition prepared:** 11 December 2026

This edition retains all seventeen listed readings, the linked Steven Byrnes comment, three embedded conceptual essays, AISI's broader agenda, the contribution-resource directory and six supplementary resources. It contains resource summaries and general research guidance.

## Contents

1. [Quick revision sheet](#1-quick-revision-sheet)
2. [Using the readings to make decisions](#2-using-the-readings-to-make-decisions)
3. [Notes on all 17 listed readings](#3-notes-on-all-17-listed-readings)
4. [Embedded ideas and contribution routes](#4-embedded-ideas-and-contribution-routes)
5. [Additional resources worth including](#5-additional-resources-worth-including)
6. [Sources, access and status notes](#6-sources-access-and-status-notes)

## 1. Quick revision sheet

**The question of this unit:** What useful contribution is worth making next, and what evidence would show that it is useful?

The course introduction offers research, engineering and founding as possible routes. It encourages action, feedback and attention to neglected problems. A specific contribution still needs a clear question, a plausible user and an honest test. These orientation notes use the course text and the [accessible written introduction][U6-intro]. The [introductory video][U6-video] was not available for direct review.

| Idea to remember | Practical meaning |
| --- | --- |
| Research taste is exercised through decisions. | Choose a test that could change a consequential belief or design choice. |
| A project can have several purposes. | Separate learning, new knowledge, reusable tooling and career evidence. |
| Related work determines the contribution. | Replicate or extend close work; do not assume a question is new. |
| A measurement needs a defensible target. | A favourable score is informative only when its interpretation is justified. |
| A fair baseline matters. | Compare against a competent, appropriately informed alternative. |
| The unit of measurement matters. | Use denominators that match the decision being evaluated. |
| Detection and prevention are different outcomes. | A late alert may explain a failure without stopping it. |
| Extra complexity has costs. | Record resource use, implementation burden and failure modes. |
| A null result can be useful. | A sound negative finding can prevent wasted effort or unnecessary complexity. |
| Existing experience should shape the route. | Fill the gaps that block useful work, rather than treating every course as a prerequisite. |

## 2. Using the readings to make decisions

A reading can help narrow a question, improve a baseline, check demand for a tool, obtain useful feedback or identify a realistic contribution route. Completing the entire career literature is not a prerequisite for starting a bounded experiment.

| Purpose | Evidence of progress | What would not establish it |
| --- | --- | --- |
| Learn a method | Explain and reproduce a small result. | Finishing a reading list alone. |
| Produce research | A valid comparison resolves a stated uncertainty. | A favourable number with weak labels. |
| Build useful infrastructure | Another evaluator can use the artifact for a real task. | A larger framework with no identified user. |
| Demonstrate fit for a role | A clear work sample and relevant feedback. | Assuming any project guarantees employment. |

Start with R02–R04 for project purpose and skill fit, then R07–R08 for research questions. R11, R15 and R17 address the research process. The remaining career material is a reference for decisions, not a compulsory sequence. A53–A58 provide a concrete monitoring/evaluation example of how related work and methods shape a contribution.

## 3. Notes on all 17 listed readings

The course's numbering skips some labels and repeats others. This guide assigns stable **R01–R17** labels in the order supplied: four core readings, five first optional readings and eight further optional readings. Section labels below are study headings following each argument; they are not a claim to reproduce every original heading. Most career pieces are advice or qualitative synthesis, rather than experimental evidence that a career strategy will work.

### R01. Become a person who Actually Does Things

**Neel Nanda.** [Assigned author page](https://www.neelnanda.io/blog/become-a-person-who-actually-does-things); [author's own LessWrong cross-post, 25 July 2020](https://www.lesswrong.com/posts/CuExC9ovHQusfjyCr/become-a-person-who-actually-does-things). The original page displays **12 June without a year**; do not silently treat it as a 2025 or 2026 essay. Full text accessed.

- **Planning versus action:** Recognising a problem and designing a response are incomplete until something is attempted.
- **Habit formation:** The author recommends practising agency through small, everyday opportunities, making noticing and fixing problems more automatic.
- **Perfectionism:** Waiting for an ideal choice can prevent useful learning from action.
- **Interpretation:** This is personal advice about overcoming hesitation, not evidence that every action is preferable to further thought. Apply it to a bounded, reversible next step. For this course, that could be completing one test case and examining what it teaches you, while retaining clear stop conditions.

### R02. Should you do an AI safety research / engineering project?

**Li-Lian Ang · 29 December 2025.** [Assigned BlueDot article](https://blog.bluedot.org/p/should-you-do-an-ai-safety-research). Full text accessed.

- **Prerequisite:** “Can code” means independently completing a simple project, including reading, reviewing and debugging code.
- **Reasons to try:** A project can test interest, develop relevant skills and make evidence of ability visible to others.
- **When it may add less:** Someone with an already strong portfolio may benefit from applying directly rather than indefinitely preparing.
- **Alternatives:** Technical projects are one contribution route; existing specialist experience may point elsewhere.
- **Interpretation:** The recommendation is conditional on skills and goals. A project is a possible learning and signalling investment, not a guarantee of a role or the only legitimate path into safety work.

### R03. The software engineer’s guide to a first contribution in less than one week

**Li-Lian Ang · 5 December 2025.** [Assigned BlueDot guide](https://blog.bluedot.org/p/swe-ai-safety-project-guide). Full text accessed.

- **Scope:** The guide targets experienced software engineers and proposes roughly **20–40 focused hours**.
- **Three routes:** Fix issues in existing tools; replicate and modestly extend one finding; or make research easier to reproduce.
- **Execution:** Narrow the result, obtain early evidence and avoid treating novelty as a prerequisite for a first contribution.
- **Communication:** Allocate substantial time to explaining the question, method, result and limitations, and seek feedback.
- **Interpretation:** The headline is a suggested sprint size, not a prediction that every beginner can finish in a few evenings. Existing code, data and prerequisites materially affect feasibility.

### R04. Talent Needs of Technical AI Safety Teams

**MATS report · 24 May 2024.** Authors credited include **yams, Carson Jones, McKenna Fitzgerald and Ryan Kidd**. [Original report](https://www.lesswrong.com/posts/QzQQvGJYDeaDE4Cfg/talent-needs-of-technical-ai-safety-teams). Full report text accessed; comments are separate from its findings.

- **Study basis:** **31 anonymous interviews in winter/spring 2024**, involving researchers, leaders, funders and other stakeholders.
- **Framework:** “Connectors” develop conceptual links, “Iterators” run effective empirical feedback loops, and “Amplifiers” strengthen communication and management.
- **Findings:** The authors describe different needs by organisation type, with strong demand for experienced experimental execution in their interviewed research settings.
- **Interpretation:** These are overlapping skill profiles and a qualitative synthesis. It is not a representative survey of 31 companies, a count of available jobs, or current 2026 hiring evidence. Governance organisations were insufficiently represented for inclusion in the main analysis.

### R05. Open Philanthropy / Coefficient Giving: TAIS research areas

[Research areas](https://coefficientgiving.org/tais-rfp-research-areas/) · **2025 historical RFP** · [RFP status page](https://coefficientgiving.org/funds/navigating-transformative-ai/request-for-proposals-technical-ai-safety-research/)

This agenda maps 21 technical safety research areas, with priority markings reflecting the funder’s preferences. Its control-evaluation section is especially relevant: define useful tasks, a defensive protocol, a strong adversary, and outcomes measuring both retained usefulness and avoided harm. A monitoring evaluation could supply evidence about one component—monitoring—if its labels, adversaries and evaluation setting support a meaningful safety claim. The agenda prefers substantive oversight problems over settings fully solved by standard security controls. Treat it as a map of research questions and proposal quality, rather than evidence that every listed project is valuable or still unfunded.

**Funding status:** The official RFP states that applications closed on **15 April 2025**; its late / revise-and-resubmit window ended **15 July 2025**. The research-area page warns that some content may be outdated. This is **not a verified open 2026 funding call**. The Open Philanthropy URL and the Coefficient Giving page are the same resource, not two readings.

### R06. UK AISI’s Alignment Team: Research Agenda

[Alignment Forum post](https://www.alignmentforum.org/posts/tbnw7LbNApvxNLAg8/uk-aisi-s-alignment-team-research-agenda) · **7 May 2025**

The team proposes organising research around safety cases: explicit arguments supported by smaller empirical, theoretical and engineering claims. It also investigates scalable oversight, honesty and stronger guarantees about learning dynamics. This framing helps prevent an attractive benchmark from becoming an end in itself. A monitoring study should state a narrow claim such as whether a specified monitor detects specified coordinated behaviours under stated access and false-alarm constraints. It should then identify which larger deployment claim that evidence supports, and which assumptions remain untested. A successful detector benchmark would still leave prevention, adaptation and deployment transfer unresolved.

**Status:** Historical statement of research direction; no open funding or guaranteed collaboration inferred.

### R07. Recommendations for Technical AI Safety Research Directions

[Alignment Science article](https://alignment.anthropic.com/2025/recommended-directions/) · **2025** · Assigned again here; not counted as a new supplementary resource

The article covers capability and alignment evaluation, cognition, control, oversight, robustness and multi-agent governance. Its behavioural-monitoring section raises several concrete questions: failures may correlate with malicious behaviour, actors may subvert monitors, and communication between instances can change the threat. It also asks whether monitors trained on synthetic examples generalise to naturally generated failures. Read the agenda as a collection of testable questions, then narrow to one measurable uncertainty. The authors explicitly say it is neither comprehensive nor a list of projects they necessarily coordinate, work on, or provide research support for.

**Status:** Research suggestions, not an open offer of mentorship, compute or funding. The article also notes that an older linked capabilities-evaluation initiative has passed its deadline.

### R08. Recent Redwood Research project proposals

[Proposal overview](https://blog.redwoodresearch.org/p/recent-redwood-research-project-proposals) · **14 July 2025**

Redwood offers varied, deliberately less-polished proposals across control, alignment, reward hacking and interpretability. Particularly relevant questions include whether control protocols transfer between settings, whether active monitors improve on passive scoring, and how monitor–actor collusion affects oversight. These are starting points for choosing a useful experiment, with widely varying scope and difficulty. A concrete transfer question is: does a detector validated on one attack family still distinguish coordinated misbehaviour in a held-out environment? The overview does not establish that each idea remains unclaimed, or promise supervision to anyone implementing it.

**Access:** Overview read; the many linked Google Docs were not all reviewed. **Status:** Historical idea list, not a funding call or verified current project vacancy.

### R09. I’m an experienced software engineer. How can I contribute?

**Li-Lian Ang · 27 November 2025.** [Assigned BlueDot article](https://blog.bluedot.org/p/im-an-experienced-swe). Full text accessed.

- **Scale research:** Improve the reliability, performance and observability of experiments and evaluation infrastructure.
- **Build tools:** Solve recurring workflow problems for researchers, including evaluation and model-inspection tooling.
- **Contribute to research:** Use engineering skills to reproduce experiments, build environments and investigate concrete questions.
- **Finding a useful task:** Start from an actual research workflow and check whether its users need the proposed improvement.
- **Interpretation:** The article illustrates how existing engineering skill can transfer. Its examples are possibilities, not proof that every team needs the same tooling or that deep ML knowledge is irrelevant to every research-engineering role.

### R10. Alignment careers guide

**Charlie Rogers-Smith, with minor updates by Adam Jones · BlueDot publication 5 April 2024.** [Assigned guide](https://blog.bluedot.org/p/alignment-careers-guide). Full text accessed. Some role descriptions and examples originate earlier; the page is not a live hiring directory.

- **Role map:** Distinguishes theoretical and empirical work, and proposing research from contributing to its execution.
- **Choosing a route:** Assess fit through actual work, feedback and existing strengths, while developing your view of worthwhile problems.
- **Preparation:** Different roles call for different combinations of research judgment, programming and ML knowledge.
- **Breadth:** Technical alignment is one route among other ways to reduce AI-related risks.
- **Interpretation:** Use the categories to generate experiments about personal fit. Historical organisation examples, degree requirements and claims about available roles require fresh verification before they guide a consequential career decision.

### R11. Some advice on independent research

**Marius Hobbhahn · 8 November 2022.** [Author's essay](https://www.alignmentforum.org/posts/kpmaEevZ2KehZo2tp/some-advice-on-independent-research). Full text accessed.

- **Clarify the objective:** Distinguish building skills from generating new knowledge; both can be worthwhile, but they imply different success criteria.
- **Supply missing structure:** Independent work needs deliberate feedback, collaboration, accountability and scope management.
- **Plan early:** Explain the question, theory of change, relation to existing work and concrete steps before seeking useful critique.
- **Reassess:** Change direction when further effort is unlikely to alter the decision or produce a worthwhile result.
- **Interpretation:** These are lessons from the author's experience. They support a bounded project with review points; they do not establish that independent work is best for every learner.

### R12. Career review: AI safety technical research

**Benjamin Hilton · first published June 2023; explicitly last updated August 2024.** [Assigned 80,000 Hours review](https://80000hours.org/career-reviews/ai-safety-technical-research/). Full text accessed; the page describes its evidence base as a medium-depth investigation.

- **Impact case:** Presents technical work as one potential route to reducing major AI risks, while acknowledging uncertainty and possible downsides.
- **Work map:** Explains empirical and theoretical paths and differences between research leadership and contribution.
- **Fit and entry:** Suggests testing quantitative problem-solving, programming and research skills through relevant work and training.
- **Interpretation:** Its career recommendations are the authors' judgments. Salary figures, organisational examples, hiring conditions and historical field-size estimates should not be reused as current facts. Apply the framework to a specific role and independently check its present requirements.

### R13. Levelling Up in AI Safety Research Engineering

**GMM, the published author handle · 2 September 2022.** [Author's guide](https://www.lesswrong.com/posts/uLstPRyYwzfrx3enG/levelling-up-in-ai-safety-research-engineering). Full main text accessed. The author explicitly says they were not yet an AI safety research engineer when writing it.

- **Learning design:** Organises preparation into capabilities, observable goals and optional resources.
- **Progression:** Covers safety context, software and ML foundations, deeper model work, understanding transformers, reproductions and original experiments.
- **Demonstration:** Encourages building and testing alongside reading, so progress is visible in what a learner can do.
- **Interpretation:** Use the levels as a menu for locating gaps, not a mandatory sequence or credential. The time estimates are the author's rough planning assumptions, not validated forecasts. Many linked tools and courses are historical and should be replaced with current official materials where appropriate.

### R14. Being the (Pareto) Best in the World

**John Wentworth · 24 June 2019 · Conceptual career argument.** [Primary article](https://www.lesswrong.com/posts/XvN2QQpKTuEzgkZHY/being-the-pareto-best-in-the-world).

**Study note:** The opening argues that obvious valuable opportunities attract competition. **Elbow room:** combining skills can create an advantage even when you are not the strongest specialist in any one skill. **Problem density:** an unusual combination helps only if useful problems actually need it. **Dimensionality:** many skill combinations create possible niches, including interdisciplinary work. A practical application is to ask whether a particular combination of technical, experimental and organisational skills enables a useful contribution. Being unusual is insufficient: this argument does not establish demand, impact, employment prospects or that someone is literally the world's best.

### R15. How to succeed as an early-stage researcher: the lean-startup approach

**Toby Shevlane, posting as `ts` · 7 September 2021 · Personal research-career advice, chiefly grounded in AI governance.** [Primary article](https://forum.effectivealtruism.org/posts/jfHPBbYFzCrbdEXXd/how-to-succeed-as-an-early-stage-researcher-the-lean-startup).

**Study note:** **Weak project ideas:** test small versions, compare alternatives, use experienced feedback and ask who would care about a strong result. **Unread outputs:** narrow the question, explain the contribution clearly, revise the presentation and make the work accessible. **Examples:** the author's projects improved through surprising feedback and changes of direction. **Conclusion:** connect research to an intellectual community. One application is to show a small, interpretable experiment early. Attention and mentor enthusiasm are imperfect signals of usefulness; they do not by themselves establish safety impact. The author explicitly cautions about generalising beyond AI governance.

### R16. How To Get Into Independent Research On Alignment/Agency

**John Wentworth · 19 November 2021 · Advice for independent agenda-setting.** [Primary post](https://www.lesswrong.com/posts/P3Yt66Wh5g7SbkKuT/how-to-get-into-independent-research-on-alignment-agency).

**Independence:** choose questions and judge progress without an organisation supplying the agenda. **Preparation:** technical breadth can supply useful frames. **Direction:** explain the bottleneck your work addresses and make your plan and abilities legible. This describes a particular independent-research route; it is not a prerequisite for every small contribution. Historical funding claims need fresh verification.

#### Steven Byrnes’s linked comment

In the [specified comment](https://www.lesswrong.com/posts/P3Yt66Wh5g7SbkKuT/how-to-get-into-independent-research-on-alignment-agency?commentId=gmaBDo4HLKYdGKyRF), Byrnes distinguishes beginning as a serious hobby from later seeking full-time funding. Small contributions, blogging and feedback—including an initially rejected funding application—helped him develop. His disagreement concerns the stage at which a mature research direction is necessary, rather than rejecting ambition. The retrieved comment did not expose a precise calendar date.

### R17. How To Become A Mechanistic Interpretability Researcher

**Neel Nanda · Published 2 September 2025 · Field-specific career guidance.** [Primary guide](https://www.alignmentforum.org/posts/jP9KDyMkchuv6tHwm/how-to-become-a-mechanistic-interpretability-researcher).

**Foundations:** learn enough to begin experiments. **Progression:** build practical skills through short projects before expecting mature research judgement. **Research cycle:** generate ideas, explore, test explanations and distil findings. **Standards:** use credible baselines, scepticism, feedback and clear limitations. The general workflow may transfer beyond interpretability, while field-specific prescriptions and suggested timelines require separate judgement.

**Version note:** the header says “Last updated Sept 2 2025”, but the body contains “NEW (Dec 1 25)”. The header is therefore an incomplete revision record. Historical MATS availability is not current advice. Unit 4 already covered the interlude; this note covers the broader career guidance.

## 4. Embedded ideas and contribution routes

### 4.1 Three conceptual links in the introduction

#### E1. How to be more agentic

**Cate Hall · 10 January 2024 · Autobiographical practical advice.** [Primary article](https://usefulfictions.substack.com/p/how-to-be-more-agentic).

**Study note:** **Asking:** make reasonable requests even when rejection is possible. **Feedback:** seek information that helps you improve. **Opportunity:** conversations and collaboration can expose possibilities you did not anticipate. **Learning:** treat unfamiliar skills as learnable and accept being a beginner. **Capacity:** preserve room for useful thought instead of equating longer hours with better work. These are the author's practical heuristics, not controlled evidence that a habit reliably produces success. Applied to research, agency can mean taking an appropriate bounded next step. Useful action still requires judgement about consequences and other people’s interests.

**Version note:** The article includes a later 2026 book promotion. That does not turn the original advice into a new 2026 research finding.

#### E2. How I Formed My Own Views About AI Safety

**Neel Nanda · 27 February 2022 · Retrospective personal account and advice.** [Author's article](https://www.neelnanda.io/blog/47-inside-views); [primary crosspost confirming the year](https://www.lesswrong.com/posts/JZrN4ckaCfd6J37cG/how-i-formed-my-own-views-about-ai-safety).

**Study note:** **The trap:** feeling obliged to settle fundamental questions before doing research can prevent useful exploration. **The journey:** projects, mentorship and conversations helped the author develop clearer models while already contributing. **Different purposes:** understanding can support motivation, impact assessment, research quality and collective reasoning; these are different needs. **Practice:** ask people to explain their models, identify disagreements and notice where you still defer. For a safety project, begin with an explicit, limited argument and revise it as evidence arrives. Incomplete understanding is compatible with useful work; unquestioning confidence is not the lesson.

#### E3. Galaxy brain resistance

**Vitalik Buterin · 7 November 2025 · Argumentative essay about reasoning and incentives.** [Primary essay](https://vitalik.eth.limo/general/2025/11/07/galaxybrain.html).

**Study note:** **Problem:** reasoning that can justify almost any preferred outcome may be rationalisation. **Examples:** inevitability claims, speculative future benefits and accumulating power can insulate decisions from scrutiny. **Proposed defences:** maintain principles with a high threshold for exceptions, and avoid incentives that reward self-serving arguments. The essay ends with strong personal prescriptions against frontier capabilities employment and living in the Bay Area. These are the author's judgements, not established career rules. Applied to research, specify evidence that would weaken a preferred hypothesis before running the experiment, and separate hoped-for impact from demonstrated findings.

### 4.2 AISI’s broader agenda

[Official agenda](https://www.aisi.gov.uk/research-agenda) · **Living page, checked 10 December 2026**

AISI connects technical work to decisions by government, standards bodies and frontier developers. Its agenda spans dangerous capabilities, alignment, safeguards and broader societal risks. For a monitoring study, the useful question is which deployment or oversight decision its measurements would improve. Safeguards research should assess realistic environments, adversarial robustness, costs and user friction, rather than report detection accuracy alone. This encourages a project that estimates where distributed monitoring fails and what evidence a deployer would need before relying on it. The page describes institutional priorities; it does not establish that the proposed safeguards already work.

**Status:** Public institutional agenda, not itself an application or grant offer. The 2025 Alignment Team post refers to the broad agenda being released the preceding day, but the current living page should not be represented as an unchanged 2025 snapshot.

### 4.3 Research, engineering and founding: how to choose

Research and engineering can be complementary: one project may produce both a scientific comparison and reusable evaluation components. The measure of success is whether either output helps someone make a better monitoring decision. Founding becomes a stronger option if repeated conversations and use reveal an unmet need; a research repository alone does not establish that need.

The following is a **dated route directory**, not a ranking of programmes or a list of guaranteed openings. Status was checked on 10 December 2026. Programme availability can change before you act.

| Resource or route | Why it might help | Status or qualification |
| --- | --- | --- |
| [BlueDot Technical AI Safety Project Sprint][P-project] | Structure and feedback for a replication or engineering contribution. | Page displays “Apply by 27 Dec” and “4 Jan–7 Feb”; the extracted schedule does not state the year. Confirm the cohort year before relying on it. |
| [ARENA][P-arena] | Use selected exercises to fill a specific technical gap. | ARENA 10.0 is listed for 1 March–2 April 2027; applications are closed. Its independent curriculum remains relevant. |
| [MATS][P-mats] | Mentored research and a separate route for senior researchers. | Main page says Summer 2027 fellowship applications open 17 December. Assess mentor/project fit and the appropriate programme, rather than assuming an entry-level route. |
| [Pivotal AI Safety Fellowship][P-pivotal] | Structured research with feedback. | The checked page says applications are closed. |
| [LASR Labs][P-lasr] | London-based research programme. | Winter 2027 is listed for 11 January–9 April; applications are closed, with an expression-of-interest route. |
| [Principles of Intelligence / PIBBSS][P-princint] | Interdisciplinary research when another field supplies a useful method. | The course spells this PIBBS; the current site uses PIBBSS. A current open cohort was not established from the main page. |
| [Anthropic Fellows, updated announcement][P-fellows] | Mentored empirical safety research. | The old 2024 link points to an updated announcement describing rolling applications. Confirm the current intake and requirements; do not reuse the original pilot's duration or terms. |
| [Inspect][T-inspect] and [Inspect Scout][T-scout] | Execution, logging and transcript analysis for the chosen question. | Current official documentation checked. Scout's multi-agent facilities and validation workflow should be inventoried before duplicating functionality. |
| [ControlArena][T-control] | A structure for control evaluations and protocols. | Also listed as A50 in the cross-course resource register. Reuse where it supports a defined experiment; framework adoption is not evidence of validity. |
| [Petri][P-petri] | An example of auditing infrastructure and a possible comparison for a future question. | Introductory research article reviewed. Assess whether the framework fits a particular question before adopting it. |
| [Apart research sprints][P-apart] | A bounded collaboration and feedback opportunity. | Live calendar checked. Choose a relevant event when it supports the core study rather than fragments it. |
| [BlueDot Incubator Week][P-incubator], [Seldon][P-seldon], [Fifty Years 5050][P-5050] | Possible future routes if a clear organisational or product need emerges. | Programme pages checked. 5050 says the current cohort is closed and the next starts April 2027. No specific current Seldon/BlueDot place or funding is assumed. |
| [BlueDot events][P-events] | Find peers and improve a concrete methods note through discussion. | Living event calendar; no event attendance or contact arranged. |
| [BlueDot biosecurity][P-bio] | Adjacent learning if you later choose a biological-risk problem. | Optional broader context; not a prerequisite for a general technical safety project. |

## 5. Additional resources worth including

These **six supplementary resources, A53–A58**, retain their cross-course identifiers. All are from 2026 and directly improve this unit's transition from broad career advice to a concrete research contribution. The list is selective; older material is not obsolete merely because of its age.

| ID | Resource and version | Why it should be included | Limit to preserve |
| --- | --- | --- | --- |
| **A53** | [Multi-Agent AI Control: Distributed Attacks Hamper Per-Instance Monitors][A53] — 8 July 2026; v2, 12 October. | Relevant prior art for distributed monitoring studies. Read its methods and joint-monitor comparisons before defining an extension. | Synthetic setting and particular models; exact related-activity grouping can rely on evaluator knowledge. |
| **A54** | [Stateful Online Monitoring Catches Distributed Agent Attacks][A54] — 29 May 2026. | Makes aggregation, retrieval, timing and background traffic concrete comparison questions. | Simulated traffic and specific adversaries; deployment-wide reliability is not established. |
| **A55** | [Detecting Multi-Agent Collusion Through Multi-Agent Interpretability][A55] — 1 April 2026; v7, 1 December. | Shows a complementary internal-signal approach and tests transfer beyond instructed collusion. | Requires activation access; transcript-only monitoring uses a different information surface. |
| **A56** | [A pipeline for transcript analysis using Inspect Scout][A56] — 25 February 2026. | Connects a research question, logs, scanner design and validation. Useful when building a transcript-analysis workflow. | A workflow, not ready-made ground truth for every behaviour. |
| **A57** | [Building strong safety evaluations][A57] — 13 November 2026. | Adds current guidance on construct validity, causal design, preregistration and reporting. | Developer-authored methods guidance; each new study still needs its own evidence. |
| **A58** | [Demystifying evals for AI agents][A58] — 9 January 2026. | Clarifies tasks, trials, graders, traces and environment outcomes. | Engineering guidance is not a detector-performance result. |

**Priority:** A53 and A54 for positioning; A56 and A57 for study design; A58 for outcome and harness discipline; A55 for the limits of transcript access and a possible later connection to Unit 4. Existing A46–A50 remain relevant to robustness and control; they are not counted again.

## 6. Sources, access and status notes

- All seventeen listed readings, the specifically linked Steven Byrnes comment, three embedded conceptual essays, AISI's broader agenda and the resource directory are retained.
- Notes use the linked primary author or publisher pages. Redwood's overview was read; its many linked proposal documents were not all reviewed.
- Introductory-video access failed. Orientation notes use the course text and accessible written course page; no playback, transcript or timestamps are claimed.
- The course's historical field-size statement is not reused as a verified December 2026 headcount. Talent reports and career reviews retain their dates and evidence limits.
- Programme and opportunity descriptions are a **10 December 2026 snapshot**. Check current terms, dates and eligibility before relying on them.
- Study suggestions and generic research examples are interpretive guidance. They do not report a newly completed experiment, guarantee employment or imply an organisation's endorsement.

The source-check date remains 10 December 2026; the public-edition date does not imply that every living page was checked again.

### Reference links

[U6-intro]: https://bluedot.org/courses/technical-ai-safety/6/1
[U6-video]: https://www.youtube.com/watch?v=MCixBdLkmpQ
[A53]: https://arxiv.org/abs/2607.07368
[A54]: https://arxiv.org/abs/2605.31593
[A55]: https://arxiv.org/abs/2604.01151
[A56]: https://www.aisi.gov.uk/blog/a-pipeline-for-transcript-analysis-using-inspect-scout
[A57]: https://www.anthropic.com/research/building-strong-safety-evaluations
[A58]: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
[P-project]: https://bluedot.org/courses/technical-ai-safety-project
[P-arena]: https://www.arena.education/
[P-mats]: https://www.matsprogram.org/
[P-pivotal]: https://www.pivotal-research.org/fellowships/ai-safety-fellowship
[P-lasr]: https://www.arcadiaimpact.org/lasr
[P-princint]: https://princint.ai/
[P-fellows]: https://alignment.anthropic.com/2025/anthropic-fellows-program-2026/
[T-inspect]: https://inspect.aisi.org.uk/
[T-scout]: https://meridianlabs-ai.github.io/inspect_scout/
[T-control]: https://control-arena.aisi.org.uk/intro-to-control.html
[P-petri]: https://www.anthropic.com/research/petri-open-source-auditing
[P-apart]: https://apartresearch.com/sprints
[P-incubator]: https://bluedot.org/programs/incubator-week
[P-seldon]: https://seldonlab.com/
[P-5050]: https://fiftyyears.com/rfs
[P-events]: https://luma.com/bluedotevents?k=c
[P-bio]: https://bluedot.org/courses/biosecurity
