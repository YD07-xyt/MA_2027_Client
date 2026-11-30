# RM27 自定义终端技术方案

本文定义面向 **RoboMaster 2027 机甲大师超级对抗赛（RMUC 2027）** 的自定义终端、独立模拟器及开源工程体系的整体技术方案。

系统分层架构总览见 [rm27-architecture.drawio](rm27-architecture.drawio)。

> 协议与规则依据：《RoboMaster 2027 机甲大师超级对抗赛比赛规则手册 V1.0.0》、《RoboMaster 2027 机甲大师高校系列赛通信协议 V1.0.0》、《RoboMaster 2027 机甲大师高校系列赛机器人制作规范手册 V1.0.0》。实际赛事运行以官方最新版本与答疑为准。
维度	DiffPhysDrone	EGO-Planner
感知输入	极低分辨率深度图（如 12×16）	通常为较高分辨率深度图或点云，用于构建局部地图或距离场
核心模型	仅3层的超轻量CNN，参数总量约 2MB	复杂的非线性优化求解器，迭代计算B样条轨迹的控制点
计算流程	单次神经网络前向传播，无迭代优化环节	每一规划周期内多次迭代优化，以平衡碰撞、平滑性和动力学代价
物理建模	训练时使用简化的质点动力学模型，而非完整的无人机动力学	优化中显式考虑无人机动力学约束（速度、加速度、加加速度）
部署平台	极廉价嵌入式平台（如 150元级别），无需GPU	通常需要性能更强的CPU进行数值优化计算
---

## 1. 系统定位与赛场合规边界

### 1.1 系统定位

RM27 自定义终端是一套面向操作间部署的多角色桌面终端系统，统一承载**机器人状态监测、第一视角与辅助视角低延迟图传、战场态势决策、赛事指令交互与自定义控制输入**：

- **重装操作手终端（双屏）**：支持能量单元装配引导、模块化 42mm 发射机构解锁/安装监测、15s 战亡脱离缓冲提示、60B 自定义外设控制输入与双屏视图。
- **步兵操作手终端（单屏）**：支持性能体系选择、低延迟第一视角 HUD、超热量断流提示与小地图高亮、增益点/远程分场景补弹与快捷战术大地图。
- **指挥手终端（双屏）**：支持全局控制度（CP）与四阵地争夺态势、28m × 15m 新场地战术地图、`MapClickCmd` 地图标定、飞镖闸门与目标控制、哨兵自动/半自动控制及干预确认，以及副屏全队多视角态势汇聚。

### 1.2 核心设计原则

1. **赛场稳定优先**：核心链路零隐式依赖，任何扩展能力（互联总线、时间线落盘、硬件加速、自定义扩展解析）均可独立开关与优雅降级。
2. **严格单向边界**：协议定义、领域状态、传输适配、视频管线、界面展示与离线模拟之间以 CMake Target 固化编译边界。
3. **单一协议真相源**：客户端 C++ 与模拟器 Python 从同一份 canonical `.proto` 生成，以 Descriptor 与 Wire Golden 测试保证零漂移。
4. **受限动作默认安全**：QML 不得直接发布 MQTT Topic 或拼接原始负载；所有上行赛事动作必须经由强类型 `ActionFacade` 完成状态校验、限频和人工授权。

### 1.3 赛场合规硬约束

依据《2027 机器人制作规范手册》2.1.7 节（S42、S46–S50）与《2027 比赛规则手册》3.3.1、4.5.3 节：

| 约束条目 | 官方要求 | 软件与工程落地手段 |
| --- | --- | --- |
| **S42 无商业露出** | 自定义终端软硬件及 UI 不得展示任何赞助商品牌、标识或广告语 | 提供 `MatchSafeMode` 赛场模式与发布期资源扫描门禁，拦截未登记图片/文本 |
| **S50 禁用无线** | 自定义终端不得使用任何无线发射/接收装置 | 互联总线严格绑定有线以太网卡接口，启动自检告警无线网卡活跃状态 |
| **S46 接口与硬件** | 图传采用 UDP，赛事数据采用 MQTT + Protobuf；工作电压 ≤ 30V，收纳 ≤ 600×600×600mm | 客户端仅开放标准 RJ45 端口接入，提供离线网卡与连接预检脚本 |
| **4.5.3 操作间布置** | 地面操作手与指挥手物理隔离；重装操作手、指挥手各配 1 台 1920×1080 官方 HDMI 副屏 | 原生双屏窗口布局管理 + 操作间有线互联总线，弥补物理隔离下的信息差 |

