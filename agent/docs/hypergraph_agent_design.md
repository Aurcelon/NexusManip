# Dynamic Contract-Aware Hypergraph Agent 算法设计

本设计面向长程开放机器人操作任务，在**不强依赖第一版参数微调或图神经网络**的前提下，通过**通用 LLM/VLM Agent + 外置动态超图工作区 + 物理执行归因 + 条件化经验记忆**，解决多级拆解指数爆炸、跨环节耦合调度、运行期粗节点细化与新协同模式发现问题。

核心机制综合自 `killweb-lab/strategies/docs/llm_agent_task_decomposition_research.md` 中调研收敛的 **HILBERT（失败驱动 `sorry` 递归填坑）+ LEAP（外置图工作区与语义审查器）+ LATS（多分支保留与反思回退）+ ExpeL / AutoGuide / ACE（成败对比与条件化增量记忆）**，并结合真实物理闭环补充失败归因与状态退化传播。

---

## 1. 闭环算法架构

```mermaid
flowchart TD
    Obs["1. 接收真实世界观测 (RGB/深度 + 本体感知 + 外显UI)"]
    Workspace["2. 外置动态超图工作区 (External Dynamic Hypergraph)"]
    Memory["条件化经验记忆库 (ExpeL/AutoGuide/ACE Playbook)"]
    Decomposer["3. 按需粗到细拆解器 (Lazy Proof-Style Decomposer)"]
    Reviewer["4. 混合剪枝审查器 (硬过滤 + LLM Reviewer + 记忆排序)"]
    Scheduler["5. 异步与空间互斥调度器 (优先长周期设备 + 防扫掠/防破坏)"]
    SkillExec["可插拔 L1 技能执行器 (IK/运动规划 -> 输出 L0 控制)"]
    Sim["仿真环境执行 L0 控制并返回 RealWorldObservation"]
    CrossCheck["6. 执行后交叉验证与失败归因 (视觉变化 + 本体感知 + 弱参考信号)"]

    Obs --> Workspace
    Memory --> Decomposer
    Memory --> Reviewer
    Workspace --> Decomposer
    Decomposer -->|"生成 2~3 个结构异构候选超边 (含 OPEN 占位与探查节点)"| Reviewer
    Reviewer -->|"接受 / 软延后 / 拒绝"| Workspace
    Workspace --> Scheduler
    Scheduler --> SkillExec
    SkillExec --> Sim
    Sim --> CrossCheck
    CrossCheck -->|"交叉验证确认为真达成: 更新契约 & 沉淀宏超边"| Workspace
    CrossCheck -->|"探查拿到新视觉事实或发现 Clobber: 更新/退化 STALE"| Workspace
    CrossCheck -->|"四级失败归因 (换绑定/炸开节点/发现新协同/局部回溯)"| Workspace
    CrossCheck -->|"任务结束: 成败对比增量更新"| Memory
```

---

## 2. 五大核心算法模块

### 2.1 外置动态超图工作区（External Dynamic Hypergraph Workspace）

- **局部视图读取**：完整任务图谱由外部程序维护，不将整图全量历史塞入 LLM 上下文；每次决策仅提取当前待求解子目标的局部上下游邻域、可用手爪状态、后端自动算出的前置缺口清单，以及当前活跃空间约束。
- **动作与状态节点二分（`ActionNode` vs `ConditionNode`）**：
  - 将“做完即定格的历史动作”（如 `start_washer`）与“任务结束前可能被破坏退化的持续状态”（如 `floor_clean`、`cup_upright`）显式分离；
  - 对应连边分为**一次性交接边**（下游启动即锁定，上游再变动也不把已运行的异步设备标红重洗）与**持续保护边**（带 `3D bbox + 断言 + 保护到期节点`）。
- **扩展节点状态**（动作节点与条件节点各有闭合状态机，由后端校验合法转移）：
  - 动作节点：`COARSE_OPEN`（粗粒度待确认直通或细化）、`REFINING`（运行期炸开拆解）、`READY`（前置与空间锁就绪）、`RUNNING_ASYNC`（异步家电倒计时运行中）、`SUCCEEDED`（经证据回执确认达成）、`FAILED`、`FALSIFIED`（带状态作用域的证伪墓碑）、`OBSOLETE`、`CANCELLED`；
  - 条件状态节点：`UNKNOWN`、`VERIFIED`、`STALE`（因 Clobbering 退化需局部重修）、`VIOLATED`。
