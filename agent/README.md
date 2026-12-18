# agent 模块

本模块存放**待评测规划与执行策略**：核心算法 **Dynamic Contract-Aware Hypergraph Agent** 以及用于对比验证的各类外部基线。

## 依赖规则（严禁数据泄漏）

- `agent/` **仅依赖** [`env_interface/`](../env_interface/README.md)；
- **严禁导入** `benchmark/` 的场景配置文件、内部状态机、隐藏真值或人类参考轨迹，也不依赖特定仿真引擎 API。

## 模块内容规划

- `skill_executors/`：**官方可选 L1 参考技能包**（严格基于 L0 实现、零特权，将高层 `SkillCall` 翻译为 `LowLevelAction`；当前优先提供 IK / 运动规划版，用于保证高层规划公平对比，也完全允许外部算法自研 L1 控制器或跳过 L1 直接在 L0 上运行 VLA）；
- `hypergraph_agent/`：外置动态超图工作区、按需粗到细拆解器（含主动探查节点）、混合剪枝审查器、执行后交叉验证与物理失败归因器、条件化经验记忆库；
- `baselines/`：固定模板规则规划（Greedy / HTN）、扁平 LLM Agent（ReAct / Reflexion）、树搜索 LLM Agent（LATS / ToT）、静态预定义超图规划器（Static Hypergraph）；
- **详细算法设计**：[`docs/hypergraph_agent_design.md`](docs/hypergraph_agent_design.md)；
- **线 3 开发指南（Agent 算法本体组）**：[`docs/dev_guide_agent_algorithm.md`](docs/dev_guide_agent_algorithm.md)；
- **方案思路与架构讨论初稿（团队导读版，已融合 12-18 审核修补）**：[`docs/agent_architecture_discussion_draft.md`](docs/agent_architecture_discussion_draft.md)；
- **跨领域文献调研汇编（2023–2026.12，含高相似度查重与撞车边界）**：[`docs/literature_survey_agent_and_harness.md`](docs/literature_survey_agent_and_harness.md)；
- **高相似工作专题剖析（`HyperAgent` 深度对比）**：[`docs/deep_dive_hyperagent_comparison.md`](docs/deep_dive_hyperagent_comparison.md)。
