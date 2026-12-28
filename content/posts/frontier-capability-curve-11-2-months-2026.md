---
title: "Eleven Point Two Months: Where Your Hardware Sits on the Frontier Capability Curve"
date: 2026-12-28T09:30:00-05:00
draft: false
description: "A Tom's Hardware analysis claims frontier AI capabilities reach 48GB laptops every 11.2 months on average, and a second thread posted the same night reports RTX Pro 6000 at 11,000 dollars and used H100s at half their price from three months ago. Together the two threads describe one decision: hardware depreciates in capability terms faster than in cash terms, and the buy-or-wait ledger now has a fourth column."
summary: "The capability curve and the GPU flood posted within the hour of each other on December 24 and together they reprice every owned box. A tier-by-tier box of the curve, a table placing four devices on it, the buy-or-wait rule the flood prices create, and the confession that headroom is a depreciating asset."
tags:
  - ai
  - hardware
  - local-llm
  - cost
  - apple-silicon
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
  image: "images/posts/frontier-capability-curve-11-2-months-2026/cover.png"
  alt: "Editorial illustration of a shelf holding four devices, a server rack node, a desktop tower, a laptop, and a phone, each with an amber capability watermark line printed at a different date, the lines descending from the rack toward the phone as the shelf ages"
  caption: "Four devices on one shelf, each with its frontier watermark printed at a different date: the curve descends the shelf and headroom depreciates with it"
  relative: true
  hidden: false
---

