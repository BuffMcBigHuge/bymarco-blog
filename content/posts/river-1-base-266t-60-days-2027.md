---
title: "River-1-Base Is a 2.66T Model Built by Four People in 60 Days, and It Beats a Model Trained on Twice the Data"
date: 2027-01-01T09:00:00-05:00
draft: false
description: "River AI trained a 2.66T open-weight base model on 15.42T tokens in 60 days, at 57% MFU on 2,304 GB300 GPUs. It beats DeepSeek on SWE-bench and MATH."
summary: "River-1-Base is a 2.66T open-weight base model, 52.8B active per token, trained by four people in 60 days on 2,304 GB300 GPUs for about $7.5M. It beats DeepSeek-V4-Pro-Base on SWE-bench (59.91% vs 44.40%) and MATH (82.18% vs 71.24%)."
tags:
  - ai
  - river-ai
  - river-1-base
  - mixture-of-experts
  - open-weights
  - gb300
  - pretraining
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
  image: "images/posts/river-1-base-266t-60-days-2027/cover.jpg"
  alt: "Four silhouetted figures stand before a towering wall of server racks in a dark data center. One rack glows warm orange among hundreds of cold blue ones."
  caption: "Four people, 2,304 GB300 GPUs, 60 days. The scale of the commitment is the story."
  relative: true
  hidden: false
---

River AI released the River-1-Base weights on New Year's Eve. It is a 2.66-trillion-parameter open-weight foundation model that activates 52.8 billion parameters per token. A team of four built it end to end in about 60 days on 2,304 NVIDIA GB300 GPUs. The whole run consumed roughly 1.38 million GPU-hours, about $7.5 million all-in. It is a base model, not a chatbot. There is no instruction tuning, no reinforcement learning, no product yet.

On SWE-bench Verified Func, River-1-Base scores 59.91 percent against DeepSeek-V4-Pro-Base at 44.40 percent, even though DeepSeek trained on 33 trillion tokens and River trained on 15.42 trillion, and on MATH River scores 82.18 percent against DeepSeek at 71.24 percent, while on LongBench-v2 at 256K it scores 50.50 against 47.71, and 58.33 against 45.83 on ultra-long documents over 256K, with a native 1M-token context and the highest sparsity of any public autoregressive foundation model.

I have not run the model. A 2.66T checkpoint is 4.96 TiB across 254 shards. The story here is not the benchmark table. It is that a frontier-scale model was trained by four people in 60 days for about $7.5 million, and the result is competitive with models trained on twice the data. That changes what a small team can attempt.

## What it is

River-1-Base is a sparse mixture-of-experts model developed by River AI, a United States company, and it is a base model focused on code, math, scientific reasoning, and long context, not an instruction-tuned model the company does not claim it to be, with the stated goals of the world's best open-weight models in the US and open-weight models that compete with frontier proprietary models.

The model has 2,661.50 billion total parameters and activates 52.80 billion per token. All 62 layers use the same sparse Latent MoE block, with zero dense layers. The router reads the full 8,192-dimensional state and picks the top 16 of 1,536 SwiGLU experts per layer. A separate projection compresses each token into a 4,096-dimensional latent space for expert execution, which halves NVLink dispatch traffic. Two full-width shared experts run alongside the routed ones. The maximum context length is 1,048,576 tokens.

The weights are released under the River Open Model License. It is permissive: unrestricted commercial use, research, fine-tuning, RL, distillation, and redistribution for organizations of any size. The only requirement is that any distributed derivative or downstream model clearly carries "River" in its name. The company offers post-training on the River API, with SFT, asynchronous RL, and on-policy distillation, on River Cloud or River Cluster.

## The technical insight

The interesting idea is not the parameter count. It is that sparsity can be pushed to 50.4 times while keeping training efficient. Public open-weight MoEs sit between 10x and 35x sparsity, and pushing sparsity higher shrinks per-expert matrix multiplies and increases all-to-all dispatch traffic, which normally drags GPU utilization down to 20 to 35 percent MFU. River-1-Base reaches 57.3 percent sustained MFU and 97.7 percent goodput across 2,304 GB300 GPUs, more than double the MFU of prior open MoE runs on Blackwell racks.

