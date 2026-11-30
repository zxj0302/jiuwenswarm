---
id: D-20261130-1146-swarm-replay-stage
title: Swarm 回放舞台：按时间播放多智能体协作过程
slug: swarm-replay-stage
status: draft
stage: proposals
author: Xiangju Zhu
author_email: 68637701+zxj0302@users.noreply.github.com
reviewers: []
created: 2026-11-30
updated: 2026-11-30
domain: observability
modules: [jiuwenswarm/channels/web/frontend]
tags: [trajectory, replay, team-lanes, web-ui, demo, react]
scope: 轨迹查看器（features/trajectory）新增只读的"回放舞台"视图；不改后端、不改归档格式
related: [SDD-0026, SDD-0025, SDD-0029]
type: D
files: []
---

# Swarm 回放舞台：按时间播放多智能体协作过程设计方案

## 1. 设计定位与阅读说明

轨迹查看器能把一次 Agent / Team 会话"摊开"来分析，但看不到协作是怎样随时间展开的。本文提出一个只读的**回放舞台**：用播放头沿时间轴推进，让各成员泳道依次亮起、显示正在做的事，并支持倍速、拖动和跳过空闲。读者可以先看 2.2 的场景表，再看 4 的决策，最后看 8 的验证。

本文是开发前方案。第 3 章列出的假设尚未核实，不成立时会影响哪些设计已在该章写明。

## 2. 背景、目标与范围

### 2.1 背景与问题

已核实的事实：

- 轨迹查看器在 `jiuwenswarm/channels/web/frontend/src/features/trajectory/`，数据链路是服务端记录 → `trajectoryWindow` → `trajectorySubjects` → `projector/` → `TrajectorySnapshot`（见该目录 `AGENTS.md`）。
- Team 模式下有成员泳道：`teamTrajectoryLanes.ts` 的 `buildTeamMemberLanes` 为每个成员给出 `running / completed / error / idle` 状态，`TeamTrajectoryWorkspace.tsx` 负责展示。
- 已有"归档导出与离线回放"（SDD-0026 G8，`trajectoryArchive.ts`）。核对 `trajectoryArchive.ts` 与 SDD-0026 4.2.4 后确认，这里的"回放"是**导入归档后，在同一套分析视图里静态查看**：不订阅 WS，没有播放头、没有按时间推进。
- `trajectory/timeline.ts` 有 `deriveTrajectoryTimeline`，提供 `sequence / duration / time / actual / tokens` 等时间轴模式，是静态的时间轴展示。
- 在 `trajectory/` 里搜索 `autoplay`、`isPlaying`、`requestAnimationFrame`、`playback` 没有命中播放相关代码。

问题：想向别人展示"多个 Agent 如何分工协作"时，只能让对方读表格和泳道图，或者现场跑一次真实任务。现场跑慢、不稳定、耗费模型调用。

### 2.2 目标与关键场景

| 场景 / 触发条件 | 当前行为 | 目标行为 / 可观察变化 |
| --- | --- | --- |
| 打开一个已有 Team 会话的轨迹，点击"回放" | 不支持，只有静态泳道 | 进入舞台，播放头从 0 开始，成员泳道随时间依次变为运行态，并显示当前活动（思考 / 调用某工具 / 空闲 / 完成） |
| 导入一个归档文件后点击"回放" | 只能静态查看 | 同上，离线可播放，不依赖实时连接 |
| 播放中调倍速或拖动进度条 | 不支持 | 画面立即跳到对应时刻，向前向后拖动结果一致 |
| 任务中有长时间空闲 | 时间轴按真实时间展开 | 可开启"跳过空闲"，把超过阈值的空档压缩播放 |
| 某成员出错 | 泳道显示 error | 播放到出错时刻，该泳道变为错误态并保持 |
| 轨迹没有时间信息 | — | "回放"入口置灰并提示原因 |

### 2.3 本次范围与非目标

- 本次包含：应用内回放舞台（实时会话轨迹与导入归档两种来源）、播放控制、成员泳道活动展示、累计 token 与耗时、默认隐藏正文的隐私策略、中英文文案、纯函数单测。
- 本次不包含：
  - 单文件 HTML 导出（见 D-04，作为后续阶段）。
  - 成员之间的消息箭头（见假设 A3，数据不在轨迹里）。
  - 视频录制导出。
  - 任何后端改动，以及归档格式 v3 的变更。

### 2.4 术语与上下文

- **播放头**：回放当前所处的墙钟时间点。
- **as-of 投影**：给定播放头时刻，只根据该时刻之前已发生的记录算出每个成员此刻的状态；它是播放头的纯函数，不保存历史状态。

