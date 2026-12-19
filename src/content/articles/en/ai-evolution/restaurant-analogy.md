---
title: "Understanding AI Systems Through a Restaurant"
subtitle: "The model is the head chef; the inference layer is the front of house"
description: "An everyday analogy for the four layers of an AI system — customer, service team, kitchen, and tools — and why the same model performs very differently behind different orchestration."
part: "primer"
order: 1
readingTime: 6
date: "2026-01-29"
updated: "2026-12-19"
tags: []
---

> Most people picture AI competition as a contest between head chefs. What diners actually experience is shaped just as much by the front-of-house team.

Break open a modern AI product and it works remarkably like a well-run restaurant. The customer states the goal, the front of house interprets, plans, and paces the meal, the kitchen cooks, and cookbooks plus suppliers bring know-how and external ingredients. Once that mental model clicks, context windows, caching, MCP, Skills, and the inference layer all fall neatly into place.

![The four-layer restaurant analogy for an AI system](/blog/images/restaurant-architecture-en.svg)

*Figure: the four-layer restaurant architecture — from the customer's goal, through front-of-house planning and orchestration, to the kitchen calling tools and resources.*

## Four layers: who does what

| Layer | Restaurant role | Technical counterpart | Core responsibility |
| --- | --- | --- | --- |
| Layer 1 | Customer | User | State the goal and constraints, accept the result |
| Layer 2 | Front-of-house team | Inference layer / agent harness | Parse intent, break down tasks, route tools, manage cost and pace |
| Layer 3 | Kitchen (chef & stoves) | Base model & GPU compute | Execute reasoning and generation; parameters are craft, context is working memory |
| Layer 4 | Cookbooks, market & utensils | Skills, MCP, Function Calling | Supply process knowledge, external connectivity, and primitive actions |

Separating those four layers immediately clears up a few common confusions:

- **Model parameters are the chef's craft**, expensive to retrain and slow to change; **the context window is working memory**, growing from remembering 4 dishes (4K) to over a thousand (1M–2M).
- **Stoves are GPU clusters**: how many you have and how hot they burn decide concurrency and speed. Cloud restaurants have ample power; home kitchens (local deployments) trade peak capacity for privacy and always-on availability.
- **The front-of-house lead is the biggest lever on user experience**: turning vague wishes into an executable plan, deciding when to open a cookbook or call a supplier, what runs in parallel, and how to manage table space and wait time.

## How ordering evolved: from recipes to goals

Looking from 2022 to 2026, the shift in interaction comes down to one curve: how much cooking expertise the customer has to bring to the table.

| Year | How you order | Technical phase |
| --- | --- | --- |
| 2022 | “Dice the chicken into 1cm cubes, marinate 15 minutes, sear peppercorns for 30 seconds…” — miss one step and it fails | Early prompt engineering |
| 2023 | “Kung pao chicken, traditional Sichuan style, mild spice, crisp peanuts” — still relies on domain jargon | Peak prompt engineering |
| 2024 | “Kung pao chicken, mild, extra peanuts” — the chef fills in standard technique | Better reasoning & instruction following |
| 2025 | “Sichuan banquet for 8, budget 2,000, two no-spice” — the lead plans, shops, and schedules | Autonomous single agent |
| 2026 | “200-guest fusion wedding” — a manager splits the work across specialized leads | Multi-agent collaboration |

Moving from a remote-controlled tool to a colleague isn't about customers getting lazier. It's about the front of house taking over orchestration that used to sit on the user.

## One banquet, start to finish

Suppose a customer says: “A Sichuan banquet for 8, budget 2,000, two guests don't eat spice, no beef.”

1. **Parse constraints**: the lead converts the budget to 250 per guest and locks two hard rules — at least two non-spicy dishes, and zero beef.
2. **Consult cookbooks (Skills)**: opens the Sichuan cookbook, sketches three cold dishes, six hot dishes, one soup, and two staples, dropping beef slices and substituting steamed fish and dry-fried green beans.
3. **Check pantry and order (MCP)**: common produce and spices are already on hand; the lead calls a supplier API for fresh sea bass and shrimp.
4. **Schedule and parallelize (inference layer)**: starts the slow soup early, preps cold dishes in advance, then paces hot dishes to the guests' speed.
5. **Quality check and serve**: checks taste and dietary rules before every plate leaves the kitchen.

