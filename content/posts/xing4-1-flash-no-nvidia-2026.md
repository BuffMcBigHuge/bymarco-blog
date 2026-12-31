---
title: "Xing4.1-Flash Is a 285B Model Trained Without a Single Nvidia Chip, and It Scores 50 on Terminal-Bench"
date: 2026-12-31T09:00:00-05:00
draft: false
description: "China Telecom trained a 285B-parameter MoE on 8,192 Huawei Ascend chips. It scores 50 on Terminal-Bench 4.1, ahead of DeepSeek and GLM, with native 1M context."
summary: "Xing4.1-Flash is a 285B-parameter sparse mixture-of-experts model with 17B active per token, trained entirely on 8,192 Huawei Ascend 910C chips using the MindSpore framework. It uses MLA, DSA, and IndexShare attention with native 1M context. On Terminal-Bench 4.1 it scores 50, ahead of DeepSeek-V4.1-Flash (32.3) and GLM-5.3 (40.9). The weights are Apache 2.0."
tags:
  - ai
  - china-telecom
  - xing4.1
  - huawei
  - ascend
  - mixture-of-experts
  - agentic-coding
categories:
  - deep-dives
  - ai-tools
author: "Marco"
showToc: true
TocOpen: false
hidemeta: false
comments: true
disableHLJS: false
disableShare: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermListPage: true
UseHugoToc: true
cover:
  image: "images/posts/xing4-1-flash-no-nvidia-2026/cover.jpg"
  alt: "A lone figure stands in a vast dark data center, looking up at towering rows of server racks. One rack glows warm orange among hundreds of cold blue ones, a beam of light cutting through the gloom."
  caption: "8,192 Huawei Ascend 910C chips, one training run, zero Nvidia GPUs. The scale of the commitment is the story."
  relative: true
  hidden: false
---

China Telecom released the Xing4.1-Flash weights today. It is a 285B-parameter model, 17B active per token, trained entirely on 8,192 Huawei Ascend 910C chips with the MindSpore framework. No Nvidia GPUs were used for training. No US chips. No exceptions. The weights are Apache 2.0.

On Terminal-Bench 4.1, Xing4.1-Flash scores 50, ahead of DeepSeek-V4.1-Flash at 32.3 and GLM-5.3 at 40.9. On SWE-Bench ProMax it scores 65.6, ahead of DeepSeek at 45 and GLM at 61.8. On CyberGym it scores 89.8, ahead of both. The model has native 1M context and is built for agentic coding and long-horizon complex agent tasks.

I have not run the model. The weights need about 8x80GB of memory in BF16, and the SGLang support is still a pull request you build from source. The story here is not the benchmark table. It is that a frontier-scale model was trained on a domestic chip and framework, and the result is competitive with the best models in the world. That reframes what the release proves: not that the model is the best, but that the infrastructure behind it works. That is the real headline.

## What it is

Xing4.1-Flash is a sparse mixture-of-experts model developed by China Telecom Artificial Intelligence Technology Co., Ltd., an upgraded iteration of the Xing 4 series focused on agentic and coding scenarios, combining Multi-head Latent Attention (MLA), DeepSeek Sparse Attention (DSA), and IndexShare, an efficient attention technique that shares Top-K indices across layers.

The model has 285B total parameters and activates 17B per token. The first three layers are dense; the remaining 42 are MoE layers with 256 routed experts, 8 active per token, and 1 shared expert. The hidden size is 4096, and the dense FFN intermediate size is 18432. The maximum context length is 1,048,576 tokens.

The weights are released under the Apache 2.0 license. The native format is MindSpore, but the Hugging Face repository provides converted PyTorch safetensors that load in Transformers, SGLang, and vLLM. The model card includes a technical report at arxiv 2611.22115.

## The technical insight

The architecture is co-designed for the Ascend 910C chip, whose strength is matrix compute and whose constraint is vector compute, so the model is wide and shallow: 45 layers, hidden size 4096, dense FFN intermediate 18432. This increases the computation scale, arithmetic intensity, and data reuse efficiency of core matrix multiplication operators, improving Cube unit utilization. At the same time, reducing the number of layers lowers per-layer sequential overheads such as normalization, activation functions, operator scheduling, and data movement, mitigating the impact of vector performance bottlenecks on overall training throughput. The design choice is deliberate: depth for width, to match the hardware's strengths.