- **3D 空间实体持久化登记表**：严禁读取仿真器 GT 物体编号时，感知层利用相机内外参+深度为关键物体维护世界系 3D 坐标与外观特征身份证，保证跨房间移动或遮挡重定位后，“漏水花洒”“沾油污杯子”“已探空抽屉”等墓碑和状态标签不因屏幕编号洗牌而丢失。
- **双层 OR 显式分离（控制组合爆炸的核心设计）**：
  - **结构 OR（Decomposition OR）**：先选择“采用哪种物理解锁结构”（如使用洗碗机 vs. 人工手洗、使用托盘批量转运 vs. 逐个搬运）；
  - **绑定 OR（Binding OR）**：仅对审查保留下来的结构，再按需生成少量代表性具体物件实例、替代工具与机械臂绑定（`left / right / bimanual`），避免“结构 $\times$ 物件 $\times$ 手臂”全量笛卡尔积爆炸。
- **前向契约字段**：每个超边与节点预留 `reversibility`（必填枚举：`reversible | high_cost | irreversible`）、`quality_requirement`、`quality_guarantee`、`valid_until_s`（时效窗）及 `protection_interval`（防 Clobbering 保护区间）。

### 2.2 按需粗到细拆解器与主动探查节点（Lazy Proof-Style Decomposer）

- **浅层直通优先**：面对子目标时，先检查是否能直接映射为单个原子 `SkillCall` 或经验库中已验证的宏超边（Macro-Hyperedge），避免对简单任务做无意义的过度拆解。
- **信息获取型（主动探查）子任务统一入图**：将 `inspect` / `open` 查看箱柜内部、试探重量或检查替代品是否完好等**主动探查动作**作为一等子任务节点纳入超图。面对未知环境，Agent 可并行权衡两类拆解路线——“**先探查再执行**”的稳健路线与“**先按常规尝试、遇阻再细化**”的乐观路线；一旦探查带回新视觉事实（如洗碗机满载、花洒漏水），立即在图上剪掉死胡同分支或触发动态节点细化。
- **多拆法并行提案（Multi-Decomposition Proposal）**：当直通失败或遇到复杂耦合目标时，让 LLM 生成 $2\sim 3$ 种**结构上真正不同**的候选解锁超边，尚未确认或依赖未知环境的前置先记为 `OPEN (sorry)` 占位符，在真正执行触及该节点时再按需细化。

### 2.3 三层混合剪枝与条件化记忆（Hard + Reviewer + Playbook）

1. **层 1 确定性硬剪枝与技能签名预检**：直接拦截明显违反 `EmbodimentProfile`（如在 Track B 调用 `navigate_to`）、手臂满载互斥、保护区冲突或与本局作用域墓碑（`(skill, binding, arm, state_hash)`）相同的分支；同时基于 12 个基础 L1 技能的静态签名表，0-Token 校验直接前置缺口并在动作前执行 `Fresh-State Check`。
2. **层 2 条件唤醒式 LLM Reviewer 语义剪枝**：单步直通执行时默认免去额外审查调用以保 `C0` 零额外成本；仅当单次拆出多条竞争 OR 路线或触及 `irreversible` 高危动作时唤醒轻量 Reviewer，过滤“语法合法但无实质进展”的拆解（如复述父目标、未清场就在脏区堆净物、引入更难时空瓶颈），并对不可逆动作按 `AKR` 原则强制插入最小代价安全区微探针。
3. **层 3 条件化经验记忆（ExpeL + AutoGuide + ACE）**：
   - 从离线 `Dev` 跨任务成败对比轨迹中提炼结构化指南：`{适用上下文特征, 推荐/避坑解锁结构, 反例边界与失败条件, 置信度}`（正式评测前冻结只读，防止测试集过拟合）；
   - 在线根据当前视觉与物理状态检索 Top-k 指南，用于**生成前剪枝**和**候选优先级排序**；
   - **软延后替代硬删除**：除明确物理本质不可行外，审查与记忆剪枝优先采用“降低优先级 / 延后展开”，搜索受阻时允许放宽预算回捞，防止因记忆偏差误剪可行路径；
   - 运行期新发现的有效协同子图可增量沉淀为 **Macro-Hyperedge**，并由 ACE 式增量维护机制避免记忆库膨胀或自我强化错误先验。

### 2.4 执行后交叉验证、物理失败归因与局部修复

由于 L1 技能执行器（如 IK）返回的 `ExecutionFeedback.status` 与 `failure_signal` **可能存在误判**（例如 IK 走完轨迹返回 `SUCCESS`，但物体实际打滑未抓起，或顺带蹭倒旁侧杯子），Agent 必须先过**交叉验证关**，再按 4 类归因执行最小代价修复：

- **第 0 步：执行后独立交叉验证（Post-Execution Cross-Verification）**：
  - 技能返回 `SUCCESS` $\neq$ 超图节点晋升达成。Agent 须在**隔离规划乐观历史的独立干净上下文中**，联合核验 **关键帧拼图视觉变化 + 本体感知（夹爪宽度是否抓空、力矩是否异常）+ 家电外显面板 UI**，生成带证据摘要的核验回执；
  - 若交叉验证发现“名义成功、实际未达标或产生副作用”，主动推翻 `SUCCESS` 参考信号（向下一轮报告时剥离原始失败参数 JSON 仅保留抽象失败证人）并转入下列物理归因。

