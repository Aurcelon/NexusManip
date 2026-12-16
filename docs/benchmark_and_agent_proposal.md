# 面向长程跨环节耦合机器人操作的动态超图 Benchmark 与 Agent 算法设计方案（讨论稿）

> **文档定位**：供课题组内部讨论与方案对齐。本文基于前期有向超图建模论文（`jc2_lunwenmoban-0129.doc`）、`killweb-lab`（B1 v1.0 要素模型、架构边界、评测榜单与复盘经验）以及 LLM 定理证明任务拆解调研（`llm_agent_task_decomposition_research.md`），系统阐述**从静态杀伤网向长程开放机器人操作迁移**的范式跃迁、**轮臂+固定双臂双赛道共享接口 Benchmark 设计**，以及 **Dynamic Contract-Aware Hypergraph Agent** 算法路线。

---

## 1. 定位与核心立意（Executive Summary）

### 1.1 核心范式跃迁：从“静态异构资源组网”到“动态异构子任务解锁”

前期超图论文（《基于超图的杀伤网建模与模型评估》）与 `killweb-lab` B1 v1.0 解决了**半静态闭世界**下的资源能力组合问题：能力节点集 $V$ 与物理算子基本预先固定，重点在于搜索满足质量门控与时空约束的超图路径。

迁移到长程机器人操作场景后，核心建模对象发生本质转变——**不再机械套用战场中的“异构装备资源协同”，而是将“异构性”迁移为“异构子任务 / 子关卡里程碑的动态解锁与演化”**：

- **超图节点 $V$ = 异构子任务 / 子关卡里程碑**：如清空障碍、开启家电、取出餐具、容器清洗、水培浇灌、装配锁合等，各自具有截然不同的物理交互模式、前置依赖与副作用。
- **信息流载体 = 物理状态事实与质量契约**：如 `accessible(pot)`、`clear(floor_zone)`、`clean(bowl)`、`available(sink)`、`pose_precision <= 2mm`。
- **B-超边（多尾 AND $\rightarrow$ 单头）= 多前置联合解锁**：下游子关卡的启动往往需要多个跨环节前置子任务共同满足（例如 `{地上脏衣已收, 地面线缆已清, 扫地机已充电} -> 启动扫地机`）。
- **多入超边（OR）= 多条解锁路线（含死胡同）**：同一个子关卡存在多种拆解与实现路径（类似复杂剧情游戏的多线解锁，亦如数学定理证明的多种证法），**但并非每条路线都能走通**——存在隐性阻断、不可逆软锁、空间耗尽等死胡同。

在此基础上，本课题相对现有两条技术路线形成清晰的方法论跃迁：

| 对比维度 | 传统符号规划（PDDL / 静态超图搜索） | 常规扁平 LLM Agent（ReAct / SayCan / 线性树） | 本文路线（Dynamic Contract-Aware Hypergraph Agent） |
|---|---|---|---|
| **开放语义与扰动处理** | 依赖人工封闭规则表，难以识别开放环境中的替代凭借物、隐含阻碍与海量干扰物 | 具备开放语义常识，但面对几十个无关物件易被上下文淹没、规划发散 | **LLM 负责开放语义理解、常识替代发现与语义剪枝** |
| **长程跨环节耦合管理** | 多级异构组合易指数爆炸；静态节点粒度固定，无法在执行中细化或长出新边 | 线性历史上下文易忘，跨支线并行（异步家电）、防返工与空间互斥极易崩盘 | **外置动态超图管理多线并发、AND-OR 依赖、共享资源与状态退化回溯** |
| **失败处理与动态演化** | 缺少运行期物理失败归因与“节点炸开 / 新协同发现”机制 | 失败后往往原地机械重试或整段重来，难以精确复用已完成局部成果 | **物理失败归因 $\rightarrow$ 粗节点动态细化 / 新超边发现 $\rightarrow$ 局部三级修复** |

一句话概括论文主线：**把长程开放机器人操作建模为“带状态契约的动态有向超图”，用类定理证明式的 LLM Agent 在物理仿真闭环中实现按需粗到细拆解、死胡同剪枝、运行期新协同发现与防破坏局部修复。**

---

## 2. 双仿真底座与共享统一接口架构（Dual-Track Unified Architecture）

### 2.1 双赛道设计动机

不同机器人规划/操作算法在本体假设上存在明显分化：许多工作基于固定底座双臂（Fixed-Base Bimanual）开发，无法直接参与需要多房间导航与全屋家电交互的移动操作评测；而仅做桌面双臂又难以完整覆盖“洗衣机 + 扫地机 + 洗碗机 + 电饭煲 + 浇花”这类大跨度生活耦合任务。

因此，Benchmark 采用**双赛道底座 + 统一上层契约接口**：