The IndexShare mechanism, the other key idea, builds on DSA by having every 4 layers share one set of Top-K indices. As sequence length grows, relevance scoring and Top-K selection in the Indexer become non-negligible computational overhead, and by reusing sparse indices across layers, IndexShare reduces the number of Indexer executions within a group by 75%, lowering computation overhead in long-sequence scenarios while preserving per-layer attention computation.

The training stack is also domestic: the model was trained on 8,192 Ascend 910C chips using the MindSpore framework, with a parallelism strategy of hybrid sharding, shard within super-pods and replicate across super-pods, to reduce memory footprint and pipeline bubble overhead. Communication is performed directly on parameter tensors, avoiding redundant copy-in and copy-out through intermediate buffers, and intra-super-pod AllGather for parameters and ReduceScatter for gradients, and inter-super-pod fused gradient AllReduce, are overlapped asynchronously with backward computation, achieving three-fold communication overlap.

Post-training uses the in-house TeleGym platform, which links task execution, evaluation, trajectory construction, and RL optimization into a single pipeline. It supports asynchronous execution, bounded oversampling, and partial rollout, where agent tasks in flight can continue to completion while the policy is updated.

The vocabulary was also customized for agent and coding scenarios, with subword statistics, frequency counts, and mutual information computed over large-scale corpora from agent trajectories, tool calls, and code repositories, and high-frequency contiguous spans preferentially merged. With the vocabulary size held constant, the vocabulary improves token compression by 16% in agent scenarios and 23% in coding scenarios.

## Using it

The model is a text-generation model with a conversational interface, designed for agentic coding and long-horizon complex agent tasks, and it shows good compatibility and stable performance across mainstream agent harnesses such as Codex, OpenCode, Pi, Claude Code, and WorkBuddy, with the model card listing strong performance on specialized tasks such as 3D and Blender content generation and cybersecurity, as well as data analysis and frontend web generation. The key point is that the model is not a chat model that happens to do coding: it is an agent model that runs tasks through harnesses, and the evaluation methodology reflects that, with each benchmark specifying the exact harness, context window, and timeout used, which is the level of detail you need to reproduce the results.

The quick start in the model card uses the OpenAI API client with a base URL and API key, and the model is not a chat-only model: it is an agent model that runs tasks through harnesses, with the evaluation notes specifying the exact harness, context window, and timeout for each benchmark, for example SWE-Bench Science evaluated with the OpenCode 1.14.50 harness configured with a 512K context window and a 2-hour per-task timeout, and Active-SWE evaluated with the Claude Code 2.1.318 harness configured with a 200K context window, 300 turns, and a 3-hour per-task timeout.

## Proof sample

The benchmark table is the proof: Xing4.1-Flash leads DeepSeek-V4.1-Flash-1017 and GLM-5.3 on most coding and agent benchmarks and is competitive on reasoning and knowledge tasks, with scores marked by a dagger coming from the official Artificial Analysis leaderboard and unmarked scores being internal evaluation results, a distinction that matters because it tells you which numbers are verified and which are not.

On Terminal-Bench 4.1, Xing4.1-Flash scores 50, against 32.3 for DeepSeek-V4.1-Flash and 40.9 for GLM-5.3. On Terminal-Bench-Science 0.1, it scores 32, against 13.8 and 9.5. On SWE-Bench ProMax, it scores 65.6, against 45 and 61.8. On SWE-Bench Science, it scores 56.3, against 30 and 42.9. On CyberGym, it scores 89.8, against 84.8 and 82.8.

The model is not uniformly ahead. On DeepSWE v1.1, DeepSeek scores 74.3 against Xing's 73.5. On BlenderWorld, DeepSeek scores 61.9 against Xing's 57.39. On MMLU-Pro, Xing scores 86.8, slightly behind DeepSeek at 87.8 and GLM at 88. On HLE-Diamond with tools, Xing scores 70, against DeepSeek at 70.5 and GLM at 48.6. The model is strong on coding and agentic tasks, and competitive but not dominant on general reasoning and knowledge tasks.

## Running it locally

