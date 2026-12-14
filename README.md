# Eddie

**English** | [简体中文](README.zh-CN.md)

I lead strategic planning, investment, and industry research at a large energy company, and I build and maintain long-running projects with coding agents.

In investment analysis, I like to ask which assumptions a conclusion depends on and what would change my mind. Building software with agents brings up similar questions. Will the feature still work when it runs on schedule tomorrow? Can someone picking it up weeks later tell why we chose this approach?

## [Multi-Harness](https://github.com/eddiez529/multi-harness)

This repository collects the workflows, Skills and distribution tools I use on long-running projects.

Take a daily report. An agent can hand me a polished sample while the scheduled job is still broken. I now ask it to start from the usual trigger, trace the data and quality checks, and find out what the reader actually received.

I mostly use T3 Code to coordinate Codex and Antigravity. One agent handles a small fix. When an architectural choice is still open, I ask models from different families to propose solutions independently, then test both against the same counterexample. A handoff should preserve the decisions, failed attempts and open questions.

Start with [a complete workflow](https://github.com/eddiez529/multi-harness/blob/main/docs/workflows/README.md) or pick a single Skill, such as [Project Knowledge & Docs](https://github.com/eddiez529/multi-harness/blob/main/docs/skills/manage-project-docs/README.md) or [Feishu Bot Messaging](https://github.com/eddiez529/multi-harness/blob/main/docs/skills/feishu-bot-messaging/README.md).

## My projects

### Fantasy idle game

I built a fantasy idle game around guild expeditions. Before a party sets out, you decide who goes, where they stand, and what gear they bring. The party fights on its own. When it returns, the battle report helps you decide whether to change the roster, the gear, or the formation for the next run.

### Renewable energy investment software

I turned the assumptions and formulas in appraisal spreadsheets into an offline desktop tool for distributed solar, energy storage, and wind power projects. To see what a change in costs does to the return, I can adjust an assumption, rerun the same calculation, and check the exported Excel results against the original cases.

### Local research knowledge base

I turn scattered sources of varying reliability into a local knowledge base. I keep their provenance and distinguish supported claims from judgments that still need checking. The same knowledge can answer new questions with a trail back to the sources and become wiki pages on topics I’ve worked through.

### Stock research tools

I built these tools so I could revisit a stock research conclusion and test it again. I can rerun a strategy backtest with the original market data and assumptions, then change one input to see whether the conclusion holds. I also use it to analyze stocks and portfolios and to record and review trading decisions.

## Archive

- **[Work Charter for DeepSeek Harness](https://github.com/eddiez529/work-charter-dsh) · Inactive** — Adapted Work Charter 0.9.1 to native Teams in DeepSeek Harness `0.1.7-rc.2`. Development is paused. The source and pre-release remain public for reference ([v0.2.0-alpha.1](https://github.com/eddiez529/work-charter-dsh/releases/tag/v0.2.0-alpha.1)).