---

## 2. 模块化分层与编译边界

生产代码按 6 个独立 CMake Target 组织，依赖方向严格受控：

```text
rm27_protocol       Canonical Proto3 生成代码、反腐败领域 DTO、Wire 编解码器
rm27_domain         纯 C++ 领域 Store 集群、规则引擎、战术分析、JSONL 时间线（不依赖 Widgets/QML/Protobuf）
rm27_transport      独立 MQTT Worker 线程、Topic 路由、声明式限频器、TerminalMeshBus、CustomInputBridge
rm27_video          UDP HEVC 重组、CustomByte H.264 恢复、硬件解码抽象与画质衰减感知
rm27_presentation   只读 Qt/QML ViewModel 投影与强类型 ActionFacade
rm27_app            双屏窗口编排、角色化 QML/Widgets、队列化语音播报与应用组合根
```

### 依赖约束规则

- `rm27_domain` 不得 `#include` 任何 `.pb.h`、Qt Widgets、QML 或网络库头文件。
- `rm27_transport` 与 `rm27_video` 不得感知页面布局、弹窗逻辑或角色界面状态。
- `rm27_presentation` 对 UI 只暴露只读 `Q_PROPERTY` 与强类型 `Q_INVOKABLE` Action，禁止暴露通用 `publish(topic, bytes)` 接口。
- `sim/`（独立模拟器）、`tests/`（自动化测试）、`tools/release/`（发布门禁）与可选 `devhooks/` 均不得成为正式客户端的运行时依赖。

---

## 3. 协议契约与通信设计

### 3.1 官方通信接入参数

- **MQTT Broker**：服务器固定地址 `192.168.12.1:3333`，自定义终端地址 `192.168.12.2`，`clientID` 填入所连接机器人对应 ID；协议使用 MQTT 3.1.1（最高 QoS 1），Topic 名即 Protobuf 消息名。
- **UDP 图传**：监听本地 `3334` 端口，接收 1920×1080 @ 60fps HEVC（H.265）裸码流，无重传；单包最大 1400 字节，前 8 字节为大端固定包头（`FrameID:2B + SliceID:2B + TotalBytes:4B`），单包有效载荷最大 1392 字节。
- **机器人与选手端 ID 映射**：

| 编号（红 / 蓝） | 身份定义 | 选手端 ID（红 / 蓝） | 终端角色定位 |
| --- | --- | --- | --- |
| `1` / `101` | 重装机器人 | `0x0101` / `0x0165` | 重装双屏终端 |
| `2` / `102` | 保留位 | `0x0102` / `0x0166` | 不分配活动车辆 |
| `3, 4` / `103, 104` | 步兵机器人 | `0x0103, 0x0104` / `0x0167, 0x0168` | 步兵单屏终端 |
| `6` / `106` | 空中系统（含机库） | `0x0106` / `0x016A` | 指挥手双屏终端 |
| `7` / `107` | 哨兵机器人 | — | 由指挥手通过指令干预 |
| `8, 9` / `108, 109` | 飞镖系统 / 雷达系统 | — | 飞镖由指挥手操控；雷达上行位置 |
| `10, 11` / `110, 111` | 基地 / R 前哨与 B 前哨 | — | 战场核心建筑 |

### 3.2 官方 32 条 MQTT Topic 分组契约

所有消息均在 `src/protocol/proto/rm27.proto` 中统一声明为 **Proto3 `optional` 显式存在性**（避免标量零值如 `operation=0`、`sentry_control=0` 在线格式中被省略）：

