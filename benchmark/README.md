# benchmark 模块

本模块将**双赛道仿真适配**与**评测场景定义、扰动生成、人类参考轨迹及客观校验器**统一放在一起管理，确保场景资产、物理规则与底座引擎高度内聚。

## 双赛道定位（独立设榜，暴露 L0 原生控制）

1. **Track A（全屋轮臂移动操作）**：基于 OmniGibson（BEHAVIOR-1K），支持**本地台式机有头调试 $\rightarrow$ 云端服务器无头高并发评测**，聚焦多房间生活整理、异步家电并发与全屋跨环节耦合。
2. **Track B（固定底座纯双臂操作）**：**首选 RoboTwin 2.0（SAPIEN）**（ManiSkill3 / RoboCasa 作为备选），聚焦紧凑桌面操作台上的高密度空间互斥、扫掠避碰与双臂物理协同，并作为 Phase 1 首个端到端闭环 MVP 先行赛道。

两套赛道在 [`eval/`](../eval/README.md) 中**分设两个独立榜单**，互不强制混排；仿真端只暴露 L0 原生控制与真实世界观测，严格遵守 [`env_interface/`](../env_interface/README.md) 契约。

## 文档索引

- 场景共性方法论（物理优先原则、8 类耦合、4 类死胡同、5 类扰动、可解性与反支配校验）：[`docs/scenario_design_guide.md`](docs/scenario_design_guide.md)
- Track A 轮臂全屋场景设计：[`docs/track_a_mobile_bimanual.md`](docs/track_a_mobile_bimanual.md)
- Track B 固定双臂台面场景设计：[`docs/track_b_fixed_bimanual.md`](docs/track_b_fixed_bimanual.md)
- **线 2 开发指南（具体场景与评测工具组）**：[`docs/dev_guide_scenarios_and_eval.md`](docs/dev_guide_scenarios_and_eval.md)
- **注**：仿真引擎底座与 L0 适配职责归属线 1，详见 [`../env_interface/docs/dev_guide_engine_and_interface.md`](../env_interface/docs/dev_guide_engine_and_interface.md)
