---
title: "MAGI-2 Is Open Weights, But the License and the Hardware Bar Stop Where It Costs Anyone Money"
date: 2026-12-28T09:00:00-05:00
draft: false
description: "Sand AI released 482B-parameter open weights for audio-video generation today. The license is not Apache 2.0 and the hardware bar is 8 GPUs with 240 GB each."
summary: "MAGI-2 generates synchronized audio and video in one pass from text, image, or reference inputs. The weights are public as of December 28. The preview was Apache 2.0. The full model is not. The inference code needs eight GPUs with roughly 240 GB of memory each. What the community license actually allows, what the hardware math says, and what the quantization community is already doing about it."
tags:
  - ai
  - video-generation
  - open-weights
  - sand-ai
  - magi-2
  - licensing
  - audio-video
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
  image: "images/posts/magi-2-open-weights-community-license-2026/cover.jpg"
  alt: "A single industrial server rack in a dark room, lit by blue-white LEDs and a warm side light, receding into darkness. The scale of enterprise AI infrastructure."
  caption: "The hardware bar for running MAGI-2: 8 GPUs with roughly 240 GB of memory each."
  relative: true
  hidden: false
---

Sand AI put the MAGI-2 weights on Hugging Face today: 482 billion parameters, 27 billion active per token, generating a video with synchronized audio in a single pass, from text, from an image, or from references. The most capable open-weight audio-video model anyone has released, and it is not close.

Read the license before you celebrate.

## What it is

MAGI-2 is a mixture-of-experts diffusion model for joint audio-video generation, built on 40 transformer layers with a hidden size of 6144, 256 experts per MoE layer with 8 active per token, and dense layers at the start and end of the stack. Video, audio, and text tokens share one sequence on a common time axis, which is the architecture decision that matters. Sound is generated in the same forward pass as the video, not bolted on after the fact. The model outputs at 540p or 720p, 25 or 12.5 frames per second, with stereo 44.1 kHz audio, in 16 denoising steps and no classifier-free guidance.

