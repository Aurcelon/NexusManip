# env_interface 模块

本模块是整个仓库的**唯一共享契约层**，定义仿真环境与上层 Agent 之间的标准交互边界。

## 依赖规则

- `env_interface` **不依赖** `benchmark`、`agent`、`eval` 中的任何模块；
- 所有跨赛道（Track A 轮臂 / Track B 固定双臂）与跨算法（动态超图 Agent / 基线）交互均通过本模块定义的契约完成。

## 核心内容

- **环境边界契约（L0 原生控制与真实观测）**：`EmbodimentProfile`、`RealWorldObservation`、`LowLevelAction`（关节/末端位姿 + 夹爪 + Track A 底盘控制）；
- **技能侧可插拔契约（L1，归属 `agent/`）**：`SkillCall`、`ExecutionFeedback`（**弱参考信号**，需由 Agent 执行后交叉验证）；
- **评测快照契约**：`ScoreCurvePoint`；
- **设计规范**：[`docs/interface_spec.md`](docs/interface_spec.md)；
- **线 1 开发指南（仿真引擎与底层接口组）**：[`docs/dev_guide_engine_and_interface.md`](docs/dev_guide_engine_and_interface.md)。