The training stack is written from scratch. The pretraining engine is called Cork, and the collective library is RuCCL. Cork compiles the 62-layer forward, backward, optimizer, and collective schedule into a static per-GPU CUDA graph backed by a single pre-allocated memory arena, with zero Python in the training loop. RuCCL caps communication to 1 to 16 thread blocks, runs device-side All-to-All inside CUDA graphs with zero host sync, and pipelines reductions across NVLink and 4 RDMA rails per node, achieving 1.30x faster cross-rack AllReduce and 1.92x lower latency than NCCL 2.29. A single persistent Blackwell MoE megakernel overlaps Tensor Core accumulation, peer returns, and fused SwiGLU quantization, and dynamic replication lends hot experts' trailing tokens to lighter GPUs, cutting expert load skew from 1.38x to 1.08x.

The architecture also uses Engram conditional memory, a 235-billion-parameter set of 2-, 3-, and 4-gram hash tables at layers 1 and 30, gated against the hidden state. It improves lexical and API recall without adding active FLOPs, and the tables sit in Grace host memory and stream over NVLink-C2C. The attention pattern is 3:1 hybrid: three local sliding-window GQA layers (window 2,048) followed by one global Projected MLA layer every fourth block, plus the final layer, for 16 global layers total. Global layers drop rotary embeddings and use a Clipped Scalable Softmax that stays at 1.0 through 4,096 tokens and scales smoothly across 262K and 1M. In FP8 serving, each global layer caches just 576 bytes per token, a 14.2x reduction against 32-KV-head FP8 or 16-KV-head BF16 GQA.

Scaling was done without full-scale hyperparameter sweeps. Hyperball μP pairs constant-radius Frobenius sphere optimizers (MuonH and AdamH) with μP, keeping hidden-layer step sizes width-invariant while bounding readout and router logits. Across proxy sweeps from width 512 to 3,072, the optimal learning rate stayed nearly flat, with a drift exponent of -0.0035, and transferred directly to width 8,192. Polar Express cut SwiGLU neuron dormancy rates by 40x to 70x when enabled live during the run, and Live Neuron Revival split high-utilization neurons into dormant slots across four checkpoint interventions, reviving 269.6 billion parameters and cutting final dormancy from 18.0 percent to 8.8 percent with zero loss jump.

## Using it

River-1-Base is a base model, so there is no chat interface to describe. The quick start in the announcement is a post-training loop on the River API. You create a model from the base, define a DomainEnv subclass with your tools, sandboxes, and reward function, and run an AsyncTrainer with SFT, async RL, or on-policy distillation. The example uses a LoRA configuration of rank 32, a rollout engine with a budget of 8 turns, 16,384 generated tokens, and 65,536 context tokens, and then saves weights and creates a deployment. Whether you run on River Cloud or River Cluster, you keep sovereign ownership of every model you build.

The model is meant to be specialized. Teams ready to specialize open weights on their own data, tools, and domain rewards can collaborate on post-training using the River API. The weights themselves are on Hugging Face at riverai-org/River-1-Base. If you just want to run the base model, you download the 254 shards and serve them yourself.

## Proof sample

The proof is the benchmark table, and the evaluation methodology behind it. River's Private Eval Set (Dec 2026) comprises 2,000 newly authored open-source code files and arXiv papers published after every evaluated model's cutoff, filtered against pre-December git history and n-gram overlap, scored in UTF-8 bits per byte. At 4K, River-1-Base had the lowest loss in all 12 programming languages against Kimi K3.1 Pro and Inkling-2-Small, and led in all four arXiv disciplines against the released checkpoints. On OSS NewFiles (Dec 23-29, 4K, n=444), River scored 0.1856 bits per byte against Kimi at 0.2071, Inkling at 0.2208, and DeepSeek-V4 at 0.2413. On OSS Multi-File Repos, River had the lowest aggregate bits per byte at 4K, 16K, and 64K windows. On OSS Large Files of 48 KiB or more, River scored 0.1664 at 4K, 0.1400 at 16K, and 0.1380 at 64K.

