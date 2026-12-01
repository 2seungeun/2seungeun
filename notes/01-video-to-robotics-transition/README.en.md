# From Video Models to Robotics

[한국어](./) | **English**

<p class="article-byline">By <a href="https://www.linkedin.com/in/lee-seungeun" rel="author me">Seungeun Lee</a> · Published September 1, 2026 · As of December 1, 2026</p>

This note began with the impression that many video researchers were moving into robotics. Affiliations alone did not explain that impression. I needed to connect the video problems people had worked on with the roles their representations or predictive structures later played in robotics.

The map covers **46 researchers and 88 references**: 86 research papers and two official project articles or announcements. **Thirty researchers** have Bridge Impact scores based on two distinct representative video and robotics papers. Sources and citation counts were checked on **December 1, 2026**.

| Reference use | Entries | Inclusion rule |
|---|---:|---|
| Direct bridge | 43 | Video generation, prediction or temporal representation is used for a robotics problem in the paper or official project |
| Context and lineage | 24 | Interactive simulation, baselines or predictive structures provide context without sufficient evidence of direct physical-robot transfer |
| One-side anchor | 21 | Representative work establishes a researcher's video or robotics contribution |

Researchers and references are different counting units. Several researchers may share one paper, and one researcher may appear on several papers. Each chart assigns one primary category per record to avoid double-counting.

## Research connections were more common than clear field switches

| Type | Researchers | Meaning |
|---|---:|---|
| Switcher | 1 | A clear move in primary topic or organization from video toward robotics or world models |
| Bridger | 34 | Work on both sides or an explicit technical connection |
| Native hybrid | 11 | Video and robotics pursued together from an early stage |
| **Total** | **46** | Each researcher counted once |

In this selected sample, connections across the two areas were more common than narrow career switches. This is a property of a paper- and author-grounded sample, rather than a census of career migration. My own interest moved from video through world models toward robotics, which motivated the map.

![Researcher transition types](assets/researcher_transition_types.png)

## Video structures and their roles in robotics

Generation versus understanding is too broad to describe all the paths. The vertical axis records **the video-side mechanism**; the horizontal axis records **its primary robotics use**.

| Code | Video mechanism | Boundary |
|---|---|---|
| G1 | Visual generation | Generates images or video without robot action as a central input |
| G2 | Action-conditioned prediction | Explicit, latent or language-described control actions condition future states |
| G3 | Visual-state and action generation | One model generates future visual/state modalities and actions jointly or autoregressively |
| U1 | Semantic/action understanding | Encodes events, actions or scene meaning |
| U2 | Motion/tracking understanding | Encodes motion, point tracks, interaction or affordance |
| U3 | Latent prediction | Predicts future or masked latent representations rather than reconstructing pixels |
| VL | Video-language learning | Aligns temporal video information with language or reasons over both |
| Mixed | Multi-capability model family | Counts one family once, while documenting task-specific capabilities |

For G2, a language condition must specify a state-changing control action; a descriptive scene prompt is insufficient. A robot policy accepting language does not by itself establish a VL origin. G3 describes generated outputs; it does not imply that pretrained video weights were transferred.

![Researchers by video origin and robot role](assets/architecture_to_robot_role.png)

At researcher level, G1 connects most often to planning, with five people. At reference level, G2 is the largest group with 19 entries, including nine for world simulation and seven for planning. Representative researcher paths and paper-level applications need not follow the same distribution.

![Direct bridge references by mechanism and robot use](assets/bridge_paper_mechanism_to_robot_role.png)

### From predicted scenes to executable action