## 3. 设计约束、假设与待决问题

- 已确认约束与依赖：
  - 前端根 `AGENTS.md`：Chrome 107 基线、Prettier、不写死产品颜色（用 `var(--color-*)` 语义变量）、SVG 用 `currentColor`、用户可见文案须同时提供中英文。
  - `features/trajectory/AGENTS.md`：纯函数模块不得引入 React、CSS module 或浏览器 API；新增可测纯模块要在 `package.json` 增加同形状的 `test:trajectory-*` 脚本；本目录文件不加 Huawei copyright 头；主题样式不得写全局选择器；`TrajectoryPanel.tsx` 是唯一有副作用的大文件，应少改。
  - 轨迹数据只在实验设置"启用轨迹诊断"（`trajectory_ui.diagnosis_enabled`）开启后产生；该入口当前属于实验功能。
- 关键假设（均未核实，开发第一步先核实）：
  - **A1** `TrajectoryCell` / 记录能提供足够的起止时间，用来算出每个成员在任意时刻的活动区间。依据：`AssistantMetricDetail` 有 `stepStartTime / completedTime`，`TrajectoryTimelineSpan` 有时间范围。若某类记录缺结束时间，该记录只作为"瞬时事件"展示。
  - **A2** 每次模型请求的 token 用量可取到，用来累加"截至播放头"的 token。不成立时舞台隐藏 token 计数，不影响其余功能。
  - **A3** 成员之间的消息（`team.message` 等）在 history 里，不一定在轨迹里。因此 M1 不画消息箭头；若 A3 实际不成立再评估。
  - **A4** 实时会话的轨迹窗口可以被舞台只读消费，不需要改 `TrajectoryPanel` 的传输逻辑。
- 待决问题：
  - 回放入口位置：放在诊断页工具栏，还是 `TeamTrajectoryWorkspace` 内。不影响数据设计，开发时按改动最小原则选择。
  - "回放"这个名字与 SDD-0026 里已有的"归档回放"同名，是否需要改叫"舞台"或"播放"以免混淆（倾向 UI 文案用"播放"，代码用 `replayStage`）。
  - 上游是否接受这类功能，计划先发 RFC issue 征求意见（见 11）。

## 4. 总体方案与设计取舍

### 4.1 方案概览

舞台只做三件事：把已有的 `TrajectorySnapshot` 按成员拆成带时间区间的活动列表；用一个播放时钟推进播放头；每一帧用纯函数 `deriveReplayFrame` 算出各成员此刻的状态并渲染。数据来源完全复用现有链路，不新增请求。

```mermaid
flowchart LR
    A["实时会话轨迹 / 导入归档"] --> B["trajectoryWindow + trajectorySubjects + projector"]
    B --> C["TrajectorySnapshot / subject groups"]
    C --> D["buildReplayTimeline: 活动区间 + 总时长"]
    E["useReplayClock: 播放头 倍速 跳过空闲"] --> F["deriveReplayFrame(playhead)"]
    D --> F
    F --> G["ReplayStage: 成员泳道 + 活动流 + 计数"]
```

箭头表示数据流向。虚线以外的 A→C 是现有能力；D、E、F、G 是本次新增。

### 4.2 关键决策

#### D-01 数据源用轨迹快照，不用 history.jsonl

- 选择与依据：轨迹快照已按成员分组（`trajectorySubjects`），带时间区间，且归档导入已能还原同一份数据，实时与离线共用一套代码。
- 代价与成立条件：依赖用户开启"启用轨迹诊断"才有数据。若未来要覆盖未开启轨迹的会话，需要重新评估 R-01。
- 实现体现：I-01、I-04；验证 SRS-V-01、SRS-V-05。
- 相关候选：R-01。

#### D-02 纯前端、只读，不改后端与归档格式

- 选择与依据：保持改动范围可控，不触碰 `openjiuwen.trajectory.archive` v3 契约与服务端接口。
- 代价与成立条件：能做的展示受限于现有数据（见 A1~A3）。
- 实现体现：I-01~I-06。

#### D-03 播放头驱动的 as-of 纯函数投影

- 选择与依据：`deriveReplayFrame(timeline, playheadMs)` 只依赖入参，所以向前、向后拖动结果一致，也容易单测，符合本目录"纯函数与 React 隔离"的约束。播放器只持有播放头，不保存逐帧状态。
- 代价与成立条件：每帧需要按播放头查区间；成员数和记录数很大时需用二分或游标。上限见 9.1。
- 实现体现：I-01、I-02；验证 SRS-V-02、SRS-V-03。

