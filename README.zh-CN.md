# Eddie

[English](README.md) · **简体中文**

我在一家大型能源企业负责战略规划、投资与产业研究，同时长期使用多 Agent 工作流构建和维护自己的软件项目。

## [Eddiez Multi-Harness Kit](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/README.zh-CN.md)

当多个项目持续演进、开发跨越多个编码 Harness（Codex、Antigravity 等）和不同模型家族时，单靠会话内 prompt 很快会触及上限：规则在各实例间漂移、跨会话丢失架构前提、局部持续跑绿却偏离主路径、同类故障反复消耗额度，不同订阅池也很难按任务风险合理分流。

**Eddiez Multi-Harness Kit** 不是又一个 Multi-Harness Wrapper，而是我在 T3 Code 等已有编排器之上沉淀的一套工作流、Skill 集与确定性分发套件，围绕五个闭环能力构建：

- **编排分工与跨家族验收**：区分单线交付（Direct）与并行统筹（Team），明确写入面与交接边界；对高风险与核心改动引入异构提案比较和跨家族只读独立审查，要求基于真实入口验收。
- **主动纠偏与失败熔断**：在局部持续跑通但主路径停滞、核心前提存疑或下一步代价高昂时，主动触发[项目与工作线重评](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/project-reassessment/README.zh-CN.md)，默认拉起异构双旗舰独立方案比较；同一验收条件连续三次有效失败自动暂停，防止在错误假设上继续空转。
- **分级复盘与自我迭代**：重要阶段完成后轻复盘，遇到异常损耗、方向偏移、人工救回或三次失败自动触发[正式复盘](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/retrospective-and-rules/README.zh-CN.md)，同时审计工程根因与决策依据；经验证的改进按归属分流回代码、[项目文档](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/docs/skills/manage-project-docs/README.zh-CN.md)或跨 Harness 长期规则，再经统一分发同步到各实例，形成持续演进闭环。
- **跨实例统一分发与可回退运维**：从单一主源组装不同宿主的规则入口，分层管理公开包、本机私有配置与第三方依赖，支持改名迁移、摘要校验、禁用态保护、预览-应用一致性锁、运行态分层诊断与按实例回滚。
- **策略驱动路由与额度调度**：将角色职责与模型、推理档位解耦，按任务风险、跨家族约束和项目级订阅额度偏好解析目标 Harness 与模型。

所有组件既可整套接入多 Harness 环境，也可按需单独安装其中任意 Skill。详见 [Eddiez Multi-Harness Kit](https://github.com/eddiez529/eddiez-multi-harness-kit/blob/main/README.zh-CN.md)。

## 持续演进的实践项目

以下四个长期项目覆盖了不同的工程复杂度，也是 Eddiez Multi-Harness Kit 协作协议、纠偏机制与知识治理的真实试验场：

- **本地研究知识库**：面向政策原文、官方解读与行业资料的本地研究系统，强调结论可溯源、文件版本与生效口径核对以及结构化 Wiki 沉淀。
- **综合能源测算软件**：从 Excel 投资测算模型演进出的离线多模块业务软件，覆盖光伏、风电、储能、微电网、供热及电力市场日前 96 时段联动测算，重点验证跨模块口径一致性与政策依据变更追踪。
- **股票研究工具**：从策略回测演进到持仓跟踪、成交截图自动对账与交易复盘的个人研究系统，重点验证异常边界容错与可复现研究流程。
- **奇幻放置游戏**：面向公会远征、职业机制与种族装备联动的复杂数值系统原型，重点考验长周期迭代下的架构文档演进与已否决设计留痕。