| 分组 | Topic 列表 | 方向 | 频率 / 限频 |
| --- | --- | --- | --- |
| **实时操控上行** | `KeyboardMouseControl`、`CustomControl`（最大 60B） | 终端 → 图传 → 机器人 | ≤ 75Hz |
| **全局赛事与胜负** | `GameStatus`（5Hz）、`GlobalUnitStatus`、`GlobalLogisticsStatus`、`GlobalSpecialMechanism`（1Hz）、`Event`（触发） | 服务器 → 终端 | 1~5Hz / 触发 |
| **单车与模块状态** | `RobotDynamicStatus`（10Hz）、`RobotStaticStatus`、`RobotModuleStatus`、`RobotInjuryStat`、`RobotRespawnStatus`、`RobotPosition`（1Hz）、`Buff`（触发+1Hz）、`PenaltyInfo`（触发） | 服务器 → 终端 | 1~10Hz / 触发 |
| **地图、雷达与路径** | `MapClickInfo`、`RadarInfoToClient`、`RobotPathPlanInfo`（下行触发）；`MapClickCmd`（上行：指挥手 ≤ 2Hz / 半自动操作手 ≤ 0.33Hz） | 双向 | 触发限频 |
| **机载自定义流** | `CustomByteBlock`（机器人 `0x0310`，最大 300B） | 机器人 → 图传 → 终端 | ≤ 50Hz |
| **系统控制与同步** | `CommonCommand`、`AssemblyCommand`、`RobotPerformanceSelectionCommand`、`RuneActivateCommand`、`DartCommand`、`SentryCtrlCommand`（上行 ≤ 10Hz）；`TechCoreMotionStateSync`、`RobotPerformanceSelectionSync`、`RuneStatusSync`、`SentryStatusSync`、`DartSelectTargetStatusSync`（1Hz）、`SentryCtrlResult`（触发） | 双向 | 1Hz / ≤ 10Hz |

### 3.3 反腐败 DTO 映射与协议勘误防御

1. **8 槽数组规范化**：
   - `GlobalUnitStatus.robot_health` / `robot_bullets` 严格按 8 槽 `[己方 1, 3, 4, 7, 对方 1, 3, 4, 7]` 解包。
   - `RadarInfoToClient` 严格按 8 槽 `[对方 1, 3, 4, 7, 己方 1, 3, 4, 7]` 解包（坐标单位 cm → m）。
2. **语义清晰化转换**：
   - `GlobalUnitStatus` 字段 3（`base_shield`）与字段 8（`enemy_base_shield`）在 DTO 层映射为 `allyBaseControlState` / `enemyBaseControlState`（`1=原方完全控制, 2=对方临时控制`）。
   - 字段 4/5（`outpost_R_*`）与字段 9/10（`outpost_B_*`）同时保留物理侧（R/B）与按本方阵营换算的战术视角属性；状态枚举 `1~4` 对应己方完全 / 己方临时 / 对方临时 / 对方完全控制。
   - 新增字段 15/16（`total_CP_ally`、`total_CP_enemy`）作为累计控制度核心字段；`GameStatus.end_reason` 按 `1=基地被摧毁, 2=控制度, 3=全队总攻击伤害, 4=全队总剩余血量, 5=平局, 6=异常终止, 7=主裁判判定` 解析。
   - `GlobalSpecialMechanism` 保留 `mechanism_time_sec` 的正负符号（`mechanism_id` 3–6 对应 R/B 前哨与基地阵地激活计时：`<0` 对方推进、`>0` 己方推进、`0` 无变化）。
   - `RobotModuleStatus` 字段 11 映射为重装专属的 `modular42mmPermission`（0/1）；`RobotDynamicStatus` 字段 4 作为 `reserved` 忽略不显示。
3. **官方手册 V1.0.0 已知勘误防御**：
   - `MapClickInfo` / `MapClickCmd` 在文档 2.2.17/2.2.18 中表格编号 3/6（type/mode）与 `.proto` 定义（`mode=3, type=6`）存在不一致；
   - `RadarInfoToClient` 在文档 2.2.19 代码块存在语法笔误（应为 `repeated RadarSingleRobotInfo robot_info = 1;`）。
   - 方案在 `rm27_protocol` 中维护独立的 `WireCompatibilityProfile` 与赛事引擎实测抓包 Golden Fixtures，确保在官方发布勘误小版本时仅更新适配配置即可通过回归测试。

