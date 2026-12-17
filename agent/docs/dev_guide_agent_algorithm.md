# 线 3 开发指南：Agent 算法本体组（`agent` 模块）

> **适用对象**：负责 L1 可插拔技能执行器、**Dynamic Contract-Aware Hypergraph Agent** 核心算法，以及外部对比基线与消融变体开发的成员。

---

## 1. 团队职责与任务定位

本组是论文方法论的核心产出方：在严格仅获取真实世界视觉与本体感知的前提下，让通用大模型 Agent 借助**外置动态超图工作区**，在长程耦合任务中攻克“多级拆解指数爆炸、未知阻碍在线细化、运行期新协同发现、执行反馈误判识别与局部修复”五大难题。

**核心管辖范围**：
- `agent/skill_executors/`：**官方可选 L1 参考技能包**（严格通过 L0 控制接口驱动仿真、零特权；当前优先基于 IK/运动规划提供参考实现，既让所有高层基线在统一起跑线上公平比较，也允许其他团队自研 L1 控制器或直连 L0 跑端到端 VLA）；
- `agent/hypergraph_agent/`：外置动态超图引擎、按需拆解与主动探查、混合剪枝审查器、**执行后交叉验证**与四级物理失败归因、ExpeL/AutoGuide/ACE 条件记忆库；
- `agent/baselines/`：4 个外部对比基线（`Greedy/HTN`、`Flat ReAct/Reflexion`、`LATS/ToT`、`Static Hypergraph`）及 4 个内部消融开关。

---

## 2. 必要背景与前置必读

动手前请先精读以下 4 份文档（如对数学定理证明迁移思路陌生，建议同时略读 `killweb-lab/strategies/docs/llm_agent_task_decomposition_research.md`）：
1. 总体边界与 L0/L1 切分：[`../../docs/architecture.md`](../../docs/architecture.md)
2. 共享接口与“弱参考信号”约定：[`../../env_interface/docs/interface_spec.md`](../../env_interface/docs/interface_spec.md)
3. 算法完整架构与消融矩阵：[`hypergraph_agent_design.md`](hypergraph_agent_design.md)
4. 双赛道评测协议与指标口径：[`../../eval/docs/eval_protocol.md`](../../eval/docs/eval_protocol.md)

---

## 3. 核心设计原理与关键避坑

### 3.1 严格只通过 `env_interface` 交互，严禁碰真值
- `agent/` 只允许依赖 `env_interface` 和自身内部库，**绝对禁止**读取 `benchmark/` 的场景配置文件、内部状态机或人类示范轨迹。
- 面向 Track A 与 Track B，使用**同一套动态超图核心代码**，仅读取 `EmbodimentProfile` 调整动作空间（例如 Track B 不生成 `navigate_to`）。

### 3.2 抑制指数爆炸的关键：双层 OR 分离 + 软延后剪枝
- 不要把“解锁结构选择”和“具体物体/工具/手臂绑定”乘在一起全展开：**先由拆解器给出 2–3 种结构异构的方案（Structural OR），经过硬过滤 + LLM Reviewer + 条件记忆排序后，仅对保留结构按需绑定具体实例（Binding OR）**。
- 审查器与经验记忆做剪枝时，**优先使用“降优先级 / 软延后”而不是“永久删除”**，搜索失败时允许按预算放宽回捞。

### 3.3 把“主动探查”纳入超图一等节点
- 面对柜内是否满载、花洒是否漏水等未知信息，`inspect / open` 不是外挂动作，而是**信息获取型子任务节点**；允许超图同时表达“先探查后执行”和“先试错遇阻再炸开细化”两种策略路线。

### 3.4 警惕假成功！执行后交叉验证不可省略
- L1 IK 技能执行器返回的 `ExecutionFeedback.status / failure_signal` **只能当成弱参考信号**（真实仿真里经常出现夹爪闭合抓空却报 `SUCCESS`、或放歪蹭倒旁边水杯却未报错的情况）。
- 必须在 Agent 内部实现**执行后交叉验证（Post-Execution Cross-Verification）**：联合对比动作前后的 RGB/深度视觉变化 + 夹爪宽度/力矩读数 + 家电面板 UI，**确认物理结果真实达成后才把超图节点标为 `SOLVED`**；否则立即推翻虚高状态并触发四级归因。

