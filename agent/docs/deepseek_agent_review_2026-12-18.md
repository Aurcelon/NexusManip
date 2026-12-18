# DeepSeek 审核与调研结果：Agent 线方案可行性、漏洞与相似文献

> **文档性质**：独立设计审核与文献查重记录，由 DeepSeek 于 2026-12-18 生成，供 NexusManip 团队讨论与后续修订使用；**不是已冻结的团队结论**。
>
> **审核范围**：`agent/` 三份设计/调研文档，以及 `env_interface/`、`benchmark/`、`eval/` 中的相关契约与场景/评测设计。
>
> **证据边界**：当前主分支只有 Markdown 文档与配置，没有可运行代码、场景资产或实验记录；以下按“设计提案审核”处理，不把设计稿当作已实现系统。外部文献均以 arXiv、ACL Anthology、会议页或官方项目页为准；我未修改其他仓库文件。

---

## 0. 摘要与总评

**一句话结论：方向有价值，但现稿是“高目标研究提案”，不是可按 M1–M3 直接开工的工程方案。** 建议先把首个可交付版本收缩为 **Track B `B-A` + `C0`**，用 2 周证据冲刺验证四个前提：L1 能否稳定完成关键接触、核验是否可信、300s 是否真能排下、强基线是否真能被打败；再决定是否扩展双赛道、跨局记忆和在线排程优化。

| 维度 | 判断 | 说明 |
|---|---|---|
| 研究价值 | **高** | 物理非单调破坏、异步家电、空间/资源耦合、开放替代物，都是长程操作的真问题 |
| 新颖性 | **中 → 低（需重定位）** | 2026 年 9–12 月已有多篇工作直接占位“契约 + 图验证 + 局部修复”；现稿的贡献句过宽 |
| 算法可行性 | **中** | 补齐接口后 `B-A` 最小闭环可做；3D 保护、跨 L1 过程监控、远程家电事件、在线超通路“最优”按现契约不可验证 |
| 基准/物理可行性 | **中低；Track A 低** | 大量关键现象依赖脚本/状态机而非默认物理；OmniGibson 全屋成本高；300s 预算未实测 |
| 评测可证伪性 | **低** | 基线、时钟、停止条件、AUC、归因准确率、`C0`、统计口径均未闭合 |
| 进度可行性 | **低** | 目前只有文档，尚无原型；`M1` 同时塞入 L1 技能包、闭环和 `B-A` 联调，关键路径过长 |

**应保留的优点**：`B-A` 的“开盒见旧泡沫 → 节点细化；单臂打滑假成功 → 发现双臂协同”是很好的旗舰 demo；双赛道、里程碑曲线、反支配检查也是正确的 benchmark 直觉。主要问题在**契约、证据链和范围**，不在“想法”。

---

## 1. 可行性分析

### 1.1 五项 P0 阻塞

#### P0-1 感知—动作—监控契约撑不起方案