### 3.4 自定义双向载荷复用协议

- **上行 `CustomControl`（60B @ 75Hz）**：`CustomInputBridge` 将外接 USB HID 手柄、机械臂主手串口数据或快捷宏打包为带 `version(1B) + mode(1B) + seq(1B) + payload(55B) + crc16(2B)` 的定长帧。
- **下行 `CustomByteBlock`（300B @ 50Hz）**：定义统一轻量包头 `magic(2B) + channel_type(1B) + seq(1B) + payload_len(2B) + body + crc8(1B)`，显式路由三类通道，取代按包长猜测的方式：
  - `0x01`：辅助视角 H.264 视频分片（供重装机械臂视角或副相机解码）；
  - `0x02`：机器人底层实时遥测（超级电容百分比、云台底盘角、摩擦轮/自瞄锁敌状态、42mm 距上次发射秒数等）；
  - `0x03`：雷达与自适应装甲扩展态势（可选，转发 `0x020E` 加固圆心/半径/剩余次数及弹丸命中散布统计）。

---

## 4. 操作间多终端有线互联总线（`TerminalMeshBus`）

利用《2027 比赛规则手册》3.3.1 节允许“操作间内所有自定义终端互相有线连接通信”的特性，设计可选的纯有线互联模块 `TerminalMeshBus`：

- **传输机制**：仅绑定配置指定的有线网卡（LAN 静态网段），采用低开销 UDP 组播/点对点传输 Protobuf 快照帧（默认 10Hz 心跳与状态同步，单帧 < 512B）。
- **核心能力**：
  1. **全队动态状态补盲**：官方 `RobotDynamicStatus`（实时热量、血量、剩余发弹量、脱战倒计时、远程补给许可）仅下发给本车终端；通过 `TerminalMeshBus` 汇集后，指挥手终端可获得全部 3 台地面操作车的实时战斗状态。
  2. **多路副视角接力**：支持将各操作手主图传低码率重编码/抽帧流（如 640×360 @ 15fps）转发至指挥手副屏，在超热断流或飞镖遮挡场景下提供辅助视野参考。
  3. **自适应装甲与雷达情报共享**：可选接收经机器人/雷达中转的装甲加固圆区与命中率数据，在全队共享展示。
- **安全与降级边界**：
  - `TerminalMeshBus` **严格为只读态势通道**，不承载、不代理任何跨站上行裁判指令；
  - 节点离线超过 500ms 自动标记为 `stale`，无互联网络时自动静默关闭，单机功能不受任何影响。

---

## 5. 低延迟视频流水线与后勤衰减感知

### 5.1 双路视频处理管线

- **主图传链路**：`UDP :3334` → `UdpFrameAssembler`（8B 大端头解析、分片超时清理、乱序与丢包连续性统计）→ `IVideoDecoder`（HEVC）→ 零拷贝纹理/帧缓存 → 渲染控件。
- **辅助图传链路**：`CustomByteBlock (channel=0x01)` → `H264StreamRecoveryPolicy`（参数集 SPS/PPS 缓存、丢包检测与持续无画面重置）→ `IVideoDecoder`（H.264）→ 副屏/画中画渲染。

### 5.2 硬件解码抽象与线程安全

- 提供统一解码后端探测顺序：Linux（`VAAPI` / `NVDEC`）→ Windows（`D3D11VA`）→ macOS（`VideoToolbox`）→ FFmpeg 多线程软解兜底；配置可强制指定后端，支持双屏 1080p60 稳定输出。
- 严格遵守解码线程退出不变量：先关闭数据源 → 唤醒并清空待解码队列 → 有界等待线程回收 → 销毁解码上下文。

### 5.3 基地后勤衰减与画质状态感知

依据规则 5.6.1 表 5-19，当己方基地血量（上限 10000）损失 $\Delta$ 时，后勤系数 $\lambda = 1 - \frac{\Delta}{20000}$：

- 复活所需读条按 $x / \lambda$ 延长；
- 补给区回血速率、远程兑换血量比例与机器人交互带宽按 $x \cdot \lambda$ 衰减；
- **官方与自定义终端图传分辨率按 $x \cdot \lambda^2$ 降采样**。

