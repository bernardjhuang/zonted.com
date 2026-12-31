---
title: "You Need an AI Token Sink"
author: "Bernard Huang"
date: "2026-12-31"
modified: "2026-12-31"
canonical: "https://zonted.com/posts/ai-token-sink/"
category: "AI Agents & Systems"
description: "If your AI subscription gave you 10x the tokens tomorrow, what would you do with them? I put my trading ledger next to my AI usage and got $1.44 per estimated token dollar."
---

# You Need an AI Token Sink

By Bernard Huang · 2026-12-31 · 5 min read

If Anthropic 10x’d your weekly usage limit tomorrow, what would you do with the extra tokens?

Six months ago, I probably would’ve built a Ruby SDK for an API nobody was using.

I’d already built two SDKs, an MCP server, a Chrome extension and a bunch of free SEO tools for [VeracityAPI](https://zonted.com/posts/veracity-postmortem/). The API itself took me an afternoon. I spent the next few weeks making it really, really easy to integrate.

Four months later I had seven accounts. One was me. Two were smoke tests. Zero paying customers.

After a decade in SaaS and a year of deep [AI psychosis](https://zonted.com/posts/ai-psychosis/), I’ve finally figured out what I want going into 2027.

I want a token sink.

## What’s a token sink?

An AI token sink is a way to put agents to work on the same problem over and over. You can measure what the work earned you in dollars, and the results tell the agents what to try next.

The number I’d track at any AI-native company is dollars earned per dollar spent on tokens.

My first clue that I’ve found one is how I feel when my weekly AI subscription resets. If I have most of my tokens left, I probably haven’t found it yet. If I know exactly what I’d have the agents work on with another 10x the tokens, I’m getting warmer.

Of course, I could’ve maxed out every AI subscription I had building VeracityAPI. I was having a blast. The thing I kept putting off was talking to potential customers.

So this morning I pulled up my usage dashboard, put it next to my trading P&L and did the math.

## My $1.44 answer

About four months ago I went down the rabbit hole of [vibe trading](https://zonted.com/posts/ai-trading-rig/) prediction markets, crypto and NFTs. I have AI agents come up with trading strategies, test them, put small amounts of real money behind the promising ones and manage them once they’re live. It’s only recently that I feel like I’ve broken through.

![Two 30-day dashboards showing $48,689.93 in settled trading profit after fees and an estimated $33,711.34 in API usage across 3,478 sessions.](https://zonted.com/posts/ai-token-sink/img/pnl-and-token-cost.png)

*December 2–31, 2026, with the 31st still in progress. [Zoom in](https://zonted.com/posts/ai-token-sink/img/pnl-and-token-cost.png) or see the [live P&L](https://psyduckler.com/pnl/).*

**$48,689.93 in settled P&L after trading fees ÷ $33,711.34 in estimated token costs = $1.44 per token dollar.**

That $33.7k is the dashboard’s estimate at API prices across all my environments and providers. I’m using that whole estimate here, including any work the agents did outside of trading. And I had real capital at risk. On December 19 alone I lost $6,582.

My favorite part of this screenshot is the far right. My biggest spike in estimated AI costs came right at the end of the month. Yesterday I lost $305. This morning I was down another $141.

Did the agents waste a bunch of money? Did they figure something out that’ll make me money in January? How much of December’s P&L came from work they did in November?

I have no idea. $1.44 is a rough way for me to keep score. I’d love to know what I got out of the *last* $1,000 in tokens.

## Will it rain tomorrow?

One of the weirder things about spending the last few months trading weather is how much work there is to do once you’ve figured out whether it’s going to rain.

![Kalshi ranks psyduckler first with $35,755 in profit, just ahead of Negative.EV.1 at $35,445.](https://zonted.com/posts/ai-token-sink/img/kalshi-weather-leaderboard.png)

*That’s us at #1 on Kalshi’s seven-day Climate & Weather profit leaderboard. [Full screenshot](https://zonted.com/posts/ai-token-sink/img/kalshi-weather-leaderboard.png).*

Say my model thinks there’s a 70% chance of rain and I see a contract trading at 60¢. Great. Could I actually buy it at 60¢? How many? Was the weather forecast I used in my backtest even available at the time I could’ve gotten that price?

I’ve [had an agent use economic data a day before it came out](https://zonted.com/posts/vibe-trading/). You can make a killing trading yesterday with today’s news.

Now give me a smarter agent. Maybe it catches the timestamp issue on its own. Maybe it figures out why the forecast consistently misses at one particular airport. We can try it with a few bucks, see what actually fills, see what the airport actually records and give the results right back to the agent.

And tomorrow there’s a whole new set of prices on a whole new day of weather.

That’s what I was missing with a lot of the software I built this year. Once the Chrome extension worked, I was done. I didn’t wake up the next morning needing another Chrome extension.

## The K-curve

I keep thinking about this drawing from Wait But Why.

![A stick figure stands at the bend in a human progress curve that stays nearly flat for a million years and then shoots straight up.](https://zonted.com/posts/ai-token-sink/img/human-progress.webp)

*Human progress, via [Wait But Why](https://waitbutwhy.com/).*

My question is, *what does that little guy do for a living?*

Coming from SaaS, I thought software engineers had the most ridiculous leverage. A handful of people could write a piece of software once and sell it to thousands of companies. If I wanted to take a crack at ten different businesses at the same time, though, I still had to go out and hire a bunch of people.

Now I can spin up ten agents while I’m sitting here writing this post. And suppose I figure out how to reliably get $1.44 back for *each additional dollar* I spend on those agents. How much intelligence do I want to buy?

As much as I can get my hands on.

Now imagine everybody who’s figured out their own version of that bidding for the same frontier models. I think we’re going to see Uber surge pricing for knowledge work. I’d love to be the guy selling shovels here. Nvidia and Anthropic come to mind.

The part that scares me is that the very same model that lets me buy ten agents’ worth of work can drive down what somebody else gets paid to do that work. That’s the K I see forming. If you own the business, you can take the money you made and buy even more intelligence. If you sell your labor, you’re competing with it.

What happens when robotics brings that to physical labor? What happens when AI can design, build and maintain the next generation of robots end to end? I hope we figure out how to redistribute some of that wealth. “Go find a token sink” is a pretty lousy social safety net.

## Before your next reset

Personally, I want to triple down on problems that get easier to solve every time frontier intelligence takes a leap. I don’t have a cancer research lab or a particle accelerator. I do have a laptop and a weirdly intimate knowledge of airport weather stations.

If I were back in SaaS, I’d start by pulling up the list of customers whose credit cards failed last month. How much money did we recover with our existing retry emails? Could an agent figure out why individual payments failed, get more of those customers back and cover its own cost? Next month I’d randomly split new failed payments into two equal groups and keep sending the usual emails to one group.

Say the old emails recover $10,000 and the agent recovers $10,500 with $100 in tokens. I’d give the agent credit for the extra $500. That’s $5 back per token dollar. I’d happily run that again next month.

So here’s what I’d ask before your subscription resets. If you had 10x the tokens tomorrow, what would you put your agents to work on? And a month from now, where would you look to see if it paid off?

If you’ve figured yours out, [tell me what your token sink is](https://x.com/bernardjhuang/status/2138676794257555808). I’m especially curious about the ones outside of trading.