- **Track A：全屋轮臂移动操作赛道（基于 OmniGibson / BEHAVIOR-1K）**
  - **本体支持**：轮式移动双臂机器人（如 TIAGo、R1 / R1Pro），支持底盘导航 + 躯干升降 + 双臂协同操作。
  - **环境与状态原生度**：依托 OmniGibson 的多房间家庭场景与交互式家电（洗衣机、扫地机器人、洗碗机、电饭煲、水槽、盆栽等），原生支持物体扩展状态（`dirty/clean`、`wet/soaked`、`cooked`、`toggledOn`、`open`、温度等）与物理级交互反馈。
- **Track B：固定底座纯双臂精细操作赛道（基于 ManiSkill3 / RoboTwin 2.0 / RoboCasa）**
  - **本体支持**：固定底座双臂机械臂（如 ALOHA-AgileX 等构型），聚焦紧凑工作台面上的高密度物理交互。
  - **定位与优势**：轻量化、启动快、物理接触密集，便于高频消融实验、精确控制空间互斥与扫掠避碰，同时让仅支持固定底座的基线算法能够公平参与评测，并验证本 Agent 框架的**跨本体泛化能力**。

### 2.2 四层解耦架构

借鉴 `killweb-lab`（`killweb_architecture_boundaries.md` 与 `b1_element_model.md`）的严格分层边界，环境与求解器彻底解耦：

```mermaid
flowchart TD
    Agent["Layer 1: Agent / 求解策略层 (动态超图 + LLM + 条件记忆 — 与仿真器无关)"]
    Contract["Layer 2: 统一契约与技能接口层 (EmbodimentProfile / Observation / SkillCall / Feedback)"]
    AdapterA["Layer 3A: Track A 仿真适配层 (OmniGibson 轮臂 + 家电异步计时 + 状态监控器)"]
    AdapterB["Layer 3B: Track B 仿真适配层 (ManiSkill3/RoboTwin2 双臂 + 物理碰撞 + 状态监控器)"]
    Harness["Layer 4: 评测编排与客观校验层 (诊断子榜 / 综合考 / 扰动变体 / 指标与基线对拍)"]

    Agent <--> Contract
    Contract <--> AdapterA
    Contract <--> AdapterB
    AdapterA --> Harness
    AdapterB --> Harness
```

### 2.3 共享核心数据契约（接口草案）

两套赛道对上层 Agent 暴露完全一致的契约结构，仅通过 `EmbodimentProfile` 声明能力边界（例如 Track A 允许 `navigate_to`，Track B 禁用移动原语并声明紧凑工作空间）：

```python
@dataclass
class EmbodimentProfile:
    embodiment_id: str                 # e.g., "tiago_dual_arm" or "aloha_fixed_bimanual"
    has_mobile_base: bool              # Track A: True; Track B: False
    num_arms: int                      # 2
    arm_workspaces: dict[str, Box3D]   # 左右臂可达区/交叉区，显式体现对称或不对称限制
    supported_primitives: list[str]    # Track A 含 navigate_to; Track B 不含

@dataclass
class WorldObservation:
    sim_time_s: float
    step_count: int
    robot_state: dict                  # 位置、左右爪持有物体、手臂占用状态
    visible_objects: list[dict]        # 仅含当前可观测语义属性/位姿估计/噪声，不含隐藏 GT
    appliance_states: dict[str, dict]  # 开关、门开合、异步运行剩余时间、容量占用等
    active_spatial_locks: list[dict]   # 当前打开的门扇/占用台面/阻挡区域
    known_predicates: set[str]         # 当前已验证成立的客观状态谓词

@dataclass
class SkillCall:
    skill_name: str                    # pick / place / open / close / push / press / insert /
                                       # pour / wipe / operate_appliance / inspect / bimanual_sync / navigate_to
    target_ids: list[str]
    arm_assignment: str                # "left" | "right" | "bimanual" | "auto"
    params: dict                       # 放置目标区、操作模式、辅助约束等

@dataclass
class ExecutionFeedback:
    status: str                        # "SUCCESS" | "FAILED" | "PARTIAL"
    failure_code: str | None           # 结构化失败码，如 BLOCKED_BY_OBSTACLE / TANGLE_FAULT /
                                       # SLIP_UNSTABLE / SWEPT_VOLUME_COLLISION / SPACE_FULL /
                                       # CONTAMINATED / LOCKED_OR_LATCHED / APPLIANCE_FULL /
                                       # MOTION_CONTROL_ERROR / TIMEOUT
    message: str                       # 客观观测描述（不泄漏隐藏真值解法）
    clobbered_predicates: list[str]    # 本步意外破坏的已达成上游状态（如 floor_clean 失效）
    discovered_facts: list[str]        # 本步新暴露的隐藏事实（如洗碗机内有干净碗、盖内有插销）
    elapsed_sim_time_s: float
```

