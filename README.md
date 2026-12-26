<picture>
  <img src="assets/banner.svg" alt="Qiu / 千秋 — Study Room · Workbench · Notes" width="800" />
</picture>

**Qiu / 千秋 · CS student · indie developer**

I’m studying computer science and expect to graduate in 2028. I build developer tools and backend services at [Q Studio](https://qiu.works). Most of my projects start with something I keep having to check by hand.

**Open to paid software engineering internships and remote project work.**  
[Email me](mailto:qstudio@qiu.works) · [Q Studio](https://qiu.works) · [Qiu’s Room](https://me.qiu.works/en/) · [中文](https://me.qiu.works/)

## On my workbench

### [Crewlight](https://github.com/QianQIUlp/Crewlight)

When I have several coding sessions open, which one needs me first? Crewlight brings Claude Code and Codex into one local inbox. Approval requests and errors rise to the top. When an agent finishes a turn, the reply goes to **Ready for review**. I still decide when the work is done.

`TypeScript` · `Node.js` · `Electron` · [Windows preview](https://github.com/QianQIUlp/Crewlight/releases/tag/v0.5.0)

### [Harness Guard](https://github.com/QianQIUlp/harness-guard-kubuntu)

I want coding tools to edit a project without giving them the run of my home directory. On my Kubuntu machine, the launcher checks that AppArmor is enforcing the expected policy before it starts Claude Code or Antigravity. I test both sides of that rule with a writable workspace and protected files.

`Python` · `Shell` · `AppArmor`

### [VeriSilo](https://github.com/QianQIUlp/VeriSilo)

A local-first browser profile manager. Each Silo keeps its own cookies, storage and history. I’m working on making it easy to compare the profile I configured with what the browser actually used.

`Rust` · `Tauri` · `TypeScript` · [Product site](https://verisilo.qiu.works)

### [Q Studio](https://qiu.works) · Behind the storefront

I extended Dujiao-Next to handle subscription billing. The wallet records amounts in millionths of a currency unit, and SQLite triggers prevent edits to past entries. To catch API changes across repositories, I run the console and usage collector against a pinned build of the store.

`Go` · `SQLite` · `Node.js` · `Contract tests`

## Also on the shelf

- **[HandoffCheck](https://github.com/QianQIUlp/handoffcheck-kiro-2026)** — A small Python tool that checks whether the files promised in an AI task handoff exist and flags the first gap. The examples run offline.
- **[MealCircuit](https://github.com/QianQIUlp/meal-circuit)** — A local nutrition journal that keeps meal photos, daily notes and corrections together so I can revisit earlier estimates.
- **[Docker Hadoop Cluster](https://github.com/QianQIUlp/docker-hadoop-cluster)** — A three-node lab for running MapReduce jobs, taking a node offline and watching how the cluster recovers.

## How I build

- **Local-first** — Keep useful work and private state on the user’s machine by default.
- **Inspectable systems** — Expose evidence, history, and capability state instead of hiding judgment behind a score.
- **Explicit boundaries** — Say what the software does not solve before marketing fills in the blank.
- **Reproducible infrastructure** — Turn setup and recovery into paths another person can repeat and verify.
- **User-controlled data** — Prefer deliberate export, correction, and deletion over silent synchronization.

## Beyond work

Qiu’s Room is where I keep writing, guitar, games, relationships, and questions that have not turned into software.

[Enter Qiu’s Room →](https://me.qiu.works/en/)
