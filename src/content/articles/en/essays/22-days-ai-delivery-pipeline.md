---
title: "Demo in 7 Days, Live in 22"
subtitle: "How I Turned AI into a Delivery Pipeline That Runs Itself"
description: "A real project retrospective: kickoff on November 24, first working demo on day 7, live in production on day 22. How connecting specs, the database, test environment, deployment machine and browser let AI run the whole loop."
tags: ["AI Engineering", "Agentic Coding", "DevOps"]
topic: "agent"
date: "2026-12-23"
---

> **This is not a story about typing one sentence and getting a product back.**
>
> It is a retrospective on a real project. The team kicked off on November 24, had its first working demo on November 30 (day 7), and went live on December 15 (day 22). The focus here is **how I personally worked**. Looking back, I am more and more convinced that speed did not come from how fast AI types. It came from whether I had connected it to the **specs, database, test environment, deployment machine and browser**, so that it could run the whole development loop by itself.

## Background: this was not a toy demo

The project team was formed on Tuesday, November 24. Our job was to build, from scratch, a **B2B email security self-check tool** for business customers (called **MailCheck** in this article).

It was not a static landing page, and not a prototype that only survives a demo on mock data. It was a complete, real business flow:

- Company admins register with a work email, receive a message, and sign in without a password
- They choose and authorize their mail service (Microsoft 365 and Gmail)
- A scan runs asynchronously, progress is polled live, and an interactive security report is generated
- Around it: an admin console, a sales follow-up console, a consultation form, and two languages (English and Japanese)
- Plus compliance and analytics tracking, automated tests, and production deployment with rollback

### Who did what, and what the numbers cover

No product ships on time because of one person. It ships because a lot of parallel work fits together:

- **What my colleagues and management took on**:
  - **Operations and infrastructure**: requesting and preparing machines, setting up the base deployment environment;
  - **Scan engine and backend changes**: integrating the mail scanner, producing scan logs, reworking backend APIs for the new business, and delivering the final report data template;
  - **Quality, security and engineering process**: dedicated testing, security testing, code process standards and integration tests, which kept the whole team stable while we moved fast;
  - **Product and cross-team alignment**: the many rounds of discussion and decisions between management and PMs on how the report should look and what it should say, plus coordination with other teams.
