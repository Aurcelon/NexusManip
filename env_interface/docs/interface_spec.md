# 共享环境接口与真实世界观测契约规范

本规范定义 `benchmark`（Track A / Track B）向 `agent` 暴露的统一接口，确保**同一套 Agent 代码无需修改核心逻辑即可接入轮臂与固定双臂两类本体**，并严格贯彻**真实物理世界感知边界**。

---

## 1. 感知边界与真实世界观测原则

为贴合真实机器人部署环境，环境**禁止向 Agent 泄漏特权真值字段**（如物体的隐藏 `is_locked`、`is_blocker`、`is_decoy` 标签，或未打开柜子/洗碗机内部的清单）：

1. **纯视觉主感知**：每个观测步提供机器人机载视角（如头部/腕部相机）及场景标准相机的 **RGB 图像**；支持通过配置开关选择是否开启 **深度图（RGB-D）**。
2. **本体感知（Proprioception）**：提供真实机器人可获取的自身状态——底盘/关节/末端位姿、左右夹爪开合与持物状态、末端力/力矩传感反馈（用于感知卡死、超重或滑动）。
3. **外显交互反馈**：对于具备屏幕/指示灯的家电，仅暴露其面板外显状态（如剩余倒计时、运行中/空闲/报错代码）。
4. **主动探查获取未知信息**：箱内是否有填充物、洗碗机是否满载、抽屉是否上锁、杯子是否破损/有污渍，均须机器人通过靠近观察、打开或触碰操作（如 `inspect` / `open` / `pick`）后，从新的视觉画面与执行反馈中自行获知。

---

## 2. L0/L1 分层数据结构契约

为同时兼容**端到端 L0 策略（如 VLA）**与**分层 L1+Agent 架构（如动态超图 + IK 技能执行器）**，接口按 L0（环境硬边界）与 L1（Agent 侧可插拔技能层）清晰切分：

- **L0 环境硬接口（`benchmark` 唯一强制暴露层）**：接收 `LowLevelAction`（关节角/末端增量位姿、夹爪开合、Track A 底盘速度），输出 `RealWorldObservation`；所有参赛算法（含端到端 VLA）均须且仅能通过 L0 与仿真交互。
- **L1 技能层参考契约（位于 `agent` 侧，官方提供可选参考技能包，允许自造轮子）**：将高层 `SkillCall` 翻译为一系列 `LowLevelAction`，并返回弱参考 `ExecutionFeedback`。高层规划算法既可直接复用官方零特权 IK 参考包保证公平 PK，也可自行编写更强的 L1 技能控制器或完全跳过 L1 直连 L0。