The weights are 965 GB in bf16, split across 41 safetensors files. The inference code is a plain PyTorch repo at [SandAI-org/MAGI-2](https://github.com/SandAI-org/MAGI-2), 72 stars and 3 forks as of the first afternoon. Docker image is pre-built on Docker Hub as `sandai/magi-2`.

The model needs five components to run: the diffusion transformer (965 GB), a video decoder from [sand-ai/MAGI-2-TurboVAED](https://huggingface.co/sand-ai/MAGI-2-TurboVAED) (0.4 GB), the Qwen3.5-27B text encoder (56 GB), the Wan 2.2 VAE (2.8 GB), and the EAR audio VAE (0.6 GB). Total footprint is roughly 1,025 GB on disk.

The hardware requirement is 8 GPUs with about 240 GB of memory each, and that is not a suggestion. Each GPU holds roughly 146 GB of the transformer weights in bf16, with peak memory on GPU 0 reaching 195 GB while the text encoder runs and up to 233 GB for a 30-second 720p clip at 25 fps. GPUs with 80 GB or 141 GB cannot hold the weights. That is stated in the official README, not inferred from the community.

MAGI-2 is not the first open MAGI model. The preview release from August 5 was 114B parameters, 6B active, and it came with an Apache 2.0 license. The preview needed 8 Hopper GPUs and generated 10-second clips at 1080p through a two-stage refiner. The community quantized it: [colinb83/MAGI-2-preview-NVFP4](https://huggingface.co/colinb83/MAGI-2-preview-NVFP4) has 183,806 downloads. People clearly wanted to run it on less.

## The license is not what "open weights" usually means

Here is where the story gets less clean. The preview was Apache 2.0, which means you can do what you want, including commercial use, as long as you keep the license and attribution files. The full MAGI-2 weights are under a document called the [MAGI Model Community License Agreement v1.0](https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE), dated December 29, 2026 (a day after the weights were pushed; whether that is a typo or intentional is unclear).

The community license works like this. Non-commercial use is free: personal learning, non-profit research, academic work. Commercial use requires a separate written license from Sand AI, with no threshold, no de minimis exception, and no definition of "small enough to not matter." That means a two-person studio that wants to generate a client-facing video, or a company that wants to evaluate MAGI-2 internally to decide whether to buy a commercial license, is already in commercial use. Section III says "any use by a for-profit organization, including internal technology selection, research and development, training and evaluation" counts. Sand AI can determine at its sole discretion whether to grant a commercial license, what to charge, and whether to require separate authorization for each activity. There is no published price. There is an email address: opensource@sand.ai.

Then there is Section V.2, which is the clause that limits what you can do with the outputs. You cannot use MAGI-2, its derivatives, or its output (including intermediate results, embeddings, logs, and synthetic data) to train, fine-tune, distill, or align any other model. That includes bulk-calling MAGI-2 to create a training dataset for something else. The restriction covers commissioning or assisting others in doing the same. If you want to do it, you need specific prior written authorization.

This is not Apache 2.0, and it is not MIT. It is a license that gives you the right to run the model for free if you are not making money, and puts everything else behind a negotiation with the company that released it.

I do not know if Sand AI changed course between the preview and the full release or if the community license was always the plan for the production model. The preview and the full model are different products with different capabilities, so a different license is not unusual. But the preview's Apache 2.0 release is what built the community momentum, and the full release is what the community will actually want. The gap between the license you expected and the license you got is the story.

## The hardware bar is the second wall

Even if the license did not matter, the hardware requirement would keep most people out. Eight GPUs with 240 GB each. That is not a data center footnote; that is the minimum. For reference, the Hopper SXM5 has 141 GB, the B200 has 192 GB. Neither meets the stated requirement. You need something in the 240 GB class or a newer platform. The README does not name a specific GPU. It names a memory floor.

The community started responding the same day. [mesmertech](https://huggingface.co/mesmertech) uploaded three quantized versions of the full MAGI-2 weights on December 28: [INT4-ConvRot](https://huggingface.co/mesmertech/MAGI-2-INT4-ConvRot), [INT8-ConvRot](https://huggingface.co/mesmertech/MAGI-2-INT8-ConvRot), and [W4A8-ConvRot](https://huggingface.co/mesmertech/MAGI-2-W4A8-ConvRot). Each carries the same "other" license designation as the original. These are derivatives of the model, which means they fall under the same community license, including the commercial restrictions.

INT4 quantization of a 482B model comes to roughly 240 GB, which is still 8x 30 GB or 4x 60 GB, while INT8 lands around 482 GB. The quantization work matters, but it does not turn MAGI-2 into a single-card model. It turns it into something you might run on a small cluster instead of a big one. I have not tested these quantized versions and I do not have the hardware to do so, so I cannot speak to how they affect generation quality at 540p or 720p.

What I can say is that the gap between "open weights" and "runnable by you" is the recurring pattern in this field. MiniMax H3 needed 8 GPUs; MAGI-2 needs 8 GPUs with more memory per card. The quantized versions will lower the bar, and the bar will still be there.

## What MAGI-2 actually generates

Within hours of the weight release, X filled with outputs from people running the closed API and the preview model. They are the only way to see what 482B parameters of audio-video generation looks like before the community gets its own runs going.

One post shows a guitarist cutting through a groove, string by string, with the audio and video synced in a way that used to require two separate pipelines and a lip-sync pass. [freeeebird2300](https://x.com/freeeebird2300/status/2137941154184454144) posted a guitar session and a drum performance the same day, both with the MAGI-2 watermark, both sounding like they were recorded with a microphone in the room.

<video controls preload="metadata" style="width:100%;border-radius:8px">
  <source src="/images/posts/magi-2-open-weights-community-license-2026/videos/harmonica.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*MAGI-2 closed-API output: harmonica performance with synced audio, posted by [@freeeebird2300](https://x.com/freeeebird2300/status/2137942925690741129) on X, December 28, 2026. Video compressed for web delivery; original posted on X.*

The scene from [@FalconG_J](https://x.com/FalconG_J/status/2137942972662780020) is a 30-second single-pass generation of a woman packing a box that keeps adding items after she closes it. The duration is the point: 30 seconds of coherent generation, start to finish, in one forward pass.

<video controls preload="metadata" style="width:100%;border-radius:8px">
  <source src="/images/posts/magi-2-open-weights-community-license-2026/videos/box-mom.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*MAGI-2 closed-API output: 30-second single-pass generation, a woman packing a box. Posted by [@FalconG_J](https://x.com/FalconG_J/status/2137942972662780020) on X, December 28, 2026.*

The city scene from [@PeterKL87](https://x.com/PeterKL87/status/2137942724779082097) shows a single tap bringing a city block back to life, with windows lighting up in sequence and traffic starting to move. The camera holds steady and the lighting shifts from dark to full street scene across the clip.

<video controls preload="metadata" style="width:100%;border-radius:8px">
  <source src="/images/posts/magi-2-open-weights-community-license-2026/videos/city-tap.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*MAGI-2 closed-API output: city block lighting up from a single tap. Posted by [@PeterKL87](https://x.com/PeterKL87/status/2137942724779082097) on X, December 28, 2026.*

These are from the closed API, not the open weights. Whether the open weights match this quality is the question the next 48 hours of community runs will answer. There are already five [Hugging Face Spaces](https://huggingface.co/sand-ai/MAGI-2) running MAGI-2 variants, including one on ZeroGPU that anyone can hit, and a [vLLM recipe](https://recipes.vllm.ai/sand-ai/MAGI-2) with launch commands and benchmarks for five GPU vendors. The [SGLang cookbook](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) has inference examples and ROCm setup. The infrastructure for community verification is there; the hardware is the bottleneck.

The GitHub repo includes a [`run_demo.sh`](https://github.com/SandAI-org/MAGI-2/blob/main/scripts/run_demo.sh) script that runs image-to-video from a sample image and prompt. The sample output is not in the repo, but the script is the fastest path from download to first clip if you have the GPUs.

## Where it sits and what comes next

The closed API version of MAGI-2 was available before today's open release and was already competitive with Kling 4, Seedance 2.5, and MiniMax H3 on sample comparisons published by [ImagineArt](https://github.com/imagine-art/magi-2-api). At $0.10 per second through one provider's API, the cost of the closed version was not trivial but not absurd for production use.

The open weights change the ceiling of what the community can build, assuming people can run it. The audio-video generation in a single pass is the capability that matters. Video models that generate audio as a separate step, or that do not generate audio at all, require a second model and a sync pass. MAGI-2 does it in one forward pass. That is an architectural advantage, and it is probably the reason the model is 482B parameters instead of 100B.

What I cannot tell you is whether the open version matches the closed version in quality. I have no independent benchmark data for MAGI-2. Sand AI has not published a technical report comparing the two. The community has had the weights for hours. That will change over the next week. When it does, the interesting question is whether the quantized versions hold up at 720p or whether they fall apart at the resolution the full-precision weights target.

## Bottom Line

MAGI-2 is the most capable open-weight audio-video model available today. The architecture is structurally better than bolted-on audio. The 16-step, no-CFG inference is clean. If you have 8x240GB GPUs and a non-commercial use case, the weights are free and the code is public. If you want to use it commercially, you need to negotiate with Sand AI before you do anything, including evaluating it internally.

If you are building on open weights and plan to monetize, the community license is a risk you need to read in full before you start. Section V.2 in particular, the clause that bans training other models on MAGI-2 output, could be a problem for anyone planning to use it as a data engine.

If you are a researcher, the license is generous and the model is the real deal. Run it, measure it, and publish what you find because the community will need independent numbers before any of this settles into something stable.

The preview was Apache 2.0. The full model is not. If you were waiting for open weights to mean open, they do not yet. What they mean right now is available for a price, or available for free if you are not selling anything.

## Sources

- [MAGI-2 on Hugging Face](https://huggingface.co/sand-ai/MAGI-2): model card, architecture, component sizes.
- [MAGI Model Community License Agreement v1.0](https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE): full license text.
- [SandAI-org/MAGI-2 on GitHub](https://github.com/SandAI-org/MAGI-2): inference code, hardware requirements, Docker image.
- [MAGI-2 Preview model card](https://huggingface.co/sand-ai/MAGI-2-preview): the Apache 2.0 predecessor, Aug 5, 2026.
- [MAGI-2 Preview tech blog](https://sand.ai/blog/magi-2-preview): architecture and training details for the preview.
- [mesmertech/MAGI-2-INT4-ConvRot](https://huggingface.co/mesmertech/MAGI-2-INT4-ConvRot): community INT4 quantization, Dec 28, 2026.
- [mesmertech/MAGI-2-INT8-ConvRot](https://huggingface.co/mesmertech/MAGI-2-INT8-ConvRot): community INT8 quantization.
- [mesmertech/MAGI-2-W4A8-ConvRot](https://huggingface.co/mesmertech/MAGI-2-W4A8-ConvRot): community W4A8 quantization.
- [imagine-art/magi-2-api](https://github.com/imagine-art/magi-2-api): closed API comparison clips.
- [Block Yuga on X](https://x.com/BlockYuga/status/2137596601988497538): community reaction, Dec 28, 2026.
- [Peter Catania on X](https://x.com/petercat721/status/2137596478936010823): community reaction with full spec breakdown.
- [freeeebird2300 on X](https://x.com/freeeebird2300/status/2137941154184454144): guitar groove output from the closed API, Dec 28, 2026.
- [IwayanLeonardo on X](https://x.com/IwayanLeonardo/status/2137941027835215872): anime jet racers output from the closed API, Dec 28, 2026.
- [VxRender on X](https://x.com/VxRender/status/2137940820946771968): ocean perspective output from the closed API, Dec 28, 2026.
- [MAGI-2 vLLM Recipe](https://recipes.vllm.ai/sand-ai/MAGI-2): launch commands and benchmarks for five GPU vendors.
- [SGLang MAGI-2 Cookbook](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2): inference examples and ROCm setup.
