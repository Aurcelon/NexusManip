# eval 模块

本模块是整个仓库中**唯一允许同时依赖 `env_interface`、`benchmark` 与 `agent` 的组合编排层**，负责批量运行评测、记录里程碑分数曲线、统计指标与输出对比报告。

## 核心职责

- 分别维护 **Track A（轮臂全屋榜）** 与 **Track B（固定底座双臂榜）** 两个独立榜单，不强行合并成单一加权总分；
- 采集每个 episode 的实时里程碑得分轨迹，生成包含**进度退步（Clobbering 下跌）与局部修复回升**的时间/步数曲线报告；
- 统一运行基线对比与消融实验。

## 设计文档

- 评测协议、双赛道榜单结构、里程碑曲线与指标体系：[`docs/eval_protocol.md`](docs/eval_protocol.md)；
- **线 2 开发指南（具体场景与评测工具组）**：[`../benchmark/docs/dev_guide_scenarios_and_eval.md`](../benchmark/docs/dev_guide_scenarios_and_eval.md)。