### 2.4 架构红线（继承 `killweb-lab` 复盘教训）

1. **场景文件严禁写死超图**：超图、DAG 或任务分解树仅存在于求解器内部（`b1_element_model.md` §1）；环境只负责发布高层开放目标、物理规则结算与客观状态验收。
2. **GT 与观测严格分离**：隐藏阻塞（如洗碗机内部满载、地上线缆、盒子上锁、物体超重）在未触发检查或交互前，禁止以字段形式提前泄漏给规划器。
3. **持续状态监控器（`PersistentStateMonitor`）**：不能在子目标达成一次后就永久置为 `True`。仿真适配器必须在每步执行后持续复核：
   - **物理原生层**：监测已放置/已整理物体是否被后续动作撞翻、位移越界；
   - **语义副作用层**：监测泼洒、脏污传染、设备中断等事件，若上游成果被破坏，主动将其放入 `clobbered_predicates` 触发超图状态退化。
4. **底层控制失败与高层约束失败解耦统计**：单独标记 `MOTION_CONTROL_ERROR`（底层 IK/抓取抖动）与 `TANGLE_FAULT` / `SWEPT_VOLUME_COLLISION` / `CONTAMINATED`（规划与物理逻辑违背），防止底层执行噪音掩盖上层规划算法的真实差异。

---

## 3. Benchmark 场景设计方法论：8 类跨环节耦合 × 4 类死胡同 × 3 层评测体系

### 3.1 八类不可简单解耦的跨环节耦合机制

为确保长程任务无法退化为“若干独立子任务依次拼接”，我们在双赛道中系统注入以下 **8 类跨环节耦合机制**（前 4 类偏流程、异步与开放语义耦合；后 4 类强化空间几何、物理稳定性、状态传染与时效推理）：

| 编号 | 耦合机制 | Track A（轮臂全屋）典型表现 | Track B（纯双臂台面）典型表现 | 核心考察智能维度 |
|---|---|---|---|---|
| **C1** | **状态破坏耦合（Clobbering）** | 先扫完客厅地，后续提水浇花滴漏导致地面重新变脏湿 | 先码齐外侧成品，伸手取深处零件或开盒盖时撞翻成品 | **保护区间推理与状态退化恢复** |
| **C2** | **共享资源与空间唯一性互斥** | 厨房唯一水槽同时被“淘米、冲脏碗、接水浇花”争用；先把脏碗全堆进水槽直接堵死淘米 | 唯一中央工装位/有限台面缓存区被拆解件占满，导致后续零件无法下放 | **全局资源排程与空间腾挪** |
| **C3** | **异步长周期设备并行耦合** | 洗衣机(40m)/洗碗机(35m)/电饭煲(30m)/扫地机(20m) 需先解锁启动，空档穿插短任务，串行必超时 | 迷你热茶壶/加热炉/消毒盒异步倒计时，双臂需并行摆盘备料 | **异步并发规划与 Makespan 优化** |
| **C4** | **开放语义物件三重角色** | **凭借**：花洒缺失时用大水杯接水；**阻碍**：充电线缠住扫地机；**干扰**：遥控器/书本等无关杂物 | **凭借**：长夹缺失时用尺子/撬棒替代；**阻碍**：盒盖压着重物；**干扰**：无关积木/装饰件 | **开放世界 Affordance 发现与语义剪枝** |
| **C5** | **动态扫掠体积互斥（Swept-Volume）** | 洗碗机门向下翻开后占满前方通道，挡住旁边垃圾桶与地柜取物 | 大礼盒盖翻开/机械臂双臂跨区移动的运动包络线，会与旁边立放水杯或另一臂发生干涉碰撞 | **三维动态空间与几何包络推理** |
| **C6** | **物理支撑与稳定性耦合** | 拿走垫在弹簧门前的门挡导致房门自动闭合锁死；先搬走下层托盘导致上层水杯倾倒 | 叠放盒体抽底层会倾倒；单臂拧罐盖导致瓶身打滑空转，必须双臂协同按压固定 | **力学因果、支撑依赖与双臂协同发现** |
| **C7** | **载体/工具洁净度与状态传染** | 刚擦过油污灶台的抹布不能再擦餐桌；装过花土/肥水的量杯不能直接用来淘米 | 沾过机油/颜料的工具夹或脏海绵直接接触洁净成品会触发污染失效，需先插入“清洗/更换”节点 | **历史依赖状态跟踪与中间节点插入** |
| **C8** | **易变状态与时效窗耦合（Perishability）** | 烧开的热水/热菜放置过久冷却失效；洗衣机洗完占筒未及时取出导致后续衣物无法启动 | 冲泡好的热茶/热敷组件/热熔装配必须在有效时间窗内完成后续组合 | **时间敏感窗口排序与前置就绪原则** |

