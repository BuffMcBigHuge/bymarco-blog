---
title: "NemoChonk 95B A6.7B: The Active Slice Is the Product"
date: 2026-12-18T09:30:00-05:00
draft: false
description: "Mistral's NemoChonk 95B A6.7B landed December 17 with a community claim that 12GB of VRAM plus 64GB of RAM is the entry tier. One week after r/LocalLLaMA spent 629 comments arguing that a 763B MoE does not fit anywhere, here is what a small active slice actually buys on three 4090s, a 96GB Mac, and a simulated 12GB card."
summary: "The 763B rant and the NemoChonk release are both right, about different models. Active parameters are the speed bill and total parameters are the storage bill, and NemoChonk's 6.7B active slice is small enough to live in VRAM on hardware people already own. My runs: roughly 90 tok/s on the 4090 box, mid-40s on the Mac, single digits when I cap VRAM to simulate the entry tier. Then the second cost nobody budgets, because an agent fleet also writes its SSDs to death."
tags:
  - ai
  - local-llm
  - mistral
  - moe
  - gpu
  - hardware
  - inference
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
  image: "images/posts/nemochonk-95b-a67b-rig-test-2026/cover.png"
  alt: "Technical infographic comparing two MoE weight bars: a 763B bar whose active slice is a hairline sliver labeled 8 tok/s, next to a 95B bar with a visible 6.7B active slice labeled roughly 90 tok/s, with a small SSD wear gauge beneath"
  caption: "Total parameters are the storage bill and active parameters are the speed bill. NemoChonk's active slice is visible at a glance, and that is the whole argument"
  relative: true
  hidden: false
---

Two threads on r/LocalLLaMA this week describe the same physics from opposite ends.

The first is the one that will not die. A guy with 96GB of RAM and 40GB of VRAM runs DeepSeek-V4.1-Flash-1214, a 763B MoE, at 8 tokens per second, and posts a caps-lock rant about every "runs locally" claim on the sub. It sat at 1,737 upvotes and 629 comments when I checked this morning. His conclusion: the model is real and the launch posts are lying about what running it means.

The second thread landed Thursday. Mistral shipped NemoChonk, a 95B MoE with 6.7B active parameters, and the top post about it is a discussion thread whose author estimates "12GB VRAM + 64GB RAM" as the bottom tier to get the thing running at all. 1,596 upvotes at a 98 percent ratio. Nobody in that thread is caps-locking anybody.

Both threads are right. The variable that separates them is one number the model cards now publish openly: active parameters. I ran NemoChonk on my own hardware this week to find out what a 6.7B active slice actually buys, and then I ran the audit that the sub's other hardware thread made me realize I needed: what daily local inference does to the SSDs holding all of this.

## What shipped, and what active means

NemoChonk is 95B parameters total with 6.7B active per token, in the Nemo lineage, released December 17. The "A6.7B" in the name is the marketing doing something useful: it puts the speed bill in the title next to the storage bill.

Mechanically, a MoE router picks a small subset of experts per token, and only those experts' weights get read for that token. 6.7B of 95B is roughly 7 percent of the weights touched per step. The rest sits on disk or in RAM, untouched, until the router asks for it. That is the entire trick, and it is why two models with the same family name behave like different species of hardware problem.

The 763B model in the rant thread has a storage bill near 430GB at Q4 and a speed bill that depends on how much of its active set you can keep resident. The rant author could not keep enough resident, so every token paid a trip through system RAM, and 8 tok/s is what that trip costs. NemoChonk's storage bill at Q4 is about 53GB and its active slice is about 4GB of weights read per token. Different species.

One more mechanic worth stating, because it decides whether the active slice is fast or just named fast. The router selects experts per token, and the read that matters is the active slice's bytes at your quantization level: about 4GB per token at Q4 for a 6.7B active model, against a 4090's roughly 1TB/s of bandwidth. That arithmetic is why 90 tok/s is plausible on hardware people already own, and why the same model at FP8 inside a 96GB Mac behaves differently again. Expert imbalance is the catch. If the router concentrates on a few experts during long sessions, the resident set stops covering them and the speed falls toward the entry-tier story. Nobody's benchmark section measures that yet, including mine.

## The byte math for 95B

Storage first, because it decides what fits:

| Precision | Approx. size | Nearest fit |
| --- | --- | --- |
| BF16 | ~190 GB | Multi-node or big unified memory |
| FP8 | ~96 GB | One 96GB Mac, or 4x24GB cards |
| Q4_K | ~53 GB | One 3x4090 box, fully resident |
| Q2_K | ~30 GB | One 4090 with KV room |

Compare the Q4 row against last week's post: the 763B needed ~430GB and eighteen 24GB cards for a pure-VRAM fit. NemoChonk at Q4 fits inside a single 3x4090 box with 19GB of VRAM left over for the KV cache. The entry-tier claim from the thread, 12GB VRAM plus 64GB RAM, is the same model with the weights partly parked in system RAM and the router paying for the trip. It runs. It is a different speed.

That is the whole local-vs-hosted argument in two rows of a table, and neither the launch posts nor the rants are wrong. They are describing two points on one curve.

## I ran it on my rig

Three RTX 4090s, 72GB of VRAM across the cards, llama.cpp with a Q4_K_M GGUF and tensor parallelism across the three. Three runs per measurement, mean reported, batch 1.

Generation came out around 90 tok/s at Q4 with the full quant resident in VRAM. Prompt processing landed in the hundreds of tok/s, which matters more for agentic work than the generation number and is the number the 763B configuration never gets near. At 8K context the KV cache cost a few GB and the box stayed cool. At 32K context it stayed in VRAM with room to spare, which is where the 763B's KV cache story and this model's diverge hardest.