1. **归因 A（参数/绑定/保护阻断级失效）**：如手臂奇异/越界（`IK_UNREACHABLE`）、被某软保护框挡路（`BLOCKED_BY_PROTECTION_ZONE`）、抓空或所选替代容器有污渍/破损 $\rightarrow$ **同超边内换臂、调整策略、安全腾挪护区物体或更换绑定物件重试**。
2. **归因 B（隐含前置阻断 / D1）**：当遇阻原因在当前视角下尚不明确时（例如分不清是抓偏还是存在暗锁），Agent 可结合现场画面与力矩线索**自主临场生成临时复核策略**（如插入一次腕部相机近距 `inspect` 或微调抓点测试），而不由后端写死一刀切规则；确认为 `APPLIANCE_JAMMED`（电线缠扫地机）、暗锁或开柜见满载等物理阻断后，触发 **粗节点原地动态炸开（`split_node`）**，前置插入清障/解锁/腾空子节点。
3. **归因 C（单能力物理瓶颈 / 工具缺失）**：如单手拧盖收到 `SLIP_OR_SPIN`（瓶身空转）或默认工具缺失 $\rightarrow$ **运行期新协同超边发现（`augment_synergy_tails`）**，动态给当前超边增补协同尾节点（如增加另一臂 `press_hold` 按压固定，或环视环境绑定满足物理属性的开放替代物）。
4. **归因 D（下游破坏上游 / Clobbering）**：当视觉感知发现此前已达成的条件状态（如地面干净、成品区摆齐）被意外弄脏或撞倒时，沿**持续保护边**执行 **`STALE` 状态退化传播**（不波及由一次性交接边隔离的已运行异步设备），并仅回溯到受影响局部重排，完整保留其余未受损分支的物理进度。

> **未来拓展方向（Future Extension）**：当前假设仿真器底层本体传感器与家电自身面板指示灯忠实反映物理事实；后续可进一步拓展“设备自身故障码误报/传感器噪声”场景，研究 Agent 在相互矛盾的多模态证据下进行鲁棒因果核验的容错机制。

### 2.5 异步设备与空间互斥感知调度器

在多个 `READY` 前沿节点之间做动态排序决策：
- **长周期设备优先启动**：识别具备异步等待周期的家电节点（洗衣机/洗碗机/电饭煲/电热壶），优先解除其前置阻塞并启动运行，将短周期整理动作穿插进等待时间窗内；
- **保护区间与扫掠安全**：结合物理空间布局，避免在已洁净/易碎区域旁先执行高风险跨区大开合动作（或提前设置临时隔离/腾挪保护节点）。

---

## 3. 对照基线与内部消融实验矩阵

| 类别 | 方法 / 变体名称 | 核心对照与验证目的 |
|---|---|---|
| **外部基线 1** | 固定模板规则规划（HTN / Greedy） | 检验人工固化规则在开放语义扰动、假凭借物与隐藏阻断下的脆性 |
| **外部基线 2** | 扁平 LLM Agent（ReAct / Reflexion） | 检验无外置超图时在 15–30+ 步长程耦合、异步并行与 Clobbering 下的上下文遗忘与返工问题 |
| **外部基线 3** | 树搜索 LLM Agent（标准 LATS / ToT） | 检验普通顺序动作树与支持多尾 AND、共享子目标、状态退化传播的动态超图之间的差距 |
| **外部基线 4** | 静态预定义超图规划器（Static Hypergraph） | 共享同一 L1 与核验器：验证图结构静态固定时在动态细化与新协同发现任务上的失效 |
| **外部强基线 5** | 线性阶段契约基线（SCAR-Style Stage Contract） | 对标 2026 强基线：检验仅有阶段契约与保留进度重规划、但无共享前置与异步 MILP 排程时的差距 |
| **外部强基线 6** | 验证型二元任务图（LOGIV-Style Verified DAG） | 对标 2026 强基线：检验仅有条件支撑 DAG 局部修复、但无竞争 OR 切换与运行期双臂协同增补时的差距 |
| **内部消融 1** | `w/o Lazy Node Refinement` | 去掉运行期粗节点炸开，对比初始全量展开的搜索开销与隐性阻塞通过率 |
| **内部消融 2** | `w/o Synergy & Affordance Discovery` | 禁止运行期增补协同尾节点与开放替代物发现，测物理瓶颈与工具缺失工况的表现下降 |
| **内部消融 3** | `w/o Conditional Reviewer & Memory Pruning` | 量化条件唤醒审查、技能签名预检与条件记忆剪枝对展开节点数、回滚数与 Token 的压缩收益 |
| **内部消融 4** | `w/o Stale Propagation & Local Repair` | 失败或 Clobbering 后全局重规划 vs. 保护边 `STALE` 退化局部修复的恢复效率对比 |