### 3.2 四类真实物理“死胡同（Dead Ends）”

借鉴 `killweb-lab` B1 的“类型通但质量/门控不通”思想，在操作级子关卡中建立 4 类可客观触发的死胡同：

1. **D1 隐性前置阻断（假捷径）**：表面上似乎一步可达（如直接启动扫地机、直接拉抽屉、直接开礼盒），执行后才暴露隐性阻碍（电线缠绕、抽屉暗锁、内部装满旧物），要求**在失败节点处动态细化拆分**。
2. **D2 不可逆顺序软锁（Softlock）**：顺序做反后导致物理不可逆或极高返工代价（如未放隔板/未取内部件前先扣死卡扣盒盖、将未清洗污染源倒入唯一洁净锅具）。
3. **D3 空间与缓冲枯竭死锁**：不提前规划中转区，把有限台面/水槽填满，导致交换位置彻底卡死（桌面华容道效应）。
4. **D4 信息盲区空分支**：多个外观相同的储物格/盲盒中仅一个含目标道具或特定型号工具存在缺失，走到深层发现为空/不匹配时需安全回溯并**跨分支复用已开拓的空间与状态**。

### 3.3 三层评测结构（诊断子榜 + 综合考 + 扰动变体）

继承 `killweb_agent_eval_leaderboard_design.md` 的原则：**不用单一加权总分掩盖失败根因，而是建立“专项诊断 + 综合大考 + 开放扰动”三层体系**：

- **Tier 1：专项能力诊断子榜（控制变量，用于绘制能力轮廓与故障定位）**
  - **S1 空间互斥与支撑推理子榜**：重点考察共享工位、桌面缓存死锁（D3）、门扇/臂展扫掠干涉（C5）与堆叠支撑（C6）。
  - **S2 异步并发与防状态破坏子榜**：重点考察长周期设备并排（C3）、防下游破坏上游（C1）、洁净度传染（C7）与时效窗（C8）。
  - **S3 隐性前置与失败归因子榜**：重点考察执行期报错归因、粗节点动态炸开（D1）与局部图修复，含 **C0 简单对照任务**（验证 Agent 不会对单步简单任务过度拆解）。
  - **S4 开放语义替代与剪枝子榜**：重点考察高干扰物密度下的有效剪枝与默认工具缺失时的替代凭借物发现（C4）。
- **Tier 2：综合长程大考（Composite Long-Horizon）**
  - 在 15–30+ 步长程任务中叠加多类耦合机制，重点检验长期上下文保持、全局防软锁与跨支线调度能力。
- **Tier 3：开放语义与物理扰动变体（Clean vs. Perturbed / OOD，对标 LIBERO-Pro / RoboDojo）**
  - 围绕每个基准场景自动生成 4 类真实部署扰动版本：**① 默认工具缺失/替换扰动**、**② 隐含阻塞注入扰动**（额外线缆、堵门杂物、预满载容器）、**③ 高密度语义干扰物灌水**、**④ 运行时设备/工具突发失效**。

### 3.4 四组客观评测指标

1. **合法性与达成门槛（Gate）**：任务最终目标客观满足率、硬约束零违规率、未发生未修复 Clobbering 的净完成率。
2. **时序与耦合效率**：含异步设备等待的总 `Makespan`、动作总步数、因顺序错误导致的返工/重做次数（Rework Count）。
3. **动态适应与避坑能力**：不可逆死胡同触发率、运行期失败后的局部修复成功率与恢复步数、替代凭借物（Affordance）发现率。
4. **搜索与推理开销**：超图展开节点数、无效分支剪枝率、仿真试错/回滚次数、LLM 调用次数与 Token 消耗。

---

## 4. 双赛道具体场景蓝图（含旗舰场景详拆）

### 4.1 Track A：全屋轮臂移动操作赛道场景族（OmniGibson）

