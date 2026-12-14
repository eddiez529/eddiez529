# Eddie

[English](README.md) | **简体中文**

我在一家大型能源企业负责战略规划、投资和产业研究，也用 AI 编程 Agent 开发和维护自己的长期项目。

做投资分析，我习惯追问一个结论用了哪些假设，换个条件还能不能成立。用 Agent 写软件，我也常问类似的问题。今天改好的功能，明天按原来的方式再跑一遍，用户能拿到同样的结果吗？隔几周换一个会话，接手的人能知道当时为什么这样选吗？

## [Multi-Harness](https://github.com/eddiez529/multi-harness/blob/main/README.zh-CN.md)

我把自己在长期项目里用的协作方法、Skill 和分发工具放在了这个仓库。

举个例子。我要让程序每天自动生成一份报告，Agent 手工补出一份漂亮的样稿，很容易让我误以为工作已经做完。现在我会要求它从正常的定时入口跑起，核实用了哪些数据、通过了哪些检查，以及收件人究竟拿到了什么。

我目前主要用 T3 Code 协调 Codex 和 Antigravity。小改动由一个 Agent 做完。碰到影响架构的分歧，我会让不同系列的模型先各自提出方案，再用同一个反例检验它们的判断。项目换人时，交接里要留住做过的决定、失败的尝试，以及还不能下结论的地方。

可以从[一条完整的工作流](https://github.com/eddiez529/multi-harness/blob/main/docs/workflows/README.md)看起，也可以直接拿走需要的部分，例如[项目知识管理](https://github.com/eddiez529/multi-harness/blob/main/docs/skills/manage-project-docs/README.zh-CN.md)或[飞书机器人消息与互动](https://github.com/eddiez529/multi-harness/blob/main/docs/skills/feishu-bot-messaging/README.zh-CN.md)。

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
