# Awesome Video Understanding

Papers, author implementations and evaluation resources for video question answering, evidence retrieval, memory, active perception, streaming responses and spatiotemporal grounding. Compare answer correctness, original-video support, temporal/entity consistency and complete computation costs.

[Research development](docs/development.md) · [Method comparison](docs/method-comparison.md) · [Benchmarks and protocols](docs/benchmarks.md) · [Timeline](docs/timeline.md) · [Paper analyses](docs/paper-notes.md) · [Versions and resources](docs/resources.md) · [Web edition](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv) · [Author implementations](docs/implementation.md) · [Research questions](docs/research-questions.md)


[![Connect pre-encoding frame filtering and post-encoding evidence refinement](assets/figures/2026.emnlp-main.518-fig-02.png)](assets/figures/2026.emnlp-main.518-fig-02.png)

**Connect pre-encoding frame filtering and post-encoding evidence refinement.** CoFiE first uses NGFF to filter candidate frames, then applies QER during multimodal prefill to retain query-relevant evidence. The complete framework preserves the timeline, visual encoder, language model and cost comparison. Measure decoding, candidate encoding, visual tokens, prefill and answer quality at matched observation prefixes and query times.

Figure 2 · Jing Jiang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.518/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


**Research resources:** [Data and metrics](#data-and-metrics) · [Author code and resources](#code-and-resources) · [Figure credits](docs/figure-credits.md)

## News

- **2026-12-16**: V-Reason links to its arXiv v2 value-cache optimization resource, with the venue labeled from the author comment and revision/proceedings dates kept separate.
- **2026-12-16**: Clarified Holmes retrieval-population timing and SumR, V-LynX interface alignment/task training, 3DPoV visible-keypoint scoring, and F2G training splits/candidate supervision. Compare matched inputs and metric units.
- **2026-12-16**: Added pinned entries for the designated video-SALMONN S branch, Holmes, 3DPoV, AD-MIR and F2G, separating model configuration, training/agent helpers and stage interfaces.
- **2026-12-16**: Clarified video-SALMONN S training/inference frame rates and memory-reading settings, and AD-MIR whole-video indexing, visual anchors and scoring. Match backbone, memory budget and complete call costs.
- **2026-12-16**: Clarified Tempo budget allocation and RVAS data/action-scoring protocols, and added pinned helper-component entries for four papers. Compare local encoding, query calls and scoring populations separately.
- **2026-12-16**: Clarified StreamingEval query timing,historical-cache units and composite scoring,and Isekai empty-target,evidence-age and history-subset protocols. Compare matched input schedules and scoring populations.
- **2026-12-16**: Added pinned A4VL training entries and the TRACE execution/scoring CLI,comparing matched training configurations,clock modes,scoring profiles and sample populations.
- **2026-12-16**: Added pinned Video-ToC training/configuration entries and M3-Agent/ParaVT component entries,separating GRPO defaults,paper settings and per-stage call budgets.
- **2026-12-16**: Aligned the MAGIC-Video citation with the read v1 title, preserving its previous display name as an alias for graph-memory and long-range narrative resources.
- **2026-12-16**: Expanded StreamMeCo answering-backend and three-run protocols; separated VideoMem training/evaluation frames, sample sources and PPU-ZW810E device-hour budgets.
- **2026-12-13**: Method comparisons clarify OmniVideo-R1's reward condition against both unimodal branches and VideoITG's separate caption and frame-localization ablations. The implementation guide connects 56 pinned author-code entries; 33 research questions specify evidence-access, memory and computation controls.

- **2026-12-12**: The English collection provides 133 paper summaries and a complete dated timeline, six grouped research themes, and 133 version-aware scientific analyses with linked protocol and method comparisons. The author-implementation guide includes 56 pinned entries; research questions connect 25 cross-paper comparisons with 33 testable conditions.

## Contents

- [Research Insights](#research-insights)
- [Classics and early representatives](#classics-and-early-representatives)
- [Queries, frame selection and reasoning budgets](#queries-frame-selection-and-reasoning-budgets)
- [Encoding, caching and inference compression](#encoding-caching-and-inference-compression)
- [Spatiotemporal localization, segmentation and multiple views](#spatiotemporal-localization-segmentation-and-multiple-views)
- [Memory organization, compression and long-term retrieval](#memory-organization-compression-and-long-term-retrieval)
- [Streaming perception, responses and historical evaluation](#streaming-perception-responses-and-historical-evaluation)
- [Collaborative agents and parallel evidence gathering](#collaborative-agents-and-parallel-evidence-gathering)
- [Retrieval augmentation, knowledge and the open web](#retrieval-augmentation-knowledge-and-the-open-web)
- [Reinforcement learning, active perception and trajectory learning](#reinforcement-learning-active-perception-and-trajectory-learning)
- [Evidence verification and interpretable reasoning](#evidence-verification-and-interpretable-reasoning)
- [Narrative and domain-specific understanding](#narrative-and-domain-specific-understanding)
- [Benchmark validity and evidence evaluation](#benchmark-validity-and-evidence-evaluation)
- [Background survey](#background-survey)

## Research Insights

### 1. Streaming conditions and memory writing

- **Input arrival and observation prefixes.** [VideoXAgent](https://arxiv.org/abs/2609.12818) analyzes a complete file on demand, [VideoScout](https://arxiv.org/abs/2609.15606) pairs viewing prefixes with teacher answering progress, and [MemInStream](https://arxiv.org/abs/2611.15640) constrains pre-query history. Fix visible prefixes, rereading access, stopping times and evidence intervals when comparing on-demand processing, response timing and retention.


[![Record observed video and anticipated plans separately](assets/figures/2026.findings-emnlp.65-fig-02.png)](assets/figures/2026.findings-emnlp.65-fig-02.png)

**Record observed video and anticipated plans separately.** StreamAgent Figure 2 combines current video and incremental memory with Reactive, Proactive and Speculative plans, then evaluates situational awareness and future utility to select responses or tool actions. Track arrived prefixes, anticipated content, tool observations and execution times separately; report response correctness, actively acquired information and complete call costs together.

Figure 2 · Haolin Yang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.65/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Query access and memory writing.** [Sekai](https://arxiv.org/abs/2611.06685) receives a fixed event query at stream start, [StreamRecall / EviStream](https://arxiv.org/abs/2611.34545) encodes for subsequent questions, and [MERIT](https://arxiv.org/abs/2608.07663) builds question-independent memory before combining nearby evidence. Match query availability, original-frame access and total memory when measuring evidence recall and historical-state correctness. [video-SALMONN S](https://proceedings.mlr.press/v306/sun26s.html) writes history into fast weights and reads multimodal memory at answer time; report fast-weight state, memory tokens and text/timestamp KV together.


[![Audit information access through questions, clips and memory propagation](assets/figures/2026.findings-emnlp.100-fig-02.png)](assets/figures/2026.findings-emnlp.100-fig-02.png)

**Audit information access through questions, clips and memory propagation.** VideoMem Figure 2 retains iterative clip inputs and memory propagation between turns, with the question supplied throughout and final memory used for answering. Match clip segmentation, retrievable content, write counts and memory limits when comparing question-aware and question-independent memory; measure evidence retention and final answers separately.

Figure 2 · Hongbo Jin et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.100/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. Experience and information interfaces

- **Experience programs and continual updates.** [VMSA](https://arxiv.org/abs/2611.27381) distills retrieval programs from successful trajectories, while [EvoMem](https://arxiv.org/abs/2611.25889) accepts textual skills using repair and damage outcomes on independent validation. Freeze models, skills and records in separate controlled conditions. Match source data, tokens, tools and selection costs to locate skill-transfer and context-expansion contributions.


[![Turn trajectory comparisons into retrievable linguistic experience](assets/figures/pmlr-v306-leng26c-fig-02.png)](assets/figures/pmlr-v306-leng26c-fig-02.png)

**Turn trajectory comparisons into retrievable linguistic experience.** LRPO Figure 2 retains the frozen Learner, Optimizer and scenario/general experience paths. The Optimizer compares high- and low-reward trajectories and updates linguistic priors through ADD, MODIFY, DELETE and KEEP. Separate scenario-library construction from semantic retrieval on test videos; match trajectory counts, scorers, experience length, retrieval and all model-call costs when comparing transfer and context gains.

Figure 2 · Jiaxu Leng et al. · [Paper](https://proceedings.mlr.press/v306/leng26c.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Knowledge presentation and original-video support.** [Graph-to-Frame](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.html) compares JSON and visual presentations of the same subgraph; [Ego2Web](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_Ego2Web_A_Web_Agent_Benchmark_Grounded_in_Egocentric_Videos_CVPR_2026_paper.html) compares caption and video inputs. Match factual content and observation budgets, then evaluate web tasks, answers, temporal localization and original-frame support to separate representation and information effects.


[![Separate domain knowledge, visual evidence and corpus units](assets/figures/pmlr-v306-fu26s-fig-02.png)](assets/figures/pmlr-v306-fu26s-fig-02.png)

**Separate domain knowledge, visual evidence and corpus units.** VideoKR Figure 2 retains domain-knowledge construction, skill-oriented example generation, quality control and SFT/RL corpus statistics. Videos, examples, task types and reasoning lengths retain their distinct units. Report knowledge provenance, original-video evidence, human review, split conditions and training budgets together when comparing knowledge-assisted answers and evidence support.

Figure 2 · Lin Fu et al. · [Paper](https://proceedings.mlr.press/v306/fu26s.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. Rewards and evidence checks

- **Evidence rewards and their actual targets.** [VideoTrace-R1](https://proceedings.mlr.press/v306/cao26m.html) checks automatic-index consistency, whereas [EARL](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Select_Less_Reason_More_Prioritizing_Evidence_Purity_for_Video_Reasoning_CVPR_2026_paper.pdf) matches annotated evidence. Fix the answer model and sampling budget, then report format validity, original-video support, sufficiency and necessity. Alternative segments, incorrect indexes and evidence removal test the role of each reward proxy. [F2G](https://proceedings.mlr.press/v306/zheng26l.html) supervises citation IDs with the maximum-ground-truth-IoU candidate; match proposal recall, SEE configuration and complete visual input when evaluating candidate selection, boundary precision and visual-evidence contributions.


[![Trace what four index-verification channels reward](assets/figures/pmlr-v306-cao26m-fig-02.png)](assets/figures/pmlr-v306-cao26m-fig-02.png)

**Trace what four index-verification channels reward.** VideoTrace-R1 Figure 2 retains offline TRT indexing, time/entity/order/chain verification, query understanding, answering and GRPO updates. Rewards target the extracted index; original video, substituted indices and evidence deletion provide separate tests of visual support. Fix indexing, reasoning calls and output budgets; distinguish format validity, index consistency and actual evidence sufficiency.

Figure 2 · Zongsheng Cao et al. · [Paper](https://proceedings.mlr.press/v306/cao26m.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Advantage normalization and credit granularity.** [Video-ToC](https://arxiv.org/abs/2604.20473) reapplies need weights after group standardization, while [ALIVE](https://arxiv.org/abs/2611.21366) aligns advantages with interaction units. Inspect actual gradient weights on identical rollouts, distinguish samples, stages and behavioral units, and retain KL, length, zero-variance groups and label provenance.


[![Separate stage rewards, group-relative advantages and path propagation](assets/figures/2026.findings-emnlp.100-fig-04.png)](assets/figures/2026.findings-emnlp.100-fig-04.png)

**Separate stage rewards, group-relative advantages and path propagation.** VideoMem Figure 4 retains PRPO rollouts, reference/KL, group rewards and advantages, and memory-path selection for the next stage. TCR distributes task feedback over stages; PSP selects a memory using a temperature-controlled advantage distribution. Match stage rollout counts, temperatures, length constraints and supervision sources before analyzing gradient weights and complete exploration costs.

Figure 4 · Hongbo Jin et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.100/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. Visual computation and preparation costs

- **Candidate encoding and layered compression.** [FrameOracle](https://proceedings.mlr.press/v306/li26ci.html) encodes candidates before choosing original frames; [CoFiE](https://aclanthology.org/2026.emnlp-main.518/) filters frames before encoding and tokens afterward; [HERMES](https://aclanthology.org/2026.acl-long.381/) manages layer-wise language-model KV. Jointly account for decoding, candidate encoding, visual tokens, KV, network transfer and answer quality before comparing complete costs.


[![Track KV retention by layer and cross-layer smoothing](assets/figures/2026.acl-long.381-fig-03.png)](assets/figures/2026.acl-long.381-fig-03.png)

**Track KV retention by layer and cross-layer smoothing.** HERMES Figure 3 retains visual prefill, shallow recency bias, middle-layer recency/attention mixing, deep attention and aggregated memory, with query-time reuse of hierarchical KV. Match per-layer capacity, observed prefixes, eviction rules and reindexing costs; report historical retention, answer quality, memory and response latency together.

Figure 3 · Haowei Zhang et al. · [Paper](https://aclanthology.org/2026.acl-long.381/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Preparation costs and query amortization.** [NKR](https://proceedings.mlr.press/v306/guan26c.html) generates data and trains an adapter per video, while [DSCache](https://proceedings.mlr.press/v306/pang26a.html) constructs caches when a question arrives. Measure construction, training, background GPU time, waiting and per-question costs by video length and query count, then compute workload crossover points at matched quality. [AD-MIR](https://proceedings.mlr.press/v306/xu26n.html) indexes the whole video before per-question retrieval and visual-anchor checks; account separately for complete calls and the final 30-token answer constraint.


[![Separate ongoing caching from query-triggered reconstruction costs](assets/figures/pmlr-v306-pang26a-fig-02.png)](assets/figures/pmlr-v306-pang26a-fig-02.png)

**Separate ongoing caching from query-triggered reconstruction costs.** DSCache Figure 2 retains FIFO recent features and cumulative KV on the ongoing path; query arrival triggers instant-KV reconstruction from the recent buffer and sink before merging with history. Fix buffer length, video length, query load and model when comparing ongoing and per-query costs; track background computation, waits, peak memory and end-to-end quality.

Figure 2 · Zhanzhong Pang et al. · [Paper](https://proceedings.mlr.press/v306/pang26a.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. Response timing and proactive evaluation

- **Timing origins for delayed queries.** [ProtoKV](https://proceedings.mlr.press/v306/minh26a.html) adds delay from the original question time; [EOV-Bench](https://arxiv.org/abs/2611.38004) starts after evidence arrival and the observation window, with independent runs for each delay. Fix question cohorts, evidence endpoints, question exposure and rereading access before plotting retention against evidence age and intervening observations.


[![Place exact near-window KV and far-history summaries on the timeline](assets/figures/pmlr-v306-minh26a-fig-02.png)](assets/figures/pmlr-v306-minh26a-fig-02.png)

**Place exact near-window KV and far-history summaries on the timeline.** ProtoKV Figure 2 retains the exact near-window buffer, continuously updated prototype bank, query-time pseudo-token synthesis and standard-attention path. Align original question times, delays in minutes, common valid-query sets and original-frame access; report summary capacity, reconstructed-token limits, evidence age and answer retention together.

Figure 2 · Le Tu Ngoc Minh et al. · [Paper](https://proceedings.mlr.press/v306/minh26a.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Proactive responses and false-alarm budgets.** [SPOT-Bench](https://neurips.cc/virtual/2026/poster/139366) uses one-to-one target-slot matching and penalizes duplicate responses; [PaSBench-Video](https://aclanthology.org/2026.emnlp-main.1881/) emphasizes the first timely, content-correct alert. Evaluate target coverage, speaking precision, first correct timing and wall time on the same output stream under a shared false-alarm budget.


[![Pair risk-window distributions with warning evaluation](assets/figures/2026.emnlp-main.1881-fig-02.png)](assets/figures/2026.emnlp-main.1881-fig-02.png)

**Pair risk-window distributions with warning evaluation.** PaSBench-Video Figure 2 retains collection, quality control/annotation and risk-split statistics. The right-hand panels show r, a, video duration T and per-video risk windows Δ=a−r. Track the first correct timely warning, risk source and false alarms on risk-free videos for the same output stream; match observation windows, strides and warning thresholds when comparing coverage and timing.

Figure 2 · Yusong Zhao et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1881/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. Spatial facts and scoring sources

- **Spatial states, identities and coordinates.** [CAST / CVR](https://proceedings.mlr.press/v306/liu26ci.html) tests state continuation, while [DirectMe / UCS-Bench](https://proceedings.mlr.press/v306/wang26je.html) maintains egocentric relations after movement. Perturb time, similar instances and camera pose separately, retain history, geometry and frame-access conditions, and evaluate states, identities and spatial relations individually. [3DPoV](https://proceedings.mlr.press/v306/simion26a.html) learns geometric representations from video tracks and scores still-visible keypoints in occlusion tests; match viewpoint strata, visible-point denominators and training duration when comparing correspondences and geometric errors.


[![Diagnose state and identity through distinct negative sources](assets/figures/pmlr-v306-liu26ci-fig-02.png)](assets/figures/pmlr-v306-liu26ci-fig-02.png)

**Diagnose state and identity through distinct negative sources.** CAST Figure 2 retains source video, ground-truth history, text query, cross-video gallery and candidate pool. State Negatives use incorrect states from the same video; Identity Negatives use appearance-misaligned clips from other videos. Match true-history length, queries and candidate counts; separate state continuity, identity retention and retrieval ranking, with camera/time perturbations for spatial facts.

Figure 2 · Yanqing Liu et al. · [Paper](https://proceedings.mlr.press/v306/liu26ci.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Text scores and original-frame facts.** [CG-CoE](https://proceedings.mlr.press/v306/leng26a.html) matches event support from predicted and reference text; [MetaphorVU](https://proceedings.mlr.press/v306/li26f.html) evaluates semantics against reference explanations. Pair expression rewrites with factual reversals, measure textual robustness, original-frame support, exact correctness and partial credit separately, and match questions and input budgets.


[![Evaluate metric validity and linguistic robustness separately](assets/figures/pmlr-v306-leng26a-fig-02.png)](assets/figures/pmlr-v306-leng26a-fig-02.png)

**Evaluate metric validity and linguistic robustness separately.** CG-CoE Figure 2 separates human event-level Precision/Recall ranking references from controlled textual variants used to compare score changes. AEA tests agreement with human ranking; CVP tests robustness to expression changes. Preserve event-support relations, anomaly classes, empty-set rules and denominators, and check text-based scores against original-frame facts.

Figure 2 · Jiaxu Leng et al. · [Paper](https://proceedings.mlr.press/v306/leng26a.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Data and metrics

[Tasks, data and metrics](docs/benchmarks.md) · [Method and experimental comparisons](docs/method-comparison.md) · [Evaluation and research questions](docs/research-questions.md) · [Method/protocol JSON](data/research-analysis.json) · [Question JSON](data/research-questions.json) · [Paper JSON](data/papers.json) · [Paper CSV](data/papers.csv)

Read observation prefixes, query times, evaluation denominators and full computation budgets with explicit video, question, event, frame and byte-level memory units.


[![Separate frame delivery, memory updates and response protocols](assets/figures/2026.findings-acl.295-fig-02.png)](assets/figures/2026.findings-acl.295-fig-02.png)

**Separate frame delivery, memory updates and response protocols.** StreamingEval Figure 2 retains Frame Player, Memory Updater and Responder, explicitly linking time, frame buffers, visual memory and query triggers. Track videos, questions, frames and byte-level memory budgets separately; match arrivals, query triggers and original-frame access when reporting accuracy, latency and memory.

Figure 2 · Guowei Tang et al. · [Paper](https://aclanthology.org/2026.findings-acl.295/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Code and resources

[Author implementations](docs/implementation.md) · [Versions and resources](docs/resources.md) · [Per-paper analyses and entry points](docs/paper-notes.md) · [Figure credits](docs/figure-credits.md)

## Papers

Entries retain their recorded first-submission, official-online or publication-month date basis. Conference dates and publication dates remain separate. Classics follow chronological order; other categories use reverse chronology.

### Classics and early representatives

- **[2024-03-18 · first submission][VideoAgent] VideoAgent: A Memory-augmented Multimodal Agent for Video Understanding** [arXiv] [Paper](https://arxiv.org/abs/2403.11481) · [PDF](https://arxiv.org/pdf/2403.11481v2) · [Project](https://videoagent.github.io)
  Stores segment descriptions and cross-frame object states in temporal memory and an object database, respectively, which an LLM queries through tools.

- **[2024-11-20 · first submission][Video-RAG] Video-RAG: Visually-aligned Retrieval-Augmented Long Video Comprehension** [NeurIPS 2025 · Main conference] [Paper](https://arxiv.org/abs/2411.13093) · [PDF](https://arxiv.org/pdf/2411.13093v4) · [Code](https://github.com/Leon1207/Video-RAG-master)
  Extracts OCR, ASR and object descriptions, retrieves with Contriever and FAISS, and supplies retrieved text alongside video frames.

- **[2025-01-10 · first submission][VideoRAG] VideoRAG: Retrieval-Augmented Generation over Video Corpus** [Findings ACL 2025] [Paper](https://arxiv.org/abs/2501.05874) · [PDF](https://arxiv.org/pdf/2501.05874v3) · [Code](https://github.com/starsuzi/VideoRAG)
  Retrieves videos from an external corpus before answering, learning separate frame selectors for retrieval and query-conditioned generation.

- **[2025-03-17 · first submission][VideoMind] VideoMind: A Chain-of-LoRA Agent for Temporal-Grounded Video Reasoning** [arXiv] [Paper](https://arxiv.org/abs/2503.13444) · [PDF](https://arxiv.org/pdf/2503.13444v3) · [Project](https://videomind.github.io)
  Switches planning, localization, verification and answering LoRA modules on a shared backbone, grounding answers in localized segments.

- **[2025-03-27 · first submission][Video-R1] Video-R1: Reinforcing Video Reasoning in MLLMs** [NeurIPS 2025 · Main conference] [Paper](https://arxiv.org/abs/2503.21776) · [PDF](https://arxiv.org/pdf/2503.21776v4) · [Code](https://github.com/tulerfeng/Video-R1)
  Combines image-video SFT and RL with a temporal reward derived from accuracy differences between response groups using ordered and shuffled video.

- **[2025-08-13 · first submission][M3-Agent] Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory** [arXiv] [Paper](https://arxiv.org/abs/2508.09736) · [PDF](https://arxiv.org/pdf/2508.09736v4) · [Code](https://github.com/bytedance-seed/m3-agent) · [Project](https://m3-agent.github.io)
  Builds entity-centered audiovisual episodic and semantic graph memories during streaming, then retrieves iteratively with a trained controller.

### Queries, frame selection and reasoning budgets

- **[2026-11-29 · first submission][Think Before Watching] Think Before Watching: Planning to Select Frames for Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.39331) · [PDF](https://arxiv.org/pdf/2611.39331v1)
  Uses an LLM to plan skipped intervals and stopping positions. A VLM assesses grid-frame relevance before final question answering with selected segments.

- **[2026-09-29 · official online][FrameOracle] FrameOracle: Learning What to See and How Much to See in Videos** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/li26ci.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ci/li26ci.pdf) · [Project](https://people-robots.github.io/frameoracle)
  Uses a lightweight query-frame fusion encoder with Rank/K heads to predict which frames and how many to inspect, encoding the candidate pool before sending selected original frames to the target VLM.

- **[2026-09-29 · official online][TAM / TallVA] Task-Aware Mechanism: Hybrid MoE Vision Tower Towards Holistic Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/yin26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yin26e/yin26e.pdf)
  Routes questions and video duration into eight budget types with SmolLM2, then schedules frame counts/pooling grids under a fixed token limit, combining a soft-MoE visual encoder and resolution-specific projectors.

- **[2026-09-29 · official online][SCOPE] Think in Cloud, Look at Edges: Semantic-Driven Query Decomposition for Efficient Video Reasoning** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/zou26a.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/zou26a/zou26a.pdf)
  Decomposes cloud queries into importance-weighted subquery DAGs, allocates integer frame quotas at the edge, retrieves and deduplicates semantic matches, and uploads selected frames for cloud-VLM answering.

- **[2026-06 · publication month][VideoITG] VideoITG: Multimodal Video Understanding with Instructed Temporal Grounding** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_VideoITG_Multimodal_Video_Understanding_with_Instructed_Temporal_Grounding_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_VideoITG_Multimodal_Video_Understanding_with_Instructed_Temporal_Grounding_CVPR_2026_paper.pdf) · [Project](https://nvlabs.github.io/VideoITG/)
  Uses VideoITG40K for instruction-relevant frame supervision, comparing generative classification, post-instruction anchors and full-attention pooling. Default variant C ranks candidates for downstream VideoLLMs.

- **[2026-01-08 · first submission][VideoAuto-R1] VideoAuto-R1: Video Auto Reasoning via Thinking Once, Answering Twice** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_VideoAuto-R1_Video_Auto_Reasoning_via_Thinking_Once_Answering_Twice_CVPR_2026_paper.pdf) · [Read PDF v2](https://arxiv.org/pdf/2601.05175v2) · [Code](https://github.com/IVUL-KAUST/VideoAuto-R1/tree/f7d91a3c4ba810d61849739074d6cdc2fc3c1331) · [Project](https://ivul-kaust.github.io/projects/videoauto-r1/)
  Jointly trains direct and reasoning-based answers, then uses initial-answer confidence to decide whether to continue reasoning at inference.

### Encoding, caching and inference compression

- **[2026-11-28 · first submission][StreamDLM] StreamDLM: Streaming Video Understanding with Diffusion Large Language Model** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.38688) · [PDF](https://arxiv.org/pdf/2611.38688v2)
  Uses separate pre-response gating, keeps observation/answer KV snapshots fixed within each block, receives observations and commits clean KV between blocks, and packs shared historical prefixes for training.

- **[2026-10 · publication month][CoFiE] CoFiE: Coarse-to-Fine Evidence Selection for Efficient Streaming Video Understanding** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.518/) · [PDF](https://aclanthology.org/2026.emnlp-main.518.pdf)
  Filters frames using grayscale-histogram changes before visual encoding and question-related attention afterward, retaining temporal order, endpoints and spacing constraints.

- **[2026-09-29 · official online][EAKV] EAKV: An Entropy-Driven Adaptive KV Compression Framework for Long Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/hu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26ab/hu26ab.pdf)
  Computes attention entropy per layer/head before RoPE, allocates 30% of capacity uniformly and the remainder through normalized-entropy softmax, stabilizes importance asymmetrically, and merges top-K residuals into anchors.

- **[2026-09-29 · official online][DSCache] Decouple and Cache: KV Cache Construction for Streaming Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/pang26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pang26a/pang26a.pdf) · [Code](https://github.com/pangzhan27/DSCache)
  Buffers recent input features and stores older features in cumulative KV. Queries rebuild temporary KV from recent buffers and sinks before merging with history, reducing historical contamination of recent representations.

- **[2026-09-29 · official online][VidLaDA] VidLaDA: Bidirectional Diffusion Large Language Models for Efficient Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/he26c.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/he26c/he26c.pdf) · [Code](https://github.com/ShareLab-SII/VidLaDA)
  Processes complete offline video with a bidirectional diffusion model. MARS-Cache refreshes context asynchronously by modality and layer depth, using local frame neighborhoods and global anchors during visual updates.

- **[2026-07 · publication month][HERMES] HERMES: KV Cache as Hierarchical Memory for Efficient Streaming Video Understanding** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.381/) · [PDF](https://aclanthology.org/2026.acl-long.381.pdf) · [Project](https://hermes-streaming.github.io/)
  Retains recent information in shallow layers, semantic information in deep layers and mixed information in middle layers, smoothing importance across layers and aggregating evicted tokens with delayed streaming RoPE recomputation.

- **[2026-04-09 · first submission][Tempo] Small Vision-Language Models are Smart Compressors for Long Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2604.08120) · [PDF](https://arxiv.org/pdf/2604.08120v1) · [Code](https://github.com/FeiElysia/Tempo) · [Project](https://FeiElysia.github.io/tempo-page/)
  Compresses clips and questions into learnable memory tokens with a small VLM for a 4B global decoder. One compression pass also produces Yes/No relevance scores for adaptive token allocation and prefix truncation.

- **[2026-02-20 · first submission][MemStream] Going Down Memory Lane: Scaling Tokens for Video Stream Understanding with Dynamic KV-Cache Memory** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148735) · [PDF](https://arxiv.org/pdf/2602.18434v2) · [Project](https://vatsalag99.github.io/memstream/)
  Compares position-matched keys in adjacent frames before RoPE, retains high-change patches for sparse sliding-window attention, and fuses internal and external-encoder retrieval through RRF.

- **[2025-10-19 · first submission][V-Reason] Video Reasoning without Training** [CVPR Findings 2026 · author-reported] [Paper](https://arxiv.org/abs/2510.17045) · [PDF](https://arxiv.org/pdf/2510.17045v2) · [Project](https://deepaksridhar.github.io/vreason.github.io/)
  Keeps model weights fixed and optimizes value-cache increments at final-layer video positions, switching exploration/convergence objectives through EMA entropy. Lite further prunes low-norm visual KV.

### Spatiotemporal localization, segmentation and multiple views

- **[2026-11-19 · first submission][EgoWitness] EgoWitness: Benchmarking Instance-Level Spatial Memory and Reasoning in Egocentric Video Streams** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.25849) · [PDF](https://arxiv.org/pdf/2611.25849v1) · [Project](https://egowitness.github.io/)
  Benchmarks cross-wearer, cross-day instance and room memory. EgoClue trains a 4B controller using Memory/Video/Image/Topology/Timeline tools for retrieval, identity checking and route-duration calculation.

- **[2026-11-04 · first submission][Sekai] Sekai: Incremental Event Memory for Generalized Reasoning Video Segmentation** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.06685) · [PDF](https://arxiv.org/pdf/2611.06685v1) · [Code](https://github.com/zenastangbi/Sekai)
  Stores object identity and ACTIVE/ENDED/UNKNOWN event states in 128-token textual memory, separating historical eligibility and current visibility. A localizer predicts 0/1/multiple boxes and propagates segmentation.

- **[2026-09-29 · official online][RVAS] RVAS: Referring Video Active Exploration and Segmentation** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/hu26q.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26q/hu26q.pdf) · [Code](https://github.com/FudanCVL/RVAS)
  Predicts exploration actions and segmentation from egocentric video before the target appears. LESA uses a lightweight state controller to switch one MLLM between planning and segmentation, with hierarchical history and action-change recalibration.

- **[2026-09-29 · official online][CACR] CACR: Reinforcing Temporal Answer Grounding in Instructional Video via Candidate-Aware Causal Reasoning** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/qi26g.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qi26g/qi26g.pdf)
  Instantiates VBCS with MutualSL to propose Top-5 video/subtitle candidates. GRPO trains reasoning followed by localization or rejection, returning the first valid interval in candidate order.

- **[2026-09-29 · official online][Holi-Spatial] Holi-Spatial: Evolving Video Streams into Holistic 3D Spatial Intelligence** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/gao26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gao26o/gao26o.pdf)
  Recovers geometry from multiview video through SfM, depth models and per-scene 3DGS optimization, then combines category memory, SAM3 proposals, 3D denoising and VLM verification to create 2D/3D labels and spatial QA.

- **[2026-09-29 · official online][3D-RFT] 3D-RFT: Reinforcement Fine-Tuning for Video-based 3D Scene Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/linghu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/linghu26a/linghu26a.pdf) · [Project](https://3d-rft.github.io/)
  Expresses video 3D detection, localization and spatial QA as structured text, initializing with SFT before verifiable GRPO rewards for format, 3D IoU, detection F1 and numerical/multiple-choice correctness.

- **[2026-09-29 · official online][3DPoV] 3DPoV: Improving 3D understanding via Patch Ordering on Videos** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/simion26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/simion26a/simion26a.pdf) · [Code](https://github.com/Ioana-Simion/3DPoV)
  Uses CoTrackerV3 trajectories and visibility to align a framewise student with a first-frame EMA teacher, learning cross-view dense representations through differentiable patch-similarity ranking. The snapshot includes SPair/3D evaluation helpers, but the full Probe3D/Navi adapter (including the Appendix H coordinate fix) is still pending per the pinned README; CoTracker is a separate dependency.

- **[2026-09-29 · official online][STLLM / REA] Spatio-Temporal LLM: Reasoning about Environments and Actions** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/zheng26s.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26s/zheng26s.pdf) · [Project](https://zoezheng126.github.io/STLLM-website/)
  Combines local egocentric video, global 3D point clouds, camera parameters and instructions, comparing direct spatial-token concatenation with query cross-attention compression for environmental and action relations.

- **[2026-09-29 · official online][V-LynX] V-LynX: Token Interface Alignment for Video+X LLMs** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/park26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/park26m/park26m.pdf) · [Code](https://github.com/park-jungin/lynx)
  Reuses video-encoder pathways with visual LoRA for new modalities, matching layerwise attention responses and projected-token means/variances using unpaired single-modality data before LLM-LoRA instruction tuning.

- **[2026-09-29 · official online][F2G] Foresee-to-Ground: From Predictive Temporal Perception to Evidence-Driven Reasoning for Video Temporal Grounding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/zheng26l.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26l/zheng26l.pdf) · [Code](https://github.com/zelion2003/Foresee-to-Ground)
  Pretrains predictive temporal representations before proposing video-wide events, each with an ID, coarse interval and SEE evidence. One structured decoding pass cites an event ID and generates precise time and answer.

- **[2026-06-05 · first submission][VideoSEG-O3] VideoSEG-O3: A Multi-turn Reinforcement Learning Framework for Reasoning Video Object Segmentation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/dai26j.html) · [PDF](https://arxiv.org/pdf/2606.06819v1) · [Code](https://github.com/Dmmm1997/VideoSEG-O3)
  Explores low-resolution temporal frames and high-resolution keyframes over multiple turns. SEG adds replay-mask pixel confidence to policy log probabilities alongside ground-truth segmentation loss.

- **[2026-06 · publication month][CVBench] Beyond Single-View Sufficiency: CVBench for Cross-View Human Understanding** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_Beyond_Single-View_Sufficiency_CVBench_for_Cross-View_Human_Understanding_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_Beyond_Single-View_Sufficiency_CVBench_for_Cross-View_Human_Understanding_CVPR_2026_paper.pdf)
  Uses human screening for single-view insufficiency and cross-view answerability, evaluating identity, contact, occlusion, actions and temporal order with four synchronized views.

- **[2026-03-25 · first submission][GameplayQA] GameplayQA: A Benchmarking Framework for Decision-Dense POV-Synced Multi-Video Understanding of 3D Virtual Agents** [ACL 2026 · Main conference] [Paper](https://aclanthology.org/2026.acl-long.1585/) · [PDF](https://arxiv.org/pdf/2603.24329) · [Code](https://github.com/HATS-ICT/GameplayQA) · [Dataset](https://huggingface.co/datasets/wangyz1999/GameplayQA) · [Project](https://hats-ict.github.io/gameplayqa/)
  Labels states, actions and events of self, other agents and the world in gameplay video from nine games, then asks 2.4K multiple-choice questions at three cognitive levels. Three games provide synchronized multi-POV clips for cross-video questions.

- **[2026-01-12 · first submission][VideoLoom] VideoLoom: A Video Large Language Model for Joint Spatial-Temporal Understanding** [arXiv] [Paper](https://arxiv.org/abs/2601.07290) · [PDF](https://arxiv.org/pdf/2601.07290v1) · [Code](https://github.com/JPShi12/VideoLoom/tree/89401f789823700bdee8107a3aea4090efe0a458)
  Uses LoomData and LoomBench to study joint temporal localization and spatial mask prediction.

- **[2025-10 · publication month][RetailAction] RetailAction: Dataset for Multi-View Spatio-Temporal Localization of Human-Object Interactions in Retail** [ICCV 2025 · Workshop (RetailVision)] [Paper](https://openaccess.thecvf.com/content/ICCV2025W/RetailVision/html/Mazzini_RetailAction_Dataset_for_Multi-View_Spatio-Temporal_Localization_of_Human-Object_Interactions_in_ICCVW_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025W/RetailVision/papers/Mazzini_RetailAction_Dataset_for_Multi-View_Spatio-Temporal_Localization_of_Human-Object_Interactions_in_ICCVW_2025_paper.pdf)
  Annotates take/put/touch interaction points and temporal intervals in synchronized overhead video pairs from 10 real retail stores, predicting both view-specific points and interval endpoints with a shared encoder and DETR head.

### Memory organization, compression and long-term retrieval

- **[2026-11-26 · first submission][StreamWeave] StreamWeave: Curating Multi-Timescale Visual Evidence for Streaming Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.35833) · [PDF](https://arxiv.org/pdf/2611.35833v1)
  Maintains question-independent visual history with coverage intervals, SigLIP2 features and original-frame pointers. At query time it deduplicates close-up views, extends lookback and retrieves observed-prefix frames for a second answer.

- **[2026-11-20 · first submission][VMSA] VMSA: Video Memory Skill Agent for Long Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.27381) · [PDF](https://arxiv.org/pdf/2611.27381v2)
  Maintains hierarchical segment descriptions, entity events and entity episodes, incrementally distilling reusable retrieval skills from successful trajectories.

- **[2026-11-19 · first submission][EvoMem] EvoMem: Self-Evolving Skills for Time-Aware Long Video Memory Agents** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.25889) · [PDF](https://arxiv.org/pdf/2611.25889v1)
  Places multiscale temporal knowledge graphs, fine-grained interval text and visual memory on a common timeline. Query-selected retrieval skills guide semantic search, interval reading and visual checks, with validation-based skill acceptance.

- **[2026-10-05 · first submission][VideoTapestry] VideoTapestry: Query-Adaptive Memory Refinement for Multi-Agent Long-Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2610.06672) · [PDF](https://arxiv.org/pdf/2610.06672v1)
  Uses Overview/Skim/Focus operations to revisit hierarchical video memory and rewrite temporary text, preserving a global scaffold and relevant detailed paths for a separate answerer.

- **[2026-10 · publication month][AEMAgent] AEMAgent: Cognition-Inspired Active Memory Formation for Very-Long Video Understanding** [Findings EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.915/) · [PDF](https://aclanthology.org/2026.findings-emnlp.915.pdf) · [Code](https://github.com/ZxShane/AEMAgent/tree/6d10e47355e93e05f06e46c4055e1289638ad7ee)
  Selects events using visual changes and audio continuity, enriches episodes through self-questioning, and triggers semantic updates through prediction errors and end-of-day consolidation.

- **[2026-10 · publication month][D-HSM] Dynamic Hub-and-Spoke Memory for Streaming Video Understanding** [Findings EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.2216/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2216.pdf) · [Project](https://oshikaka.github.io/DHSM/)
  Converts distant history into entity-centered textual structures, combines recent visual windows, and dynamically prunes retrieval using question-score gaps.

- **[2026-10 · publication month][VideoMem] VideoMem: Enhancing Ultra-Long Video Understanding via Adaptive Memory Management** [Findings EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.100/) · [PDF](https://aclanthology.org/2026.findings-emnlp.100.pdf)
  Initializes chained memory with cold-start SFT, then uses PRPO to select memory states step by step, guided by intermediate answers and length feedback.

- **[2026-10 · publication month][MemoryCard] MemoryCard: Topic-Aware Multi-Modal Clue Compression for Long-Video Question Answering** [EMNLP 2026 · Main conference] [Paper](https://aclanthology.org/2026.emnlp-main.553/) · [PDF](https://aclanthology.org/2026.emnlp-main.553.pdf) · [Code](https://github.com/NEUIR/MemoryCard)
  Renders event segments, semantic gist, representative frames, transcripts and temporal spans as unified memory cards for question-conditioned retrieval.

- **[2026-09-29 · official online][LINGUA] LINGUA: Bridging the Grounding Gap in VideoQA via Typed Memory and Belief-State Reasoning** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/forouzandeh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/forouzandeh26a/forouzandeh26a.pdf)
  Triggers frame selection through VideoMAE changes and YOLO objects, captions with Gemma3-4B, and selects scripts through episodic/semantic/procedural memory in a Belief–Action–Verification loop with Beta reliability updates.

- **[2026-09-29 · official online][NKR] From Content to Knowledge: Lightning Fast Long-Video Understanding with Neural Knowledge Representations** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/guan26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26c/guan26c.pdf)
  Synthesizes multiscale captions, segment QA and whole-video agent QA for each long video, fitting that video's knowledge into attachable LoRA parameters for text-only querying.


[![Account separately for per-video knowledge distillation and query-time cost](assets/figures/pmlr-v306-guan26c-fig-03.png)](assets/figures/pmlr-v306-guan26c-fig-03.png)

**Account separately for per-video knowledge distillation and query-time cost.** NKR Figure 3 retains multi-granularity descriptions, agentic QA synthesis and mixed LoRA training. Video knowledge is fitted into a separate adapter for subsequent queries. Account per video for clipping/sampling, description and QA generation, training and storage; amortize over query load while checking answers and original-video evidence separately.

Figure 3 · Yuchen Guan et al. · [Paper](https://proceedings.mlr.press/v306/guan26c.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09-29 · official online][ProtoKV] ProtoKV: Streaming Video Understanding under Delayed Query with Summary-State Memory** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/minh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/minh26a/minh26a.pdf) · [Project](https://github.com/kaist-ina/ProtoKV)
  Preserves exact recent KV and summarizes distant history with fixed-capacity prototypes, maintaining key/value centers, spatial continuity, mass and PQ-residual histograms, then generates bounded pseudo-KV with log-mass weights.

- **[2026-09-29 · official online][LRPO] Linguistic Relative Policy Optimization for Video Anomaly Reasoning** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/leng26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/leng26c/leng26c.pdf)
  Samples anomaly explanations from a fixed learner and contrasts high/low-reward trajectories to derive textual advantages, modifying general experience through ADD/MODIFY/DELETE/KEEP alongside scene-specific experience.

- **[2026-08-07 · first submission][MERIT] Keep It Simple: Multi-Key Episodic Memory Retrieval for Ultra-Long Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2608.07663) · [PDF](https://arxiv.org/pdf/2608.07663v2) · [Project](https://choi-yeeun.github.io/MERIT)
  Extracts event, dialogue, object and summary keys from 30-second captions and retrieves by maximum key similarity. It filters neighboring captions by the question and defers relation composition until query time.

- **[2026-07 · publication month][StreamMeCo] StreamMeCo: Long-Term Agent Memory Compression for Efficient Streaming Video Understanding** [Findings ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.647/) · [PDF](https://aclanthology.org/2026.findings-acl.647.pdf) · [Code](https://github.com/Celina-love-sweet/StreamMeCo)
  Compresses isolated and connected textual memory nodes separately, then reallocates retrieval slots through temporal decay.

- **[2026-07 · publication month][EGAgent] Agentic Very Long Video Understanding** [ACL 2026 · Main conference] [Paper](https://aclanthology.org/2026.acl-long.2161/) · [PDF](https://aclanthology.org/2026.acl-long.2161.pdf) · [Code](https://github.com/facebookresearch/egagent)
  Supports cross-day queries with timestamped entity-relation graphs. A planning agent reasons through graph, visual and speech-transcription tools.

- **[2026-07 · publication month][EgoMemory] EgoMemory: Memory-Augmented Personalized Retrieval for Long-Context Egocentric Video** [Findings ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.362/) · [PDF](https://aclanthology.org/2026.findings-acl.362.pdf)
  Builds object-attribute memory from personal history and retrieves target segments using reference frames and reflective intent descriptions.

- **[2026-06-05 · first submission][MemDreamer] MemDreamer: Decoupling Perception and Reasoning for Long Video Understanding via Hierarchical Graph Memory and Agentic Retrieval Mechanism** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2606.07512) · [PDF](https://arxiv.org/pdf/2606.07512v2) · [Project](https://aim-uofa.github.io/MemDreamer/)
  Extracts macro-events through 10-minute windows, builds entity/micro-event graphs below and super-event/video-root hierarchies above, and lets the answerer navigate textual graphs through search and traversal.

- **[2026-06 · publication month][FlexMem] Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.pdf) · [Code](https://github.com/city1517/FlexMem)
  Separates contextual KV for encoding from locally salient KV for answering, compressing iteratively before historical retrieval. MemIndex uses selected layers, visual keys and the final question token for indexing.

- **[2026-05-08 · first submission][MAGIC-Video] Bridging Modalities, Spanning Time: Structured Memory for Ultra-Long Agentic Video Reasoning** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/156072) · [PDF](https://arxiv.org/pdf/2605.08271v1) · [Code](https://github.com/lijiazheng0917/MAGIC-video)
  Combines multigranularity captions, entities, triples and visual segments in an offline memory graph with six edge types, then uses cross-modal PPR retrieval and narrative-chain injection for multi-turn answers.

- **[2025-12-02 · first submission][WorldMM] WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning** [CVPR 2026 · Main conference] [Paper](https://arxiv.org/abs/2512.02425) · [PDF](https://arxiv.org/pdf/2512.02425v2) · [Code](https://github.com/wgcyeo/WorldMM) · [Project](https://worldmm.github.io/)
  Maintains multiscale episodic graphs, continually distilled semantic graphs and visual memory in parallel, with iterative selection of modality and temporal granularity.

### Streaming perception, responses and historical evaluation

- **[2026-11-30 · first submission][LiveCue] LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.40933) · [PDF](https://arxiv.org/pdf/2611.40933v1) · [Project](https://mcg-nju.github.io/LiveCue)
  Uses a fixed VLM to choose intent-conditioned interaction protocols and explicitly output silence or responses, tracking reported steps or cumulative counts and skipping the next inference tick after responding.

- **[2026-11-25 · first submission][StreamRecall / EviStream] Recalling the Past to Answer the Present: Context-Aware Multi-Evidence Reasoning for Streaming Video Question Answering** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.34545) · [PDF](https://arxiv.org/pdf/2611.34545v1)
  Builds multi-evidence tasks with natural query triggers and 1–8 historical segments. EviStream combines semantic boundaries, history coverage, facility-location selection and merging, writing 7 visual tokens per frame.

- **[2026-11-22 · first submission][EOV-Bench] EOV-Bench: An Evidence-Oriented Benchmark for Long-Horizon Streaming Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.38004) · [PDF](https://arxiv.org/pdf/2611.38004v1)
  Constructs 4337 open questions around evidence dependencies to evaluate current, historical and joint capabilities. AsyncMemFlow processes completed one-minute blocks in the background, routing queries to recent frames or completed memory maps.

- **[2026-11-16 · first submission][BLIP-Live] BLIP-Live: Balancing Timeliness & Firing Precision in Proactive Streaming Video Agents** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.21553) · [PDF](https://arxiv.org/pdf/2611.21553v1)
  Human-verifies content/timing data and adds response precision through PAUC-F. It searches harnesses for a fixed model and separately trains Response/Silence/Hold objectives to reduce repeated event responses.

- **[2026-11-11 · first submission][MemInStream] MemInStream: Memorizing or Merely Recognizing? Rethinking Streaming Video Memory Evaluation** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.15640) · [PDF](https://arxiv.org/pdf/2611.15640v1) · [Code](https://github.com/HKUST-LongGroup/MemInStream) · [Project](https://hkust-longgroup.github.io/MemInStream) · [Dataset](https://huggingface.co/datasets/zizi32/MemInStream)
  Checks evidence answerability, then removes questions answerable through text alone or post-evidence observations, separating understanding, memory and recent-observation effects.

- **[2026-10 · publication month][StreamAgent] Towards Anticipatory Agents for Streaming Video Understanding** [Findings EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.65/) · [PDF](https://aclanthology.org/2026.findings-emnlp.65.pdf)
  Predicts when and where future evidence will occur, using CPU long-term KV storage and selective GPU recall for streaming waiting or answering.

- **[2026-10 · publication month][PaSBench-Video] PaSBench-Video: A Streaming Video Benchmark for Proactive Safety Warning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1881/) · [PDF](https://aclanthology.org/2026.emnlp-main.1881.pdf) · [Dataset](https://huggingface.co/datasets/beingbetter11643/PaSBench-Video)
  Defines an early-warning window between first actionable risk r and unavoidable-accident time a, distinguishing any alert, first timely alert, correct risk attribution and risk-free false alarms.

- **[2026-09-29 · official online][video-SALMONN-S] video-SALMONN S: Memory-Enhanced Streaming Audio-Visual LLM** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/sun26s.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26s/sun26s.pdf) · [Code](https://github.com/bytedance/SALMONN/tree/video-salmonn-S)
  Updates fast visual weights through current reconstruction and cross-block prediction, then prunes by similarity for fixed multimodal memory. It selects question/modality-specific answer KV while audio bypasses TTTMEM.

- **[2026-09-29 · official online][RPM] Memory as Dynamics: Learning Reliability-Guided Predictive Models for Online Video Perception** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/kim26by.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/kim26by/kim26by.pdf) · [Code](https://github.com/minwookim01/memory-as-dynamics)
  Predicts subsequent latent features from SAM2.1 tracklets using state-space dynamics, gates dense-prompt injection through confidence and aligned feature consistency, and spatially anchors reliable target locations.

- **[2026-09-29 · official online][DirectMe / UCS-Bench] Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/wang26je.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26je/wang26je.pdf) · [Code](https://github.com/cocowy1/UCS-Bench)
  Tests repeated spatial queries as user position/orientation changes. DirectMe incrementally builds a world-coordinate graph from depth/pose, tracking and captions, then renders current egocentric relations and retrieves minimal subgraphs/frames.

- **[2026-09-25 · first submission][TRACE] TRACE: Temporal Audit and Condition-aware Evaluation of Streaming Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2609.30670) · [PDF](https://arxiv.org/pdf/2609.30670v1) · [Code](https://github.com/om-ai-lab/trace-bench)
  Records legal evidence times, actual input and history processing, response triggers and run completion, interpreting streaming scores under their execution conditions.

- **[2026-08-27 · first submission][TRACE-Emotion] Emotion Understanding in Streaming Video with Trajectory-Aware Reliability** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.554/) · [PDF](https://arxiv.org/pdf/2608.26786v2) · [Code](https://github.com/APTX574/Trace/tree/314334f2ced3d4d237fda59d5a125dba251653e9)
  Forms belief trajectories from fast audio prefixes, then uses risk/benefit prediction heads to choose commitment, waiting or slower multimodal reinterpretation.

- **[2026-07 · publication month][StreamingEval] StreamingEval: A Unified Evaluation Framework towards Realistic Streaming Video Understanding** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.295/) · [PDF](https://aclanthology.org/2026.findings-acl.295.pdf) · [Code](https://github.com/wwgTang-111/StreamingEval1)
  Runs asynchronous frame delivery, encoding/memory updates and response processes, comparing FIFO-adapted offline models with native online mechanisms under byte-level history budgets.

- **[2026-06 · publication month][SceneBench / Scene-RAG] Seeing the Scene Matters: Revealing Forgetting in Video Understanding Models with a Scene-Aware Long-Video Benchmark** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.pdf)
  Requires complete scene evidence spanning minutes. Scene-RAG segments with TV-L1, stores InternVideo2 visual features and audio captions, and uses Qwen3-14B clue decomposition to retrieve scenes for MLLM answering.

- **[2026-05-08 · first submission][Response-G1] Response-G1: Explicit Scene Graph Modeling for Proactive Streaming Video Understanding** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.2042/) · [PDF](https://arxiv.org/pdf/2605.07575v2) · [Code](https://github.com/kadmkbl/Response-G1/tree/5af0abe438155d33aba69ca59f25b8b3ea9b81d7)
  Generates question-guided segment scene graphs, retrieves cosine top-K matches from mean-pooled linearized embeddings against a question-conditioned graph, and uses timestamped graph evidence for frame-level silence or answering.

- **[2026-04-27 · first submission][SPOT-Bench] Don't Pause! Every prediction matters in a streaming video** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/139366) · [PDF](https://arxiv.org/pdf/2604.24317v2) · [Code](https://github.com/dibschat/SPOT-Bench) · [Project](https://dibschat.github.io/SPOT-Bench) · [Dataset](https://huggingface.co/datasets/cvml-nus/spot-bench)
  Matches semantically correct, temporally valid responses throughout complete videos, with one match per ground-truth slot. Ctrl-SPOT uses response state, short/long-term KV and idle summaries to reduce repetition.

- **[2026-03-13 · first submission][ThinkStream] Thinking in Streaming Video** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2603.12938) · [PDF](https://arxiv.org/pdf/2603.12938v1) · [Code](https://github.com/johncaged/ThinkStream)
  Generates reasoning incrementally as video chunks arrive, choosing silence or answering while retaining reasoning tokens and progressively evicting old visual KV.

- **[2025-12-01 · first submission][StreamGaze] StreamGaze: Gaze-Guided Temporal Reasoning and Proactive Understanding in Streaming Videos** [NeurIPS 2026] [Paper](https://nips.cc/virtual/2026/poster/139777) · [PDF](https://arxiv.org/pdf/2512.01707v4) · [Code](https://github.com/daeunni/StreamGaze) · [Project](https://streamgaze.github.io/) · [Dataset](https://huggingface.co/datasets/daeunni/StreamGaze)
  Aligns gaze trajectories with egocentric video to construct ten historical, current and proactive-reminder task types, testing gaze contributions to temporal understanding.

### Collaborative agents and parallel evidence gathering

- **[2026-11-29 · first submission][BiFocal] BiFocal: Self-Evolving Local-Global Memory Agents for Long-Video Reasoning** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.39242) · [PDF](https://arxiv.org/pdf/2611.39242v1)
  Readers retain branch-level evidence and versions; a harness constructs a cross-question global timeline from their observations. A shared-backbone orchestrator uses USE/REVIEW/SUBMIT tools with separate role-specific LoRAs.

- **[2026-05-19 · first submission][ParaVT] ParaVT: Taming the Tool Prior Paradox for Parallel Tool Use in Agentic Video Reinforcement Learning** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2605.20342) · [PDF](https://arxiv.org/pdf/2605.20342v3) · [Code](https://github.com/EvolvingLMMs-Lab/ParaVT) · [Project](https://evolvinglmms-lab.github.io/ParaVT/)
  Requests several temporal crops concurrently in one turn, using shared-weight subagents to return short summaries, with format anchoring and randomized preview-frame budgets.

- **[2026-04-06 · first submission][SVAgent] SVAgent: Storyline-guided Long Video Understanding via Cross-Modal Multi-Agent Collaboration** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_SVAgent_Storyline-guided_Long_Video_Understanding_via_Cross-Modal_Multi-Agent_Collaboration_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_SVAgent_Storyline-guided_Long_Video_Understanding_via_Cross-Modal_Multi-Agent_Collaboration_CVPR_2026_paper.pdf)
  Uses storylines to guide hypotheses and dual-path DPP evidence selection. Visual and textual branches answer before a meta-decision agent resolves conflicts.

- **[2026-03-18 · first submission][Symphony] Symphony: A Cognitively-Inspired Multi-Agent System for Long-Video Understanding** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yan_Symphony_A_Cognitively-Inspired_Multi-Agent_System_for_Long-Video_Understanding_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yan_Symphony_A_Cognitively-Inspired_Multi-Agent_System_for_Long-Video_Understanding_CVPR_2026_paper.pdf) · [Code](https://github.com/Haiyang0226/Symphony)
  Assigns planning, localization, subtitles, visual inspection and reflection roles, using VLM relevance scores to organize evidence and recheck reasoning.

- **[2026-03-14 · first submission][A4VL] A Multi-Agent Perception-Action Alliance for Efficient Long Video Reasoning** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_A_Multi-Agent_Perception-Action_Alliance_for_Efficient_Long_Video_Reasoning_CVPR_2026_paper.pdf) · [PDF](https://arxiv.org/pdf/2603.14052v3) · [Code](https://github.com/git-disl/A4VL)
  Selects an agent team using a small unlabeled question set, localizes event blocks from clues, conducts cross-review and progressively prunes low-scoring agents.

- **[2025-11-24 · first submission][VideoChat-M1] VideoChat-M1: Collaborative Policy Planning for Video Understanding via Multi-Agent Reinforcement Learning** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_VideoChat-M1_Collaborative_Policy_Planning_for_Video_Understanding_via_Multi-Agent_Reinforcement_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_VideoChat-M1_Collaborative_Policy_Planning_for_Video_Understanding_via_Multi-Agent_Reinforcement_CVPR_2026_paper.pdf)
  Trains collaborating agents jointly with MARL, allowing multiple strategies to communicate through shared memory and revise tool plans.

- **[2025-06-12 · first submission][VideoExplorer] VideoExplorer: Advancing Long-Horizon Video Understanding via Hierarchical Orchestration** [KDD 2026 · Main conference] [Paper](https://doi.org/10.1145/3770855.3817705) · [PDF](https://playbigdata.ruc.edu.cn/dou/publication/2026_kdd_videoexpolorer.pdf) · [Code](https://github.com/RUC-NLPIR/VideoDeepResearch)
  Collects evidence through verification-based temporal localization and multigranularity visual executors, training high-level decisions with preferences over complete planning trajectories.

### Retrieval augmentation, knowledge and the open web

- **[2026-10 · publication month][VideoSearcher] VideoSearcher: Empowering Video Deep Research with Multi-Tool Agentic Reasoning via Reinforcement Learning** [EMNLP 2026 · Main conference] [Paper](https://aclanthology.org/2026.emnlp-main.1373/) · [PDF](https://aclanthology.org/2026.emnlp-main.1373.pdf) · [Code](https://github.com/Stephen-gzk/VideoSearcher)
  Combines temporal localization, region inspection and image-text web search, using BiSPO to optimize correctness and tool behavior separately.

- **[2026-09-29 · official online][VideoKR] VideoKR: Towards Knowledge- and Reasoning-Intensive Video Understanding** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fu26s.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/fu26s/fu26s.pdf) · [Code](https://github.com/Fu-Fu-Fu-Fu/VideoKR/tree/89972e6895678a2085258ceb92789f79e93b1d1c) · [Dataset](https://huggingface.co/collections/minuzero/videokr) · [Train](https://huggingface.co/datasets/minuzero/VideoKR-Train) · [Eval](https://huggingface.co/datasets/minuzero/VideoKR-Eval)
  Builds 315537 knowledge-and-vision reasoning samples from 145K videos across 82 disciplines, splitting 201156 for SFT and 114381 for RL, with separate knowledge-intensive evaluation.

- **[2026-09-29 · official online][MetaphorVU] MetaphorVU: Towards Metaphorical Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/li26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26f/li26f.pdf) · [Code](https://github.com/icip-cas/MetaphorVU)
  Benchmarks 860 metaphor videos. MetaphorBoost identifies visual keywords and performs multihop retrieval over a text-derived metaphor graph with 54,687 nodes and 200,268 edges to prompt explanations.

- **[2026-09-29 · official online][Holmes-PRVR] Revisiting Uncertainty: On Evidential Learning for Partially Relevant Video Retrieval** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/li26ca.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ca/li26ca.pdf) · [Code](https://github.com/lijun2005/ICML26-Holmes)
  Uses Dirichlet evidence in frame/clip retrieval to distinguish query uncertainty and label concentration, with cross-scale aggregation and label calibration. Dustbin optimal transport accommodates unrelated clips.

- **[2026-09-29 · official online][CAST / CVR] CAST: Modeling Visual State Transitions for Consistent Video Retrieval** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/liu26ci.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ci/liu26ci.pdf)
  Predicts next-segment residual representations from instructions and real history through dual-path adapters on a fixed encoder. CVR diagnoses continuity using same-video wrong-state and cross-video wrong-identity negatives.

- **[2026-06 · publication month][Ego2Web] Ego2Web: A Web Agent Benchmark Grounded in Egocentric Videos** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_Ego2Web_A_Web_Agent_Benchmark_Grounded_in_Egocentric_Videos_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yu_Ego2Web_A_Web_Agent_Benchmark_Grounded_in_Egocentric_Videos_CVPR_2026_paper.pdf) · [Project](https://ego2web.github.io/)
  Connects egocentric temporal and object clues to real web operations, scoring video evidence, web screenshots and action trajectories jointly.

- **[2026-06 · publication month][Graph-to-Frame] Graph-to-Frame RAG: Visual-Space Knowledge Fusion for Training-Free and Auditable Video Reasoning** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.pdf)
  Builds an offline graph of event causality and scene functions, retrieves a compact subgraph, and renders it as one reasoning frame for the video model.

- **[2026-01-11 · first submission][VideoDR] Watching, Reasoning and Searching: A Video Deep Research Benchmark on Open Web for Agentic Video Reasoning** [arXiv] [Paper](https://arxiv.org/abs/2601.06943) · [PDF](https://arxiv.org/pdf/2601.06943v2) · [Code](https://github.com/QuantaAlpha/VideoDR-Benchmark)
  Constructs questions requiring video clues and open-web evidence, comparing structured workflow and autonomous agentic approaches.

### Reinforcement learning, active perception and trajectory learning

- **[2026-11-16 · first submission][ALIVE] ALIVE: Making Streaming Video Models Interactive** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2611.21366) · [PDF](https://arxiv.org/pdf/2611.21366v1) · [Code](https://github.com/lijinzhao30/ALIVE) · [Project](https://lijinzhao30.github.io/ALIVE/)
  Uses contrastive SFT for responses or silence under active/canceled tasks. BACA combines trajectory advantages with annotation-identity-aligned policy, task-response and critical-silence local advantages.

- **[2026-10-26 · first submission][LARVA] Joint Latent Reasoning and Observation for Agentic Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2610.35229) · [PDF](https://arxiv.org/pdf/2610.35229v2)
  Uses separate reasoning and observation LoRAs on a shared backbone, passing evidence through continuous latent tokens and updating the observer through action and answer losses.

- **[2026-10-11 · first submission][VideoEvoHarness] VideoEvoHarness: Self Evolving Agent Harness from Unlabeled Videos for Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2610.15389) · [PDF](https://arxiv.org/pdf/2610.15389v1) · [Code](https://github.com/Wei-Xin-Xu/VideoEvoHarness/tree/063f54b8ae27849a56e65e82e707610cf0acf609)
  Keeps the model fixed, derives reference questions from video memory, and uses failed trajectories to revise Questioner/Solver policies, sampling parameters and tool interfaces.

- **[2026-09-29 · official online][Video-MTR] Video-MTR: Reinforced Multi-Turn Reasoning for Long Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/xie26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26e/xie26e.pdf) · [Code](https://github.com/Xyuan13/Video-MTR)
  Trains a multi-turn frame-retrieval and answering policy with PPO, using objective gating to combine terminal correctness and frame-question relevance rewards.

- **[2026-09-29 · official online][Video-in-the-Loop] Video-in-the-Loop: Span-Grounded Long Video QA with Interleaved Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26e.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/wang26e/wang26e.pdf)
  First localizes intervals globally, then resamples local frames from their union while preserving absolute timestamps, jointly training localization and answers with a curriculum.

- **[2026-09-29 · official online][OmniVideo-R1] OmniVideo-R1: Reinforcing Audio-visual Reasoning with Query Intention and Modality Attention** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/chen26ed.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/chen26ed/chen26ed.pdf) · [Code](https://github.com/zhangquanchen/OmniVideo-R1)
  First trains query-based evidence acquisition using timestamp-caption consistency and evidence completeness, then rewards audiovisual answer scores that match or exceed both silent-video and audio-only scores.

- **[2026-09-29 · official online][FFR] Find, Fix, Reason: Context Repair for Video Reasoning** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/huang26aq.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26aq/huang26aq.pdf) · [Project](https://jethrojames.github.io/FFR/)
  After a student's answer fails verification, a fixed larger teacher identifies missing dependencies and retrieves a minimal same-video evidence patch. GRPO updates use originally correct or patch-repaired trajectories.

- **[2026-09-29 · official online][Video-o3] Video-o3: Native Interleaved Clue Seeking for Long Video Multi-Hop Reasoning** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/zeng26y.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zeng26y/zeng26y.pdf) · [Project](https://mcg-nju.github.io/Video-o3)
  Predicts temporal intervals and visual-token allocations through native multi-turn VideoCrop. Tool SFT uses task-separated attention for 10% of data, while VTGR trains DAPO with correctness, clue coverage and excess-turn penalties.

- **[2026-09-29 · official online][Chain-of-Glimpse] Chain-of-Glimpse: Search-Guided Progressive Object-Grounded Reasoning for Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/wu26bv.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bv/wu26bv.pdf)
  Expands reasoning into cross-frame object selection and verification. MCTS supplies evidence trajectories for SFT, followed by multi-turn policy training with answer/object rewards and candidate-trajectory selection at inference.

- **[2026-09-29 · official online][Ego3S] Ego3S: Select, Strengthen, and Synchronize for Efficient Egocentric Reasoning** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/li26ad.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/li26ad/li26ad.pdf)
  Selects training questions using correctness differences for full/no-visual and full/masked-interaction inputs, uses CLIP-selected interaction regions for object rewards, and refreshes the curriculum when fixed-probe reward variance stalls.

- **[2026-09-29 · official online][TaRO] Temporal-Aware Reasoning Optimization for Video Temporal Grounding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/zheng26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26ad/zheng26ad.pdf) · [Code](https://github.com/oceanflowlab/TaRO)
  Warms up with positive-advantage-weighted behavior cloning on ordered external dense-caption reasoning before autonomous GRPO, rewarding trajectories whose reasoning log probabilities decline above the group mean under near-boundary frame shuffling.

- **[2026-09-29 · official online][VideoBrain] VideoBrain: Learning Adaptive Frame Sampling for Long Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/zou26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zou26h/zou26h.pdf) · [Code](https://github.com/junbo-zou/VideoBrain)
  Chooses semantic retrieval or local uniform-sampling tools from initial frames. Dual-model training labels Direct/Adaptive/Active questions and gives partial behavioral rewards for active attempts, learning selective revisiting.

- **[2026-09-14 · first submission][VideoScout] VideoScout: Learning Agentic Active Exploration with Adaptive Reasoning Pacing for Long Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2609.15606) · [PDF](https://arxiv.org/pdf/2609.15606v1)
  Models understanding as sequential evidence acquisition, choosing 1/2/4-fold playback, local replay or answering while retaining bounded textual memory across turns.

- **[2026-06 · publication month][VITAL] Thinking With Videos: Multimodal Tool-Augmented Reinforcement Learning for Long Video Reasoning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Thinking_With_Videos_Multimodal_Tool-Augmented_Reinforcement_Learning_for_Long_Video_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Thinking_With_Videos_Multimodal_Tool-Augmented_Reinforcement_Learning_for_Long_Video_CVPR_2026_paper.pdf) · [Code](https://github.com/zhang9302002/ThinkingWithVideos/tree/87945c8502d81c55d601b7037ba0c64057f8ac51)
  Retrieves new frames through multi-turn video cropping, training localization, question answering and evidence-based answering with task-IoU scaling and difficulty weights.

- **[2026-06 · publication month][VideoReasoner] Incentivizing Versatile Video Reasoning in MLLMs via Data-Efficient Reinforcement Learning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Incentivizing_Versatile_Video_Reasoning_in_MLLMs_via_Data-Efficient_Reinforcement_Learning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Incentivizing_Versatile_Video_Reasoning_in_MLLMs_via_Data-Efficient_Reinforcement_Learning_CVPR_2026_paper.pdf)
  Jointly trains answers, relative temporal intervals and key elements. Inference combines localization and semantic keyframes, sampling key regions densely and other regions sparsely.

- **[2026-06 · publication month][VideoP2R] VIDEOP2R: Video Understanding from Perception to Reasoning** [CVPR Findings 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Jiang_VIDEOP2R_Video_Understanding_from_Perception_to_Reasoning_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Jiang_VIDEOP2R_Video_Understanding_from_Perception_to_Reasoning_CVPRF_2026_paper.pdf)
  Separates observation from think/answer outputs, computing perception and reasoning rewards and group advantages independently for their corresponding tokens.

- **[2026-04-22 · first submission][Video-ToC] Video-ToC: Video Tree-of-Cue Reasoning** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2604.20473) · [PDF](https://arxiv.org/pdf/2604.20473v1) · [Code](https://github.com/qizhongtan/Video-ToC)
  Builds shot trees and traces answer-related leaves into hierarchical localization narratives. RL estimates need from 8 direct-answer trials and reapplies need weights after group normalization.

- **[2026-03-24 · first submission][EVA] EVA: Efficient Reinforcement Learning for End-to-End Video Agent** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_EVA_Efficient_Reinforcement_Learning_for_End-to-End_Video_Agent_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_EVA_Efficient_Reinforcement_Learning_for_End-to-End_Video_Agent_CVPR_2026_paper.pdf) · [Code](https://github.com/wangruohui/EfficientVideoAgent)
  Starts from the question alone and plans frame intervals, counts and resolution, with SFT, KTO and GRPO training.

- **[2026-02-08 · first submission][VideoTemp-o3] VideoTemp-o3: Harmonizing Temporal Grounding and Video Understanding in Agentic Thinking-with-Videos** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/liu26ej.html) · [PDF](https://arxiv.org/pdf/2602.07801v4) · [Project](https://liuwq-bit.github.io/VideoTemp-o3)
  Unifies temporal localization and answering, supervising only final localization and final-answer turns during SFT. RL subtracts an extra 0.1 for intervals below 0.1 IoU to discourage arbitrary cropping.

- **[2025-11-25 · first submission][LongVT] LongVT: Incentivizing "Thinking with Long Videos" via Native Tool Calling** [CVPR 2026 · Main conference] [Paper](https://arxiv.org/abs/2511.20785) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_LongVT_Incentivizing_Thinking_with_Long_Videos_via_Native_Tool_Calling_CVPR_2026_paper.pdf) · [Code](https://github.com/EvolvingLMMs-Lab/LongVT/tree/08d755b973e4ad990ac5cdd64fb992c804d840db) · [Project](https://evolvinglmms-lab.github.io/LongVT/)
  Uses native crop_video actions for dense local observations, learning global-to-local reasoning through SFT, GRPO and retraining on successful trajectories.

- **[2025-09-28 · first submission][ReWatch-R1] ReWatch-R1: Boosting Complex Video Reasoning in Large Vision-Language Models through Agentic Data Synthesis** [ICLR 2026 · Main conference] [Paper](https://arxiv.org/abs/2509.23652) · [PDF](https://arxiv.org/pdf/2509.23652v2) · [Code](https://github.com/alibaba/ReWatch-R1) · [Project](https://rewatch-r1.github.io/)
  Synthesizes replay trajectories through simulated retrieval within detailed captions, jointly rewarding observation consistency, observation answerability and final correctness.

### Evidence verification and interpretable reasoning

- **[2026-09-29 · official online][VideoTrace-R1] VideoTrace-R1: Long Video-based Retrieval-Augmented Generation via Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/cao26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cao26m/cao26m.pdf)
  Extracts entities, times and short causal trajectories from frames and subtitles with a fixed visual model, rewarding four reasoning-block types through temporal, entity, order and contiguous-subchain checks.

- **[2026-09-29 · official online][Open-o3-Video] Open-o3-Video: Grounded Video Reasoning with Explicit Spatio-Temporal Evidence** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/meng26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/meng26e/meng26e.pdf) · [Project](https://marinero4972.github.io/projects/Open-o3-Video/)
  Generates explicit reasoning with objects, boxes and timestamps. Sequence-level GSPO gradually tightens temporal proximity and rewards spatial boxes when timestamps match.

- **[2026-09-29 · official online][VideoSEAL] VideoSEAL: Mitigating Evidence Misalignment in Agentic Long Video Understanding by Decoupling Answer Authority** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/qiu26v.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiu26v/qiu26v.pdf) · [Code](https://github.com/Echochef/VideoSEAL)
  Separates search planning from answering authority. A textual planner retrieves offline 16-second indexes, while a fixed visual inspector sees only current evidence and the original question, controlling sufficiency, stopping and final answers.

- **[2026-09-29 · official online][Anom-π] Learning to Watch: Active Video Anomaly Understanding via Interleaved Policy Optimization** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/mo26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mo26b/mo26b.pdf)
  Uses THINK for hypotheses and BACKTRACK/EXPAND/SAMPLE for evidence gathering before autonomous FINAL stopping, ranking trajectories by answers, format, query novelty, hypothesis revision and step cost for iDPO.

- **[2026-09-29 · official online][Video-BCI] Video-BCI: Bayesian Cognitive Integration of Self-Prior Hypotheses for Video Understanding** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/xi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xi26a/xi26a.pdf)
  Samples prior answer/reasoning sets H from the same backbone and exposes H to the policy. Correct-answer DUS rewards combine group entropy and minority status, while PTS encourages high-quality prior reasoning paths.

- **[2026-09-11 · first submission][VideoXAgent] Online Video Agent Harness for Long Video Understanding** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2609.12818) · [PDF](https://arxiv.org/pdf/2609.12818v1) · [Project](https://go-agent-x.github.io/video_agent_harness/)
  Starts with a complete video file and a question, invoking visual, scripting and domain tools on demand under objective-observation and budget prompts.

- **[2026-06 · publication month][RLER] Reinforce to Learn, Elect to Reason: A Dual Paradigm for Video Reasoning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Reinforce_to_Learn_Elect_to_Reason_A_Dual_Paradigm_for_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Reinforce_to_Learn_Elect_to_Reason_A_Dual_Paradigm_for_CVPR_2026_paper.pdf)
  Trains structured responses with frame citations, moderate length and reduced repetition, then combines candidate scores and frame-set agreement for voting and one self-check.

- **[2026-06 · publication month][EARL] Select Less, Reason More: Prioritizing Evidence Purity for Video Reasoning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Select_Less_Reason_More_Prioritizing_Evidence_Purity_for_Video_Reasoning_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Select_Less_Reason_More_Prioritizing_Evidence_Purity_for_Video_Reasoning_CVPR_2026_paper.pdf)
  Locally resamples around selected keyframes and trains evidence selection through joint action, keyframe-set IoU and answer rewards.

- **[2026-06 · publication month][Act2See] Act2See: Emergent Active Visual Perception for Video Reasoning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Q._Act2See_Emergent_Active_Visual_Perception_for_Video_Reasoning_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Q._Act2See_Emergent_Active_Visual_Perception_for_Video_Reasoning_CVPR_2026_paper.pdf)
  Invokes real video-frame retrieval or conditional image generation within textual reasoning, adding new images before a second answering turn.

- **[2026-06 · publication month][VideoHV-Agent] Think, Then Verify: A Hypothesis-Verification Multi-Agent Framework for Long Video Understanding** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Think_Then_Verify_A_Hypothesis-Verification_Multi-Agent_Framework_for_Long_Video_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Think_Then_Verify_A_Hypothesis-Verification_Multi-Agent_Framework_for_Long_Video_CVPR_2026_paper.pdf)
  Uses four prompted roles to convert options into testable hypotheses, refine discriminative clues, localize and describe evidence with VERIFIED/PARTIAL/NOT_VERIFIED feedback, and integrate or refine the answer.

- **[2026-03-25 · first submission][LensWalk] LensWalk: Agentic Video Understanding by Planning How You See in Videos** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_LensWalk_Agentic_Video_Understanding_by_Planning_How_You_See_in_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_LensWalk_Agentic_Video_Understanding_by_Planning_How_You_See_in_CVPR_2026_paper.pdf) · [Project](https://likanchuan09171.github.io/LensWalk/)
  Lets a reasoner specify observation intervals and sampling density, gathering timestamped evidence through scanning, local focusing and cross-segment verification.

### Narrative and domain-specific understanding

- **[2026-09-29 · official online][SciVideoBench] SciVideoBench: Benchmarking Scientific Video Reasoning in Large Multimodal Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/deng26w.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/deng26w/deng26w.pdf) · [Project](https://scivideobench.github.io/)
  Uses 241 JoVE experiment videos to construct 1000 ten-option questions across physics, chemistry, biology and medicine, testing concepts, hypotheses and quantitative reasoning.

- **[2026-09-29 · official online][E-VAds] E-VAds: An E-commerce Short Videos Understanding Benchmark for MLLMs** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/liu26ba.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ba/liu26ba.pdf) · [Code](https://github.com/TaobaoTmall-AlgorithmProducts/E-VAds_Benchmark) · [Dataset](https://huggingface.co/datasets/TaobaoTmall-AlgorithmProducts/E-VAds_Benchmark)
  Aligns e-commerce video, ASR, OCR and product metadata by second, evaluating perception, cross-modal matching, marketing logic, consumer insight and rule labels, with multigranularity E-VAds-R1 scoring.

- **[2026-09-29 · official online][MedScope] MedScope: Incentivizing "Think with Videos" for Clinical Reasoning via Coarse-to-Fine Tool Calling** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/li26jj.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/li26jj/li26jj.pdf) · [Project](https://github.com/SII-WenjieLisjtu/MedScope)
  Alternates crop_video and get_frame tools. GA-GRPO supplements answer, format and final-tool localization rewards by modulating signed group-normalized advantages according to localization fidelity.

- **[2026-09-29 · official online][PRISM] PRISM: Training-Free Video Anomaly Detection via Intrinsic Statistical Modeling** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/chen26v.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/chen26v/chen26v.pdf) · [Code](https://github.com/ytC2026/ICML2026-PRISM)
  Estimates covariance from class text and constructs semantic axes from whitened textual anomaly directions. Video features use normalization and normal-center subtraction before axis-probability aggregation and temporal smoothing.

- **[2026-09-29 · official online][AD-MIR] AD-MIR: Bridging the Gap from Perception to Persuasion in Advertising Video Understanding via Structured Reasoning** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/xu26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26n/xu26n.pdf) · [Code](https://github.com/Little-Fridge/AD-MIR)
  Builds a caption/ASR/OCR hybrid index and subject registry, then uses a ReAct controller to coordinate browsing, clip retrieval, frame inspection and a marketing-communication expert, supporting final interpretations with concrete visual anchors.

- **[2026-06-04 · first submission][StoryVideoQA] StoryVideoQA: Scaling Deep Video Understanding with a Large-Scale, Multi-Genre and Auto-Generated Dataset** [IJCV 2026] [Paper](https://arxiv.org/abs/2606.06338) · [PDF](https://arxiv.org/pdf/2606.06338v1) · [Code](https://github.com/nercms-mmap/StoryVideoQA/tree/ec4036e232d68aea9db8c91448bde54d38e9b4ac) · [Journal](https://doi.org/10.1007/s11263-026-02898-w) · [Data](https://huggingface.co/datasets/ZQFive/StoryVideoQA)
  Uses StoryMindv2 collaboration to generate questions and answers. PlotTree organizes characters, dialogue and plot into hierarchical summaries for retrieval and answering.

- **[2026-06 · publication month][AgenticVS] Agentic Video Summarization via Self-Reflecting Multimodal Understanding** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_Agentic_Video_Summarization_via_Self-Reflecting_Multimodal_Understanding_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_Agentic_Video_Summarization_via_Self-Reflecting_Multimodal_Understanding_CVPR_2026_paper.pdf)
  Predicts importance after aligning video and image representations, verifies suspicious low scores, then recalibrates using global descriptions and CLIP.

- **[2026-06 · publication month][CURVE] CURVE: A Benchmark for Cultural and Multilingual Long Video Reasoning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_CURVE_A_Benchmark_for_Cultural_and_Multilingual_Long_Video_Reasoning_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_CURVE_A_Benchmark_for_Cultural_and_Multilingual_Long_Video_Reasoning_CVPR_2026_paper.pdf)
  Uses native experts from 18 regions to create cultural video questions and human reasoning rationales spanning sports, food, festivals, tourism, rituals and education.

### Benchmark validity and evidence evaluation

- **[2026-10-01 · first submission][Video-Index] Video-Index: A Curated Meta-Benchmark for Video Understanding** [arXiv] [Paper](https://arxiv.org/abs/2610.00960) · [PDF](https://arxiv.org/pdf/2610.00960v1) · [Code](https://github.com/Espere-1119-Song/Video-Index) · [Dataset](https://huggingface.co/datasets/Video-Index/Video-Index)
  Audits video benchmarks with option, text, single-frame and temporal-perturbation attacks, then selects questions covering four capability groups.

- **[2026-09-29 · official online][CG-CoE] Towards Trustworthy Video Anomaly Understanding: A Class-Guided Chain-of-Evaluation Metric and An Anomaly-focused Meta-Benchmark** [ICML 2026 · Main conference] [Paper](https://proceedings.mlr.press/v306/leng26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/leng26a/leng26a.pdf)
  Decomposes anomaly-text evaluation into minimal events, strict evidence matching and bounded same-class matching, then computes event precision/recall through bipartite support. AEA/CVP assess metric validity and expression robustness.

- **[2026-06 · publication month][MovieRecapsQA] MovieRecapsQA: A Multimodal Open-Ended Video Question-Answering Benchmark** [CVPR 2026 · Main conference] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shaar_MovieRecapsQA_A_Multimodal_Open-Ended_Video_Question-Answering_Benchmark_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shaar_MovieRecapsQA_A_Multimodal_Open-Ended_Video_Question-Answering_Benchmark_CVPR_2026_paper.pdf) · [Code](https://github.com/sshaar/MovieRecapsQA/tree/4f038f8ebb4585166169af4cb6a64d59278a5b7a)
  Aligns atomic recap-narration facts with scenes from 60 films to create 8231 open questions, scoring factuality and relevance through fact sets, answer claims and dialogue.

- **[2026-05-21 · first submission][VideoOdyssey] VideoOdyssey: A Benchmark for Ultra-Long-Context and Omni-Modal Video Understanding** [arXiv] [Paper](https://arxiv.org/abs/2605.22907) · [PDF](https://arxiv.org/pdf/2605.22907v2) · [Project](https://videoodyssey-project.github.io/)
  Stratifies long-video difficulty by the duration of continuous evidence needed for an answer, evaluating visual and audiovisual tasks separately.

### Background survey

- **[2026-09-21 · first submission][Agentic Video Understanding Survey] Agentic Video Understanding: A Survey** [arXiv · Preprint] [Paper](https://arxiv.org/abs/2609.31713) · [PDF](https://arxiv.org/pdf/2609.31713v2) · [Project](https://github.com/DXY0711/Awesome-Agentic-Video-Understanding)
  Organizes agentic research around context bottlenecks, sparse evidence, temporal causality and modality ambiguity, separating state representations, learning and supervision signals.