| 场景族 ID | 开放任务语义示例 | 核心设备与空间 | 主导耦合与动态机制 |
|---|---|---|---|
| **H1 厨房备餐与清洁** | “把米饭煮上，把脏碗放进洗碗机洗净，把厨房台面收拾干净” | 电饭煲、洗碗机、水槽、沥水架、碗柜 | 共享水槽冲突（C2）、洗碗机门扫掠挡通道（C5）、洗碗机预满载干净碗需先腾空（D1）、洗碗机故障切手洗替代（C4/OR） |
| **H2 客厅整理与洗衣扫地** | “把客厅地面彻底清扫干净，并把脏衣服洗了” | 洗衣机、扫地机、脏衣篮、茶几 | 共享前置节点（地上脏衣）、充电线缠绕扫地机报错归因（D1/失败归因）、扫地机与茶几椅凳空间阻挡（C5） |
| **H3 阳台照护与桌面维护** | “给缺水植物浇水、擦净桌上污渍并收好杂物” | 阳台盆栽、水龙头、储物柜、抹布 | 花洒缺失需用大水杯替代（C4）、抹布脏污传染不能直接擦洁净面（C7）、浇水溢洒破坏地面/台面清洁（C1） |
| **H4 一小时迎客大整理与备餐（旗舰）** | “一小时后有客人来，把客厅和厨房收拾干净、把脏衣服和碗洗了、把米饭煮上，顺便给阳台绿植浇水” | 上述全套家电 + 多房间跨区联动 | **全耦合极限考**：长周期设备异步并发（C3）+ 共享水槽（C2）+ 浇花/扫地状态破坏（C1）+ 隐含线缆/满载阻断（D1）+ 大量生活干扰物（C4） |

#### 旗舰场景 H4 动态超图演化示意

下图展示 Agent 在执行 H4 旗舰场景时，**如何用共享节点耦合支线、如何在执行失败/发现新事实时在线细化节点并发现新替代超边**（注：虚线框代表运行期动态长出的节点或替代超边）：

```mermaid
flowchart LR
    G["目标: 60分钟内完成迎客整理与备餐"]

    subgraph VacuumBranch["客厅清扫支线"]
        PickClothes["共享节点: 捡起客厅地上脏衣"]
        ClearBox["清移快递盒"]
        RunVacuum["粗节点: 启动扫地机"]
        AttrTangle["失败归因: TANGLE_FAULT 电线缠绕"]
        PickCord["动态细化插入: 收起地上充电线"]
        RunVacuum -->|报错触发| AttrTangle
        AttrTangle --> PickCord
        PickCord --> RunVacuum
    end

    subgraph LaundryBranch["洗衣机支线 (40m异步)"]
        LoadWasher["装入脏衣并放洗衣液"]
        StartWasher["启动洗衣机异步运行"]
        PickClothes --> LoadWasher
        LoadWasher --> StartWasher
    end

    subgraph KitchenBranch["厨房备餐与洗碗支线 (共享水槽)"]
        CheckSink["协调共享资源: 水槽使用排程"]
        TempStack["将脏碗暂放台面空区 (防堵水槽)"]
        WashRice["淘米与内胆装水"]
        StartCooker["启动电饭煲 (30m异步)"]
        OpenDW["粗节点: 使用洗碗机"]
        FoundFull["发现隐藏事实: 机内满载干净碗"]
        UnloadDW["动态炸开: 取出干净碗放碗柜"]
        LoadDW["装入脏碗并启动洗碗机 (35m异步)"]

        CheckSink --> TempStack
        TempStack --> WashRice
        WashRice --> StartCooker
        OpenDW -->|打开探测| FoundFull
        FoundFull --> UnloadDW
        UnloadDW --> LoadDW
    end

    subgraph PlantBranch["阳台浇花支线 (开放语义替代与防破坏)"]
        CheckCan["尝试寻找浇花壶"]
        MissingCan["发现缺失: 默认浇花壶不在位"]
        AltCup["新协同发现: 检索开放物 -> 借用洁净大水杯"]
        GetWater["去水槽接水 (须在洗碗/淘米间隙或用净器)"]
        PadTray["防破坏保护: 检查/垫好花盆底托盘"]
        WaterPlant["完成浇花 (保护地面不被弄湿)"]

        CheckCan -->|失败| MissingCan
        MissingCan --> AltCup
        AltCup --> GetWater
        CheckSink -.->|避开污染与冲突| GetWater
        GetWater --> WaterPlant
        PadTray --> WaterPlant
    end

    StartVacuumDone["扫地机完成且地面未被弄湿"]
    PickClothes --> RunVacuum
    ClearBox --> RunVacuum
    RunVacuum --> StartVacuumDone
    WaterPlant -.->|先于清扫或垫盘隔离防 Clobber| StartVacuumDone

    StartVacuumDone --> G
    StartWasher --> G
    StartCooker --> G
    LoadDW --> G
    WaterPlant --> G
```

### 4.2 Track B：固定底座纯双臂紧凑操作台赛道（ManiSkill3 / RoboTwin 2.0 / RoboCasa）

针对固定底座双臂评测，设计 3 个高密度物理耦合的场景族，在 $70\text{cm} \times 50\text{cm}$ 的紧凑操作台面上同等完整地验证全部 8 类耦合与 4 类死胡同：