The downstream numbers tell the same story against a model trained on more than double the tokens: on SWE-bench Verified Func, River scores 59.91 percent against DeepSeek-V4-Pro-Base at 44.40 percent, a gain of 15.52 percentage points, and 57.14 against 42.86 on the non-memorized subset; on MATH, 82.18 against 71.24; on GPQA Diamond, 57.07 against 51.52; on MMLU-Pro, 74.34 against 71.98; and on LongBench-v2 at 256K, 50.50 against 47.71, and 58.33 against 45.83 on ultra-long documents over 256K, all base-to-base, greedy decoding, identical harnesses. The model is not uniformly ahead. On Aider Polyglot it leads by only 1.78 points. On SciCode full-problem solve, 10.77 against 10.77, a tie. On Paloma100, it trails Kimi on short snippets and narrows monotonically with document size, reaching -0.0003 above 64 KB.

## Running it locally

The complete checkpoint is 4.96 TiB across 254 shards. That is not a local model. The BF16 weights alone need a GB300-scale cluster. The announcement does not describe a consumer GPU path, and there is no GGUF or quantized release yet. The Hugging Face repository provides the weights for serving in Transformers, SGLang, and vLLM. The model card does not list a community port, and I do not have a 2,304-GPU cluster to test one.

That said, the model is designed to be post-trained, not to be used as-is. If you want to use it, you post-train it on your own data with the River API, or you download the weights and serve them yourself. The River API is the intended path: SFT, async RL, and distillation, on River Cloud or River Cluster. The weights are open under a permissive license, so nothing stops you from serving the base model directly.

## Where it fails

The model is not uniformly ahead of its competitors. On Aider Polyglot, it leads DeepSeek by only 1.78 points. On SciCode full-problem solve, it ties at 10.77 percent. On Paloma100, it trails Kimi on short snippets. The evaluation notes specify that Kimi K3.1 Pro and Inkling-2-Small are post-trained releases with no public base checkpoints, recovered via rank-16 LoRA adapters trained on 56 MB of web text, code, and LaTeX, and the original base scores are unknown. That is a caveat worth remembering: some comparisons are against recovered models, not released base checkpoints.

The model also has dormant capacity. Live Neuron Revival cut dormant FFN capacity from 18.0 percent to 8.8 percent, and kept layers 20 to 61 below 2.2 percent, but 25.5 percent of SwiGLU units in the first twenty layers remained dormant. The announcement lists this as trade-off 1. Trade-off 2 is trivia recall and multilingual web: focusing the 15.4T-token budget on code, STEM, and long documents trades off closed-book trivia and broad non-English web recall, trailing DeepSeek-V4-Pro-Base on SimpleQA and TriviaQA while leading on hard compositional reasoning. It is not a general-purpose chatbot.

The cost figure also needs a caveat. The run consumed roughly 1.38 million GB300 GPU-hours, or about $7.5 million all-in at an example $5.45 per hour market rate, about $6 million at steady-state speed. That is the GPU bill, not the salary bill.

## Competition and value

The direct competitors are DeepSeek-V4-Pro-Base and Kimi K3.1 Pro, and the benchmark table compares River-1-Base against both, with River-1-Base leading on coding benchmarks: by 15.52 points over DeepSeek on SWE-bench Verified Func, by 10.94 points on MATH, by 5.56 points on GPQA Diamond, by 12.50 points on LongBench-v2 ultra-long documents, and by 0.0215 bits per byte over Kimi and 0.0557 over DeepSeek on OSS NewFiles, while remaining strong on coding and reasoning tasks and competitive but not dominant on general knowledge tasks.

The durable advantage is not the benchmark lead. It is the cost. River trained on 15.42 trillion tokens, half the compute of DeepSeek-V4-Pro-Base and an estimated 7x to 13x less than Kimi K3.1 Pro. The whole run cost roughly $7.5 million all-in. A 4-person team built the entire project in about 60 days. That is a statement about the training stack, not only the model. The 2,304 GB300 GPUs and the Cork and RuCCL engines are the infrastructure, and River-1-Base is the proof that the infrastructure works. Whether that proof holds up under independent evaluation is a question for the next few months.

