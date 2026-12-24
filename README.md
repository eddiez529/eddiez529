# Eddie

**English** · [简体中文](README.zh-CN.md)

I lead strategic planning, investment, and industry research at a large energy company. Outside work, I use AI coding tools to build and maintain my own software projects.

When I evaluate an investment, I keep the reasoning behind the choice of project design alongside the financial model. I take the same approach to software. When I revisit an architecture decision months later, I want to know what constraints we faced, why we ruled out the alternatives, and whether those reasons still hold.

## [Eddiez Multi-Harness Kit](https://github.com/eddiez529/eddiez-multi-harness-kit)

I use T3 Code to coordinate Codex, Antigravity, Claude Code, OpenCode, and DeepSeek Harness (DSH). This is where I keep the working agreements, model selection policies, and configuration scripts I use across projects.

- **Dividing work and handing it over.** To understand why a change was made, I can ask agents to trace the code, read the documentation, and look up the original discussion in parallel. The person or agent responsible for delivery checks the sources behind key decisions and tests the actual workflow. At handoff, the [working agreement](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/work-charter-t3/README.md) should make clear what’s finished and which requests are still awaiting a response.
- **Project documentation and recovery.** I separate required reading from material to consult as needed. After a handoff or context compaction, the owner reads the current agreement to see what can continue and what remains on hold. The history index leads back to the original proposals and decisions.
- **Design alternatives and independent review.** When the direction is open, I give the same problem to models from different families and ask each to design a solution. When I already have a draft, I want counterexamples that could change my mind. Once the implementation is stable, an agent who took no part in the design or implementation reviews it.
- **Model selection and usage limits.** I choose models based on what a task requires and what I’ve verified each model can do. When several projects share a subscription, I can give Gemini priority for new work on one project for a week. The previous preference takes effect again when the week ends. Whoever started a task remains responsible for finishing it.
- **Reassessment and retrospectives.** If every module passes its tests but the workflow has barely improved, I [revisit the technical approach](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/project-reassessment/README.md). When a problem recurs, I [review the decisions we made](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/retrospective-and-rules/README.md) to decide whether to fix the code, improve the project record, or change how we work across projects.
- **Configuration management.** I assemble instructions and Skills for each environment from shared sources. I can test a change in one instance before rolling it out to the others, each with its own configuration and rollback history.
- **Shared infrastructure.** When several projects use a service, I ask its owner to notify the affected teams and use a local script to check registered settings against change records. Even after every known project has switched, I still check whether an occasional backup or recovery job uses the old endpoint.

## Projects in development

**Integrated energy modeling** grew out of an Excel investment model. The offline desktop application covers solar, wind, storage, microgrids, heating, and electricity markets. The first version is in internal testing. Lately I’ve been checking how we account for revenue across assets. Two line items and their subtotal can all be correct, yet including all three in the same cash flow statement counts the revenue twice.

**Local research library** brings together policy documents, industry reports, technical proposals, and research notes. Citations point to the original pages. To revisit an investment in a standalone energy storage project, I need the rules that applied when we made the decision. To evaluate a similar project today, I also need to know which provisions have changed. I want to keep the evidence and reasoning behind both decisions.

**Equity research tools** started with backtesting, position tracking, and trade reviews. I now spend more time on the research itself, checking sources and citations as I work from company filings through financial calculations to the final report. When a new filing comes out, my first question is which of my assumptions it changes.

**Fantasy idle game** is a prototype built around guild expeditions. Combat runs automatically, so I want players to make tactical choices when they assemble and equip a party. One idea I’m exploring is to have a winged guard take flight alongside a ranger. If the guard draws the anti-air fire, the ranger gets a clear shot over the front line.