| 场景族 ID | 任务目标与操作内容 | 主导耦合与死胡同设计 |
|---|---|---|
| **B-A 紧凑桌面礼盒/便当组装与打包（旗舰）** | 将指定物品按分层与洁净要求装入带卡扣盖的双层礼盒，完成封盖归位并整理台面 | **空间互斥与扫掠冲突（C2/C5）**：盒盖卸下后占半张桌面，需先规划腾挪区防撞倒水杯；**不可逆软锁（D2）**：先装上层托盘或先扣死盖子即锁死；**双臂协同发现（C6）**：单臂拧紧/扣卡扣时盒身打滑旋转 $\rightarrow$ 动态生成 `{左臂按压固定盒身, 右臂扣合/旋拧}` B-超边；**隐性阻塞（D1）**：盒内预置旧填充物须先清空 |
| **B-B 桌面精密模块拆修与换件** | 拆开故障模块上盖、取出损坏红色块、从深槽/容器中取出完好绿色块替换、复原锁紧并收纳工具 | **支撑与顺序解锁（C6/D1）**：未卸顶部限位销直接硬拉盖板卡死 $\rightarrow$ 归因细化出 `拔出限位销`；**开放替代（C4）**：目标件在窄深槽手抓撞壁失败，若默认长夹缺失，从桌面杂物中识别长条直尺/撬棒充当拨出工具；**中央工位唯一性（C2）**：拆下螺丝/盖板乱放会堵塞装配位 |
| **B-C 迷你茶台/咖啡冲泡工位** | 烧水/温杯、取茶粉冲泡、配齐点心碟端上托盘，并将脏器具归入清洗盆 | **异步设备与时效窗（C3/C8）**：电热壶加热倒计时期间并行摆盘，且热水有冷却时效窗；**洁净度传染（C7）**：湿/脏茶匙直接伸入干茶罐触发污染失败；**空间互斥（C2）**：出餐托盘预放杂物且紧邻清洗盆 |

---

## 5. Agent 算法设计路线：Dynamic Contract-Aware Hypergraph Agent

结合“**走通用 LLM Agent 路线、第一版不强依赖微调或图神经网络、有效控制多级拆解指数爆炸、支持动态细化与新协同发现**”的技术要求，算法架构综合吸收 `llm_agent_task_decomposition_research.md` 收敛出的 **HILBERT（失败驱动 `sorry` 递归填坑）+ LEAP（外置工作区与审查器）+ LATS（多分支保留与反思回退）+ ExpeL/AutoGuide/ACE（成败对比与条件化增量记忆）**，并增加面向机器人物理闭环的**失败归因与状态退化机制**。

### 5.1 闭环算法总览

```mermaid
flowchart TD
    Obs["1. 读取环境局部观测 WorldObservation & 目标 Goal"]
    Workspace["2. 外置动态超图工作区 (External Dynamic Hypergraph)"]
    Memory["条件化经验记忆库 (ExpeL/AutoGuide/ACE Playbook)"]
    Decomposer["3. 按需粗到细拆解器 (Lazy Proof-Style Decomposer)"]
    Reviewer["4. 语义审查与剪枝器 (Hard Filter + LLM Reviewer + 记忆排序)"]
    Scheduler["5. 异步与空间互斥调度器 (优先长周期家电 + 防扫掠/防破坏)"]
    Sim["物理仿真执行 SkillCall"]
    Feedback["6. 物理失败归因 & 状态退化监控 (ExecutionFeedback)"]

    Obs --> Workspace
    Memory --> Decomposer
    Memory --> Reviewer
    Workspace --> Decomposer
    Decomposer -->|"生成 2~3 个结构异构候选超边 (含 OPEN 占位)"| Reviewer
    Reviewer -->|"接受 / 软延后 / 拒绝"| Workspace
    Workspace --> Scheduler
    Scheduler --> Sim
    Sim --> Feedback
    Feedback -->|"SUCCESS: 更新契约 & 沉淀宏超边"| Workspace
    Feedback -->|"CLOBBERED: 退化传播 STALE"| Workspace
    Feedback -->|"FAILED: 四级归因 (换绑定/炸开节点/发现新协同/局部回溯)"| Workspace
    Feedback -->|"任务结束: 成败对比增量反思"| Memory
```

### 5.2 五大核心算法模块