### 3.5 局部修复优先于全局重来，并保持简单题不折腾
- 遇到 Clobbering 或局部失败时，通过 `STALE` 退化传播仅回溯至最近共同祖先，保留其余已完成进度。
- 在 `C0` 简单对照任务上，遵循“浅层直通优先”，禁止对单步可直接完成的动作强行做深层多级拆解。

---

## 4. 分阶段开发目标（M1–M3）

- **M1（官方参考 L1 IK 技能包 + `v0.1` 闭环演示）**：
  - 基于 RoboTwin 2.0 MPLib/CuRobo 接口完成零特权的 L1 参考 `skill_executors/`（支持 `pick / place / open / close / press / push / bimanual_sync / inspect`），仅通过 `LowLevelAction` 驱动仿真并返回弱参考 `ExecutionFeedback`；
  - 跑通 `Dynamic Hypergraph Agent v0.1`（外置工作区 + 按需拆解 + 执行后交叉验证 + 四级归因局部修复）及 `Flat ReAct` 基线，在 `B-A` MVP 场景完成首轮端到端联调。
- **M2（混合剪枝 + 条件记忆 + 全量外部基线）**：
  - 补全 LLM Reviewer 语义审查与 ExpeL/AutoGuide/ACE 增量经验记忆（含 Macro-Hyperedge 沉淀）；
  - 完成全部 4 个外部基线（`Greedy/HTN`、`Flat ReAct`、`LATS`、`Static Hypergraph`），在 Track B 跑出显著优于基线的表现。
- **M3（跨本体迁移至 Track A + 四项消融）**：
  - 扩展 L1 执行器支持 Track A 轮臂导航与家电交互，**不改超图核心算法**跑通 `H1–H4`；
  - 完成全部 4 项核心内部消融实验并输出统计分析。

---

## 5. 可量化验收条件（Definition of Done）

1. **严格隔离合规**：代码静态扫描确认 `agent/` 下任意文件均无 `import benchmark` 或读取 `configs/` 行为，且仅凭 `RealWorldObservation`（纯视觉 + 本体 + UI）即可运行。
2. **`B-A` 动态演化可观测实证**：在 `B-A` 旗舰场景的端到端日志与可视化输出中，必须可清晰观测到至少以下两项核心行为：
   - **动态节点细化**：打开礼盒视觉发现内部旧填充物后，原地炸开清理子节点；
   - **交叉验证与新协同发现**：识别单臂扣/拧盒盖时的打滑或抓空误报，动态增补双臂按压固定尾节点完成闭合。
3. **`C0` 零过度拆解**：在 `C0` 简单对照任务上，超图拆解深度保持为浅层直通（不产生冗余多级子任务），步数开销接近人类参考轨迹。
4. **跨本体零核心改动**：同一套 `hypergraph_agent/` 核心代码通过切换 `EmbodimentProfile` 与 L1 执行器，同时跑通 Track B（`B-A`）与 Track A（`H1` / `H4`）。
5. **基线与消融完备性**：4 个外部基线与 4 个内部消融均可在 `eval/` 统一脚本下无报错跑完全部对应测试集。

---

## 6. 跨组协作接口契约

| 方向 | 对接对象 | 交付物 / 输入物 |
|---|---|---|
| **从线 1 接收** | 引擎与接口组 | `env_interface` 接口包、Track A / Track B 的标准化仿真环境句柄 |
| **从线 2 接收** | 场景与评测组 | 公开测试场景 ID 列表、语言指令与 `eval/` 注册适配器接口 |
| **向线 2 交付** | 场景与评测组 | 符合统一 `AgentPolicy` 规范的可运行 `HypergraphAgent` 与 4 个对比基线（供 `eval/` 统一调度打分） |
