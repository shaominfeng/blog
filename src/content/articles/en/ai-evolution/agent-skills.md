---
title: "Agent Skills: The Other Layer Alongside MCP"
subtitle: "Turning domain knowledge into an installable asset"
description: "Skills focus less on model capability and more on architecture: team best practices captured as reusable, versionable knowledge packs, with lower token spend and cleaner boundaries."
part: "deep-dive"
order: 10
readingTime: 4
date: "2026-01-29"
updated: "2026-12-19"
tags: ["Deep dive"]
---

> MCP answers what an agent can connect to. Agent Skills answer how the work should actually be done once it is connected.

On October 16, 2025, Anthropic introduced [Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills). Its central point was architectural rather than about raw intelligence: as agents grow more capable, teams lack a composable, portable, versionable way to package domain knowledge and repeatable workflows.

Using the [restaurant analogy from Chapter 2](/blog/en/ai-evolution/restaurant-analogy/#mcp-vs-skills-head-to-head): MCP is procurement, bringing in ingredients from outside; Skills are the cookbooks that standardize how dishes get made.

## Three gaps Skills fill

### 1. Having tools without knowing the team's playbook

With tool protocols alone, an agent can wire up GitHub, a database, and Slack — yet when asked to “review this PR,” it still doesn't know what to check first, how strict test coverage should be, which style nits matter, or when to approve.

Skills turn that unwritten tribal knowledge into a structured, reviewable package with a trigger description, steps, and acceptance rules:

```markdown
# code-review/SKILL.md

## Metadata
name: code-review
description: Run pull request reviews against team engineering standards

## Instructions
1. Read the PR description to confirm scope and intent
2. Check test coverage and critical edge cases
3. Review logic, error handling, and security risks
4. Separate blocking issues from optional suggestions
```

### 2. Always-on tool-schema overhead

Loading dozens of external tool JSON schemas into the system prompt means paying for them on every single turn. In my own `/context` snapshot from [AI Coding Cost Optimization](/blog/en/essays/ai-coding-cost/), system tools plus MCP tool definitions alone consumed **72K tokens** (35.3K of that from MCP tools) — a fixed tax multiplied by every step of an agent loop.

Skills take the opposite approach: only **short metadata** (name plus trigger description, typically 100–200 tokens each) stays resident. The full body and reference files load only when a task matches. As the catalog grows, progressive disclosure saves far more than tweaking wording inside a giant prompt.

### 3. Knowledge that can be versioned and shared

Prompts used to live scattered across chat logs, personal notes, and random READMEs — hard to reuse, review, or roll back. Skills package process knowledge like lightweight software assets: directory conventions, Git history, code review, and team-wide reuse without retraining the agent on every repo.

## Becoming an open standard

On December 18, 2025, Anthropic released the Agent Skills specification as an [open standard](https://siliconangle.com/2025/12/18/anthropic-makes-agent-skills-open-standard/) under the MIT license, detaching it from any single vendor or client. Major coding agents and platforms quickly converged on the format.

The reason for quick adoption is practical:

- **Token economics**: every platform needed progressive loading to curb context bloat.
- **Developer fatigue**: nobody wants to rewrite the same team SOP for every tool.
- **Low barrier**: it is Markdown, optional scripts, and a folder layout — far lighter than running a persistent service.

## Skills vs MCP: the core comparison

| Dimension | MCP | Agent Skills |
| --- | --- | --- |
| Nature | Connection protocol | Knowledge & workflow pack |
| Question answered | What can AI reach? | Does AI know how to do it? |
| Context cost | Grows quickly with always-on tool schemas | Low: short metadata resident, body on demand |
| Security boundary | Depends on server trust; larger injection surface | Mainly reviewed team text and scoped scripts |
| Strength | Live data, external APIs, system integration | SOPs, review rules, debugging & writing playbooks |
| Relationship | Complements Skills | Complements MCP |

## A pragmatic hybrid architecture

In production engineering workflows, teams rarely pick one over the other:

- **MCP (small and scoped)**: connect only the external systems that genuinely need live structured access (tickets, logs, repo APIs), enabled per project rather than globally.
- **Skills (loaded on demand)**: capture recurring playbooks — code review, release checks, incident triage, weekly summaries — as versioned assets.
- **Prefer native CLI first**: if `gh`, `curl`, or a small script already gets the job done cleanly, use it; save MCP for integrations that benefit from a unified protocol and permission boundary.

Connectivity unlocks possibility; domain knowledge drives correctness. Keeping those layers separate makes agents cheaper, safer, and far easier to maintain.