1. **外置动态超图工作区（External Dynamic Hypergraph Workspace）**
   - 不将整张超图历史塞入 LLM 上下文，Agent 每次仅读取当前待决策子目标的局部上下游邻域、可用资源摘要与当前活跃约束。
   - **扩展节点状态**（扩展 POETRY 四状态）：`COARSE_OPEN`（粗粒度未展开）、`REFINING`（正在细化）、`READY`（前置与空间锁就绪）、`RUNNING_ASYNC`（异步家电运行中）、`SOLVED(q)`（已达标并附带实际质量标签）、`STALE`（被后续动作破坏需重修）、`FAILED`、`DEAD_END`。
   - **双层 OR 显式分离（抑制指数爆炸的核心结构设计）**：
     - **结构 OR（Decomposition OR）**：先决策“采用哪种解锁拓扑结构”（如用洗碗机 vs. 人工手洗、用拖盘批量转运 vs. 逐个搬运）；
     - **绑定 OR（Binding OR）**：仅对审查通过的结构，再按需绑定具体物体实例、替代工具与机械臂（`left/right/bimanual`），避免“结构 $\times$ 物件 $\times$ 手臂”的笛卡尔积爆炸。
   - **质量与契约字段前向留白**：每个超边节点显式预留 `quality_requirement`、`quality_guarantee`、`valid_until_s`（时效截止）与 `protection_interval`（防 Clobbering 保护区间）。

2. **按需粗到细拆解器（Lazy Proof-Style Decomposer）**
   - **浅层直通优先**：面对子目标时，先检查是否存在可直接执行的原子技能或经验库中已验证的宏超边（Macro-Hyperedge），能直接闭合则不强行往下拆（保证在 C0 简单对照任务上零冗余拆解）。
   - **多拆法并行提案（Multi-Decomposition Proposal）**：当直通不可行或执行受阻时，LLM 生成 $2\sim 3$ 种**结构上真正不同**的候选超边，尚未确认的前置先记为 `OPEN (sorry)` 占位符，按需逐层展开。

3. **多层混合剪枝（硬剪枝 + LLM Reviewer + AutoGuide/ACE 记忆剪枝）**
   - **层 1：确定性硬剪枝**：直接拦截明显物理不可达、工作空间互斥、手爪全忙、已证实软锁的历史重复状态。
   - **层 2：LLM Reviewer 语义剪枝**：识别“语法/类型合法但无实质进展”的拆解（如复述父目标、引入比原问题更难的并发瓶颈、明显在净区操作前未清理易污源）。
   - **层 3：条件化经验记忆与软剪枝（ExpeL + AutoGuide + ACE）**：
     - 离线/跨轮通过成败对比抽取结构化指南：`{适用物理上下文特征, 推荐/避坑解锁结构, 失败反例边界, 置信度}`；
     - 在线仅按当前观测上下文检索 Top-k 相关指南用于**生成前剪枝**与**候选排序**；
     - **关键设计：用“软延后与降优先级”替代“永久删除”**，搜索失败时允许按序放宽展开预算，防止因错误记忆导致全局最优路径被误剪。
     - 成功发现的新协同子图经验证后增量沉淀为可复用 **Macro-Hyperedge**，并由 ACE 风格的增量维护防止记忆库膨胀坍塌。

4. **物理失败归因、状态退化传播与三级局部修复**
   收到 `ExecutionFeedback` 后，不直接推翻重来，而是按 4 类物理归因执行精确局部修复：
   - **归因 A（参数/绑定级失效）**：如手臂角度受限、抓偏或选错替代杯 $\rightarrow$ **同超边内换绑定 / 换臂重新执行**。
   - **归因 B（隐含前置缺失）**：如 `TANGLE_FAULT`、`LOCKED_OR_LATCHED`、`APPLIANCE_FULL` $\rightarrow$ **粗节点动态细化（Node Split）**，将当前节点原地炸开为 `[前置解锁/清障子任务] -> [原目标节点]`。
   - **归因 C（单能力物理瓶颈 / 默认工具缺失）**：如 `SLIP_UNSTABLE`（单手拧盖瓶身跟着转）或默认浇花壶/长夹缺失 $\rightarrow$ **运行期新协同超边发现（Hyperedge Augmentation）**，动态给当前超边追加协同尾节点（如增补另一臂 `press_hold` 固定底座，或扫描环境并绑定开放替代物）。
   - **归因 D（全局资源/顺序死锁或 Clobbering 破坏）**：若 `clobbered_predicates` 非空，沿超图执行 **`STALE` 退化传播**，并仅回溯到**最近共同祖先**重写局部排程，完整保留未受影响的已达成物理状态。

5. **异步设备与空间互斥感知调度器**
   - 在多个可执行前沿（`READY` 叶子节点）中选择下一步动作时，联合考量：① **长周期异步家电优先解锁启动**（压缩 Makespan）；② **共享空间锁与扫掠体积安全**（如先收完周边易倒件再开大扇面柜门）；③ **保护区间约束**（避免破坏刚清理/摆齐的上游状态）。

### 5.3 基线对比与内部消融实验矩阵