#### D-04 分阶段：先做应用内舞台，单文件 HTML 导出暂缓

- 选择与依据：先验证展示效果。独立 HTML 要把投影器和 UI 打成无后端 bundle，并处理体积与脱敏，工作量和风险都明显更大。
- 代价与成立条件：M1 只能在 JiuwenSwarm Web 里放映，不能直接发给别人。若 M1 效果好再启动 M2。
- 实现体现：本文只设计 M1；M2 另起设计。

#### D-05 隐私默认：只显示活动类别、工具名、耗时

- 选择与依据：直播和分享场景下，提示词与推理内容可能含敏感信息。舞台默认不渲染正文，"显示详情"开关默认关闭。
- 代价与成立条件：默认画面信息量少一些，靠活动类别和工具名保证可读。
- 实现体现：I-03；验证 SRS-V-06。

### 4.3 替代方案与排除理由

| 候选 / 关联决策 | 候选目的与关键差异 | 拒绝或暂缓原因 | 重新评估条件 |
| --- | --- | --- | --- |
| R-01 / D-01 | 用 `history.jsonl` 驱动回放，不依赖轨迹开关 | 我尚未核实 history 事件是否带成员级耗时和起止时间（只确认了事件含 `timestamp`）；即使可行，也要新写一套解析并与轨迹链路并存 | A1 不成立，或要求覆盖未开启轨迹的会话 |
| R-02 / D-04 | 导出视频（录屏） | 体积大、不可交互，与设计目标的"可拖动"冲突，且需要浏览器录制能力 | 出现稳定的离线渲染需求 |
| R-03 / D-01 | 在 `SwarmflowGraphView` 上叠加播放 | 该视图依赖 swarmflow 工作流结构；我未核实非 swarmflow 的 Team 会话是否也有对应的图，覆盖面可能不足 | 确认所有 Team 会话都有可用的图结构 |

## 5. 详细设计

### 5.1 模块责任与关键不变量

- `replayTimeline.ts`（纯）：由 subject groups 构建每个成员的活动区间与总时长。
- `replayFrame.ts`（纯）：`deriveReplayFrame`，给定播放头返回帧。
- `replayClock.ts`（纯）：播放头推进规则（倍速、跳过空闲、边界钳制），不含定时器。
- `ReplayStage.tsx`（React）：持有 `requestAnimationFrame` 定时器，调用上述纯函数并渲染。
- `TrajectoryPanel.tsx` / 工具栏：仅增加入口与传参，不新增传输逻辑。

关键不变量：

- INV-1 同一播放头得到同一帧（纯函数，与是向前还是向后到达无关）。
- INV-2 播放头始终在 `[0, totalMs]` 内。
- INV-3 已进入 `error` 的成员在其后的播放头上保持 `error`，不会被更晚的运行记录覆盖为运行态之外的其他完成态（沿用 `trajectoryWindow` 的"终态吸收"语义）。
- INV-4 舞台只读，不修改轨迹窗口、不发起额外请求。

### 5.2 关键类与函数设计

本方案不引入类，只新增纯函数与一个 React 组件。

#### 5.2.2 关键函数定义与说明

| 函数 / 所属模块 | 完整签名与变更类型 | 职责与调用方 | 输入输出及行为约束 |
| --- | --- | --- | --- |
| `replayTimeline.buildReplayTimeline` | `(groups: readonly TrajectorySubjectGroup[]) => ReplayTimeline`；新增，同步 | 把各成员的记录转成 `ReplayActivity[]`（含起止毫秒、类别、工具名、状态）并计算总时长；由 `ReplayStage` 在 groups 变化时调用 | 无起止时间的记录标为瞬时事件；全部无时间则 `totalMs = 0` 且 `hasTiming = false`；不修改入参 |
| `replayFrame.deriveReplayFrame` | `(timeline: ReplayTimeline, playheadMs: number) => ReplayFrame`；新增，同步 | 计算每个成员此刻的状态、当前活动、最近 N 条活动流与累计 token / 耗时 | 纯函数；`playheadMs` 先钳制到 `[0, totalMs]`；空 timeline 返回空帧 |
| `replayClock.advancePlayhead` | `(state: ReplayClockState, deltaWallMs: number) => ReplayClockState`；新增，同步 | 按倍速推进播放头；开启跳过空闲时，遇到空档超过阈值则跳到下一活动起点 | 到达终点自动置为暂停；`speed` 仅取预设档位；`deltaWallMs < 0` 视为 0 |
| `replayClock.seekPlayhead` | `(state: ReplayClockState, targetMs: number, totalMs: number) => ReplayClockState`；新增，同步 | 处理拖动进度条 | 钳制到 `[0, totalMs]`，保持播放 / 暂停状态不变 |