The BF16 weights need about 8x80GB of memory. That is not a laptop model. That is a data center model. The card asks users not to run it as an internet service without the required safety review and filing. SGLang support is still a pull request you build from source. The native format is MindSpore, but the Hugging Face repository provides converted PyTorch safetensors that load in Transformers, SGLang, and vLLM.

That said, the model has already been ported to oMLX, and it reportedly runs on a single 256GB M5 Ultra Mac Studio at up to 47.2 tokens per second. That is a community port, not an official release, but it demonstrates that the model is not locked to a data center. The 256GB M5 Ultra is not a typical laptop. It is a single machine. That is worth noting.

I have not verified the oMLX port, and I do not have a 256GB M5 Ultra, and I do not know if the 47.2 tokens per second figure is measured on a specific prompt or averaged across a workload. The model card does not mention the port. It is a community report from X.

## Where it fails

The model is not uniformly ahead of its competitors. On MMLU-Pro, it scores 86.8, slightly behind DeepSeek at 87.8 and GLM at 88. On DeepSWE v1.1, DeepSeek scores 74.3 against Xing's 73.5. On BlenderWorld, DeepSeek scores 61.9 against Xing's 57.39. On CyberGym-E2E-AA, GLM scores 75.38 against Xing's 72.3. On AutomationBench-AA, DeepSeek scores 73.5 against Xing's 70. The model leads on coding and agentic tasks. It does not lead on every benchmark. The gaps on general reasoning and knowledge tasks suggest the model's strength is structured, tool-using work rather than open-ended reasoning. That tells you where to expect strength in practice. And where to expect only competitiveness.

Many of the benchmark scores are internal evaluation results, not from independent leaderboards, and the model card marks scores from the official Artificial Analysis leaderboard with a dagger, but the majority of scores are internal, and although the evaluation notes specify the exact harness, context window, and timeout for each benchmark, the scores themselves are not independently verified, and the comparison models' scores come from their official technical reports. That is not a criticism. It is a statement of provenance.

The model card also asks users not to run it as an internet service without the required safety review and filing, a legal and regulatory constraint rather than a technical one, meaning the model cannot be deployed as a public API without going through a safety review process. For a model trained on domestic chips, that constraint is probably a feature of the domestic ecosystem, not a bug. But it does mean the model is not freely available as a public service.

## Competition and value

The direct competitors are DeepSeek-V4.1-Flash and GLM-5.3, and on coding benchmarks Xing4.1-Flash leads both: by 17.7 points over DeepSeek and 9.1 over GLM on Terminal-Bench 4.1, by 20.6 over DeepSeek and 3.8 over GLM on SWE-Bench ProMax, by 26.3 over DeepSeek and 13.4 over GLM on SWE-Bench Science, and by 5.0 over DeepSeek and 7.0 over GLM on CyberGym. Those margins are the argument for the model, and they are large enough to matter.

On reasoning and knowledge benchmarks, the picture is mixed: Xing scores 86.8 on MMLU-Pro, slightly behind DeepSeek at 87.8 and GLM at 88, 70 on HLE-Diamond with tools against DeepSeek at 70.5 and GLM at 48.6, 94 on IMOAnswerBench-Verified against DeepSeek at 95.25 and GLM at 75.25, and 80 on IFBench against DeepSeek at 78 and GLM at 65.33. The model is strong on coding and agentic tasks. It is competitive, not dominant, on general reasoning and knowledge tasks. That distinction is the whole story.

The durable advantage is the fact that the model was trained on domestic chips and a domestic framework, and the result is competitive with the best models in the world: a statement about the domestic ecosystem, not only the model, with the 8,192 Ascend 910C chips and the MindSpore framework as the infrastructure and Xing4.1-Flash as the proof that the infrastructure works, and whether that proof holds up under independent evaluation is a question for the next few months. The proof is not the benchmark table. It is the fact that the model exists at all.

## Community reception

The community response on X was immediate: one post by @imrsinghh said "No NVIDIA GPUs used for training. That's the headline," reporting that Xing4.1-Flash scores 33 on the Artificial Analysis Index, one point behind Grok 4.7 and Sonnet 5.5, and that the model has already been ported to oMLX and is running on a single 256GB M5 Ultra Mac Studio at up to 47.2 tokens per second.

