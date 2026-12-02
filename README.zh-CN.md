# Eddie

[English](README.md) | **简体中文**

我在一家大型能源企业负责战略规划、投资和产业研究，也用 AI 编程 Agent 开发和维护自己的长期项目。

连续几周维护同一个代码库，并在 Codex、Claude Code、DeepSeek Harness 和 OpenCode 之间切换后，真正反复卡住我的主要是三件事：跨会话交接、让项目文档持续好用，以及 Windows 命令行边界问题。同一个模型在不同 Harness 下的表现有差异，我会按任务挑选组合；做架构设计时，有时会请不同的前沿模型独立评估同一套前后端方案，再对照它们发现的问题和建议。

## Eddiez Skills

这些 Skill 来自下面几个项目。我常要在不同 Agent 之间分工，隔几周接着做同一个项目，也常要处理 Windows 命令行的细节，就把这几种做法整理了出来。

- **Work Charter**：让跨会话的计划、分工、审查和交付都有明确的负责人。
- **Project Docs**：让下个会话找得到之前的决定、证据和下一步。
- **Use PowerShell Safely**：帮 Agent 在 Windows 上运行和排查命令。

[浏览 Eddiez Skills 合集](https://github.com/eddiez529/eddiez-skills/blob/main/README.zh-CN.md)

## 我的项目

### 奇幻放置游戏

我做了一款以公会远征为主线的奇幻放置游戏。出发前由你决定带谁、怎么站位、给谁换装备。战斗交给小队自己打，回来再从战报里看哪一步出了岔子，决定下一趟要换人、换装备，还是换阵形。

### 新能源投资测评软件

我把评估表里的假设和公式做成了一套离线桌面工具，覆盖分布式光伏、储能和风电。想看某项成本变化会怎样影响回报时，可以修改假设、按同一口径重新测算，再用导出的 Excel 结果和原算例对照。

### 本地研究知识库

我把散落各处、可信度不一的资料整理成本地知识库。整理时保留出处，区分有依据的说法和待核实的判断。同一套知识既能用来回答新问题，让答案可以追溯到资料，也能把已经理清的主题写成 Wiki 条目。

### 股票研究工具

我做这套工具，是想让一个股票研究判断能在事后重跑。我可以用原来的行情和假设复现一次策略回测，再改动一个条件，看看结论是否还站得住。我也用它做个股和持仓分析，记录并复盘交易决策。

## 归档参考

- **[Work Charter for DeepSeek Harness](https://github.com/eddiez529/work-charter-dsh) · 已停更** —— 基于 Work Charter 0.9.1，适配 DeepSeek Harness `0.1.7-rc.2` 的原生 Team。暂无后续开发计划，源码与预发布版本保留供参考（[v0.2.0-alpha.1](https://github.com/eddiez529/work-charter-dsh/releases/tag/v0.2.0-alpha.1)）。