- **3D 锚点没有来源。** 观测只有 RGB、可选 depth、本体和可见 UI（[`interface_spec.md`](../../env_interface/docs/interface_spec.md#L42-L50)），没有相机内外参、坐标帧、深度对齐、实体表、位姿或 bbox；但方案要求 `{entity_ids, 3d_zone_bbox}` 做“0 Token 几何初筛”、Keep-Out、抓取部位修正和按实体合并（[`agent_architecture_discussion_draft.md`](agent_architecture_discussion_draft.md#L49-L53)、[L116](agent_architecture_discussion_draft.md#L116)、[L174-L177](agent_architecture_discussion_draft.md#L174-L177)）。`agent/` 下也没有 perception 模块的职责与归属（[`agent/README.md`](../README.md#L10-L16)）。**当前“纯视觉”原则与“确定性 3D 几何守卫”是冲突的**：要么增加 RGB-D + 相机标定 + 实体跟踪/分割的正式感知层，要么明确哪些能力在纯 RGB 下关闭。
- **L1 运行时契约缺失。** `LowLevelAction` 只有关节/末端目标、夹爪和底盘速度（[`interface_spec.md`](../../env_interface/docs/interface_spec.md#L35-L41)），但方案要求 50Hz 力/力矩、`phase_tag`、早停、安全退刀、5N 限力微探针、Keep-Out 注入和“抓空 0mm”（[`agent_architecture_discussion_draft.md`](agent_architecture_discussion_draft.md#L52-L53)、[L64-L84](agent_architecture_discussion_draft.md#L64-L84)、[L179](agent_architecture_discussion_draft.md#L179)）。这些不在 `ExecutionFeedback` / L1 契约中（[`interface_spec.md`](../../env_interface/docs/interface_spec.md#L52-L69)），因此“Monitor 在 Harness 层跨 L1 复用”并不成立。L0 还同时写了“末端增量位姿”和“目标末端位姿”（[L22](../../env_interface/docs/interface_spec.md#L22) vs [L38](../../env_interface/docs/interface_spec.md#L38)），需要统一。
- **远程家电状态不可得。** `visible_appliance_ui` 只含“当前视野/外显面板可见”的信息（[L50](../../env_interface/docs/interface_spec.md#L50)），没有事件或查询通道；但 H4 排程、M7 完成核验和运行中故障换路都假设机器人能知道设备状态（[`track_a_mobile_bimanual.md`](../../benchmark/docs/track_a_mobile_bimanual.md#L105-L107)）。必须增加带时间戳的 `appliance_events` 或显式 `query_appliance`，并明确“未观察 = 未知/需回访”。
- **任务、时限、终止和时钟未入契约。** 没有 `TaskSpec`、`AgentPolicy`、`done / termination_reason`、`deadline`、预算和 LLM 思考期间仿真时钟是否暂停的定义；`AgentPolicy` 只在开发指南里出现一次（[`dev_guide_agent_algorithm.md`](dev_guide_agent_algorithm.md#L83)）。H4 的 280s/300s 也不一致（[L198](agent_architecture_discussion_draft.md#L198) vs [`track_a_mobile_bimanual.md`](../../benchmark/docs/track_a_mobile_bimanual.md#L8)）。这是 300s 主张和基线公平的前提。

**修法**：在 v0 契约里补 `SensorRig`、`EntityHypothesis`、`MotionPlan`、`TaskSpec`、`AgentPolicy`、`EnvRunner`、L1 Runtime 流式事件（phase/force/keyframes/abort/pause）、typed `SkillCall`（含 `grasp_region`、`approach_dir`、keep-out、force limit）和 appliance events；并指定感知模块负责人。验收至少包括：3D 反投影误差、停止延迟、远程设备事件、纯 RGB 降级行为。

#### P0-2 超图把“动作”和“状态”混同，运行时语义未闭合

- 节点同时被定义成“可核验的物理子任务/状态里程碑”和“叶子 L1 技能”（[`hypergraph_agent_design.md`](hypergraph_agent_design.md#L47-L53)），`SOLVED` 同时表示“动作已发生”（洗衣机已启动、卡扣已锁）和“状态当前成立”（地面干净、杯子站立）。对不可逆历史做 `STALE` 传播没有意义。
- 状态机不完整：设计稿列的是 `COARSE_OPEN / REFINING / READY / RUNNING_ASYNC / SOLVED / STALE / FAILED / DEAD_END`，讨论稿又使用 `WAITING / CANCELLED / SKIPPED_SATISFIED / OBSOLETE / DEFERRED`（[L148-L152](agent_architecture_discussion_draft.md#L148-L152)）。`split_node` 作用在 `RUNNING_ASYNC`、多父共享节点、已 `SOLVED` 节点上怎么办；`merge_nodes` 遇到不同质量/保护契约怎么办；`GC` 遇到保护边 `until B` 但 B 被移除怎么办；OR 切换后旧分支残留怎么办——都没有定义。`STALE` 一处说“沿指针只标一个节点”（[L175](agent_architecture_discussion_draft.md#L175)），一处说“传播至最近共同祖先”（[L86](hypergraph_agent_design.md#L86)），而多父超图的 LCA 并不唯一。
- 排程的数学声明过强：`J(H)` 的共享折扣使目标非加性，可能不再是标准 B-超短路；`critical_tail_s` 漏了节点自身 `est_active_s` 和资源等待（[L160-L165](agent_architecture_discussion_draft.md#L160-L165)）；1-bounded 锁也不足以表达双臂占用、共享工位和空间扫掠。在没做形式化/对比 ILP 前，不应写“最优”“接近理论最优”“<5ms”。

**修法**：把 **history/action 节点** 与 **condition 节点** 分开；用 condition-support 边表达状态持久性，用保护契约表达 3D/断言/到期节点；把异步定时、弹簧门、冷却等作为显式事件节点；写出状态转换表与不变量，并用随机操作序列做 property tests。排程先做成“可验证启发式”，与 ILP/穷举在小图上对比，再决定是否声称优化贡献。

#### P0-3 基准的“真实物理”和“任务可推断性”尚未证明

- 场景总则宣称碰撞、门扇扫掠、打滑、倾倒、流体等由引擎原生结算，仅对倒计时/洁净/湿润挂轻量状态机（[`scenario_design_guide.md`](../../benchmark/docs/scenario_design_guide.md#L9-L16)）。但 **电线缠扫地机、花洒针孔漏水、暗锁/一次性卡扣、油污传染、热水时效** 等现象并非 RoboTwin/OmniGibson 的默认刚体物理，必然涉及自定义资产或脚本触发。必须给出“物理原生 / 脚本混合 / 状态机”的逐项能力矩阵；否则“物理失败归因”测到的可能是脚本触发，而不是物理推理。
- **可观测性不足**：洁净、油污、湿润、温度、工具污染、隐藏内部状态没有稳定传感器；纯 RGB-D 下这些谓词可能不可判，但里程碑和 L3 核验却把它们当真值（[`interface_spec.md`](../../env_interface/docs/interface_spec.md#L42-L50)、[`track_a_mobile_bimanual.md`](../../benchmark/docs/track_a_mobile_bimanual.md#L17-L20)、[`track_b_fixed_bimanual.md`](../../benchmark/docs/track_b_fixed_bimanual.md#L25-L27)）。需要逐里程碑做“可观测性矩阵”，补可见代理（污渍粒子、液滴、温度读数、称重/力、工具洁净标记）或限制谓词。
- **指令与隐藏里程碑没有对齐**：例如 H4 的 M6 是“地面保持干燥”，但公开指令只说“扫净地面、浇花”（[L20](../../benchmark/docs/track_a_mobile_bimanual.md#L20) vs [L106](../../benchmark/docs/track_a_mobile_bimanual.md#L106)）；B-A 的“未撞倒水杯、清理旧填充物、无打滑、洁净工具”也未全部写入指令（[`track_b_fixed_bimanual.md`](../../benchmark/docs/track_b_fixed_bimanual.md#L25-L36)）。人类参考轨迹 100% 只证明“可解”，不证明“仅凭公开信息可推断”。建议做人类可推断性验证，并把必需结局/安全约束公开成任务卡或 rubric；隐藏的只能是场景状态（旧泡沫、暗锁、decoy 身份、洗碗机满载）。
- **300s 没有动作预算**：H4 要求洗衣机 ≤120s 启动、洗碗机 ≤150s、电饭煲 ≤180s、扫地机 ≤210s，才能在 300s 内结束。机器人动作保持 1:1 真实时间（[`track_a_mobile_bimanual.md`](../../benchmark/docs/track_a_mobile_bimanual.md#L8)），但拆箱、清障、掏洗碗机、装填、淘米、接水、浇花等动作本身可能已占掉大部分窗口。需要人类参考/脚本轨迹的 makespan 实测，并至少留 20% 余量；否则先缩场景或调限时。

#### P0-4 评测协议会决定论文是否可信

- **基线不可操作化。** 4 个外部基线各只有一句话（[`hypergraph_agent_design.md`](hypergraph_agent_design.md#L102-L105)）；LATS/ToT 若使用环境快照或 reset，会破坏“单局不可逆”；Reflexion 的跨 trial 记忆若只给主方法，也不公平；Static Hypergraph 的图从哪来、是否含隐藏事件、是否共享同一套核验与修复，均未定义。
- **缺强基线。** 2026 年的 SCAR、LOGIV、AgentChord、GAVEL、Auriga、KARD、AtomHarness 等已经远超“Flat ReAct”这一层；如果基线只有 Greedy/HTN/ReAct/LATS/Static，审稿人会认为主方法只赢了稻草人。至少应加入 2 个强基线（如 SCAR 式阶段契约 / LOGIV 式图修复 / AgentChord 式预编译恢复）。
- **指标不闭合。** AUC 的权重、时间轴、归一化、早停/超时、部分分未定义；归因准确率、核验器 P/R、误剪可行分支率、保护违规漏检率都没有进入指标（[`eval_protocol.md`](../../eval/docs/eval_protocol.md#L49-L66)）。`ScoreCurvePoint` 只有 bool 里程碑，没有权重/部分分/墙钟/终止原因（[`interface_spec.md`](../../env_interface/docs/interface_spec.md#L71-L79)）。
- **`C0` 缺失。** 文档多处引用 `C0 简单对照任务`，但没有具体任务、难度和量化门限（[`eval_protocol.md`](../../eval/docs/eval_protocol.md#L27)、[`dev_guide_scenarios_and_eval.md`](../../benchmark/docs/dev_guide_scenarios_and_eval.md#L32)）。没有 `C0`，“零过度拆解”无法验收。
- **公平隔离与统计**：静态扫描 `agent/` 不 import `benchmark` 不足以防泄漏；需要独立进程/容器、文件与网络隔离、金丝雀陷阱；Dev/Test 记忆切分与冻结、固定模型版本、种子、置信区间和预注册也不能缺。

#### P0-5 范围与关键路径超载

- 目前是文档-only；`M1` 却同时要求 8 个 RoboTwin L1 技能、`Dynamic Hypergraph Agent v0.1`、Flat ReAct 和 B-A 端到端，且采用 Day 7–10 联调节奏（[`dev_guide_agent_algorithm.md`](dev_guide_agent_algorithm.md#L53-L61)、[`architecture.md`](../../docs/architecture.md#L75-L77)）。线 2 的人类参考轨迹又要用官方 L1 录制（[`dev_guide_scenarios_and_eval.md`](../../benchmark/docs/dev_guide_scenarios_and_eval.md#L61)），而 L1 由线 3 同时建设，形成循环依赖。
- B-A 的“单臂打滑假成功 → 双臂协同”涉及位置控制下的接触、摩擦和顺应性；纯 IK/MPLib 能否稳定复现本身就是研究风险（[`agent_architecture_discussion_draft.md`](agent_architecture_discussion_draft.md#L299) 也把它列为待定）。
- Track A 的导航/地图/定位没有进入 agent 设计：`EmbodimentProfile` 只有 `arm_workspaces`，`navigate_to` 的 target 未定义（[`interface_spec.md`](../../env_interface/docs/interface_spec.md#L27-L33)、[L57](../../env_interface/docs/interface_spec.md#L57)）。MobileRUA/GAVEL 分别用 TSDF SLAM 和信念图解决“全屋找物/定位”，而本方案没有对应的空间世界模型。
- 7 个场景 × 5 类扰动、4 个外部基线、4 个内部消融、双赛道、完整记忆/宏超边/排程优化，不可能在 M1–M3 同时做扎实。**应把“必须证明的主张”缩到 2–3 个。**

---

## 2. P0 之外的 10 个边界漏洞

| # | 边界情况 | 为什么会坏 | 建议 |
|---|---|---|---|
| 1 | `FALSIFIED` 永久墓碑 | 失败可能是执行噪声、抓错部位或可清洗的脏杯；永久拉黑对象/工具会误剪可行路径，与“软延后”自相矛盾（[L146-L148](agent_architecture_discussion_draft.md#L146-L148)、[L253](agent_architecture_discussion_draft.md#L253)） | 墓碑键设为 `(skill, params, entity, arm, state_hash)`，分“结构不可行/本次执行失败”，支持 TTL 与复验；不要对象级永久拉黑 |
| 2 | 保护边只覆盖已知节点 | 初始易碎杯、尚未入图的未来工具、视野外洒水都可能被碰倒却未登记保护；`STALE` 只能修已知节点 | 增加场景级“不得破坏”不变量和初始环境盘点；保护范围之外也做前后状态差分；对视野外状态明确“未知/需回访” |
| 3 | 过程核验的召回与精度 | 4–5 帧、2.5s 心跳、0.4s Fast-VLM、0mm 抓空、连续 2 次分歧：这些数字没有标定，同模型同视角的错误还可能相关，不能当独立投票（[L59-L84](agent_architecture_discussion_draft.md#L59-L84)、[L108](agent_architecture_discussion_draft.md#L108)） | 先用本体/几何/面板做确定性核验，VLM 只做语义 residual；标定力/深度阈值；测 ROC/PR、误停率、漏检率与成本 |
| 4 | Keep-Out 与实际轨迹 | `0-Token 几何初筛` 需要预测的实际运动轨迹，但接口没有 `MotionPlan`；规划器避障后实际扫掠仍可能不同 | 增加轨迹预览/Keep-Out 注入接口；执行后再核验保护断言，不能只靠事前预测 |
| 5 | 错误码/UI 捷径 | 若 `APPLIANCE_JAMMED`、`SLIP_OR_SPIN` 只对特定隐藏原因出现，agent 可直接记“码 → 原因”，无需物理归因；这会把 benchmark 设计变成捷径 | 随机化错误码、允许同类故障无码/多因；做“屏蔽错误码/加噪声”消融；区分设备故障与规划故障 |
| 6 | 图操作边界 | 对 `RUNNING_ASYNC` 节点做 split、合并不同契约的节点、GC 共享/受保护节点、OR 切换后保留旧分支、保护边到期时 B 被 GC，都会让图进入不一致状态 | 定义状态转换与不变量；为多父 split、OR 切换、GC、merge、cancel、falsify+retry 写 property tests |
| 7 | L1 技能与力控覆盖 | `pour/wipe/insert/bimanual_sync`、5N 限力探针、双臂扣合必须依赖力/顺应或 VLA；位置控制 IK 未必能覆盖 B-A | 先做“技能 × 所需控制模式 × 实现方式”能力矩阵；要么补力控/阻抗接口，要么换 VLA 原语，要么简化 B-A 接触要求 |
| 8 | 失败归因 A–D | A 与 C、B 与设备故障都可能混淆；缺设备故障/未知类；信号本身是弱参考（[`hypergraph_agent_design.md`](hypergraph_agent_design.md#L79-L86)） | 改为证据驱动的多标签/UNKNOWN；增加 E（设备/环境故障）；用故障注入矩阵测归因 P/R 与重复错误率 |
| 9 | Track A 导航与空间记忆 | 没有地图、SLAM、房间语义、底盘足印；`navigate_to` 目标未定义；只读 `arm_workspaces` 不够 | 要么把 Track A 后置并引入空间世界模型；要么先做固定布局/已知地图的 H1 单场景，再谈全屋 |
| 10 | 记忆与“干净上下文”冲突 | 跨局记忆/宏超边可能泄漏测试场景；`Feedback That Backfires` 又指出“删掉失败记录后重试”对重复错误最糟；本方案既要求干净单轮上下文，又依赖失败墓碑（[L101](agent_architecture_discussion_draft.md#L101)、[L120](agent_architecture_discussion_draft.md#L120)） | 失败证据必须外部化并显示在投影卡片；墓碑/宏超边只从 Dev 构建、冻结哈希；测试期禁止在线写入；测“干净上下文 + 外部墓碑”与“保留失败记录”的对照 |

---

## 3. 文献查重与相似度结论

### 3.1 结论

**有，而且相似度比现有 survey 展示得更高。** 没有单篇论文完全覆盖“动态契约超图 + 物理非单调破坏 + 异步家电 + 双赛道”这一整包；但 2026 年 9–12 月已有多篇工作分别占位了“契约 + 回执 + 保留进度重规划”“任务图验证 + 局部修复”“图世界模型 + 验证修复”“失败驱动局部图修订”。现稿的贡献句如果写成“首个动态超图/首个契约感知/首个局部修复”，会被直接挑战。

### 3.2 相似度分层表

| 相似度 | 工作 | 与本方案重叠 | 真正差异 / 威胁 |
|---|---|---|---|
| **极高** | **[SCAR](https://arxiv.org/abs/2612.01225)**（2026-12，RoboDojo 6,300 局、双臂） | stage contracts、typed receipts、fresh-state checks、episode ledger、取消 blocked tails、从当前场景重规划且不 reset 已完成工作 | 线性阶段而非超图/OR/共享前置；无异步家电、3D 保护边、执行后归因增补。但“契约 + 保留进度局部重规划”的叙事最接近，**必须作为强基线** |
| **极高** | **[LOGIV](https://arxiv.org/abs/2610.40016)**（另有 [ICML 2026 Workshop 版](https://icml.cc/virtual/2026/67433)） | 任务图条件支撑/资源序边、执行期物理有效性检查、依赖追踪、因果局部修复；RoboTwin V2、BiCoord、真机 | 有向 DAG 不是超图；无运行期新协同尾/开放替代物/异步家电；同一工作还覆盖“条件持久性 / graph verified execution”。**最直接的“图验证 + 本地修复”威胁** |
| **极高** | **[GAVEL](https://arxiv.org/abs/2609.19315)**（BEHAVIOR-1K） | 显式图世界模型：对象关系、动作前后置、未观测物体位置信念；执行前预测、违约检测、图内修复 | 符号动作层，不做物理执行/VLM 核验，不涉及超图/异步/双臂。**Track A 的直接先例**，也说明“外置图 + 验证”已不新 |
| **极高** | **[AgentChord](https://arxiv.org/abs/2605.11951)**（RSS 2026） | 任务图 + 预生成恢复分支 + 低时延 monitor + 长程双臂操作 | 预编译“前向恢复”，不动态 split/augment/重写图；无异步/保护契约；但“任务图 + 失败恢复”已被占位 |
| **高** | **[InstructFlow](https://proceedings.neurips.cc/paper_files/paper/2025/hash/03cfff3eccb29aa15f76e9bcee3d1be7-Abstract-Conference.html)** / **[ATG](https://arxiv.org/abs/2607.01942)** | 分层/原子任务图；执行失败触发约束/局部图修订，保留已验证区域 | 代码/文本域，无物理非单调破坏与保护边；但“失败 → 局部修订”先例充分 |
| **高** | **[AKR](https://arxiv.org/abs/2611.30179)**（2026-11） | 可逆动作按规划器假设执行；不可逆动作只有最小代价 sensing cover 验证后才执行；三值证据/错误记录 | 月球 contingent planning，无 LLM/超图/双臂。**是“乐观执行 vs 主动探查/不可逆门禁”的理论先例，必须引用** |
| **高** | **[RiskGuard](https://aclanthology.org/2026.findings-emnlp.2066/)** / **[HyperAgent](https://arxiv.org/abs/2608.02650)** | 前者：typed dependency hypergraph + contract-derived admissibility/风险门控；后者：tool-schema 超图 + deficit-oriented expansion | 工具使用域，不是物理操作；但“超图 + 契约”和“超图 + 缺口生长”已分别存在，不能再当空白 |
| **高** | **[ReScope-H](https://arxiv.org/abs/2612.23704)** | 断点确认、影响边界、局部修复、独立验证器、保护未受影响承诺 | 多机器人导航；无操作超图/双臂/开放语义。说明“最小爆炸半径局部修复”已是活跃方向 |
| **高** | **[One More Look and It'll Explode](https://arxiv.org/abs/2612.18240)** | viability hypergraph、commitment-reachability、首命令门；LLM 控制机器人先行动后观察的失效理论 | 不是任务图；但占用了“viability hypergraph”术语，并给出了“何时先探查”的理论工具。若用 VoI/viability，必须引用并区分 |
| **高** | **[CheckVLA](https://arxiv.org/abs/2607.26789)** / **[VoLo](https://arxiv.org/abs/2606.07723)** | 前者：动作条件世界模型做执行期验证、共形阈值、关键帧库、chunk 修复；后者：物理世界不暂停的 orchestration、监控/恢复、RoboVoLo | 前者是 VLA chunk 级，后者不是任务图/契约；但“执行监控 + 局部修复 + 时间不暂停”的竞争很直接 |
| **高** | **[Auriga](https://arxiv.org/abs/2611.01112)** / **[LongHorizon-Harness](https://arxiv.org/abs/2608.01964)** / **[BATON](https://arxiv.org/abs/2608.16889)** | task belief/admission gateway/stage tolerance watchdog；MEA + 独立 auditor；handoff contract | 无超图/异步家电；但三阶段闭环、独立审计、契约与就地恢复都已被实证占位 |

**强基线/benchmark 参照（不一定是 novelty 威胁，但不放进 related work / baseline 会显得过时）**：

- **KARD**（[2612.01893](https://arxiv.org/abs/2612.01893)，RoboTwin 10 任务平均 95.0%）、**AtomHarness**（[2612.22959](https://arxiv.org/abs/2612.22959)，LLM 只在失败时唤醒）、**MobileRUA**（[2612.14377](https://arxiv.org/abs/2612.14377)，BEHAVIOR-1K 42.0%）、**OpenRUA**（[2610.02459](https://arxiv.org/abs/2610.02459)）。
- 异步/并行 benchmark：**Robotouille**（[2502.05227](https://arxiv.org/abs/2502.05227)）、**ORS3D / Cook and Clean Together**（[2511.19430](https://arxiv.org/abs/2511.19430)）；另有 BEHAVIOR-1K、RoboCasa365、RoboDojo 作为场景覆盖与失败模式对照。

### 3.3 现有 survey 漏掉的必引项

现有 [`literature_survey_agent_and_harness.md`](literature_survey_agent_and_harness.md) 广度很好，但缺少“最相近工作 / novelty threat”章节，且漏掉了：

**SCAR、LOGIV、GAVEL、AgentChord、AKR、RiskGuard、ReScope-H、One More Look、InstructFlow、ATG、CheckVLA、VoLo、Robotouille、KARD、AtomHarness**。

对已覆盖的 Auriga、LongHorizon-Harness、HyperAgent、BATON、MobileRUA、OpenRUA，也只是放在 RUA 列表里，没有提升为“架构/契约/恢复”的直接对照。**这些应补入并做字段级差异表**。

另：未发现与 `Dynamic Contract-Aware Hypergraph` 完全同名/同构的论文；“contract-aware”已在 SCAR、BATON、ECM Contracts、Phase-Conditioned Action Contracts 等中使用，“viability hypergraph”属于 One More Look；“Dynamic Manipulation Hypergraphs”是活动识别而非任务规划。这些不要误报为竞品，但必须在 related work 中切割。

### 3.4 建议的贡献定位

建议把论文定位为 **“面向物理非单调/异步耦合操作的基准 + 一个 protected non-monotonic task hypergraph 参考 Agent”**，而不是“首个动态超图 Agent”。可辩护的贡献可写成：

1. **保护契约作为任务超图一级对象**：3D keep-out + 物理断言 + 到期下游节点；破坏可跨支线回溯使 `SOLVED` 状态失效，并触发最小爆炸半径 `STALE` 修复与运行期超边增补（新双臂协同尾、替代物 OR、按状态证伪）。必须对比 SCAR、LOGIV、ATG/InstructFlow、ReScope-H，并分别消融“保护边 / STALE 传播 / 归因 / 增补”。
2. **契约感知的 B-超通路排程**：在异步家电时钟、1-bounded 资源、共享前置折扣和扫掠/空间约束下做显式调度。必须与 ORS3D/Cook & Clean、VoLo、SCAR、经典 POCL/Petri/STNU 与 ILP oracle 对比；先别称“最优”，先证明相对 FIFO/关键路径启发式的增益。
3. **双赛道物理耦合基准**：用 C1/C7/C8 等“非单调破坏/污染/时效”任务和里程碑曲线，证明 BEHAVIOR/RoboCasa365/RoboDojo/Robotouille 测不到的失效模式；配一个足够强的参考 Agent 和强基线。若主方法打不过 SCAR/LOGIV 类强基线，就诚实定位为 benchmark + 分析论文。

**不要单独作为 claim 的点**：MEA 循环、独立 auditor、缺口展开、看门狗/就地恢复、局部修复、契约/回执、条件经验记忆、异步并行本身——每一项都已有大量 2026 工作。

### 3.5 现有调研的事实核查：不是幻觉，是“真实论文被错读”

本轮核查没有发现虚构论文；2026 年的 arXiv/ACL/NeurIPS 论文真实存在。问题集中在**口径错位、版本混用、因果外推**，其中几处会直接改变设计动机：

1. **Feedback That Backfires（[2608.23651](https://arxiv.org/abs/2608.23651)）**：实验是 6 个 **135M–1.7B 小模型**；2.8 倍是“每个 token 的 odds”，不是“重复概率”；固定候选集重复概率是 0.06→0.54；76% 是 log-prob inversion 的降低；论文还明确说这些 surface-form 干预**没有提高任务成功率**，且效应随规模减弱。不能据此推出“对强基模/强 harness 的普遍结论”。更要紧的是，论文说“删除失败记录后从干净上下文重试”最糟，这与本方案“干净单轮上下文”的设定存在张力，需要外部化失败证人来解决。
2. **OpenRUA（[2610.02459](https://arxiv.org/abs/2610.02459)）**：413 个失败中漏了 Class B（19 个）；A/B/C 合计 238（58%）主要是**任务标准、谓词冲突、未记录机器行为**，24% 才是 agent 控制/感知/等待错误。它不能证明“纯代码 RUA 的固有死穴”，反而直接支持“benchmark 必须让任务标准和可观测性对齐”。
3. **HarnessTax**：survey 把两篇论文混引了。[2611.36377](https://arxiv.org/abs/2611.36377) 是 GUI 的 >50pp 反向波动；[2612.05657](https://arxiv.org/abs/2612.05657) 是 coding agent，结论恰恰是**固定模型下成功率差异通常不显著，主要差异在成本**。把后者拿来支撑前者，会被审稿人抓。
4. **FLE（[2503.09617](https://arxiv.org/abs/2503.09617)）**：“97% 败因”来自 FLE 0.3.0 分析中 Claude Opus 4.1 的**自身错误中** 97.7% 为 state tracking，不是原论文，也不是“整体失败”；“>6 台”原文是协调困难，不是必然“空间净空死锁”。SokoBench（[2601.20856](https://arxiv.org/abs/2601.20856)）明确是**隔离 state persistence** 来测长程规划，不能反过来当“已访状态失忆/无状态哈希必徘徊”的证据。
5. **Agent S2→S3**：S2 官方是 34.5%（Claude 3.7、50 步）；同设置（GPT-5、100 步）对照是 S2 48.8 → 去层级 57.9 → S3 62.6；72.6% 是后续 wider scaling/BJudge 的 v2 数字（官方博客 bBoN 为 69.9%）。不能拿 34.5→62.6 的跨模型/跨步数差异证明“砍层级”的因果。
6. **其他需改口径**：X-Harness 的 +42.8 是 **up to** 而非平均；Vigil 的 >30pp 是 **non-benign task success** 而非“拦截率”；Auriga 的 73.2% 是 Overall SR，Composite 为 67.5/57.5；uni-robot-agent 应为 49.50 而非 53.50；Harness² 实际是训练 VLA skills/localizer，不只是“冻结部署工具包”；Skydive 66s 是演示/媒体报道，非论文实验。定理证明章节（LEAP/HILBERT/POETRY）是启发式类比，应明确标注，不能当机器人任务图的实证。

建议给 survey 增加两列：**Evidence Strength**（peer-reviewed / preprint / blog-demo）和 **Threat Level**（direct competitor / component precedent / analogy）。这比继续扩写九路综述更有用。

---

## 4. 建议的落地路线

### 4.1 先做 2 周证据冲刺，不做大而全

1. **契约 v0 + Mock 环境**：先补 `TaskSpec / AgentPolicy / EnvRunner / SensorRig / EntityHypothesis / L1 Runtime / appliance_events`，写 schema 测试和无 GT 审计；时钟策略先冻结（推荐：规划/核验期间暂停 `t_sim`、计 `t_wall`，并另做“不暂停”敏感性）。
2. **B-A 最小原型**：只做“开盒、清泡沫、取放、单臂扣合/打滑、双臂协同”所需的最小 L1 与感知；先不接记忆、图优化器、Reviewer 记忆。实测：L1 的 `SUCCESS` 假阳性率、VLM/几何核验的 P/R、实际打滑与滑落频率。
3. **H4 排程可行性**：用人类参考/脚本动作序列实测 300s 是否排得下；若动作时间已超预算，先缩场景/调限时，不要先写超通路算法。
4. **强基线对照**：至少跑一个 SCAR 式阶段契约、一个 LOGIV 式图修复、一个 Static Graph（同一套核验/修复）和 Flat ReAct；同预算、同 L1、同模型。先看“动态超图”是否真的优于阶段契约/静态图，而不只是优于 ReAct。
5. **Go/No-Go**：若 L1 连 B-A 关键接触都不稳、核验器不可信、H4 时间不够、或完整方法打不过强基线，就**改场景/改定位**，不要继续加模块。

### 4.2 修订后的 M1–M3（建议）

- **M1（2–3 周）**：契约 v0 + Mock + B-A 最小闭环（开盒/取放/清泡沫）+ C0；只做少量 L1 技能，先证明接口和观测可用。
- **M2（4–6 周）**：B-A 完整旗舰（假成功、双臂协同）+ 交叉验证/归因/局部修复 + 2 个强基线；把“机制是否被触发”和“增益是否来自机制”测出来。
- **M3（4–6 周）**：异步/资源/空间排程（用 H1/H2 或 B-C 子集）+ Track A 单场景 smoke + 2 项核心消融；再考虑跨本体。
- **后置**：跨局记忆/ACE/宏超边、在线 B-超通路“最优”、完整 Track A H1–H4、4 基线 + 4 消融、全 5 扰动、`autonomous` 模式。

### 4.3 需要先修改的文档

- [`interface_spec.md`](../../env_interface/docs/interface_spec.md)：补感知、任务、AgentPolicy、L1 Runtime、家电事件、时钟与预算；把 `Any` 字段 schema 化。
- [`hypergraph_agent_design.md`](hypergraph_agent_design.md)：补历史/状态分离、状态机、保护/墓碑/GC 不变量；删除未证明的“最优/接近理论最优”。
- [`scenario_design_guide.md`](../../benchmark/docs/scenario_design_guide.md)：增加“物理原生/脚本混合/状态机”矩阵、可观测性矩阵、公开 rubric 与人类可推断性验证。
- [`eval_protocol.md`](../../eval/docs/eval_protocol.md)：冻结时钟/重置/预算规则、AUC 公式、C0、归因/核验指标、统计与泄漏审计；把 SCAR/LOGIV/AgentChord/KARD 等纳入基线候选。
- [`literature_survey_agent_and_harness.md`](literature_survey_agent_and_harness.md)：补直接竞争工作与“威胁级别”列；修正第 3.5 节列出的口径问题；把定理证明类比降级为启发。

### 4.4 待团队拍板的 5 件事

1. **主贡献是什么**：benchmark + 参考 Agent，还是独立方法论文？两者都要会显著拉长周期。
2. **首个版本做多大**：Track B `B-A` + C0，还是同时 Track A？
3. **时钟协议**：LLM/VLM 推理期间是否暂停 `t_sim`？若暂停，300s 只能称为“交互时间预算”，不能称实时。
4. **L1 力控/顺应策略**：补力控/阻抗接口，还是允许 B-A 关键技能换 VLA/局部力控？这决定 M1/M2 是否可做。
5. **强基线承诺**：是否愿意实现/适配 SCAR、LOGIV、AgentChord 中的至少两个？如果不愿意，current claim 很难被审稿人接受。

---

## 5. 审核方法与限制

- **文档审核**：逐份阅读 agent 三份文档、接口契约、双赛道场景与评测协议，检查概念、接口、指标、边界情况之间是否闭合。
- **独立文献检索**：以 2026-12-18 为截止日，检索 arXiv、ACL Anthology、NeurIPS/ICML 会议页与项目页；重点查与“动态任务图、契约、图验证、局部修复、执行监控、异步规划、长程操作 benchmark”直接相关的 2026 年工作。
- **引文核查**：对保留/支撑设计动机的约 20 项关键引文回到原始摘要或表格核对，优先找“错配、版本混用、数字口径移位、因果外推”，而非因年份预判幻觉；核查结果显示这些 2026 论文真实存在。
- **限制**：本次未运行任何仿真、未评估代码（当前无代码）；经典/早期工作仅按 survey 引用抽取，未逐篇重读；外部文献检索可能仍有遗漏，尤其是未公开/非英文工作；所有“P0/P1”是设计阶段判断，应随原型证据更新。

---

**结论重述**：这个项目最值得做的，不是再补一层“动态超图/契约/记忆”的术语，而是用最小物理原型证明——**“保护契约 + 状态退化 + 归因驱动增补”在非单调、异步的真实操作里，确实比强阶段契约/图修复基线多解决了问题**。如果这个证据成立，再扩双赛道和完整消融；否则应把重心收回到 benchmark 与失败分析。