Another post by @Haohao_0511 said "China Telecom just trained a 285B model without a single Nvidia chip." The post noted the architecture is shaped around the chip: wide and shallow, 45 layers, every 4 sharing one sparse-attention index. Indexer runs drop 75%. The post also listed the caveats the announcement skipped: BF16 weights need about 8x80GB, SGLang support is still a pull request, and the card asks users not to run it as an internet service without safety review. The caveats are real. So is the headline.

The community reception is positive on the headline and cautious on the details: the headline is that a 285B model was trained without Nvidia chips, and the details are that the model needs 8x80GB in BF16, that SGLang support is still a pull request, and that the model cannot be run as an internet service without safety review. Both are true. The headline is the reason the model matters. The details are the reason it is not yet a drop-in replacement for the models you already use.

## Licence

The weights are released under the Apache 2.0 license, the most permissive major license for open weights, which means you can use the model commercially without a separate license agreement. The native format is MindSpore, but the Hugging Face repository provides converted PyTorch safetensors that load in Transformers, SGLang, and vLLM, and the card notes the weights do not depend on the training-side framework, so you do not need MindSpore to run the model.

The Apache 2.0 license is a significant contrast with the community licenses that some open-weight models use. The MAGI-2 community license, for example, requires a separate written license for commercial use and bans training other models on the output. Xing4.1-Flash does not have those restrictions. It is Apache 2.0, and the weights are free for any use. That makes the model a genuine open-weights release, not a community-licensed one. The distinction determines whether a company can use the model commercially without a separate agreement. And whether a researcher can train other models on its outputs without permission.

## Bottom Line

Xing4.1-Flash is a 285B-parameter model trained entirely on 8,192 Huawei Ascend 910C chips. It scores 50 on Terminal-Bench 4.1, ahead of DeepSeek-V4.1-Flash at 32.3 and GLM-5.3 at 40.9. It has native 1M context, uses MLA, DSA, and IndexShare attention, and is released under Apache 2.0. The architecture is co-designed for Ascend, the training stack is domestic, and the result is competitive with the best models in the world. The headline is real. The details matter too. That is the story.

If you are building agentic or coding systems, Xing4.1-Flash is worth evaluating: the benchmark leads on Terminal-Bench, SWE-Bench, and CyberGym are large, the model is released under Apache 2.0, the 1M context is native rather than an afterthought, and the IndexShare mechanism reduces long-sequence indexing overhead by 75%. Evaluate it on your own tasks. Do not take the benchmark table at face value.

If you need a model today that runs on standard hardware with standard tooling, Xing4.1-Flash is not that model: the BF16 weights need about 8x80GB, the SGLang support is still a pull request, and the card asks users not to run it as an internet service without safety review, making the model a proof that domestic chips and frameworks can train frontier models rather than a drop-in replacement for the models you already use. It is a signal about what is possible, not a product you deploy tomorrow.

If you are interested in what happens when a model is co-designed for a domestic chip, Xing4.1-Flash is the reference point, with the architecture, the training stack, and the evaluation methodology all documented in the model card and the technical report, and with a detailed benchmark table whose scores are mostly from internal evaluations, a caveat worth remembering. But the headline is real: a 285B model, trained without Nvidia, competitive with the best models in the world. That is not a small claim. It is a claim about what a domestic ecosystem can build when it designs the chip, the framework, and the model together.

## Sources

- [Xing4.1-Flash on Hugging Face](https://huggingface.co/XingChen-AGI/Xing4.1-Flash): model card, architecture, benchmark table.
- [Xing4.1-Flash config.json](https://huggingface.co/XingChen-AGI/Xing4.1-Flash/blob/main/config.json): 45 layers, hidden 4096, 256 experts, 8 active, MLA+DSA+IndexShare, 1M context.
- [Xing4.1-Flash technical report](https://huggingface.co/papers/2611.22115): arxiv 2611.22115.
- [Xing4.1-Flash on GitHub](https://github.com/XingChen-AGI/Xing4.1-Flash): inference code and documentation.
- [@imrsinghh on X](https://x.com/imrsinghh/status/2138644350816973184): "No NVIDIA GPUs used for training. That's the headline." Dec 31, 2026.
- [@Haohao_0511 on X](https://x.com/Haohao_0511/status/2138643842463129944): architecture analysis and caveats. Dec 31, 2026.