视频诊断层与 HUD 实时计算并展示当前 $\lambda$ 与等效分辨率比例 $\lambda^2$，帮助操作手直观区分“基地受损导致的规则降清”与“链路丢包异常”。

---

## 6. 领域状态模型、规则引擎与战术分析

### 6.1 正交领域 Store 集群（`rm27_domain`）

将原本单体状态中心拆分为 6 个独立职责 Store，均通过不可变快照或细粒度信号向外通知：

1. **`MatchClockStore`**：比赛阶段（未开始 / 3 分钟准备 / 15 秒自检 / 5 秒倒计时 / 7 分钟比赛 / 结算）、剩余/已过时间、暂停状态、比分与 `end_reason`。
2. **`BattlefieldControlStore`**：
   - 维护 R/B 前哨阵地与 R/B 基地阵地的控制状态（完全控制 / 临时控制）及 `GlobalSpecialMechanism` 带符号占领计时；
   - 维护双方实时控制度增量（双前哨全控 `+1 CP/s`、双基地全控 `+3 CP/s`）与累计 `total_CP_ally` / `total_CP_enemy`；
   - 实时计算 CP 差值与**按当前增速在剩余时间内的胜负反转窗口**。
3. **`UnitRosterStore`**：
   - 维护 8 车标准阵容（红 `1,3,4,7` / 蓝 `101,103,104,107`）、基地（10000 HP）、R/B 前哨（1000 HP，易主重建后 500 HP）；
   - 融合官方 MQTT、雷达 8 槽坐标与 `TerminalMeshBus` 队友动态状态，为每个字段附加 `DataFreshnessGuard`（`fresh` / `degraded` / `stale`）。
4. **`HeavyAndTechCoreStore`**：
   - 跟踪重装机器人等级（开局 1 级 400 HP → 1/2/3 级装配升至 5/7/10 级，对应 450/500/600 HP）及前 3 分钟 50% 防御窗口；
   - 跟踪科技核心 1–4 级位姿/放入/平移/旋转步骤与 `remain_time_all` / `remain_time_step`；
   - 响应 `Event 14` 触发 **15 秒战亡强制退出缓冲期倒计时**（仅 42mm 断电，提示操作手迅速控制底盘/云台撤离科技核心）；
   - 跟踪 `modular_42mm` 权限与 `Event 16`（成功安装），并在未完成三级装配前实时计算动态兜底解锁时间：
     $$t_{\text{unlock}} = 300 - \frac{M}{50} - \frac{2N}{3}$$
     其中 $M$ 为本局对方与己方基地血量差的历史最大值，$N$ 为本局对方与己方累计控制度差的历史最大值。
5. **`LogisticsAndBuffStore`**：
   - 跟踪剩余/累计金币、全队兑换上限（17mm 1000 发 / 42mm 100 发）、远程兑换 6s 生效倒计时；
   - 区分**增益点非远程兑换**（17mm 最小 10 发 / 10 金币；42mm 最小 1 发 / 10 金币）与**脱战远程兑换**（17mm 最小 100 发 / 150 金币；42mm 最小 10 发 / 150 金币）；
   - 实时预估远程回血费用 $50 + \lceil\frac{420 - t}{60} \times 20\rceil$ 与立即复活费用 $\lceil\frac{420 - t}{60}\rceil \times 80 + \text{level} \times 20$；
   - 跟踪全套 Buff（攻击、防御/易伤、冷却、功率、回血、远程补弹、地形跨越预备）、哨兵 3 姿态及每种强化姿态 15s 累计上限、飞镖闸门与 5 类目标状态。
6. **`EventAndRuleEngine`**：
   - 解析 `Event` 1–16 全部官方事件；
   - **配置化定时规则引擎（`rules_rm27.json`）**：外置全部时间节点与常量（小符 6:59/5:30、大符 4:00/2:45/1:30、飞镖闸门 6:30/3:00、科技核心解锁 6:00/5:00/4:00、4:00 关键转折点：前哨停转/重装减伤结束/可占敌方堡垒/脱战补给区 25% 回血、金币发放节点、射速上限 17mm=25m/s & 42mm=16.5m/s、飞镖遮挡时长 10/5/3/2s 及移动目标 10s），便于赛季阶段微调参数而无需改动核心代码。

