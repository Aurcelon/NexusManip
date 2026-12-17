# agent 模块

本模块存放**待评测规划与执行策略**：核心算法 **Dynamic Contract-Aware Hypergraph Agent** 以及用于对比验证的各类外部基线。

## 依赖规则（严禁数据泄漏）

- `agent/` **仅依赖** [`env_interface/`](../env_interface/README.md)；
- **严禁导入** `benchmark/` 的场景配置文件、内部状态机、隐藏真值或人类参考轨迹，也不依赖特定仿真引擎 API。

## 模块内容规划

- `skill_executors/`：**L1 可插拔原子技能执行器**（将高层 `SkillCall` 翻译为 `LowLevelAction`；当前优先实现 IK / 运动规划版，后续可替换为 Diffusion Policy / VLA 而无需改动仿真端）；
- `hypergraph_agent/`：外置动态超图工作区、按需粗到细拆解器（含主动探查节点）、混合剪枝审查器、执行后交叉验证与物理失败归因器、条件化经验记忆库；
- `baselines/`：固定模板规则规划（Greedy / HTN）、扁平 LLM Agent（ReAct / Reflexion）、树搜索 LLM Agent（LATS / ToT）、静态预定义超图规划器（Static Hypergraph）；
- **详细算法设计**：[`docs/hypergraph_agent_design.md`](docs/hypergraph_agent_design.md)；
- **线 3 开发指南（Agent 算法本体组）**：[`docs/dev_guide_agent_algorithm.md`](docs/dev_guide_agent_algorithm.md)。
