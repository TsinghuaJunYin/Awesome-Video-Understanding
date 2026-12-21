# Paper analyses

[Paper catalogue](../README.md) · [Research development](development.md) · [Method comparison](method-comparison.md) · [Benchmarks and protocols](benchmarks.md) · [Timeline](timeline.md) · [Versions and resources](resources.md) · [Author implementations](implementation.md) · [Research questions](research-questions.md)


## Classics and early representatives

### VideoAgent: VideoAgent: A Memory-augmented Multimodal Agent for Video Understanding

arXiv · 2024-03-18 (first submission) · Read version: v2

[Paper](https://arxiv.org/abs/2403.11481) · [PDF](https://arxiv.org/pdf/2403.11481v2) · [Project](https://videoagent.github.io)

Stores segment descriptions and cross-frame object states in temporal memory and an object database, respectively, which an LLM queries through tools.

**Mechanism.** Combines temporal descriptions and visual features with object re-identification and SQL memory, retrieving through tools before answering. Segment localization combines ViCLIP query–video and text-embedding query–caption similarities, returning the top five segments. Caption retrieval allows up to 15 segments (t_end<t_start+15). Object queries match CLIP features before the LLM generates SQL over appearances.

**Training and preparation.** The agent invokes pretrained models zero-shot; its perception components retain their pretrained learning history.

**Controlled comparison.** In the 150-question object-database ablation, accuracy changes from 71.3 to 62.7. The main 600-question result is separately reported as 70.8.

**Evaluation protocol.** The 600-question evaluation uses 200 questions per type; the 150-question ablation uses 50 questions per type. EgoSchema reports 60.2% on the full 5,031 questions and 62.8% on the official 500-question subset. Inference appends tool results to history until stopping or reaching the step limit.

**Benchmarks.** NExT-QA

**Metrics.** Per-type and mean accuracy

**Comparison conditions.** The ablation measures the database's aggregate contribution. Individual-memory utility and database-construction costs require separate accounting.

**Relevant sections.** §2.2–2.4, §3.4 Tables 5–6

### Video-RAG: Video-RAG: Visually-aligned Retrieval-Augmented Long Video Comprehension

NeurIPS 2025 · Main conference · 2024-11-20 (first submission) · Read version: v4

[Paper](https://arxiv.org/abs/2411.13093) · [PDF](https://arxiv.org/pdf/2411.13093v4) · [Code](https://github.com/Leon1207/Video-RAG-master)

Extracts OCR, ASR and object descriptions, retrieves with Contriever and FAISS, and supplies retrieved text alongside video frames.

**Mechanism.** Decomposes questions into requests and retrieves OCR, ASR and scene descriptions with FAISS.

**Training and preparation.** The pipeline requires no additional training and uses existing perception, embedding and video-language models.

**Controlled comparison.** On Video-MME, 72B LLaVA-Video with 64 frames scores 70.3 without subtitles, 75.9 with subtitles and 77.4 with Video-RAG. Table 3 on LongVideoBench validation reports 61.9 for the replicated 72B/64-frame baseline and 65.4 with Video-RAG. Table 5’s auxiliary-text ablation uses Long-LLaVA-7B with 32 frames.

**Evaluation protocol.** Video-MME separates video without subtitles, subtitles and augmentation; retain each model's frame budget.

**Benchmarks.** Video-MME / MLVU / LongVideoBench

**Metrics.** Accuracy, frame budgets and auxiliary-text component ablations

**Comparison conditions.** The main tables report author replications. Equal frame counts do not imply equal text inputs. Retrieval adds auxiliary information such as OCR and ASR, so the gain cannot be attributed solely to the retrieval algorithm.

**Relevant sections.** §3.2–3.5, §4.2–4.4

### VideoRAG: VideoRAG: Retrieval-Augmented Generation over Video Corpus

Findings ACL 2025 · 2025-01-10 (first submission) · Read version: v3

[Paper](https://arxiv.org/abs/2501.05874) · [PDF](https://arxiv.org/pdf/2501.05874v3) · [Code](https://github.com/starsuzi/VideoRAG)

Retrieves videos from an external corpus before answering, learning separate frame selectors for retrieval and query-conditioned generation.

**Mechanism.** Retrieves across a video corpus before supplying selected frames and transcripts to a generator.

**Training and preparation.** Uses InternVideo2 for retrieval and supervised MLP frame scorers. The retrieval frame-scoring MLP uses query similarity to label the top three sampled four-frame combinations positive and bottom three negative, training with cross-entropy. Generation selects 32 of 64 candidate frames.

**Controlled comparison.** For the 7B model on WikiHowQA, visual-only and visual-plus-text inputs yield ROUGE-L scores of 24.95/24.93.

**Evaluation protocol.** Uses 4 retrieval frames and 32 generation frames, retrieving 1 video by default. Retrieval and generation use different scorers. For videos shorter than 32 seconds, generation uses all available frames at 1 fps. Retrieval uses InternVideo2 and Whisper supplies auxiliary text where subtitles are absent. Retrieval and generation score separately.

**Benchmarks.** WikiHowQA / HowTo100M synthetic QA

**Metrics.** ROUGE-L, BLEU-4, BERTScore and G-Eval

**Comparison conditions.** Corpus retrieval and within-video Video-RAG define different tasks. Text contributions depend on the evaluation setting.

**Relevant sections.** §2.2–2.4, §3 Table 1, Appendix A.1/A.3

### VideoMind: VideoMind: A Chain-of-LoRA Agent for Temporal-Grounded Video Reasoning

arXiv · 2025-03-17 (first submission) · Read version: v3

[Paper](https://arxiv.org/abs/2503.13444) · [PDF](https://arxiv.org/pdf/2503.13444v3) · [Project](https://videomind.github.io)

Switches planning, localization, verification and answering LoRA modules on a shared backbone, grounding answers in localized segments.

**Mechanism.** Uses four role-specific LoRAs on one backbone. The grounder proposes candidates and the verifier inspects enlarged evidence. The verifier labels grounder candidates using an IoU threshold of 0.5. At inference it scores candidates with sigmoid(Ly−Ln), using teacher-forced Yes/No scores, and selects the highest.

**Training and preparation.** Planner, grounder and verifier are trained separately. The answerer uses the original model without fine-tuning, on a grounded clip or the full video. LoRA switches roles on the shared backbone.

**Controlled comparison.** For the 2B model, shared/distributed integration both reach 55.4 on Video-MME, using 4.2G/16.6G memory.

**Evaluation protocol.** The role-integration comparison uses VideoMind-2B; localization and answering are reported separately.

**Benchmarks.** Video-MME / Charades-STA

**Metrics.** Accuracy, mIoU, R@IoU and peak memory

**Comparison conditions.** Report model-residency memory, serial invocation counts and total inference costs separately.

**Relevant sections.** §3.1–3.5, §4.2–4.3 Tables 7–8

### Video-R1: Video-R1: Reinforcing Video Reasoning in MLLMs

NeurIPS 2025 · Main conference · 2025-03-27 (first submission) · Read version: v4

[Paper](https://arxiv.org/abs/2503.21776) · [PDF](https://arxiv.org/pdf/2503.21776v4) · [Code](https://github.com/tulerfeng/Video-R1)

Combines image-video SFT and RL with a temporal reward derived from accuracy differences between response groups using ordered and shuffled video.

**Mechanism.** Compares ordered/shuffled response groups and adds temporal rewards to correct responses. In Eqs. 1–2, compare correct fractions for ordered and shuffled groups. When p≥p̃, add α=0.3 only to correct responses. Continuous rewards can be thresholded for correctness, and ties trigger the bonus.

**Training and preparation.** Qwen2.5-VL-7B receives 165k SFT examples followed by RL on 260k mixed examples; training uses at most 16 frames. Appendix D specifies Adam at 1e−6, KL coefficient 0.04, weight decay 0.01, gradient clipping 5 and a 768-token response limit. Choice/numeric tasks use matching rewards, OCR uses WER and free-form QA averages ROUGE scores.

**Controlled comparison.** At 16 frames on VSI-Bench, full performance is 34.6, original GRPO gives 32.7, and removing image data gives 32.3.

**Evaluation protocol.** MMVU uses multiple-choice questions only. Main comparisons use 16–64 frames, ablations fix 16, and Video-MME uses video without subtitles.

**Benchmarks.** VSI-Bench / VideoMMMU / Video-MME

**Metrics.** Accuracy by benchmark, frame-budget ablations and reward ablations

**Comparison conditions.** The p≥p̃ condition includes ties. Temporal dependence needs dedicated perturbation checks alongside benchmark scores.

**Relevant sections.** §3.2–3.3, §4.1–4.3 Table 2

### M3-Agent: Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory

arXiv · 2025-08-13 (first submission) · Read version: v4

[Paper](https://arxiv.org/abs/2508.09736) · [PDF](https://arxiv.org/pdf/2508.09736v4) · [Code](https://github.com/bytedance-seed/m3-agent) · [Project](https://m3-agent.github.io)

Builds entity-centered audiovisual episodic and semantic graph memories during streaming, then retrieves iteratively with a trained controller.

**Mechanism.** Stores text, faces and sounds in entity-centered graphs, maintaining episodic and semantic memories in parallel.

**Training and preparation.** SFT for the 7B memory generator and RL for 8/14/32B controllers. Qwen2.5-Omni-7B memory uses SFT on 10,752 synthetic training and 200 validation samples. The separate Qwen3 controller uses DAPO with binary GPT-4o judgments against reference answers. Loss covers only model-generated tokens.

**Controlled comparison.** With a fixed 32B controller on the robot subset, full performance is 30.7, removing identity gives 19.5, and removing semantics gives 13.6. Table 7 fixes memory-7b-sft. DAPO/GRPO for the 32B controller scores 30.7/30.0 on robot, 48.9/47.7 on web and 61.8/58.7 on VideoMME-long. The memory model is held fixed.

**Evaluation protocol.** Version v4 uses 100 robot videos and 920 web videos, with automatic evaluation of open answers.

**Benchmarks.** M3-Bench-robot / web

**Metrics.** Open-question accuracy reported separately by subset

**Comparison conditions.** Separate effects of structure, synthetic supervision and controller training. Versions v1/v4 use different samples.

**Relevant sections.** §3–5 Tables 3–4, 6–7; Appendix 13

## Queries, frame selection and reasoning budgets

### Think Before Watching: Think Before Watching: Planning to Select Frames for Video Understanding

arXiv · Preprint · 2026-11-29 (first submission) · Read version: 2611.39331v1

[Paper](https://arxiv.org/abs/2611.39331) · [PDF](https://arxiv.org/pdf/2611.39331v1)

Uses an LLM to plan skipped intervals and stopping positions. A VLM assesses grid-frame relevance before final question answering with selected segments.

**Mechanism.** Skips forward or stops, retains history including negative relevance judgments, and fills uncovered times with random frames when relevant segments supply fewer than K final frames.

**Training and preparation.** Uses fixed Qwen3 planning and Qwen3-VL/InternVL3.5 execution and answering models.

**Controlled comparison.** With the same grid and approximately 170 EFC, fixed/random/planned selection scores 45.1/46.4/48.9%.

**Evaluation protocol.** Uses four L40S units, controlling grids, skipping and final K separately. A single path takes 35 seconds at EFC 172 and 48.9%; sparse uniform sampling takes 5 seconds at 33.5%.

**Benchmarks.** LVBench / LongVideoBench / Video-MME / VSI-Bench / EgoSchema

**Metrics.** Accuracy, separately defined VSI relative accuracy, EFC and end-to-end latency, with two frame-cost measures distinguished

**Comparison conditions.** Account for selection costs alongside the final K-frame budget. Four-way parallelism takes 15 seconds, increases EFC and loses 0.7 points.

**Relevant sections.** §4.1–4.2, §5.1/5.3–5.4 Tables 2–7

### FrameOracle: FrameOracle: Learning What to See and How Much to See in Videos

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/li26ci.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ci/li26ci.pdf) · [Project](https://people-robots.github.io/frameoracle)

Uses a lightweight query-frame fusion encoder with Rank/K heads to predict which frames and how many to inspect, encoding the candidate pool before sending selected original frames to the target VLM.

**Mechanism.** A lightweight query-frame fusion encoder with Rank/K heads predicts which frames and how many to view, encoding candidates before passing selected original frames to a target VLM.

**Training and preparation.** DINOv2 vision and Qwen2.5 text use SigLIP ranking, target 3B leave-one-out loss ranking, frame-penalized K supervision and FrameOracle-41K fine-tuning on 8 H100 units. K training uses 64 candidates with maximum 16 selected frames. Eq. 1 uses the sign of SigLIP score differences for RankNet, then ranks by the effect of removing a frame on target-VLM loss. Eq. 2 selects k* from top-k subsets by z-scored task loss plus λk·k. Eq. 3 combines SmoothL1 on the expected frame count against k* with classification against a Gaussian soft target centered on k*.

**Controlled comparison.** Table 3 fixes LLaVA-Video-7B: original 16 frames give 54.6/.615 s/184.38 TFLOPs; 16→10.4 frames gives 54.7/.363 s/110.98; 64→13.9 gives 56.0/.556 s/167.67, including DINOv2 and selector costs.

**Evaluation protocol.** Separates fixed top 8, variable K and candidate-pool sizes. Table 3 averages samples on each GPU. Rank/K labels come from the specified 3B model, making backbone-transfer controls relevant.

**Benchmarks.** EgoSchema / LVB-val / MLVU / VideoMME / NExTQA / Perception

**Metrics.** Mean task accuracy, final frames, full DINO+selector+VLM FLOPs, latency and visual tokens

**Comparison conditions.** The selector encodes all 64 candidates, so final 13.9 frames describe only one pipeline stage. Fixed top-8 selection disables K prediction. Optimal K follows normalized task loss plus a linear cost proxy rather than human minimal-sufficiency labels.

**Relevant sections.** §4.1–4.2, §5.1–5.2, Tables 2–4

### TAM / TallVA: Task-Aware Mechanism: Hybrid MoE Vision Tower Towards Holistic Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/yin26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yin26e/yin26e.pdf)

Routes questions and video duration into eight budget types with SmolLM2, then schedules frame counts/pooling grids under a fixed token limit, combining a soft-MoE visual encoder and resolution-specific projectors.

**Mechanism.** SmolLM2 routes questions/video duration to eight budget types; a deterministic scheduler selects frame counts/pooling grids under token limits. Vision uses soft MoE with resolution-specific hard projector selection.

**Training and preparation.** Qwen2-7B+SigLIP400M uses TA116K categories labeled by DeepSeek-R1, training the inductor, adapting the LLM to dynamic budgets, then co-upcycling/jointly training MoE while fixing the inductor.

**Controlled comparison.** Table 3's same-backbone uniform MVBench 58.6/MLVU 44.8 becomes 56.7/43.5 with MoE alone, 59.5/46.1 with dynamic budgets, and TallVA 64.5/53.4 with both.

**Evaluation protocol.** Uses at most 120 frames and grids 27/18/14/11. Duration thresholds 30/180 seconds and minimum sampling gaps select the first feasible budget. GPT-3.5 judges open QA.

**Benchmarks.** Ten tasks including MVBench / VideoMME / MLVU / ActivityNet-QA

**Metrics.** Multiple-choice/open-QA results, activated/total parameters, visual tokens and budget-policy ablations

**Comparison conditions.** The eight categories are budget abstractions. Frame/resolution selection follows rules, while expert activation and resident parameters/memory are separate resources. Control training order and added parameters when attributing gains.

**Relevant sections.** §3.2–3.3, §4.1–4.6, Table 3

### SCOPE: Think in Cloud, Look at Edges: Semantic-Driven Query Decomposition for Efficient Video Reasoning

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/zou26a.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/zou26a/zou26a.pdf)

Decomposes cloud queries into importance-weighted subquery DAGs, allocates integer frame quotas at the edge, retrieves and deduplicates semantic matches, and uploads selected frames for cloud-VLM answering.

**Mechanism.** A cloud LLM decomposes questions into importance-weighted subquery DAGs. Edge processing assigns integer frame quotas, retrieves/deduplicates semantic matches and uploads selected frames for cloud-VLM answers.

**Training and preparation.** Uses fixed Qwen3-next-80B-A3B planning and Qwen2.5-VL-3/7/32/72B answering, with edge RTX4080 Laptop, cloud 4 A100 and default 1 FPS.

**Controlled comparison.** Table 6 fixes 3B/32 frames: undecomposed 56.63, decomposed/random-budget 57.17 and full 59.33. Table 5 fixes 72B/16 frames, changing cloud 154.22 s→collaborative 23.94 s with the same 66.04 score.

**Evaluation protocol.** Uses total 16/32/64 frames, separating edge and complete latency. Includes planning, transmission and answering, retaining backbone differences between edge 3B and cloud 72B.

**Benchmarks.** VideoMME / LongVideoBench

**Metrics.** Task accuracy, edge/end-to-end latency, upload-frame budgets, network throughput and deployed models

**Comparison conditions.** The DAG guides planning while edge tasks execute in parallel. Importance proxies information value; frame counts and latency constraints are different budgets. WAN 16–24 Mbps determines transfer benefits; Table 4's 15.26 s edge time is one component of 23.94 s end-to-end.

**Relevant sections.** §3.2–3.3, §4, §5.3–5.4, Tables 4–6

### VideoITG: VideoITG: Multimodal Video Understanding with Instructed Temporal Grounding

CVPR 2026 · Main conference · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_VideoITG_Multimodal_Video_Understanding_with_Instructed_Temporal_Grounding_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_VideoITG_Multimodal_Video_Understanding_with_Instructed_Temporal_Grounding_CVPR_2026_paper.pdf) · [Project](https://nvlabs.github.io/VideoITG/)

Uses VideoITG40K for instruction-relevant frame supervision, comparing generative classification, post-instruction anchors and full-attention pooling. Default variant C ranks candidates for downstream VideoLLMs.

**Mechanism.** VideoITG40K supervises instruction-relevant frames, comparing generated classification, post-instruction anchors and full-attention pooling. Default variant C ranks candidate frames for other VideoLLMs.

**Training and preparation.** SigLIP+Qwen2 uses projector pretraining, full-parameter image/video training and 40K task fine-tuning. At 1 FPS, it encodes up to 512 candidates with 16 tokens each and defaults to top 32. For annotation, an LLM extracts action cues from the question and answer, then a VLM captions each clip using those cues. Figure 3 uses diverse, uniform, hybrid or whole-video nonuniform sampling for semantic, motion, combined or no-clue instructions. Table 1 lists 40K videos and 500K queries.

**Controlled comparison.** Table 4's 7B generated A averages 48.5, anchor B 67.2 and full-attention C 67.8; C 3B gives 66.8. Removing clip captions gives 65.8; removing frame localization gives 67.2. A→C changes generation/discrimination and attention together. Table 2 reports 64.7 for uniform 64 frames versus 66.9/67.1 for VideoITG 32/64 frames with the same LLaVA-Video-7B answering model. The 32 frames are answer inputs; the selector still encodes candidates. Group different answer models and Q-Frame multiresolution token budgets separately.

**Evaluation protocol.** Defaults to variant C. Separate encoder-training stages from external answering backbones and record candidate-encoding and answer-frame resolutions independently.

**Benchmarks.** VideoMME / MLVU / LongVideoBench and cross-VideoLLM tests

**Metrics.** QA accuracy, candidate/selected frames, module-specific tokens/costs and architecture/data ablations

**Comparison conditions.** Encoding 512 candidates precedes selecting top 32. Full attention uses complete offline inputs. Attribute gains under controls for architecture, pretraining and 40K annotations separately from final-frame reductions.

**Relevant sections.** §3 data, §4, §5.1–5.3, Table 4

### VideoAuto-R1: VideoAuto-R1: Video Auto Reasoning via Thinking Once, Answering Twice

CVPR 2026 · 2026-01-08 (first submission) · Read version: arXiv v2

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_VideoAuto-R1_Video_Auto_Reasoning_via_Thinking_Once_Answering_Twice_CVPR_2026_paper.pdf) · [Read PDF v2](https://arxiv.org/pdf/2601.05175v2) · [Code](https://github.com/IVUL-KAUST/VideoAuto-R1/tree/f7d91a3c4ba810d61849739074d6cdc2fc3c1331) · [Project](https://ivul-kaust.github.io/projects/videoauto-r1/)

Jointly trains direct and reasoning-based answers, then uses initial-answer confidence to decide whether to continue reasoning at inference.

**Mechanism.** Uses dual rewards for initial answers and reasoning-based second answers, with early exit determined by initial-answer confidence. Equation 2 scores the initial answer by mean token log probability. It exits at log τ or above. A fallback string receives −∞, forcing reasoning and a reviewed answer.

**Training and preparation.** GRPO with training limits of 4096 visual tokens and 256 frames. Dual-answer weights are 0.9 and 1.1, with format weight 1, fallback weight 0.3 and KL coefficient 0.01. The visual encoder is frozen; only projector and LLM are trained. GRPO uses groups of 16, batch 256 and one epoch.

**Controlled comparison.** For the same model, always-reasoning/adaptive inference produces 91/44 output tokens and VideoMMMU accuracy of 58.7/58.6. Table 7 reports 8/91/44 output tokens for first answer/second answer/adaptive selection on the same model. VideoMMMU scores are 54.6/58.7/58.6, with 51% adaptive thinking. The table reports 41% overall adaptive thinking. Table 6 compares separately trained CoT-RL/VideoAuto-R1: 149/44 output tokens, 56.4/58.6 on VideoMMMU and 59.8/60.0 on Charades-STA. The reported +7.1 points uses the base direct-answer score of 52.9. In the read v2 Table 9 (CVPR Table 8), at weights 0.9:1.1, adding the fallback reward changes VideoMMMU 56.4→58.6 and Charades-STA 59.1→60.0. Without fallback, changing weights from 1:1 to 0.9:1.1 changes VideoMMMU 56.1→56.4 and MVP 38.3→37.2. These are separate ablations.

**Evaluation protocol.** Greedy decoding uses τ=0.97, tuned on a small held-out validation subset. Exit when mean log probability is at least logτ. Responses are capped at 4,096 tokens. Qwen2.5-VL uses up to 16K video tokens with frame caps of 64/128/256; Qwen3-VL uses up to 128K with 64/256/2048. The paper reports the highest performance across these settings.

**Benchmarks.** VideoMMMU / Video-MME / MVBench

**Metrics.** Accuracy, reasoning-trigger frequency and response length

**Comparison conditions.** The 149→44 comparison uses a different reference condition. Output-token counts measure generated text; end-to-end costs also include visual processing.

**Implementation scope.** The pinned inference demo uses 0.98 and exponentiates the mean log probability of selected tokens in the first boxed answer. The paper reports 0.97 for its experiments. Training scripts specify dual-answer and format rewards; weights and data are prepared separately.

**Relevant sections.** §4.1–4.3, §5.1/5.3 Table 7

## Encoding, caching and inference compression

### StreamDLM: StreamDLM: Streaming Video Understanding with Diffusion Large Language Model

arXiv · Preprint · 2026-11-28 (first submission) · Read version: 2611.38688v2

[Paper](https://arxiv.org/abs/2611.38688) · [PDF](https://arxiv.org/pdf/2611.38688v2)

Uses separate pre-response gating, keeps observation/answer KV snapshots fixed within each block, receives observations and commits clean KV between blocks, and packs shared historical prefixes for training.

**Mechanism.** Gates before answering, fixes observation/answer KV snapshots within blocks, receives new observations and commits clean KV between blocks, and packs shared history prefixes for training.

**Training and preparation.** Initializes Bard-VL-4B/8B on 598400 sessions, 10.92M gates and 1.90M answers using 32 H100 units. The 4B model is fully tuned; 8B uses LoRA 128 with fixed visual encoders.

**Controlled comparison.** Figure 3's 4000-step ablation gives joint/linear/separate-gating StreamingBench-PO 0.40/34.00/48.40. Shared packing reduces time 136.34→64.46 seconds/batch on the same 21 completable batches.

**Evaluation protocol.** Uses 2 fps, 131072 pixels/frame, 32768 context tokens and block B4. A100 efficiency tests use 32/64/128/256-second streams, 3 runs per duration and fixed 115-word outputs.

**Benchmarks.** OVO / OVBench / StreamingBench RT+PO / SVCBench / RTV-Bench / OVO-Timing

**Metrics.** Task accuracy/proactive F1, TTFT, TPS and peak memory, with current-perception and historical-memory outcomes separately reported

**Comparison conditions.** Separate short-training ablations from full results. The 2.12-fold packing speedup concerns shared non-OOM batches. Efficiency fixes 115-word answers; diffusion TTFT delivers the first 4-token block. Evaluate interaction quality alongside TPS.

**Relevant sections.** §3.1–3.4, §4.1/4.3–4.4, Figure 3 and Tables 2–4

### CoFiE: CoFiE: Coarse-to-Fine Evidence Selection for Efficient Streaming Video Understanding

EMNLP 2026 · 2026-10 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.emnlp-main.518/) · [PDF](https://aclanthology.org/2026.emnlp-main.518.pdf)

Filters frames using grayscale-histogram changes before visual encoding and question-related attention afterward, retaining temporal order, endpoints and spacing constraints.

**Mechanism.** Filters frames through grayscale-histogram changes before encoding and tokens through question-related attention afterward, preserving temporal order, endpoints and spacing constraints.

**Training and preparation.** Qwen3-VL-8B keeps its visual encoder fixed while fine-tuning the projector and language model. Efficiency comparisons also include a separate training-free variant.

**Controlled comparison.** In Table 4 on RT-OVO, no dropping scores 65.03; NGFF 20% gives 65.57, QER 37.5% 65.03, and joint 50% 66.85. Table 6's main 50% configuration takes 1.81 seconds and scores 68.72.

**Evaluation protocol.** Total drop ratio is 1−(1−D_NGFF)(1−D_QER). Uses Pro6000-96 GB, FlashAttention2 and lmms-eval, separately counting pre- and post-encoding budgets.

**Benchmarks.** RT-OVO / OVO and related streaming-video benchmarks

**Metrics.** Accuracy, stage-specific seconds, frame-drop rates and visual-token-drop rates

**Comparison conditions.** The full method includes fine-tuning. Grayscale changes may miss small but important events; interpret main/ablation scores under their respective configurations.

**Relevant sections.** §3, §4 and Tables 3/4/6; AppendixA

### EAKV: EAKV: An Entropy-Driven Adaptive KV Compression Framework for Long Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/hu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26ab/hu26ab.pdf)

Computes attention entropy per layer/head before RoPE, allocates 30% of capacity uniformly and the remainder through normalized-entropy softmax, stabilizes importance asymmetrically, and merges top-K residuals into anchors.

**Mechanism.** Computes per-layer/head attention entropy before RoPE, allocates 30% capacity uniformly and the remainder through normalized-entropy softmax, stabilizes importance with fast rise/slow decay, and merges residuals into top-K anchors.

**Training and preparation.** Uses fixed Qwen2/2.5-VL, LLaVA-Video and InternVL3.5 models with α0.3, τ1 and rise/decay 0.8/0.1.

**Controlled comparison.** Table 6 fixes 256 frames and 4K cache: a layerwise safety base changes LVBench 48.2→49.0. The temporal-integration row also changes 128→256 frames. Table 4 reduces total latency 15.54→7.17 s while TTFT increases 3.12→3.28 s.

**Evaluation protocol.** Uses 2 fps up to 2048 frames and lmms-eval. Table 4 uses one A100,2048 frames and 256 output tokens. Keep 4K/8K/16K settings separate.

**Benchmarks.** Video-MME / MLVU / LongVideoBench / LVBench

**Metrics.** QA accuracy, KV ratios, physical peak memory, TTFT, TPOT and total latency

**Comparison conditions.** The total budget ρ×frames×tokens/frame×layers×heads scales with input length. A fixed ratio and fixed bytes define different streaming constraints. Entropy is an allocation proxy; separate main-table and frame-expansion budgets.

**Relevant sections.** §3.1–3.5, §4.1–4.4, Tables 4/6

### DSCache: Decouple and Cache: KV Cache Construction for Streaming Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/pang26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pang26a/pang26a.pdf) · [Code](https://github.com/pangzhan27/DSCache)

Buffers recent input features and stores older features in cumulative KV. Queries rebuild temporary KV from recent buffers and sinks before merging with history, reducing historical contamination of recent representations.

**Mechanism.** Buffers recent features while accumulating older KV, reconstructing temporary KV from recent buffers/sinks at query time before merging with history to reduce historical contamination.

**Training and preparation.** Uses fixed LLaVA-OneVision-0.5B/7B and Qwen2.5-VL-7B, storing pre-RoPE representations and resetting positions when used.

**Controlled comparison.** In Table 4, LLaVA-OV7B at 1 fps on H200 gives DSCache/uniform StreamingVLM scores StreamingBench 79.12/76.92 and OVO 57.5/55.6. Latencies are 0.30/0.21 s with 16 GB memory each.

**Evaluation protocol.** Separates cumulative stored length lU from update-attention length lL. Recent lI, cumulative history and sinks share capacity. RVS uses 0.5 fps; Table 4 uses 1 fps.

**Benchmarks.** StreamingBench RT 2500 questions / OVO / RVS-Ego / RVS-Movie

**Metrics.** QA accuracy, peak memory and query latency, separating cumulative updates from temporary re-encoding costs

**Comparison conditions.** Accuracy gains accompany on-demand recent-segment re-encoding costs. The position-equivalence proposition covers shifts preserving relative distances; sink rearrangement and historical truncation require separate analysis.

**Relevant sections.** §3.1–3.2, §4.1–4.3, §5.1/5.3 and Tables 4–5

### VidLaDA: VidLaDA: Bidirectional Diffusion Large Language Models for Efficient Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/he26c.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/he26c/he26c.pdf) · [Code](https://github.com/ShareLab-SII/VidLaDA)

Processes complete offline video with a bidirectional diffusion model. MARS-Cache refreshes context asynchronously by modality and layer depth, using local frame neighborhoods and global anchors during visual updates.

**Mechanism.** A bidirectional diffusion model processes complete offline video. MARS-Cache refreshes context asynchronously by modality/layer depth, using local frame neighborhoods and global anchors during later visual refreshes.

**Training and preparation.** LLaDA-8B plus SigLIP2-SO400M uses 2×2 visual pooling and short-clip pretraining, temporal expansion and long-video expansion. Cache scheduling is a separate modification requiring no retraining.

**Controlled comparison.** Table 2 fixes VidLaDA CoT and batch 1: MLVU-test accuracy/TPS changes 50.2/3.3→MARS 50.7/33.6; LongVideoBench changes 59.8/2.1→59.7/25.2, with small accuracy shifts.

**Evaluation protocol.** VidLaDA defaults to 64 frames versus 32 for LLaDA-V. MARS refreshes text/deep layers faster and visual states more slowly, using full attention initially. CoT adds multistage routing/reflection.

**Benchmarks.** Video-MME without subtitles / MLVU / LVBench / LongVideoBench / EgoSchema and related evaluations

**Metrics.** QA accuracy, TPS, refresh/anchor-search overhead, with frame counts and training scale controlled across architectures

**Comparison conditions.** Bidirectional visibility concerns supplied offline input. Causal streaming requires its own access rules. Theoretical bounds depend on encoding assumptions; compare caches within the same model while controlling cross-architecture frames and training.

**Relevant sections.** §3.1–3.3, §4.1–4.2, §5.2/5.3.2 and Tables 2–3

### HERMES: HERMES: KV Cache as Hierarchical Memory for Efficient Streaming Video Understanding

ACL 2026 · 2026-07 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.acl-long.381/) · [PDF](https://aclanthology.org/2026.acl-long.381.pdf) · [Project](https://hermes-streaming.github.io/)

Retains recent information in shallow layers, semantic information in deep layers and mixed information in middle layers, smoothing importance across layers and aggregating evicted tokens with delayed streaming RoPE recomputation.

**Mechanism.** Keeps recent information in shallow layers, semantic information in deep layers and mixed information between, smoothing cross-layer importance, aggregating evicted tokens and delaying streaming RoPE recomputation.

**Training and preparation.** Uses existing Qwen2.5-VL and LLaVA-OneVision models, 16-frame chunks, and separate 4K/6K cache settings.

**Controlled comparison.** Table 6 changes VideoMME from 54.74 without smoothing to 58.44 with hierarchical smoothing. Streaming Table 7 gives lazy/eager OVO 56.94/56.06; offline Table 8 gives eager/lazy VideoMME 58.44/54.93.

**Evaluation protocol.** FP16 greedy decoding; accuracy uses H200 and latency A800. Deep/middle/shallow ratios are 30/60/10; test layer allocations under fixed total cache separately.

**Benchmarks.** VideoMME without subtitles / OVO / EgoSchema dev and related evaluations

**Metrics.** Video-QA accuracy, layerwise KV budgets and positional-update costs

**Comparison conditions.** Streaming and offline settings favor different positional-update policies. Generic pseudo-query scores differ from access to future user questions. Preserve model and hardware conditions for latency comparisons.

**Relevant sections.** §3, main experiments and Tables 5–8

### Tempo: Small Vision-Language Models are Smart Compressors for Long Video Understanding

arXiv · Preprint · 2026-04-09 (first submission) · Read version: 2604.08120v1

[Paper](https://arxiv.org/abs/2604.08120) · [PDF](https://arxiv.org/pdf/2604.08120v1) · [Code](https://github.com/FeiElysia/Tempo) · [Project](https://FeiElysia.github.io/tempo-page/)

Compresses clips and questions into learnable memory tokens with a small VLM for a 4B global decoder. One compression pass also produces Yes/No relevance scores for adaptive token allocation and prefix truncation.

**Mechanism.** Compresses clips/questions into learnable memory tokens with a small VLM for a 4B global decoder, jointly extracting Yes/No relevance scores to allocate and truncate token prefixes.

**Training and preparation.** A Qwen3-VL-2B local compressor and Qwen3-LM-4B global decoder undergo four training stages on 64 GPUs with FSDP. The final stage freezes the local compressor and trains the global model on an approximately 384K-example subset of the preceding stage, using at most 384 frames. ATA allocates budgets at inference.

**Controlled comparison.** Table 2 fixes an 8K visual budget: retaining the least-relevant segments changes LongVideoBench 65.1→50.7. Uniform head/tail truncation scores 63.2/59.5; adaptive head/tail scores 65.1/61.9. Minimum anchors improve full deletion 63.9→65.1.

**Evaluation protocol.** Sample at 2 fps, with a default maximum of 1024 frames; use 4-frame segments for training and 8-frame segments for inference, with kmax 128 and kmin 4. ATA first assigns ideal segment budgets; when their sum exceeds Bmax, it distributes the residual Bmax−N·kmin. When ideal usage fits, it retains that actual usage. Report 4K/8K settings separately from 2048-frame/12K evaluation.

**Benchmarks.** LVBench / Video-MME / LongVideoBench / MLVU and related evaluations

**Metrics.** QA accuracy, global visual tokens and stage-specific training/encoding/decoding costs

**Comparison conditions.** The complete Tempo system is trained. Its global-decoder 4K/8K visual budgets exclude local-encoding costs. Minimum anchors consume more capacity as videos lengthen, reducing space for key segments.

**Relevant sections.** §3.1–3.4, §4.1/4.3, Algorithm 1 and Table 2/Figure 3

### MemStream: Going Down Memory Lane: Scaling Tokens for Video Stream Understanding with Dynamic KV-Cache Memory

NeurIPS 2026 · 2026-02-20 (first submission) · Read version: 2602.18434v2

[Paper](https://neurips.cc/virtual/2026/poster/148735) · [PDF](https://arxiv.org/pdf/2602.18434v2) · [Project](https://vatsalag99.github.io/memstream/)

Compares position-matched keys in adjacent frames before RoPE, retains high-change patches for sparse sliding-window attention, and fuses internal and external-encoder retrieval through RRF.

**Mechanism.** Compares position-matched keys across adjacent frames before RoPE, retains high-change patches for sparse sliding-window attention, and fuses internal/external retrieval rankings through RRF.

**Training and preparation.** Uses existing Qwen2.5-VL, Qwen3-VL, LLaVA-OV and InternVL3 models, with external CLIP/PEcore retrieval and fixed parameters.

**Controlled comparison.** Table 8 uses approximately 256 tokens/frame: full encoding scores CG 36.17/LV 39.64/VideoMME 51.78; roughly 16-fold sparse AKS scores 41.63/43.77/54.56. Internal-retrieval gains are limited on other backbones.

**Evaluation protocol.** Uses 0.5 fps. Qwen2.5-VL uses approximately 256 tokens/frame, a 17K sliding window and 64 retrieved frames; Qwen3-VL's approximately 512 tokens/frame setting is reported separately.

**Benchmarks.** CG-Bench MC / LVBench / VideoMME Long; RVS-Ego / RVS-Movie

**Metrics.** Offline multiple-choice accuracy, online LLM judgments, retrieval recall and encoding/retrieval costs

**Comparison conditions.** AKS sparsifies the attended sliding window while retaining full keys in KV storage. Separate total-history storage and external-retrieval effects from sparse encoding. RVS-Movie decreases by approximately 2 points.

**Relevant sections.** §5.1–5.2, §6.1–6.4, Tables 4/8–10

### V-Reason: Video Reasoning without Training

CVPR Findings 2026 · author-reported · 2025-10-19 (first submission) · Read version: 2510.17045v2

[Paper](https://arxiv.org/abs/2510.17045) · [PDF](https://arxiv.org/pdf/2510.17045v2) · [Project](https://deepaksridhar.github.io/vreason.github.io/)

Keeps model weights fixed and optimizes value-cache increments at final-layer video positions, switching exploration/convergence objectives through EMA entropy. Lite further prunes low-norm visual KV.

**Mechanism.** Keeps model parameters fixed while optimizing final-layer video-position value-cache increments, switching exploration/convergence objectives through EMA entropy. Lite additionally prunes low-norm visual KV.

**Training and preparation.** Performs per-example inference-time gradient optimization on Qwen2.5-VL/Qwen3-VL using A100, separately from dataset SFT/RL.

**Controlled comparison.** On MMVU in Table 3, the backbone scores 61.3, minimum-entropy alone 62.1, maximum-entropy 63.8 and full Lite 65.0. Table 6 mean peak memory is 16.55 GB for the backbone, 27.25 for full and 24.08 for Lite.

**Evaluation protocol.** Uses 16 frames/256 or 32 frames/128 pixel budgets (px×28×28), temperature 0.1 and top-p 0.001. Peak-memory results average 50 samples per dataset.

**Benchmarks.** VSI-Bench / VideoMMMU / MMVU / MVBench / TempCompass / VideoMME without subtitles

**Metrics.** QA accuracy, regression MRA, output tokens, measured latency and peak memory reported separately

**Comparison conditions.** Account for backward computation and memory during inference-time optimization. Keep VSI regression MRA separate from classification accuracy. Lite can lose long-video evidence; arXiv v2 and CVPR Findings identities remain separately recorded.

**Relevant sections.** §3.1–3.2, Implementation Details, §4.1 and Tables 1/3/6

## Spatiotemporal localization, segmentation and multiple views

### EgoWitness: EgoWitness: Benchmarking Instance-Level Spatial Memory and Reasoning in Egocentric Video Streams

arXiv · Preprint · 2026-11-19 (first submission) · Read version: 2611.25849v1

[Paper](https://arxiv.org/abs/2611.25849) · [PDF](https://arxiv.org/pdf/2611.25849v1) · [Project](https://egowitness.github.io/)

Benchmarks cross-wearer, cross-day instance and room memory. EgoClue trains a 4B controller using Memory/Video/Image/Topology/Timeline tools for retrieval, identity checking and route-duration calculation.

**Mechanism.** Benchmarks cross-wearer/day instance and room memory. EgoClue uses Memory/Video/Image/Topology/Timeline tools for retrieval, identity checks and route durations, training a 4B controller.

**Training and preparation.** Uses approximately 324 hours and 8453 questions, with 1320/787 week-long/cross-environment test questions. Qwen3.5-4B receives SFT then GRPO, 4 rollouts/question and masked tool outputs. Selected tasks use 0.5 answer+0.5 evidence+0.1 format rewards; others use answer+format.

**Controlled comparison.** Table 3's same-tool 4B controller changes week-long micro 23.64→SFT 58.56→SFT+GRPO 72.65. Optional Sol textual synthesis gives 74.85 and cross-environment 78.40→80.56. Removing Video in Table 4 gives 46.97.

**Evaluation protocol.** Inputs include instance-reference images, wearer/time scope and environmental conditions. Memory supplies captions, transcripts and coarse classes. Week-long micro averages questions, macro capabilities; evidence rewards vary by task.

**Benchmarks.** EgoWitness week-long / cross-environment, seven capabilities

**Metrics.** Micro/macro accuracy, task-specific evidence scores and tool ablations, reporting additional visual calls separately from total costs

**Comparison conditions.** The 4B size describes the controller, with visual/text tools and optional Sol counted separately. Direct VLM 32-frame inputs and agent rereading have different observation budgets. Sol adds textual-model costs while preserving visual-call counts.

**Relevant sections.** §3 benchmark, §4.1–4.2, Tables 3–4, five-tool inputs and training rewards

### Sekai: Sekai: Incremental Event Memory for Generalized Reasoning Video Segmentation

arXiv · Preprint · 2026-11-04 (first submission) · Read version: 2611.06685v1

[Paper](https://arxiv.org/abs/2611.06685) · [PDF](https://arxiv.org/pdf/2611.06685v1) · [Code](https://github.com/zenastangbi/Sekai)

Stores object identity and ACTIVE/ENDED/UNKNOWN event states in 128-token textual memory, separating historical eligibility and current visibility. A localizer predicts 0/1/multiple boxes and propagates segmentation.

**Mechanism.** Stores object identity and ACTIVE/ENDED/UNKNOWN states in 128-token textual memory, separating historical eligibility from current visibility. A localizer predicts 0/1/multiple boxes and propagates segmentation.

**Training and preparation.** Keeps Qwen3-VL-8B writer and SAM3.1 fixed, training only localizer LoRA. MeViS v2 training and Isekai are disjoint, with synthetic event-state contrasts.

**Controlled comparison.** On Isekai:full J&F50.33,memory-free45.61,state-free48.57,unadapted locator27.66,and ground-truth boxes with the same segmenter87.80. Table3 EVER scores64.46/59.88(full/memory-free),with65.97/63.93 on the history subset. Report target selection and empty-target outputs together.

**Evaluation protocol.** Uses 8-frame blocks, endpoint box updates and causal propagation between endpoints, with predictions committed permanently. Writer/localizer contexts reset per call; text memory persists across blocks and the segmenter maintains separate visual state.

**Benchmarks.** Isekai evaluation set:60 videos,197 queries,3823 frames and12569 scoring points,including5379 empty-target and1028 multiple-target points. NOW/EVER/NEVER have8980 points,with4133 in the history-dependent subset; separate ReasonVOS/ReVOS evaluation.

**Metrics.** Evaluate J and F on predicted/reference mask unions at each point,then average within videos and across videos. Two empty unions score1 and exactly one empty union scores0. Evidence-age strata use nonempty-target points; history membership is defined by a changed target set when recomputed from current-chunk events.

**Comparison conditions.** Overall gains include localizer adaptation. Stale/incorrect events can persist under LATEST/NEVER rules. Empty-empty masks receive full credit, while evidence-age subsets exclude empty frames; interpret these populations separately.

**Relevant sections.** §3.1–3.3, §4.1–4.2, §5.1–5.3, Tables 2/3/5

### RVAS: RVAS: Referring Video Active Exploration and Segmentation

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/hu26q.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26q/hu26q.pdf) · [Code](https://github.com/FudanCVL/RVAS)

Predicts exploration actions and segmentation from egocentric video before the target appears. LESA uses a lightweight state controller to switch one MLLM between planning and segmentation, with hierarchical history and action-change recalibration.

**Mechanism.** Predicts exploration actions and segmentation before target appearance in egocentric video. LESA uses a lightweight controller to switch one MLLM between planning/segmentation, merging history and recalibrating after action changes.

**Training and preparation.** InternVL2.5-8B uses 911 videos and 4633 expressions, split 611/300 train/validation videos. Controller BCE targets action transitions/target appearance, jointly training MLLM and segmentation losses. Appendix B specifies 3 epochs on 8 A100-40 GB units.

**Controlled comparison.** Table 5's uniform-history-only setting gives Acc-All 17.1/J&F 54.8/Jfg 16.3; response-organized history plus recent memory gives 21.3/57.4/21.6. Full LESA main results are 22.2/59.4/22.7.

**Evaluation protocol.** Replay observations from recorded trajectories. Qwen3-Embedding-8B measures frame-level action similarity, averaged by video; Qwen2.5-7B-Instruct judges new-action matches within ±1 second. Acc-Any requires at least one match; Acc-All requires all predicted new actions in the window to be correct. Jfg uses ground-truth foreground-visible frames.

**Benchmarks.** RVAS: 911 videos, 1468 objects and 4633 expressions (1978 object/1458 intent/1197 instruction), with 18.6K actions and 1275K words of reasoning traces; 611/300 training/validation videos. Sources include Ego4D/EgoSchema and consented self-recordings; separate MeViS/ReasonVOS/ReVOS evaluation.

**Metrics.** Report action Similarity, Acc-Any/All@1s, J&F including empty-target frames, foreground-visible-frame Jfg and FPS separately. On 600 action pairs, the prompt-enhanced Qwen2.5-7B judge achieves 89.6% accuracy, 82.2% F1 and 75.1% Kappa against human labels.

**Comparison conditions.** Evaluation replays recorded trajectories, with subsequent frames supplied independently of predicted actions. Interpret planning/segmentation under ideal execution separately from physically executed closed-loop exploration. Role switching uses one model.

**Relevant sections.** §3 data, §4.1–4.3, §5.1–5.3, Tables 3–5, Appendix B training

### CACR: CACR: Reinforcing Temporal Answer Grounding in Instructional Video via Candidate-Aware Causal Reasoning

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/qi26g.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qi26g/qi26g.pdf)

Instantiates VBCS with MutualSL to propose Top-5 video/subtitle candidates. GRPO trains reasoning followed by localization or rejection, returning the first valid interval in candidate order.

**Mechanism.** MutualSL instantiates VBCS to propose Top-5 video/subtitle candidates. GRPO learns reasoning followed by localization/rejection, returning the first valid interval in candidate order.

**Training and preparation.** Qwen2.5-VL-7B receives direct GRPO with 2 FPS, 448² inputs and 1–3 H20 training epochs. Reward=format+0.2×IoU+0.8×rejection; rejection rewards apply to [0,0] for non-overlapping candidates.

**Controlled comparison.** Table 3 adds subtitle summaries and Pre-answer to TopK-only: MedVidQA mIoU 59.04→59.65, VehicleVQA 62.88→72.11 and CMIVQA 39.01→45.37, with component-specific effects.

**Evaluation protocol.** Generates one video-blind Pre-answer per question and independent subtitle summaries per candidate. Candidate recall, ranking and early stopping jointly bound localization. Control subtitle access against visual-only systems.

**Benchmarks.** CMIVQA / MedVidQA / VehicleVQA / TutorialVQA / COIN / CrossTask

**Metrics.** R@1 IoU 0.3/0.5/0.7 and mIoU, measuring localization separately from final-answer correctness

**Comparison conditions.** The pipeline uses subtitles and a trained candidate localizer. SFT-free policy initialization and system-wide supervision are separate descriptions. Pre-answer is a question-only hypothetical answer; input-mismatched reference KL differs from same-state KL.

**Relevant sections.** §3.1–3.3, §4.1–4.4, Table 3, Algorithm 1

### Holi-Spatial: Holi-Spatial: Evolving Video Streams into Holistic 3D Spatial Intelligence

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/gao26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gao26o/gao26o.pdf)

Recovers geometry from multiview video through SfM, depth models and per-scene 3DGS optimization, then combines category memory, SAM3 proposals, 3D denoising and VLM verification to create 2D/3D labels and spatial QA.

**Mechanism.** Recovers geometry from multiview video through SfM, depth and per-scene 3DGS optimization, combining category memory, SAM3 instances, 3D denoising and VLM tool verification to create 2D/3D labels and spatial QA.

**Training and preparation.** Uses approximately 12K ScanNet/ScanNet++/DL3DV scenes with 4M+ annotations. Downstream Qwen3-VL receives one epoch on approximately 1.2M spatial QA or 1.2M grounding pairs, batch 1024 on 32 H800 units.

**Controlled comparison.** Table 2 independently labels 30 scenes. On ScanNet++, depth F1 is .89,2D IoU .64 and 3D AP25/50 is 81.06/70.05. Task-specific comparators include M3-Spatial depth .39 and SA2VA segmentation .25.

**Evaluation protocol.** Merges same-category instances at 3D IoU>.2. Keeps confidence≥.9, removes<.8 and tool-checks middle confidence. Detection, depth and segmentation retain task/input-specific metrics.

**Benchmarks.** ScanNet / ScanNet++ / DL3DV; MMSI-Bench / MindCube / 3D grounding

**Metrics.** Depth F1,2D IoU, 3D AP25/AP50 and spatial-QA scores

**Comparison conditions.** Offline scene reconstruction/multiview inputs define different access from causal video QA. Include geometric recovery and Gemini/SAM3 annotation costs. Evaluation samples 10 scenes per source; preserve body 1.2M versus figure 1.25M QA labels.

**Relevant sections.** §3 pipeline, §4 data, §5.1–5.3, Tables 2–5

### 3D-RFT: 3D-RFT: Reinforcement Fine-Tuning for Video-based 3D Scene Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/linghu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/linghu26a/linghu26a.pdf) · [Project](https://3d-rft.github.io/)

Expresses video 3D detection, localization and spatial QA as structured text, initializing with SFT before verifiable GRPO rewards for format, 3D IoU, detection F1 and numerical/multiple-choice correctness.

**Mechanism.** Expresses video 3D detection, grounding and spatial QA as structured text, using SFT initialization and verifiable GRPO rewards for format, 3D IoU, detection F1 and numerical/multiple-choice correctness.

**Training and preparation.** VG LLM-4B combines Qwen2.5-VL-3B with VGGT-1B geometric features, using ScanRefer/Scan2Cap/ScanNetDetection SFT and detection/grounding RFT without CoT SFT labels.

**Controlled comparison.** Table 3 fixes VGGT: ScanRefer Acc@.25/.5 changes SFT 36.4/11.8→RL 42.9/15.9. With proposal refinement, 53.5/47.5→54.6/48.1 describes a different evaluation condition.

**Evaluation protocol.** Separates 4/6-frame detection and pre-/post-proposal-refinement grounding. Detection uses class F1@3D IoU.25; training-strategy comparisons match inputs and priors. In Table 2, without proposal refinement, VG LLM-4B to 3D-RFT-4B moves Acc@.25 from 36.4 to 42.9 and Acc@.5 from 11.8 to 15.9, gains of 6.5 and 4.1 percentage points. The prose says 4.5 for the latter; retain the table/text discrepancy. With refinement the respective changes are 53.5 to 54.6 and 47.5 to 48.1.

**Benchmarks.** ScanNetDetection / ScanRefer / VSI-Bench spatial reasoning

**Metrics.** 3D detection P/R/F1, grounding Acc@3D IoU.25/.5 and spatial numerical/multiple-choice scores

**Comparison conditions.** The 3B language component receives geometric features for 3D reasoning. Detection boxes use first-frame coordinates while grounding boxes use predicted-frame local coordinates; coordinate transforms and matching rules define implementation-sensitive reward conditions.

**Relevant sections.** §3.2–3.4, §4.1, Tables 1–3

### 3DPoV: 3DPoV: Improving 3D understanding via Patch Ordering on Videos

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/simion26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/simion26a/simion26a.pdf) · [Code](https://github.com/Ioana-Simion/3DPoV)

Uses CoTrackerV3 trajectories and visibility to align a framewise student with a first-frame EMA teacher, learning cross-view dense representations through differentiable patch-similarity ranking.

**Mechanism.** Uses CoTrackerV3 tracks/visibility to align a framewise student with a first-frame EMA teacher through differentiable patch-similarity ranking, learning cross-view dense representations.

**Training and preparation.** Post-trains DINO models, defaulting to DINOv2-with-registers. Only Transformer blocks 10/11 are fine-tuned, with other blocks fixed and an EMA teacher; tracks supervise training.

**Controlled comparison.** Table 1, same DINOv2R: SPair-71k overall 53.47→55.40 and large-viewpoint 53.41→54.50. Table 3 NAVI scale-aware depth RMSE is 0.0960→0.0933 meters. Table 6 scores visible points only: overall recall 55.54→57.54 with one view occluded and 54.88→56.98 with both views occluded.

**Evaluation protocol.** First-frame grid points anchor tracks; joint anchor/current visibility weights the loss. Default sampling uses 4 frames at stride 4, with a 12-frame endpoint separation. Ablations match training duration. Synthetic occlusions use rectangular masks fixed across runs, scoring still-visible keypoints and reporting viewpoint strata separately.

**Benchmarks.** Probe3D / SPair-71k / NAVI; supplemental downstream video understanding

**Metrics.** Stratify keypoint recall by viewpoint/occlusion. Report depth delta accuracy and RMSE in meters separately for scale-aware and scale-invariant settings; report normal-angle threshold accuracy and RMSE in degrees.

**Comparison conditions.** The work trains visual representations from video. Track pseudo-labels and visibility filtering affect its conclusions. SPair overall favors small viewpoints; report viewpoint/occlusion and geometric tasks separately.

**Evaluation-resource boundary.** The pinned source snapshot contains `evaluator.py` with a SPair keypoint-matching module and 3D correspondence/depth utilities, but that file has no Probe3D or Navi references. The pinned README says the adapted Probe3D submodule, including the Appendix H Navi coordinate-frame fix, is still forthcoming. Training also requires an external CoTracker checkout and `COTRACKER_PATH`. Therefore the reported Navi/Probe3D scores should not be presented as fully reproducible from this snapshot alone. No project-root license was found at this commit; the archive remains internal and is not included in the public topic ZIP.

**Relevant sections.** §3, §4, §5, Tables 1/3/6–7

### STLLM / REA: Spatio-Temporal LLM: Reasoning about Environments and Actions

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/zheng26s.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26s/zheng26s.pdf) · [Project](https://zoezheng126.github.io/STLLM-website/)

Combines local egocentric video, global 3D point clouds, camera parameters and instructions, comparing direct spatial-token concatenation with query cross-attention compression for environmental and action relations.

**Mechanism.** Combines local egocentric video, global 3D point clouds, cameras and instructions, comparing spatial-token concatenation with query cross-attention compression for environmental/action relations.

**Training and preparation.** LLaVA-Video-Qwen2-7B plus SigLIP and a point-cloud encoder uses REA 24,371 train/1,757 validation examples from 20–40-second EPIC-KITCHENS/FIELDS clips, fine-tuned for one epoch on 4 H200 units.

**Controlled comparison.** Table 2's REA-finetuned LLaVA-Video gives GPT-4o-judged overall/macro 36.99/42.37 versus STLLM-Aligner 41.89/47.32. Gemini judgments give 42.92/47.79→46.50/51.29.

**Evaluation protocol.** Conventional models receive multiview images while STLLM receives point clouds. Match modality/token permissions explicitly and separate overall scores from equal-weight task macro-averages.

**Benchmarks.** REA: relative direction/distance, object search, affordance and action planning

**Metrics.** Text-QA metrics and GPT-4o/Gemini semantic-judge accuracy, with real navigation success as a separate endpoint

**Comparison conditions.** Inputs include globally reconstructed points and cameras. Separate task fine-tuning in Table 1,65.83→85.26 sentence similarity, from adding 3D to 85.58, retaining systematic differences between the two judges.

**Relevant sections.** §3.1, §4, §5, Tables 1–2

### V-LynX: V-LynX: Token Interface Alignment for Video+X LLMs

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/park26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/park26m/park26m.pdf) · [Code](https://github.com/park-jungin/lynx)

Reuses video-encoder pathways with visual LoRA for new modalities, matching layerwise attention responses and projected-token means/variances using unpaired single-modality data before LLM-LoRA instruction tuning.

**Mechanism.** Reuses video-encoder paths with visual LoRA for new modalities, aligning layerwise attention and projected-token means/variances using unpaired single-modality data, followed by LLM-LoRA instruction tuning.

**Training and preparation.** LLaVA-OneVision-0.5B/7B with SigLIP and Qwen2 uses approximately 117K training-reference videos sampled at 1 FPS for interface statistics. Vision/LLM LoRA ranks are both 64, with alpha 128/16. Unpaired unimodal data aligns the interface, followed by task-instruction training of LLM LoRA.

**Controlled comparison.** Table 5 fixes ScanQA: full CIDEr 87.1, removing attention alignment 81.0, distribution regularization 86.2 or interface adaptation 77.3; corresponding EM@1 is 26.4/23.5/25.6/22.4.

**Evaluation protocol.** High-frame-rate input shrinks each of 4 consecutive frames to 0.5 of its side length and tiles them into one same-sized frame grid; account separately for preprocessing and encoding. DPE takes 1 ego and optionally 4 synchronized exo videos for 4-level skill classification. Report resources by input modality and video pathway.

**Benchmarks.** AVSD / AVQA / MUSIC-AVQA / ScanQA / Ego-Exo4D DPE

**Metrics.** AVSD/ScanQA CIDEr/text metrics, QA/skill-classification accuracy and additional parameters

**Comparison conditions.** Unpaired-data requirements concern interface alignment. Later SFT can condition jointly on video and new modalities. ScanQA ablations and synchronized multiview evidence necessity measure separate questions.

**Relevant sections.** §3.1–3.3, §4.1/4.5–4.6, Table 5

### F2G: Foresee-to-Ground: From Predictive Temporal Perception to Evidence-Driven Reasoning for Video Temporal Grounding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/zheng26l.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26l/zheng26l.pdf) · [Code](https://github.com/zelion2003/Foresee-to-Ground)

Pretrains predictive temporal representations before proposing video-wide events, each with an ID, coarse interval and SEE evidence. One structured decoding pass cites an event ID and generates precise time and answer.

**Mechanism.** Predictive temporal pretraining generates video-wide candidate events with IDs, coarse times and SEE visuals. One structured decoding pass cites an ID before precise timing and answers.

**Training and preparation.** Qwen3-VL-8B uses 220K VTG instructions built from 70K DiDeMo/ActivityNet QA pairs plus VTimeLLM instructions. Predictive pretraining and proposal warm-up precede joint LoRA/SEE/lightweight-proposal training. Stage 3 uses 1 epoch, global batch 64 and LoRA rank 64/alpha 128 on 4×A6000 GPUs. Record 1 FPS, Top-K 8 and SEE 4 separately.

**Controlled comparison.** Table 5 Charades-STA† full R@.7/mIoU 25.7/47.2 becomes 21.5/43.1 without ID references and 22.1/43.2 without local visuals. At fixed Top 8, SEE4 exceeds SEE2 and 8.

**Evaluation protocol.** Base training includes ActivityNet videos; Charades-STA/QVHighlights are zero-shot transfer evaluations. TimeLens experiments replace only stage-3 data with TimeLens-100K. Citation-ID supervision selects the candidate with maximum ground-truth IoU, with separate timestamp-token supervision. Account for Top-K and SEE budget axes alongside the complete visual context.

**Benchmarks.** Charades-STA / ActivityNet-Captions / QVHighlights / TimeLens-Bench

**Metrics.** R@1 IoU.3/.5/.7, mIoU, highlight mAP/HIT@1 and reference/proposal ablations

**Comparison conditions.** GT-maximal-IoU proposals define reference targets, while necessary-evidence verification is separate. All original-video tokens remain accessible in context; test cited-evidence dependence directly. TimeLens results vary by metric.

**Relevant sections.** §3.1–3.3, §4.1–4.3, Tables 3–5

### VideoSEG-O3: VideoSEG-O3: A Multi-turn Reinforcement Learning Framework for Reasoning Video Object Segmentation

ICML 2026 · 2026-06-05 (first submission) · Read version: 2606.06819v1

[Paper](https://proceedings.mlr.press/v306/dai26j.html) · [PDF](https://arxiv.org/pdf/2606.06819v1) · [Code](https://github.com/Dmmm1997/VideoSEG-O3)

Explores low-resolution temporal frames and high-resolution keyframes over multiple turns. SEG adds replay-mask pixel confidence to policy log probabilities alongside ground-truth segmentation loss.

**Mechanism.** Explores low-resolution temporal frames and high-resolution keyframes across turns. SEG adds rollout-mask pixel confidence under replay to policy log probabilities alongside ground-truth segmentation loss.

**Training and preparation.** Qwen3-VL+SAM2 uses SFT, over 6K VTS-CoT cold-start examples and 1000 RL steps. The first two stages use LoRA; RL updates all parameters on 8 H20 units.

**Controlled comparison.** Table 4 changes mean J&F from 57.07 after CoT to 60.29 after RL, while turns change from 2.79 to 2.23.

**Evaluation protocol.** Separate main results from ablations without postprocessing. Masks are sampled during rollouts and assigned probabilities during replay; IoU is evaluated as a distinct quantity.

**Benchmarks.** MeViS / Ref-Youtube-VOS / ReVOS / Long-RVOS / Ref-SAV and related evaluations

**Metrics.** Region J, contour F and J&F, turns, empty-target keyframe rates and mIoU

**Comparison conditions.** Gains combine policy calibration and dense segmentation supervision, following arXiv v1 Table 4. Table 5's ambiguous column/task correspondence limits component-level numerical attribution.

**Relevant sections.** §3.1–3.4, §4.1–4.3, Eqs. 2–8 and Tables 4–5

### CVBench: Beyond Single-View Sufficiency: CVBench for Cross-View Human Understanding

CVPR 2026 · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_Beyond_Single-View_Sufficiency_CVBench_for_Cross-View_Human_Understanding_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_Beyond_Single-View_Sufficiency_CVBench_for_Cross-View_Human_Understanding_CVPR_2026_paper.pdf)

Uses human screening for single-view insufficiency and cross-view answerability, evaluating identity, contact, occlusion, actions and temporal order with four synchronized views.

**Mechanism.** Human-screened single-view insufficiency and cross-view answerability define four-view synchronized evaluation of identity, contact, occlusion, actions and temporal order.

**Training and preparation.** A benchmark with 3000 five-option questions, 12 tasks and four-view segments lasting 6–30 seconds.

**Controlled comparison.** The best Gemini-2.5-Pro spatial/temporal scores are 38.6/34.9 versus human 94.4/93.5. Five-option chance is 20%; report spatial and temporal scores separately.

**Evaluation protocol.** Uses synchronized temporal alignment at 796×448, with SoM for selected spatial tasks and temperature 0. Gemini-2.5-Flash-Lite extracts option matches from invalid responses.

**Benchmarks.** CVBench: 8 sources, 1508 spatial and 1492 temporal questions

**Metrics.** Option accuracy, distinguishing single-view insufficiency, cross-view answerability and evidence-interval support

**Comparison conditions.** Human single-view screening and model-specific single-view counterfactual tests assess different conditions. Match total frames/tokens when comparing single and multiple views.

**Relevant sections.** §3.1–3.3, §4.1–4.2 and Tables 1–3

### VideoLoom: VideoLoom: A Video Large Language Model for Joint Spatial-Temporal Understanding

arXiv · 2026-01-12 (first submission) · Read version: v1

[Paper](https://arxiv.org/abs/2601.07290) · [PDF](https://arxiv.org/pdf/2601.07290v1) · [Code](https://github.com/JPShi12/VideoLoom/tree/89401f789823700bdee8107a3aea4090efe0a458)

Uses LoomData and LoomBench to study joint temporal localization and spatial mask prediction.

**Mechanism.** Combines SlowFast visual tokens, InternVL3 and SAM2, transferring localization through [SEG]. Fast tokens encode up to 128 uniformly sampled frames at low density. Slow tokens encode five keyframes at higher density. Both are interleaved with instructions.

**Training and preparation.** Joint spatiotemporal training on LoomData-8.7k for one epoch, with global batch size 64 on eight 96 GB H20 GPUs. The visual encoder is frozen; the mask decoder and LLM are fine-tuned, with LoRA for the LLM at 4e−5. Text and mask loss weights are both 1.

**Controlled comparison.** For the joint task, ordinary J&F is 83.3 and bidirectional foreground J&F is 49.1, illustrating the effect of scoring definitions. Bidirectional foreground scoring computes J and F over each of the predicted and ground-truth mask spans, then takes the harmonic mean of their two J/F averages. Queried tracks cover 20.9% of video on average, making full-frame scores sensitive to background. Table 12 gives mean J/F of 59.3 over the predicted span and 41.9 over the ground-truth span, with harmonic mean 49.1. In Table 11, query-span fractions 0–20%, 20–60%, 60–100% give standard scores 88.9/77.7/41.0 and bidirectional foreground scores 47.6/50.8/37.1. Equation 3 sets a and b to (J+F)/2 over predicted and ground-truth temporal supports respectively, then computes 2ab/(a+b). The two supports expose extra and missed foreground time.

**Evaluation protocol.** 130 videos and over 1400 question-answer pairs; joint questions are scored separately on predicted and ground-truth intervals.

**Benchmarks.** LoomBench

**Metrics.** Temporal localization, spatial J&F and bidirectional foreground J&F

**Comparison conditions.** The 34.2-point difference diagnoses two metrics applied to the same predictions. Method improvements require comparisons under a shared metric.

**Relevant sections.** §3.2–3.3, §4, Appendix D.1 Eq. (3)/Tables 11–12

### RetailAction: RetailAction: Dataset for Multi-View Spatio-Temporal Localization of Human-Object Interactions in Retail

ICCV 2025 · Workshop (RetailVision) · 2025-10 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/ICCV2025W/RetailVision/html/Mazzini_RetailAction_Dataset_for_Multi-View_Spatio-Temporal_Localization_of_Human-Object_Interactions_in_ICCVW_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025W/RetailVision/papers/Mazzini_RetailAction_Dataset_for_Multi-View_Spatio-Temporal_Localization_of_Human-Object_Interactions_in_ICCVW_2025_paper.pdf)

Annotates take/put/touch interaction points and temporal intervals in synchronized overhead video pairs from 10 real retail stores, predicting both view-specific points and interval endpoints with a shared encoder and DETR head.

**Mechanism.** Annotates take/put/touch interaction points and intervals in synchronized overhead views from 10 real retail stores, using a shared video encoder and DETR head to predict both points and temporal endpoints.

**Training and preparation.** Contains 21000 samples and 41 hours, split by person into 17222 train, 1277 validation and 2501 test. Uses 16 frames at 224², one A100,40 epochs and batch 10 accumulated to effective 1024.

**Controlled comparison.** Table 2's common dual-view head gives MViT-b global/spatial/temporal AP 41.7/55.6/58.2 versus MoViNet-A2 33.5/43.8/60.9. ViTgiant trains only its head; other backbones are fine-tuned.

**Evaluation protocol.** All clips from one person share a split; cross-store isolation is a separate condition. Matching combines temporal IoU and skeleton-calibrated metric interaction-point distances, retaining actual sample timestamps. Section 6 uses the sum of two view distances for training assignment; Section 7 matches using min(d1,d2) and temporal IoU. The paper defines f_i from bone length in pixels divided by meters, yet prints d_i=f_i times pixel distance. If f_i is pixels per meter, conversion requires division. The implementation convention remains unverified, so retain this ambiguity when reproducing metric thresholds.

**Benchmarks.** RetailAction, ICCV 2025 RetailVision Workshop; domain-data reference

**Metrics.** Global mAP, mAPs/mAPt, with min-view matching and two-view consistency distinguished from human-box IoU

**Comparison conditions.** Clips contain at most 32 nonuniform hand-motion-selected frames. Take accounts for 97.2% of interactions. Matching uses min(d1, d2), accepting one nearby view; evaluate two-view accuracy separately from overall mAP.

**Relevant sections.** §3–8, Table 2, official CVF publication page/BibTeX

## Memory organization, compression and long-term retrieval

### StreamWeave: StreamWeave: Curating Multi-Timescale Visual Evidence for Streaming Video Understanding

arXiv · Preprint · 2026-11-26 (first submission) · Read version: 2611.35833v1

[Paper](https://arxiv.org/abs/2611.35833) · [PDF](https://arxiv.org/pdf/2611.35833v1)

Maintains question-independent visual history with coverage intervals, SigLIP2 features and original-frame pointers. At query time it deduplicates close-up views, extends lookback and retrieves observed-prefix frames for a second answer.

**Mechanism.** Stores question-independent history with coverage intervals, SigLIP2 features and original-frame pointers, then deduplicates close views, extends lookback and retrieves observed-prefix frames for a second answer.

**Training and preparation.** Uses five fixed MLLMs under a shared configuration, caching features/history updates to improve evaluation throughput.

**Controlled comparison.** Table 4's Qwen3.5-9B full OVO score 64.19 changes to 60.59 without lookback, 63.26 without glance filtering and 63.18 without historical retrieval. OVBench's 8B score changes 55.14→55.10.

**Evaluation protocol.** Uses 12 candidates from the nearest 8 seconds, 8 frames from the preceding 40 seconds, and≤24 retrieved original frames. Temperature 0, output≤256 tokens; the baseline uses 44 uniform frames. Bootstrap clusters by video.

**Benchmarks.** OVO 3035 questions / StreamingBench RT 2500 questions / OVBench 16 subtasks

**Metrics.** Official benchmark accuracies, OVBench's 16-subtask average separately from six-family averaging, and per-call frames versus full-pipeline costs

**Comparison conditions.** The 44-frame bound applies per call, potentially across two calls, while the full visual archive grows with duration. Compare this access separately from irreversible eviction and fixed-total-memory tasks; cached construction still incurs preparation costs.

**Relevant sections.** §3.1–3.3, §4.1/4.5, Tables 3–4

### VMSA: VMSA: Video Memory Skill Agent for Long Video Understanding

arXiv · Preprint · 2026-11-20 (first submission) · Read version: 2611.27381v2

[Paper](https://arxiv.org/abs/2611.27381) · [PDF](https://arxiv.org/pdf/2611.27381v2)

Maintains hierarchical segment descriptions, entity events and entity episodes, incrementally distilling reusable retrieval skills from successful trajectories.

**Mechanism.** Places episodic memory in the initial context, retrieves descriptions and entity events on demand, and can revisit original video for verification.

**Training and preparation.** Keeps the QA model fixed, inducing skills from correct trajectories on separate source benchmarks and merging redundancy every 100 trajectories.

**Controlled comparison.** Table 6 compares in the same framework: no skills gives 71.3/71.8% on LongVideoBench (L)/LVBench, while VMSA reaches 74.1/72.8% with 15 skills. Other inducers have different library sizes.

**Evaluation protocol.** Defaults to Qwen3.6-27B with at most 10 turns. Skills are induced on different source benchmarks and evaluated on target benchmarks, retrieving relevant top-K skills.

**Benchmarks.** 7 benchmarks including LongVideoBench-long / LVBench / EgoLifeQA

**Metrics.** Multiple-choice accuracy, question-averaged maximum cross-turn tIoG/tIoU, and number of skills or experience entries

**Comparison conditions.** Table 5 selects the maximum tIoG and tIoU across turns per question, then averages over questions. This does not measure final-turn evidence quality. Report library size and inference cost separately.

**Relevant sections.** §3.1–3.4, §5.2–5.3 Tables 5–6

### EvoMem: EvoMem: Self-Evolving Skills for Time-Aware Long Video Memory Agents

arXiv · Preprint · 2026-11-19 (first submission) · Read version: 2611.25889v1

[Paper](https://arxiv.org/abs/2611.25889) · [PDF](https://arxiv.org/pdf/2611.25889v1)

Places multiscale temporal knowledge graphs, fine-grained interval text and visual memory on a common timeline. Query-selected retrieval skills guide semantic search, interval reading and visual checks, with validation-based skill acceptance.

**Mechanism.** Shares one timeline across multiscale temporal knowledge graphs, interval text and visual memory. A query-selected skill guides semantic search, interval reading and visual checks, accepting skills through validation gains.

**Training and preparation.** Uses Qwen3-VL-32B at 1 FPS throughout testing; GPT-5.5 induces skills from success/failure trajectories. Wrong→right gives+1 and right→wrong−λ with λ>1. Only triggered validation questions contribute to acceptance at score≥τ; backbone weights stay fixed.

**Controlled comparison.** Table 2's four-benchmark means are 53.0 without time awareness, 57.6 for basic operations, 58.6 with manual skills and 60.1 with evolved skills. LVBench basic→skills changes 56.0→59.1.

**Evaluation protocol.** The paper specifies disjoint evolution/final question sets. EgoLife-evolved skills are fixed before Ego-R1 transfer. Memory baselines share Qwen3-VL-32B; direct VLMs use up to 768 frames under different observation settings.

**Benchmarks.** EgoLifeQA / Ego-R1 Bench / LVBench / VideoMME-Long

**Metrics.** Dataset answer accuracy, equal-weight mean and skill-acceptance rate, with evidence fidelity assessed separately

**Comparison conditions.** This validates discrete textual policies, separately from GRPO parameter training. Control held-out counts/splits and repeated-candidate selection effects, and include retrieval rounds, memory construction and evolution costs alongside context budgets.

**Relevant sections.** Three Method modules, Eqs. 1–11, Experimental Setup, Tables 1–3

### VideoTapestry: VideoTapestry: Query-Adaptive Memory Refinement for Multi-Agent Long-Video Understanding

arXiv · Preprint · 2026-10-05 (first submission) · Read version: 2610.06672v1

[Paper](https://arxiv.org/abs/2610.06672) · [PDF](https://arxiv.org/pdf/2610.06672v1)

Uses Overview/Skim/Focus operations to revisit hierarchical video memory and rewrite temporary text, preserving a global scaffold and relevant detailed paths for a separate answerer.

**Mechanism.** Uses Overview/Skim/Focus to revisit hierarchical memory and rewrite temporary text, preserving global scaffolds and relevant fine-grained paths for a separate answerer.

**Training and preparation.** Training-free, with fixed MemDreamer hierarchy and models. Query-time changes affect temporary text while retaining underlying graph-node relations.

**Controlled comparison.** On a fixed 200-question Video-MME-long ablation, full performance is 87.0, removing ASR gives 81.5, and a single agent gives 82.5. Fixed explored evidence yields 85.0 for global-only memory, 80.5 for paths, and 87.0 combined.

**Evaluation protocol.** Uses GPT-5.5. Overview uses ASR while inputs omit pre-supplied subtitles. Each visited level receives one refinement. EgoSchema contains 500 questions; controlled ablations use 200.

**Benchmarks.** LVBench / LongVideoBench / Video-MME-long / EgoSchema

**Metrics.** QA accuracy and final memory tokens; compare single-agent call-matched controls separately from memory composition after fixed exploration

**Comparison conditions.** The 87.0 result belongs to the 200-question subset; the 900-question Long main result is 84.6. The supplied-subtitle-free setting still uses Whisper ASR.

**Relevant sections.** §3.1–3.3, §4.2/4.4 Table 3

### AEMAgent: AEMAgent: Cognition-Inspired Active Memory Formation for Very-Long Video Understanding

Findings EMNLP 2026 · 2026-10 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.findings-emnlp.915/) · [PDF](https://aclanthology.org/2026.findings-emnlp.915.pdf) · [Code](https://github.com/ZxShane/AEMAgent/tree/6d10e47355e93e05f06e46c4055e1289638ad7ee)

Selects events using visual changes and audio continuity, enriches episodes through self-questioning, and triggers semantic updates through prediction errors and end-of-day consolidation.

**Mechanism.** Combines DINOv3 visual changes with audio gating, triggers reflection on mismatches, and performs daily offline consolidation. The pinned audio gate uses a heuristic score: voiced fraction, normalized energy and peak score weighted .5/.3/.2. It blocks at score ≥.65 with trailing-silence ratio <.5, passes at ≤.30 or silence ratio ≥.5, and accepts the remaining ambiguous cases. decide_accept ignores event duration. The score is not calibrated as a probability.

**Training and preparation.** Builds a pipeline from fixed perception/generation models, including Qwen3-Omni and a response model.

**Controlled comparison.** On Ego-R1 Bench, Table 4 reports 48.5% for full VES and 40.6% without self-generated QA. Figure 4 reports Mean@5 of 46.93% at retrieval depth 3, 49.01% at 10 and 47.37% at 15. The authors default to 5.

**Evaluation protocol.** Uses 500/2905 multiple-choice questions, compares responders separately, defaults to top-K=5, and reports weighted accuracy across 5 repetitions.

**Benchmarks.** EgoLifeQA / Ego-R1 Bench

**Metrics.** Mean@5, retrieval time, memory tokens and retrieval-depth ablations

**Comparison conditions.** Mean@5 averages five runs; task averages are weighted by test sample counts. EgoLifeQA has 500 questions and Ego-R1 Bench has 2,905, drawn from the same video corpus. Keep generated predictions and observed facts as distinct memory states.

**Relevant sections.** §3.2–3.6, §4.3–4.4 Tables 2–4

### D-HSM: Dynamic Hub-and-Spoke Memory for Streaming Video Understanding

Findings EMNLP 2026 · 2026-10 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.findings-emnlp.2216/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2216.pdf) · [Project](https://oshikaka.github.io/DHSM/)

Converts distant history into entity-centered textual structures, combines recent visual windows, and dynamically prunes retrieval using question-score gaps.

**Mechanism.** Constructs typed observations from bounded history, expanding entity hubs through action/event spokes.

**Training and preparation.** Uses fixed Qwen2.5-VL-7B/Qwen3-VL-8B models and bge-small embeddings.

**Controlled comparison.** Table 6 compares fixed top-12 and dynamic retrieval capped at 12 with Qwen2.5-VL-7B and four recent frames: 64.71/66.84 on OVO-Bench and 79.47/82.45 on StreamingBench. Table 4 reports 62.82 for joint retrieval, 55.66 for recent frames only and 58.02 for history only.

**Evaluation protocol.** Defaults to 20 historical chunks, 4 recent frames and maximum K=12. Current-state keywords can bypass historical retrieval.

**Benchmarks.** StreamingBench / OVO-Bench

**Metrics.** Real-time perception, retrospective and prospective-response scores, with dynamic-retrieval ablations

**Comparison conditions.** Table 7 times 50 StreamingBench samples on one A100. Observation generation takes 1.55 s per selected chunk; after a question, retrieval takes 11 ms and answer generation 0.74 s. Query latency excludes background ingestion.

**Relevant sections.** §3.2–3.3, §4.1/4.3 Tables 4–6

### VideoMem: VideoMem: Enhancing Ultra-Long Video Understanding via Adaptive Memory Management

Findings EMNLP 2026 · 2026-10 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.findings-emnlp.100/) · [PDF](https://aclanthology.org/2026.findings-emnlp.100.pdf)

Initializes chained memory with cold-start SFT, then uses PRPO to select memory states step by step, guided by intermediate answers and length feedback.

**Mechanism.** At each segment generate G memory/answer candidates from the clip, query and prior memory. Reward R=α·1[correct answer]+1[valid format]−β·max(0,memory tokens−Lmax). Compute group-relative advantages A; PSP samples one memory via softmax(A/τt), with τt=τ0γ^t and γ<1. Retain all candidates and advantages for policy updates. The stated O(NG)→O(N) concerns next-segment prefilling paths; generating candidates still costs G rollouts.

**Training and preparation.** Qwen3-VL-8B uses26k VideoMarathon chain-of-memory cold-start records. RL combines147k VideoMarathon multiple-choice pairs and49k LLaVA-Video samples, totaling196k. Training uses four segments with32 frames each and a1024-token memory limit.

**Controlled comparison.** Table 2 reports VideoMME 73.6 for the full model, 69.4 without TCR and 71.5 without PSP. Table 6 reports PRPO training speed at 3.1× GRPO, with VideoMME/LVBench 73.6/58.5 versus 72.0/56.7. This is a training-speed measurement. In Table 3, TCR versus terminal reward has 4.0× reward density, 0.7× convergence steps and LVBench 58.5 versus 54.6. Table 4 LVBench provisional accuracy after 1–4 segments is 51.2/55.4/57.1/58.5 for VideoMem versus 50.3/48.5/46.2/44.8 for Qwen3-VL. Table 1 gives VideoMME 64.2−58.6=5.6 percentage points under the authors’ 64-uniform-frame evaluation; the prose says 5.7%, with the discrepancy unexplained. Other rows are taken from original papers using at least 64 frames.

**Evaluation protocol.** Train on four segments with32 frames each; evaluate four segments with64 total frames. G=8, global batch16, α=1.0, β=.005 and Lmax1024. Hardware is16 PPU-ZW810E devices with96GB each. The main text reports4800 PPU hours and separately lists3200 A100 GPU hours; retain each device and accounting unit.

**Benchmarks.** Video-MME / LongTimeScope / LVBench

**Metrics.** Accuracy, reward density, convergence steps and intermediate-answer scores

**Comparison conditions.** Cold-start SFT is part of training. Final-answer labels are available during training, while deployment supplies task inputs alone.

**Relevant sections.** §3.2–3.3, §4.1/4.4–4.5 Tables 2–4

### MemoryCard: MemoryCard: Topic-Aware Multi-Modal Clue Compression for Long-Video Question Answering

EMNLP 2026 · Main conference · 2026-10 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.emnlp-main.553/) · [PDF](https://aclanthology.org/2026.emnlp-main.553.pdf) · [Code](https://github.com/NEUIR/MemoryCard)

Renders event segments, semantic gist, representative frames, transcripts and temporal spans as unified memory cards for question-conditioned retrieval.

**Mechanism.** Builds a question-independent event segmentation and card collection, retrieving cards through question-conditioned LongCLIP similarity.

**Training and preparation.** Keeps self-reading and answering models fixed. Defaults to 44 cards at 4 high, 8 medium and 32 low resolutions.

**Controlled comparison.** With Qwen3-VL fixed, frame retrieval scores 60.8, the full method 64.7, and removing transcripts 61.3.

**Evaluation protocol.** Uses Qwen3-ASR transcripts, Qwen3-VL-8B self-reading and lmms-eval, jointly controlling resolution and card counts.

**Benchmarks.** Video-MME / MLVU / LongVideoBench

**Metrics.** Accuracy, visual tokens, offline construction and online answering costs

**Comparison conditions.** Separate speech access, semantic organization and rendering effects. Evaluate amortization for single-query real-time workloads.

**Relevant sections.** §3.2, §4, §5.2 Table 2; Appendix A.5–A.6

### LINGUA: LINGUA: Bridging the Grounding Gap in VideoQA via Typed Memory and Belief-State Reasoning

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/forouzandeh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/forouzandeh26a/forouzandeh26a.pdf)

Triggers frame selection through VideoMAE changes and YOLO objects, captions with Gemma3-4B, and selects scripts through episodic/semantic/procedural memory in a Belief–Action–Verification loop with Beta reliability updates.

**Mechanism.** Selects frames through VideoMAE changes and YOLO objects, captions with Gemma3-4B, and chooses scripts via episodic/semantic/procedural memory in a Belief–Action–Verification loop, updating Beta reliability from postconditions and timing.

**Training and preparation.** Keeps Gemma3-4B and auxiliary perception models fixed, extracting 127 scripts from NExT-QA training videos and updating memory/scripts online without gradient training.

**Controlled comparison.** Table 4 NExT-GQA scores 42.3 full, 34.1 without procedural memory and 31.0 without all memory. Table 5's approximately 7-second budget gives uniform 90-frame Acc@GQA 32.1 versus LINGUA 99-frame 42.3.

**Evaluation protocol.** Uses one H200-141 GB with local Gemma visual/text modes. Acc@GQA requires correct answers and temporal IoU≥0.5. Budget-matched 90/99-frame settings use different observations.

**Benchmarks.** NExT-QA / NExT-GQA / EgoSchema / IntentQA / Ego4D-NLQ

**Metrics.** Answer accuracy, IoU/IoP, joint Acc@GQA, visual/text calls, latency and online updates separately reported

**Comparison conditions.** Verification mainly checks caption semantics and duration; original-frame support needs separate assessment. Control order, resets and feedback when memory accumulates across videos. The 4B label describes the reasoning core separately from auxiliary modules.

**Relevant sections.** §2 method, §3 experiments, Tables 4–5; BAV and Verification definitions

### NKR: From Content to Knowledge: Lightning Fast Long-Video Understanding with Neural Knowledge Representations

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/guan26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26c/guan26c.pdf)

Synthesizes multiscale captions, segment QA and whole-video agent QA for each long video, fitting that video's knowledge into attachable LoRA parameters for text-only querying.

**Mechanism.** Synthesizes multiscale captions, segment QA and full-video agent QA, fitting each video's knowledge into attachable LoRA parameters for text-question-only querying.

**Training and preparation.** Qwen3-14B uses rank 256 LoRA for 5 epochs with description NTP/QA SFT mixed 2:8. Preparing data for a 1-hour video takes 2–3 hours, followed by approximately 2 training hours on 4 A100-40 GB units.

**Controlled comparison.** Table 5 fixes Qwen3-NKR-14B-r256: descriptions alone score 14.3, descriptions+segment QA 45.0, descriptions+video QA 38.8 and all sources 48.8. Account for construction separately from fast querying.

**Evaluation protocol.** Uses GPT-4.1 captions, GPT-4.1-mini rewriting, o4-mini segment QA and o3 full-video QA. Online speed uses one A100-80 GB; report offline preparation separately.

**Benchmarks.** LVBench: 103 videos, 117 hours and 1549 questions; appendix LongVideoBench

**Metrics.** QA accuracy, seconds/query, per-video parameters and preparation costs, separating answers from traceable original-frame evidence

**Comparison conditions.** Parameter capacity and retained content require separate checks as videos lengthen. Amortize per-video generation/training costs, retaining adapter storage and possible knowledge loss even after merging removes additional query KV.

**Relevant sections.** §3.1–3.3, implementation details, §4.1 and Tables 3–5

### ProtoKV: ProtoKV: Streaming Video Understanding under Delayed Query with Summary-State Memory

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/minh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/minh26a/minh26a.pdf) · [Project](https://github.com/kaist-ina/ProtoKV)

Preserves exact recent KV and summarizes distant history with fixed-capacity prototypes, maintaining key/value centers, spatial continuity, mass and PQ-residual histograms, then generates bounded pseudo-KV with log-mass weights.

**Mechanism.** Keeps exact recent KV and fixed-capacity distant prototypes. Equation 1 assigns tokens using key cosine similarity, spatial Mahalanobis distance and an idle penalty. Each prototype stores key/value centers, count n_k and PQ residual histograms. At query time it emits S pseudo-KV tokens sharing the latest absorbed position, with log(n_k) added before softmax in Equation 2.

**Training and preparation.** Uses fixed LLaVA-OV-7B and Qwen2.5-VL-7B, with W, Kmax and S pseudo-tokens per prototype fixed. Equation 1 assigns tokens using negative key cosine similarity, spatial Mahalanobis distance and an idle penalty. Equation 2 adds log(nk) to each prototype pseudo-token attention logit, with nk the prototype mass.

**Controlled comparison.** Table 2 fixes LLaVA-OV, RVS-Ego and peak memory/24K context. At 0/30-minute delay, full accuracy is 59.0/54.3; removing distant memory gives 57.5/40.5, residuals 58.5/51.0, and continuity 56.2/47.5.

**Evaluation protocol.** Uses the common valid-query intersection with Δ in minutes. RVS uses 24K and OVO/StreamingBench 4K. Standard-attention context is W+Kmax×S, with evicted original frames inaccessible.

**Benchmarks.** RVS-Ego / RVS-Movie / OVO / StreamingBench RT

**Metrics.** QA accuracy/0–5 judging, delay curves and memory peaks, with update, pseudo-token generation and query costs separately reported

**Comparison conditions.** Delay shifts the dataset's original query time t0. The last true-evidence time te is a separate reference. Evaluation retains retrospective queries valid with unchanged answers at every delay; prototype merging/decay can still lose rare history. Each prototype emits S pseudo-KV tokens, bounding the query context by W+Kmax·S. Product-quantized histograms summarize residuals online; pseudo-tokens from one prototype share the rotary position of its most recently absorbed token.

**Relevant sections.** §2 Query Delay, §3.1–3.3, §4.1/4.4 and Tables 1–2

### LRPO: Linguistic Relative Policy Optimization for Video Anomaly Reasoning

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/leng26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/leng26c/leng26c.pdf)

Samples anomaly explanations from a fixed learner and contrasts high/low-reward trajectories to derive textual advantages, modifying general experience through ADD/MODIFY/DELETE/KEEP alongside scene-specific experience.

**Mechanism.** A fixed learner samples anomaly explanations; an optimizer contrasts high/low-reward trajectories to derive textual advantages, updating general experience with ADD/MODIFY/DELETE/KEEP alongside scene-specific experience.

**Training and preparation.** InternVL3.5-8B learner and GPT-OSS-120B optimizer use 100 training videos per dataset, 16 keyframes, G4 and 3 rounds. Backbone weights stay fixed; weak labels create risk-preference positives.

**Controlled comparison.** Table 4 XD AP progresses from 59.93 without experience to 68.48 with general experience/answer reward, 71.91 with preference/temporal rewards and 73.17 after adding scene experience.

**Evaluation protocol.** Builds scene experience from training weak labels. Test-video captions generate semantic scene queries for retrieval; the paper describes training-time scene construction and test-time semantic retrieval as separate paths.

**Benchmarks.** XD-Violence / UCF-Crime / UBnormal

**Metrics.** XD frame-level AP and UCF/UBnormal frame-level AUC, generalization and experience-generation costs

**Comparison conditions.** Training constructs experience from weak labels, while testing retrieves it through semantic captions. Track textual optimization, confidence-sensitive rewards and two-model preparation costs separately from parameter GRPO or temporal-causality assessment.

**Relevant sections.** §3.2–3.5, §4.1–4.3, Tables 3–5; §3.2 scene-experience construction and §3.5 inference

### MERIT: Keep It Simple: Multi-Key Episodic Memory Retrieval for Ultra-Long Video Understanding

arXiv · Preprint · 2026-08-07 (first submission) · Read version: 2608.07663v2

[Paper](https://arxiv.org/abs/2608.07663) · [PDF](https://arxiv.org/pdf/2608.07663v2) · [Project](https://choi-yeeun.github.io/MERIT)

Extracts event, dialogue, object and summary keys from 30-second captions and retrieves by maximum key similarity. It filters neighboring captions by the question and defers relation composition until query time.

**Mechanism.** Extracts event, dialogue, object and summary keys from 30-second captions, retrieves through maximum key similarity, filters neighboring captions by query and composes relations at query time.

**Training and preparation.** Uses fixed GPT-5-mini caption/key generation and Qwen3-VL-8B/GPT-5/Gemini-2.5-Pro solvers.

**Controlled comparison.** In Table 3, Qwen 8B without/with neighborhood filtering scores accuracy 48.0/54.2 and temporal hit 0.35/0.42. GPT-5 gives 70.0/71.2 and 0.40/0.56. Table 4 changes single-summary-key 49.4 to four-key 54.2.

**Evaluation protocol.** Generates 30-second captions at 1 fps. EgoLifeQA and VideoMME use ASR; LVBench uses visual inputs and removes dialogue keys. Neighborhood radius Δ counts segments.

**Benchmarks.** EgoLifeQA / LVBench 1549 questions / Video-MME Long 900 questions

**Metrics.** Multiple-choice QA accuracy, Hit Rate for ground-truth timestamps inside retrieved intervals, construction calls and tokens

**Comparison conditions.** Wider retrieved intervals can improve Hit Rate through coverage expansion. Assess localization precision separately, retaining dataset-specific ASR access and matching EgoLife cohorts/backbones for comparisons.

**Relevant sections.** §3.1–3.4, §4.1–4.4, Tables 3–6

### StreamMeCo: StreamMeCo: Long-Term Agent Memory Compression for Efficient Streaming Video Understanding

Findings ACL 2026 · 2026-07 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.findings-acl.647/) · [PDF](https://aclanthology.org/2026.findings-acl.647.pdf) · [Code](https://github.com/Celina-love-sweet/StreamMeCo)

Compresses isolated and connected textual memory nodes separately, then reallocates retrieval slots through temporal decay.

**Mechanism.** For isolated text, spherical KMeans clusters embeddings. Seed each cluster with its nearest-to-center node, then iteratively select the node maximizing its minimum distance to the selected set until retaining fraction α. For connected text, normalize summed entity edge weights to W′; normalize and invert summed pairwise text similarities to S′. Rank r=bW′+(1−b)S′ and retain fraction β. TMR multiplies each segment’s mean query similarity by exp[−λ(t−j)], allocates k retrieval slots proportionally, then ranks within segments. The paper sets a=.05, b=.1 and λ=.1.

**Training and preparation.** Compresses and retrieves an existing M3-Agent memory graph while keeping the task model fixed.

**Controlled comparison.** At 30% compression without TMR, robot accuracy changes by +0.4 percentage points and web accuracy by −0.9.

**Evaluation protocol.** Average three runs per experiment on two NVIDIA A100 GPUs with80GB each. M3-Bench-robot/web reuse M3-Agent memory graphs. Video-MME-Long replaces Gemini-1.5-Pro with Gemini-2.5-Pro while retaining the other M3-Agent settings. Interpret Table2 compression-component ablations separately from TMR and retain the source’s30% compression convention.

**Benchmarks.** M3-Bench-robot / web / Video-MME-Long

**Metrics.** Accuracy, textual-node compression ratio and retrieval latency

**Comparison conditions.** The headline 70% compression result includes TMR. The 1.87-fold retrieval speed concerns retrieval, with full-system costs measured separately. Figure 5 starts timing after query embedding and includes similarity, sorting and repeated graph queries per question. The 1.87× figure averages retrieval speedup across three datasets and excludes query embedding and answer generation.

**Relevant sections.** §4.2–4.3, §5.1/5.3 Table 2

### EGAgent: Agentic Very Long Video Understanding

ACL 2026 · Main conference · 2026-07 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.acl-long.2161/) · [PDF](https://aclanthology.org/2026.acl-long.2161.pdf) · [Code](https://github.com/facebookresearch/egagent)

Supports cross-day queries with timestamped entity-relation graphs. A planning agent reasons through graph, visual and speech-transcription tools.

**Mechanism.** Builds person/object/location nodes and interval-labeled relation edges, with planning over multiple evidence-search tools.

**Training and preparation.** Uses existing models to build and query the graph; distinguish backbone and modality configurations across experiments.

**Controlled comparison.** With GPT-4o, the same graph and 50 frames, BM25 transcript retrieval scores 39.4 and LLM search scores 44.6.

**Evaluation protocol.** Constructs candidates at 1 fps and retrieves 50 frames, combining graphs, frames and transcripts. Asterisks distinguish estimated token counts from measured counts.

**Benchmarks.** EgoLifeQA / Video-MME-Long

**Metrics.** Multiple-choice accuracy, question-type scores and mean tokens

**Comparison conditions.** Tool implementation and backbone changes contribute separately. Some baseline token counts are estimates.

**Relevant sections.** §3.1–3.3, §4 Tables 1–3

### EgoMemory: EgoMemory: Memory-Augmented Personalized Retrieval for Long-Context Egocentric Video

Findings ACL 2026 · 2026-07 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.findings-acl.362/) · [PDF](https://aclanthology.org/2026.findings-acl.362.pdf)

Builds object-attribute memory from personal history and retrieves target segments using reference frames and reflective intent descriptions.

**Mechanism.** Retrieves personal textual memory and combines it with visual anchors to generate a target description for similarity ranking.

**Training and preparation.** A single-stage training-free reflection prompt, with comparisons using the same GPT-4o backbone.

**Controlled comparison.** On the same task, full mR@1 is 23.19, distant-user memory substitution gives 14.11, and removing memory gives 18.04.

**Evaluation protocol.** Uses 245 videos, 45 participants and 165795 object annotations, with cross-user memory substitutions and scene distinctions.

**Benchmarks.** EgoMemory / EgoCVR / EgoLifeQA

**Metrics.** mR@1/2/3, Global/Local recall and QA accuracy reported separately

**Comparison conditions.** Mismatched memory performs below the memory-free setting here. Separate personalization and increased-context effects.

**Relevant sections.** §3.2.1–3.2.2, §4.1–4.2 Tables 1, 3–4

### MemDreamer: MemDreamer: Decoupling Perception and Reasoning for Long Video Understanding via Hierarchical Graph Memory and Agentic Retrieval Mechanism

arXiv · Preprint · 2026-06-05 (first submission) · Read version: 2606.07512v2

[Paper](https://arxiv.org/abs/2606.07512) · [PDF](https://arxiv.org/pdf/2606.07512v2) · [Project](https://aim-uofa.github.io/MemDreamer/)

Extracts macro-events through 10-minute windows, builds entity/micro-event graphs below and super-event/video-root hierarchies above, and lets the answerer navigate textual graphs through search and traversal.

**Mechanism.** Extracts macro-events with 10-minute windows, builds entity/micro-event graphs below and super-event/video-root hierarchies above, and retrieves through textual-graph navigation, search and traversal.

**Training and preparation.** Uses existing Gemini-3.1-Pro perception, multiple reasoners and Qwen3-Embedding, with at most 12 tool steps.

**Controlled comparison.** In Table 7 on LVBench, flat segments score 77.4, flat graphs 84.8, hierarchical segments 86.3 and hierarchical graphs 90.7. Table 8 gives embedding retrieval 70.5, full memory 78.9, agent search 80.2 and all tools 90.7.

**Evaluation protocol.** Perception uses original video without external transcripts, while answering uses text only. Control perception and reasoning backbones separately, reporting total costs apart from answering context.

**Benchmarks.** LVBench: 1549 questions/103 videos; LongVideoBench val: 1337 questions; Video-MME Long: 900 questions; EgoSchema

**Metrics.** QA accuracy, memory-structure/tool ablations, reasoning context and construction costs

**Comparison conditions.** Include perception and graph-construction costs alongside reasoning context. Whole-video roots and upper summaries need explicit availability rules for causal online use. AIME correlations across 8 models provide associations rather than causal attribution.

**Relevant sections.** §3.1–3.2, §4.1/4.3, Tables 5–8

### FlexMem: Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism

CVPR 2026 · Main conference · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.pdf) · [Code](https://github.com/city1517/FlexMem)

Separates contextual KV for encoding from locally salient KV for answering, compressing iteratively before historical retrieval. MemIndex uses selected layers, visual keys and the final question token for indexing.

**Mechanism.** Separates contextual KV for encoding and locally salient KV for answering, compressing iteratively before retrieval. MemIndex approximates re-encoding scores from selected layers, visual keys and the final question token. Equation 7 scores context using the sum of attention from the current token to historical context plus attention received from tokens in its clip. Equation 8 uses only the within-clip received attention for local saliency. Each layer retains KV by the respective scores, with separate compression ratios for context and stored memory.

**Training and preparation.** Keeps LLaVA-Video/OneVision task models fixed while fitting MemIndex linear layer weights to encoding-based retrieval targets. Defaults to 3 layers×5 visual index features and 8 frames/clip. Equation 3 combines the latest ns context memories with the current clip and optional long-term recall and question, producing local and context memories. Equation 9 ranks clips by summed deep-layer attention from question tokens to clip tokens and recalls na memories; the example uses layers from the third onward.

**Controlled comparison.** Table 5 LVB overall scores context-only 62.5, local-only 62.6 and dual 63.6; LVBench 49.9/49.7→51.0. Table 6's fast MemIndex gives LVBench 45.7 versus encoding 51.0, and MLVU 72.1 versus 72.4, so the 99.5% retention description is task-dependent. In Table 5 encoding-based reading, loading all Mbank versus memory reading gives LongVideoBench 59.8 versus 63.6 overall and LVBench 49.3 versus 51.0. With clip size 8/16/32, LongVideoBench overall is 63.6/63.4/61.7 and LVBench 51.0/50.1/49.3. These are separate design ablations, not a single cumulative sequence.

**Evaluation protocol.** Offline input samples 512 or 1024 frames with backbone-matched decoding budgets. OVO MemIndex 1 FPS and the original 64-frame setting have different observation inputs.

**Benchmarks.** TimeScope / LVBench / MLVU / VideoMME / LVB / OVO-Bench

**Metrics.** QA accuracy, KV/decoding tokens, index fitting/query latency and memory-bank size

**Comparison conditions.** Compression ratios and final 13K/7K decoding budgets describe different resources from full historical banks. MemIndex has fitting costs; offline encoding-based and unknown-query indexing settings retain separate speed/accuracy conditions.

**Relevant sections.** §3.2–3.3, §4.2–4.3, Tables 4–6

### MAGIC-Video: Bridging Modalities, Spanning Time: Structured Memory for Ultra-Long Agentic Video Reasoning

NeurIPS 2026 · 2026-05-08 (first submission) · Read version: 2605.08271v1

[Paper](https://neurips.cc/virtual/2026/poster/156072) · [PDF](https://arxiv.org/pdf/2605.08271v1) · [Code](https://github.com/lijiazheng0917/MAGIC-video)

Combines multigranularity captions, entities, triples and visual segments in an offline memory graph with six edge types, then uses cross-modal PPR retrieval and narrative-chain injection for multi-turn answers.

**Mechanism.** Builds an offline memory graph from multigranularity captions, entities, triples and visual segments with six edge types, then uses cross-modal PPR retrieval and narrative-chain injection for multi-turn answers.

**Training and preparation.** Training-free ASR, visual captioning and LLM preprocessing, with at most 5 online query turns and Qwen3.5-Flash reasoning.

**Controlled comparison.** Figure 3's independent-retrieval→graph→graph+narrative chain gives EgoLifeQA 56.0→64.4→67.6 and Ego-R1 57.3→61.3→64.7. Table 6 reduces turns 3.49→3.33 while text grows 1.78-fold and visual frames 13.6→51.0.

**Evaluation protocol.** Captions use 30-second, 3-minute, 10-minute and 1-hour scales. Report Ego multiple-choice accuracy separately from MM-Lifelong GPT-5 judgments, amortizing offline costs over the corpus.

**Benchmarks.** EgoLifeQA 500 questions and Ego-R1 50 questions share A1_JAKE's 51.9 hours; MM-Lifelong Month uses 623 questions and 105.6 hours

**Metrics.** QA accuracy, retrieval turns, retrieved text/visual volume, offline construction operations and online costs

**Comparison conditions.** Count total budgets alongside turn reductions. For offline graphs with query-time timestamp filters, trace the content available during summary construction to assess causal streaming access.

**Relevant sections.** §3.1–3.4, §4.1, §5.1/5.4, Figure 3 and Tables 5–6

### WorldMM: WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning

CVPR 2026 · Main conference · 2025-12-02 (first submission) · Read version: 2512.02425v2

[Paper](https://arxiv.org/abs/2512.02425) · [PDF](https://arxiv.org/pdf/2512.02425v2) · [Code](https://github.com/wgcyeo/WorldMM) · [Project](https://worldmm.github.io/)

Maintains multiscale episodic graphs, continually distilled semantic graphs and visual memory in parallel, with iterative selection of modality and temporal granularity.

**Mechanism.** Combines PPR graph retrieval and cross-scale reranking, retrieves visual evidence through embeddings or known timestamps, and updates semantic facts by resolving conflicts.

**Training and preparation.** Keeps the task answerer fixed; GPT-5-mini constructs memory, while GPT-5 or Qwen3-VL-8B retrieves and answers.

**Controlled comparison.** For GPT memory composition, E+S scores 66.8 and E+S+V 69.5. With the 8B model on LVBench, fixed/dynamic scales score 47.9/55.4.

**Evaluation protocol.** Multiple-choice evaluation. EgoLife episodic scales are 30 seconds, 3 minutes, 10 minutes and 1 hour. Memory-composition ablations use GPT; module-policy ablations use 8B.

**Benchmarks.** EgoLifeQA / Ego-R1 / HippoVlog / LVBench / Video-MME-long

**Metrics.** Accuracy and memory-retrieval temporal IoU, with query latency and offline construction costs reported separately

**Comparison conditions.** Track memory types, accessible information and total costs jointly. The difference between 69.5 and 61.1 is 8.4 percentage points.

**Relevant sections.** arXiv v2 §3.1–3.3, §4.1/4.3/4.7 Tables 2, 4

## Streaming perception, responses and historical evaluation

### LiveCue: LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant

arXiv · Preprint · 2026-11-30 (first submission) · Read version: 2611.40933v1

[Paper](https://arxiv.org/abs/2611.40933) · [PDF](https://arxiv.org/pdf/2611.40933v1) · [Project](https://mcg-nju.github.io/LiveCue)

Uses a fixed VLM to choose intent-conditioned interaction protocols and explicitly output silence or responses, tracking reported steps or cumulative counts and skipping the next inference tick after responding.

**Mechanism.** Selects intent-conditioned interaction protocols with a fixed VLM, explicitly emits silence/responses, tracks reported steps or cumulative counts, and skips the next inference tick after responding while receiving frames.

**Training and preparation.** Uses one textual protocol-selection call with fixed Qwen3.5/3.6/3.8 backbones. InteractionBench is held outside protocol design.

**Controlled comparison.** Table 5 fixes Qwen3.8-27B: no-state/all-task-state/protocol-specific-state Overall is 52.6/53.0/54.2. Adding state to every task changes CRR 37.9→29.2.

**Evaluation protocol.** Uses native causal video-time scoring. Qwen3.5-35B-A3B judges content under each benchmark rubric; Overall aggregates six heterogeneous metrics.

**Benchmarks.** 3859 items across 6 benchmarks: ProactiveVideoQA / OVO-Timing / OmniMMI-PA / ViSpeak / InteractionBench / OmniStar-RNG

**Metrics.** Coverage, extra responses per 100 target windows, adjacent-window coverage, longest response streak, and native content/timing scores

**Comparison conditions.** Content scores on jointly answered windows measure a conditional cohort; report overall coverage separately. Protocols derive from existing task definitions, and new-task transfer needs separate evaluation. Tick skipping affects timing and costs.

**Relevant sections.** §3.1–3.2, §4.1–4.3, §5.1/5.3 and Tables 1/2/5

### StreamRecall / EviStream: Recalling the Past to Answer the Present: Context-Aware Multi-Evidence Reasoning for Streaming Video Question Answering

arXiv · Preprint · 2026-11-25 (first submission) · Read version: 2611.34545v1

[Paper](https://arxiv.org/abs/2611.34545) · [PDF](https://arxiv.org/pdf/2611.34545v1)

Builds multi-evidence tasks with natural query triggers and 1–8 historical segments. EviStream combines semantic boundaries, history coverage, facility-location selection and merging, writing 7 visual tokens per frame.

**Mechanism.** Constructs tasks at natural query times with 1–8 historical evidence segments. EviStream combines semantic boundaries, history coverage, facility-location selection and merging, writing 7 visual tokens per frame.

**Training and preparation.** Uses fixed Qwen3-VL-8B and related models. The benchmark contains 462 videos, 136 hours and 4983 questions from EPIC-KITCHENS/Assembly101/Ego4D validation data.

**Controlled comparison.** Table 3 scores 43.52 full, 40.27 without historical coverage, 41.77 without the selector and 42.02 without merging. Table 4 changes Qwen3-VL native 41.20→43.52, TTFT 0.757→0.054 s and peak 19.88→16.99 GiB.

**Evaluation protocol.** Uses 1 fps and query-unknown causal encoding with irreversible eviction. Offline inputs use 128 uniform frames while streaming processes the complete observed prefix, yielding different observation volumes.

**Benchmarks.** StreamRecall: 8 graph-reasoning patterns; single-choice, multiple-choice and open questions

**Metrics.** Multiple-choice set exact match; duration error≤15%; open-answer scores 0–5 with≥4 correct; evidence cascades, peak memory and TTFT separately reported

**Comparison conditions.** A 7/196 per-frame writing budget limits the write rate; cumulative history KV and end-to-end savings are separate quantities. Keep Table 2 native 40.2 distinct from Table 4's 41.20.

**Relevant sections.** StreamRecall/Data Construction, EviStream method, Experiments, Tables 2–4 and appendix KV Budget

### EOV-Bench: EOV-Bench: An Evidence-Oriented Benchmark for Long-Horizon Streaming Video Understanding

arXiv · Preprint · 2026-11-22 (first submission) · Read version: 2611.38004v1

[Paper](https://arxiv.org/abs/2611.38004) · [PDF](https://arxiv.org/pdf/2611.38004v1)

Constructs 4337 open questions around evidence dependencies to evaluate current, historical and joint capabilities. AsyncMemFlow processes completed one-minute blocks in the background, routing queries to recent frames or completed memory maps.

**Mechanism.** Builds 4337 open questions from evidence dependencies. AsyncMemFlow describes completed one-minute blocks in the background, maintaining hierarchical Memory Maps and routing queries to recent frames or completed memory.

**Training and preparation.** Training-free with separate 8B describer/answerer models. Description uses 30 frames/minute or 0.5 FPS; recent branches use five 1 FPS frames, while memory branches add 0.2 FPS uncovered recent frames. Inputs are locked at question arrival.

**Controlled comparison.** Table 3 fixes local 8B description/answering: Map disabled→enabled changes 30-second scores 44.53→49.87 and 8-minute scores 26.28→41.02. Table 4 matches OASIS memory/answerer, changing Top 5 RAG 32.17→direct reading 36.66.

**Evaluation protocol.** Video continues at 8 FPS with unknown questions and causal access. Seven delays run independently without earlier-question memory; the first five share 1217 questions. Answers use≤5 words or REJECT, with text-judge scores 0/0.5/1.

**Benchmarks.** EOV-Bench; transfer to OVO-Bench / StreamArena

**Metrics.** 0–100 partial-credit scores, subtype macro-averages, same-question retention, online answer latency and background throughput/memory lag

**Comparison conditions.** Background models trade computation for answer latency; 1.31 seconds excludes full preparation. Earliest-event compression was available but untriggered in this benchmark. The 16/32-minute settings use different eligible cohorts; same-cohort retention requires matched questions.

**Relevant sections.** §3.4–3.5, §4.1–4.2, §5, Tables 1–4

### BLIP-Live: BLIP-Live: Balancing Timeliness & Firing Precision in Proactive Streaming Video Agents

arXiv · Preprint · 2026-11-16 (first submission) · Read version: 2611.21553v1

[Paper](https://arxiv.org/abs/2611.21553) · [PDF](https://arxiv.org/pdf/2611.21553v1)

Human-verifies content/timing data and adds response precision through PAUC-F. It searches harnesses for a fixed model and separately trains Response/Silence/Hold objectives to reduce repeated event responses.

**Mechanism.** Human-verifies content/timing data and adds response precision through PAUC-F. Fixed-model harness search and Response/Silence/Hold SFT are separate approaches to reducing repeated event responses.

**Training and preparation.** Uses 177789 videos and 784944 responses. Harness selection evaluates 10 rounds×10 candidates per backbone; SFT-trained Gemma/Qwen models are separate from fixed-model harnesses.

**Controlled comparison.** Table 13's BLIP-Live-Gemma full WEB/EGO scores 56.5/43.8 fall to 32.9/24.4 without Hold and 0/0 without loss masking. Table 12's fixed harness changes 43.4/36.0→36.8/14.1 without memory.

**Evaluation protocol.** Uses 1 Hz, 3 frames for fixed harnesses and 32 for SFT, with textual memory m1. The first valid response per target window enters precision's numerator; all utterances enter its denominator. Four test sets are excluded from harness selection.

**Benchmarks.** ProactiveVideoQA / ESTP-Bench / StreamingBench-PO/PO-I / OVO-CRR

**Metrics.** PAUC-F is the harmonic mean of PAUC and firing precision; separately report original PAUC, ESTP-F1, timing accuracy, utterances and coverage

**Comparison conditions.** PAUC-F inherits PAUC's R and a 0.25 baseline for silence. Table 5 still gives 0.4095 for answering 1/100 targets, so report coverage alongside this score. Human preference uses 10 people and 20 samples.

**Relevant sections.** §3, §4.2–4.3, §5.1–5.2, §6 and Tables 5/11–14

### MemInStream: MemInStream: Memorizing or Merely Recognizing? Rethinking Streaming Video Memory Evaluation

arXiv · Preprint · 2026-11-11 (first submission) · Read version: 2611.15640v1

[Paper](https://arxiv.org/abs/2611.15640) · [PDF](https://arxiv.org/pdf/2611.15640v1) · [Code](https://github.com/HKUST-LongGroup/MemInStream) · [Project](https://hkust-longgroup.github.io/MemInStream) · [Dataset](https://huggingface.co/datasets/zizi32/MemInStream)

Checks evidence answerability, then removes questions answerable through text alone or post-evidence observations, separating understanding, memory and recent-observation effects.

**Mechanism.** Jointly annotates evidence intervals, query times and 17 tasks, filtering for evidence-based answerability and evidence-free failure agreed upon by two models.

**Training and preparation.** Provides evaluation data and protocols for memory assessment.

**Controlled comparison.** Changing the FluxMem backbone moves episodic retrieval from 9.5 to 28.2. Additional frames have task-dependent effects.

**Evaluation protocol.** Contains 3799 questions across 4 groups and 17 tasks, with 4 fps automatic validation. Both models must answer evidence-only inputs correctly and text-only/post-EI inputs incorrectly; contextual questions also replace dialogue.

**Benchmarks.** MemInStream

**Metrics.** Strict answer-set exact match, task macro-averages, recent-window evidence overlap and historical-distance strata

**Comparison conditions.** The necessity filter is relative to its validation models. Table 2 gives StreamForest 45.1% for state tracking and Response-G1 (Qwen3) 54.9%, while the prose gives StreamForest 37.06%. StreamForest scores 41.7% for multi-evidence integration. Category averages are macro-averages over tasks; retain the source discrepancy.

**Relevant sections.** §4.3–4.4, §5.1–5.4 Table 2/Fig.4

### StreamAgent: Towards Anticipatory Agents for Streaming Video Understanding

Findings EMNLP 2026 · 2026-10 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.findings-emnlp.65/) · [PDF](https://aclanthology.org/2026.findings-emnlp.65.pdf)

Predicts when and where future evidence will occur, using CPU long-term KV storage and selective GPU recall for streaming waiting or answering.

**Mechanism.** Performs continuous chunk prefill and KV offloading, selectively returning relevant layers/cache entries to the GPU at query time.

**Training and preparation.** Uses a 3B planning module and a 7B fine-grained interaction module, with implementation configurations specified in the paper.

**Controlled comparison.** Without subtitles, Table 3 reports 67.2/57.9/62.9/50.6 for StreamAgent-7B on MLVU/LongVideoBench/VideoMME overall/long at 1 fps. Offline Qwen2.5-VL-7B reports 66.9/61.5/63.2/50.4. The paper also ablates memory, planning and tools separately; overall OVO score is 49.4.

**Evaluation protocol.** Uses 224×224 inputs at 1 fps on an A800-80 GB with FP16, triggering responses after sufficient evidence arrives.

**Benchmarks.** OVO-Bench / StreamingBench / OVBench

**Metrics.** Real-time perception, retrospective reasoning, proactive responses, cache use and latency

**Comparison conditions.** Table 3 mixes offline and online models with different information access. Compare available history and waiting time separately. The paper uses a 3B planner and 7B interaction model, with 224×224 frames at 1 fps.

**Relevant sections.** §3.1–3.2, §4.1–4.3 Table 1/Fig.5

### PaSBench-Video: PaSBench-Video: A Streaming Video Benchmark for Proactive Safety Warning

EMNLP 2026 · 2026-10 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.emnlp-main.1881/) · [PDF](https://aclanthology.org/2026.emnlp-main.1881.pdf) · [Dataset](https://huggingface.co/datasets/beingbetter11643/PaSBench-Video)

Defines an early-warning window between first actionable risk r and unavoidable-accident time a, distinguishing any alert, first timely alert, correct risk attribution and risk-free false alarms.

**Mechanism.** Defines an early-warning window from first actionable risk r to unavoidable-accident time a, distinguishing any alert, first timely alert, correct risk attribution and risk-free false alarms.

**Training and preparation.** An evaluation benchmark with 740 videos: 481 risky and 259 risk-free. Includes 79 synthetic medical/industrial risk videos.

**Controlled comparison.** On the same real-video subset, mean Any-Det is 44.3, First-Hit 17.2 and First-Act 9.0, reflecting increasingly strict first-alert criteria.

**Evaluation protocol.** Uses 3-second windows and 0.3-second strides with current/past inputs only. Default τ=1 second gives eligible window [r, a−τ]. Risk-free thresholds use K=1/5/10 alerts.

**Benchmarks.** PaSBench-Video: driving, daily activities, medicine and industry

**Metrics.** Any-Det / Any-Hit / First-Hit / First-Act and video-level false-alarm rates

**Comparison conditions.** Risk-free controls are real videos, with incomplete matched medical/industrial coverage. Separate synthetic risks from real daily scenes and benchmark warning scores from deployment-level safety claims.

**Relevant sections.** §3, §4.1, main table and real-subset experiments

### video-SALMONN-S: video-SALMONN S: Memory-Enhanced Streaming Audio-Visual LLM

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/sun26s.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26s/sun26s.pdf) · [Code](https://github.com/bytedance/SALMONN/tree/video-salmonn-S)

Updates fast visual weights through current reconstruction and cross-block prediction, then prunes by similarity for fixed multimodal memory. It selects question/modality-specific answer KV while audio bypasses TTTMEM.

**Mechanism.** TTTMEM updates fast visual weights through current reconstruction and cross-block prediction, then prunes by similarity for fixed multimodal memory. Answer KV is selected by question/modality, while audio bypasses TTTMEM.

**Training and preparation.** Qwen3-VL-8B, Whisper-Large-v3 and an audio Q-Former, with LoRA rank 128. Stage 1 uses 4 FPS and up to 1024 frames for 3 epochs, taking about 48 hours on 32×H800; stage 2 expands to 2048 frames for 1 epoch, taking about 16 hours. Stage 2 freezes TTT projections while retaining online fast-weight updates.

**Controlled comparison.** Table 1 uses the same Qwen3-VL backbone and training data: ELViM is 43.9 without reading, versus 38.5 for similarity merging, 38.2 for PEMF and 32.5 for video-SALMONN 2+. Interpret reading at 46.7 with its 32K-memory/8K-reading setting. Table 3 reports 42.3 for TTT-video, 43.6 for TTTMEM stage 1 and 43.9 for stage 2.

**Evaluation protocol.** ELViM presents a target tutorial, inserts at least 30 minutes of other videos, then replays the target and asks before the next action. Gemini-2.5-Pro and Qwen3-VL-8B screen prefix/full-video answerability. Inference defaults to 1 FPS, with 4 FPS for the Video-MME partition shorter than 2 minutes. Base 16K memory includes 1K immediate-perception tokens; reading uses 32K memory and 8K chunks, retaining text/timestamps.

**Benchmarks.** ELViM / LVBench / VideoMME-Long / VideoEvalPro

**Metrics.** Multiple-choice accuracy, evidence-to-query distance curves, peak memory and processing/answering time

**Comparison conditions.** 16K/32K measure multimodal memory; text and timestamps are added after dropping. Count full text/KV separately. ELViM's replayed-video next-step questions and predictions about unseen futures define different tasks.

**Relevant sections.** §3.1–3.3, §4, §5.1–5.3, §6.2, Table 3

### RPM: Memory as Dynamics: Learning Reliability-Guided Predictive Models for Online Video Perception

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/kim26by.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/kim26by/kim26by.pdf) · [Code](https://github.com/minwookim01/memory-as-dynamics)

Predicts subsequent latent features from SAM2.1 tracklets using state-space dynamics, gates dense-prompt injection through confidence and aligned feature consistency, and spatially anchors reliable target locations.

**Mechanism.** Predicts subsequent latent features from SAM2.1 tracklets with state-space dynamics, gates dense-prompt injection by confidence/aligned-feature consistency, and spatially anchors reliable targets.

**Training and preparation.** Keeps the SAM2.1 backbone fixed and trains RPM for 50 epochs on 8-frame tracklets from SA-V/MOSE/YouTube-VOS, supervising latent MSE and future-mask BCE/Dice.

**Controlled comparison.** Table 2 LaSOT gives SAM2.1 AUC 66.0 at 278.25 ms/frame, ungated RPM 70.5 at 340.05 ms, and gated 74.5 at 280.54 ms. Table 4 reliable anchoring 74.5 exceeds latest-frame 73.8.

**Evaluation protocol.** Computes prediction consistency when qiou falls below a threshold, injecting when dfeature is low. Common object-centered crops separate displacement from feature inconsistency.

**Benchmarks.** LaSOT / TrackingNet and related online single-object tracking

**Metrics.** Tracking-success AUC, P/Pnorm, post-occlusion IoU and per-frame latency, with tracking separated from video-QA accuracy

**Comparison conditions.** Predictive prompts enter the decoder while base memory updates remain observation-driven. Weak observations plus consistent predictions define a trigger condition. Selective computation affects speed; RPM adds trained modules to the existing backbone.

**Relevant sections.** §3.2–3.5, §4, Tables 2–4, Appendix A training

### DirectMe / UCS-Bench: Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/wang26je.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26je/wang26je.pdf) · [Code](https://github.com/cocowy1/UCS-Bench)

Tests repeated spatial queries as user position/orientation changes. DirectMe incrementally builds a world-coordinate graph from depth/pose, tracking and captions, then renders current egocentric relations and retrieves minimal subgraphs/frames.

**Mechanism.** UCS-Bench repeatedly queries spatial states as user position/orientation changes. DirectMe incrementally builds world-coordinate graphs from depth/pose, tracking and captions, then renders egocentric relations and retrieves minimal evidence.

**Training and preparation.** Uses fixed answering models on 532 videos and 8114 questions, with 1 FPS DepthAnything3, GroundingDINO, SAM2 and MLLM captions constructing geometric/semantic memory.

**Controlled comparison.** Table 5 fixes Qwen3-VL-8B: original 44.0, descriptions-only 44.5, graph-only 50.2 and both 50.5, with most improvement associated with explicit spatial graphs.

**Evaluation protocol.** Defaults to strict_causal; object first_seen_timestamp and graph retrieval constrain visibility. Pose lookup selects the latest time≤query, otherwise the earliest pose. Original-frame fallback permits idx/fps≤tq+.5 seconds, defining a timestamp tolerance.

**Benchmarks.** UCS-Bench, eight subtypes and four spatial capabilities

**Metrics.** Spatial-QA subtype/overall scores, repeated-query consistency and evidence age, with geometric-pipeline costs separately reported

**Comparison conditions.** strict_causal filtering has a pose fallback: queries earlier than the timeline can select the earliest pose. Causal interpretation depends on this timestamp condition, depth inputs and map availability. Track full-history growth separately from retrieved subgraph size.

**Relevant sections.** §3.1–3.2, §4.1–4.3, §5.4, Table 5; pose_lookup.py, scene_graph.py, depth_anything3.py, eval_ucsbench.py; body §4.2/5.4

### TRACE: TRACE: Temporal Audit and Condition-aware Evaluation of Streaming Video Understanding

arXiv · Preprint · 2026-09-25 (first submission) · Read version: 2609.30670v1

[Paper](https://arxiv.org/abs/2609.30670) · [PDF](https://arxiv.org/pdf/2609.30670v1) · [Code](https://github.com/om-ai-lab/trace-bench)

Records legal evidence times, actual input and history processing, response triggers and run completion, interpreting streaming scores under their execution conditions.

**Mechanism.** A causal Core controls delivery while Adapters record state, replay, outputs and failures. Proactive scoring separates legal windows, first-token timing and content.

**Training and preparation.** An evaluation framework and temporal audit, grouping 8 configurations as native, non-native prefix adaptations and complete systems.

**Controlled comparison.** Two configurations with QA accuracy of 65.19/65.07% have completion rates of 93.88/100% and total outputs of 146064/42206.

**Evaluation protocol.** Causal real-time delivery at 1 fps. QA TTFT/completion latency starts at question arrival and includes subsequent history reconstruction; proactive tasks use independent target windows.

**Benchmarks.** TRACE: 517 videos and 1240 records, including 833 QA records

**Metrics.** QA correctness, invalid outputs and completion; proactive content, delay, false/missed alarms; input-image and output-token workloads

**Comparison conditions.** Retain failures in denominators. Proactive latency is conditional on responding windows, while missed-response rates require separate reporting.

**Relevant sections.** §3.1–3.2, §5.1–5.3, §6.1–6.2 Tables 3–5

### TRACE-Emotion: Emotion Understanding in Streaming Video with Trajectory-Aware Reliability

EMNLP 2026 · 2026-08-27 (first submission) · Read version: 2608.26786v2

[Paper](https://aclanthology.org/2026.emnlp-main.554/) · [PDF](https://arxiv.org/pdf/2608.26786v2) · [Code](https://github.com/APTX574/Trace/tree/314334f2ced3d4d237fda59d5a125dba251653e9)

Forms belief trajectories from fast audio prefixes, then uses risk/benefit prediction heads to choose commitment, waiting or slower multimodal reinterpretation.

**Mechanism.** Builds belief trajectories from fast audio prefixes, with risk/benefit heads choosing commitment, waiting or slower multimodal reinterpretation.

**Training and preparation.** Qwen2.5-Omni-3B receives prefix-wise supervision with a 7B slow path. Trajectories track confidence, entropy, switches and stability; predictions leave subsequent prefixes unchanged.

**Controlled comparison.** StreamMER main-table W-F1 scores are 59.87 online, 70.18 with full reinterpretation and 69.47 for TRACE, with slow-path calls of 100% versus 55.58%. Table 3's learned-routing accuracy/calls are separately 68.83/55.71%.

**Evaluation protocol.** The slow visual path uses 2 fps. Distinguish fast audio prefixes from the slow path's richer context and evaluate router domain transfer separately.

**Benchmarks.** StreamMER: 8111 training and 815 test utterances; separate offline MELD/MER2024

**Metrics.** Main-table W-F1, ablation accuracy/Macro-F1 and reinterpretation-call proportions reported separately

**Comparison conditions.** MELD and MER2024 tests are offline. Audit prefix availability for each slow-path audio/text/history input when evaluating causal online access. The pinned online script defaults to incremental decisions using p_reinterpret/(p_reinterpret+p_commit) ≥ τ, while full_trajectory scores all prefixes before routing. The literal three-way argmax is a separate option. Reinterpretation invokes the slow path after the full clip arrives; offline operating points do not establish incremental latency.

**Relevant sections.** §3.1–3.4, §4.1/4.4–4.5 and Tables 1–3

### StreamingEval: StreamingEval: A Unified Evaluation Framework towards Realistic Streaming Video Understanding

Findings of ACL 2026 · 2026-07 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.findings-acl.295/) · [PDF](https://aclanthology.org/2026.findings-acl.295.pdf) · [Code](https://github.com/wwgTang-111/StreamingEval1)

Runs asynchronous frame delivery, encoding/memory updates and response processes, comparing FIFO-adapted offline models with native online mechanisms under byte-level history budgets.

**Mechanism.** Runs asynchronous frame delivery, encoding/memory updates and responses, comparing FIFO-adapted offline models with native online updates under byte-level history budgets.

**Training and preparation.** An evaluation framework that counts visual representations and their KV as history storage, with parameter counts entering a separate composite resource term.

**Controlled comparison.** Under Table1 protocol,Qwen3-VL/Flash-VStream score58.00/33.15 OVO accuracy and2.21/2.34 StreamingScore,with8/8 MaxFPS,0.50/0.35GB historical Mem and0.20/0.12-second TTFT. Fix accuracy scale,parameter-count units and deployment weights for comparisons.

**Evaluation protocol.** Causal delivery at1fps; offline models use FIFO and online models retain native updates. Historical budgets count projected visual-cache bytes and their visual-KV bytes. Wall-clock TTFT runs from query arrival to first token; memory is read at t1 after query encoding. Fix query time t0 and the visible-frame cutoff for comparisons. Main tables use MCQ; appendix E2E tests use open generation.

**Benchmarks.** OVO-Bench / StreamingBench

**Metrics.** MaxFPS is the highest input rate sustaining a stable frame queue; TTFT is measured in seconds and historical Mem in GB. StreamingScore weights MaxFPS,accuracy,TTFT and Mem·ln(Params); report weights,units and all four components together.

**Comparison conditions.** Composite scores depend on deployment weights and units. Report TTFT separately from full-answer latency, and audit the t0 question-arrival/t1 snapshot-read interface.

**Relevant sections.** §3.2–3.4, §4.1/4.3–4.4; Appendix Table 4

### SceneBench / Scene-RAG: Seeing the Scene Matters: Revealing Forgetting in Video Understanding Models with a Scene-Aware Long-Video Benchmark

CVPR 2026 · Main conference · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Seeing_the_Scene_Matters_Revealing_Forgetting_in_Video_Understanding_Models_CVPR_2026_paper.pdf)

Requires complete scene evidence spanning minutes. Scene-RAG segments with TV-L1, stores InternVideo2 visual features and audio captions, and uses Qwen3-14B clue decomposition to retrieve scenes for MLLM answering.

**Mechanism.** SceneBench requires complete scene evidence spanning minutes. Scene-RAG smooths raw similarities with TV-L1, takes consecutive runs at or above μ+ασ in the denoised sequence and discards segments shorter than Lmin. InternVideo2 encodes visuals; Qwen-Audio2 transcribes and captions speech, ambient sound and music. Qwen3-14B decomposes the query into clues to retrieve scenes for the MLLM.

**Training and preparation.** The benchmark has 2485 videos, 8903 questions and mean duration 1978 seconds. Uses pretrained retrieval weights on one H800, TV-L1 λ1.5, minimum 3-second segments and top 10. Equation 1 smooths similarity using 0.5Σ(xt−st)²+λΣ|xt−xt−1|. Consecutive runs above μx+ασx form candidate scenes.

**Controlled comparison.** Table 5 LongVA SceneBench progresses 53.3→visual 53.5→audio 54.0→tiling 54.4; LLaVA-Video MLVU progresses 70.8→71.2→73.4→74.1.

**Evaluation protocol.** Mixes retrieved/uniform frames at a.5 ratio, retaining each model's recommended length/resolution. Control task difficulty and observation volume separately across models. Table 2 lists 16 open-source and 3 proprietary model rows; Section 5.1 describes the 16-MLLM comparison. The Stage-2 InternVideo2 retriever uses 4 input frames; answer-model input budgets are model-specific. Scene tiling uses lambda=1.5, minimum segment length 3 s and top-10 retrieval. The paper uses one H800 80GB GPU for experiments.

**Benchmarks.** SceneBench six tasks / MLVU / VideoMME

**Metrics.** Multitask accuracy, evidence-span groups, audio/tiling ablations and background construction/retrieval costs

**Comparison conditions.** Reported memory decline concerns offline context/evidence-distance behavior. Strict unknown-query streaming retention requires separate tests. Audio and Qwen3-14B planning add access/costs; Table 4 lists LongVA + Scene-RAG at Overall 63.4, Avg 62.4 and Gain +11.0; the gain matches Avg minus the 51.4 baseline. Long-LLaVA lists 64.8/63.8/+11.8 against 52.0. LLaVA-OneVision 50.6 minus 43.0 gives 7.6, while the table lists +8.6. Retain these source differences and use Table 5 for component ablations. SceneQA requires clues spanning at least two minutes. Table 1 reports question-to-answer distance of 262 s on average (SD 310 s), versus mean video duration of 1,978 s.

**Relevant sections.** §3.1–3.3, §4.1, §5.1–5.3, Table 5

### Response-G1: Response-G1: Explicit Scene Graph Modeling for Proactive Streaming Video Understanding

ACL 2026 · 2026-05-08 (first submission) · Read version: 2605.07575v2

[Paper](https://aclanthology.org/2026.acl-long.2042/) · [PDF](https://arxiv.org/pdf/2605.07575v2) · [Code](https://github.com/kadmkbl/Response-G1/tree/5af0abe438155d33aba69ca59f25b8b3ea9b81d7)

Generates question-guided segment scene graphs, retrieves cosine top-K matches from mean-pooled linearized embeddings against a question-conditioned graph, and uses timestamped graph evidence for frame-level silence or answering.

**Mechanism.** Generates question-guided segment scene graphs, retrieves cosine top-K matches from mean-pooled linearized embeddings, and uses timestamped graph evidence for frame-level silence/answering.

**Training and preparation.** An inference framework using fixed Qwen3-VL-8B, generating scene graphs and answers online on A100-80 GB with FP16.

**Controlled comparison.** In Table 3, removing/using retrieval gives OVO-CRR 55.4/61.7 and StreamingBench-PO 36.8/44.0. Removing timestamps gives PO 43.6. Table 4 gives unguided/question-guided PO 38.8/44.0.

**Evaluation protocol.** OVO uses 1 fps; StreamingBench uses 1/0.5/0.2 fps by length. Retrieval uses graphs available at or before t, varying top-K by task.

**Benchmarks.** OVO-Bench / StreamingBench, with proactive/passive subtasks separated

**Metrics.** Proactive-response task scores and passive QA reported separately, including additional graph-generation/retrieval costs

**Comparison conditions.** Retrieval compares linearized text embeddings. The answering formula still supplies the complete observed prefix; fixed memory and total-call budgets require separate measurements. Relate centered-at-t segment wording to causal prefix inputs.

**Relevant sections.** §3.1–3.4, §4.1 and Tables 3–4/Figure 3

### SPOT-Bench: Don't Pause! Every prediction matters in a streaming video

NeurIPS 2026 · 2026-04-27 (first submission) · Read version: 2604.24317v2

[Paper](https://neurips.cc/virtual/2026/poster/139366) · [PDF](https://arxiv.org/pdf/2604.24317v2) · [Code](https://github.com/dibschat/SPOT-Bench) · [Project](https://dibschat.github.io/SPOT-Bench) · [Dataset](https://huggingface.co/datasets/cvml-nus/spot-bench)

Matches semantically correct, temporally valid responses throughout complete videos, with one match per ground-truth slot. Ctrl-SPOT uses response state, short/long-term KV and idle summaries to reduce repetition.

**Mechanism.** Matches semantically correct and temporally valid responses across complete videos once per ground-truth slot. Ctrl-SPOT uses response state, short/long-term KV and idle summaries to reduce repetition.

**Training and preparation.** A training-free controller and benchmark with 940 videos across six detection/interaction/intervention tasks. Author v2 renames the earlier AsynKV to Ctrl-SPOT.

**Controlled comparison.** In Table 7 on the same H100, short-term KV gives ABD/PNR T-F1 of 19.1/17.6 at 0.22 s; adding long-term KV gives 21.9/19.0 at 0.46 s; summaries give 22.6/19.5 at 0.51 s.

**Evaluation protocol.** Evaluates complete streams at 1 Hz with model inputs at 2 fps. Greedy matching permits one response per slot; duplicate/out-of-window outputs are FP. Queries expire after two minutes; short-term cache is on GPU and long-term on CPU.

**Benchmarks.** SPOT-Bench: ABD / PNR / SQA / SPG / SI / UI

**Metrics.** T-score@K, T-F1@K, false/missed alarms, GFLOPs per video-second and wall-clock response latency

**Comparison conditions.** Timeliness measures video-time alignment, while wall-clock latency measures runtime. Ground-truth-window first-match sweeps suppress false alarms and assess perception; whole-video T-F1 retains the full output stream. Summaries add computation.

**Relevant sections.** §4, Timeliness-F1, §5, §6.1–6.2, Tables 5–7

### ThinkStream: Thinking in Streaming Video

arXiv · Preprint · 2026-03-13 (first submission) · Read version: 2603.12938v1

[Paper](https://arxiv.org/abs/2603.12938) · [PDF](https://arxiv.org/pdf/2603.12938v1) · [Code](https://github.com/johncaged/ThinkStream)

Generates reasoning incrementally as video chunks arrive, choosing silence or answering while retaining reasoning tokens and progressively evicting old visual KV.

**Mechanism.** Uses Watch–Think–Speak with recent visual KV and long-term textual KV, accelerating decoding and eviction through CUDA Graph.

**Training and preparation.** Cold-start training followed by GRPO, combining answer, format and linearly decaying response-time rewards while observing only the current prefix.

**Controlled comparison.** Mean memory scores for no-memory/cold-start/RLVR are 56.9/60.5/64.8. Budgets of 20/30 tokens yield latencies of 380/505 ms.

**Evaluation protocol.** Defaults to a 20-second visual window and 20 reasoning tokens per second, with 3B ablations. Response-time rewards use tolerance window w and penalize both early and late answers.

**Benchmarks.** StreamingBench / OVO-Bench; separate offline tests on Video-MME and LongVideoBench

**Metrics.** QA accuracy, response timing, per-step latency, decoding throughput and visual/textual KV sizes

**Comparison conditions.** Separate algorithmic compression from backend acceleration. Retained reasoning tokens contribute a growing term to total context.

**Relevant sections.** §3.2, §4.1–4.3, §6.2–6.3 Tables 4–6; Eq. (3/7)

### StreamGaze: StreamGaze: Gaze-Guided Temporal Reasoning and Proactive Understanding in Streaming Videos

NeurIPS 2026 · 2025-12-01 (first submission) · Read version: 2512.01707v4

[Paper](https://nips.cc/virtual/2026/poster/139777) · [PDF](https://arxiv.org/pdf/2512.01707v4) · [Code](https://github.com/daeunni/StreamGaze) · [Project](https://streamgaze.github.io/) · [Dataset](https://huggingface.co/datasets/daeunni/StreamGaze)

Aligns gaze trajectories with egocentric video to construct ten historical, current and proactive-reminder task types, testing gaze contributions to temporal understanding.

**Mechanism.** Aligns gaze trajectories and egocentric video across ten historical, current and proactive-reminder task types to evaluate gaze contributions to temporal understanding.

**Training and preparation.** A benchmark with 285 videos and 8521 questions, using I-DT gaze extraction and task generation.

**Controlled comparison.** In Table 3 with Qwen2.5-VL fixed, mean scores are 0.446 without gaze, 0.429 with textual or visual prompts, and 0.454 with salience maps, demonstrating input-dependent effects.

**Evaluation protocol.** History is visible over [0,tq], with a 60-second current window. Proactive inputs include observations up to the current time. Green points, red field-of-view circles and textual prompts are evaluated in separate native/replay settings.

**Benchmarks.** StreamGaze: 4 historical, 4 current and 2 proactive tasks

**Metrics.** Historical/current option exact match, proactive repeated-trigger Yes/No accuracy and supplemental recall

**Comparison conditions.** Proactive tasks score timestamp-wise Yes/No accuracy. First-alert latency and continuous whole-video T-F1 measure different outcomes. Separate native streaming from causal offline replay.

**Relevant sections.** §4.1–4.2, §5.1–5.3, Tables 3–5

## Collaborative agents and parallel evidence gathering

### BiFocal: BiFocal: Self-Evolving Local-Global Memory Agents for Long-Video Reasoning

arXiv · Preprint · 2026-11-29 (first submission) · Read version: 2611.39242v1

[Paper](https://arxiv.org/abs/2611.39242) · [PDF](https://arxiv.org/pdf/2611.39242v1)

Readers retain branch-level evidence and versions; a harness constructs a cross-question global timeline from their observations. A shared-backbone orchestrator uses USE/REVIEW/SUBMIT tools with separate role-specific LoRAs.

**Mechanism.** Readers retain branch-specific evidence/versions, while a harness builds a cross-question global timeline from observations. A shared-backbone orchestrator checks sources, citations and stored frames with USE/REVIEW/SUBMIT and separate role LoRAs.

**Training and preparation.** Qwen3-VL-8B trains on MLVU dev for 3 rounds, each with 300 two-question video groups and 4 rollouts, alternating orchestrator/Reader updates. Rewards combine correctness and role-specific resource costs; grounding/reuse are diagnostics.

**Controlled comparison.** Table 2 B2 fixed prompts→full changes LVBench 56.2→59.4, VideoMME 66.2→73.2, MLVU-test 69.4→77.2 and LVB 61.9→64.9. The latter's 95% interval is[-0.4,+6.1]. LVBench mean calls fall 8.07→6.46.

**Evaluation protocol.** B1/B2/B3 use common harness budgets of 10/20/40 calls and 128/256/512 frames, ≤32 frames/read and a 768-pixel long edge. Uses three seeds and video-cluster interval envelopes; report Q1/Q2+ separately.

**Benchmarks.** LVBench / VideoMME / MLVU-test / LongVideoBench

**Metrics.** Benchmark accuracy, paired differences/intervals, per-question calls/frames/tokens/time and unsupported-citation rates

**Comparison conditions.** Questions follow release order within each video with retained memory. Cold-start questions are a separate setting. Displaying 12 representative chapters leaves the append-only archive's total size open. Some shared-adapter comparisons have intervals crossing zero.

**Relevant sections.** §3.1–3.3, §4.1–4.5, Tables 2–3 and interval definitions

### ParaVT: ParaVT: Taming the Tool Prior Paradox for Parallel Tool Use in Agentic Video Reinforcement Learning

arXiv · Preprint · 2026-05-19 (first submission) · Read version: 2605.20342v3

[Paper](https://arxiv.org/abs/2605.20342) · [PDF](https://arxiv.org/pdf/2605.20342v3) · [Code](https://github.com/EvolvingLMMs-Lab/ParaVT) · [Project](https://evolvinglmms-lab.github.io/ParaVT/)

Requests several temporal crops concurrently in one turn, using shared-weight subagents to return short summaries, with format anchoring and randomized preview-frame budgets.

**Mechanism.** A main agent dispatches parallel requests; each subagent sees its interval and returns a truncated summary, reducing main-agent re-encoding and generation rounds.

**Training and preparation.** Qwen3-VL-8B uses 97K SFT and 4406 RL examples with G=8. RL loss applies to main-agent tokens; subagents change indirectly through shared weights.

**Controlled comparison.** With the same checkpoint on LVB, serial/parallel operation scores 57.7/60.4. Mean format-training reward changes from 0.13 to 0.41.

**Evaluation protocol.** Uses a common 64-frame preview and at most 16 frames per crop. Video-MME subtitle/no-subtitle splits are separate; Charades training overlap and incompatible tool outputs are tracked separately.

**Benchmarks.** Video-MME / LongVideoBench / LVBench / MLVU / MMVU / Charades-STA

**Metrics.** QA accuracy, grounding mIoU, actual calls/tokens, format-training reward and inference concurrency

**Comparison conditions.** Separate means from peaks and reward values from tag-closure rates. Latency under 64 concurrent clients describes that workload rather than a single request.

**Relevant sections.** v3 §3.1–3.2, §4.1/4.3 Tables 2–4; Appendix C/D

### SVAgent: SVAgent: Storyline-guided Long Video Understanding via Cross-Modal Multi-Agent Collaboration

CVPR 2026 · Main conference · 2026-04-06 (first submission) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_SVAgent_Storyline-guided_Long_Video_Understanding_via_Cross-Modal_Multi-Agent_Collaboration_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_SVAgent_Storyline-guided_Long_Video_Understanding_via_Cross-Modal_Multi-Agent_Collaboration_CVPR_2026_paper.pdf)

Uses storylines to guide hypotheses and dual-path DPP evidence selection. Visual and textual branches answer before a meta-decision agent resolves conflicts.

**Mechanism.** Closes a loop across storylines, hypotheses, suggestions and cross-modal decisions, using DPP to select diverse evidence. The two DPPs use L=diag(r)Sdiag(r), selecting frames by query and hypothesis-evidence relevance. Their intersection feeds cross-modal decisions.

**Training and preparation.** Combines existing Qwen-family and retrieval models into an inference system, comparing backbones separately.

**Controlled comparison.** Raising the intersection threshold changes accuracy from 64.1 to 67.2 and latency from 11.8 to 38.5 seconds.

**Evaluation protocol.** Defaults to τ=0.3 and T=3, varying frame budgets and iterations; statistics across 10 seeds are reported separately. Section 3.2 defines the overlap ratio as |Yq∩Ye|/k, while Algorithm 1 line 15 uses |Yq|+|Ye| as denominator. The threshold scales differ; implementation needs checking.

**Benchmarks.** LongVideoBench / MLVU / LVBench / Video-MME

**Metrics.** Accuracy, latency and sensitivity to parameters/frame budgets

**Comparison conditions.** Self-generated hypotheses can bias evidence selection. Assess factual support independently of branch agreement.

**Relevant sections.** §3.1–3.3, §4.2–4.4 Fig.3/Tables 2–3

### Symphony: Symphony: A Cognitively-Inspired Multi-Agent System for Long-Video Understanding

CVPR 2026 · Main conference · 2026-03-18 (first submission) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yan_Symphony_A_Cognitively-Inspired_Multi-Agent_System_for_Long-Video_Understanding_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yan_Symphony_A_Cognitively-Inspired_Multi-Agent_System_for_Long-Video_Understanding_CVPR_2026_paper.pdf) · [Code](https://github.com/Haiyang0226/Symphony)

Assigns planning, localization, subtitles, visual inspection and reflection roles, using VLM relevance scores to organize evidence and recheck reasoning.

**Mechanism.** A planner coordinates specialized roles while a reflection agent checks state and answers, requesting further exploration when needed.

**Training and preparation.** Uses existing DeepSeek-R1/V3 and Seed1.6VL models with their pretrained capabilities.

**Controlled comparison.** Sequential module additions produce scores of 65.7→68.2→69.6→71.8; each increment uses the preceding module configuration.

**Evaluation protocol.** Observation uses at most 40 frames at 720p; localization uses 30 frames for 60 s segments. Planning allows 15 tool calls and reflection at most 3.

**Benchmarks.** LVBench / LongVideoBench / Video-MME-long / MLVU

**Metrics.** Accuracy, role/localization ablations and total costs including database construction

**Comparison conditions.** Use Table 4 for the reflection difference where narrative values differ. Include historical-caption database construction costs.

**Relevant sections.** §3.1–3.3, §4.2/4.4 Tables 4–7

### A4VL: A Multi-Agent Perception-Action Alliance for Efficient Long Video Reasoning

CVPR 2026 · Main conference · 2026-03-14 (first submission) · Read version: arXiv2603.14052v3

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_A_Multi-Agent_Perception-Action_Alliance_for_Efficient_Long_Video_Reasoning_CVPR_2026_paper.pdf) · [PDF](https://arxiv.org/pdf/2603.14052v3) · [Code](https://github.com/git-disl/A4VL)

Selects an agent team using a small unlabeled question set, localizes event blocks from clues, conducts cross-review and progressively prunes low-scoring agents.

**Mechanism.** Uses a three-agent perception–action loop, starting with coarse sampling and revisiting event blocks according to clues. For team selection, agents answer K unlabeled questions. Each scores the mean frequency of its chosen answers across agents; the top three are retained. Inference defaults to full consensus, otherwise cross-review follows.

**Training and preparation.** Training-free team selection uses unlabeled answer-agreement frequencies as its criterion. Cross-review uses 1–10 ratings summed per reviewed agent. The selected subset is reused for the task. Agreement frequency measures consensus without labels.

**Controlled comparison.** On EgoSchema, full-team/majority settings score 82.2/81.4 with latencies of 37/26 seconds.

**Evaluation protocol.** Selects 3 models by default and runs at most 3 rounds. Teams vary by task; subtitle conditions are reported separately.

**Benchmarks.** EgoSchema / NExT-QA / MLVU / Video-MME

**Metrics.** Accuracy, consensus/pruning ablations and latency per question

**Comparison conditions.** Consensus and correctness require separate evaluation. Match team-selection priors and resources across the multiple backbones.

**Relevant sections.** arXiv v3 §2.1–2.3, §3.3 Tables 5–7

### VideoChat-M1: VideoChat-M1: Collaborative Policy Planning for Video Understanding via Multi-Agent Reinforcement Learning

CVPR 2026 · Main conference · 2025-11-24 (first submission) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_VideoChat-M1_Collaborative_Policy_Planning_for_Video_Understanding_via_Multi-Agent_Reinforcement_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_VideoChat-M1_Collaborative_Policy_Planning_for_Video_Understanding_via_Multi-Agent_Reinforcement_CVPR_2026_paper.pdf)

Trains collaborating agents jointly with MARL, allowing multiple strategies to communicate through shared memory and revise tool plans.

**Mechanism.** Generates strategies, executes tools and revises communication, sharing state to transmit information within an agent group.

**Training and preparation.** SFT followed by multi-agent GRPO, with final correctness, format and collaboration-quality rewards, plus randomized DAG dropout. External GPT-4o judges plan feasibility, tool use and step management in agent memory. Collaboration reward is binary, with a strong penalty beyond five tool calls. GRPO standardizes rewards within the candidate group.

**Controlled comparison.** On LVB, SFT scores 75.9, MARL-only 80.2, and joint training 82.3.

**Evaluation protocol.** Uses 8 A100 units, 1 SFT epoch and 200 MARL steps with 4 rollouts; results distinguish team compositions.

**Benchmarks.** LongVideoBench / Video-MME / Video-Holmes / Charades

**Metrics.** Accuracy, grounding mIoU, team-size ablations and communication ablations

**Comparison conditions.** Track total computation for heterogeneous teams even at matched agent counts, including external-judge costs.

**Relevant sections.** §3.1–3.2, §4.2 Tables 3, 6–9

### VideoExplorer: VideoExplorer: Advancing Long-Horizon Video Understanding via Hierarchical Orchestration

KDD 2026 · Main conference · 2025-06-12 (first submission) · Read version: author-hosted KDD official PDF

[Paper](https://doi.org/10.1145/3770855.3817705) · [PDF](https://playbigdata.ruc.edu.cn/dou/publication/2026_kdd_videoexpolorer.pdf) · [Code](https://github.com/RUC-NLPIR/VideoDeepResearch)

Collects evidence through verification-based temporal localization and multigranularity visual executors, training high-level decisions with preferences over complete planning trajectories.

**Mechanism.** Filters temporal candidates through Verify-then-Return, while executors follow coarse-scan or close-inspection commands and return compact evidence to the planner.

**Training and preparation.** SFT for planner/localizer, followed by TDPO on planner-side tokens with specialized executors fixed and tool outputs masked.

**Controlled comparison.** With the same 7B model, full/without-TDPO scores are 55.4/52.1 on MLVU and 49.1/47.0 on MH-NIAH.

**Evaluation protocol.** Uses at most 20 planning turns, LanguageBind top-10 and default 10-second candidates. Inputs are visual-only, and each VLM invocation uses ≤32 frames.

**Benchmarks.** MLVU-test / LVBench / MH-NIAH

**Metrics.** QA accuracy, LVBench IoU@0.5 and visual tokens; tool invocations and offline indexing costs counted separately

**Comparison conditions.** The 32-frame limit applies per invocation. Bind VideoAgent baseline values of 34.9/35.9 to their respective tables.

**Relevant sections.** KDD official PDF §3.3–3.5, §4.1/4.3 Tables 2–5; Appendix B

## Retrieval augmentation, knowledge and the open web

### VideoSearcher: VideoSearcher: Empowering Video Deep Research with Multi-Tool Agentic Reasoning via Reinforcement Learning

EMNLP 2026 · Main conference · 2026-10 (publication month) · Read version: official PDF

[Paper](https://aclanthology.org/2026.emnlp-main.1373/) · [PDF](https://aclanthology.org/2026.emnlp-main.1373.pdf) · [Code](https://github.com/Stephen-gzk/VideoSearcher)

Combines temporal localization, region inspection and image-text web search, using BiSPO to optimize correctness and tool behavior separately.

**Mechanism.** Alternates video and web observations within trajectories, using correctness-gated bell-shaped tool rewards. Equation 1 defines Racc=Rjudge+λfRfmt+λdRdep. Equation 2 gates tool reward on Rjudge>δ, using valid video grounding and unique successful searches per modality. Failed, empty and duplicate calls do not advance the marginal reward schedule.

**Training and preparation.** Qwen3-VL-4B/8B receives SFT followed by online RL; generation loss applies to generated tokens separately from observation tokens.

**Controlled comparison.** On 100 VideoDR questions, GSPO scores 47, monotonic BiSPO 50, and the full method 53.

**Evaluation protocol.** Uses the 2026-01-14 VideoDR version with 100 questions and 278 VSQA questions; training uses 16 H20 units and 4 rollouts.

**Benchmarks.** VideoDR(v1) / VideoSearch-QA / MMSearch

**Metrics.** QA accuracy, tool ablations and search-oriented task performance

**Comparison conditions.** The paper evaluates the 100-sample VideoDR release dated 2026-01-14 and describes a 500-sample full benchmark. Table 3’s 47/50/53 results apply to the 100-sample evaluation. Separate algorithm branches from reward shape when comparing methods, and track video-anchor retention as search expands.

**Relevant sections.** §3.3, §4.1/4.3 Tables 3–4; Appendix B

### VideoKR: VideoKR: Towards Knowledge- and Reasoning-Intensive Video Understanding

ICML 2026 · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/fu26s.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/fu26s/fu26s.pdf) · [Code](https://github.com/Fu-Fu-Fu-Fu/VideoKR/tree/89972e6895678a2085258ceb92789f79e93b1d1c) · [Dataset](https://huggingface.co/collections/minuzero/videokr) · [Train](https://huggingface.co/datasets/minuzero/VideoKR-Train) · [Eval](https://huggingface.co/datasets/minuzero/VideoKR-Eval)

Uses step-specific human-validated model eligibility: experts label errors on 100 real inputs per candidate model and pipeline step; models with a total error rate ≤3% qualify, then each instance is generated by randomly selecting from that step’s eligible models. Table 8 lists GPT-5.2, Claude-4.5-Sonnet, and Gemini-3-Flash as eligible for both example generation and CoT rationale validation.

**Mechanism.** Builds 315537 knowledge/vision reasoning examples from 145K videos across 82 disciplines, splitting 201156 for SFT and 114381 for RL, with separate knowledge-intensive evaluation.

**Training and preparation.** Table 4 fixes Qwen2.5-VL-7B, 128 frames, one epoch on 80K SFT examples and one on 50K RL examples. Main experiments also include Qwen3-VL-8B.

**Controlled comparison.** With the same 80K data, CoT/direct answers score 42.4/39.4 on knowledge tasks and 58.3/61.4 on general tasks. Main-table Qwen3-VL-8B changes 48.5→51.5 on knowledge and 65.9→65.4 on general tasks.

**Evaluation protocol.** Models retain native prompts and recommended frame counts; each model is sampled independently three times and the mean is reported, without standard deviations or confidence intervals in the paper. Contamination control removes 131 overlapping video IDs and 877 near-duplicate segments.

**Benchmarks.** VideoKR-Eval and general video question answering

**Metrics.** Report accuracy separately for knowledge-intensive and general tasks. Table3 Average recomputes from displayed values as an equal-weight arithmetic mean over three general or four knowledge-intensive benchmarks, not pooled question-level accuracy. Audit visual necessity and CoT correctness separately.

**Comparison conditions.** Knowledge gains accompany decreases on general tasks. Human review of 800 examples flags 52 with suspected visual non-necessity and 32 reasoning-chain errors, identifying residual data noise.

**Relevant sections.** §3.4, §5.2 and Tables 3–4, pp.7–9; three independent sampled runs reported as a mean on p.7; Table3 group means re-computed with equal weight over the displayed three/four benchmarks; quality review in supplement.

### MetaphorVU: MetaphorVU: Towards Metaphorical Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/li26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26f/li26f.pdf) · [Code](https://github.com/icip-cas/MetaphorVU)

Benchmarks 860 metaphor videos. MetaphorBoost identifies visual keywords and performs multihop retrieval over a text-derived metaphor graph with 54,687 nodes and 200,268 edges to prompt explanations.

**Mechanism.** Benchmarks 860 metaphor videos. MetaphorBoost identifies visual keywords and retrieves related concepts through multihop search over a text-derived graph of 54,687 nodes and 200,268 edges.

**Training and preparation.** Uses fixed DeepSeek-V3.2 concept extraction and MLLM explanation generation. Videos are muted and subtitles removed; human annotation also consults introductions/comments and receives three-person review.

**Controlled comparison.** Table 4 fixes Qwen3-VL-8B-Thinking: full 55.9, self-generated knowledge 53.4, original-corpus text retrieval 54.3 and ConceptNet 52.5. Performative-narrative scores are 31.5 full versus 36.6 with self-generated knowledge.

**Evaluation protocol.** The scoring script separately stores Content_Mining_Score=strict 0/1 and Thought_Analysis_Score=loose 0–10. Report 0–100 semantic scores separately from strict correctness; callers explicitly supply max_images.

**Benchmarks.** MetaphorVU-Bench, eight metaphor categories

**Metrics.** 0–100 explanation scores, subtype performance and mapping-error distributions, retaining their distinction from multiple-choice accuracy

**Comparison conditions.** The implementation separates two scores. Retain per-run frame counts, judge calibration and knowledge/test overlap conditions. Knowledge prompting can induce forced associations; judge-human correlation and original-video support need separate evaluation.

**Relevant sections.** §2 data/evaluation, §3.1, §4.1–4.4, Table 4 and Appendix C prompts; b_1_get_score.py, a_1_eval_vllm_models.py; §2/4 and Appendix C

### Holmes-PRVR: Revisiting Uncertainty: On Evidential Learning for Partially Relevant Video Retrieval

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/li26ca.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ca/li26ca.pdf) · [Code](https://github.com/lijun2005/ICML26-Holmes)

Uses Dirichlet evidence in frame/clip retrieval to distinguish query uncertainty and label concentration, with cross-scale aggregation and label calibration. Dustbin optimal transport accommodates unrelated clips.

**Mechanism.** Uses frame/clip Dirichlet evidence to separate query uncertainty and label concentration, combining cross-scale aggregation/calibration with dustbin optimal transport for unrelated clips.

**Training and preparation.** RoBERTa queries and pre-extracted I3D/ResNet152 visual features train a dual-scale retriever from video-level associations. Training uses one RTX3080Ti for 100 epochs, including 20 warm-up epochs, with batch 128 and hidden dimension 384. Objectives combine inter-video evidence, intra-video soft matching and base retrieval losses.

**Controlled comparison.** Table 3 full ActivityNet SumR 156.8 becomes 154.0 without the within-video loss and 155.6 with standard OT. TVR gives 198.6 full, 194.9 without the loss and 197.5 with standard OT.

**Evaluation protocol.** Uses the same MS-SL splits and pre-extracted features, with the dustbin set to the similarity 30th percentile. Table 2 times feature inference over 4430 videos separately from encoding/similarity/ranking over 15753 queries, averaging 5 runs. Keep raw-frame feature preparation and retriever costs separately scoped.

**Benchmarks.** ActivityNet Captions / Charades-STA / TVR

**Metrics.** R@1/5/10/100 are percentages of queries retrieving ground truth within the respective top-K; SumR adds the four recalls, with maximum 400. Table 2 reports 6556ms feature inference and 17058ms retrieval for those complete video/query populations.

**Comparison conditions.** Holmes-PRVR, Holmes-VAU and Video-Holmes have different identities. Dirichlet uncertainty and correctness are separate properties. PRVR retrieves videos containing relevant clips; exact boundaries and QA require different outputs.

**Relevant sections.** §3.1–3.4, §4.1–4.4, Table 3

### CAST / CVR: CAST: Modeling Visual State Transitions for Consistent Video Retrieval

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/liu26ci.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ci/liu26ci.pdf)

Predicts next-segment residual representations from instructions and real history through dual-path adapters on a fixed encoder. CVR diagnoses continuity using same-video wrong-state and cross-video wrong-identity negatives.

**Mechanism.** Predicts next-segment residual representations from instructions and actual history through dual-path adapters on fixed encoders. CVR diagnoses continuity using wrong-state/same-video and wrong-identity/cross-video negatives.

**Training and preparation.** Trains CAST with batch contrastive and separate state/identity losses, combining historical cross-attention with instruction/previous-state MLPs. Inference fuses text, visual-continuity and predicted-state scores with held-out weights. Eqs. 3–6 L2-normalize the previous state plus instruction/anchor-MLP and history-attention-MLP residuals, with instruction as Q and history as K/V. Eqs. 7–12 separate batch, same-video state and cross-video identity contrastive losses; main weights are 1/5/1, window 5 and batch 512. Eq. 16 combines text, previous-state and predicted-state similarities with weights selected on a held-out subset of training data.

**Controlled comparison.** Table 4 YouCook2 direct/residual/dual-path scores are 35.99/38.95/44.77. Table 5 A+C semantic/state/identity scores 45.46/56.71/70.38 versus full 44.77/51.03/78.48 show a trade-off.

**Evaluation protocol.** Keeps each backbone's native embeddings fixed and pre-indexes galleries. The main text uses CLIP-B/32; adapters on other backbones are trained separately.

**Benchmarks.** CVR derived from YouCook2 / COIN / CrossTask

**Metrics.** Top 1 ranking accuracy, mean rank and binary state/identity diagnostic accuracy

**Comparison conditions.** CVR ranks 1 positive against 9 negatives by default. Full-gallery retrieval and generated-video realism require separate tests. Ground-truth history differs from autonomous retrieval with accumulated errors; state consistency is a separate property from causal intervention.

**Relevant sections.** §2.1–2.4, §3.1–3.3, Tables 2/4–5

### Ego2Web: Ego2Web: A Web Agent Benchmark Grounded in Egocentric Videos

CVPR 2026 · Main conference · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_Ego2Web_A_Web_Agent_Benchmark_Grounded_in_Egocentric_Videos_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yu_Ego2Web_A_Web_Agent_Benchmark_Grounded_in_Egocentric_Videos_CVPR_2026_paper.pdf) · [Project](https://ego2web.github.io/)

Connects egocentric temporal and object clues to real web operations, scoring video evidence, web screenshots and action trajectories jointly.

**Mechanism.** Builds tasks from Ego4D segments with human checks of visual clues and web executability. Ego2WebJudge evaluates goals and key screenshots.

**Training and preparation.** A benchmark and evaluator for six existing web agents.

**Controlled comparison.** For the same web agent under automatic scoring, no-visual/caption/video inputs score 4.4/23.6/48.2%.

**Evaluation protocol.** Uses 500 tasks on real websites, separating human judgments and three model evaluators. Captions occur every 5 seconds; input-controlled ablations fix Browser-Use.

**Benchmarks.** Ego2Web

**Metrics.** Web-task success rate SR, agreement with human scoring AR, and domain/error-type breakdowns

**Comparison conditions.** Report automatic and human success rates separately. Across agents, text, sparse-frame and original-video interfaces introduce different information conditions.

**Relevant sections.** §3.1–3.2, §4, §5.1–5.3 Tables 2–4

### Graph-to-Frame: Graph-to-Frame RAG: Visual-Space Knowledge Fusion for Training-Free and Auditable Video Reasoning

CVPR 2026 · Main conference · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Graph-to-Frame_RAG_Visual-Space_Knowledge_Fusion_for_Training-Free_and_Auditable_Video_CVPR_2026_paper.pdf)

Builds an offline graph of event causality and scene functions, retrieves a compact subgraph, and renders it as one reasoning frame for the video model.

**Mechanism.** Builds graphs, routes by difficulty, retrieves compact subgraphs and renders Graphviz reasoning frames, with direct answering for simple questions and a fallback path.

**Training and preparation.** Keeps the answering backbone fixed, using GPT-4o for graph construction and GPT-4o-mini for routing/retrieval; include API and offline costs.

**Controlled comparison.** The same subgraph as JSON/frame scores 63.0/70.6 on Video-MME. Middle/end placement of the frame scores 64.0/70.6.

**Evaluation protocol.** Uses video without subtitles on Video-MME and single-turn WildVideo. Qwen2.5-VL-7B ablations fix retrieved subgraphs and vary rendering position, style and routing separately.

**Benchmarks.** 8 benchmarks including MLVU / WildVideo / Video-MME

**Metrics.** QA accuracy, separate model scoring for MMBench-Video, and cross-modal presentation/routing ablations

**Comparison conditions.** The reasoning frame omits timestamps. Evaluate temporal localization and factual fidelity separately from inspecting the rendered graph trace.

**Relevant sections.** §3.2–3.4, §4.1/4.3 Table 3

### VideoDR: Watching, Reasoning and Searching: A Video Deep Research Benchmark on Open Web for Agentic Video Reasoning

arXiv · 2026-01-11 (first submission) · Read version: v2

[Paper](https://arxiv.org/abs/2601.06943) · [PDF](https://arxiv.org/pdf/2601.06943v2) · [Code](https://github.com/QuantaAlpha/VideoDR-Benchmark)

Constructs questions requiring video clues and open-web evidence, comparing structured workflow and autonomous agentic approaches.

**Mechanism.** Combines cross-frame video anchors with multihop web evidence, comparing two-stage Workflow and Agentic systems.

**Training and preparation.** Organizes evaluation of existing models and systems.

**Controlled comparison.** For Qwen3.5 across the same 500 questions, Workflow/Agentic accuracy is 35.0/34.6; mean total tokens are 168,483/301,187, medians 163,890/200,927, and P95 values 337,718/755,463 (Table 6). Table 7 reports 481,379/870,483 tokens per correct sample and mean elapsed time 485.57/374.47 s, so near-tied accuracy comes with a heavier Agentic token tail.

**Evaluation protocol.** Version v2 contains 500 questions selected for joint video-and-web dependence; earlier 100-question results remain separate. Appendix B uses five blind human judgments per question. The score is the fraction correct per question, averaged over 500 questions, yielding 0.4022. It is not majority-vote accuracy.

**Benchmarks.** VideoDR

**Metrics.** LLM-judged accuracy, total tokens, elapsed time and error types Table 7 tokens per correct sample divide total tokens by the number correct, equivalent to mean tokens per question divided by accuracy as a fraction. Qwen3.5 Workflow and Agentic are about 481,379 and 870,483 respectively.

**Comparison conditions.** Workflow exposes explicit intermediate text; Agentic places raw video in the loop. Compare results under their respective evidence-access conditions.

**Relevant sections.** §3.3–4.3, Appendix B–C Tables 1, 6–7

## Reinforcement learning, active perception and trajectory learning

### ALIVE: ALIVE: Making Streaming Video Models Interactive

arXiv · Preprint · 2026-11-16 (first submission) · Read version: 2611.21366v1

[Paper](https://arxiv.org/abs/2611.21366) · [PDF](https://arxiv.org/pdf/2611.21366v1) · [Code](https://github.com/lijinzhao30/ALIVE) · [Project](https://lijinzhao30.github.io/ALIVE/)

Uses contrastive SFT for responses or silence under active/canceled tasks. BACA combines trajectory advantages with annotation-identity-aligned policy, task-response and critical-silence local advantages.

**Mechanism.** Contrastive SFT teaches responses/silence for active/canceled tasks on the same image. BACA adds trajectory advantages to annotation-aligned policy, task-response and critical-silence local advantages.

**Training and preparation.** Qwen3-VL-8B uses 288436 SFT and 3523 RL interaction trajectories plus 274K/800 reactive QA, with visual encoder/connector fixed. RL uses G4 and α1.

**Controlled comparison.** Table 4 fixes contrastive-SFT initialization: ordinary trajectory RL/BACA scores IPIBench 38.2/40.3, PVQA 50.4/51.6 and FSI-FDP 51.5/54.0. Contrastive/noncontrastive SFT FDP 49.3/39.4 is separate.

**Evaluation protocol.** Uses 1 fps, 10–30 SFT frames per segment and retained textual history. FSI scores explicit/free-decision protocols separately, matching first non-silent outputs within±1 step.

**Benchmarks.** OVO / StreamingBench / IPIBench / ProactiveVideoQA; FSI-Bench 1235 interaction episodes

**Metrics.** Decision D, timing T=D×in-window, answer A=T×correctness; accuracy and PAUC retain their own protocols

**Comparison conditions.** Training samples near annotated events while simulating loss-free silence elsewhere. This differs from full-video framewise exploration. Local advantages are shared across invocation tokens, giving action-level rather than tokenwise visual attribution.

**Relevant sections.** §3.1–3.3, §4.1–4.2, §5.1–5.4, Eqs. 6–10 and Table 4

### LARVA: Joint Latent Reasoning and Observation for Agentic Video Understanding

arXiv · Preprint · 2026-10-26 (first submission) · Read version: 2610.35229v2

[Paper](https://arxiv.org/abs/2610.35229) · [PDF](https://arxiv.org/pdf/2610.35229v2)

Uses separate reasoning and observation LoRAs on a shared backbone, passing evidence through continuous latent tokens and updating the observer through action and answer losses.

**Mechanism.** Uses separate reasoning/observation LoRAs on a shared backbone, passing evidence through continuous latent tokens and jointly updating the observer through action/answer losses.

**Training and preparation.** Replays the same teacher trajectories with fixed discrete frame actions, jointly aligning actions, observation reconstruction and CoT-distribution KL. Inference passes intermediate latent states directly.

**Controlled comparison.** Table 2 matches data/tools: independent/joint latent training scores 37.4/44.3 on Video-Holmes and 39.7/45.0 on LVBench. Human-rated new-clue rates under fixed 64+16 frames are 35% versus 15%.

**Evaluation protocol.** Uses 8 latent reasoning/observation tokens and at most 8 acquisitions. Overview supplies 64 frames, Skim/Focus 16. Human evaluation adds one fixed 16-frame observation and retains uncertain cases in denominators.

**Benchmarks.** 5 benchmarks including Video-Holmes / Video-MME / LVBench

**Metrics.** Accuracy, H200 latency, acquired frames/turns, fixed-terminal-answerer substitutions and human-rated clue gains

**Comparison conditions.** Human evaluation covers the first additional observation on 100 questions. Full-trajectory coverage and answer accuracy are separate outcomes. Latent interfaces reduce text decoding while retaining observer-side visual encoding.

**Relevant sections.** v2 §3.1–3.4, §4.3–4.5 Tables 2–5

### VideoEvoHarness: VideoEvoHarness: Self Evolving Agent Harness from Unlabeled Videos for Video Understanding

arXiv · Preprint · 2026-10-11 (first submission) · Read version: 2610.15389v1

[Paper](https://arxiv.org/abs/2610.15389) · [PDF](https://arxiv.org/pdf/2610.15389v1) · [Code](https://github.com/Wei-Xin-Xu/VideoEvoHarness/tree/063f54b8ae27849a56e65e82e707610cf0acf609)

Keeps the model fixed, derives reference questions from video memory, and uses failed trajectories to revise Questioner/Solver policies, sampling parameters and tool interfaces.

**Mechanism.** Keeps models fixed, constructs checkable reference questions from video memory, and uses failed trajectories to revise Questioner/Solver policies, sampling parameters and tool interfaces.

**Training and preparation.** Separates 130 unlabeled evolution videos from test videos. Runs 3 rounds with approximately 200 evolution questions and 400 validation questions each, keeping model weights fixed.

**Controlled comparison.** In Table 4, full/without-validation scores are 69.5/66.5 on independent diagnostics, retaining 3/39 updates. Table 5 changes overall performance from 66.0 to 69.5 while reasoning falls from 72.2 to 67.8.

**Evaluation protocol.** Candidate comparisons fix validation questions and answers, with Questioner changes in subsequent rounds. Uses video without subtitles and evaluates cross-backbone transfer separately from within-backbone evolution. The question bank randomly splits evolve/heldout questions within each type; external benchmark video separation depends on the configured video IDs (common.py:754–764, data_split.example.json).

**Benchmarks.** LongVideoBench / MMVU-MCQ / Video-Holmes; an independent diagnostic set

**Metrics.** Benchmark accuracy, capability-specific diagnostics and retained update counts, with effectiveness evaluated separately from counts

**Comparison conditions.** The three rounds change policies and parameters while skills/tools remain fixed. Attribute evidence to the update types actually changed. Generated references depend on memory correctness.

**Relevant sections.** §3.1–3.3, §4.1/4.3 Tables 3–5

### Video-MTR: Video-MTR: Reinforced Multi-Turn Reasoning for Long Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/xie26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26e/xie26e.pdf) · [Code](https://github.com/Xyuan13/Video-MTR)

Trains a multi-turn frame-retrieval and answering policy with PPO, using objective gating to combine terminal correctness and frame-question relevance rewards.

**Mechanism.** Retains observations and recent interactions in state, choosing temporal-interval retrieval or direct answering as actions. Retrieved frames are scored by IoU against annotated frames. A new best earns 0.5, otherwise the drop is penalized. Format reward is 0.1. Intermediate retrieval reward is gated on a correct answer.

**Training and preparation.** PPO on approximately 8K examples, using two-level rewards and cross-turn credit propagation. Terminal accuracy is binary. Cross-turn discount γturn=0.95 propagates it to earlier turns, while within-turn discount spreads boundary rewards to tokens for PPO.

**Controlled comparison.** Within the same 80-frame framework, full performance is 62.7, removing two-level rewards gives 58.3, and single-turn operation gives 57.2.

**Evaluation protocol.** The 32-frame setting starts with 16 frames and retrieves at most 8 per action from 128 candidates. Report 64/80-frame settings separately.

**Benchmarks.** Video-MME / MLVU / LVBench / EgoSchema

**Metrics.** Accuracy without subtitles, turn counts, retrieved frames and inference latency

**Comparison conditions.** Match total tokens and latency separately from frame counts. The 3B/64-frame Long result shows a decrease.

**Relevant sections.** §3.1–3.3, §4.4 Table 4, Appendix A.2–A.4

### Video-in-the-Loop: Video-in-the-Loop: Span-Grounded Long Video QA with Interleaved Reasoning

ICML 2026 · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/wang26e.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/wang26e/wang26e.pdf)

First localizes intervals globally, then resamples local frames from their union while preserving absolute timestamps, jointly training localization and answers with a curriculum.

**Mechanism.** First localizes intervals globally, then resamples local frames from their union with absolute timestamps, jointly training localization and answering through a curriculum.

**Training and preparation.** Qwen2.5-VL-3B/7B uses localization warm-up, mixed ground-truth/predicted-interval SFT and GRPO, with 128 total global/local frames.

**Controlled comparison.** Table 7 fixes visual budgets: one-stage SFT without/with timestamps scores LVB 61.3/62.1 and LVBench 40.2/44.3. Whole-video inputs score 62.5/45.4; full two-stage GRPO gives 63.5/47.9.

**Evaluation protocol.** VGrounding-QA contains 5240 QA pairs and 1612 videos, with video-level splits. Its sources include VideoMME, so evaluation excludes VideoMME.

**Benchmarks.** VGrounding-QA / LongVideoBench / LVBench

**Metrics.** QA accuracy and temporal localization, reporting stage-specific visual budgets separately from complete runtime costs

**Comparison conditions.** Match generated tokens and invocation latency alongside visual-frame counts. The full system also changes localization training and RL. Table 4's 63.3/47.4 results retain a separate setting from Table 7.

**Relevant sections.** §3–4, Tables 4/7/8/10

### OmniVideo-R1: OmniVideo-R1: Reinforcing Audio-visual Reasoning with Query Intention and Modality Attention

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/chen26ed.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/chen26ed/chen26ed.pdf) · [Code](https://github.com/zhangquanchen/OmniVideo-R1)

First trains query-based evidence acquisition using timestamp-caption consistency and evidence completeness, then rewards audiovisual answer scores that match or exceed both silent-video and audio-only scores.

**Mechanism.** First trains query-based evidence acquisition through timestamp-caption consistency and evidence completeness, then rewards audiovisual answer scores matching or exceeding both silent-video and audio-only scores.

**Training and preparation.** Qwen3-Omni-30B-A3B uses 88173 QI examples and 12887 high-audiovisual-dependence MA examples, 128 H20 units, G8 and at most 32768 tokens.

**Controlled comparison.** Table 6 full/removing rattn scores OmniVideoBench 44.8/43.7, Daily-Omni 82.8/82.1 and WorldSense 65.8/65.5. Removing rintent gives 38.4/75.9/55.1, respectively.

**Evaluation protocol.** MA retains examples with sa, sv≥0.7 and reward magnitude 0.3. Three rollout paths use audiovisual, silent-video and audio inputs; QI checks predicted temporal intervals against captions.

**Benchmarks.** OmniVideoBench / Daily-Omni / WorldSense / IntentBench / VideoHolmes

**Metrics.** Multiple-choice exact-match accuracy; visual localization, modality necessity and extra judge/three-path rollout costs reported separately

**Comparison conditions.** rattn uses answer scores, with ≥ admitting rewards when all three paths are equally wrong. Judge agreement and completeness are proxies; assess each modality's necessary contribution independently.

**Relevant sections.** §3.1–3.3, §4 training/4.6 and Tables 4/6

### FFR: Find, Fix, Reason: Context Repair for Video Reasoning

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/huang26aq.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26aq/huang26aq.pdf) · [Project](https://jethrojames.github.io/FFR/)

After a student's answer fails verification, a fixed larger teacher identifies missing dependencies and retrieves a minimal same-video evidence patch. GRPO updates use originally correct or patch-repaired trajectories.

**Mechanism.** Verifies student answers, then uses a fixed larger teacher to diagnose missing dependencies and retrieve minimal same-video evidence patches for student resampling. GRPO retains originally correct or repaired trajectories.

**Training and preparation.** Uses 7B Video-R1/VideoRFT SFT models, 4000 examples, 1 epoch, G8 and 8 A100-80 GB units, with a GLM-4.5V teacher and mainly 16 frames.

**Controlled comparison.** Table 3 full/removing teacher GT reference gives MMVU 68.5/63.7, VSI 38.9/38.4 and Video-Holmes 52.3/44.7. Removing visual patches yields MMVU 64.4. Table 5 reports zero detected leakage among 200 human-reviewed examples under final constraints.

**Evaluation protocol.** Retains originally correct trajectories and uses patched student trajectories for failures. The teacher provides evidence rather than direct answers; ablations vary GT references. Both importance-ratio terms share the same patch.

**Benchmarks.** MMVU / VSI / VideoMMMU / Video-Holmes; LongVideoBench / LVBench and related evaluations

**Metrics.** QA accuracy, human-reviewed leakage rates, teacher costs and effective-rollout efficiency

**Comparison conditions.** The default teacher sees training GT; leakage conclusions are scoped to the 200 reviewed examples and prompting constraints. On-policy ratios share patched context, while repaired and original inputs define different distributions. Include teacher retrieval/resampling costs.

**Relevant sections.** §3.1–3.2, Eqs. 4–11, §4.1 and Tables 3–5

### Video-o3: Video-o3: Native Interleaved Clue Seeking for Long Video Multi-Hop Reasoning

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/zeng26y.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zeng26y/zeng26y.pdf) · [Project](https://mcg-nju.github.io/Video-o3)

Predicts temporal intervals and visual-token allocations through native multi-turn VideoCrop. Tool SFT uses task-separated attention for 10% of data, while VTGR trains DAPO with correctness, clue coverage and excess-turn penalties.

**Mechanism.** Native multi-turn VideoCrop predicts temporal intervals and visual-token allocations. Task-separated attention masks apply to 10% of tool SFT; VTGR trains DAPO with correctness, clue coverage and excess-turn penalties.

**Training and preparation.** Qwen2.5-VL-7B uses supervised initialization and trajectory RL. Equations 2–5 define R=r_a(1+β)+r_f and β=(b_0+w_gS_clue)γ. Binary answer correctness r_a gates the trajectory bonus, while the format reward r_f is additive. S_clue is constant for free exploration and (2×IoU+IoP+IoG)/4 for tg, with IoP and IoG normalized by predicted and ground-truth intervals respectively. γ=1−λ(k_t−k_ref) for tool calls k_t>k_ref, and 1 otherwise.

**Controlled comparison.** Table 4 full/removing VTGR scores LVBench 47.5/46.1, LongVideoBench 59.3/56.5 and MMVU 66.9/62.6. Table 6 reports 72.1 on MLVU with one A100,10.2 seconds and 18020 visual tokens.

**Evaluation protocol.** Native cropping adaptively samples space/time by allocated budget, with at most 8 test turns. Separate reproduced baselines matching initial 16K allowances from original results; report cumulative visual/output tokens.

**Benchmarks.** MLVU / LVBench / LongVideoBench / Video-MME / Video-Holmes and related evaluations

**Metrics.** Answer accuracy, temporal IoU/IoP/IoG, turns, complete visual/text tokens, GPU memory and inference latency

**Comparison conditions.** TDAM covers 10% of training samples; deployment evidence dependence needs separate tests. Initial 16K visual allowance and cumulative multi-turn budgets measure different resources. More turns also acquire more observations.

**Relevant sections.** §3.1–3.3, §5.1/5.3–5.5, Eqs. 2–5 and Tables 4–6

### Chain-of-Glimpse: Chain-of-Glimpse: Search-Guided Progressive Object-Grounded Reasoning for Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/wu26bv.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bv/wu26bv.pdf)

Expands reasoning into cross-frame object selection and verification. MCTS supplies evidence trajectories for SFT, followed by multi-turn policy training with answer/object rewards and candidate-trajectory selection at inference.

**Mechanism.** Expands reasoning into cross-frame object selection/verification, uses MCTS evidence trajectories for SFT, and optimizes multi-turn policies with answer/object rewards before selecting candidate trajectories at inference.

**Training and preparation.** GPT-4o generates MCTS supervision; actual policies use Qwen2.5-VL-3B/7B. The 7B model keeps vision fixed with LoRA, 30 SFT epochs and 500 RL steps with 8 trajectories per example on 3 A800 units.

**Controlled comparison.** Table 3 changes Qwen2.5-VL-7B NExTQA 79.7→MCTS+SFT 82.3→full 83.3 and Video-Holmes 38.8→40.9→42.5. Random/greedy object selection scores 79.7/80.9.

**Evaluation protocol.** External comparisons use 32 input frames. Long/Short groups depend on original videos having≥1000 frames. Report NExTQA and joint grounded metrics separately.

**Benchmarks.** NExTQA / NExT-GQA / Video-Holmes / CG-Bench-Reasoning / VRBench

**Metrics.** Multiple-choice accuracy, causal/temporal breakdowns and grounded QA, with visual causal support assessed separately from object-trajectory text

**Comparison conditions.** Include object proposals, training-time MCTS and inference candidate trajectories in total budgets. Eq. 8 describes clipped PPO in prose while displaying a reference-relative sequence ratio with clipping unspecified; preserve this objective-definition distinction.

**Relevant sections.** §3, §4.1–4.3, §5.1–5.4, Tables 1–3 and implementation details

### Ego3S: Ego3S: Select, Strengthen, and Synchronize for Efficient Egocentric Reasoning

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/li26ad.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/li26ad/li26ad.pdf)

Selects training questions using correctness differences for full/no-visual and full/masked-interaction inputs, uses CLIP-selected interaction regions for object rewards, and refreshes the curriculum when fixed-probe reward variance stalls.

**Mechanism.** Selects questions through full/no-visual and full/masked-interaction accuracy differences, uses CLIP interaction regions for object-mention rewards, and refreshes the curriculum when fixed-probe reward variance stalls.

**Training and preparation.** Qwen2.5-VL-7B selects 3180 from Ego4D12K, training 1 epoch with batch 512 on 8 A6000 units at lr1e-6. Adds interaction rewards/verbosity penalties to GRPO-style training, with 3B/InternVL tests separately reported.

**Controlled comparison.** Table 2 fixes 7B: QAEgo4D 63.80→selection 65.80→full 66.80 and EgoTextVQA 20.30→21.40→22.40. Table 1 labels 60.5→32.6 hours as total computation cost.

**Evaluation protocol.** Compares reward variances on the same fixed probe at k and k+n, rescreening after a threshold fraction matches. OpenQA uses external judging and is reported separately from CloseQA.

**Benchmarks.** EgoPlan2 / QAEgo4D / EgoTextVQA / EgoSchema / EgoThink

**Metrics.** pass@1, task breakdowns, selected examples and reported training time, separating sample-selection ratios from total-cost ratios

**Comparison conditions.** CLIP regions and object-word matches are supervision proxies; causal support requires separate tests. The hours retain the author's total-computation-cost label, with screening-rollout and component scopes left distinct from sample ratios.

**Relevant sections.** §3.1–3.3, §4.1–4.3, Tables 1–2; §4.1, Table 1 caption, Tables 1–2

### TaRO: Temporal-Aware Reasoning Optimization for Video Temporal Grounding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/zheng26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26ad/zheng26ad.pdf) · [Code](https://github.com/oceanflowlab/TaRO)

Warms up with positive-advantage-weighted behavior cloning on ordered external dense-caption reasoning before autonomous GRPO, rewarding trajectories whose reasoning log probabilities decline above the group mean under near-boundary frame shuffling.

**Mechanism.** Samples/orders external dense captions into reasoning, warms up with positive-advantage-weighted behavior cloning, then uses autonomous GRPO. Near-GT-boundary shuffling rewards above-group-mean reasoning-log-probability decreases.

**Training and preparation.** Qwen2.5-VL-7B keeps vision fixed and trains the LLM with 1 AW-BC warm-up epoch and 2 autonomous-GRPO epochs, 2 FPS and approximately 3584 visual tokens on 8 Ascend910B units. Appendix settings include G8,3-second radius,α.3 and IoU threshold.7.

**Controlled comparison.** Table 4 Charades-STA R@.7: baseline 35.2, temporal-reward-only 36.1, CRE+TR without curriculum 26.3 and full 38.4. Table 5 applies GRPO incorrectly to constructed off-policy traces for 22.1 versus AW-BC 38.4.

**Evaluation protocol.** The code rewards confidence decreases above group threshold+margin with IoU≥.7. The body's strict comparison and implementation equality differ at the boundary. utils defaults to 1-second radius versus 3 in the paper; retain caller-configuration conditions.

**Benchmarks.** Charades-STA / ActivityNet / QVHighlights / TVGBench; transfer to TACoS / Ego4D-NLQ

**Metrics.** R1@IoU.3/.5/.7, cross-dataset transfer and teacher-caption/curriculum/reward ablations

**Comparison conditions.** External-caption reasoning is off-policy and belongs to AW-BC. Training GT boundaries/group sensitivity and independent temporal causality require different evidence. Interpret paper/default configuration differences by their specific versions.

**Relevant sections.** §3.3–3.5, §4.1–4.4, Tables 4–6; Appendix B configuration; src/rewards.py, utils.py, scripts/run_qwen2_5_vl_7b.sh

### VideoBrain: VideoBrain: Learning Adaptive Frame Sampling for Long Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/zou26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zou26h/zou26h.pdf) · [Code](https://github.com/junbo-zou/VideoBrain)

Chooses semantic retrieval or local uniform-sampling tools from initial frames. Dual-model training labels Direct/Adaptive/Active questions and gives partial behavioral rewards for active attempts, learning selective revisiting.

**Mechanism.** Chooses semantic retrieval or local uniform sampling from initial frames. Dual-model question labels Direct/Adaptive/Active and partial behavioral rewards teach selective revisiting.

**Training and preparation.** Qwen3-VL-8B uses a 235B teacher for question labeling, 1.6K SFT and 6.4K RL examples for 1 epoch each, 8 H20 units and 472 GPU-hours. Starts with 16 frames, at most 5 turns, and semantic/uniform tools return 4/8 frames.

**Controlled comparison.** Table 3 LVBench full gives 41.3 at 21.6 mean frames; removing semantic retrieval 36.3/21.7, uniform sampling 39.8/22.8 or reward shaping 39.0/23.3. The backbone gives 32.3 with 32 frames.

**Evaluation protocol.** The pinned clip_sample branch switches maximum 128/256 candidates at interval-length threshold 20000, separately from 4 returned VLM frames. Invalid format scores zero; incorrect answers receive.2 only for f/g/h with used_agent.

**Benchmarks.** LVB / LVBench / VideoMME-Long / MLVU-test

**Metrics.** Task accuracy, mean VLM frames, candidate encoding/calls/output tokens and end-to-end costs

**Comparison conditions.** Mean 21.6 VLM frames exclude semantic-candidate encoding. The multi-agent label mainly concerns tool sampling. Incorrect-answer partial credit requires f/g/h classification and used_agent; interpret this reward within its exact gates. The paper specifies at most 5 turns.

**Relevant sections.** §3.1–3.4, §4.1–4.3, Table 3; clip_sample.py candidate sampling; think_with_video_reward.py compute_score; body §3–4

### VideoScout: VideoScout: Learning Agentic Active Exploration with Adaptive Reasoning Pacing for Long Video Understanding

arXiv · Preprint · 2026-09-14 (first submission) · Read version: 2609.15606v1

[Paper](https://arxiv.org/abs/2609.15606) · [PDF](https://arxiv.org/pdf/2609.15606v1)

Models understanding as sequential evidence acquisition, choosing 1/2/4-fold playback, local replay or answering while retaining bounded textual memory across turns.

**Mechanism.** Moves forward monotonically while allowing local replay of the current fast-viewing window, rewriting a complete bounded memory each turn.

**Training and preparation.** Qwen2.5-VL-7B receives cold-start training on over 66K turns/10K correct trajectories, followed by DAPO with correctness, format and teacher-timing rewards.

**Controlled comparison.** After the same SFT, GRPO/DAPO score 47.1/54.6 on VideoMMMU and 31.3/35.4 on MINERVA.

**Evaluation protocol.** Video-MME uses video without subtitles and WorldSense without audio. Default chunking/sampling follows training. LVBench averages 257.4 frames and 16.6 turns.

**Benchmarks.** 9 benchmarks including LVBench / MINERVA / MLVU-test / VideoMMMU

**Metrics.** Accuracy, observed frames, turns and correctness-gated answer-timing IoU

**Comparison conditions.** Timing rewards apply to correct answers, with IoU=min(M, T)/max(M, T). Report cumulative video costs alongside the per-turn memory bound. Equations 8–9 use intervals starting at the first chunk and set the timing reward to 0.5×IoU×1[correct answer], giving zero for an incorrect answer.

**Relevant sections.** §III-A–C, §IV-A/C Tables V–VII; Eq. (8–9)

### VITAL: Thinking With Videos: Multimodal Tool-Augmented Reinforcement Learning for Long Video Reasoning

CVPR 2026 · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Thinking_With_Videos_Multimodal_Tool-Augmented_Reinforcement_Learning_for_Long_Video_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Thinking_With_Videos_Multimodal_Tool-Augmented_Reinforcement_Learning_for_Long_Video_CVPR_2026_paper.pdf) · [Code](https://github.com/zhang9302002/ThinkingWithVideos/tree/87945c8502d81c55d601b7037ba0c64057f8ac51)

Retrieves new frames through multi-turn video cropping, training localization, question answering and evidence-based answering with task-IoU scaling and difficulty weights.

**Mechanism.** Acquires new frames through multi-turn video cropping, training localization, answering and evidence-based answering with task-IoU scaling and sample-difficulty weights.

**Training and preparation.** Qwen2.5-VL-7B uses 72K SFT and 110K RL examples across four tool/tool-free stages, 1 epoch each and 640 GPU-hours total.

**Controlled comparison.** Under the same Think setting in Table 5, GRPO/DGRPO yield LVR accuracy of 66.0/70.2 and VidCh mIoU of 25.8/28.8. Adding tool training gives 79.3/35.0.

**Evaluation protocol.** Uses G=8 and temperature=1.0, separating tool-free/tool training. Data-composition ablations use 73K examples; the full 182K setting has a different scale.

**Benchmarks.** LVR / VidChapters-7M / VideoMMMU / Charades-STA and related evaluations

**Metrics.** QA accuracy, temporal mIoU/recall, and separate localization/answer scores for grounded QA

**Comparison conditions.** Tool settings add observations and training, so total budgets are unmatched. In the pinned core_algos.py DGRPO implementation, group centering and optional standard-deviation normalization precede multiplication by w=(1+clip(2−group mean,0,1))/2. The weight is 1 for a mean ≤1 and .5 for a mean ≥2. The paper algorithm scales rewards before GRPO, where group standardization approximately cancels a common positive scale, so the orders differ. Stage 2/4 example scripts both point train and validation to the same data path. Stage 2 overrides its tool configuration with null and sets max_turns=0, while stage 4 sets 2. These examples do not establish test-set leakage.

**Relevant sections.** §3.1–3.3, §4.1/4.3 Tables 5–8; Algorithm 1

### VideoReasoner: Incentivizing Versatile Video Reasoning in MLLMs via Data-Efficient Reinforcement Learning

CVPR 2026 · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Incentivizing_Versatile_Video_Reasoning_in_MLLMs_via_Data-Efficient_Reinforcement_Learning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Incentivizing_Versatile_Video_Reasoning_in_MLLMs_via_Data-Efficient_Reinforcement_Learning_CVPR_2026_paper.pdf)

Jointly trains answers, relative temporal intervals and key elements. Inference combines localization and semantic keyframes, sampling key regions densely and other regions sparsely.

**Mechanism.** Jointly trains answering, relative temporal intervals and key elements, combining temporal localization and semantic keyframes with dense sampling in key regions and sparse sampling elsewhere.

**Training and preparation.** Updates all Qwen2-VL-7B-Base parameters, using 3K three-task cold-start examples and 5K QA/grounding examples for multitask GRPO, with task-specific prefixes for same-video questions.

**Controlled comparison.** In Table 6, QA-only/QA+TG yield Video-MME scores of 60.2/60.8. On LVBench, final keyframes/keyframes+events score 44.6/42.8.

**Evaluation protocol.** Each training/inference invocation samples 64 frames. RL masks QA/TG task-prefix losses, and temporal predictions use relative start/end ratios.

**Benchmarks.** Video-MME / LongVideoBench / MLVU / LVBench / Charades-STA

**Metrics.** QA accuracy; Charades mIoU and R1@0.3/0.5/0.7; VideoHallu reported separately

**Comparison conditions.** Count localization, encoding and repeated calls alongside the final 64 frames. Separate Instruct/Base backbones when interpreting results from 8K additional examples.

**Relevant sections.** §3.2–3.4, §4.1/4.3 Tables 3, 6–7

### VideoP2R: VIDEOP2R: Video Understanding from Perception to Reasoning

CVPR Findings 2026 · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Jiang_VIDEOP2R_Video_Understanding_from_Perception_to_Reasoning_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Jiang_VIDEOP2R_Video_Understanding_from_Perception_to_Reasoning_CVPRF_2026_paper.pdf)

Separates observation from think/answer outputs, computing perception and reasoning rewards and group advantages independently for their corresponding tokens.

**Mechanism.** Separates observation and think/answer, computing perception/reasoning rewards and group advantages independently for the corresponding tokens.

**Training and preparation.** Qwen2.5-VL-7B-Instruct uses 162K process-CoT examples for 1 SFT epoch, followed by 1000 PA-GRPO updates on 260K original VQA examples.

**Controlled comparison.** In Table 2, process-agnostic GRPO averages 56.4 and PA-GRPO 58.7 on the same backbone; unsegmented reward application gives 57.4. Removing length rewards raises VSI from 36.8 to 40.0.

**Evaluation protocol.** Normalizes perception/reasoning advantages separately, with lengths 128–320 and 320–512. A unified evaluation-frame budget is unspecified in the main text; equal-frame comparisons require explicit configurations.

**Benchmarks.** VSI-Bench / VideoMMMU / MMVU / VCR-Bench / MVBench / TempCompass / Video-MME

**Metrics.** Accuracy and mean across 7 tasks; segmented-reward, advantage-collapse and reasoning/answer-mismatch diagnostics

**Comparison conditions.** The perception judge reads observations, questions and answers to assess textual answerability. Assess video factuality separately. Length rewards have task-dependent effects. Formal publication is CVPR Findings.

**Relevant sections.** §3.1–3.2, §4, §5.2–5.4 Table 2; Eq. (3–7)

### Video-ToC: Video-ToC: Video Tree-of-Cue Reasoning

arXiv · Preprint · 2026-04-22 (first submission) · Read version: 2604.20473v1

[Paper](https://arxiv.org/abs/2604.20473) · [PDF](https://arxiv.org/pdf/2604.20473v1) · [Code](https://github.com/qizhongtan/Video-ToC)

Builds shot trees and traces answer-related leaves into hierarchical localization narratives. RL estimates need from 8 direct-answer trials and reapplies need weights after group normalization.

**Mechanism.** Builds shot trees for supervision, tracing answer-related leaves into hierarchical localization narratives. RL estimates need from 8 direct-answer trials and reapplies need weights after group normalization.

**Training and preparation.** Qwen2.5-VL-7B uses 1000 tree-localization SFT examples and 2000 RL examples, filtering direct-answer difficulty below 0.2 or above 0.8. Eq. 11 explicitly restores sample weights.

**Controlled comparison.** Table IV fixes 16 frames: single/tree-clue SFT scores MMVU 61.8/65.3 and VideoMME 54.5/56.6. Table V ordinary/need-weighted GRPO gives 65.6/66.1 and 57.6/58.6.

**Evaluation protocol.** Ablations use 16 uniform frames. SFT uses Qwen2.5-VL-7B as the MLLM and Llama-3.3-70B for annotation; need estimation uses M=8.

**Benchmarks.** 6 video tasks including MMVU / MVBench / VideoMME, plus VideoHallucer

**Metrics.** QA accuracy and hallucination metrics, evaluating supervised clue localization separately from actual runtime evidence acquisition

**Comparison conditions.** The tree generates supervised trajectories; runtime evidence access needs its own trace. Need is estimated from backbone direct-answer errors. Explicit advantage reweighting restores a scale otherwise removed by group standardization of binary rewards.

**Relevant sections.** §III-B–C, §IV-B/D, Eqs. 3–12 and TablesIII–V

### EVA: EVA: Efficient Reinforcement Learning for End-to-End Video Agent

CVPR 2026 · Main conference · 2026-03-24 (first submission) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_EVA_Efficient_Reinforcement_Learning_for_End-to-End_Video_Agent_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_EVA_Efficient_Reinforcement_Learning_for_End-to-End_Video_Agent_CVPR_2026_paper.pdf) · [Code](https://github.com/wangruohui/EfficientVideoAgent)

Starts from the question alone and plans frame intervals, counts and resolution, with SFT, KTO and GRPO training.

**Mechanism.** Uses summary–plan–action–reflection, with the first plan based on the question before video observation.

**Training and preparation.** Qwen2.5-VL-7B receives SFT on 10k examples and KTO on 11k; RL includes open and multiple-choice questions.

**Controlled comparison.** Table 1 lists EVA at 51.0%/10.3k visual tokens and the 32-frame Qwen2.5-VL baseline at 49.2%/21.0k. The prose separately reports 51.8%/6.2k; the figures disagree. Table 2 reports MLVU scores of 52.3/57.4/68.3 for SFT/KTO/GRPO.

**Evaluation protocol.** KTO uses correct/incorrect trajectories; GRPO uses ROUGE for open answers and correctness rewards for multiple-choice answers, on 32 H100 units.

**Benchmarks.** LSDBench / MLVU / Video-MME / LVBench

**Metrics.** Accuracy, visual tokens, actual frames and equivalent frames reported separately

**Comparison conditions.** EVA frame counts in the table are estimated at 650 tokens per frame; actual resolution varies. Stage comparisons also change sampling budgets, limiting attribution to training alone.

**Relevant sections.** §3.1–3.3, §4.1–4.3 Tables 1–2

### VideoTemp-o3: VideoTemp-o3: Harmonizing Temporal Grounding and Video Understanding in Agentic Thinking-with-Videos

ICML 2026 · Main conference · 2026-02-08 (first submission) · Read version: 2602.07801v4

[Paper](https://proceedings.mlr.press/v306/liu26ej.html) · [PDF](https://arxiv.org/pdf/2602.07801v4) · [Project](https://liuwq-bit.github.io/VideoTemp-o3)

Unifies temporal localization and answering, supervising only final localization and final-answer turns during SFT. RL subtracts an extra 0.1 for intervals below 0.1 IoU to discourage arbitrary cropping.

**Mechanism.** Unifies localization and answering, supervising only final localization/answer turns in SFT. RL subtracts 0.1 for intervals below 0.1 IoU to discourage arbitrary cropping.

**Training and preparation.** Qwen2.5-VL-7B uses 79.2K SFT and 6K RL examples with ms-swift/vLLM multi-turn execution. The recorded arXiv body version and ICML publication identity remain separate.

**Controlled comparison.** Table 4 full/removing unified masking gives ReXTime mIoU 29.5/18.8 and answer accuracy 74.4/70.6. Removing localization data gives mIoU 13.0 with answer accuracy 73.3.

**Evaluation protocol.** Mixes tool-free, single-crop and multi-crop trajectories; grounding and QA share a format. Uses λ=σ=0.1, jointly recording temporal mIoU and answer accuracy.

**Benchmarks.** VideoTemp-Bench / NextGQA / ReXTime / Charades-STA / ActivityNet-MR and long-video QA

**Metrics.** QA accuracy, temporal mIoU/R@IoU, video-duration breakdowns and cropping ratios

**Comparison conditions.** Interval-answerability filtering uses a teacher and known answers. Evaluate necessity and alternative evidence separately. Final-two-turn supervision and the tested IoU penalty target specific training errors and cropping behaviors.

**Relevant sections.** §3.1–3.3, §4.1–4.2, §5.1/5.3 and Tables 3–4/Eqs. 5–6

### LongVT: LongVT: Incentivizing "Thinking with Long Videos" via Native Tool Calling

CVPR 2026 · Main conference · 2025-11-25 (first submission) · Read version: CVPR official PDF

[Paper](https://arxiv.org/abs/2511.20785) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_LongVT_Incentivizing_Thinking_with_Long_Videos_via_Native_Tool_Calling_CVPR_2026_paper.pdf) · [Code](https://github.com/EvolvingLMMs-Lab/LongVT/tree/08d755b973e4ad990ac5cdd64fb992c804d840db) · [Project](https://evolvinglmms-lab.github.io/LongVT/)

Uses native crop_video actions for dense local observations, learning global-to-local reasoning through SFT, GRPO and retraining on successful trajectories.

**Mechanism.** Previews globally before proposing temporal windows and resampling locally, combining answer, format and temporal-IoU rewards; RFT uses correct trajectories with IoU≥0.3.

**Training and preparation.** Qwen2.5-VL-7B uses 247996 SFT, 1667 RL and 15353 RFT examples, with task and training-stage ablations.

**Controlled comparison.** Dense-frame SIAH scores progress 34.8→35.9→42.0, while LVBench scores progress 41.1→41.4→41.3.

**Evaluation protocol.** The CVPR SIAH version contains 652 questions. Separate sparse 64-frame and dense 512/768-frame settings. Video-MME includes subtitles; count local-tool sampling separately.

**Benchmarks.** Video-MME / VideoMMMU / LVBench / VideoSIAH-Eval

**Metrics.** QA accuracy and component averages; Charades-STA R@IoU and mIoU reported separately

**Comparison conditions.** Keep the CVPR body's 652 questions separate from the arXiv abstract's 1280. Stage-wise effects vary by task.

**Relevant sections.** CVPR official PDF §3.2–3.3, §4.1–4.3, §5.1/5.3 Tables 1–3

### ReWatch-R1: ReWatch-R1: Boosting Complex Video Reasoning in Large Vision-Language Models through Agentic Data Synthesis

ICLR 2026 · Main conference · 2025-09-28 (first submission) · Read version: 2509.23652v2

[Paper](https://arxiv.org/abs/2509.23652) · [PDF](https://arxiv.org/pdf/2509.23652v2) · [Code](https://github.com/alibaba/ReWatch-R1) · [Project](https://rewatch-r1.github.io/)

Synthesizes replay trajectories through simulated retrieval within detailed captions, jointly rewarding observation consistency, observation answerability and final correctness.

**Mechanism.** Reasoner/Observer retrieves times and segments from captions, with a text-only ReAct policy and correctness-gated observation/reasoning rewards.

**Training and preparation.** Qwen2.5-VL-7B receives multitask SFT followed by GRPO, with reward r=correctness×(1+observation+reasoning)+format.

**Controlled comparison.** At 192 frames, ordinary RL scores 34.86 and O&R scores 35.51, with SFT scoring 33.25.

**Evaluation protocol.** Reports 192/384-frame settings separately. SFT includes 10k captions, 170k QA and 135k CoT examples; † marks same-training-data baselines.

**Benchmarks.** VCR-Bench / MINERVA / Video-Holmes / VideoMathQA / CG-AV-Counting

**Metrics.** Accuracy by benchmark and a five-benchmark mean; caption-consistency and answerability of textual observations serve as training rewards

**Comparison conditions.** O&R uses detailed captions and judges. Track actual frame acquisition separately from process labels, and distinguish ICLR publication identity from arXiv v2.

**Relevant sections.** arXiv v2 §2.3, §3.1–3.2, §4.1 Table 1; Eq. (17–21)

## Evidence verification and interpretable reasoning

### VideoTrace-R1: VideoTrace-R1: Long Video-based Retrieval-Augmented Generation via Reinforcement Learning

ICML 2026 · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/cao26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cao26m/cao26m.pdf)

Extracts entities, times and short causal trajectories from frames and subtitles with a fixed visual model, rewarding four reasoning-block types through temporal, entity, order and contiguous-subchain checks.

**Mechanism.** Extracts entities, times and short causal trajectories from frames/subtitles using a fixed visual model, rewarding four reasoning-block types through time, entity, order and contiguous-subchain checks.

**Training and preparation.** SFT followed by GRPO with answer-correctness and trajectory rewards. The structured index also serves independently as a retrieval adapter.

**Controlled comparison.** In Table 3, full/removing TRT yields 72.5/69.7 on MLVU, 74.7/72.3 on VideoMME and 66.1/62.7 on LongVideoBench. Corresponding SFT-only scores are 71.2/73.5/65.0.

**Evaluation protocol.** The four checks award 0.1/0.1/0.2/0.3. The main formula uses aggregate group advantages; VideoP2R separately defines token-specific advantages.

**Benchmarks.** MLVU / VideoMME / LongVideoBench and related evaluations

**Metrics.** Answer accuracy and trajectory-check pass rates, with actual evidence-support rates evaluated separately

**Comparison conditions.** Check original-video factual support separately from agreement with an automatic index. Time membership measures record overlap. Relating per-block credit descriptions to aggregate advantages requires implementation-level correspondence.

**Relevant sections.** §3.1–3.2, Algorithm 1, §4.1 and Table 3

### Open-o3-Video: Open-o3-Video: Grounded Video Reasoning with Explicit Spatio-Temporal Evidence

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/meng26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/meng26e/meng26e.pdf) · [Project](https://marinero4972.github.io/projects/Open-o3-Video/)

Generates explicit reasoning with objects, boxes and timestamps. Sequence-level GSPO gradually tightens temporal proximity and rewards spatial boxes when timestamps match.

**Mechanism.** Generates explicit object/box/timestamp reasoning, optimizing complete sequences with GSPO, tightening temporal proximity gradually and rewarding spatial boxes when times match.

**Training and preparation.** Qwen2.5-VL-7B uses STGR-CoT 30K cold-start examples and STGR-RL 36K, mixing 5.9K new spatiotemporal examples with existing temporal/spatial/QA data.

**Controlled comparison.** Table 4 enables adaptive timing and gating for mAM 33.7/mLGM 46.6. Removing adaptive timing yields 33.0/45.2; removing gating 32.3/44.9. Under matched SFT+RL, GSPO gains 0.9/1.3 over GRPO.

**Evaluation protocol.** Temporal supervision includes intervals, points and unspecified times. V-STAR evaluates answers, tIoU and vIoU separately, distinguishing 16-frame reproduced baselines from original-paper results.

**Benchmarks.** V-STAR what–when–where and what–where–when; general video QA separately reported

**Metrics.** V-STAR arithmetic-mean mAM and modified log-geometric-mean mLGM, with What accuracy and temporal/spatial IoU separately reported

**Comparison conditions.** Explicit timestamps/boxes and runtime acquisition of new visuals are different operations. Evaluate causal reasoning fidelity separately from overlap/ROUGE rewards. Retain task-specific controls for temporal-only or spatial-only supervision.

**Relevant sections.** §3.1–3.2, §4.1–4.3, §5.1–5.2 and Tables 1/3–4

### VideoSEAL: VideoSEAL: Mitigating Evidence Misalignment in Agentic Long Video Understanding by Decoupling Answer Authority

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/qiu26v.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiu26v/qiu26v.pdf) · [Code](https://github.com/Echochef/VideoSEAL)

Separates search planning from answering authority. A textual planner retrieves offline 16-second indexes, while a fixed visual inspector sees only current evidence and the original question, controlling sufficiency, stopping and final answers.

**Mechanism.** Separates search planning and answer authority: a text planner retrieves 16-second offline indexes, while a fixed visual inspector sees current evidence/original questions and controls sufficiency, stopping and final answers.

**Training and preparation.** Qwen3-8B planner plus Qwen2.5-VL-7B inspector uses at most 64 frames per inspection. GRPO updates the planner while captioning, embedding, retrieval filters and inspection stay fixed, separating answer/evidence reward and architectural effects.

**Controlled comparison.** Table 3 matches LVBench backbone/retrieval: coupled→decoupled scores 48.2→54.1 with answer rewards and 50.2→55.1 with evidence rewards; the latter gives Gt 52.8% and Ht 40.6%.

**Evaluation protocol.** Prioritize the 2×2 architecture/reward table, separating Gt/Gs and conditional hallucination Ht/Hs. The pinned script sets Qwen3-8B as actor; visual inspection uses an external OpenAI-compatible API with Qwen2.5-VL-7B.

**Benchmarks.** LVBench / MLVU / VideoMME without subtitles / LongVideoBench

**Metrics.** Answer accuracy, Gt/Gs, Ht/Hs, search turns and frames per invocation

**Comparison conditions.** INSPECT_MAX_TOTAL_IMAGES=64 limits one call, separately from question-wide/offline-index budgets. The training interface separates text actors and external visual inspectors. Evaluate original-video truth independently of inspector/judge agreement.

**Relevant sections.** §3.1 diagnostics, §4.1–4.4, §5, Tables 1–4; run_video_workflow_grpo.sh and tool_agent.py; body §4.1–4.4

### Anom-π: Learning to Watch: Active Video Anomaly Understanding via Interleaved Policy Optimization

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/mo26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mo26b/mo26b.pdf)

Uses THINK for hypotheses and BACKTRACK/EXPAND/SAMPLE for evidence gathering before autonomous FINAL stopping, ranking trajectories by answers, format, query novelty, hypothesis revision and step cost for iDPO.

**Mechanism.** THINK maintains hypotheses, BACKTRACK/EXPAND/SAMPLE revisit or extend evidence, and FINAL stops autonomously. iDPO ranks trajectories by answers, format, query novelty, hypothesis revision and step costs.

**Training and preparation.** Qwen3-VL-2B uses approximately 3500 examples and 2 H800 units. Each episode starts with 16 frames and can add 16, sampling current-policy rollouts for preferences; initial Nbuf steps are cost-free.

**Controlled comparison.** Table 3 fixes at most 32 frames: one uniform observation gives XD AP 65.99 versus active 72.29. Table 4 DPO without curiosity 66.57→iDPO 72.29, with interaction rate 36.50%→11.74%. Appendix Table 14 fixes L=16 on XD-Violence: evaluation strides 1/8/16 yield frame AP 74.57/72.29/69.89, in subsampled frames. Dense overlap increases coverage and evaluation cost. Table 13 reports terminal-only ranking 66.87 AP, no interaction cost 70.04 and extreme utility pairs 71.80; full iDPO is 72.29.

**Evaluation protocol.** Samples one original frame per 16, builds 16-sample clips with stride 8, and scores normal frames 0, anomalous intervals 1 and other same-clip frames .5, averaging overlaps. Separate video/frame AP.

**Benchmarks.** XD-Violence / UCF-Crime / UBnormal / CSAD

**Metrics.** Frame AP/AUC, video AP, interaction rate and actual invocation/frame costs

**Comparison conditions.** Information-gain rewards proxy new action-location pairs and hypothesis-state changes. Information-theoretic entropy reduction is a different quantity. EXPAND accesses additional clips, and optimal-stopping conclusions retain policy/environment assumptions.

**Relevant sections.** §3.2–3.4, §5.1–5.4, Tables 2–5

### Video-BCI: Video-BCI: Bayesian Cognitive Integration of Self-Prior Hypotheses for Video Understanding

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/xi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xi26a/xi26a.pdf)

Samples prior answer/reasoning sets H from the same backbone and exposes H to the policy. Correct-answer DUS rewards combine group entropy and minority status, while PTS encourages high-quality prior reasoning paths.

**Mechanism.** Samples prior answer/reasoning sets H from the same backbone and exposes H to the policy. Correct-answer DUS rewards use group entropy/minority status; PTS favors high-quality prior reasoning paths.

**Training and preparation.** Qwen2.5-VL-7B uses question/answer pairs from Video-R1-260K without additional SFT, 16 training frames, 8 priors×8 rollouts and 16 A100 units. Inference uses 16/32/64-frame settings.

**Controlled comparison.** Table 2 fixes 16 frames: standard BCI-GRPO VideoMME 53.5→DUS 58.0→full 58.7. DUS exceeds full on VSI 36.2/35.7 and MMVU 68.0/67.8.

**Evaluation protocol.** Approximates priors with original-model samples. DUS activates on correct answers and defines strength differently for multiple-choice and open generation.

**Benchmarks.** VSI-Bench / VideoMMMU / MMVU-MC / MVBench / TempCompass / VideoMME

**Metrics.** Task accuracy, self-prior distribution/path measures, total model calls and output tokens

**Comparison conditions.** Bayesian framing interprets a finite empirical prior. Account for 8 prior generations and extra context alongside frame counts. Gains vary by task, and single-answer-set entropy normalization retains an implementation-sensitive boundary.

**Relevant sections.** §3.1–3.2, §4.1–4.4, Table 2

### VideoXAgent: Online Video Agent Harness for Long Video Understanding

arXiv · Preprint · 2026-09-11 (first submission) · Read version: 2609.12818v1

[Paper](https://arxiv.org/abs/2609.12818) · [PDF](https://arxiv.org/pdf/2609.12818v1) · [Project](https://go-agent-x.github.io/video_agent_harness/)

Starts with a complete video file and a question, invoking visual, scripting and domain tools on demand under objective-observation and budget prompts.

**Mechanism.** Orchestrates heterogeneous experts through ReAct, records temporal/regional evidence, checks conflicts and uses budget prompts to encourage stopping.

**Training and preparation.** Coordinates existing models and tools at inference with their existing parameters.

**Controlled comparison.** On the same 217 questions and backbone, budget prompting changes nontermination from 14.7 to 0% and accuracy from 35.0 to 43.8%.

**Evaluation protocol.** Explores a supplied complete file on demand, with a default budget limit of 125. Loop sensitivity uses a separate 217-question stress subset. L=125 counts model steps, tool-call messages and tool executions. Warnings fire once at 65%/80%/90%; tools are disabled for the final answer when another round no longer fits. Table 5 counts unanswered cases as incorrect on the paired 217-question set.

**Benchmarks.** Video-MME-long / LongVideoBench-long / LVBench / MINERVA

**Metrics.** Accuracy, confidence intervals, nontermination rate and context tokens

**Comparison conditions.** Treat L=125 as a tested budget setting rather than an established statistically optimal choice. Full costs include tools, modeling and end-to-end execution alongside context tokens.

**Relevant sections.** Method and evidence-prompting sections; budget analysis Tables 4–5

### RLER: Reinforce to Learn, Elect to Reason: A Dual Paradigm for Video Reasoning

CVPR 2026 · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Reinforce_to_Learn_Elect_to_Reason_A_Dual_Paradigm_for_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Reinforce_to_Learn_Elect_to_Reason_A_Dual_Paradigm_for_CVPR_2026_paper.pdf)

Trains structured responses with frame citations, moderate length and reduced repetition, then combines candidate scores and frame-set agreement for voting and one self-check.

**Mechanism.** Trains structured frame citations, moderate length and reduced repetition, then votes using candidate scores and frame-set consistency before one self-check.

**Training and preparation.** GRPO on Qwen2.5-VL-7B with correctness/format-gated frame and length rewards; inference uses Kmax=8 and 3.1 candidates on average.

**Controlled comparison.** In Table 3, evidence-weighted/ordinary-majority voting yield LVBench scores of 50.7/48.3 at mean K=3.1. Fixed K=8 scores 43.9 on VSI; adaptive K scores 43.3.

**Evaluation protocol.** Reward ablations fix the inference procedure; inference ablations fix other settings. Removing input diversity also changes K to 1, altering computation.

**Benchmarks.** 8 benchmarks including VSI-Bench / VideoMMMU / MVBench / LVBench

**Metrics.** Accuracy, mean candidates, citation validity/coverage proxies and redundancy, with causal grounding evaluated separately

**Comparison conditions.** Frame rewards check valid indices and citation counts. Evaluate actual frame support independently of citation validity, consensus, confidence and length proxies.

**Relevant sections.** §4.1–4.2, §5.3 Tables 2–5; Eq. (7–18)

### EARL: Select Less, Reason More: Prioritizing Evidence Purity for Video Reasoning

CVPR 2026 · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Select_Less_Reason_More_Prioritizing_Evidence_Purity_for_Video_Reasoning_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Select_Less_Reason_More_Prioritizing_Evidence_Purity_for_Video_Reasoning_CVPR_2026_paper.pdf)

Locally resamples around selected keyframes and trains evidence selection through joint action, keyframe-set IoU and answer rewards.

**Mechanism.** Selects keyframes and locally resamples nearby times, combining action, keyframe-set IoU and answer rewards to improve evidence purity.

**Training and preparation.** Qwen2.5-VL-7B-Instruct uses 3.8K SFT and 8.3K RL examples. GPT-4o proposes keyframes and humans remove unrelated candidates.

**Controlled comparison.** In Table 2, removing/retaining the IoU condition in correctness rewards scores 63.9/64.9 on Video-MME and 44.7/46.2 on LVBench. Fixed/dynamic weights yield LVBench 45.2/46.2.

**Evaluation protocol.** Starts with ≤32 frames and allows at most 2 selection actions, each adding ≤16 frames. A correct answer with IoU<0.5 receives 0.5; an incorrect answer receives −1.

**Benchmarks.** MLVU / Video-MME / LongVideoBench / LVBench / MVBench

**Metrics.** QA accuracy, discrete keyframe-set IoU separately from temporal-interval IoU, action counts and additional-observation budgets

**Comparison conditions.** The main table's 32 frames are initial inputs, with two further acquisitions of at most 16 frames each. Annotation-set agreement measures selected evidence overlap; necessity, uniqueness and alternative evidence require separate tests.

**Relevant sections.** §3–4.2, §5.1/5.3 Tables 2–3; Eq. (5–9)

### Act2See: Act2See: Emergent Active Visual Perception for Video Reasoning

CVPR 2026 · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Q._Act2See_Emergent_Active_Visual_Perception_for_Video_Reasoning_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Q._Act2See_Emergent_Active_Visual_Perception_for_Video_Reasoning_CVPR_2026_paper.pdf)

Invokes real video-frame retrieval or conditional image generation within textual reasoning, adding new images before a second answering turn.

**Mechanism.** Calls real video-frame retrieval or conditional image generation during textual reasoning, inserting a new image before a second answering turn. Generation first retrieves a conditioning frame with TFVTG at 3 fps, then uses SD3.5 Large with the text query; initial frames use 1 fps. Eq. 1 supervises text and tool-query tokens while excluding inserted frames. Training filters by correct answers, BGE-M3 similarity >.8 to human CoT and format, with at most two regenerations; 100 examples were manually checked.

**Training and preparation.** Qwen3-VL-8B-Thinking uses 3373 SFT trajectories, including 1608 with frames. TFVTG retrieves at 3 fps and Stable Diffusion3.5 generates images.

**Controlled comparison.** Table 8 fixes 1K SFT examples and 1 fps: text CoT scores 71.9, retrieval-only 72.8, generation-only 72.4, and both 73.7 on Video-MME. The full 3373-example main result is 74.2.

**Evaluation protocol.** Initial input is 1 fps and retrieval 3 fps. The two-turn process inserts at most one frame. EgoNormia requires both behavior and explanation correctness; Video-MME uses video without subtitles.

**Benchmarks.** Video-MME / VideoEspresso / EgoNormia / VCR-Bench / ViTIB

**Metrics.** Accuracy by benchmark, tool-call frequency/type, with real-frame evidence and generated counterfactual frames distinguished

**Comparison conditions.** Generated frames provide hypothetical assistance; retrieved frames provide original-video observations. SFT/RL comparisons also change data and tools, so interpret training effects within those configurations.

**Relevant sections.** §2/3.1–3.4, §4.5 Tables 6–8; Algorithm 1

### VideoHV-Agent: Think, Then Verify: A Hypothesis-Verification Multi-Agent Framework for Long Video Understanding

CVPR 2026 · Main conference · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Think_Then_Verify_A_Hypothesis-Verification_Multi-Agent_Framework_for_Long_Video_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Think_Then_Verify_A_Hypothesis-Verification_Multi-Agent_Framework_for_Long_Video_CVPR_2026_paper.pdf)

Uses four prompted roles to convert options into testable hypotheses, refine discriminative clues, localize and describe evidence with VERIFIED/PARTIAL/NOT_VERIFIED feedback, and integrate or refine the answer.

**Mechanism.** Four prompted roles convert options into hypotheses. A Judge refines discriminative clues, a Verifier localizes/describes evidence with VERIFIED/PARTIAL/NOT_VERIFIED states, and an Answer role integrates or refines hypotheses.

**Training and preparation.** Uses fixed GPT-4o roles at 1 FPS, with LaViLa precaptions for EgoSchema and CogAgent for NExTQA/IntentQA. Question-conditioned summaries require query-time processing.

**Controlled comparison.** Table 4's EgoSchema setting scores 81.0 full, 76.0 without hypotheses, 78.6 without clues and 74.0 without verification states. Table 5 gives 123.66 s/question versus VideoAgent 129.46 s under their reported budgets.

**Evaluation protocol.** All videos receive initial frame captions, followed by detailed GPT-4o descriptions after clue localization. Compare four-role systems with single-role controls under matched total calls.

**Benchmarks.** EgoSchema 500 publicly labeled questions / NExTQA-val and ATP-hard / IntentQA-test

**Metrics.** Multiple-choice accuracy, maximum/actual loops and per-question latency, separating caption preprocessing from later calls

**Comparison conditions.** The 81.0 result uses publicly labeled EgoSchema subsets, separately from all 5000 questions. Revisiting and role calls change costs. Model VERIFIED states require independent original-frame checks for factual/causal claims.

**Relevant sections.** §3.2–3.3, §4.1–4.5, Tables 1/4–5

### LensWalk: LensWalk: Agentic Video Understanding by Planning How You See in Videos

CVPR 2026 · Main conference · 2026-03-25 (first submission) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_LensWalk_Agentic_Video_Understanding_by_Planning_How_You_See_in_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_LensWalk_Agentic_Video_Understanding_by_Planning_How_You_See_in_CVPR_2026_paper.pdf) · [Project](https://likanchuan09171.github.io/LensWalk/)

Lets a reasoner specify observation intervals and sampling density, gathering timestamped evidence through scanning, local focusing and cross-segment verification.

**Mechanism.** Alternates Reasoner and Observer, maintaining cross-turn consistency through temporal anchors and a subject table. The reasoner specifies temporal scope and sampling density. Tools include Scan/Search, Segment Focus and Stitch Verify. Timestamp anchors and a subject table retain evidence across turns.

**Training and preparation.** Requires no fine-tuning; reasoning and visual-observation models can be replaced independently.

**Controlled comparison.** With the same observer, o3 gives a +6.9-point gain while Qwen3 gives +0.1 percentage points. Table 3 fixes GPT-4.1 as observer on VideoMME long: 63.1 baseline, 70.0 with o3 and 63.2 with Qwen3-235B-A22B as reasoner. With Qwen2.5-VL-72B as observer, Qwen3 changes 63.1 to 62.5.

**Evaluation protocol.** Controls scan intervals, FPS and frame counts; ablates cross-segment verification and temporal/entity memory.

**Benchmarks.** Video-MME-long / LVBench / VideoMMMU

**Metrics.** Accuracy, total tokens and peak per-turn context

**Comparison conditions.** Active-observation gains depend on planning capabilities and the selected model pairing.

**Relevant sections.** §3.1–3.4, §4 Tables 3–4

## Narrative and domain-specific understanding

### SciVideoBench: SciVideoBench: Benchmarking Scientific Video Reasoning in Large Multimodal Models

ICML 2026 · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/deng26w.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/deng26w/deng26w.pdf) · [Project](https://scivideobench.github.io/)

Uses 241 JoVE experiment videos to construct 1000 ten-option questions across physics, chemistry, biology and medicine, testing concepts, hypotheses and quantitative reasoning.

**Mechanism.** Uses 241 JoVE experiment videos to construct 1000 ten-option questions across physics, chemistry, biology and medicine, covering concepts, hypotheses and quantitative reasoning.

**Training and preparation.** A new benchmark generated with video/transcript/paper assistance and human timestamp checks.

**Controlled comparison.** In Table 2, GPT-4o scores 15.8 without video, 24.9 with visual direct answering and 35.0 with visual CoT. Qwen2.5-VL-32B scores 29.7 directly and 20.8 with CoT.

**Evaluation protocol.** Separates no-video, direct and CoT settings. Qwen2.5-VL uses up to 768 frames, InternVideo 512 and LongVA 128, with model-specific frame budgets.

**Benchmarks.** SciVideoBench: mean duration 484 seconds; 1000 questions

**Metrics.** Ten-option accuracy by discipline/reasoning type, visual-blind tests and answerability

**Comparison conditions.** Chance is 10% for ten options, and frame configurations vary by model. Some key values are overlaid onto frames from transcripts; preserve their annotation provenance separately from native visual OCR.

**Relevant sections.** §3.1–3.3, §4.2 and Table 2

### E-VAds: E-VAds: An E-commerce Short Videos Understanding Benchmark for MLLMs

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/liu26ba.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ba/liu26ba.pdf) · [Code](https://github.com/TaobaoTmall-AlgorithmProducts/E-VAds_Benchmark) · [Dataset](https://huggingface.co/datasets/TaobaoTmall-AlgorithmProducts/E-VAds_Benchmark)

Aligns e-commerce video, ASR, OCR and product metadata by second, evaluating perception, cross-modal matching, marketing logic, consumer insight and rule labels, with multigranularity E-VAds-R1 scoring.

**Mechanism.** Aligns e-commerce video, ASR, OCR and product metadata by second, evaluating perception, cross-modal matching, marketing logic, consumer insights and rule labels through multigranularity E-VAds-R1 scoring.

**Training and preparation.** Author statistics report 3961 videos, approximately 50 hours and 19785 questions. The README lists SFT 376 videos/1880 questions, RL 196/980 and Test 3389/16925, matching body Table 1. Uses 10 SFT epochs, 2 RL epochs and 16 H20 units.

**Controlled comparison.** Table 4 fixes E-VAds-R1: Video/Video+ASR Strict scores are 0.257/0.320 and R5 scores 0.701/0.736; ASR-only gives 0.162/0.597. Retain each scoring map separately. Section 6.2’s 109.2% is the relative increase in Strict ALL from 0.153 (Qwen3-VL-8B) to 0.320 (E-VAds-R1), an absolute gain of 0.167. RC separately rises from 0.017 to 0.279. The abstract’s commercial-intent wording and the ALL denominator should be distinguished.

**Evaluation protocol.** Annotation alignment uses 1 fps, Whisper-v3-large and Qwen2.5-VL-32B OCR. GPT evaluation uses 48 frames and other models 2 fps; the judge is Qwen3-Coder-Plus.

**Benchmarks.** E-VAds: 8 product domains and 5 open-QA tasks

**Metrics.** Judge x∈{0,.25,.5,.75,1}; Strict, three-level Relaxed-3 and mean Relaxed-5, with ASR/video inputs separated

**Comparison conditions.** Counting the author-released annotation files at the pinned dataset revision gives SFT 1,880 rows/376 video paths, RL 980/196 and Test 16,925/3,389. The three path sets do not overlap; video-content duplication was not tested. Body §5.1 reports 1,980/16,384, conflicting with the files and Table 1. The selected code covers evaluation, with R1 training a separate scope. Rule labels and independent compliance assessments have different roles.

**Relevant sections.** §3.1, §4.1, §5.1–5.3, §6.1/6.4 and Tables 1/4; author README split table, evaluation/eval_qwen3vl_8b.py; body Table 1 and §5.1

### MedScope: MedScope: Incentivizing "Think with Videos" for Clinical Reasoning via Coarse-to-Fine Tool Calling

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/li26jj.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/li26jj/li26jj.pdf) · [Project](https://github.com/SII-WenjieLisjtu/MedScope)

Alternates crop_video and get_frame tools. GA-GRPO supplements answer, format and final-tool localization rewards by modulating signed group-normalized advantages according to localization fidelity.

**Mechanism.** Alternates crop_video and get_frame evidence acquisition. Beyond answer/format/final-tool localization rewards, GA-GRPO modulates signed advantages by localization fidelity after group normalization.

**Training and preparation.** Qwen2.5-VL-7B uses clinical-semantic warm-up, cold starts on 34K tool-CoT and 84K tool-free-CoT examples, then GA-GRPO without KL.

**Controlled comparison.** Figure 5 removes evidence rewards, changing R@0.5 from 40.1 to 33.2 and mIoU 44.3→38.8. Figure 6 favors modulating both advantage signs. Physicians judge 1450 of 1500 generated QA examples supported and correct.

**Evaluation protocol.** crop_video densely samples intervals; get_frame retrieves the nearest 3 frames. Separate in-/out-of-distribution sources, localization IoU and joint Grounded VQA. Signed-fidelity modulation has clipping and lower bounds. Eq. 15 sums trajectory rewards and subtracts the same-query group mean without dividing by the group standard deviation. Eqs. 4–6 multiply tool-using advantages by max(1 + α·clip(f,−c,c), smin) for A≥0 and max(1 − α·clip(f,−c,c), smin) for A<0, with f=Revidence. Tool-free trajectories retain multiplier 1. The objective omits KL.

**Benchmarks.** SVU-31K / ClinVideo-Eval OphVL/MedVideoCap/SurgVidLM; external short-clip VQA separately reported

**Metrics.** Answer judgments, temporal R@IoU/mIoU and grounded QA, separating training localization fidelity from medical factual correctness

**Comparison conditions.** Localization rewards assess the last call of each tool type; trajectory-wide evidence quality needs separate assessment. Clinical video QA and clinical outcomes are different endpoints. Physicians review 500 examples each from different sources.

**Relevant sections.** §3.1–3.4, §4.1/4.3–4.4, Algorithm 1, Eqs. 4–6 and Figures 5–6/Table 5

### PRISM: PRISM: Training-Free Video Anomaly Detection via Intrinsic Statistical Modeling

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/chen26v.html) · [PDF](https://cdn.jsdelivr.net/gh/mlresearch/v306@main/assets/chen26v/chen26v.pdf) · [Code](https://github.com/ytC2026/ICML2026-PRISM)

Estimates covariance from class text and constructs semantic axes from whitened textual anomaly directions. Video features use normalization and normal-center subtraction before axis-probability aggregation and temporal smoothing.

**Mechanism.** Estimates covariance from category text, constructing semantic axes from whitened textual anomaly directions. Video uses normalization/normal-center subtraction before axis-probability aggregation and temporal smoothing. In the pinned Qwen UCF script, the variable precision holds V diag(max(λi+regularizer,10⁻⁷)⁻¹/²)Vᵀ. M6 transforms each anomaly-minus-normal mean and L2-normalizes the axis, then scores centered video features with a temperature-.2 softmax-weighted sum. The script reports M1–M6 ablations and smooths each video with σ=16. The script pools all frames for AUC. AUC_A uses frames from anomalous videos only, including their normal frames. SNR divides the difference of anomalous- and normal-frame score means by the normal-frame standard deviation plus 10⁻⁹.

**Training and preparation.** Keeps Qwen3-VL-Embedding-2B or PE-L14 fixed, fitting text statistics from 20 descriptions/class with λ=.01 and τ=.2 on one RTX4090.

**Controlled comparison.** Table 3 fixes Qwen configuration: global unwhitened UCF AUC 86.15 becomes 87.81 after whitening; unwhitened multiaxis 88.47 becomes full 88.85. XD AP changes 77.30→77.48.

**Evaluation protocol.** Samples every 16 frames with a 7-frame window at stride 1. Table 3 matches encoder/description libraries, keeping PE and Qwen settings separate.

**Benchmarks.** UCF-Crime / XD-Violence / MSAD

**Metrics.** Frame-level ROC-AUC/AP, anomalous-subset AUCa/APa and SNR, retaining benchmark-specific metrics

**Comparison conditions.** Class priors and statistical fitting remain part of the method. The causal boundary of σ16 Gaussian smoothing needs specification for online-alert latency. The restricted Flashback description library differs from its original system.

**Relevant sections.** §3.1–3.3, §4, Table 3

### AD-MIR: AD-MIR: Bridging the Gap from Perception to Persuasion in Advertising Video Understanding via Structured Reasoning

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/xu26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26n/xu26n.pdf) · [Code](https://github.com/Little-Fridge/AD-MIR)

Builds a caption/ASR/OCR hybrid index and subject registry, then uses a ReAct controller to coordinate browsing, clip retrieval, frame inspection and a marketing-communication expert, supporting final interpretations with concrete visual anchors.

**Mechanism.** The offline database combines semantic retrieval with exact lexical matching. Retrieved clips merge when gaps are below 3 seconds or semantic similarity exceeds 0.8. The communication expert combines a 64-frame grid, ASR and a global summary; candidate answers undergo concrete-anchor verification and refinement.

**Training and preparation.** Uses fixed Qwen2.5-VL-7B or o1 through prompted policies, with approximately 8 reasoning turns/question; indexing and high-frequency local evidence acquisition are separately counted.

**Controlled comparison.** Table 3: the same 7B backbone improves from 26.2 to 30.7 strict and 49.0 to 52.1 relaxed; o1 improves from 33.1 to 38.1 strict and 52.4 to 60.0 relaxed. Against DVD, o1-based AD-MIR gains 1.8 strict points, with a question-level paired-bootstrap 95% CI of 0.28 to 3.31 points. Full latency is 93.1/45.5 seconds and token use 174.6K/55.9K for AD-MIR/DVD. Section 3.2 also reports a question-level paired bootstrap on official test predictions: versus DVD, relaxed accuracy gains 9.5 percentage points (95% CI 7.94–11.04, p<10⁻¹⁶); strict gain p≈0.020. Human reference under the same protocol is 51.3% strict and 71.4% relaxed.

**Evaluation protocol.** AdsQA scores five dimensions, VU/ER/TE/PS/AM. Strict accuracy is the proportion receiving judge score 1; relaxed accuracy averages partial credit from 0/0.5/1. Whole-video preprocessing builds a database at 1 FPS; retrieval and dense local inspection are accounted separately. Final visually anchored answers are refined to fewer than 30 tokens.

**Benchmarks.** AdsQA, five dimensions and 38 advertisement categories

**Metrics.** Strict/partial-credit QA scores, full model/tool tokens and latency, and anchor support

**Comparison conditions.** POMDP is an inference formalization. The 0.3-second retrieval stage is one part of complete latency. Intent explanations depend on culture/judging; distinguish object/OCR support from abstract marketing-intent interpretation.

**Relevant sections.** §2.1–2.4, §3.1–3.4, Table 3/efficiency analysis

### StoryVideoQA: StoryVideoQA: Scaling Deep Video Understanding with a Large-Scale, Multi-Genre and Auto-Generated Dataset

arXiv · 2026-06-04 (first submission) · Read version: v1

IJCV 2026 · [Paper](https://arxiv.org/abs/2606.06338) · [PDF](https://arxiv.org/pdf/2606.06338v1) · [Code](https://github.com/nercms-mmap/StoryVideoQA/tree/ec4036e232d68aea9db8c91448bde54d38e9b4ac) · [Journal](https://doi.org/10.1007/s11263-026-02898-w) · [Data](https://huggingface.co/datasets/ZQFive/StoryVideoQA)

Uses StoryMindv2 collaboration to generate questions and answers. PlotTree organizes characters, dialogue and plot into hierarchical summaries for retrieval and answering.

**Mechanism.** Uses explicit character annotations for leaf nodes, recursively condenses a plot tree, and retrieves top-32 nodes across levels.

**Training and preparation.** Evaluates QA synthesis and inference systems separately; inference uses existing captioning, embedding and language models.

**Controlled comparison.** On manually labelled StoryVideoQA-G, PlotTree averages 86.50% with character identification and 82.37% without. Table 10 reports 88.80% for Gemini-3-Flash PlotTree versus 87.96% for frame-input Gemini-3-Flash.

**Evaluation protocol.** The complete set contains over 363K QA pairs; the gold subset contains 6927. Agent comparisons match captions, embeddings and the LLM.

**Benchmarks.** StoryVideoQA / StoryVideoQA-G

**Metrics.** Accuracy across 14 categories, character-recognition ablations and reasoning-architecture ablations

**Comparison conditions.** Table 10 uses the gold subset. Character identification and backbone choice are distinct conditions. Agents also use intermediate representations such as captions, so the difference cannot be attributed to architecture alone.

**Relevant sections.** §4.1, §5.1–5.2, §6.1–6.2.2 Tables 9–10

### AgenticVS: Agentic Video Summarization via Self-Reflecting Multimodal Understanding

CVPR 2026 · Main conference · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_Agentic_Video_Summarization_via_Self-Reflecting_Multimodal_Understanding_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_Agentic_Video_Summarization_via_Self-Reflecting_Multimodal_Understanding_CVPR_2026_paper.pdf)

Predicts importance after aligning video and image representations, verifies suspicious low scores, then recalibrates using global descriptions and CLIP.

**Mechanism.** Runs Summarizer→Verifier→Reflector, recalibrating low-score/low-confidence frames through description-image similarity.

**Training and preparation.** Trains V2I with MSE and residual constraints and supervises summarizer regression. Qwen2.5-VL-7B verification and reflection use fixed parameters.

**Controlled comparison.** On SumMe, τ progresses from 0.230 for concatenation to 0.265 after alignment and 0.274 with verification/reflection.

**Evaluation protocol.** Uses 25/50 videos, eight-frame VideoMAEv2 windows, a CSTA summarizer and CLIP-ViT-B/32 calibration, emphasizing rank correlations.

**Benchmarks.** SumMe / TVSum

**Metrics.** Kendall τ and Spearman ρ, with conclusions tied to rank correlation rather than F1

**Comparison conditions.** Verification and reflection enter jointly in this table. Separate their combined increment from the effects of representation training.

**Relevant sections.** §3.2–3.5, §4.1–4.3 Tables 1–4

### CURVE: CURVE: A Benchmark for Cultural and Multilingual Long Video Reasoning

CVPR 2026 · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_CURVE_A_Benchmark_for_Cultural_and_Multilingual_Long_Video_Reasoning_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_CURVE_A_Benchmark_for_Cultural_and_Multilingual_Long_Video_Reasoning_CVPR_2026_paper.pdf)

Uses native experts from 18 regions to create cultural video questions and human reasoning rationales spanning sports, food, festivals, tourism, rituals and education.

**Mechanism.** Native experts from 18 regions create cultural video questions and human reasoning rationales across sports, food, festivals, tourism, rituals and education.

**Training and preparation.** A benchmark with 540 videos and 2400 questions, 10% sample calibration and continuing review of 50% of data.

**Controlled comparison.** Across six regions, Gemini-2.5-Pro reasoning budgets of 128→2048 tokens change scores from 35.9 to 45.9 before a plateau. Audiovisual inputs improve by 4.32 percentage points on average over video-only inputs.

**Evaluation protocol.** Uses native-language questions/rationales and separates visual/audiovisual inputs. Humans may search the web while keeping ground-truth answers hidden and avoiding LLMs. Control model frames/modalities by setting.

**Benchmarks.** CURVE: 18 regions and 6 domains, with durations from 1 minute to over 1 hour

**Metrics.** Normalized 0/1/2 semantic scores and region-weighted means; overall 45.07 versus human 95.22 belongs to this scoring protocol

**Comparison conditions.** Gemini-2.5-Flash supplies normalized three-level semantic judgments. Human participants can search the web, creating different resource conditions from model evaluation. Regional differences have multiple possible causes.

**Relevant sections.** §3.1–3.2, §4.1–4.2, Table 2/Figs. 4–5

## Benchmark validity and evidence evaluation

### Video-Index: Video-Index: A Curated Meta-Benchmark for Video Understanding

arXiv · 2026-10-01 (first submission) · Read version: v1

[Paper](https://arxiv.org/abs/2610.00960) · [PDF](https://arxiv.org/pdf/2610.00960v1) · [Code](https://github.com/Espere-1119-Song/Video-Index) · [Dataset](https://huggingface.co/datasets/Video-Index/Video-Index)

Audits video benchmarks with option, text, single-frame and temporal-perturbation attacks, then selects questions covering four capability groups.

**Mechanism.** Tests options, text, the item pool, a frame and temporal perturbations. Screening removes items solved from text/options/single frames by Qwen3-VL-8B or from ordered/shuffled 32 frames by Qwen3-VL-2B. After cross-source deduplication, 62,142 items have complete screening and video labels. A deterministic selector composes under source constraints, with bounded red-team retesting and refilling.

**Training and preparation.** Dataset auditing and composition.

**Controlled comparison.** Reports Video and Blind settings together, using shuffled-input and single-frame interventions to diagnose information requirements.

**Evaluation protocol.** Audits 115 English-language multiple-choice benchmarks without audio, sampling up to 300 questions per benchmark in subtask proportions. Gemini 3.5 Flash at 32 frames supplies reference accuracy s*, using 128 frames for long videos near chance. With chance c and ε_l the strongest tested attacker accuracy minus c at level l, the first level satisfying ε_l≥s*−c−0.05 is the break. The final 840 questions form four groups of 210 from 76 sources. Figure 2 starts with 505,518 items, then 381,614 multiple-choice items and 63,630 unique across benchmarks.

**Benchmarks.** Video-Index

**Metrics.** Accuracy, gains over Blind, attack exploitability and temporal perturbations

**Comparison conditions.** Attack coverage determines the tested shortcut set. Figure 2 labels these as successive stages. The abstract mentions 112 sources for the screened pool, while the audit describes 115.

**Relevant sections.** §2–3.1, §5.1–5.3 Table 1

### CG-CoE: Towards Trustworthy Video Anomaly Understanding: A Class-Guided Chain-of-Evaluation Metric and An Anomaly-focused Meta-Benchmark

ICML 2026 · Main conference · 2026-09-29 (official online) · Read version: official PDF

[Paper](https://proceedings.mlr.press/v306/leng26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/leng26a/leng26a.pdf)

Decomposes anomaly-text evaluation into minimal events, strict evidence matching and bounded same-class matching, then computes event precision/recall through bipartite support. AEA/CVP assess metric validity and expression robustness.

**Mechanism.** Decomposes anomaly text into minimal events, strict evidence matches and bounded same-class matches, computing event precision/recall through bipartite support. AEA/CVP assess metric validity and expression robustness.

**Training and preparation.** Uses a fixed DeepSeek-V3 judge. AEA filters 900 prediction/reference pairs from 150 videos to 865; two annotators label independently and resolve differences.

**Controlled comparison.** Table 3 CG-CoE precision/recall correlate with human counterparts at Spearman .800/.813. CVP mean variations are .059/.051. BARTScore varies only .008 but correlates .313/.319 with humans.

**Evaluation protocol.** Two empty event sets receive P/R=1; if only one is empty, both score 0. Cross-category substitutions are disallowed, with many-to-one support counting each event at most once.

**Benchmarks.** Holmes-VAU-derived AEA / controlled variant pairs

**Metrics.** Spearman correlation with human P/R and score variation within expression-perturbation groups, measuring evaluator behavior separately from video-model accuracy

**Comparison conditions.** Evaluation primarily compares predicted/reference text, with evidence spans drawn from those sentences. Assess original-video support separately. Category hints gate matches; empty-event scoring conventions influence results.

**Relevant sections.** §3.2–3.3, §4.1–4.3, §5, Tables 2–3

### MovieRecapsQA: MovieRecapsQA: A Multimodal Open-Ended Video Question-Answering Benchmark

CVPR 2026 · Main conference · 2026-06 (publication month) · Read version: official PDF

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shaar_MovieRecapsQA_A_Multimodal_Open-Ended_Video_Question-Answering_Benchmark_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shaar_MovieRecapsQA_A_Multimodal_Open-Ended_Video_Question-Answering_Benchmark_CVPR_2026_paper.pdf) · [Code](https://github.com/sshaar/MovieRecapsQA/tree/4f038f8ebb4585166169af4cb6a64d59278a5b7a)

Aligns atomic recap-narration facts with scenes from 60 films to create 8231 open questions, scoring factuality and relevance through fact sets, answer claims and dialogue.

**Mechanism.** Extracts atomic recap-narration facts aligned to scenes from 60 films, generating 8231 open questions and scoring factuality/relevance through fact sets, answer claims and dialogue.

**Training and preparation.** Evaluates seven existing MLLMs zero-shot with a GPT-4.1-mini judge and 5 human participants on 118 questions. Defaults to aligned recap clips and movie subtitles.

**Controlled comparison.** Table 4's reference-free factuality scores are GPT-4o 3.99, Qwen2.5VL 3.47 and LLaVA-NeXT 2.96. The human mean 4.01 concerns 118 questions, separately from the 8231-question corpus; HELMET uses a separate scale.

**Evaluation protocol.** Main experiments use aligned recap scenes, with frame-only/dialogue-only settings separately reported. Factuality/relevance use integer 0–5 scores; table± quantities are labeled variance.

**Benchmarks.** MovieRecapsQA: dialogue/vision/multimodal and five reasoning categories

**Metrics.** Factuality/relevance and semantic/reference metrics, retaining human sample sizes, modalities and frame budgets

**Comparison conditions.** Reference-free scoring still uses recap-derived facts/dialogue, while original-frame verification is separate. Models use different frame/native-video capacities. Dataset support for whole films and the main recap-scene experiment define different inputs. The paper reports 60 films and 8,231 QA pairs. The pinned repository README lists 74 recap videos, 1,430 segments and 8,263 QA pairs with wording variants. Keep these source-specific counts separate; external videos and subtitles have their own terms.

**Relevant sections.** §3.1–3.3, §4.2, §5.1–5.3, Table 4

### VideoOdyssey: VideoOdyssey: A Benchmark for Ultra-Long-Context and Omni-Modal Video Understanding

arXiv · 2026-05-21 (first submission) · Read version: v2

[Paper](https://arxiv.org/abs/2605.22907) · [PDF](https://arxiv.org/pdf/2605.22907v2) · [Project](https://videoodyssey-project.github.io/)

Stratifies long-video difficulty by the duration of continuous evidence needed for an answer, evaluating visual and audiovisual tasks separately.

**Mechanism.** Annotates the shortest continuous evidence interval and compares complete-video inputs with ground-truth evidence windows. Continuous certificate length is the span a human must watch continuously to determine the answer. Annotators may revisit clips; AV questions undergo unimodal filtering and manual review.

**Training and preparation.** An evaluation benchmark for studying evidence use and memory demands.

**Controlled comparison.** Ground-truth evidence often improves short-window results, while dense information can still interfere within long windows.

**Evaluation protocol.** The visual/audiovisual subsets contain 1618/1062 multiple-choice questions. Closed visual models use 128 frames; open models use their maximum configurations. Audiovisual settings generally use 64 frames. V and AV share 100 videos, with 1,618 questions across 14 tasks and 1,062 across 18 tasks respectively. Eighty-nine videos have subtitles; 11 without distinct speech do not. CCL is the continuous evidence span sufficient for a human to answer uniquely, distinct from video duration. Mean CCL is 16.0/12.8 minutes for V/AV, with bins [0,.5), [.5,3), [3,15), [15,60), [60,∞) minutes. Independent re-annotation agrees on 1,583/1,618 and 1,040/1,062 bins; mean window IoU is .932/.922.

**Benchmarks.** VideoOdyssey-V / AV

**Metrics.** Task-specific accuracy, continuous-evidence-duration groups and reannotation agreement

**Comparison conditions.** Diagnose retrieval failure, fine-grained perception and continuous-reasoning difficulty separately.

**Relevant sections.** §3.2–3.3, §4.1–4.3, Appendix E.1

## Background survey

### Agentic Video Understanding Survey: Agentic Video Understanding: A Survey

arXiv · Preprint · 2026-09-21 (first submission) · Read version: 2609.31713v2

[Paper](https://arxiv.org/abs/2609.31713) · [PDF](https://arxiv.org/pdf/2609.31713v2) · [Project](https://github.com/DXY0711/Awesome-Agentic-Video-Understanding)

Organizes agentic research around context bottlenecks, sparse evidence, temporal causality and modality ambiguity, separating state representations, learning and supervision signals.

**Mechanism.** Organizes challenges against design and state-representation axes, including frame sets, temporal frames, entity graphs and evolving world states.

**Training and preparation.** Surveys inference-time control, imitation learning and reinforcement learning.

**Controlled comparison.** A conceptual comparison of capability-oriented evaluation and agent evaluation controlling evidence and actions.

**Evaluation protocol.** Core scope requires video as primary evidence, intermediate state and at least one adaptive action. Distinguish complete offline video from streaming prefixes.

**Benchmarks.** Classification of benchmarks and protocols surveyed in the paper

**Metrics.** Evaluation taxonomy covering correctness, evidence, timing, budgets and actions

**Comparison conditions.** Count the survey separately. Interpret summarized scores under each original setting and evidence scope.

**Relevant sections.** §II–IV, §VI–VII; v2 Fig.2