[VERA](https://arxiv.org/abs/2605.27817) separates an action-free video planner from an embodiment-specific inverse dynamics model. [RoFacto](https://arxiv.org/abs/2607.22535) constructs action conditions through controllers, kinematics and robot rendering so the model can predict scene responses. Both make the interface between predicted video and an embodiment explicit.

[Track2Act](https://arxiv.org/abs/2405.01527) brings point tracking into robot control through a U2 path. [V-JEPA 2](https://arxiv.org/abs/2506.09985) uses latent prediction for planning. Generating future pixels and predicting future representations are distinct ways of supplying future information.

### Which future information helps generate actions?

[WorldScape Policy 2.0](https://arxiv.org/abs/2607.18840) combines visual-action modeling with visual and event memory. [ModAR](https://arxiv.org/abs/2609.17524) autoregressively predicts modalities such as tracks, features and depth before actions. It is trained from scratch, so its results do not establish a benefit from pretrained video weights.

[What Visual Representations Do World Action Models Need?](https://arxiv.org/abs/2610.13024) compares representations and integration mechanisms under controlled conditions. These works ask whether task-relevant future information reaches the action model, beyond whether generated video looks plausible. [Cosmos 3](https://arxiv.org/abs/2606.02800), a family spanning reasoning, generation and action modeling, is counted once under Mixed, with its capabilities described per task.

### Feeding predicted outcomes back into learning

World models can help decide what to learn, as well as what to do during execution. [RoboCoach](https://arxiv.org/abs/2609.39685) uses imagined subtask failures to select demonstration requests and expert updates. [Repair-and-Reject](https://arxiv.org/abs/2610.04913) repairs action-video consistency before using inferior action samples in policy post-training. [Rectified Generative Replay](https://arxiv.org/abs/2610.18038) rehearses past tasks with generated observation-action rollouts, completion detection and consistency filtering.

These uses are counted under **Policy improvement**. Repair-and-Reject, Representation Recipe and Rectified Generative Replay are different papers sharing the R²-WAM abbreviation; their titles and arXiv IDs disambiguate them. My reading of these examples is that prediction increasingly participates in a learning loop connecting data acquisition, policy refinement and retention.

<details markdown="1">
<summary><strong>Interactive world-model boundary cases</strong></summary>

[Genie](https://arxiv.org/abs/2402.15391) and [GameNGen](https://arxiv.org/abs/2408.14837) qualify as G2, but their papers do not establish physical-robot transfer. Pandora and Promptable Game Models add language-described control to the technical lineage. The humanoid simulation in the [Genie 4 announcement](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/) is likewise distinguished from demonstrated policy transfer to hardware.

![Interactive world-model context](assets/interactive_g2_lineage.png)

</details>

## Representative contributions and citations across both fields

Bridge Impact is calculated for 30 researchers with two distinct representative papers and Important_both=Yes. Of the 46 researchers, 34 have distinct paper pairs; four fall outside the qualitative importance selection and are not scored. Eleven cases use one bridge paper on both sides, and one relies on an official project role; these are also excluded from scoring.

$$
\mathrm{Bridge\ Impact}=\sqrt{(C_{video}+1)(C_{robotics}+1)}\times w_{evidence}
$$

High evidence receives weight 1.0 and Medium receives 0.8. Direct authorship or sufficiently verified official evidence supports High; an indirect or incompletely verified connection supports Medium. The weight is a conservative convention, not a statistically estimated coefficient. Competition ranking gives equal scores the same rank and skips subsequent ranks.

| Rank | Researcher | Representative video paper · citations | Representative robotics paper · citations | Bridge Impact |
|---:|---|---|---|---:|
| 1 | Adrien Bardes | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 1 | Mahmoud Assran | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 1 | Nicolas Ballas | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 1 | Quentin Garrido | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 1 | Yann LeCun | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 6 | Jinwei Gu | [Cosmos](https://arxiv.org/abs/2501.03575) · 1,210 | [Cosmos Policy](https://arxiv.org/abs/2601.16163) · 580 | 838.80 |
| 7 | Chelsea Finn | [Deep Visual Foresight](https://arxiv.org/abs/1610.00696) · 950 | [Visual Foresight](https://arxiv.org/abs/1812.00568) · 562 | 731.72 |
| 7 | Sergey Levine | [Deep Visual Foresight](https://arxiv.org/abs/1610.00696) · 950 | [Visual Foresight](https://arxiv.org/abs/1812.00568) · 562 | 731.72 |
| 9 | Agrim Gupta | [WALT](https://arxiv.org/abs/2312.06662) · 425 | [VIMA](https://openreview.net/forum?id=oU2DzdTI94) · 758 | 568.62 |
| 9 | Fei-Fei Li | [WALT](https://arxiv.org/abs/2312.06662) · 425 | [VIMA](https://openreview.net/forum?id=oU2DzdTI94) · 758 | 568.62 |
| 11 | Yilun Du | [UniPi](https://arxiv.org/abs/2302.00111) · 928 | [RoboDreamer](https://arxiv.org/abs/2404.12377) · 322 | 547.78 |
| 12 | Frederik Ebert | [Visual Foresight](https://arxiv.org/abs/1812.00568) · 562 | [RoboNet](https://arxiv.org/abs/1910.11215) · 463 | 511.11 |
| 12 | Sudeep Dasari | [Visual Foresight](https://arxiv.org/abs/1812.00568) · 562 | [RoboNet](https://arxiv.org/abs/1910.11215) · 463 | 511.11 |
| 14 | Thomas Brox | [FlowNet](https://arxiv.org/abs/1504.06852) · 5,169 | [FlowControl](https://arxiv.org/abs/2007.00291) · 33 | 419.26 |
| 15 | Linxi Fan | [MineDojo](https://arxiv.org/abs/2206.08853) · 209 | [VIMA](https://openreview.net/forum?id=oU2DzdTI94) · 758 | 399.24 |
| 15 | Yuke Zhu | [MineDojo](https://arxiv.org/abs/2206.08853) · 209 | [VIMA](https://openreview.net/forum?id=oU2DzdTI94) · 758 | 399.24 |
| 17 | Ming-Yu Liu | [Video-to-Video Synthesis](https://arxiv.org/abs/1808.06601) · 988 | [PointWorld](https://arxiv.org/abs/2601.03782) · 157 | 395.30 |
| 18 | Deepak Pathak | [Watching Objects Move](https://arxiv.org/abs/1612.06370) · 528 | [WHIRL](https://arxiv.org/abs/2207.09450) · 172 | 302.52 |
| 19 | Russell Mendonca | [Video Affordances (VRB)](https://arxiv.org/abs/2304.08488) · 415 | [Structured World Models (SWIM)](https://arxiv.org/abs/2308.10901) · 197 | 287.00 |
| 20 | Yusuf Aytar | [Motion Prompting](https://arxiv.org/abs/2412.02700) · 233 | [RoboCat](https://arxiv.org/abs/2306.11706) · 349 | 286.18 |
| 21 | Shikhar Bahl | [Video Affordances (VRB)](https://arxiv.org/abs/2304.08488) · 415 | [WHIRL](https://arxiv.org/abs/2207.09450) · 172 | 268.27 |
| 22 | David Fan | [Motion-Guided Masking](https://arxiv.org/abs/2308.12962) · 48 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 267.65 |
| 23 | Abhinav Gupta | [Track2Act](https://arxiv.org/abs/2405.01527) · 289 | [Gen2Act](https://arxiv.org/abs/2409.16283) · 229 | 258.26 |
| 23 | Homanga Bharadhwaj | [Track2Act](https://arxiv.org/abs/2405.01527) · 289 | [Gen2Act](https://arxiv.org/abs/2409.16283) · 229 | 258.26 |
| 25 | Xiaolong Wang | [Cycle-Consistency of Time](https://arxiv.org/abs/1903.07593) · 597 | [Human Grasp Affordance](https://arxiv.org/abs/2204.02320) · 91 | 234.55 |
| 26 | Ivan Laptev | [Space-Time Interest Points](https://www.csc.kth.se/cvap/abstracts/LapLin03-ICCV.html) · 1,281 | [Video-Conditioned Policies](https://arxiv.org/abs/2305.06289) · 38 | 223.60 |
| 27 | Dinesh Jayaraman | [Time-Agnostic Prediction](https://arxiv.org/abs/1808.07784) · 88 | [LIV](https://arxiv.org/abs/2306.00958) · 317 | 168.23 |
| 28 | Jiajun Wu | [Visual Dynamics](https://arxiv.org/abs/1607.02586) · 224 | [Dream2Flow](https://arxiv.org/abs/2512.24766) · 50 | 107.12 |
| 29 | Cordelia Schmid | [Video-Conditioned Policies](https://arxiv.org/abs/2305.06289) · 38 | [ViViDex](https://arxiv.org/abs/2404.15709) · 90 | 59.57 |
| 30 | Oliver Groth | [RELATE](https://arxiv.org/abs/2007.01272) · 62 | [Mastering Stacking](https://arxiv.org/abs/2312.11374) · 17 | 33.67 |

All counts use **OpenAlex cited_by_count retrieved December 1, 2026**. New matches were checked against title, authors and DOI; version counts were not summed. For Visual Dynamics, the count comes from the single record OpenAlex links to its 2018 journal extension. The Space-Time Interest Points record lists Laptev without a given name, so identity was checked against the official KTH source. OpenAlex links Visual Dynamics to its 2018 journal extension; that record is used once. Observed zero counts are distinguished from official articles or announcements for which scholarly citations are not applicable.

### Reading cumulative and age-adjusted citations together

$$
\mathrm{Citations\ per\ year}=\frac{\mathrm{Observed\ citations}}{\max(1,\ 2026-\mathrm{first\ publication\ year}+1)}
$$

This uses first-publication year to give a rough check on older papers' cumulative advantage. It is neither a month-level citation velocity nor a field-normalized measure.

![Cumulative and age-adjusted citations](assets/top_bridge_papers_by_citations.png)

The score does not rank the entire field or overall careers. Selecting people with work in both areas before comparing two representative papers introduces selection effects. Citations also do not separate coauthor contributions. Two authored works establish a research connection; they do not alone prove that weights or architecture transferred between those works.

## Research data and scope

[Download the workbook](video_to_robotics_architecture_pilot.xlsx) · [References](data/references.json) · [Researchers](data/researchers.json) · [Citation records](data/citation_records.json)

The workbook and canonical data connect all 88 references, their classifications, sources and citations with the 46 researchers, 30 scores and chart counts. This is a purposive map of verified public evidence, not an exhaustive survey. Individual authorship or project evidence and the video-to-physical-robot connection are checked together; current affiliation alone does not establish a transition.

<p class="article-copyright">© 2026 Seungeun Lee. All rights reserved.</p>
