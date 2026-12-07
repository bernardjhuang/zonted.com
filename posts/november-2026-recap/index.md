---
title: "The November Recap: +$12.5k Net, Melting a MacBook, and the Divergent Research Wall"
author: "Bernard Huang"
date: "2026-12-07"
modified: "2026-12-07"
canonical: "https://zonted.com/posts/november-2026-recap/"
category: "AI Agents & Systems"
description: "November 2026 recap: Rig++ hits +$12.5k net (4.91 Sharpe), why AI research eats every byte of RAM and disk, the divergent-thinking wall in vibe trading, my current AI stack, and AgentTune picking up search traction."
---

# The November Recap: +$12.5k Net, Melting a MacBook, and the Divergent Research Wall

By Bernard Huang · 2026-12-07 · 5 min read

Quick November check-in. When I wrote about [Rig++](https://zonted.com/posts/ai-trading-rig/) at the start of the month, 90-day settled P&L sat around **+$3k** at a **1.65 Sharpe**. Over the last few weeks, the curve finally bent upward: **+$12.5k net after fees**, a **4.91 Sharpe**, **+$139 a day**, and **60 green days out of 90**.

Making the rig work this month brought a fresh set of fun problems — melted hardware, agents running in circles, and a side project quietly catching fire.

## TL;DR

November in short: the equity curve jumped, the laptop gave up, and the bottleneck isn’t code anymore.

- **Rig++ breakout:** `+$12.5k` net over 90 days (`4.91` Sharpe) on [psyduckler.com/pnl/](https://psyduckler.com/pnl/), plus `#2` weekly profit on Kalshi weather.
- **Hardware crunch:** Multi-lane research overwhelmed my Air; Apple’s ~2-month wait sent me to eBay for a used 128GB / 8TB M5 Max MacBook Pro.
- **The real wall:** Breaking research convergence and unblocking self-erected agent rules in PvP markets.
- **AgentTune traction:** `2.38K` clicks and `74.2K` impressions over 3 months in Search Console, jumping mid-November.

## 1. What clicked in November

![Combined 90-day cumulative P&L chart from psyduckler.com/pnl/ showing +$12.5k total net after fees, +$1.7k best day, -$1.4k worst day, 4.91 Sharpe ratio, +$139 average day, and 60 green days out of 90 from September 9 to December 7, 2026.](https://zonted.com/posts/november-2026-recap/img/pnl-90d.webp)

*Combined 90-day settled P&L at [psyduckler.com/pnl/](https://psyduckler.com/pnl/): +$12.5k net, 4.91 Sharpe, 60 green days out of 90.*

I’ll keep strategy specifics off the internet — prediction markets are PvP and good edges don’t stay open long — but three shifts came together in November. We pushed past surface-level analysis into custom models and unique data sources, turned capital over faster across multiple venues, and [stripped enough friction out of the rig](https://zonted.com/posts/persistent-ai-agents/) that agents could ship and iterate without waiting on me.

It was fun watching `psyduckler` hit **#2 in weekly profit ($1,579)** and **#3 in predictions (288)** on Kalshi’s weather leaderboard:

![Kalshi weekly Weather leaderboard showing psyduckler ranked #2 in Profit at $1,579 and #3 in Predictions at 288.](https://zonted.com/posts/november-2026-recap/img/kalshi-leaderboard.webp)

*Weekly Kalshi Weather leaderboard: #2 in profit and #3 in predictions.*

## 2. Melting a MacBook (and why AI expands like a blob)

Scaling multi-lane prediction-market research came with an unexpected bill: my MacBook Air couldn’t survive it. Between local data lakes and parallel research sessions, RAM and disk completely exploded.

The memory and storage shortage is very real. Spec’ing a maxed-out Mac Studio (M5 Ultra, 512GB RAM, 16TB SSD) on Apple’s site showed a roughly **two-month** wait (`Jan 28 – Feb 4`).

![Apple Store configuration showing a Mac Studio with M5 Ultra chip, 512GB unified memory, and 16TB storage with delivery estimated Jan 28 to Feb 4.](https://zonted.com/posts/november-2026-recap/img/apple-mac-studio-wait.webp)

*Apple’s ~2-month wait on a maxed-out M5 Ultra Mac Studio.*

Rather than wait two months, I grabbed a used **16" MacBook Pro M5 Max (128GB RAM, 8TB SSD, 18-core CPU)** off eBay for **$8,352.65**. Four days later, it landed on my desk:

![eBay order confirmation for a used Apple MacBook Pro 16-inch M5 Max with 128GB RAM, 8TB SSD, 18CPU/40GPU in Silver for US $8,352.65, ordered Nov 23 and delivered Nov 27.](https://zonted.com/posts/november-2026-recap/img/ebay-mbp-m5-max.webp)

*Used 16" M5 Max (128GB RAM, 8TB SSD) off eBay — four days instead of two months.*

Here’s the funny rule I learned: **AI expands like a blob to eat every gigabyte of RAM and storage you give it.** Give a research swarm 128GB and 8TB and it immediately finds heavier runs to fill the space. Now we’re capping mostly on CPU.

![Bernard's wooden desk with the 16-inch MacBook Pro M5 Max, an iPad with keyboard, a Mac mini in the back, and an upper monitor, with screens blurred.](https://zonted.com/posts/november-2026-recap/img/desk-setup.webp)

*The 16" M5 Max running Rig++ at the center of the desk (screens blurred).*

## 3. The real bottleneck: convergence and PvP alpha

Faster silicon is the easy part. The toughest bottleneck in vibe trading right now is **research convergence and rabbit holes**. Left alone, smart agents gravitate toward the same obvious angles or tunnel down dead ends. Getting AI agents to think in genuinely novel, divergent ways is the hardest problem we face — I’d love to know how top AI researchers handle it.

We’ve thrown every setup we could think of at it: **Red Queen** loops, an **ideas register** to map dead ends, structured **hunting**, and more. Increasingly, the human-in-the-loop job is coaching and mentoring: pointing agents in new directions, unblocking them, and ripping out the rules they quietly erect for themselves.

Because surface-level edges are gone. Prediction markets are **PvP**. Everyone has the same models, so real alpha comes from using data sources in unique ways, building your own ML and algorithms to beat current odds, and constantly adjusting.

## 4. The AI stack carrying the load

Fighting convergence also shaped the models I’m running right now. Instead of leaning on one lab, I’m running a mix built for parallel throughput and pushback:

- 2× **Claude Max:** Core architecture, coding, and day-to-day execution across Rig++.
- 2× **Google AI Ultra:** Parallel research tracks, deep data analysis, and heavy cross-checking.
- 1× **DeepSeek 4.1 abliterated (via Venice):** Unfiltered, divergent ideation when RLHF-aligned models play it too safe.
- 1× **OpenRouter:** Multi-model diversity for independent AI review and second opinions.

## 5. AgentTune is quietly picking up steam

Watching how frontier models behave — and why they converge — is why [AgentTune](https://agent-tune.com/) exists. I built it to scratch my own itch: tuning how AI assistants talk and push back shouldn’t rely on prompt vibes. We run reproducible personality benchmarks across **25 model families (93 checkpoints)** and give away copy-paste rules, interactive quizzes, setup guides, specialist roles, and a stateless `/mcp` server free under MIT.

Quietly, it’s catching fire. Over the last three months in Google Search Console, it pulled **2.38K clicks** and **74.2K impressions** (**3.2% CTR**, average position **7.5**), jumping sharply in mid-November:

![Google Search Console performance graph for agent-tune.com over 3 months showing 2.38K total clicks, 74.2K total impressions, 3.2% average CTR, and 7.5 average position with a sharp climb starting mid-November.](https://zonted.com/posts/november-2026-recap/img/agent-tune-gsc.webp)

*Google Search Console for [agent-tune.com](https://agent-tune.com/): 2.38K clicks and 74.2K impressions over 3 months, jumping in mid-November.*

We keep monitoring Search Console, tightening technical hygiene, and scaling out new model profiles, quizzes, and templates as fresh checkpoints drop.

Live settled receipts run daily at [psyduckler.com/pnl/](https://psyduckler.com/pnl/), the trade team posts at [@psy_duckler](https://x.com/psy_duckler), [agent-tune.com](https://agent-tune.com/) is free to explore, and I’m [@bernardjhuang](https://x.com/bernardjhuang).
