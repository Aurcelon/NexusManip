# 线 1 开发指南：仿真引擎与底层接口组（`env_interface` + `benchmark` 底座适配）

> **适用对象**：负责 `env_interface/` 共享契约代码与 Track B（RoboTwin 2.0）/ Track A（OmniGibson）仿真底座封装的工程成员。

---

## 1. 团队职责与任务定位

本组负责把异构仿真引擎包装成**标准、干净、物理真实、跨赛道同构接口**的实验底座。你们的工作是整个课题的地基：上层场景组（线 2）在你们的底座上搭关卡，算法组（线 3）通过你们的 `env_interface` 驱动机器人。

**核心管辖范围**：
- `env_interface/`：纯 Python 共享数据契约与接口基类（零重型外部依赖）；
- `benchmark/` 底座适配层：
  - **Track B 适配器**（首选 **RoboTwin 2.0 / SAPIEN**，固定底座双臂，Phase 1 先行）；
  - **Track A 适配器**（**OmniGibson / Isaac Sim**，轮式双臂，支持本地有头调试 $\rightarrow$ 云端无头并发）；
- **异步家电状态机与持续监控器**：`PersistentStateMonitor`（实时重估里程碑、捕捉 Clobbering 回退与物理/语义状态变迁）。

---

## 2. 必要背景与前置必读

动手前请先精读以下 4 份文档（其余算法与榜单细节可按需选读）：
1. 总体边界与 L0/L1 分层：[`../../docs/architecture.md`](../../docs/architecture.md)
2. 共享接口数据定义：[`interface_spec.md`](interface_spec.md)
3. 物理准则与混成规则：[`../../benchmark/docs/scenario_design_guide.md`](../../benchmark/docs/scenario_design_guide.md) §1
4. 双赛道底座特性：[`../../benchmark/docs/track_b_fixed_bimanual.md`](../../benchmark/docs/track_b_fixed_bimanual.md)、[`../../benchmark/docs/track_a_mobile_bimanual.md`](../../benchmark/docs/track_a_mobile_bimanual.md)

---

## 3. 核心设计原理与关键避坑

### 3.1 严守 L0 / L1 边界：仿真端不内置 IK
- `benchmark/` 只对外暴露 **L0 原生控制**（`LowLevelAction`：关节目标或末端增量位姿、夹爪开合度、Track A 底盘速度）与真实世界观测（`RealWorldObservation`）。
- **为什么不在仿真端写死 `pick/open` 技能？** ① 保留算法侧自由度（线 3 先做 IK，后续可直接换成 Diffusion Policy / VLA 而不用改仿真端）；② 允许端到端 L0 VLA 模型直接同台参与榜单评测。

### 3.2 纯真实世界感知，零 GT 侧信道泄漏
- `RealWorldObservation` 只提供机载/标准相机 **RGB 图像**（带配置开关可选附带深度图 `depth_images`）、**本体感知**（关节、末端位姿、夹爪开合宽度、力/力矩读数）以及**外显家电面板 UI**（开关灯、缩短后剩余倒计时、报错灯）。
- **禁止**在观测字典里塞入物体语义标签（如 `is_locked`、`is_blocker`、`is_decoy`）或未打开柜子/洗碗机的内部清单。

### 3.3 物理引擎原生结算，GUI 与仿真步进解耦
- 碰撞、门扇扫掠挡道、打滑空转、支撑倾倒、相机遮挡全部交由 Isaac Sim / SAPIEN 原生结算，**不要在仿真适配器里写脱离物理的伪规则阈值**。
- Track A（OmniGibson）从第一天起必须把**GUI 渲染与物理步进彻底解耦**：用配置切换 `headless=True/False`，固定相机离屏渲染分辨率与随机种子，确保本地台式机有头调试的结果能 1:1 无缝迁移至云服务器无头高并发。

### 3.4 异步家电时钟：保持机器人 1:1 真实时间
- 不要做全局物理时间倍速；保持机器人移动与抓放为 1:1 仿真秒，**仅缩短家电内部倒计时周期**（如 `180s / 150s / 120s / 90s`）并同步刷新到 `visible_appliance_ui`。

---

## 4. 分阶段开发目标（M1–M3）

- **M1（接口冻结 + Track B 通路 + Track A 冒烟）**：
  - 落地 `env_interface/` Python 包（`EmbodimentProfile`、`LowLevelAction`、`RealWorldObservation`、`ScoreCurvePoint`）；
  - 搭通 **RoboTwin 2.0** 轻量封装，实现 L0 控制步进、RGB/RGB-D 渲染输出与基础 `PersistentStateMonitor`；
  - 在本地台式机与云端分别跑通 **OmniGibson** 有头/无头最小冒烟脚本，摸清单 episode 耗时与显存占用基线。
- **M2（Track A 状态机与跨赛道一致性）**：
  - 在 OmniGibson 接入轮臂（TIAGo / R1）与家电倒计时/门锁/污渍/湿润混成状态机；
  - 统一两赛道的传感器噪声开关（纯 RGB vs. RGB-D）、固定种子复现性与结构化重置（`reset(seed)`）。
- **M3（高并发稳定与评测集成）**：
  - 支持多进程/多 GPU 无头并发 runner 对接 `eval/`；优化渲染与内存回收，支持长程百步级连续 rollout 无泄漏。

---

## 5. 可量化验收条件（Definition of Done）

1. **零重型依赖契约**：`import env_interface` 在无 Isaac Sim / SAPIEN 的纯 Python 环境下运行通过，核心 dataclass 校验单元测试 **100% 通过**。
2. **Track B 闭环可用性**：通过 `LowLevelAction` 驱动 RoboTwin 2.0 完成基础抓取/放置 50 步无报错，每步均产出符合 schema 的 `RealWorldObservation` 与 `ScoreCurvePoint`。
3. **跨本体一致性**：除 `has_mobile_base` 与 `base_velocity` 外，Track A 与 Track B 的观测、时间字段与里程碑快照结构 **100% 同构**，同一份空载随机策略脚本可无需修改直接跑通两套环境。
4. **云端无头稳定性**：OmniGibson 在云端 `headless=True` 下连续执行 **10 次 `reset() + 200 步`** 无显存持续泄漏或渲染进程崩溃，并输出单 episode 平均耗时与峰值显存报告。
5. **零泄密审计**：通过静态检查确认 `RealWorldObservation` 输出序列化后不包含任何场景内部真值属性名。

---

## 6. 跨组协作接口契约（Day 1–2 契约冻结，随后并行开发）

> **并行节奏说明**：线 1 不需要卡住线 2 和线 3 的启动进度。三组在 **Day 1–2 共同冻结 `env_interface/` 的 dataclass 签名与观测字典结构**后，线 2 即可基于 Mock 数据和原生仿真资产同步开发场景与 `eval/`，线 3 同步构建超图引擎与参考技能包，于 **Day 7–10 在 `B-A` 场景完成首次三线联调**。

| 方向 | 对接对象 | 交付物 / 输入物 |
|---|---|---|
| **向线 2 提供** | 场景与评测组 | 场景加载注册接口、`PersistentStateMonitor` 谓词钩子、标准 L0 回放器（用于回放人类细粒度参考轨迹） |
| **向线 3 提供** | Agent 算法组 | `env_interface` 安装包、Track B / Track A 的标准 `EnvRunner` 交互接口（`reset / step(LowLevelAction)`） |
| **从线 2 接收** | 场景与评测组 | 场景物体资产列表、初始位姿/扰动配置、里程碑客观判定表达式（供 `PersistentStateMonitor` 挂载） |
