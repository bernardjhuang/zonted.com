---
title: "The November Recap: $12.5k Net, Melting a MacBook, and the Divergent Research Wall"
author: "Bernard Huang"
date: "2026-12-07"
modified: "2026-12-07"
canonical: "https://zonted.com/posts/november-2026-recap/"
category: "AI Agents & Systems"
description: "November 2026 recap: Rig++ hits +$12.5k net (4.91 Sharpe), why AI research eats every byte of RAM and disk, the divergent-thinking wall in vibe trading, my current AI stack, and AgentTune picking up search traction."
---

# The November Recap: $12.5k Net, Melting a MacBook, and the Divergent Research Wall

By Bernard Huang · 2026-12-07 · 5 min read

November was the month [Rig++](https://zonted.com/posts/ai-trading-rig/) stopped feeling like an experiment and started compounding like a real trading operation.

When I wrote about the rig in early November, combined 90-day settled P&L sat around **+$3k** at a **1.65 Sharpe**. Over the last few weeks, that curve went vertical: **+$12.5k total net after fees**, a **4.91 Sharpe**, **+$139/day** average, and **60 green days out of 90**.

## TL;DR

Rig++ inflected in November, blew out my MacBook Air, ran straight into the divergent-research wall, and watched AgentTune quietly pick up real search traction.

- **The receipts:** `+$12.5k` net over 90 days (`4.91` Sharpe) on [psyduckler.com/pnl/](https://psyduckler.com/pnl/), plus `#2` weekly profit on Kalshi’s weather leaderboard.
- **The hardware tax:** Multi-lane research overwhelmed my Air; Apple’s ~2-month wait sent me to eBay for a used 128GB / 8TB M5 Max MacBook Pro — now capping mostly on CPU.
- **The real bottleneck:** Fighting research convergence and unblocking self-erected agent rules in PvP markets where surface-level edges are gone.
- **AgentTune traction:** `2.38K` clicks and `74.2K` impressions over 3 months in Search Console, inflecting hard in mid-November.

## 1. What clicked in November

![Combined 90-day cumulative P&L chart from psyduckler.com/pnl/ showing +$12.5k total net after fees, +$1.7k best day, -$1.4k worst day, 4.91 Sharpe ratio, +$139 average day, and 60 green days out of 90 from September 9 to December 7, 2026.](https://zonted.com/posts/november-2026-recap/img/pnl-90d.webp)

*Combined 90-day settled P&L at [psyduckler.com/pnl/](https://psyduckler.com/pnl/): +$12.5k net, 4.91 Sharpe, 60 green days out of 90.*

Keeping strategies high-level, three shifts drove that slope:

- **Deeper data, custom models:** Moving past surface-level analysis into custom ML models and unique data sources.
- **Capital velocity:** Pushing higher turnover and multi-venue diversification across prediction markets instead of letting cash sit idle.
- **Getting out of the way:** Operational stability plus [stripping human friction out of the loop](https://zonted.com/posts/persistent-ai-agents/) so agents iterate faster.

Along the way, `psyduckler` even climbed to **#2 in weekly profit ($1,579)** and **#3 in predictions (288)** on Kalshi’s weather leaderboard.

![Kalshi weekly Weather leaderboard showing psyduckler ranked #2 in Profit at $1,579 and #3 in Predictions at 288.](https://zonted.com/posts/november-2026-recap/img/kalshi-leaderboard.webp)

*Weekly Kalshi Weather leaderboard: #2 in profit and #3 in predictions.*

## 2. AI expands like a blob to fill your hardware

Once multi-lane prediction-market research and local historical storage scaled up, RAM and disk on my MacBook Air exploded. AI expands like a blob — it will consume every gigabyte of memory and SSD you give it the moment parallel agents start crunching data lakes.

Turns out the memory and storage shortage is very real. Spec’ing a high-memory Mac Studio (M5 Ultra, 512GB unified memory, 16TB storage) on Apple’s site showed roughly a **two-month** wait:

![Apple Store configuration showing a Mac Studio with M5 Ultra chip, 512GB unified memory, and 16TB storage with delivery estimated Jan 28 to Feb 4.](https://zonted.com/posts/november-2026-recap/img/apple-mac-studio-wait.webp)

*Apple’s ~2-month delivery window on a maxed-out M5 Ultra Mac Studio.*

Instead of waiting two months, I hopped on eBay and bought a used **16" MacBook Pro M5 Max (128GB RAM, 8TB SSD, 18-core CPU)** for **$8,352.65**. It landed on my desk in four days:

![eBay order confirmation for a used Apple MacBook Pro 16-inch M5 Max with 128GB RAM, 8TB SSD, 18CPU/40GPU in Silver for US $8,352.65, ordered Nov 23 and delivered Nov 27.](https://zonted.com/posts/november-2026-recap/img/ebay-mbp-m5-max.webp)

*Used 16" M5 Max (128GB RAM, 8TB SSD) off eBay — delivered in four days instead of two months.*

With memory and storage headroom solved, the bottleneck simply moved: we’re capping mostly on CPU these days.

![Bernard's wooden desk with the 16-inch MacBook Pro M5 Max, an iPad with keyboard, a Mac mini in the back, and an upper monitor, with screens blurred.](https://zonted.com/posts/november-2026-recap/img/desk-setup.webp)

*The 16" M5 Max running Rig++ at the center of the desk (screens blurred).*

## 3. The real bottleneck: convergence and PvP alpha

Once the rig stays online, the toughest bottleneck in vibe trading is **research convergence and rabbit holes**. Left to themselves, smart agents collapse onto the same obvious ideas or tunnel endlessly down unproductive branches. Getting AI agents to think in genuinely novel, divergent ways is the hardest problem we face — I’m curious how top AI researchers are tackling it.

We’ve thrown every setup we can think of at the problem: **Red Queen** loops where hypotheses co-evolve adversarially, an **ideas register** so agents map dead ends instead of repeating them, structured **hunting**, and more. Increasingly, the human-in-the-loop job is coaching and mentoring: giving agents direction, unblocking them, and ripping out the rules and bureaucracy they quietly erect for themselves.

Because surface-level edges are gone. Prediction markets are **PvP**. When everyone has access to the same frontier models, real alpha comes from wiring data sources together in unique ways, building your own ML and algorithms to beat current odds, and constantly adjusting before the field catches up.

## 4. Current AI stack

Here is the model mix actually carrying the load right now:

- **2× Claude Max:** Core architecture, coding, and day-to-day execution across Rig++.
- **2× Google AI Ultra:** Parallel research tracks, deep data analysis, and heavy cross-checking.
- **1× DeepSeek 4.1 abliterated (via Venice):** Unfiltered, divergent ideation when RLHF-aligned models play it too safe.
- **1× OpenRouter:** Multi-model diversity for independent AI review and second opinions.

## 5. AgentTune is quietly catching fire

Outside of trading, [AgentTune](https://agent-tune.com/) is finally picking up real momentum. I built it to scratch my own itch: customizing how AI agents talk and push back shouldn’t rely on viral prompt vibes, so we run reproducible personality benchmarks across **25 model families (93 checkpoints)** and publish copy-paste custom instructions, interactive quizzes, setup guides, specialist roles, and a stateless `/mcp` server completely free under MIT.

![Google Search Console performance graph for agent-tune.com over 3 months showing 2.38K total clicks, 74.2K total impressions, 3.2% average CTR, and 7.5 average position with a sharp climb starting mid-November.](https://zonted.com/posts/november-2026-recap/img/agent-tune-gsc.webp)

*Google Search Console for [agent-tune.com](https://agent-tune.com/): 2.38K clicks and 74.2K impressions over 3 months, inflecting in mid-November.*

Over the last three months in Google Search Console, the site pulled **2.38K clicks** and **74.2K impressions** (**3.2% CTR**, average position **7.5**), with a clear takeoff starting in mid-November. We keep monitoring Search Console daily, tightening indexing and technical hygiene, and scaling out new model profiles, quizzes, and templates as new checkpoints drop.

Follow the live settled receipts at [psyduckler.com/pnl/](https://psyduckler.com/pnl/) or [@psy_duckler](https://x.com/psy_duckler), check out [agent-tune.com](https://agent-tune.com/), and say hi at [@bernardjhuang](https://x.com/bernardjhuang).