### 6.2 战术分析与 JSONL 时间线存储

- **`TacticalTimelineStore` + `BattlefieldSnapshotSampler` + `BattlefieldHistory`**：
  - 按场次滚动写入 append-only JSONL（`manifest.json`、`events.jsonl`、`samples.jsonl`、`derived.jsonl`、`commands.jsonl`），高频视频原始载荷不落盘；
  - `BattlefieldHistory` 在内存中维护滑动时间窗，为 UI 提供真实历史趋势曲线（无样本时显式显示“等待数据”，不使用静态假曲线）；
  - 支持离线加载历史 JSONL 直接驱动客户端回放复盘与自动化集成测试。
- **`TacticalAnalyzer`（CP 优先决策模型）**：
  - 综合 **CP 控制度差值与速率、四阵地激活进度、基地血量与 $\lambda$ 阈值、重装 42mm 解锁窗口、敌方低血量与雷达易伤标记** 产生带置信度与规则追溯信息的战术建议，并保留防抖确认机制。

---

## 7. 双屏多角色交互与线程安全模型

### 7.1 线程与生命周期模型

| 执行上下文 | 承载对象 | 核心不变量 |
| --- | --- | --- |
| **Qt 主线程** | UI、ViewModel、`ActionFacade`、领域 Store 写入口 | 严禁阻塞 I/O、秒级连接等待或重解码操作 |
| **独立 MQTT Worker 线程** | 独占 `MQTTClient` 句柄与连接状态机 | 携带单调递增 `sessionToken`；连接、发布、断开、销毁全串行执行，迟到回调按 token 丢弃 |
| **UDP/视频接收与解码线程** | `UdpFrameAssembler`、HEVC/H.264 解码器 | 停止前先断数据源再退出循环，帧所有权清晰移交 |
| **外设与 Mesh 工作线程** | `CustomInputBridge`、`TerminalMeshBus` | 异常自动隔离与重连，退出可重复调用且有界回收 |

### 7.2 多角色双屏交互布局

- **`DisplayLayoutManager`**：通过 `QGuiApplication::screens()` 自动发现主屏与官方 1920×1080 HDMI 副屏；无副屏时自动折叠为热键切换浮层（如 `M` 键全屏战术地图）。
- **重装操作手视图**：
  - 主屏：第一视角图传、42mm 热量与 16.5m/s 射速监控、连续 4s 未发弹屏蔽提示、超热量断流自动突出小地图与自定义 UI；
  - 副屏：科技核心 1–4 级装配进度与灯效/步骤引导、15s 战亡脱离倒计时横幅、模块化 42mm 解锁倒计时、机械臂副视角画面与战术地图。
- **步兵操作手视图**：
  - 单屏：第一视角图传、准星/热量/60J 缓冲能量防断电预警、赛前性能体系选择（爆发/冷却、血量/功率）、增益点与远程分场景兑换面板、一键战术地图覆盖层。
- **指挥手视图**：
  - 主屏：全屏战术态势页——顶部突出 **CP 累计控制度与双方基地 10000 HP / $\lambda$ 系数**、R/B 四阵地实时占领进度条、新版 **28m × 15m 场地底图**（标注公路/高地隧道、制高点、机库平台、工作台与补给区）、`MapClickCmd` 地图标定、飞镖控制面板、哨兵自动/半自动及 50 金币干预二次确认面板；
  - 副屏：由 `TerminalMeshBus` 汇聚的全队实时动态状态卡、多路副视角视频矩阵与 CP/经济真实趋势曲线。

---

## 8. 独立模拟器架构（`sim/`）

模拟器保持为独立 Python 进程，通过官方 MQTT + UDP 与客户端交互，内部按清晰分层重构：

```text
sim/server/
├── domain/          # 纯 Python RM27 规则引擎（无网络依赖，支持固定时钟注入）
├── application/     # 统一命令与事件调度服务（Web 与 MQTT 共享唯一规则入口）
├── transports/      # MQTT 发布/订阅、UDP HEVC 视频流与工业相机推流器
├── api/             # FastAPI + Socket.IO 路由与输入校验
├── web/             # 28×15m 新场地 Web 控制台（支持四阵地/CP/重装装配联调）
├── app.py           # create_app(settings, deps) 工厂与确定性 lifespan 回收
└── main.py          # CLI 入口
```

