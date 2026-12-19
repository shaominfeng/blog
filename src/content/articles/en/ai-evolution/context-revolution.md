---
title: "The Context Revolution: From 4K to 2M"
subtitle: "After a 500× jump, cost became the next test"
description: "Five hundred times larger in three years. Long context cured forgetting, pushed cost, latency, and noise to a new scale, and forced caching, compaction, and retrieval to the center."
part: "deep-dive"
order: 7
readingTime: 4
date: "2026-01-29"
updated: "2026-12-19"
tags: ["Deep dive"]
---

> In three years, flagship context windows expanded from 4K to 2M — a 500× jump. Forgetting eased, and the bill, latency, and signal-to-noise ratio immediately moved to the front.

Following the [restaurant analogy from Chapter 2](/blog/en/ai-evolution/restaurant-analogy/#the-performance-techniques-mapped): the context window is the size of the table. A tiny table cannot hold the whole meal; a banquet hall raises the rent (cost), lengthens the walk from the kitchen (latency), and makes it harder to find the dish you actually want (noise).

## Three years of expansion: 4K to 2M

| Date | Representative model | Context window | Multiple vs 4K | Milestone |
| --- | --- | --- | --- | --- |
| 2022.11 | GPT-3.5 | 4K | 1× | Start of the ChatGPT era; only a few pages fit |
| 2023.03 | GPT-4 | 8K → 32K | 2–8× | Multimodal leap; long text still pricey |
| 2023.07 | Claude 2 | 100K | 25× | Long context becomes practical for full reports |
| 2024.03 | Claude 3 | 200K | 50× | 200K settles in as flagship baseline |
| 2024.06 | Gemini 1.5 | 1M | 250× | First million-token window |
| 2025.09 | Claude Sonnet 4.5 | 1M | 250× | Million-token windows reach everyday engineering tools |
| 2025.11 | Gemini 3 | 2M | 500× | Multi-repo and large-corpus analysis |

## What long context actually solved

1. **Multi-turn conversations stopped losing the plot**: instead of forgetting constraints after ten turns, models can hold full task background reliably.
2. **Whole documents and codebases fit at once**: teams moved from pasting single snippets to reasoning across interconnected modules and full specs.
3. **Long-running task state persists**: during multi-step debugging or refactoring, users no longer need to repeat context on every turn.

## The new bottlenecks: cost, latency, and noise

Bigger windows didn't eliminate limits; they swapped “does it fit?” for “can we afford it, and will it find the needle?”

- **Linear cost pressure**: even as unit prices drop, filling a giant window uncached stays expensive. At $3/M input, a single uncached 1M-token request costs $3; the same task scoped to 10K tokens costs $0.03 — a 100× gap.
- **Slower time to first token**: jumping from 10K to 1M–2M pushes initial latency from 1–2 seconds into the teens or twenties, hurting interactive workflows.
- **Noise dilutes attention**: when 800K of stale history and raw tool output sit in the window, the 5K of active task constraints can get buried and missed.

## Three core optimization paths

In practice, strong engineering teams never dump everything into the window. They combine three techniques:

### 1. Prompt Caching

Cache static prefixes — system prompts and tool definitions. Subsequent cache hits typically cost 0.1× of fresh input and cut prefill latency sharply. The catch is TTL (commonly 5 minutes) and cache invalidation whenever you switch models or edit global instructions mid-session.

### 2. Auto-Compact

When a long session approaches its threshold, keep system instructions, current task constraints, and recent turns intact while summarizing older dialogue and bulky tool output. It trades a bit of fine detail for lower per-turn cost and sharper focus.

### 3. RAG and on-demand Skills

Retrieve instead of stuffing: pull the 5–10 relevant files rather than an entire repo. For instructions and tooling, keep only short metadata resident and load the full body on demand. Compared with leaving dozens of tool schemas always on (which easily adds tens of thousands of tokens per turn in real sessions), progressive loading strips out most dead weight.

## Next: from window size to context precision

The arms race over raw window length is cooling. The question engineers actually care about now is: **inside a fixed budget, what deserves to be in this turn's context?**

Moving from “how big” to “how clean” is what turns context management from a parameter race back into real software engineering.