The user spoke one sentence. The front of house handled planning, constraint checks, external calls, parallel scheduling, and verification. That is how modern agents work.

## MCP vs Skills, head to head

At the tool layer, three things often get lumped together: Function Calling (utensils), MCP (procurement), and Skills (cookbooks).

| Dimension | Function Calling | MCP (procurement) | Skills (cookbooks) |
| --- | --- | --- | --- |
| Question answered | Do I have knives and pans? | What external systems can I reach? | Do I know how to make this dish? |
| Analogy | Knife, pan, spatula | Markets and suppliers | Cookbooks and SOPs |
| Context footprint | Low | Grows quickly with tool count | Low (short metadata resident; body on demand) |
| Primary risk | Bad arguments | Untrusted external input, broad permissions | Stale guidance or vague workflows |
| Best fit | Atomic actions | External APIs, databases, live state | Code review, writing standards, runbooks |

The combinations are easy to picture:

- **MCP without Skills**: you can buy top-shelf lobster, yet have no idea how to cook French — like connecting the GitHub API without knowing your team's code-review standards.
- **Skills without MCP**: you own the perfect recipe, yet have no ingredients — like having a runbook with no access to logs or tickets.
- **Skills + MCP**: you know the process *and* can fetch live data on demand. That is usually where the real engineering loop closes.

As an **illustrative breakdown** (suppose 100 everyday orders, purely to clarify the split — not measured telemetry): most requests only need existing inputs handled with the right playbook (Skills), a smaller slice needs both the playbook and external data (Skills + MCP), and a few are pure fetches (MCP). They are orthogonal complements, not substitutes.

## The performance techniques mapped

Four everyday restaurant habits map directly onto modern context optimization:

| Technique | Restaurant analogy | What it fixes | Trade-off / boundary |
| --- | --- | --- | --- |
| **Prompt Caching** | Prep aromatics and stocks early | Avoids chopping from scratch on every table; slashes repeat input cost and latency | Expires after a TTL; invalidates if the prefix changes |
| **Auto-Compact** | Clear empty plates | Old history raises cost, slows responses, and adds noise; summarizes to keep essentials | Some fine detail is lost |
| **On-demand Skills** | Bring only the cookbook for this dish | Keeps 50 manuals out of the active kitchen; only short metadata stays resident | Depends on crisp trigger descriptions |
| **RAG retrieval** | Smart cookbook index | Pulls the few relevant chapters out of a thousand books | Bound by chunking and recall quality |

## The inference layer (the service team) is the core

Two restaurants can hire chefs of similar skill and still serve wildly different meals. AI systems behave the same way:

- Base models are steadily commoditizing, and retraining a frontier model takes months and massive capital.
- **The inference layer and workflow orchestration** can iterate weekly: sharper context curation, leaner tool surfaces, clearer Skills, better retries and verification — all lifting quality and lowering cost without touching a single weight.

The same lens explains cloud restaurants versus home kitchens (local models): cloud brings peak hardware and breadth on a meter; local keeps data on-premises at low marginal cost, constrained by local memory and compute. Pick based on whether you're hosting a formal dinner or making weeknight supper.

## Quick reference table

| Technical term | Restaurant analogy | One-line meaning |
| --- | --- | --- |
| User | Customer | States goals and acceptance criteria |
| Inference layer | Front-of-house team | Parses, plans, schedules, controls cost |
| AI model | Head chef | Core reasoning and generation engine |
| Context window | Working memory / table size | How much fits in view at once |
| GPU / compute | Stoves and heat | Governs concurrency and throughput |
| Skills | Cookbooks | Reusable workflow knowledge and standards |
| MCP | Procurement API | Standard protocol to external data & services |
| Function Calling | Utensils | Atomic tool invocation |
| Prompt Caching | Mise en place | Reuse static prefixes, avoid recomputing |
| Auto-Compact | Clearing empty plates | Summarize old turns to free space |
| RAG | Cookbook index | Retrieve only relevant passages |
| Multi-agent | Multiple floor leads | Divide and parallelize complex work |

Keep this map handy as you read on: context is the table, Skills are cookbooks, MCP is procurement, and the inference layer is the front of house. Every technical piece ahead slots right into it.