The sparsity is also the argument. River-1-Base has the highest sparsity of any public autoregressive foundation model, at 50.4x, with 1,536 experts per layer and only 16 active per token. DeepSeek-V4.1 Flash is next at 46.8x. Inkling-2-Small is at 34.9x. DeepSeek-V4 Pro is at 32.7x. The higher the sparsity, the cheaper each token is to serve. River-1-Base is the first public model past 50x, and it does it at 57.3 percent MFU, more than double the MFU of prior open MoE runs on Blackwell racks.

## Community reception

The community response on X was immediate. One post by @0xbulat said "River AI closed out 2026 with a big one. River-1-Base: open weights, 2.66T parameters with 52.8B active, a 1M context, trained from scratch. The company says four people built it in 60 days on 2,304 GB300s. It is a base model, so no chatbot yet. They call it a warm-up." The post captured the two things the announcement leads with: the scale, and the fact that it is a base model.

Another post by @lokichoggi78213 said "Today's AI landscape is evolving rapidly with River AI open-sourcing their impressive 2.66T parameter model in just 60 days." The community reception is positive on the headline and cautious on the details. The headline is that a 2.66T model was trained by four people in 60 days for about $7.5 million. The details are that it is a base model, that some comparisons are against recovered models, and that 25.5 percent of SwiGLU units in the first twenty layers remained dormant. Both are true. The headline is the reason the model matters. The details are the reason it is not yet a product.

## Licence

The weights are released under the River Open Model License. It is permissive: unrestricted commercial use, research, fine-tuning, RL, distillation, and redistribution for organizations of any size. The only requirement is that any distributed derivative or downstream model clearly carry "River" in its name. That is a naming requirement, not a royalty or a license fee. You can use the model commercially without a separate agreement, fine-tune it, distill it, and redistribute it.

The license is a significant contrast with the community licenses that some open-weight models use. The MAGI-2 community license, for example, requires a separate written license for commercial use and bans training other models on the output. River-1-Base is permissive, and the weights are free for any use, with a naming requirement. That makes the model a genuine open-weights release, not a community-licensed one.

## Bottom Line

River-1-Base is a 2.66-trillion-parameter model trained by four people in about 60 days on 2,304 GB300 GPUs. It scores 59.91 percent on SWE-bench Verified Func against DeepSeek-V4-Pro-Base at 44.40 percent, and 82.18 percent on MATH against 71.24 percent. It has a native 1M-token context, uses 1,536 experts per layer with only 16 active per token, and is released under a permissive license. The architecture is co-designed for the GB300, the training stack is written from scratch, and the result is competitive with models trained on twice the data.

If you are building on open weights, River-1-Base is worth evaluating. The benchmark leads on SWE-bench, MATH, and GPQA are large, and the model is released under a permissive license. The 1M context is native, and the 50.4x sparsity means each token is cheap to serve.

If you need a chatbot today that runs on standard hardware with standard tooling, River-1-Base is not that model. It is a base model, not an instruction-tuned model. The BF16 weights need a GB300-scale cluster. The model is a proof that a small team can train a frontier-scale model cheaply, not a drop-in replacement for the models you already use.

If you are interested in what happens when a team writes its own training engine, River-1-Base is the reference point. The architecture, the training stack, and the evaluation methodology are all documented in the announcement. The benchmark table is detailed, and the Private Eval Set is held out and zero-contamination. But the headline is real: a 2.66T model, trained by four people in 60 days, competitive with models trained on twice the data. That is not a small claim. It is a claim about what a small team can build when it writes its own stack.

## Sources

- [River-1-Base announcement](https://river.ai/river-1-base): architecture, training stack, benchmark table, license, cost.
- [River-1-Base on Hugging Face](https://huggingface.co/riverai-org/River-1-Base): weights, River Open Model License.
- [River AI released a 2.66T open-weight foundation model, r/LocalLLaMA](https://reddit.com/r/LocalLLaMA/comments/1yybnrj/river_ai_released_a_266t_openweight_foundation/): Dec 31, 2026.
- [@0xbulat on X](https://x.com/0xbulat/status/2139006323735806111): "River AI closed out 2026 with a big one." Jan 1, 2027.
- [@lokichoggi78213 on X](https://x.com/lokichoggi78213/status/2139006228349284753): "River AI open-sourcing their impressive 2.66T parameter model in just 60 days." Jan 1, 2027.
