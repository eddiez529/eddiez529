# Eddie

**English** · [简体中文](README.zh-CN.md)

I lead strategic planning, investment, and industry research at a large energy company. Outside work, I use AI coding tools to build and maintain my own software projects.

When I evaluate an investment, I keep the reasoning behind the choice of project design alongside the financial model. I take the same approach to software. When I revisit an architecture decision months later, I want to know what constraints we faced, why we ruled out the alternatives, and whether those reasons still hold.

## [Eddiez Multi-Harness Kit](https://github.com/eddiez529/eddiez-multi-harness-kit)

I use T3 Code to coordinate Codex, Antigravity, Claude Code, OpenCode, and DeepSeek Harness (DSH). This is where I keep the working agreements, model selection policies, and configuration scripts I use across projects.

- **Team structure and handoffs.** The [working agreement](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/work-charter-t3/README.md) spells out who brings the modules together and tests the workflow as a user would. When someone takes over, we account for each unfinished check and every request still awaiting a response.
- **Design alternatives and independent review.** For a consequential technical decision, I ask models from different families to develop proposals independently under the same constraints. Once the implementation is stable, an agent who took no part in the design or implementation reviews it.
- **Models and usage budgets.** I choose models and reasoning levels for each role based on the task, demonstrated capability, and available quota. When a subscription changes, I can adjust priorities in one place. Projects using the shared policy pick up the change on their next assignment.
- **Reassessment and retrospectives.** If every module passes its tests but the workflow has barely improved, I [revisit the technical approach](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/project-reassessment/README.md). When a problem recurs, I [review the decisions we made](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/retrospective-and-rules/README.md) to decide whether to fix the code, improve the project record, or change how we work across projects.
- **Configuration management.** I assemble instructions and Skills for each environment from shared sources. I can test a change in one instance before rolling it out to the others, each with its own configuration and rollback history.

## Projects in development

**Integrated energy modeling** grew out of an Excel investment model. The offline desktop application covers solar, wind, storage, microgrids, heating, and electricity markets. The first version is in internal testing. Lately I’ve been checking how we account for revenue across assets. Two line items and their subtotal can all be correct, yet including all three in the same cash flow statement counts the revenue twice.

**Local research library** brings together policy documents, industry reports, technical proposals, and research notes. Citations point to the original pages. To revisit an investment in a standalone energy storage project, I need the rules that applied when we made the decision. To evaluate a similar project today, I also need to know which provisions have changed. I want to keep the evidence and reasoning behind both decisions.

**Equity research tools** started with backtesting, position tracking, and trade reviews. I now spend more time on the research itself, checking sources and citations as I work from company filings through financial calculations to the final report. When a new filing comes out, my first question is which of my assumptions it changes.

**Fantasy idle game** is a prototype built around guild expeditions. Combat runs automatically, so I want players to make tactical choices when they assemble and equip a party. One idea I’m exploring is to have a winged guard take flight alongside a ranger. If the guard draws the anti-air fire, the ranger gets a clear shot over the front line.
