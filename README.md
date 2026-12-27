<picture>
  <img src="assets/banner.svg" alt="Qiu / 千秋 — Study Room · Workbench · Notes" width="800" />
</picture>

**Qiu / 千秋 · CS student, class of 2028 · indie developer**

Most of my projects start with something I keep having to check by hand.  
I build developer tools and backend services at [Q Studio](https://qiu.works).

**Open to paid software engineering internships and remote project work.**  
[Email me](mailto:qstudio@qiu.works) · [Qiu’s Room](https://me.qiu.works/en/) · [千秋的小屋](https://me.qiu.works/)

## On my workbench

### [Crewlight](https://github.com/QianQIUlp/Crewlight)

When I have several coding sessions open, which one needs me first? Crewlight brings Claude Code and Codex into one local inbox. A finished turn goes to **Ready for review**. I still decide when the work is done.

When a file read finished, it could hide a pending approval for a shell command. The agent waiting for me might never send another event. The version on `main` tracks open calls per agent and restores pending work after a restart.

`TypeScript` · `Node.js` · `Electron` · [Windows preview v0.5.0](https://github.com/QianQIUlp/Crewlight/releases/tag/v0.5.0) · [Parallel calls](https://github.com/QianQIUlp/Crewlight/pull/42) · [Crash recovery](https://github.com/QianQIUlp/Crewlight/pull/40)

### [Harness Guard](https://github.com/QianQIUlp/harness-guard-kubuntu)

I want coding tools to edit a project without giving them the run of my home directory. On Kubuntu, Harness Guard uses AppArmor to limit what an agent and its child processes can access.

The uncomfortable part was finding out that a security test could pass because the agent never started. Once each probe had to show it had actually run, **220 of 226 tests** caught the same deliberately introduced launcher fault, up from 52.

`Python` · `Shell` · `AppArmor` · [How the tests work](https://github.com/QianQIUlp/harness-guard-kubuntu/blob/main/tests/kernel/conftest.py)

### [VeriSilo](https://github.com/QianQIUlp/VeriSilo)

I wanted to compare the browser settings I chose with what the browser actually reported. Building a desktop app for isolated profiles took me into Windows Job Objects, Linux file locks, and a custom Firefox build.

One surprisingly hard part was getting the browser to close. A few pending tasks could hold up shutdown indefinitely. A patch in my build gives those tasks a shared three-second deadline, then lets shutdown continue.

`Rust` · `Tauri` · `TypeScript` · [Product site](https://verisilo.qiu.works)

## Notes from private projects

### Behind the storefront

Two servers were each moving hundreds of gigabytes a day. Every customer’s usage meter read zero.

A proxy was opening outbound connections before it checked credentials. I changed that order and added an independent check across network, firewall, and application counters. Now I can see when the meters disagree.

### A catalog for a sales team

This started as an online store. The team already had software for inventory and invoicing. What the sales reps still kept in their heads was the last price they’d quoted each customer.

I built a mobile catalog for customers and a private workspace for sales. Reps can look up previous prices and turn a request into a neatly formatted sheet for the group chat they already use.

## Also on the shelf

- **[HandoffCheck](https://github.com/QianQIUlp/handoffcheck-kiro-2026)** checks whether an AI agent left behind the files it said it would.
- **[MealCircuit](https://github.com/QianQIUlp/meal-circuit)** keeps my meal photos, notes, and corrections together so I can revisit an estimate later.
- **[Docker Hadoop Cluster](https://github.com/QianQIUlp/docker-hadoop-cluster)** is a three-node lab where I can run a MapReduce job, take a node offline, and watch what happens.

## How I build

I build some of these tools with the same coding agents they help me supervise. A few habits have stuck.

- When a test passes, I want to know what would make it fail.
- After changing a setting, I check what the running program actually picked up.
- Sometimes the best change is deleting a feature, or even a whole workflow.
- I like software that keeps my data close and lets me inspect, correct, export, or delete it.

## Beyond work

Qiu’s Room is where I keep writing, guitar, games, relationships, and questions that have not turned into software.

[Enter Qiu’s Room →](https://me.qiu.works/en/)
