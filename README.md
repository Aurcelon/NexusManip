# NexusManip

面向**长程、跨环节耦合、开放语义机器人操作**的评测 Benchmark 与 **Dynamic Contract-Aware Hypergraph Agent** 研究仓库（GitHub 仓库名暂定 `NexusManip`，本地对应目录 `robo-graph-agent`）。

- **核心工程原则**：**以真实物理世界为准**（纯视觉 RGB / 可选深度图 + 本体感知，物理引擎原生结算碰撞、摩擦、滑移与遮挡，不人为造伪物理规则）。
- **核心架构特点**：**轮臂全屋赛道（Track A）**与**固定底座双臂赛道（Track B）**分设独立榜单，但上层共享同一套契约接口；环境仿真与 Agent 算法严格解耦。
- **历史底稿归档**：合并版初期讨论稿已完整归档于本地 Git 历史 `209d069`（`docs/benchmark_and_agent_proposal.md`），当前仓库已按模块职责拆分为清晰的多层级文档。

---

## 仓库模块总览（5 模块架构）

```text
NexusManip/ (robo-graph-agent/)
├── docs/              # 根级文档：总体立意、模块边界、路线图与核心工程决策
├── env_interface/     # 唯一共享接口层：本体能力、真实观测、技能原语、反馈与里程碑曲线契约
├── benchmark/         # 仿真底座 + 评测场景层（按 Track A / Track B 组织场景、物理适配与校验器）
├── agent/             # 算法与策略层：Dynamic Hypergraph Agent 及各对照基线
└── eval/              # 唯一组合层：双赛道独立榜单、批量运行、里程碑曲线与消融报告
```

## 单向依赖规则

```text
env_interface  ←  benchmark（仿真适配 + 场景 + 校验器）
env_interface  ←  agent（动态超图 Agent + 基线，严禁读取 benchmark 隐藏配置与人类参考轨迹）
env_interface + benchmark + agent  ←  eval（唯一可同时导入三者的评测编排层）
```

> 详细职责边界与文档存放规范见 [`docs/architecture.md`](docs/architecture.md)。

---

## 模块文档导航（做哪块，只读哪块）

| 模块 | 入口文件 | 核心设计文档 |
|---|---|---|
| 总体架构 | — | [`docs/architecture.md`](docs/architecture.md) |
| 共享接口契约 | [`env_interface/README.md`](env_interface/README.md) | [`env_interface/docs/interface_spec.md`](env_interface/docs/interface_spec.md) |
| 场景与仿真 | [`benchmark/README.md`](benchmark/README.md) | [`scenario_design_guide.md`](benchmark/docs/scenario_design_guide.md)、[`track_a_mobile_bimanual.md`](benchmark/docs/track_a_mobile_bimanual.md)、[`track_b_fixed_bimanual.md`](benchmark/docs/track_b_fixed_bimanual.md) |
| Agent 算法 | [`agent/README.md`](agent/README.md) | [`agent/docs/hypergraph_agent_design.md`](agent/docs/hypergraph_agent_design.md) |
| 评测与榜单 | [`eval/README.md`](eval/README.md) | [`eval/docs/eval_protocol.md`](eval/docs/eval_protocol.md) |

---

## 三线并行开发指南（新成员入口）

| 研发线 | 职责范围 | 开发指南（任务、背景、原理、目标、验收） |
|---|---|---|
| **线 1：仿真引擎与底层接口组** | `env_interface/` 契约代码、RoboTwin 2.0 / OmniGibson L0 适配、状态监控 | [`env_interface/docs/dev_guide_engine_and_interface.md`](env_interface/docs/dev_guide_engine_and_interface.md) |
| **线 2：具体场景与评测工具组** | Track A/B 物理场景、5 类扰动、人类参考轨迹验真、`eval/` 双榜单与曲线 | [`benchmark/docs/dev_guide_scenarios_and_eval.md`](benchmark/docs/dev_guide_scenarios_and_eval.md) |
| **线 3：Agent 算法本体组** | 可插拔 L1 IK 执行器、Dynamic Hypergraph Agent、交叉验证与基线/消融 | [`agent/docs/dev_guide_agent_algorithm.md`](agent/docs/dev_guide_agent_algorithm.md) |