关键数据结构（目标草案）：

```ts
type ReplayActivityKind = 'thinking' | 'tool' | 'message' | 'other';

interface ReplayActivity {
  recordId: string;
  startMs: number;          // 相对回放起点
  endMs: number | null;     // null 表示瞬时事件或未结束
  kind: ReplayActivityKind;
  toolName?: string;
  status: 'complete' | 'running' | 'error';
  tokens?: number;
}

interface ReplayTimeline {
  totalMs: number;
  hasTiming: boolean;
  lanes: Array<{ subjectId: string; label: string; activities: ReplayActivity[] }>;
}

type ReplayLaneState = 'idle' | 'running' | 'completed' | 'error';
```

### 5.3 接口定义与消息契约

无新增后端接口、WS 消息或归档字段。舞台只消费现有的 `TrajectorySubjectGroup` 与归档导入结果。

### 5.4 配置与能力控制

- 入口受"启用轨迹诊断"实验开关约束，沿用 `featureConfig.ts`，不新增开关。
- "显示详情"、倍速、"跳过空闲"是页面内状态，不持久化。

### 5.7 正常执行流程

1. 用户在轨迹页点击"回放"，页面把当前 groups（实时或归档）传给 `ReplayStage`。
2. `buildReplayTimeline` 构建时间线；`hasTiming = false` 时展示不可用提示并退出。
3. 点击播放后，`ReplayStage` 的 `requestAnimationFrame` 每帧调用 `advancePlayhead`，再用 `deriveReplayFrame` 渲染。
4. 拖动进度条调用 `seekPlayhead`；到达终点自动暂停；点击退出回到分析视图。

### 5.8 异常、中断与重试处理

- 轨迹为空或无时间信息：入口置灰并给出原因，不进入舞台。
- 播放中实时轨迹新增记录：时间线按新 groups 重建，播放头保持在原相对时刻；不自动追尾，除非用户选择"跟随最新"（M1 不做）。
- 页面隐藏：暂停播放，回到可见后不补播丢失的时间。
- 切换会话或退出：取消 `requestAnimationFrame`，丢弃时间线。

### 5.9 并发与一致性

舞台只读，且只在渲染线程内运行。实时轨迹的更新通过 groups 引用变化通知，沿用 `createTrajectorySubjectViewCache` 的引用稳定性，避免每次更新都重建时间线。

## 6. 影响面与实施设计

### 6.1 修改点与实施顺序

| 实施项 | 模块 / 文件或符号 | 修改内容与责任 | 必要前置 / 独立验证产物 |
| --- | --- | --- | --- |
| I-00 | 无代码 | 核实 A1~A4：用一份真实 Team 轨迹或 fixture 确认起止时间、token、成员分组 | 结论写入 features 记录；决定是否调整 5.2 数据结构 |
| I-01 | `features/trajectory/replayTimeline.ts`、`replayFrame.ts`（新增，纯函数） | 时间线构建与 as-of 投影 | I-00；SRS-V-01~V-03 |
| I-02 | `features/trajectory/replayClock.ts`（新增，纯函数） | 播放头推进、跳过空闲、拖动 | SRS-V-03、V-04 |
| I-03 | `features/trajectory/ReplayStage.tsx` 与 CSS module（新增） | 舞台 UI、播放控制、隐私开关 | I-01、I-02；SRS-V-06 |
| I-04 | `TrajectoryAnalysisToolbar.tsx` 或 `TeamTrajectoryWorkspace.tsx`（修改，最小改动） | 增加"回放"入口与传参 | I-03；SRS-V-05 |
| I-05 | `features/trajectory/client/i18n.ts`（修改） | 补中英文文案 | I-03；SRS-V-07 |
| I-06 | `tests/trajectoryReplay.test.mjs` 与 `package.json` 的 `test:trajectory-replay`（新增） | 按本目录约定新增测试脚本 | I-01、I-02 |
| I-07 | `features/trajectory/AGENTS.md`（修改） | 补充回放舞台的模块说明；中英文文档同步 | 全部完成后 |

已核对的旧调用影响：`TrajectoryPanel.tsx` 与归档导入逻辑不被改动，只新增入口；既有 `test:trajectory-*` 套件不受影响。

### 6.2 文档同步

- spec：无契约变化，不新增 spec。
- 架构 / 模块约定：更新 `features/trajectory/AGENTS.md`，说明回放舞台的位置与纯函数边界。
- 其他入口：中英文用户文档（行为变化须同步），内容待功能确认后补。

