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

INT4 quantization of a 482B model comes to roughly 240 GB, which is still 8x 30 GB or 4x 60 GB, while INT8 lands around 482 GB. The quantization work matters, but it does not turn MAGI-2 into a single-card model. It turns it into something you might run on a small cluster instead of a big one.

Alisson Anjos shipped a full ComfyUI quantization pipeline 48 hours after the release. The QTIP 2-bit variant is 128 GB and runs on 8-32 GB VRAM via NVMe streaming. The measured performance is in the section below; the short version is 4 minutes 17 seconds for a 5-second clip on a 32 GB GPU with 128 GB RAM, with PSNR and SSIM data to back up the quality claim.

What I can say is that the gap between "open weights" and "runnable by you" is the recurring pattern in this field. MiniMax H3 needed 8 GPUs; MAGI-2 needs 8 GPUs with more memory per card. The quantized versions will lower the bar, and the bar will still be there.

## The community cracked the hardware bar in 48 hours

The hardware section above describes the problem. The community answered it before the week was out.

Alisson Anjos (GitHub: [alisson-anjos](https://github.com/alisson-anjos), X: [@Alissonerdx](https://huggingface.co/Alissonerdx)) built a complete ComfyUI node package and quantization suite for MAGI-2. The repo, [`alisson-anjos/MAGI-2-ComfyUI`](https://github.com/alisson-anjos/MAGI-2-ComfyUI), has 62 stars and 4 forks as of writing, and the weights are hosted at [`Alissonerdx/MAGI-2-ComfyUI`](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI). They ship the day after the model dropped.

The approach is not new in spirit. Quantize the weights, stream from disk, let the user pick the tradeoff. The execution is specific to MAGI-2's architecture and it works.

### Four quantization tiers

| Variant | Size on disk | Runs on | Speed | Quality vs BF16 |
| --- | ---: | --- | --- | --- |
| `QTIP 2-bit` | 128 GB | 8-32 GB VRAM, 64-128 GB RAM | Fast | PSNR 14.7-17.8 dB, SSIM 0.68-0.77 |
| `lf-ternary` (1.60 bpw) | 113 GB | 8-32 GB VRAM, 32-64 GB RAM | Fast | Best progressive sweet spot |
| `lf-2bit` (2.00 bpw) | 150 GB | 16-32 GB VRAM, 128 GB RAM | Fast | Sharper than ternary |
| `W4A8 int` (4-bit) | 256 GB | 24-32 GB VRAM, 128 GB RAM | Slower | Closest to 965 GB BF16 |

All four run from 8-32 GB VRAM via `O_DIRECT` / Windows `FILE_FLAG_NO_BUFFERING` disk streaming. The key insight is that the model loads layer by layer from NVMe into VRAM on demand, so the VRAM bar is the working set of one layer plus activations, not the full model. The 32 GB RTX 5090 with 128 GB RAM holds the entire 128 GB QTIP 2-bit model resident in VRAM + RAM with zero SSD reads after the first step.

Add roughly 20 GB for the Qwen3.5-27B text encoder (also quantized to W4A8, 17 GB) and the three VAEs.

### The ComfyUI node package

The repo installs into `ComfyUI/custom_nodes/MAGI-2-ComfyUI` and provides:

- A `MAGI-2 · Load Model` node that auto-detects your hardware and picks the right streaming parameters.
- T2V, I2V, and R2V workflow templates in the `examples/` directory.
- A `download_models.py` script that fetches the quantized weights, the text encoder, and the VAEs in one command.
- Selectable attention backends: Default, Flash H8, SageAttention, Sol Sparse (experimental), and Spark.
- Chunked FP32 HyperConnection that saves 5-11.5 GiB of transient VRAM on 12-second clips.
- DMD2 distillation LoRAs that cut generation from 16 steps to 4-6 steps.

The most recent push was today, December 29, at 16:09 UTC. The README says "new nodes, speedups, and workflows ship frequently. Always update before running benchmarks." This is an active build, not a weekend project.

### Verified performance on consumer hardware

Alisson published same-seed comparisons between W4A8 (4-bit) and QTIP 2-bit on a simulated consumer PC with 32 GB VRAM and 128 GB RAM at 640×352, 5 seconds, 16 steps:

| Metric | W4A8 (4-bit, 256 GB) | QTIP 2-bit (128 GB) |
| --- | ---: | ---: |
| Time per clip | 11m 34s | 4m 17s |
| Steady sec/step | 43.3s | 13.9s |
| Peak VRAM | 66.9 GiB | 24.5 GiB |
| Peak RAM | — | 98.5 GiB |
| PSNR vs each other | — | 14.73 dB (barista) / 17.76 dB (fox) |
| SSIM | — | 0.6797 / 0.7657 |
| Audio correlation | — | 0.891 / 0.930 |

<video controls preload="metadata" style="width:100%;border-radius:8px">
  <source src="/images/posts/magi-2-open-weights-community-license-2026/videos/qtip-vs-w4a8.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*W4A8 vs QTIP 2-bit, same seed (77), barista portrait and hands, 640×352, 5 seconds, 16 steps. QTIP 2-bit at 128 GB total is 3× faster than W4A8 at 256 GB. Source: [Alissonerdx/MAGI-2-ComfyUI](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI).*

QTIP 2-bit is 3× faster and uses 2.7× less VRAM than W4A8. The PSNR numbers say the two quantizations disagree by roughly 15-18 dB, which is meaningful but not catastrophic. The audio correlation at 0.89-0.93 means the sound tracks are close. This is the version you run if you have a 32 GB GPU and 128 GB of RAM and you want a clip in 4 minutes instead of 11.

### The 12-second multi-shot

The showcase clip is a 12.24-second anime crossover: Goku charges a Kamehameha, Will Smith eats spaghetti, the Kamehameha hits the house. Three shots, two modalities (anime and photorealistic live action), one forward pass, 35,368 tokens, 44.1 kHz stereo audio, 16 steps with Turbo 1.9× cache mode (three steps skipped).

<video controls preload="metadata" style="width:100%;border-radius:8px">
  <source src="/images/posts/magi-2-open-weights-community-license-2026/videos/goku-willsmith.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*12.24 seconds, 153 frames, 35,368 tokens, 44.1 kHz stereo, 16 steps with 3 cache-skipped. W4A16 audio/text outlier protection, Turbo 1.9× first-block cache. Source: [Alissonerdx/MAGI-2-ComfyUI](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI).*

Total end-to-end time was 13.4 minutes on the benchmark machine. Text encode took 4.8 seconds. Decode (TurboVAED + EAR_VAE) took 3.61 GiB peak VRAM. The three skipped steps (6, 8, 10) each took 4.7-4.8 seconds, compared to roughly 13.9 seconds for a full step.

### Reference-to-video

The R2V mode takes reference images and generates video that continues or transforms them. The showcase pairs a grandpa reference with a T-Rex and a grandma reference with a CEO cat, both in 8-second clips with 44.1 kHz stereo.

<video controls preload="metadata" style="width:100%;border-radius:8px">
  <source src="/images/posts/magi-2-open-weights-community-license-2026/videos/r2v-showcase.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*R2V showcase: Grandpa + T-Rex (1 ref) and Grandma + CEO Cat (2 refs), 8.08 seconds each, 44.1 kHz stereo. Source: [Alissonerdx/MAGI-2-ComfyUI](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI).*

### The batch run

Ten videos in one batch pass (seeds 100-109), 640×352 at 12.5 fps, 5 seconds each, 16 steps, Turbo 1.9× cache. Total: 48.5 minutes for 10 clips, or 4.8 minutes per video. Peak VRAM: 27.65 GiB. This is the layer-shared batching the node package enables: all ten share the same weight stream.

The prompts and metrics for all ten are in [`SAMPLES.md`](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI/blob/main/SAMPLES.md).

### What you need to run it

```bash
# Clone the node package
git clone https://github.com/alisson-anjos/MAGI-2-ComfyUI ComfyUI/custom_nodes/MAGI-2-ComfyUI
cd ComfyUI/custom_nodes/MAGI-2-ComfyUI

# Download the default QTIP 2-bit weights (~128 GB)
python download_models.py --quant qtip2

# Or pick a different tier
python download_models.py --quant lf-ternary   # 113 GB, 1.60 bpw
python download_models.py --quant lf-2bit      # 150 GB, sharpest 2-bit
python download_models.py --quant w4a8         # 256 GB, max fidelity

# Restart ComfyUI, load the MAGI-2 · Load Model node, pick your weights
```

Hardware floor: an 8-12 GB VRAM GPU, 32 GB RAM, and 150+ GB of NVMe space for the QTIP 2-bit weights plus the text encoder and VAEs. The RTX 5090 with 32 GB VRAM and 128 GB RAM is the sweet spot: the full 128 GB model stays resident and you get zero SSD reads after step 1.

Three RTX 4090s with 24 GB each and 96 GB unified memory would run the QTIP 2-bit model at the same peak VRAM (24.5 GiB fits on a single 4090) but with 96 GB of RAM instead of 128 GB, which means roughly 30 GB of the model would stream from disk every step instead of staying resident. It works. It is slower. The 3×4090 setup is not the hardware this pipeline was benchmarked on, and the timings above come from a 32 GB VRAM + 128 GB RAM machine.

### The distillation LoRAs

The 16-step default is not the only option. The repo ships DMD2 distillation LoRAs that cut generation to 4-6 steps. The recommended file is `magi2_dmd2_v3_4-6step_WIP_g0042.safetensors` (109 MB), verified with QTIP 2-bit and W4A8. At 6 steps, a 5-second clip drops from roughly 14 seconds per step to about 84 seconds total denoise time. The quality cost is real. This is distillation, not magic. The speed gain is the difference between a demo and a workflow.

### What this does to the hardware narrative

The official MAGI-2 README says 8 GPUs with 240 GB each. That is the full-precision BF16 requirement and it is accurate for running the unquantized weights. The community answer, 48 hours later, is: quantize to 2-bit, stream from NVMe, run on one consumer GPU with 32 GB VRAM, generate a 5-second clip in 4 minutes. The PSNR between QTIP 2-bit and W4A8 is 15-18 dB, which is not identical but it is close enough that the difference shows up in a side-by-side comparison, not in a normal viewing experience.

The hardware bar was not a wall. It was a starting position that the community lowered before the week was out. The 8×240GB number describes what you need to run the model as Sand AI intended it. The 1×32GB number describes what you need to run the model as it exists 48 hours later, thanks to someone who read the weights and wrote the code.

That is the thing open weights are supposed to do. The license says you cannot train other models on the output. The quantization is a derivative. The LoRAs are derivatives. Whether those derivatives fall under the community license's commercial restrictions is a question the license does not answer clearly, and it is the question that matters for anyone building on this.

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

What I cannot tell you is whether the open version matches the closed version in quality. The community has benchmark data now: Alisson's same-seed W4A8 vs QTIP 2-bit comparisons measure how close the quantized versions are to each other, not to the closed API. A direct comparison of the open weights against the closed API at 540p and 720p has not been published yet. The HF Spaces running MAGI-2 variants will make that comparison easier to do, and the quantized versions' ability to hold up at 720p is the open question.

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
- [Alissonerdx/MAGI-2-ComfyUI on Hugging Face](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI): W4A8 and QTIP 2-bit quantized weights, sample videos, benchmark metrics.
- [alisson-anjos/MAGI-2-ComfyUI on GitHub](https://github.com/alisson-anjos/MAGI-2-ComfyUI): ComfyUI custom nodes, workflow templates, DMD2 distillation LoRAs.
- [SAMPLES.md](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI/blob/main/SAMPLES.md): 10-video batch prompts and full metrics.
- [LatentFlow](https://github.com/alisson-anjos/LatentFlow): the quantization engine used for all MAGI-2 ComfyUI variants.
- [MAGI-2 Prompt Guide](https://sand.ai/resource/magi-2-prompt-guide/): official prompt structure for T2V, I2V, and R2V.