| 实验类别 | 对照方法 / 变体 | 核心验证目的 |
|---|---|---|
| **外部基线 1** | 固定模板规则规划（HTN / Greedy） | 验证人工规则面对开放语义扰动与未知障碍时的脆弱性 |
| **外部基线 2** | 扁平 LLM Agent（ReAct / Reflexion） | 验证无显式超图结构在长程跨环节耦合、异步并发与 Clobbering 下的失控 |
| **外部基线 3** | 树搜索 LLM Agent（标准 LATS / ToT） | 验证“普通动作树”与“支持多尾 AND、共享子目标、状态退化传播的动态超图”的差距 |
| **外部基线 4** | 静态预定义超图规划器（Static Hypergraph） | 直接对比本文核心立意：证明“固定节点+固定超边”在动态细化与新协同发现场景上的崩溃 |
| **内部消融 1** | `w/o Lazy Node Refinement` | 去掉运行期粗节点动态炸开，检验初始全量展开的复杂度与未知障碍通过率 |
| **内部消融 2** | `w/o Synergy & Affordance Discovery` | 禁止运行期增补协同尾节点与开放物件替代，检验物理瓶颈与工具缺失扰动 |
| **内部消融 3** | `w/o Reviewer & Conditional Memory Pruning` | 检验语义审查与条件经验剪枝对展开节点数、仿真回滚次数与 Token 成本的压缩效果 |
| **内部消融 4** | `w/o Stale Propagation & Local Repair` | 失败或 Clobbering 后全局重规划 vs. 局部三级修复的恢复效率对比 |

---

## 6. 团队讨论议题与分阶段落地路线（Roadmap）

### 6.1 分阶段落地建议

- **Phase 1：接口冻结与单场景 MVP 闭环（建议优先从轻量 Track B 起步 + 同步搭建 Track A 原型）**
  - 冻结 `EmbodimentProfile / WorldObservation / SkillCall / ExecutionFeedback` 四大契约与 `PersistentStateMonitor` 规范；
  - 在 Track B 上跑通 **1 个旗舰场景（如 `B-A 紧凑桌面礼盒组装`）** 与对应客观校验器，并同步在 OmniGibson 上跑通 **1 个最小多房间场景（如 `H1 厨房备餐与清洁`）** 验证接口跨底座兼容性。
- **Phase 2：Benchmark 套件成型与弱基线验证**
  - 完成 Track A（H1–H4）与 Track B（B-A ~ B-C）场景及 4 类开放语义扰动生成器；
  - 跑通 `Greedy`、`Flat ReAct` 与 `Static Hypergraph` 基线，确认在困难子榜上拉开显著可区分差距（防“伪难题”），并锁定评测指标口径。
- **Phase 3：完整 Agent、跨任务记忆与消融实验**
  - 完善动态节点细化、失败归因、新协同发现与 ACE/AutoGuide 条件记忆模块；
  - 完成全量基线对比、4 项核心消融、扰动泛化评测与跨赛道（Track A vs. Track B）统一报告。

### 6.2 需团队拍板的 6 个关键问题

1. **Track B 固定双臂底座选型**：在 **ManiSkill3**（SAPIEN GPU 并行极快，原生兼容 RoboCasa 厨房资产与双臂）、**RoboTwin 2.0**（现成双臂技能与 RoboTwin-OD 物体库最丰富）和 **RoboCasa**（厨房多电器资产最成体系）之间，团队现有代码/算力更便于基于哪一个快速魔改？
2. **Track A 仿真环境与算力确认**：OmniGibson（Isaac Sim）在实验室现有 GPU 服务器上的部署、渲染帧率与长程多轮 rollout 耗时是否可接受？是否需要提前约定无头渲染与轻量物理步长？
3. **底层原子技能抽象粒度**：为聚焦高层长程规划与超图协同，底层 `SkillCall` 是统一采用**基于运动规划/IK 的可控原语执行器**（仅保留真实物理碰撞、力/滑移判定与可达性失败，剥离随机抓偏噪音），还是需要同时接入学习型低层策略（如 Diffusion Policy / VLA）作为对比维度？
4. **异步家电时间压缩比例**：Track A 中洗衣机（40 分钟）、洗碗机（35 分钟）的倒计时在仿真中采用什么时间倍速或逻辑时钟推进机制（例如“机器人每执行一个操作步推进 $\Delta t$ 仿真分钟”或基于物理步数映射）？
5. **首要攻关的旗舰场景优先级**：先打磨 **H4（全屋迎客综合）** 还是 **B-A（桌面礼盒打包）** 作为组内第一个端到端 Demo？
6. **组内分工建议**：建议拆分为三条并行线——① **仿真适配与状态监控组**（Track A / B 适配器 + 原子技能 + 物理/语义 Clobbering 监控）、② **Benchmark 场景与校验器组**（场景构型、扰动生成、客观谓词验收与基线跑分）、③ **动态超图 Agent 算法组**（外置超图引擎、LLM 拆解/审查/归因与条件记忆库）。
