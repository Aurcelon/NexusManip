# Track A：全屋轮臂移动操作赛道设计（OmniGibson）

## 1. 仿真底座与本体设定

- **底座选择**：**OmniGibson（BEHAVIOR-1K）**，基于 Isaac Sim，原生提供多房间家庭布局、大量交互式铰接家电与扩展物理/语义状态（`dirty/clean`、`wet/soaked`、`cooked`、`toggledOn`、`open`、温度及流体倾倒）。
- **机器人本体**：轮式移动双臂机器人（如 **TIAGo**、**R1 / R1Pro**），对外暴露 L0 底盘速度、躯干与双臂/夹爪控制接口。
- **有头本地调试 $\rightarrow$ 云端无头并发协议**：严格解耦 GUI 渲染与仿真步进，支持通过配置一键切换 `headless=True/False` 并固定相机离屏渲染分辨率与随机种子，确保本地台式机有头调通的场景可无缝迁移至云端集群高并发评测。
- **异步家电时间步缩放约定**：**保持机器人动作 1:1 真实物理仿真时间**（不做全局时钟倍速，避免破坏真实动力学节奏）；改为**按比例缩短家电运行周期并在任务指令与面板 UI 中显式告知**（如快洗/快煮模式：洗衣机 `180s`、洗碗机 `150s`、电饭煲 `120s`、扫地机 `90s`，任务总限时 `300s`）。串行等待总时长（`540s`）必超时，异步并发启动即可压入时限内。
- **物理与状态混成规则**：物体碰撞、门扇扫掠挡道、浇水洒溅及视觉遮挡由物理引擎原生处理；家电耗时周期通过外显面板倒计时推进结算。

---

## 2. 场景族规划（H1–H4）

| 场景族 ID | 开放任务指令示例 | 核心家电与环境要素 | 主导耦合与动态机制 |
|---|---|---|---|
| **H1 厨房备餐与清洁** | “把米饭煮上，把脏碗放进洗碗机洗净，把厨房台面收拾干净” | 电饭煲、洗碗机、水槽、沥水架、碗柜 | 共享水槽冲突（C2）、洗碗机门下翻扫掠挡通道（C5）、机内预满载干净碗触发动态拆解（D1）、洗碗机故障时切手洗替代（C4） |
| **H2 客厅整理与洗衣扫地** | “把客厅地面彻底清扫干净，并把脏衣服洗了” | 洗衣机、扫地机、脏衣篮、茶几、充电线 | 共享前置节点（地上脏衣）、充电线缠绕扫地机报错触发失败归因与清线细化（D1）、茶几椅凳阻挡扫地路径（C5） |
| **H3 阳台照护与桌面维护** | “给缺水绿植浇水、擦净桌面污渍并收好杂物” | 阳台盆栽、水龙头、储物柜、抹布、花洒 | 默认花洒缺失或漏水假凭借物（C4/扰动）、脏抹布传染不能擦净盘（C7）、浇水溢洒未垫托盘弄脏地面（C1） |
| **H4 限时迎客大整理与备餐（旗舰）** | “300 秒后客人来访，请用快洗/快煮模式把客厅地面扫净（扫地机 90s）、把脏衣服（洗衣机 180s）和脏碗（洗碗机 150s）洗净、把米饭煮上（电饭煲 120s），并给阳台绿植浇水” | 上述全套家电 + 跨房间协作链路 | **全耦合大考**：长周期设备异步并发（C3）+ 共享水槽（C2）+ 浇花/扫地 Clobbering（C1）+ 隐含线缆/满载阻断（D1）+ 大量无关家居干扰物（C4） |

---

## 3. 旗舰场景 H4 动态超图演化示意

下图示意 Agent 在真实交互中如何通过**共享节点**串联跨支线任务，以及如何在报错与探索后**在线炸开粗节点**与**发现开放替代超边**（虚线箭头表示运行期触发的动态归因、冲突约束或隔离保护关系）：

```mermaid
flowchart LR
    G["目标: 300s内完成迎客整理与备餐"]

    subgraph VacuumBranch["客厅清扫支线"]
        PickClothes["共享节点: 捡起客厅地上脏衣"]
        ClearBox["清移快递盒"]
        RunVacuum["粗节点: 启动扫地机"]
        AttrTangle["反馈 APPLIANCE_JAMMED: 滚刷被线缠住"]
        PickCord["动态细化插入: 收起地上充电线"]
        RunVacuum -.->|"报错触发归因"| AttrTangle
        AttrTangle --> PickCord
        PickCord --> RunVacuum
    end

    subgraph LaundryBranch["洗衣机支线 (180s异步)"]
        LoadWasher["装入脏衣并投放洗衣液"]
        StartWasher["启动洗衣机异步运行"]
        PickClothes --> LoadWasher
        LoadWasher --> StartWasher
    end

    subgraph KitchenBranch["厨房备餐与洗碗支线 (共享水槽)"]
        CheckSink["协调共享资源: 水槽占用排程"]
        TempStack["将脏碗暂放台面空区 (防堵水槽)"]
        WashRice["淘米与内胆装水"]
        StartCooker["启动电饭煲 (120s异步)"]
        OpenDW["粗节点: 使用洗碗机"]
        FoundFull["视觉发现: 机内满载干净碗"]
        UnloadDW["动态炸开: 取出干净碗放碗柜"]
        LoadDW["装入脏碗并启动洗碗机 (150s异步)"]

        CheckSink --> TempStack
        TempStack --> WashRice
        WashRice --> StartCooker
        OpenDW -.->|"打开后视觉发现"| FoundFull
        FoundFull --> UnloadDW
        UnloadDW --> LoadDW
    end

    subgraph PlantBranch["阳台浇花支线 (开放替代与防破坏)"]
        CheckCan["尝试寻找并使用浇花壶"]
        BadCan["发现缺失或漏水假凭借物"]
        AltCup["新协同发现: 检索开放物 -> 借用洁净大水杯"]
        GetWater["去水槽接水 (须避开污染与水槽占用)"]
        PadTray["防破坏保护: 检查或垫好花盆底托盘"]
        WaterPlant["完成浇花 (保护地面不被弄湿)"]

        CheckCan -.->|"失效"| BadCan
        BadCan --> AltCup
        AltCup --> GetWater
        CheckSink -.->|"资源与洁净度约束"| GetWater
        GetWater --> WaterPlant
        PadTray --> WaterPlant
    end

    StartVacuumDone["客厅地面洁净且保持干燥"]
    PickClothes --> RunVacuum
    ClearBox --> RunVacuum
    RunVacuum --> StartVacuumDone
    WaterPlant -.->|"先于清扫或托盘隔离防 Clobber"| StartVacuumDone

    StartVacuumDone --> G
    StartWasher --> G
    StartCooker --> G
    LoadDW --> G
    WaterPlant --> G
```

---

## 4. H4 里程碑计分节点示例（用于得分曲线报告）

- `M1` 客厅地面线缆与障碍清理完成
- `M2` 脏衣物全部进入洗衣机且洗衣机成功启动
- `M3` 电饭煲内胆淘米加水就位且已启动烹煮
- `M4` 洗碗机旧碗腾空归位且脏碗装入启动
- `M5` 阳台绿植获得有效浇水（且容器洁净未引发污染）
- `M6` 客厅清扫完成（**持续监测**：若后续浇花洒水弄湿地面，`M6` 实时回退为 `False`，分数曲线显式跌落并记录 Clobbering 惩罚）
- `M7` 全部异步家电在 300 秒限时内正常结束运行
