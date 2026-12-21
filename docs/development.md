# From video questions to evidence and action

[Paper catalogue](../README.md) · [Paper analyses](paper-notes.md) · [Versions and resources](resources.md) · [Author implementations](implementation.md) · [Research questions](research-questions.md)

## Memory, retrieval and role interfaces

VideoAgent connected temporal descriptions, visual features and object databases to tool-based retrieval in 2024. M3-Agent extended this organization to entities, sounds and semantic memory in 2025. Database removal, identity removal and semantic removal test distinct information sources.

VideoMind trains role-specific LoRAs on a shared backbone. Its learned planning, localization, verification and answering modules define the role interface. Model-residency memory and complete inference costs require separate measurements.

Video-RAG adds OCR, ASR and scene descriptions within a supplied video. VideoRAG first retrieves videos from a corpus and trains frame scorers. Original video, subtitles and added modalities define information access. Evaluate retrieval hits, answer correctness and evidence sufficiency separately.

## From generated reasoning to evidence acquisition

Video-R1 trains answers with temporal rewards. VideoAuto-R1 uses initial-answer confidence to decide whether further reasoning is needed. Output-token savings and visual-encoding savings measure different stages of computation.

ReWatch-R1 simulates observations in detailed captions. LongVT performs actual temporal cropping and resampling. ParaVT obtains summaries from parallel subagents. Compare action labels with the new evidence actually accessed during each trajectory.

Frame selection also incurs costs before the final VLM input. VideoITG encodes up to 512 candidates before selecting 32 frames. VideoBrain separately encodes 128 or 256 candidates for semantic retrieval. FrameOracle, TAM and SCOPE modify encoding, spatial grids and transmission at different stages. Account for preparation, candidate encoding, localization, visual processing, output generation and complete invocation latency.

## Long-video memory and streaming access

VideoOdyssey, Video-Index and MemInStream emphasize ground-truth evidence windows, shortcut audits and historical necessity, respectively. Distinguish queries revealed after observation, current-prefix-only access, full-history rereading and irreversible eviction.

ThinkStream combines short visual windows with retained textual reasoning states. StreamWeave stores original-frame pointers. ProtoKV uses fixed-capacity prototypes, while NKR fits a separate LoRA for each video. Compare memory size, recoverable evidence and cumulative preparation costs under matching access rules.

FlexMem separates encoding-context KV from locally salient answering KV and final decoding budgets. Its fast index requires fitting, with an accuracy decrease reported on LVBench. SceneBench evaluates long-span offline evidence. Unknown-query streaming retention calls for an explicit historical-access protocol.

## Answers, explanations and spatial evidence

VideoLoom evaluates temporal intervals and foreground masks through separate scoring operations. In VideoTemp-o3, removing localization training can preserve relatively strong answer scores while substantially reducing localization scores. Report both outcomes to expose this distinction.

VideoP2R uses text-based answerability, RLER rewards citation structure, VideoTrace-R1 checks index consistency, and EARL matches annotated evidence. Each targets a different proxy. Compare reward satisfaction with original-video factual support using independently checked evidence.

DirectMe's geometry graph, CAST's state-continuation retrieval and 3DPoV's dense correspondences address different spatial tasks. RetailAction uses two synchronized overhead views, while its min-view matching accepts an accurate match in either view. Person-held-out and store-held-out evaluation also measure distinct transfer conditions.

Define events, identity, timing and visibility separately for domain tasks. Match input modalities and actual evidence access, then compare their task-specific outcomes. These research paths overlap through evidence interfaces, memory and computation budgets.