### 模拟器覆盖的 RM27 核心机制

- 8 车标准阵容（`1,3,4,7` × 2）、10000 血基地与后勤衰减系数 $\lambda$（并支持在模拟视频流中按 $\lambda^2$ 动态降采样，真实复现赛场观感）；
- R/B 前哨与基地阵地 5 秒占领、未满倒退、双方同占暂停状态机，以及前哨击毁易主重建 500 血、每秒 CP 结算与超时 CP 胜负判定；
- 重装 1–4 级科技核心装配模拟、战亡 15s 脱离缓冲、模块化 42mm 动态解锁与安装事件；
- `MapClickCmd` / `MapClickInfo` 双向闭环、飞镖闸门与遮挡计时模拟、哨兵姿态与 50 金币干预计费模拟。

---

## 9. 开源工程化、质量门禁与分阶段实施路线

### 9.1 质量门禁与发行体系

- **协议契约测试**：CI 自动校验 `src/protocol/proto/rm27.proto` 生成的 C++ 与 `sim/rm27_pb2.py` Descriptor 一致性，对全部 32 条消息执行双端 Wire Golden（重点覆盖 `optional` 零值显式编码）。
- **无硬件回归测试**：使用录制的 JSONL 场次样本驱动 `rm27_domain` 与回放测试，覆盖 8 槽映射、CP 结算、$\lambda$ 衰减、重装 42mm 解锁、带符号占领计时与兑换规则。
- **跨平台发行升级**：将大体积位图动画替换为轻量 QML 矢量动效/压缩媒体，完善 CMake `install()` 安装树与干净环境 smoke test，在源码归档之上扩展 **Linux AppImage/deb、Windows ZIP、macOS DMG 与 Docker 现场镜像**，全产物自动生成 SPDX SBOM、`SHA256SUMS` 与第三方许可证清单。
- **合规与发布检查**：扩展 `tools/release/` 检查集，自动校验文档链接、QML Lint、版本单一真相源、资产授权台账与 S42 无商业露出规则。

### 9.2 分阶段实施里程碑

| 阶段 | 核心交付物 | 验收门禁（Definition of Done） |
| --- | --- | --- |
| **P0：协议与编译边界冻结** | 落地 `rm27.proto`（32 条全 `optional`）+ 反腐败 DTO 层 + `protocol_manifest.json`（2027 V1.0.0）；完成 6 个 CMake Target 拆分与 `MqttWorkerThread` 线程模型重构 | 32/32 Descriptor 与 C++/Python Wire Golden 全绿；MQTT 快速重连/切车/退出压力测试零泄漏 |
| **P1：核心业务与模拟器闭环** | 落地 6 个领域 Store、`rules_rm27.json` 规则引擎、8 车与四阵地/CP/重装 42mm 逻辑、新版 `MapClickInfo`/`MapClickCmd` 闭环及重构后的独立 `sim/` | 客户端连接模拟器跑通完整 7 分钟赛程（CP 胜负、前哨易主、重装装配与 42mm、飞镖遮挡），CTest + pytest 全绿 |
| **P2：双屏终端与操作间互联** | 落地 `DisplayLayoutManager` 双屏布局、重装/步兵/指挥手三套角色化 QML、28×15m 新场地底图、`TerminalMeshBus` 有线互联、`CustomInputBridge`（60B 外设）与 JSONL 时间线/回放 | 双屏 1080p60 稳定无掉帧；多实例纯有线互联同步延迟 < 30ms；JSONL 录制与确定性回放测试通过 |
| **P3：实测验收与开源发布** | 完成官方 2027 赛事引擎与图传实测（锁死 Wire Profile 与 $\lambda^2$ 表现）；完成资源瘦身、S42/S50 合规自检、中英文文档与跨平台打包发布 | 全套 `tools/release/` 门禁全绿；干净环境三平台构建/安装 smoke test 通过并产出 SBOM 与校验和 |