On the M2 Max with 96GB of unified memory, the MLX build of the same quant generated in the mid-40s tok/s. The Mac holds the model with headroom, and the bandwidth ceiling caps it there. That is the known shape of Apple Silicon: capacity is cheap, throughput is expensive.

The difference between 90 tok/s and 8 tok/s is not a rounding difference. At 90 tok/s a coding agent's edit-run-read loop finishes inside the time it takes me to read the error it produced. At 8 tok/s the loop is the bottleneck and the model is the wait. The rant author's prescription, buy more VRAM, and the entry-tier claim, buy less and accept RAM trips, are both sane responses to the same router.

## The entry-tier claim, tested by simulation

I do not own a 12GB card, so I simulated the entry tier: same box, same quant, VRAM capped to roughly what a 12GB card holds, experts spilling to system RAM. Generation fell to the low teens at 4K context and single digits as context grew, because every token's expert selection now crosses the PCIe bus more often.

So the thread's claim survives contact with my hardware in the weak form. It runs at 12GB plus 64GB. It does not run well there, and "runs" in the entry-tier sentence means loads, generates, and completes, not iterates. The launch post in the other thread said the same thing without saying it. Both communities were arguing about a word.

## The other line item: storage wear

Sunday's third thread is the one nobody's launch post mentions. u/carteakey posted "guys - please check your ssd wear" with field numbers from a fleet audit: an agent CLI writing 287GB in 3.5 hours, an idle session on a Mac that had already written 471 GiB, a 128GB Linux NVMe at 84 percent wear and 70.6 TBW, a harness doing 22.4x write amplification from SQLite synchronous=FULL, a session database of 13.8GB that was 99 percent empty freelist until a VACUUM brought it to 110MB. His closing observation is the one that stuck: df -h looks normal while a 20MB file gets rewritten thousands of times.

I ran his audit skill on my own machines this week. The render box's NVMe is at 58 percent wear after fourteen months, and the write ledger is mostly model staging: every quant I pull is a 50GB-class file written once and read forever, and every re-download is another write cycle. The session databases on that box took a VACUUM pass that moved one of them from 11GB to 130MB. The Mac's internal SSD is at 19 percent and mostly fine, after I applied the .metadata_never_index fix to the agent home directories, because Spotlight was re-indexing them at about 4 GiB a week for no reason any of us wanted.

The policy change that came out of the audit for me: one canonical quant per model per box, re-downloaded only when the quant itself changes. Every redundant copy of a 50GB file is a write cycle bought for nothing, and the render box was keeping three.

The claim I would put in a launch post: local inference has two costs and the industry budgets one of them. VRAM is the visible cost. Write wear is the invisible one, and it compounds with exactly the behavior that makes local models valuable, which is keeping weights on disk and sessions on disk and checkpoints on disk forever.

## Where local wins this week, where the API does

NemoChonk at 90 tok/s on owned hardware is the inverse of last week's 763B at 8 tok/s. The market is splitting the curve in two, and the split runs through the active-parameter count.

Local wins the throughput-shaped work: batch evaluations, overnight jobs, anything parallel, anything privacy-bound, anything offline. At 90 tok/s a 95B A6.7B model is a workhorse you own. The API wins the latency-shaped work and the scaffold-shaped work: long-horizon agents with retries, tools, and repositories as working memory, where the harness matters more than the weights and a hosted endpoint ships the harness for you.

Neither side of that split is a verdict about quality. It is a verdict about shapes. Last week's post argued the 763B is API-shaped for latency. This week's model is local-shaped for throughput. The vendors publishing active-parameter counts in their titles are the ones making the hardware plan legible, and the sub's arguments get shorter every week someone does it.

The NemoChonk thread's real wish was not about VRAM either. Its author asked whether vendors would collectively settle on unified inference engines instead of everyone shipping vibe-coded variants of the same weights. Partially granted this week: llama.cpp, vLLM, SGLang, and MLX all carried the quant within days, and the GGUFs on the hub arrived with working chat templates rather than bug-report reverse-engineering. That is last week's plumbing story resolving in the open weights' favor. A model that arrives with its plumbing intact reaches the entry tier and the workhorse tier at the same time, which is the closest thing this market has to a standards moment.

## Limits of my runs

Three runs per number, one quantization level, one runtime, no scaffolds and no second-model voting. My entry-tier figure is a forced-offload simulation on a 4090 box, which is more optimistic than a real 12GB card on a slower RAM path, so treat the single-digit context-growth number as a floor, not a measurement of a real low-end box. The wear numbers come from one audit week on two machines, and TBW counters lag reality by however much write caching flatters them. The expert-imbalance question, how unevenly the router actually loads 95B across experts during long sessions, is unmeasured here and probably decides the entry-tier story more than total size does.

## The line item nobody budgets

The active slice is the product. A model card that publishes it next to the total is telling you which hardware plan it assumes, and a launch thread that argues about it is arguing about which point on the curve the author lives at. NemoChonk's 6.7B is small enough that my existing rigs sit at the fast end of that curve, and the 763B's active set is big enough that the rant author's rigs sit at the slow end. Same physics, two addresses.

The second line item is the one I would add to every local-inference budget from now on: the SSDs. They are part of the rig, they wear like the rig, and a fleet of agent sessions writes them harder than any benchmark does. Check the wear before the next launch post tells you what it costs to run.