## 8. 验证设计与通过条件

### 8.1 验证设计与通过条件

| 验证 ID | 场景 / 前置状态与输入 | 操作或验证入口 | 预期结果 / 通过条件 | 验证层级与环境 |
| --- | --- | --- | --- | --- |
| SRS-V-01 | 构造 3 个成员、已知起止时间的 groups | `npm run test:trajectory-replay` 调用 `buildReplayTimeline` | `totalMs`、每个成员活动区间与输入一致；无时间记录标为瞬时事件 | 单测，纯 Node |
| SRS-V-02 | 同一 timeline，播放头在开始前、中间、结束后 | 调用 `deriveReplayFrame` | 开始前全 idle；中间对应成员 running 且活动正确；结束后 completed；出错成员保持 error（INV-3） | 单测 |
| SRS-V-03 | 先向前再向后到同一播放头 | 比较两次 `deriveReplayFrame` 结果 | 完全相等（INV-1）；播放头越界被钳制（INV-2） | 单测 |
| SRS-V-04 | 倍速 1/2/5/10，开启和关闭跳过空闲，含超过阈值的空档 | 调用 `advancePlayhead`、`seekPlayhead` | 推进量等于 `delta × speed`；跳过空闲时越过长空档；到终点自动暂停 | 单测 |
| SRS-V-05 | 实时会话与导入归档两种来源（回归） | 用既有 fixture 导入归档，对比与实时同一份 groups 的时间线 | 两者 `buildReplayTimeline` 结果一致；无时间信息时入口置灰 | 单测 + 手工页面确认 |
| SRS-V-06 | 默认状态与打开"显示详情" | 页面手工验证（DOM 断言） | 默认不渲染提示词与推理正文；打开后才显示 | 页面手工 + 组件断言 |
| SRS-V-07 | 切换中文 / 英文 | 页面手工验证 | 所有新增文案均有中英文；不出现硬编码颜色（Reviewer 检查样式只用 `var(--color-*)`） | 手工 |
| SRS-V-08 | 兼容性回归 | 运行既有 `test:trajectory-*` 套件、`npm run build` | 全部通过；Chrome 107 下可运行 | 本地 CI 环境 |

时间与播放控制通过纯函数的入参（`deltaWallMs`）注入，测试不依赖真实定时器。

## 9. 设计风险与已知限制

### 9.1 设计风险

| 风险 / 触发条件 | 对本次方案的影响 | 已有应对措施 | 核实或验证方式 |
| --- | --- | --- | --- |
| A1 不成立：记录缺少可用的起止时间 | 泳道只能显示瞬时事件，效果大打折扣 | I-00 先核实；必要时改走 R-01 | I-00 用真实 Team 轨迹验证 |
| 大会话性能：记录数接近归档上限（`MAX_TRAJECTORY_ARCHIVE_RECORDS = 200_000`） | 每帧计算过慢、掉帧 | 按成员预排序并用游标或二分查找；必要时对活动流只取最近 N 条 | 构造大 fixture 做耗时测量，测量条件在 features 中记录 |
| 展示价值被高估 | 做完发现直播效果有限 | 先做 M1，M2 以 M1 的效果为前置条件 | 在真实 Team 会话上做一次演示再决定 |
| 与维护该目录的团队改动冲突 | 合并成本高 | 只新增文件，对已有文件仅做入口的最小修改；先发 RFC | 开发前在 issue 中沟通 |
| 轨迹开关是实验功能 | 普通用户默认看不到入口 | 文档中说明开启方式；是否改为默认开启交给维护者 | 与维护者确认 |

### 9.2 已知设计限制

- M1 不含成员间消息箭头（A3）和单文件 HTML 导出（D-04）。
- 回放只能展示已被轨迹记录的信息，无法补出未开启轨迹期间的过程。

## 10. 按日期记录的评审与设计修订

| 日期 | 评审人 / 确认方 | 评审或修订主题 | 结论 | 修改与依据 |
| --- | --- | --- | --- | --- |
| 2026-11-30 | 尚无 | 初稿 | 待评审 | 初稿，所有假设待 I-00 核实 |

## 11. 参考与交接

- 关联设计、架构和 spec：SDD-0026（轨迹观测前端，含归档回放）、SDD-0025（轨迹会话存储与服务）、SDD-0029（Team 会话运行时集成）。
- 开发交接：
  - 动手前先完成 I-00 核实 A1~A4，并向上游发 RFC issue 征求意见。
  - 仍需确认：入口位置、命名、是否需要默认开启轨迹开关。
  - 验收场景见 SRS-V-01~V-08。
- 关联实施归档：尚无。