- **What I was responsible for (the subject of this article and its statistics)**: the full web application, frontend and backend, for customers and internal operations (registration, passwordless sign-in, mailbox authorization and callback, progress tracking, report pages, admin console, sales console, consultation form, localization and tracking); email notifications (first sent through AWS SES, then moved midway to the company's shared email push platform: I handled the early integration planning, and later the production authentication, email templates and tracking fields, while a colleague did the main switch of the sending channel); local integration and test environment access; one-command deployment to the test machine; and AI self-testing and smoke checks in daily development.

Because others carried the hard upstream and downstream work, the quality and security safety net, and the cross-team communication, I could focus on closing the loop on my own part. **This article does not try to summarize the whole team's effort. It looks at my own way of working: how I organized AI, with a repeatable method, to deliver the part I owned.**

The timeline and commit history below reflect the work of the four contributors in the repository. **AI sessions, tool calls, browser actions, independent code reviews and deployment Skill calls all come from the Claude Code history on my own machine.** The sessions kept on my machine start on November 25, so AI usage on kickoff day is not counted.

In a traditional process, just getting product, design, frontend, backend, QA and operations aligned, and waiting for a test environment and network rules, takes a while. Having a schedule and an architecture diagram by the end of week one would count as going well.

This is the timeline we ended up with:

- **Tuesday, November 24**: team formed, first OpenSpec written
- **Monday, November 30**: **first end-to-end demo** (day 7)
- **Tuesday, December 15**: **live in production** (day 22, exactly three weeks later)

![22-day delivery timeline and daily Git commits](/blog/images/22-days-ai-delivery-pipeline/en/01-timeline-22-days.png)

## Three snapshots of real data

Here is a snapshot at each of the three milestones. Every row is cumulative from kickoff, and 6 clearly unrelated sessions in the same working directory are excluded:

| Stage | Period | Git commits (repo) | PRs merged (repo) | AI sessions (mine) | Tool calls (mine) | Browser tool calls | Independent reviews | Deployment Skill calls |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Kickoff → first demo** | 11/24 – 11/30 (7 days) | 76 | 1 | 53 | 3,289 | 419 | 54 | 16 |
| **Demo → live** | 11/24 – 12/15 (22 days, cumulative) | 347 | 14 | 161 | 9,776 | 1,053 | 170 | 31 |
| **Polishing after launch** | 11/24 – 12/22 (full period) | 393 | 23 | 197 | 10,984 | 1,119 | 189 | 36 |

Git commits are for the whole repository. My own share was 59 commits by the demo and 216 by launch.

Three columns deserve a closer look:

1. **1,119 browser tool calls**: this counts single steps such as clicking, taking a screenshot or reading the console, spread over 64 sessions. In other words, in roughly one session out of three, AI opened the page and looked at the result itself, instead of me refreshing, taking screenshots and explaining the problem.
2. **189 independent code reviews**: spread over about 110 sessions. After a substantial change, I start a reviewer sub-agent with an isolated context, rather than asking "did you get this right?" in the same conversation.
3. **31 deployment Skill calls before launch**: most of them deployed to the test machine, and a few only checked status or logs. From day 2 on, deployment was a daily routine, not a ceremony on the night before launch.

It all started with a first day that I **deliberately slowed down**.

## Before any code: turning a vague request into work we could do

The request we first received was very vague. It came down to one sentence: build an email scanning tool, give the customer a report, and lead them to buy the product. We had a whiteboard flow and a page prototype, but no answer to how this would fit with our existing systems.

Fortunately, the company already had a mature email security product, so the scanning capability existed. The real question was: **how do we plug into it, and how much do we reuse?**

### Decision one: change the old system, or build a new service

The most obvious approach was to change the existing product. But it is made of many microservices. Registration, customer creation, authorization and email sending live in different services, and each would need a small change. Worse, the existing onboarding flow depends on login sessions, roles and license checks, while our customers only came for a free check and had none of that data. Following the old flow would have meant a special case at every step.

So I proposed a different approach: **leave those scattered services alone, build one separate new service, and keep the changes in one place.**

| Part | Approach |
| --- | --- |
| Registration, sign-in, pages, progress | Built in the new service |
| Customer initialization | The new service writes directly to the existing database, in the same format as the old system, so that the later scan recognizes the customer |
| Onboarding after mailbox authorization, scanning | Reuse existing APIs, build nothing twice |
| Login sessions, roles, licenses | Not needed in this flow, explicitly out of scope |

Writing directly to the database has a cost: the new service now depends on the old system's table structure, and one wrong field can break the scan later. So I wrote only to the tables we truly needed, cutting them from 6 to 4 during design. Fields followed the actual table definitions rather than guesses from models in the code, and no existing table was altered.

AI helped a lot here. To judge how much we could reuse, I first had to find out which tables the old system writes when it creates a customer, which step checks the license, and which APIs can be called on their own. The answers were scattered across several repositories. I had AI read the code and list the evidence, then made the call myself. That was much faster than going through the repositories one by one.

### Decision two: order the work by dependency

With the direction set, I cut the goal into stages, each of which could run and be accepted on its own:

1. **Build the platform first**: project skeleton, registration, passwordless sign-in, customer initialization and a status page. It calls no API of the old system, so it depends on nobody;
2. **Then mailbox authorization**: once the customer authorizes, call existing APIs to complete onboarding and data sync;
3. **Then scanning**: start the scan, track progress, save the result;
4. **Finally the report**: the report data format had to come from other colleagues, so I built the pages on sample data first and swapped in real data when it was ready.

The benefit of this order is that **I never had to stop and wait for someone else**. Each of the first three stages got its own OpenSpec, and they landed one after another in the first two days. By the time the report data was ready, the flow in front of it already worked.

Looking back, these two decisions are why AI could move so fast later. With the changes in one new repository, AI did not have to jump back and forth between services. With clear boundaries for each stage, it knew when it was done. **When a request is vague, AI can help you find out where things stand. Where to go, and what to do first, is still a human decision.**

## The most important slow step: getting the first OpenSpec right

The direction and order were settled, but even the first stage, "build the platform", had plenty to think about: email registration, preventing account enumeration, rate limiting, passwordless links, login state, reuse of existing tables, authorization callbacks, the state machine, directory structure for both sides, the private component library, the email channel... There was so much setup work that it was hard to know where to begin. So I wrote the first OpenSpec for this stage.

The easiest mistake at that moment is to type into the terminal: "Build me a React + NestJS project with registration and login." Had I done that, the next three days would probably have gone into rework: renaming tables, adding authentication, fixing routes, and tearing up the directory structure.

I did the opposite. I spent a good amount of time with AI **designing and settling the first OpenSpec**. Before any business code, the repository received 6 spec files, about **400 lines** in the first version. They were revised during implementation and came to 465 lines when archived (the line counts below are for the archived version):

- `proposal.md` (35 lines): pins down **why we are doing this, what this phase covers, and what it explicitly does not**. For phase one we held back and only connected "email registration → passwordless sign-in by email → status page skeleton". The authorization button, not yet finalized, was only a placeholder, with no half-built implementation behind it.
- `design.md` (188 lines): aligns the frontend and backend boundaries, how existing tables are reused, how tokens and secrets are isolated, and the key technical trade-offs.
- **3 domain specs (200 lines)**: "customer registration", "passwordless sign-in" and "assessment status", each defining normal paths and edge cases one by one.
- `tasks.md` (42 lines): splits the setup into **5 phases and more than 20 atomic tasks that can be checked off**. It even states which steps need human confirmation first, and which steps must trigger an independent review when done.

**Once the first OpenSpec was settled, the code came quickly.** According to the commit history, the first version of the spec was committed at 18:06 that day, and the first implementation of both frontend and backend at 19:21. Scaffolding, data entities, table scripts, auth guards, rate limiting, core modules, pages and unit tests were cleared one by one following `tasks.md`, with no start-over rework. The restraint of "only a placeholder status page, nothing built ahead of time" also gave us a clean starting point when real authorization came in.

Interestingly, in the archived `tasks.md`, **every pure coding task is checked `[x]`, and the 5 remaining `[ ]` all point to the same bottleneck**:

- Verify that the local machine can reach the cloud test database
- Configure and verify the real database connection
- Run the table creation script on the target database
- Pass the backend end-to-end tests against the real test database
- Complete the manual loop of sending a real email and clicking the sign-in link

That list made one thing clear to me:

> **In this project, writing code was not the bottleneck. What set the pace was how early the environment, database, test machine and verification path were connected.**

## Connecting four arteries so AI can close the loop itself

November 25 (day 2) was the busiest day of the first week: **36 commits** across the repository, 27 of them mine. The most important thing I did right that day was to put the environment first and connect AI to four arteries (one input, Figma, only joined in week three).

![The four arteries that let AI run by itself](/blog/images/22-days-ai-delivery-pipeline/en/02-ai-closed-loop.png)

### 1. Database and internal services: let AI connect, query and prove its own work

The cloud test database and the internal services we depend on sit on the internal network, out of direct reach of a development machine. The traditional options are to file a ticket and wait for a firewall rule, or to mock the whole backend and write code that has never touched anything real.

I handed the problem straight to AI: "My machine can't reach the database. How do we get in through a proxy tunnel?"

It soon came back with a solution and added a tunnel script to the repository (`start` / `status` / `stop`). We did hit a classic trap with cloud database redirection: with ordinary `-L` local port forwarding, the gateway redirects the client to a different set of worker node ports after login, which bypasses the tunnel and gets blocked by the firewall. After switching to a **SOCKS5 proxy + remote DNS + a custom connector**, the database and internal services all went through one tunnel.

Add a local email **dry-run mode** (no real email is sent; the sign-in link is printed for verification), and local development became smooth:

- After a backend change, integration tests could run directly against the real test database;
- Later, when a test customer's scan got stuck, AI could query the database and find the task state, with no queries written by me;
- One hard rule is built into startup validation: **in production (`NODE_ENV=production`), if any proxy or dry-run switch appears in the configuration, the service refuses to start.** Local switches cannot leak into production.

### 2. Test machine and deployment, set up on day 2

Many projects fly at the start, then get stuck in the last week on "how do we ship this?"

On day 2 I had AI study how the team's existing projects were deployed. The same day we had a deployment checklist, container build configuration, reverse proxy rules, and scripts to package, release, verify and roll back on the test VM with one command. That evening a colleague added read-only smoke checks to run after deployment, which later became part of the release flow.

A release has quite a few steps: run unit tests, check for SQL changes, package and upload, verify health endpoints and static asset hashes, and record the previous version for rollback. Repeating all that in every conversation is tedious, and steps get missed.

So I did not wait for the process to wear itself in. **By noon on day 2 I had turned it into a custom Skill** (`deploy-vm`). From then on, deploying to the test machine took one sentence: **"Deploy it."** On the busiest days, that happened five or six times.

Before finalizing it I took one more step: I sent **4 independent sub-agents** to find fault with the Skill from four angles: *trigger discovery, workflow logic, edge-case failures and structural redundancy*. The edge-case agent alone listed **31 candidate failure modes**. I did not accept them all. I fixed only those that would really go wrong in practice, for example:

- Commands exiting silently in pipe mode, hiding the failure
- Endpoint status codes printed but never asserted
- The previous version not recorded before deployment, making rollback harder
- A failed rollback still reported as success
- Deploying the same commit twice within a minute, which made "previous version" point to the wrong release

Some suggestions I rejected after checking. The version sorting problem it worried about, for example, did not actually exist. **Asking AI to find fault is cheap. Deciding what is worth fixing is still up to a person.**

By the time of this retrospective, the Skill had been called **36 times**. It is the piece of infrastructure in the project that saved me the most worry.

### 3. Connect to the original sources: don't become the slowest messenger

If AI needs 2 minutes to write the code, but turning the designer's intent, the changes in a group chat and a production error screenshot into a prompt takes 20, then the human is the slowest part of the system.

Over these three weeks I tried to let AI read the original sources directly:

- **Interactive prototype in HTML**: I gave AI the local path and said "build the registration page and sample report page from this prototype", which saved long descriptions;
- **Figma MCP (33 calls)**: in the refinement phase I pasted the design link, and AI fetched the layout and screenshots itself to match spacing and hierarchy;
- **Teams / email MCP (8 calls)**: when we worked with another team on the new email channel, AI read the group chat and sorted out the API changes and configuration items;
- **Raw errors, straight from the scene**: for OAuth callback failures, 403 responses, or security headers (CSP) blocking an analytics script, I passed on the original log or symptom and let AI check it against the code and environment.

People stop being information carriers and keep their time for what needs judgment: **setting goals, making trade-offs, holding the line**.

### 4. Give AI a pair of eyes: let it open the page and check

Apart from reading and writing files and running commands, the capability I used most was **browser control**. The 1,119 calls in the table above all come from here.

It changed how frontend debugging works. It used to be:

> AI changes the code → I switch to the browser and refresh → click through the flow → paste a screenshot back → describe what is off.

Now it is:

> "Done? Start the frontend and backend, run through it yourself, and check the mobile layout while you're there."

AI starts the local services, opens the page, clicks through it, changes the window width to check responsiveness, reads console errors, and compares screenshots. Even after reworking the HTML templates of 4 notification emails, I had it render all four as pages so I could check them at a glance and fix problems on the spot.

![How AI capabilities were used, and delivery growth across three stages](/blog/images/22-days-ai-delivery-pipeline/en/03-ai-capability-usage.png)

## From demo (11/30) to launch (12/15): how not to crash at full speed

On Monday, November 30, day 7 of the project, we delivered the first demo on time. The core flow could be shown end to end, along with an early admin console and a Playwright UI test suite, built by a colleague, that already ran in CI.

But the two weeks between **demo** and **launch** (Tuesday, December 15) were the hard part. Real business requests kept pouring in:

- Replace the email channel: the first version used AWS SES, and after the demo we were asked to move to the company's shared email push platform. Authentication and API were both different, so the sending layer had to be rewritten
- Localize the whole site in English and Japanese, and detect the language from link parameters and cookies
- Design and build support for a second mail service (Gmail)
- Add a consultation form, a separate sales console with its own sign-in, and a settings page where recipients can be maintained
- Add analytics tracking and a consent banner, and resolve conflicts with the CSP security policy
- Polish the email templates and add automatic cleanup of expired data

With 4 people working in parallel, a peak of 75 commits in one day, and 14 PRs merged before launch, I relied on three deliberate brakes to keep risk under control.

### Brake one: let AI interrogate a new request first (Grilling + OpenSpec)

When a request was broad or its boundaries were unclear, I did not let AI start with code. We took three steps first:

1. **Use `grilling` / `/grill-me` so that AI questions me** (6 requests went through this, such as re-scanning and the sales console): permissions, failure fallback, compatibility with existing data and security risks, all in one go;
2. **Use OpenSpec (27 workflow commands in total) to write down `proposal`, `design` and `tasks`**: agree on the plan before touching the code;
3. **Verify and archive when done**: the repository always keeps living documentation in step with the real code (I archived 6 major changes and kept 11 evolving proposals).

Spending 15 minutes to think it through is far cheaper than having AI write a few hundred lines in the wrong direction in 5 minutes and then redoing them.

### Brake two: a four-tier test net, built by the team

When code is written fast, the worry is that hidden bugs arrive just as fast. Special thanks go to the colleagues in charge of testing: they built most of the Playwright framework, the smoke checks and the end-to-end tests on a real tenant. I was responsible for unit tests, keeping test cases in step with features, and daily AI self-testing. Together that makes four tiers:

![Four-tier test net](/blog/images/22-days-ai-delivery-pipeline/en/04-four-tier-testing.png)

The first three tiers took shape in the first week. The fourth (end-to-end on a real tenant) was only started on launch day and merged over the following two days, too late to protect the launch. I come back to this in the retrospective.

Whoever writes the test code, and with whatever tool, some rules must be set by people: **which boundaries must be tested, which operations must never touch production data, and how test secrets are physically separated from the main suite**.

**The more complete the boundary tests, the faster AI can loop.** If only the normal path is tested, AI sees all green and stops. The missed cases then wait for a person to find them by clicking through pages, and the loop breaks at the human again. Once the boundaries are in the tests, AI learns what it broke from a single run, fixes it and runs again without waiting for me.

My approach is to match the edge cases in the spec with tests. For registration and sign-in, besides "registered" and "signed in", there are cases like these:

- **Repeats**: registering the same email again within 60 seconds sends no second mail; a sign-in link works only once;
- **Invalid input**: expired, tampered or wrong-purpose tokens all return 401 and create no user;
- **Over the limit**: the 6th registration within a minute returns 429;
- **Failures**: if the email cannot be sent, the registration record is deleted and 503 is returned, so the user can retry right away;
- **Concurrency and access**: when two requests choose different mail services at the same time, only one takes effect; using another customer's authorization state is rejected.

Frontend and backend unit tests numbered 53 when the first version was committed on day one, and about 1,100 on launch day. The number is not the goal, but this net is what made it safe to let AI handle later requirement changes, refactoring and `/simplify` runs.

### Brake three: never let AI review its own work

My development rules contain one hard gate: **before any coding task is declared done, an independent `code-reviewer` sub-agent must review it.**

One detail decides the quality of that review: **pass on the task boundaries, not the implementation reasoning**:

- **Pass**: goal, scope of change, constraints, acceptance criteria
- **Don't pass**: "I used this pattern and that recursion, does it look reasonable?"

Once the reasoning leaks, the model easily follows the same assumptions and defends them. With an isolated context, it can look from the outside and find real logic flaws, security risks and over-engineering. I triggered **189 independent code reviews** over the whole period. Together with red lines such as "secrets never enter the repository", "production SQL needs a second human confirmation" and "no task is done without real test and build output", they let me move fast and still feel sure of my footing.

## Handling parallel requests mid-project: multiple sessions + regular `/simplify`

In weeks two and three, the real test was rarely one big feature. It was **the small requests, bug fixes and improvements arriving at the same time every day**: while I was changing the admin page, there would be wording changes for localization, email template tweaks, a 403 to investigate and PRs to review.

Put all of that into one long conversation and AI's context soon gets mixed up. It fixes A and forgets B, and gets slower as you go. My approach comes down to two rules:

### 1. One task, one session

The principle is simple: a bug, a small improvement, a deployment or a PR review each gets its own session, which ends when the task is done. The busiest day was December 9, with around 20 sessions related to the project. Usually two or three were moving at the same time, and three or four at the peak.

That morning was typical. I had two new features on hand: the consultation form for customers, and the sign-in console for sales.

- **10:24 – 10:49**: one session built the consultation form from a finished plan, while I discussed the design of the sales console with AI in another.
- **11:05 – 11:26**: the form was ready to try locally, and I asked for changes as I used it. The console design was settled too, and another session started building it.
- **12:33**: the sales console was finished and merged back to the main line.

Two features were changing the same repository at once. Why didn't they overwrite each other? Because I had AI create **a separate worktree** for the sales console. A worktree is a second working directory for the same repository, with its own branch: one session wrote the console in the new directory, the other changed the form in the original one, and the results were merged at the end.

Not every request needs this. A small fix that takes a few minutes can go straight onto the current branch. A separate worktree pays off for a feature that takes a while, during which other changes will come in.

So parallel work did not mean that I typed faster. It meant **making use of the waiting time**: while AI wrote code and ran tests on one side, I settled the plan for the next request on the other, or tried out a feature that had just been finished.

### 2. Speed adds fat: trim the code regularly with `/simplify`

Fast iteration has a natural side effect. A switch today, a patch tomorrow, a changed interaction the day after, and the code quietly grows duplicate logic and needless abstractions.

My habit is to **run `/simplify` after each intense stretch**. According to my history, I triggered it **7 times in 6 sessions**, mostly on the day of a commit peak or the day after (`11/26` ×2, `12/04` ×2, `12/09` ×2, `12/22`):

- Don't wait for technical debt to pile up. Clean up while the code has just started working and the tests are green;
- Let AI focus on removing redundancy, reusing similar logic and simplifying over-engineered parts, with one clear constraint: behavior stays the same and tests don't regress.

This combination (**parallel sessions to absorb requests + independent review to hold the line + regular `/simplify` to trim the fat**) was my main way of coping with frequent changes mid-project.

## An honest retrospective: 4 things that were not done well enough

A retrospective with only highlights is not very interesting. Here are four traps we really fell into.

### 1. All tests green, yet registration emails failed on launch day

On the afternoon of December 15, registration emails in production suddenly stopped going out. The email service was returning 400.

The cause was tiny. A change merged that day added a source identifier to the send request. The template ID in it was the number `1`, while the other side's API only accepted the string `"1"`. I rolled back the PR first, then confirmed the format with the other team, fixed it, verified it on the test machine and merged again. The whole thing took about 40 minutes.

What deserves reflection is **how it got all the way to production**. During integration, the other team had written "template_id (1)" in the chat without giving a type, so AI implemented it as a number. The email service was mocked in the unit tests, and the assertions used a number too. Code and tests shared the same assumption, so when it was wrong, both were wrong together, and everything looked green. An independent review had run as well, and it missed the problem too, because the code alone does not show what type the other side expects.

**Next time**: any change to the structure of an outgoing request must be called for real in the test environment before merging. Passing mock tests does not count. End-to-end tests on the real flow should also start right after the demo, not on launch day.

### 2. Formatting was not enforced from day one

ESLint, and a Prettier configuration for the backend, were there on day one. But the frontend had no Prettier and there was no pre-commit check, so it all depended on self-discipline. Only on launch day did I think to ask whether both sides were formatted consistently. One formatting run then touched 160 files.

The bill arrived three days later. When the formatting branch was merged back on December 18, it collided with new features in the same files. I took a shortcut and let conflicts resolve automatically to one side. Git interleaved code from both, which left the admin page with a syntax error and the report page with a duplicated block. It took another round to repair.

**Next time**: put the formatting configuration and the pre-commit hook in the very first commit, when there are only a few files and the cost is close to zero. If it really has to be added later, do it when no parallel branches are open, and re-run the formatter after resolving conflicts instead of letting a tool pick a side.

### 3. Engineering rules were added only after we tripped

The first OpenSpec was clear about functional boundaries but said nothing about engineering constraints. When we added Gmail on December 3, for example, the code introduced two required configuration items. Only when we were about to deploy did we notice that the test machine's environment file very likely did not have them, and that the backend would fail to start. We had to make them optional at short notice. A few days later, configuration was finally split by environment.

**Next time**: write a minimal set of engineering rules on day one, with only the few that prevent real incidents, such as "a new configuration item must be synced to every environment" and "a changed outgoing request must be called for real". If something can be checked automatically, don't leave it only in a document.

### 4. Sessions were isolated, the local environment was not

With several sessions in parallel, branches and worktrees keep the code apart, but there is only one set of ports. On November 30 I opened the admin page and got a blank screen. It turned out that a fake backend left over from another session still held the port and answered every request with an empty object, which crashed the frontend. There was no major problem in the code. The environments had crossed.

**Next time**: either give each session its own fixed ports, or agree to keep only one set of services running locally. When a session wraps up, it should stop the processes it started.

## If you take away only 4 lessons

1. **Break down the request and set boundaries before writing code**: decide what to reuse, what to build and which stage comes first. Write down the goals, non-goals and task list, and set up formatting, type checks and pre-commit hooks on day one.
2. **Connect the environment by day 2**: database tunnel, local dry-run, deployment and rollback on the test machine, and browser control, even if only in their simplest form. AI has to be able to verify its own work before it can run by itself, and the more complete the boundary tests, the more loops it can run alone.
3. **Turn repeated processes into Skills early**: don't wait until they are stable. The first successful run is enough. Then have independent sub-agents find fault with the Skill, and decide yourself what to fix.
4. **AI reviewing AI has blind spots, so call key interfaces for real**: independent review can find logic problems, but not a wrong assumption that both sides share.

## Appendix: 4 templates you can copy

If you want to try this in your own project tomorrow, take these four templates:

### 1. Set the rules first (slow, then fast)

I normally use OpenSpec for this step. It comes with its own documentation workflow: the proposal, design, task list and final archive each have a fixed place, so there is no format to invent. I mainly use explore and new change, with a round of `/grill-me` in between (a separate Skill that makes AI question me), to settle the requirements and design together:

```text
# Step 1: explore only, no code
/opsx:explore I want to build "<feature name>". Background: <one or two sentences>.
Read the existing code first, then tell me what can be reused, what the options are, and what each one costs.

# Step 2: let AI question me
/grill-me For the option we just chose, question me about boundaries, failure fallback,
compatibility with existing data and permissions, until nothing is vague.

# Step 3: write the conclusions down as a spec
/opsx:new <change-name>
Based on the discussion above, write the proposal, specs, design and tasks in order, and let me confirm each one.
State what this phase covers and what it does not. Tasks must be checkable one by one.
```

Once all three steps are confirmed, use `/opsx:apply` to implement the task list, `/opsx:verify` to check the result and `/opsx:archive` to archive it. Small changes don't need the full routine: if the boundaries are already clear, start at step 3.

The same order works without OpenSpec: explore, get questioned, write it down, and only start coding once it is confirmed.

### 2. Connect the environment (let AI run by itself)

```text
My machine cannot directly reach <test database / internal service / test machine>. First analyze the current
network and deployment setup, then give me the simplest repeatable script (start / status / stop, or deploy / rollback).
Add a safety guard: in production, refuse to start if a local proxy or dry-run switch is detected.
```

### 3. Complete the boundary tests (keep the loop fast)

```text
Don't change the implementation yet. Go through "<spec or feature name>" and list its boundaries,
marking each one as tested or missing:
- Input: empty, too long, malformed, wrong type (number 1 vs. string "1")
- Repeats and concurrency: double submit, replay, two requests arriving together
- Time and rate limits: expired, exactly at expiry, over the limit
- Access: not signed in, reaching someone else's data
- Failures: downstream timeout, downstream error, rollback and retry after a partial failure
After I confirm the list, add the missing cases. Each must assert the state left behind, not just the status code.
When a test fails, first decide whether the code or the test is wrong. Never loosen an assertion to make it green.
For external APIs, mark what is only mocked and must be called for real in the test environment.
```

### 4. Independent review (keep AI from praising itself)

```text
Start an independent sub-agent to review these changed files: <file list>
Pass on only the task boundaries, not my implementation reasoning:
- Goal: <one sentence>
- Scope: <modules that may change>
- Constraints: <no unrelated refactoring / no hardcoded secrets>
- Acceptance: <tests and behavior that must pass>
Comment only on "goal not met" or "new problem introduced".
```

## Closing thoughts

Between November 24 and December 22, the whole team contributed **393 commits and 23 PRs** in parallel. On the part I owned, I left behind **197 sessions on my machine**.

There is no magic behind this, and no myth that people can let go completely. What AI really changed is the most draining part of software engineering, the **friction and waiting**: waiting for a test environment, carrying requirements around, clicking through the browser by hand, explaining the release steps again, missing an edge case in regression.

Once I took the trouble to connect the development environment, test environment, database, deployment machine and verification tools to AI's workflow one by one, the separate steps of development finally became one closed loop.

**Spend one day thinking it through and one more getting the environment running, and the next three weeks will be a lot easier.**
