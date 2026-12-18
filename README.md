# Eddie

**English** · [简体中文](README.zh-CN.md)

I lead strategic planning, investment, and industry research at a large energy company. Outside work, I use AI coding tools to build and maintain my own software projects.

When I evaluate an investment, I keep the reasoning behind the choice of project design alongside the financial model. I take the same approach to software. When I revisit an architecture decision months later, I want to know what constraints we faced, why we ruled out the alternatives, and whether those reasons still hold.

## [Eddiez Multi-Harness Kit](https://github.com/eddiez529/eddiez-multi-harness-kit)

I use T3 Code to coordinate Codex, Antigravity, Claude Code, and OpenCode. This repository brings together the working agreements, model selection policies, and configuration tools I use across projects.

- **Team structure and handoffs.** A [working agreement](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/work-charter-t3/README.md) names the person or agent accountable for the integrated result. When a team changes, we carry forward business constraints and assign responsibility for unfinished checks and requests already in flight.
- **Design alternatives and independent review.** For a consequential technical decision, I ask models from different families to develop proposals independently under the same constraints. Once we choose a design, an agent who took no part in designing or implementing it reviews the result.
- **Models and usage budgets.** I choose models and reasoning levels by task, demonstrated capability, and available quota. When a subscription changes, I can adjust priorities for future assignments in one place.
- **Reassessment and retrospectives.** If every module passes its tests but the workflow has barely improved, I [revisit the technical approach](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/project-reassessment/README.md). When a problem recurs, I [review the decisions we made](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/retrospective-and-rules/README.md) to decide whether to fix the code, improve the project record, or change how we work across projects.
- **Configuration management.** I assemble instructions and Skills for each environment from shared sources. I can test a change in one instance before rolling it out to the others, each with its own configuration and rollback history.

## Projects in development

**Integrated energy modeling** grew out of an Excel investment model. The offline desktop application covers solar, wind, storage, microgrids, heating, and electricity markets. The first build is in internal testing. One focus is consistency across modules, including how the storage model uses a 96-interval day-ahead market schedule.

**Local research library** brings together policy documents, official interpretations, industry publications, and research notes. I want to trace a conclusion back to the version of a document that applied at the time. I'm working through version histories, effective dates, and permitted uses across sources.

**Equity research tools** started with backtesting, position tracking, and trade reviews. I'm now testing the process from company disclosures through metric calculations to research reports, with particular attention to tracing each figure back to its source and calculation.

**Fantasy idle game** centers on guild expeditions. With an early prototype in place, I'm redesigning classes and formations and exploring how damage sharing, species traits, and equipment choices affect party composition.