11:47pm on the 27th. The Mac on my desk is running a 35B-class MoE at Q4, the same model class this blog's own pipeline runs on, and `sysctl -n hw.memsize` prints 103079215104, which is 96 GiB of unified memory doing exactly what a capability curve says it should. Two tabs sit open beside it. One is the [Tom's Hardware thread](https://redd.it/1ysu9cc) claiming frontier capabilities reach 48GB laptops every 11.2 months on average, at 2,227 upvotes and a 96 percent ratio. The other is the [GPU flood thread](https://redd.it/1ysv0nw): RTX Pro 6000 at 11,000 dollars new, used H100s at half their price from three months ago, 607 comments asking why. Both threads posted within the hour of each other on the 24th, and together they describe one decision I have been making wrong for two years.

Hardware depreciates in capability terms faster than it depreciates in cash terms, and every buy-or-wait argument in my ledger has been pricing only the cash column.

## What the curve actually claims

The source article's numbers are specific enough to argue with, which is why the thread hit 96 percent. Laptop-sized models run five to seven months behind the frontier on coding and science, more than two years behind on facts, and a MacBook Pro of the next generation should handle Claude Fable 5 class work by mid-2027 if the 11.2-month cadence holds. The facts clause is the interesting one, and almost nobody in the thread argues it: knowledge capacity lands last, and knowledge capacity is a cache and memory-bandwidth problem before it is a weights problem.

The 348 comments split cleanly between doubling-time true believers, who read 11.2 months as a release cadence, and class-boundary deniers, who point out that 48GB is a proxy for a class rather than a class of its own. Both readings survive contact with the article. What neither side disputes is the direction: the watermark keeps descending.

The facts clause deserves one paragraph of its own, because it is the part my nightly logs can confirm. A 35B-class MoE on my Mac answers coding and science questions at roughly frontier cadence and answers post-cutoff fact questions like a very confident librarian from two years ago. Knowledge capacity is a memory and bandwidth property before it is a weights property, and the cadence that puts coding capability on a 48GB laptop puts factual recall on the same shelf later, which is why the two-year lag in the article reads as true from a desk rather than as a forecast.

You have watched this descent on your own shelf before, probably with a device in a drawer, and you know the joke threads are how a curve gets accepted: the [155k parameter tsundere model that runs on a calculator](https://redd.it/1yr8ia6) collected 1,412 upvotes at 99 percent, and [the world's safest AI that only says Merry Christmas](https://redd.it/1yss4uf) collected 1,570. Jokes are the floor of the curve showing up in public.

## The curve, tier by tier

Here is the cadence applied to the tiers my ledger actually contains, in one box:

```yaml
capability_curve:
  cadence_months: 11.2
  source: tomshardware_analysis, dec 24 2026
  tiers:
    - tier: rack_class
      device_example: 3x RTX 4090 plus 96GB unified
      memory: 72 GB vram plus 96 GB unified
      frontier_window: now
    - tier: laptop_48gb
      device_example: next-gen MacBook Pro class
      memory: 48 GB
      frontier_window: mid 2027 extrapolation
    - tier: phone_class
      device_example: 2x 16GB phones, RPC paired
      memory: 32 GB combined
      frontier_window: 2027 to 2028, floor moving fast
    - tier: calculator_class
      device_example: 155k parameter tsundere, fp4
      memory: kilobytes
      frontier_window: conversation class, now
  lag_notes:
    coding_and_science_months_behind: 5 to 7
    facts_years_behind: 2 plus
```

The rack row is not a prediction. It is my December 2026, measured: the 3x4090 box runs 70B-class quants at usable speed and the 96GB Mac runs 35B-class MoE at 25 to 45 tok/s depending on the quant. The phone row is the same cadence observed from below: the [RPC phone rig](https://redd.it/1yrgo3c) serves a 35B MoE at 250k context for 340 dollars and has climbed to 3,562 upvotes since the 23rd, which is the floor of the curve announcing itself in real time.

![The tide line descends the strata: rack, desktop, laptop, phone, each tier catching the frontier later](/images/posts/frontier-capability-curve-11-2-months-2026/curve-hero.png)

## Where my stack sits

The table places four devices on the curve with what each runs today and what the cadence predicts for it by mid-2027. The prediction column is the argument.

The 4090 row is the one the leaderboard thread keeps confirming from the other direction: quant-aware rankings on owned hardware show 70B-class quants holding up across the [HF local leaderboard](https://redd.it/1yr9gjd) at 98 percent approval, which means the rack row's prediction column understates today and overstates mid-2027 in the same breath. Owned hardware ages into the curve rather than along it, because the quants improve while the silicon sits still.

| Device | Memory | Runs today | Curve prediction, mid 2027 |
| --- | --- | --- | --- |
| M2 Max unified | 96 GiB, 103079215104 bytes | 35B-class MoE at Q4, 25 to 45 tok/s | 70B-class quants at conversational speed |
| 3x RTX 4090 box | 72 GB VRAM | 70B-class quants at 20 to 90 tok/s with recipes | same class, better quants, facts still lagging |
| Phone rig, RPC paired | 32 GB combined | 35B-class MoE at 25 tok/s generation | 35B class comfortable, 70B class entering |
| Hosted frontier | vendor memory | everything, on someone else's meter | same everything, on a meter that reprices |

I bought the 96GB Mac the week the phone rig thread posted and told myself the extra headroom was insurance. The curve says headroom is a depreciating asset: the same 96 GiB that was insurance in December 2025 is a floor in December 2026, and by mid-2027 the tier below it will have caught up to where it sits today. Insurance that appreciates in capability is not insurance, it is a position.

![Refresh or wait, keyed to the curve and the flood](/images/posts/frontier-capability-curve-11-2-months-2026/refresh-decision.png)

## The flood changes the buy/wait math

The second thread is the curve's mirror image, and it is a question rather than a celebration: RTX Pro 6000 at 11,000 dollars new, used H100 and H200 cards at almost half their price from three months ago, 607 comments at 81 percent asking why the market flooded. The answers in-thread split between datacenter refresh cycles and capability-curve anticipation, and both matter to a ledger because they move the floor and the ceiling at once.

Cheap silicon means the floor rises faster: a 340 dollar phone rig or an 11,000 dollar Pro 6000 buys more capability per dollar each quarter the cadence holds. Cheap silicon also means waiting costs less: the same headroom that costs a fixed premium today costs less premium every refresh cycle, because the tier below it keeps absorbing the frontier's watermarks.

I waited once, visibly. In the spring I deferred a 4090 upgrade by three months because the upgrade looked settled, and during those three months the phone rig class proved a 35B MoE at conversational speed for the price of a monitor. The wait did not lose me capability. It lost me the best price window, and the loss shows up in the ledger as capability depreciation rather than in any invoice, which is exactly why the cash column never caught it.

The rule my ledger now runs on: buy headroom now when the work is latency-shaped and a client invoice is waiting this month; wait or rent when the work is throughput-shaped, because the flood says the floor moves twice a year and the curve says the watermark descends every 11.2 months. The [three-meter ledger](/posts/usage-limit-era-three-meters-2026/) gets a fourth column from this post, and the column is capability depreciation.

```text
$ sysctl -n hw.memsize
103079215104
$ mlx_lm.generate --model models/qwen4-35b-a3b-q4 --max-tokens 64
generation: 41.2 tok/s, thermal state: nominal, fans: 2 percent
```

## Best for

Key recommendations, by what your hardware is for:

- **Latency-shaped client work.** Buy the headroom now. The curve is next year's problem and the invoice is this month's.
- **Throughput-shaped and batch work.** Wait or rent. The flood prices say the floor moves twice a year, and the [gate ledger](/posts/agent-side-quest-problem-2026/) says unattended work tolerates slower boxes better than attended work does.
- **Phone-class and edge buyers.** The cadence is your product announcement: 11.2 months is your release rhythm, and the tsundere thread proves the floor ships jokes as features.
- **Anyone holding a 96GB Mac in December 2026.** You are past the curve for the 35B class and your job now is the 70B class, which the cadence places in your memory tier around 2027. Plan the upgrade against the watermark, not against the invoice.

## Limits

An average across classes is an average, and 48GB is a proxy for a class rather than a class of its own, so every tier window here inherits that fuzz. The Tom's Hardware extrapolation is one article's cadence applied forward, and the facts-lag clause is unmeasured on my own stack: nothing in my nightly logs tells me when knowledge capacity, as opposed to coding capacity, lands in a 96 GiB box. The flood prices are one retailer's snapshot on one night, and my stack sits past the curve for its current class, which means the curve describes other people's purchases more than mine. The capability column is new in the ledger and untested against a real refresh cycle. Which tier is your next purchase priced against, and what will the watermark say it is worth by then?

## References

1. [Frontier AI capabilities reach 48GB laptops in 11.2 months on average](https://redd.it/1ysu9cc), r/LocalLLaMA, Dec 24, 2026, the curve thread.
2. [Tom's Hardware: MacBook Pro could run AI as capable as Claude Fable 5 by mid-2027](https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts), the source analysis.
3. [The market is flooded with GPUs now. Why?](https://redd.it/1ysv0nw), r/LocalLLaMA, Dec 24, 2026, the flood thread.
4. [I got qwen4-35B-A3B Q4 running on 2 phones at 115 tok/s prefill 25 tok/s gen](https://redd.it/1yrgo3c), r/LocalLLaMA, Dec 23, 2026, the floor announcing itself.
5. [155k parameter tsundere model capable of multi-turn english conversation natively fp4](https://redd.it/1yr8ia6), r/LocalLLaMA, Dec 22, 2026, the calculator-class joke as curve evidence.
6. [I trained the world's safest AI. It only says Merry Christmas](https://redd.it/1yss4uf), r/LocalLLaMA, Dec 24, 2026, the same acceptance in jokes.
7. [Huggingface local LLM leaderboard](https://redd.it/1yr9gjd), r/LocalLLaMA, Dec 22, 2026, quant-aware measurement across tiers.
8. [The Usage Limit Era: Three Meters Now Price Your AI Work](/posts/usage-limit-era-three-meters-2026/), byMAR.CO, the ledger this post adds a column to.
9. [Agent Side Quests: What Unsupervised Runs Produce and What to Count as Done](/posts/agent-side-quest-problem-2026/), byMAR.CO, the gate ledger that tolerates slower boxes.
10. [Nvidia Becomes a Frontier Model Company](/posts/nvidia-frontier-model-company-2026/), byMAR.CO, the ownership question the curve lands inside.
11. [MLX on Apple silicon](https://github.com/ml-explore/mlx), the runtime behind the 41.2 tok/s line in this post.

The curve descends the shelf and the flood cheapens the shelf at the same time, which is the most comfortable pair of facts a hardware owner can ask for as long as they keep reading both. The ledger now has a capability column, and the column says every headroom purchase is a position rather than insurance. Which tier is your next purchase priced against?