```python
@dataclass
class EmbodimentProfile:
    """声明机器人本体几何与 L0 控制能力，区分 Track A 与 Track B"""
    embodiment_id: str                 # 如 "tiago_wheeled_bimanual" | "aloha_fixed_bimanual"
    has_mobile_base: bool              # Track A: True; Track B: False
    num_arms: int                      # 2
    arm_workspaces: dict[str, dict]    # 左右臂各自可达包络与双臂交叉工作区
    control_modes: list[str]           # 支持的 L0 控制模式，如 ["ee_pose", "joint_pos", "gripper", "base_vel"]

@dataclass
class LowLevelAction:
    """L0 原生控制指令（benchmark 唯一消费的控制接口）"""
    arm_targets: dict[str, Any]        # 左右臂目标末端位姿或关节目标
    gripper_targets: dict[str, float]  # 左右夹爪开合度
    base_velocity: list[float] | None  # 仅 Track A 使用；Track B 必须为 None

@dataclass
class RealWorldObservation:
    """严格对齐真实传感器的观测包（不含任何 GT 隐藏标签）"""
    sim_time_s: float                  # 当前仿真累计时间（1:1 真实物理秒）
    step_count: int                    # 已执行交互步数
    rgb_images: dict[str, Any]         # 视角名 -> RGB 图像（如 head_rgb, left_wrist_rgb, right_wrist_rgb）
    depth_images: dict[str, Any] | None  # 可选深度图；关闭纯视觉模式时为 None
    proprioception: dict[str, Any]     # 底盘位姿、关节角、末端位姿、夹爪开合宽度、力/触觉读数
    visible_appliance_ui: dict[str, dict]  # 仅含当前视野/外显面板可见的开关、缩短后剩余倒计时与报警灯

@dataclass
class SkillCall:
    """Agent 侧 L1 可插拔技能执行器（如 IK / 运动规划）消费的语义指令"""
    skill_name: str                    # pick / place / open / close / push / press / insert /
                                       # pour / wipe / operate_appliance / inspect /
                                       # bimanual_sync / wait / navigate_to(仅 Track A)
    target_spec: dict[str, Any]        # 视觉定位坐标/掩码或目标局部描述（不依赖特权语义标签）
    arm_assignment: str                # "left" | "right" | "bimanual" | "auto"
    params: dict[str, Any]             # 放置区、操作方向、配合动作等参数

@dataclass
class ExecutionFeedback:
    """L1 技能执行器返回的局部执行报告（仅作弱参考信号，允许误判/漏判）"""
    status: str                        # "SUCCESS" | "FAILED" | "PARTIAL"（局部运动结果，不等同物理真达成）
    failure_signal: str | None         # 由接触力、IK 或面板报警观察到的参考信号（见 §3）
    message: str                       # 客观过程日志（不暗示高层解法）
    proprioceptive_events: list[str]   # 执行期间捕捉到的力/触觉事件（如撞击、打滑、力矩超限）
    elapsed_sim_time_s: float          # 本次技能消耗的真实物理时间

@dataclass
class ScoreCurvePoint:
    """供 eval 层记录里程碑得分曲线的快照（不暴露给 Agent 决策）"""
    step_count: int
    sim_time_s: float
    total_score: float                 # 当前所有子任务/里程碑有效得分之和
    milestone_states: dict[str, bool]  # 各客观里程碑当前的实时成立状态
    regressed_milestones: list[str]    # 本步因下游破坏上游而从 True 跌回 False 的里程碑
```

---

## 3. 执行反馈参考信号与“弱参考”约定

`ExecutionFeedback.status` 与 `failure_signal` **仅作为参考信号而非绝对真值**：实际仿真与物理中常出现“IK 轨迹走完、夹爪闭合后返回 `SUCCESS`，但物体因打滑其实抓空或顺带蹭倒旁侧物品”的误判。因此：

1. 上层 Agent **不得仅凭 `status == "SUCCESS"` 判定子任务完成**，必须结合执行前后的 `RealWorldObservation`（视觉变化 + 夹爪开合宽度/力矩 + 家电面板）做**交叉验证**。
2. 常见参考信号分类：
   - **机械接触与力学类**：`COLLISION_OBSTRUCTED`（路径受阻）、`SLIP_OR_SPIN`（受力打滑/空转）、`EXCESSIVE_RESISTANCE`（硬阻力或卡扣锁死）、`UNSTABLE_SUPPORT`（支撑失稳）；
   - **工作空间与运动学类**：`IK_UNREACHABLE`（超出臂展或奇异）、`GRIPPER_OCCUPIED`（手臂已持物）；
   - **设备外显报错类**：`APPLIANCE_JAMMED`（滚刷卡停等外显报错）、`APPLIANCE_NOT_READY`（门未关严或内胆未装）；
   - **底层执行波动类**：`MOTION_CONTROL_ERROR`（底层运动规划或抓取自身异常，供评测与规划失败解耦统计）。

---

## 4. 拓展预留：传感器/设备误报（Future Extension）

第一版（v1）默认底层本体传感器读数与家电外显报警灯**忠实反映物理状态**（误判仅来自 L1 技能执行器对动作结果的高层判断偏差）。后续拓展可将**硬件级噪声、传感器漂移或设备故障误报**纳入评测，重点考察 Agent 在相互矛盾的多模态反馈下进行鲁棒交叉验证的能力。
