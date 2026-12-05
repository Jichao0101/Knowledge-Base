---
type: structure_audit
status: active
scope: 记录知识库结构化、current 标准化、总览内容化的当前迁移状态；不作为具体主题事实源。
updated_at: 2026-10-27
supersedes:
  - 02_Projects/Knowledge-Base/知识库结构审计-2026-06-05.md
---

# 1 知识库结构审计 Current

## 1.1 当前决策

知识库入口采用“内容简介 + 入口分流”。结构状态不放在读者主入口中心，而集中记录在本审计文件中。知识库自身维护已作为独立项目纳入项目区，默认入口为 [[02_Projects/Knowledge-Base/知识库维护治理项目总览]]。仓库 `AGENTS.md` 当前同时承担知识写入前门禁与自动化禁区的硬政策权威，工作流、机器规则和工具实现仍归 knowledge-base skill 所有。

## 1.2 分区结构状态

| 分区 | 当前状态 |
|---|---|
| `01_Knowledge` | 已新增正式知识总览和主要一级主题总览 |
| `02_Projects` | 已新增项目总览、DMS 总览、DMS 模块索引、Model Training current 组、Knowledge-Base 维护治理项目入口、CVAT 云端部署 current 文档组和 agent-trajectory 项目 current 入口 |
| `03_Inbox` | 已新增候选内容索引 |
| `04_Sources` | 已新增来源索引和知识库工程来源证据卡 |
| `90_Archive` | 暂不处理为当前入口 |

## 1.3 DMS current 标准化状态

| 模块 | 状态 | 下一步 |
|---|---|---|
| Tracking | current 组较完整；仍是 partial recoverability | 后续补运行验证或 recoverability review |
| SDK Integration | current 组已创建；created_but_not_fully_verified | 后续补运行态验证或 recoverability review |
| EyeStatus | current 组已创建；single_pass_recoverable=false | 后续补独立可恢复性验证 |
| FaceID | current 组已有默认入口；partial recoverability | 后续补 recoverability verification |
| Model Training | current 组已创建；created_but_not_fully_verified | 后续补 recoverability verification |
| Postprocess | 已补模块索引；无 current 组 | 若持续迭代，再创建 current 组 |
| State Machine | 已补模块索引；无 current 组 | 若进入实现或长期维护，再创建 current 组 |
| Issue Analysis Skill | 已补模块索引和项目方案；R 核 reference 已就绪但 analyser 未实现；完成首个真实 case，但无 current 组 | 补 R 核 analyser、多 case、完整状态链和独立 recoverability verification 后再评估 current 化 |

## 1.4 正式知识结构化状态

| 主题 | 状态 | 下一步 |
|---|---|---|
| Agent Workflow | 已有主题总览；部分条目有完整元数据 | 核验新增条目互相引用和重复边界 |
| 模型 | 已有主题总览；J6 工具链结构较完整 | 对高频旧条目补 `summary/sources/scope/risks` |
| 性能分析 | 已独立为总览与六篇正文；原模型目录Nsight笔记保留兼容导航，真实trace和官方报告分开呈现 | 按实际实验补证；文档审核不代表GPU复现，不另建方案变更日志 |
| C++ | 已有主题总览；多数为历史笔记 | 分批补最小元数据，不批量改写正文 |
| 多模态大模型 | 已有主题总览 | 补高频条目最小元数据 |
| 通信技术 | 已有主题总览 | 补条目来源、适用范围和风险 |
| Apollo | 已有主题总览 | 补版本边界和条目元数据 |
| 库 | 已有主题总览 | 补 OpenCV/PyTorch 条目元数据 |
| 操作系统 | 已有主题总览 | 补版本和环境边界 |
| 芯片架构与底软 | 已有主题总览 | 补来源和具体芯片适用边界 |
| 计算机原理 | 已有主题总览 | 补基础概念来源和适用边界 |
| Docker | 单条目已补最小元数据 | 后续按需补 Docker 主题总览 |

## 1.5 入口呈现状态

读者入口已切换为“内容简介 + 入口分流”。结构状态集中记录在本审计文件、模块 current 文档或维护记录中。

## 1.6 未解决项

- `01_Knowledge` 旧条目的最小元数据覆盖仍未完成，但一级主题入口已基本收口。
- Model Training current 组已创建，但尚未完成独立 recoverability verification。
- FaceID、EyeStatus、SDK Integration 的 recoverability verification 尚未完成。
- Postprocess、State Machine 是否 current 化尚未决策。
- Knowledge-Base 防静默覆盖治理方案已完成阶段 0 至 3B 首版实现：skill-owned Schema rules、只读 lint、Traceability Index、pre-write gate 和 hash check 已通过单元与真实知识库只读集成验证；中文检索基准、current 去历史化和事件驱动维护尚未执行。
- 本审计文件仍混有较多 Tracking 历史维护流水，等待治理方案阶段 4 去历史化；在迁移前不将这些流水作为新的 current 表达范式。
- Knowledge-Base 维护治理相关的 `knowledge-base-structure-builder` 与 `knowledge-base-retriever` 文档已归位到 codex-capability 项目；Knowledge-Base 项目只保留知识库侧结构审计、治理边界和历史实现记录。
- 现有 Traceability CLI 的目录枚举、索引、匹配和原文读取尚未全链路接受 authorized paths，后续实现前必须先消除越权扫描风险。
- CVAT 云端部署 current 文档组已创建，状态为 `created_but_not_fully_verified`；当前方案已从 turbo/API 回写主路径调整为 NAS 持续挂载、训练平台模型结果落盘、CVAT 读取并人工复核；尚未完成真实云桌面 Docker/Compose、NAS share、模型结果导入、导出和备份恢复验证。
- agent-trajectory 项目 current 入口已创建，状态为 `created_but_not_fully_verified`；当前方案已收敛为 hook feasibility 前置、hook adapter 轻量触发、collector service 采集 raw events、分层 Snapshot、异步 Semantic Distillation、decision point、state graph 和五类资产模型；P0 已完成最小 collector、raw event schema、global passive hook + allowlist 注册、5 个单元测试和一次模拟 hook 到 report 链路验证；尚未完成真实新 Codex 会话下的 trajectory 采集、真实 hook payload/correlation/ordering 验证、hook overhead/丢失率统计、100 条人工重建 review、Counterfactual Stability rubric、Failure Taxonomy 样本校准和 holdout 验证，未声明 `single_pass_recoverable: true`。
- agent-trajectory 后续已补充 hook / collector / distiller 三层解析边界和 hook 外 scheduler 调度实现：新增 `collector.scheduler`、`collector.cli schedule`、`storage/collector.lock`、limit、loop 和 write-report 支持，8 个单元测试通过，并已消费真实本地 queue 中 90 条 payload 生成 91 条 raw events；仍未完成长期 timer/daemon 稳定性、overhead、丢失率、重复 envelope 幂等加固和异步 distiller 验证。
- DMS Issue Analysis Skill 已完成 `ADASL2-1565` 首个在线飞书到真实 Jira 评论的端到端运行，并修复中文正文与 Jira Wiki Markup；R 核规则 reference/strategy 已完成分层，但 analyser、输入适配和结果合同仍未实现。该 case 结论仍为证据不足，R 核执行、多 case、完整 DMS 状态链、并发去重和 recoverability verification 尚未闭合。

## 1.7 2026-06-09 Tracking current 增量维护记录

- 因 DmsTrack 首轮内部可读性重构改变了当前实现事实和验证状态，已局部更新：
  - `tracking_overview_current.md`
  - `tracking_implementation_current.md`
  - `tracking_validation_current.md`
  - `DMS项目总览.md`
  - 对应 Current Maintenance Record
- 未整组重写 current 文档；`tracking_design_current.md` 与 `tracking_spec_current.md` 未修改，因为设计目标、算法契约和 public API 没有变化。
- Tracking 默认入口、默认恢复顺序和 default recovery bundle 未变化。
- `recoverability_status` 仍为 `partial`；未新增或保留 `single_pass_recoverable: true` 声明。
- 新增证据为 patch check、J6B 编译和独立 repo review；runtime replay 与单元测试未执行，板端验证按本次任务边界为 not required。
- 同日继续局部同步 Hand Phase 4A：仅更新 Tracking overview/implementation/validation、维护记录和 DMS 总览；design/spec、默认入口、恢复顺序与 `recoverability_status: partial` 均未变化。

## 1.8 2026-06-11 Tracking current 增量维护记录

- 因 sentinel、ID 生命周期语义和 Body/Hand 阶段组织成为新的当前实现事实，已同步更新 Tracking 五份 current 文档、DMS 项目总览和本结构审计。
- 本轮未整组重写正文；design/spec 仅补充 `bodyId / handId` 初始继承 face key、但 body/hand 生命周期独立的边界，以及 hand 发布仍依赖当前 DRIVER body evidence 的约束。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 证据为 `git diff --check`、J6B 编译、独立 repo review `approved` 和 verification-manager `conditional_pass`；runtime replay 与单元测试未执行，板端验证为 not required。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.9 2026-06-12 Tracking 后排误跟踪主驾修复写回

- 因 2m 回灌样本新增已验证运行事实，已同步更新 Tracking current 五份文档、DMS 项目总览和本结构审计，并新增项目级维护记录。
- 本次新增板端证据：二次回灌完成后 `face-first driver face select face=1` 为 0 次，`reject back passenger` 与 `reject smaller` 共同过滤后排候选。
- 本轮未整组重写 current 文档；仅补充 driver face 防后排误绑定的设计、规范、实现和验证事实。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。

## 1.10 2026-06-15 Tracking assignment helper 与职责分层写回

- 因 assignment helper 形态、Body finalize/projection 边界和 Hand solve/apply/finalize/publish 边界成为新的当前实现事实，已同步更新 Tracking 五份 current 文档、DMS 项目总览和目标维护记录。
- 本轮未整组重写 current 文档；只追加 helper 删减、非对称分层、编译证据和残余验证边界。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 未新增或保留 `single_pass_recoverable: true`；独立 review、runtime replay 和板端验证仍未完成。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.11 2026-06-15 Tracking 深模块重新评审写回

- 新增项目级评审记录 `DmsTrack深模块重新评审与CleanRefactor规划-2026-06-15.md`。
- 因推荐重构路线、抽象结论和验证状态变化，已局部同步 Tracking 五份 current 文档与 DMS 项目总览。
- 未整组重写 current 文档；代码事实继续保留，但 header-level `FrameBodyView`、assignment 中间类型和 step-level helper 不再作为推荐结构。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 不变。
- `recoverability_status` 仍为 `partial`；未新增或保留 `single_pass_recoverable: true`。
- 本轮未修改 DMS 业务代码，未执行 runtime replay、单元测试或板端验证。

## 1.12 2026-06-16 Tracking 4A 生命周期闭环代码写回

- 因 `feat/ljc/track_0615` 已在 `source/utils/track.cpp` 补齐 Owner/body/hand 4A 生命周期候选域和 hand initialized slot sweep，已局部同步 Tracking overview/spec/implementation/validation、DMS 项目总览和目标维护记录。
- 本轮未整组重写 current 文档；`tracking_design_current.md` 未修改，因为 public API、身份主线和分阶段设计目标未变化。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 subpower explorer/worker 结果、`git diff --check`、`track.cpp.o` 对象级编译，以及临时打开 build 清理后的 `compile_j6b.sh` 完整构建通过；验证后 `compile_j6b.sh` 已恢复注释状态且未保留脚本改动。
- Runtime replay、单元测试和板端验证未执行；Body Reacquire、loss instrumentation 与 Hand Reacquire 评估仍待后续阶段。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.13 2026-06-16 Tracking 基线对比与路线收缩写回

- 因重新对比 `1401fc338107f05b9cf` 与 `feat/ljc/track_0615` 后，Tracking 当前推荐路线发生变化，已局部同步：
  - `02_Projects/DMS/04_Tracking/head-first跟踪方案.md`
  - `tracking_overview_current.md`
  - `tracking_design_current.md`
  - `tracking_spec_current.md`
  - `tracking_implementation_current.md`
  - `tracking_validation_current.md`
  - `02_Projects/DMS/DMS项目总览.md`
- 新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack基线对比与HeadFirst路线收缩设计记录-2026-06-16.md`。
- 将两篇已过时的扩张路线记录移动到归档区，保留历史可追溯但不再作为默认推荐入口：
  - `90_Archive/02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack深模块重新评审与CleanRefactor规划-2026-06-15.md`
  - `90_Archive/02_Projects/DMS/04_Tracking/Current Maintenance Records/Tracking方案优化与历史实现归档记录-2026-06-16.md`
- 当前推荐路线收缩为 face/head identity、2m face/head-only、5m driver-bound body/hand evidence、face missing 优先 face occlusion、body/hand bounded evidence cache；Body/Hand global assignment、independent lifecycle、四态 edge 和 Reacquire 降级为历史实验或未来重启项。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.14 2026-06-17 Tracking 2m/5m 配置分流写回

- 因 `DmsTrack` 已基于 `track_params.json` 的 `camera_type` 落地 2m/5m 第一层分流，已局部同步 Tracking 五份 current 文档、DMS 项目总览和本结构审计。
- 新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack 2m5m配置分流单步重构闭环记录-2026-06-17.md`。
- 本轮未整组重写 current 文档；只更新 profile 分流实现事实、验证证据和残余运行验证缺口。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 subpower planner/implementer/reviewer 结果、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.15 2026-06-17 Tracking 5m driver-bound body evidence 写回

- 因 `DmsTrack` 已将 body evidence 收缩为只服务 selected driver face，已局部同步 Tracking 五份 current 文档、DMS 项目总览和本结构审计。
- 新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack 5m DriverBound Body Evidence收缩闭环记录-2026-06-17.md`。
- 本轮未整组重写 current 文档；只更新 body owner acquisition/publish 当前事实、验证证据和残余运行验证缺口。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 subpower planner/reviewer 结果、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.16 2026-06-17 Tracking body-to-hand finalized snapshot 写回

- 因 `DmsTrack` 已将 hand 内部 body 输入从 legacy body output map 隔离为 body phase 返回的局部 finalized driver body evidence snapshot，已局部同步 Tracking 五份 current 文档、DMS 项目总览和本结构审计。
- 新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack BodyToHand Finalized Snapshot隔离闭环记录-2026-06-17.md`。
- 本轮触及 private phase-level 方法签名，已按 `interface-abstraction-implementation-guard` 执行守门和 diff 审计；未新增 Row/View/Payload/Result 类型，未改变 public API。
- 本轮未整组重写 current 文档；只更新 body-to-hand 输入边界、验证证据和残余运行验证缺口。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 subpower planner/reviewer 结果、interface guard 工件、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.17 2026-06-17 Tracking updateHandTracks 第二阶段可读性优化方案写回

- 新增项目级方案记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack updateHandTracks第二阶段可读性优化方案-2026-06-17.md`。
- 已局部同步 DMS 项目总览、Tracking implementation current 和 validation current。
- 本方案不改变 current 默认入口、默认恢复顺序、default recovery bundle 或 `recoverability_status: partial`。
- 本方案只规划行为不变的可读性优化，不声明运行效果闭合，不新增 `single_pass_recoverable: true`。
- 后续每个实现小步仍需单独记录验证、review 和写回。

## 1.18 2026-06-17 Tracking updateHandTracks publish 段可读性整理写回

- 因 `DmsTrack` 已完成 updateHandTracks 第二阶段 Step 1 publish 段整理，已局部同步 Tracking implementation current、validation current、DMS 项目总览和本结构审计。
- 新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack updateHandTracks publish段可读性整理闭环记录-2026-06-17.md`。
- 本轮未整组重写 current 文档；只更新 publish 段局部抽象、验证证据和后续小步边界。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 subpower reviewer 结果、interface guard 工件、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.19 2026-06-17 Tracking updateHandTracks unmatched miss 可读性整理写回

- 因 `DmsTrack` 已完成 updateHandTracks 第二阶段 Step 2 unmatched miss 段整理，已局部同步 Tracking implementation current、validation current、DMS 项目总览和本结构审计。
- 新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack updateHandTracks unmatched miss可读性整理闭环记录-2026-06-17.md`。
- 本轮未整组重写 current 文档；只更新 unmatched miss 局部抽象、验证证据和后续小步边界。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 subpower reviewer 结果、interface guard 工件、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.20 2026-06-17 Tracking updateHandTracks owner/candidate 准备区可读性整理写回

- 因 `DmsTrack` 已完成 updateHandTracks 第二阶段 Step 3 owner/candidate 准备区整理，已局部同步 Tracking implementation current、validation current、DMS 项目总览和本结构审计。
- 新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack updateHandTracks owner候选可读性整理闭环记录-2026-06-17.md`。
- 本轮未整组重写 current 文档；只更新 owner/candidate 准备区局部抽象、验证证据和后续小步边界。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 subpower reviewer 结果、interface guard 工件、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.21 2026-06-17 Tracking DmsTrack 整体内部架构可读性评审写回

- 因用户指出 handtrack 只是例子，优化范围应覆盖 Face/Body/Hand 整体架构，本轮新增项目级设计评审记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack整体内部架构可读性优化评审与方案-2026-06-17.md`。
- 已将 `DmsTrack updateHandTracks第二阶段可读性优化方案-2026-06-17.md` 标记为 `superseded`。
- 已将三条 updateHandTracks 局部 lambda 小步记录标记为 `superseded`，保留对应代码提交和验证证据，但不再作为 active plan。
- 已局部同步 Tracking implementation current、validation current、DMS 项目总览和本结构审计。
- 本轮未修改 DMS 业务代码，未执行编译、runtime replay、单元测试或板端验证。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.22 2026-06-17 Tracking current 文档组去历史化治理

- 因用户指出 current 文档组被写成预期方案和历史提交枚举，本轮按 current lifecycle 的 `hardening_refactor` 模式清理 Tracking current 表达。
- 已将 `tracking_overview_current.md` 的 Current Truth 从长段历史变化压缩为当前 Tracking 代码事实、profile gate、driver-bound evidence 和验证边界摘要。
- 已将 `tracking_design_current.md` 中的基线对比/路线收缩段压缩为当前内部架构边界，不再把对比过程作为 current 主内容。
- 已将 `tracking_implementation_current.md` 从按日期/提交枚举改为当前代码事实的主题式说明：入口、状态容器、profile gate、motion model、spec-to-code mapping、Face/Body/Hand 当前 lifecycle、实现约束、验证缺口和历史追溯入口。
- 已将 `tracking_validation_current.md` 从逐小步验证日志改为当前证据等级、未闭合验证项、review conclusion、required next verification 和 recoverability 判定。
- 已将 `DMS项目总览.md` 恢复为项目入口职责，只保留 Tracking 当前摘要和追溯入口，不再列出 Tracking 每条维护记录。
- 历史提交、superseded 方案、review 细节和命令证据继续保留在 `Current Maintenance Records/` 与 `subpower_runs/`，不作为 current 正文主内容。
- 本轮未改变 Tracking 默认入口、默认恢复顺序、default recovery bundle 或 `recoverability_status: partial`。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.23 2026-06-17 Tracking Face phase assignment loss 可读性整理写回

- 因 `DmsTrack` 整体内部架构可读性优化方案进入 Face phase 局部组织，本轮新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack FacePhase assignment loss可读性整理闭环记录-2026-06-17.md`。
- 本步代码只将 `updateFaceTracks` 内 face assignment loss 矩阵构造移动到 `.cpp` anonymous namespace helper `BuildFaceAssignmentLoss`，未修改 public/private header API，未新增 Row/View/Payload/Result/Context 类型。
- 本轮不更新 Tracking current 文档组和 DMS 项目总览：当前行为事实、默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化；若把 helper 名称写入 current 正文，会重新把 current 文档变成实现小步枚举。
- 新增证据为 interface guard 记录、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；subpower 本轮为 host-only fallback，独立 subagent reviewer 因 agent thread limit 未执行。
- 未执行 runtime replay、单元测试或板端验证；未新增或保留 `single_pass_recoverable: true` 声明。

## 1.24 2026-06-17 Tracking Body phase match selection 可读性整理写回

- 因 `DmsTrack` 整体内部架构可读性优化方案进入 Body phase 局部组织，本轮新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack BodyPhase match selection可读性整理闭环记录-2026-06-17.md`。
- 本步代码只将 `updateBodyTracks` 内 tracked body match 与 face-anchored acquisition 两段 detection 选择机制移动到 `.cpp` anonymous namespace helper，未修改 public/private header API，未新增 Row/View/Payload/Result/Context 类型。
- 本轮不更新 Tracking current 文档组和 DMS 项目总览：当前行为事实、默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化；helper 名称和逐步验证留在维护记录与 subpower artifacts。
- 新增证据为 interface guard 记录、独立 repo-reviewer `approve`、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.25 2026-06-17 Tracking Hand phase internal helper 可读性整理写回

- 因 `DmsTrack` 整体内部架构可读性优化方案进入 Hand phase 局部组织，本轮新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack HandPhase internal helper可读性整理闭环记录-2026-06-17.md`。
- 本步代码将 `updateHandTracks` 内 owner 收集、slot 预测、candidate 收集、unmatched miss、expired reset 和 publish gate 等局部机制从函数局部 lambda 移到 `.cpp` anonymous namespace helper，未修改 public/private header API，未新增 Row/View/Payload/Result/Context 类型。
- 本轮不更新 Tracking current 文档组和 DMS 项目总览：当前行为事实、默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化；helper 名称和逐步验证留在维护记录与 subpower artifacts。
- 新增证据为 interface guard 记录、独立 repo-reviewer `approve`、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.26 2026-06-17 Tracking Face/Body/Hand 主流程叙述化重构修订方案写回

- 因用户指出当前主要问题不是 public API 或短时匹配算法，而是 Face/Body/Hand phase 主流程不够高层叙述化，本轮新增项目级修订方案：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack FaceBodyHand主流程叙述化重构修订方案-2026-06-17.md`。
- 本修订方案将优先级调整为“可读性高于 private interface 最小化”，允许用少量 `DmsTrack` private helper 表达稳定 phase 子流程，同时禁止新增搬运型 `Row/View/Payload/Result/Context` 类型。
- 本轮只写回方案，不修改 DMS 业务代码；后续 Face、Body 与 Hand 主流程叙述化需分步执行、分别编译和 review。
- 本轮不更新 Tracking current 文档组和 DMS 项目总览：当前行为事实、默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.27 2026-06-17 Tracking Face phase 主流程叙述化写回

- 因 `DmsTrack` Face/Body/Hand 主流程叙述化修订方案进入阶段 1，本轮新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack FacePhase主流程叙述化闭环记录-2026-06-17.md`。
- 本步代码将 `updateFaceTracks` 主体收敛为 collect、predict、solve/apply、bootstrap、advance/erase 的 phase 摘要；新增 4 个 `DmsTrack` private helper，未修改 public `Init/Update`，未新增 Row/View/Payload/Result/Context 类型。
- 本轮不更新 Tracking current 文档组和 DMS 项目总览：当前行为事实、默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 interface guard 记录、独立 repo-reviewer `approve`、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.28 2026-06-17 Tracking Body phase 主流程叙述化写回

- 因 `DmsTrack` Face/Body/Hand 主流程叙述化修订方案进入阶段 2，本轮新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack BodyPhase主流程叙述化闭环记录-2026-06-17.md`。
- 本步代码将 `updateBodyTracks` 主体收敛为 collect detections、collect owner、match/acquire、advance/retire、publish snapshot 的 phase 摘要；新增 4 个 `DmsTrack` private helper，未修改 public `Init/Update`，未新增 Row/View/Payload/Result/Context 类型。
- 本轮不更新 Tracking current 文档组和 DMS 项目总览：当前行为事实、默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 interface guard 记录、独立 repo-reviewer `approve`、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.29 2026-06-17 Tracking Hand phase 主流程叙述化写回

- 因 `DmsTrack` Face/Body/Hand 主流程叙述化修订方案进入阶段 3，本轮新增项目级维护记录：`02_Projects/DMS/04_Tracking/Current Maintenance Records/DmsTrack HandPhase主流程叙述化闭环记录-2026-06-17.md`。
- 本步代码将 `updateHandTracks` 主体收敛为 collect detections、collect allowed owners、predict、first pass、second pass、cleanup、publish 的 phase 摘要；新增 5 个 `DmsTrack` private helper 和 1 个 `.cpp` slot helper，未修改 public `Init/Update`，未新增 Row/View/Payload/Result/Context 类型。
- 本轮不更新 Tracking current 文档组和 DMS 项目总览：当前行为事实、默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 新增证据为 interface guard 记录、独立 repo-reviewer `approve`、`git diff --check` 和 `bash scripts/compile_j6b.sh` 完整构建通过；runtime replay、单元测试和板端验证未执行。
- 未新增或保留 `single_pass_recoverable: true` 声明。

## 1.30 2026-06-15 Tracking 统一 Assignment 目标澄清

- 用户明确 Face 全局匹配、Body 全局 Hungarian 和 Hand 全局 slot assignment 均属于本次行为重构目标。
- 已局部同步 Tracking review、overview、design、spec、implementation、validation 与 DMS 项目总览；未整组重写 current 文档。
- 推荐分支路线仍为从 `br_develop_forJ6b` 新开 clean branch；`feat/ljc/track_0609` 仅作为 solver/cost/row 算法参考和结构反例。
- `recoverability_status` 仍为 `partial`；未新增 `single_pass_recoverable: true`，未修改 DMS 业务代码。

## 1.31 2026-06-15 Tracking clean branch Body 全局 assignment 写回

- 因 `feat/ljc/track_0615` 已完成 clean refactor 阶段 2 Body 全局 owner-to-detection assignment，已局部同步 Tracking review、overview、design、spec、implementation、validation 与 DMS 项目总览。
- 本轮未整组重写 current 文档；只更新 Body matching 当前事实、验证证据和后续风险。
- Tracking 默认入口、默认恢复顺序、default recovery bundle 和 `recoverability_status: partial` 均未变化。
- 未新增或保留 `single_pass_recoverable: true`。
- 本轮代码验证为 QNX `Utils` 与 `sdk` 构建通过；runtime replay、单元测试和板端验证未执行。当前保守实现关闭已有 body / initialized hand 的 acquisition fallback；tracking loss、acquisition loss、driver/non-driver bias 与 `dummyLoss` 的标定仍待后续冲突样例与 diff 白名单验证。

## 1.32 2026-06-16 Tracking 方案优化与历史实现归档

- `02_Projects/DMS/04_Tracking/座舱多目标跟踪实现.md` 已移动到 `90_Archive/02_Projects/DMS/04_Tracking/座舱多目标跟踪实现.md`，角色收敛为历史 body-first baseline。
- 已局部同步 `head-first跟踪方案.md`、Tracking 五份 current 文档、DMS 项目总览和 `DmsTrack深模块重新评审与CleanRefactor规划-2026-06-15.md`。
- 本轮当时将 body/hand 生命周期独立原则、Body Track/Reacquire/Bootstrap/Forbidden 四态 edge、deep-module phase-level 约束吸收到方案；该推荐路线已在 1.16 基线对比后被收缩路线取代。
- 当时的后续阶段顺序为先完成 Owner/body/hand 独立生命周期闭环，再做 loss instrumentation + replay 标定，最后打开 Body Reacquire 并评估 Hand 是否需要类似 Reacquire；该顺序现已归档为历史实验路线，不再作为当前默认路线。
- Tracking 默认入口、默认恢复顺序和 default recovery bundle 未变化。
- `recoverability_status` 仍为 `partial`；未新增或保留 `single_pass_recoverable: true`。
- 本轮未修改 DMS 业务代码，未执行 runtime replay、单元测试或板端验证。

## 1.33 2026-06-22 Knowledge-Base 双 Skill 子项目调整

- 新增 [[02_Projects/codex-capability-registry/knowledge-base-structure-builder/项目总览]]，负责 authoring、indexing-prep、生命周期、retrieval header、lint 和风险分级写入门禁。
- 新增 [[02_Projects/codex-capability-registry/knowledge-base-retriever/项目总览]]，负责只读 Query Planning、多轮历史检索、原文读取和 `retrieval_package`。
- 两个 skill 共享概念和交换格式，但不共享实现权威：Builder 不拥有相关性排序，Retriever 不执行事实写入和 gate decision。
- 父级 `知识库防静默覆盖治理实施方案.md` 已删除，避免形成第三个 active 方案权威；有效设计已分别进入两个子项目总览。
- `AGENTS.md` 是目标仓库本地政策，不作为 skill 资产，不与 skill 版本绑定。
- 阶段 0 至 3B 实现记录继续保存拆分前实现与验证事实，并已改为引用两个子项目入口。
- 本轮没有创建五份 current 文档组；两个子项目均先以单一项目总览作为入口，后续形成长期独立设计、实现和验证事实后再评估 current 化。

## 1.34 2026-07-03 Inbox 与 skill 项目文档归位

- `03_Inbox` 中 J6 工具链候选文档和配套 assets 已集中到 `03_Inbox/J6工具链/`，候选索引和正式知识来源引用同步到新路径。
- `knowledge-base-structure-builder` 与 `knowledge-base-retriever` 项目文档已从 `02_Projects/Knowledge-Base/` 归位到 `02_Projects/codex-capability-registry/`。
- Knowledge-Base 项目总览已改为记录知识库侧治理边界和相关 skill 项目入口；codex-capability 入口已补充两个 skill 项目文档入口。
- 本轮只做结构归位和引用路径同步，不提升正式知识，不改写历史结论，不新增 `single_pass_recoverable: true`。

## 1.35 2026-07-02 SDK Integration DMS 回灌方案记录写回

- 新增项目级方案记录：[[02_Projects/DMS/06_SDK_Integration/DMS回灌方案]]。
- 已局部同步 SDK Integration overview current 和 DMS 项目总览，使回灌方案可从模块入口召回。
- 本记录将回灌方案命名为 DMS 回灌方案，而非原始图像回灌方案，以保留 README 中 `start_stage=model` 与 `start_stage=postprocess` 的同一配置语义。
- 当前事实边界：`start_stage=model` 的模型阶段回灌路径已有源码静态证据；`start_stage=postprocess` 为 README 预留但目前不支持，未看到 atomic 结果注入 Fuse/后处理的运行时链路。
- 本轮未执行编译、x86 回灌或板端回灌验证；未新增或保留 `single_pass_recoverable: true` 声明。

## 1.36 2026-07-09 agent-trajectory P0 实现与 Hook 注册写回

- 新增项目级阶段记录：`02_Projects/agent-trajectory/agent_trajectory_p0_implementation_and_hook_registration-2026-07-09.md`。
- 已同步 agent-trajectory overview current、项目总览和本结构审计。
- 本轮不提升正式知识，不改变 `created_but_not_fully_verified` 状态，不新增或保留 `single_pass_recoverable: true`。
- 当前事实变化为：P0 最小 collector、raw event schema、global passive hook wrapper、allowlist 和模拟链路验证已完成；真实 Codex 会话 hook payload/correlation/ordering 仍是后续验证缺口。

## 1.37 2026-07-09 agent-trajectory Scheduler 与分层解析写回

- 新增项目级阶段记录：`02_Projects/agent-trajectory/agent_trajectory_scheduler_and_layered_parse_update-2026-07-09.md`。
- 已同步 agent-trajectory overview current、项目总览和本结构审计。
- 本轮不提升正式知识，不改变 `created_but_not_fully_verified` 状态，不新增或保留 `single_pass_recoverable: true`。
- 当前事实变化为：hook / collector / distiller 三层边界已明确，每次 hook 抓取后不做同步解析；collector 解析改由 hook 外 timer、loop 或后续 daemon 执行；distiller 仍保持 trajectory/session 级异步批处理。
- 当前实现变化为：`/home/jichao/agent-trajectory` 新增 `collector.scheduler` 和 CLI `schedule` 子命令，支持 lock、limit、loop 和 write-report；8 个单元测试通过，真实本地 scheduler 已消费 90 条 queued payload 并刷新 Phase 0 report。
- 残余风险为：当前增量处理依赖 `collector_state.json:last_queue_line`，正常重复运行只处理新增 queue 行，但 raw event append 后、state 保存前仍有 crash 重复窗口；长期 timer/daemon 稳定性、overhead、丢失率和异步 distiller 尚未验证。

## 1.38 2026-07-09 agent-trajectory P1 Raw Trace 分段设计写回

- 已直接修订 `02_Projects/agent-trajectory/agent_trajectory_initial_design.md` 的 Phase 1 设计，避免另建补丁文档影响后续检索准确率。
- 已同步 agent-trajectory overview current 和本结构审计。
- 本轮不提升正式知识，不改变 `created_but_not_fully_verified` 状态，不新增或保留 `single_pass_recoverable: true`。
- 当前设计变化为：P1 不应继续把不同会话长期集中写入单一 `trajectories/raw_events.jsonl`；应按 `trajectories/raw/<trajectory_id>/` 建立 per-trajectory raw bundle，并用 `trajectory_meta.json` 记录 session、workspace、UserPrompt/Stop、空闲超时、quality tier 和 segmentation reason。
- 全局 ingest/raw audit stream 可保留用于排错和重放，但 distiller 默认输入应切换到分段后的 trajectory bundle；若从 legacy/global raw stream 重建分段，必须生成 migration proposal 或 recovery record，不得静默覆盖。
- 残余风险为：该设计尚未在 `/home/jichao/agent-trajectory` 实现，真实 session/thread 字段、Stop 边界、空闲超时和人工 marker 策略仍需验证。

## 1.39 2026-07-09 agent-trajectory P1 Raw Bundle 实现写回

- `/home/jichao/agent-trajectory` 已提交 `243585f feat: store raw events per trajectory`，本地未推送远程。
- 已同步 agent-trajectory overview current、P1 initial design、项目总览和本结构审计。
- 本轮不提升正式知识，不改变 `created_but_not_fully_verified` 状态，不新增或保留 `single_pass_recoverable: true`。
- 当前实现变化为：取消 P0 集中 `trajectories/raw_events.jsonl` 和 `phase0_feasibility_report.json` 兼容输出；collector 只写 `trajectories/raw/<trajectory_id>/raw_events.jsonl`、`trajectory_meta.json`、`artifact_index.json`、`snapshot_refs.json`，report 聚合 per-trajectory bundle 并写入 `trajectories/collection_report.json`。
- 分段规则已实现基础版：`session_id + workspace` 归属同一 active trajectory，session 变化、workspace 变化会创建新 trajectory，`Stop` 后新的 `UserPromptSubmit` 会创建新 trajectory；空闲超时、人工 marker、capture policy 和 distiller 输入切换仍未实现。
- 验证结果：`PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -v` 11 个测试通过。

## 1.40 2026-07-09 agent-trajectory 异步 Semantic Distillation Skill 实现写回

- 已直接修订 `02_Projects/agent-trajectory/agent_trajectory_initial_design.md` 的 1.7.3 异步 Semantic Distillation 设计，避免新增补丁文档影响后续检索准确率。
- 已同步 agent-trajectory overview current、项目总览和本结构审计。
- 本轮不提升正式知识，不改变 `created_but_not_fully_verified` 状态，不新增或保留 `single_pass_recoverable: true`。
- 当前设计变化为：异步 Semantic Distillation 作为 `/home/jichao/agent-trajectory` repo-local 中文 skill 维护，并通过 `~/.codex/skills/semantic-distillation` 软链接暴露给 Codex runtime；skill 不进入 hook、collector、scheduler 或 daemon 的同步路径，只处理明确指定的 `trajectory_id` 或 raw bundle。
- 当前实现变化为：新增 `skills/semantic-distillation/SKILL.md`、`distiller/scripts/prepare_distillation.py` 和 distiller 单元测试；确定性脚本读取 `trajectories/raw/<trajectory_id>/`，写入 `trajectories/distilled/<trajectory_id>/<distillation_run_id>/` 下的 `run_meta.json`、`evidence_index.json`、`distilled_experience.json` 和 `distilled_experience.md` 脚手架。
- 验证结果：`PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -v` 14 个测试通过；软链接 `/home/jichao/.codex/skills/semantic-distillation -> /home/jichao/agent-trajectory/skills/semantic-distillation` 已验证。
- 残余风险为：尚未用真实 trajectory 完成人工或 LLM 语义蒸馏、reviewer 复核、批量候选选择、daemon 调度或 distillation run 版本对比验证；`reviewer_status` 默认仍应保持 `unreviewed`。

## 1.41 2026-07-13 DMS Issue Analysis Skill 首个真实闭环写回

- 新增项目级维护记录：[[02_Projects/DMS/10_Issue_Analysis_Skill/Current Maintenance Records/2026-07-13-ADASL2-1565真实端到端验证与Jira中文写回修复]]。
- 已同步 Issue Analysis Skill 模块索引、项目方案、DMS 项目总览、项目总览和本结构审计；未整组创建或重写 current 文档组。
- 当前事实变化为：`ADASL2-1565` 已完成在线飞书读取、真实 Jira/Data 采集、Evidence Package、A 核 308/308 行确定性准备、Agent review、受约束结论和真实 Jira 新增评论；结论为 `partial/INSUFFICIENT_EVIDENCE/low`，不代表根因确认。
- Jira 写回已强制用户可见正文包含中文，模板从 Markdown 标题改为 Jira Wiki Markup 的 `h2.` / `h3.`、`*` 和 `bq.`，消除 `1. 1. 1.` 重复编号；中文纠正版评论 ID 为 `8654396`。
- R 核仍为 `skipped/r_core_analyser_not_available`；多 case、完整 DMS 状态链、并发去重和独立 recoverability verification 仍待完成。
- 本轮不提升正式知识，不新增 `single_pass_recoverable: true`。

## 1.42 2026-07-27 DMS Issue Analysis Skill R 核 Reference 分层写回

- 新增项目级维护记录：[[02_Projects/DMS/10_Issue_Analysis_Skill/Current Maintenance Records/2026-07-27-R核Reference分层与Skill瘦身状态同步]]。
- 已同步 Issue Analysis Skill 模块索引、项目方案、DMS 项目总览、项目总览和本结构审计；未创建或整组重写 current 文档组。
- 当前事实变化为：R 核项目流程已转换为 Skill 内的 `r-core-analysis.md` 与 `r-core-analysis-strategy.json`，并以项目来源文档 SHA-256 绑定输入快照；`SKILL.md` 已压缩为主流程、门禁和 reference 路由。
- R 核 analyser、输入适配、证据 ID 和 `r_core_result.json` 合同尚未实现，运行阶段继续为 `skipped/r_core_analyser_not_available`，既有 R 核/跨核归属禁用和置信度边界不变。
- Skill 结构校验、JSON/来源 hash/引用一致性检查、`git diff --check` 和仓库全量 55 项测试通过。
- 本轮不提升正式知识，不改变 recoverability 状态，不新增 `single_pass_recoverable: true`。

## 1.43 2026-08-12 Tracking 当前事实重新基线化

- 用户明确指定待合入主分支的 `feat/ljc/track_0812@244e5300` 及其注释澄清为 Tracking 当前代码事实，已据此局部同步 Tracking 五份 current 文档、DMS 项目总览，并新增 2026-08-12 重构闭环记录。
- 6 月分支中的 `2m/5m profile gate`、`selected-driver-only Body` 与 `body-to-hand finalized snapshot` 不再表述为 current；相关维护记录保留为历史设计与分支证据，没有改写或删除历史事实。
- 当前事实恢复为：Face 决定 driver identity；Body 以 active face owner 运行且 driver 优先；Hand 从本帧 body legacy map 获取 stable DRIVER owner，恢复阶段可能回退内部 body tracks；Hand 主流程拆为四个 private 子阶段。
- 本轮没有整组重写 current 文档，只校正与当前代码冲突的段落；默认入口、恢复顺序、`recoverability_status: partial` 均未变化。
- 未新增或保留 `single_pass_recoverable: true`；本轮不提升正式知识。runtime replay、单元测试、Body owner 误绑定和 Hand 左右槽稳定性验证仍未闭合。

## 1.44 2026-08-12 Tracking face-first 口径与完整流程补强

- 根据用户复核，将 Tracking current 的统一架构口径明确为 `face-first`，不再使用含混的 `head-first` 当前态表述；历史文件名和历史决策记录保持原样。
- `tracking_design_current` 与 `tracking_implementation_current` 已补充可直接对照代码的完整帧流程，包括 Face 卡尔曼预测、损失矩阵、损失项与门禁、匈牙利匹配、人员类型投票、唯一 DRIVER Face 过滤评分、Body 两阶段关联、Hand 左右槽两阶段匹配、生命周期与发布条件。
- 口径边界为：Face 是 identity、track id 和唯一 DRIVER 的主锚点；Body 是 face-owned evidence；Hand 依赖 stable DRIVER Body evidence。调用顺序与语义主线均不得写成 body-first。
- 本轮只修订 current 表述和追加维护记录更正，不修改 DMS 代码，不改变 `recoverability_status: partial`，不新增 `single_pass_recoverable: true`。

## 1.45 2026-08-12 Tracking Face 遮挡续跟与 Hand 级联生命周期写回

- `DmsTrack` 已提交 `3a2ed302 Fix Body and Hand lifecycle coupling`，并新增项目级维护记录：[[02_Projects/DMS/04_Tracking/Current Maintenance Records/Face遮挡期间Body续跟与Hand级联生命周期修复闭环记录-2026-08-12]]。
- 已局部同步 Tracking 五份 current 文档和 DMS 项目总览；没有整组重写 current，也没有改变默认入口或默认恢复顺序。
- 当前生命周期事实变化为：已有 Body 在 Face 短时 miss、Face track 尚存期间继续自身 tracking；仅当帧有效 Face 允许 Body acquisition；Face 真正删除或 Body miss 达阈值时删除 Body，并同步删除同 owner Hand。
- retired Body 容器、同区域 orphan Hand 清理与 Hand 跨 Body 生命周期残留路径已移除；历史记录保持不变，作为当时方案证据继续保留。
- `git diff --check` 与 `bash scripts/compile_j6b.sh` 全量构建通过；板端 runtime replay、Face 遮挡恢复和 Hand 左右稳定性仍待验证。
- `recoverability_status` 保持 `partial`，未新增或保留 `single_pass_recoverable: true`，本轮不提升正式知识。

## 1.46 2026-08-17 Tracking Hand 跟踪/获取分离与实际左右映射写回

- `DmsTrack` 当前代码基线更新为 `feat/ljc/track_0812@13efd826`，包含 `04da47b8 Separate Hand tracking from slot acquisition` 与 `13efd826 Map image-side Hands to physical sides`。
- 已局部同步 Tracking 五份 current 文档、DMS 项目总览，并新增项目维护记录：[[02_Projects/DMS/04_Tracking/Current Maintenance Records/Hand跟踪与空侧获取分离及实际左右发布映射记录-2026-08-17]]；没有整组重写 current，也没有改写历史记录。
- 当前 Hand 事实变化为：已有轨迹先使用 `HandMatchLoss` 匹配并推进 hit/miss，tracking 后剩余 detection 才以 `HandAnchorLoss` 获取空侧；内部 left/right 表示图像坐标侧，发布时同时交换实际左右 map 与 `instanceType`，继承 key 不变。
- 验证边界为：`04da47b8` 有 J6B 全量编译通过记录；`13efd826` 由用户报告单次编译运行验收通过，但缺少可重放日志、样本标识和代表性视频统计。本次知识同步期间被停止的重复编译不计为通过。
- `recoverability_status` 继续保持 `partial`，未新增或保留 `single_pass_recoverable: true`，本轮不提升正式知识。

## 1.47 2026-08-25 Tracking 副驾手误关联主驾 Hand 修复写回

- 新增项目级维护记录：[[02_Projects/DMS/04_Tracking/Current Maintenance Records/副驾手误关联主驾Hand归属门禁修复与板端回灌验证记录-2026-08-25]]，并局部同步 Tracking 五份 current 文档与 DMS 项目总览；没有整组重写 current，也没有改写历史记录。
- 当前主线更新基线为 `feat/ljc/track_0825@b0a8da10`（`avoid assigning hand of other passengers to driver`）：删除旧 30% Body 横向扩框，Hand tracking、空侧 acquisition 和 publish 统一使用面积比、中心/交叠与非主驾 Body 竞争归属门禁；`DmsTrack::Init/Update` 和四类 legacy map ABI 不变。
- 验证证据为 J6B 全量编译、SDK 本地/板端校验及 `/ota/dump` 999 帧完整回灌。可比窗口 driver-only 保持 241，non-driver-only/both/none 从 127/7/7 变为 0/0/0，目标副驾小手误发布样本结论为 `passed_with_risks`。
- `/ota/TC001`、`/ota/TC004` 在板端不存在；代表性数据、Body 边界召回、多人重叠、不同车型和专项数据仍待验证。回灌日志中的 `bcbdf40a-dirty` 仅表示构建发生时的历史标识，不是 current 代码基线风险。
- `recoverability_status` 继续保持 `partial`，未新增或保留 `single_pass_recoverable: true`，本轮不提升正式知识。

## 1.48 2026-09-05 AI Career GPU 基础桥接与检查点同步

- AI Career 在 Phase 2-A 内前置 GPU 基础子阶段；同步整体方案、项目总览、学习文档索引、个人学习记录和滚动检查点。
- P02A-01 明确为经 AI 整理优化的个人学习笔记，仅补定位与阅读路由，保留现有机制正文；个人掌握情况由学习记录承载。
- 依据为用户自述及本次更新请求；未新增课程完成、能力通过或训练运行证据，未提高 evidence level。
- 继续采用项目总览 + 学习笔记 + 学习记录 + 滚动检查点，不创建五份 current 文档组；single_pass_recoverable 保持 false。
- 原 2026-08-20 恢复安排及本次调整关系在 [[02_Projects/AI-Career-Transition/20_学习记录/P02A_VLM模型工程认知_学习记录]] 第 1.7 节保留。

## 2026-09-15 AI Career独立实验方案与恢复入口同步

- 新增[[02_Projects/AI-Career-Transition/00_规划/Qwen3.5-9B睁闭眼分类微调与部署实验方案]]，跨阶段实验全貌独立于P2A教学正文；当前仅planned。
- 同步整体学习方案、阶段记录、固定检查点、项目总览和项目区入口；旧前瞻路线及检查点快照保留，替代原因与授权见阶段记录1.13。
- 来源卡先入04_Sources并同步来源索引；教学正文只局部补机制，未提升正式知识。
- 当前恢复为数据/标签审计，截图硬件信息不等于模型运行验证；无新增训练、DDP或部署完成声明。
- 保持现有“项目总览+学习文档/记录+滚动检查点”，不创建overview_current组，不提高single_pass_recoverable或evidence level。

## 2026-09-16 AI Career连续主实验记录与更新规则

- 新增[[02_Projects/AI-Career-Transition/30_实践记录/Qwen3.5-9B睁闭眼分类微调与部署实验记录]]及连续模板，实际步骤/决策由主记录承载，方案保留路线和门禁；维护规范明确同范围例行事件主动追加、失败保留及检查点同步。
- 总览、实践索引、整体/独立方案、学习记录与固定检查点同步，最新恢复为S01模型资源选型验证；旧待审计/unknown计划由用户四类/批次/跳过审计决定接替并保留历史片段。
- 本地权重header核验工件由主记录以路径与hash引用，不替代原始模型或证明payload完整性。用户运行截图仍标报告证据；无GPU峰值或模型训练成功声明。
- 不创建current文档组、不提高single_pass_recoverable、不提升正式知识；本次依据为2026-09-16明确写入及逐步更新授权。

## 2026-09-16 AI Career恢复层级纠正

- 按用户明确纠正，固定学习检查点始终作为整个学习方案的全局恢复入口；当前指向VLM实验不改变其职责。
- 同步项目总览、维护规范、检查点scope、实验方案/记录与模板；恢复为全局检查点→对应阶段/任务→实验步骤。
- 实验事件与运行状态不变；更正与旧表述见实验记录1.7，不创建current组、不提高证据或recoverability。

## 2026-09-16 AI Career实验正文与证据附录分离

- 按人类连续阅读要求，将主实验记录原1.4.3事件及原1.6～1.7历史完整移入[[02_Projects/AI-Career-Transition/30_实践记录/Qwen3.5-9B睁闭眼分类微调与部署实验附录]]；原恢复层级更正现位于附录B节，旧组织规则保存在C节。
- 正文仍承载当前实验配置、分析和下一步；附录保存来源与hash，规范、模板、实践索引及项目总览同步。学习全局检查点优先的恢复顺序不变。
- S01进行中及GPU实测待执行状态不变，不修改全局检查点、不创建current组、不提高验证等级或recoverability。

## 2026-09-16 AI Career S01资源准备推进

- 根据本轮GPU/模型目录结果，更新实验正文、附录及全局检查点的下一动作，并同步项目总览。资源准备已完成，processor脚本已提供待运行；未声明模型加载或GPU峰值通过。
- 脚本由正文链接，hash及来源边界由附录S01-R007～R008保留。实验阶段、事实源结构及recoverability不变。

## 2026-09-18 AI Career实验闭环优化

- 先改独立实验方案，再同步记录、检查点与总览。基线/归因/针对性干预/复评成为质量主线，GT-crop仅为诊断；旧条款存实验附录G节并双向关联。
- 既有processor/加载结果及当前单图推理任务不变，不提升验证等级、正式知识或recoverability，不创建current组。

## 2026-09-18 AI Career检测任务合同更新

- 先更新方案，后同步记录、检查点及项目总览：主任务改为眼睛定位＋状态，左右采用图片坐标，无强制分类A/B。旧合同存附录H节并双向关联。
- 保留原路径与历史测量；新坐标/缺失合同和长度复核待完成。未迁移脚本/数据，未提升验证等级或recoverability，不创建current组。

## 2026-10-02 Model Training 默认来源与方案正文优化

- 用户明确决定：过滤数据取代未过滤快照作为后续默认来源；原始快照只作追溯，不改已有冻结 split。
- 主方案正文保留字段结构、按批次统计后进行语义对齐的方法和分析边界；命名对照及统计原文移入既有过滤执行记录第 7 节，双向标明替代关系。
- 同步 overview/spec、模块索引及 DMS 项目总览。current 文档组入口和验证/recoverability 状态不变，未声明代码或训练执行完成。


## 2026-10-03 AI Career抽样诊断与正式baseline状态更正

- 按用户澄清与写入授权，将Qwen3.5-9B已有40图定位为开发集抽样诊断，当前恢复改为S02-B正式baseline准备；先固定数据集/评测合同并完成验证清单全量推理，再决定质量训练。
- 主记录1.4.5、方案E1、检查点、项目总览、实践索引和项目区入口同步；原始指标与历史决定保留，更正与双向接替见[[02_Projects/AI-Career-Transition/30_实践记录/Qwen3.5-9B睁闭眼分类微调与部署实验附录#R 2026-10-03 开发集抽样诊断更正与正式baseline阶段]]。
- 本次仅修订阶段定位和推进顺序，正式baseline尚未执行；不新建current文档组，不改变事实源层级、不提高evidence level或single_pass_recoverable。


## 2026-10-08 AI Career S02阶段依赖重排

- 当前恢复入口从旧S02-B正式baseline准备更新为S02-B batch size与DP推理实验；正式baseline编号为S02-C。同步实验方案、主记录、检查点、项目总览、实践索引及项目区总览；不新建current文档组。
- 双向接替及旧主记录快照见[[02_Projects/AI-Career-Transition/30_实践记录/Qwen3.5-9B睁闭眼分类微调与部署实验附录#U 2026-10-08 S02阶段按实验依赖重排]]；旧审计事件原样保留，不能作为当前阶段入口。历史运行指标未改、无新增实验结果、不提高证据等级或recoverability。

- 用户人工确认正式数据集构建成功，S02-B输入前置条件记为通过；性能实验与正式baseline仍待完成。

## 2026-10-16 AI Career S02-B operator分析回写

- 用户提供云端operator结果并授权回写；主记录新增1.4.5.2.1，附录新增1.9保存原始字段、归一化表和样本覆盖，总览同步下一步。
- 证据为本地工件读取与复算，未重跑GPU；阶段边界、实际后端、硬件瓶颈、DP、正式baseline及训练均保留验证缺口。
- 旧benchmark/profile与当时安排保留，新旧节互相定位；来源卡追加官方后端分支依据。不改变任务合同或事实源层级，不创建current组，不提升正式知识或single_pass_recoverable。全局学习恢复仍由原检查点负责。


## 2026-10-18 AI Career S02-B trace数据与分析分层回写

- 按用户授权，附录新增1.10保存同轮B1/B16/B32 trace数据、关联方法和边界；实验记录新增1.4.5.2.2，参考方案的问题、对照、判断结构组织分析与下一步；同步项目总览的核验进度。
- 原2026-10-16记录与数据保留，通过新旧节双向说明接续时间线/标记核验状态；不把本地源码核对等同云端版本确认，不将活动覆盖或资源上限等同硬件饱和。
- 此次为已有云端工件的复核，未新增GPU运行或验证后端、DP、正式baseline、训练；不改变设计合同、事实源层级、全局学习入口，不新建current文档组，不提升证据等级或recoverability。

## 2026-11-18 AI Career职业定位与恢复优先级同步

按用户确认，将主方案及总览定位收敛为多模态推理部署 / ML Systems，明确硬件基础边界；检查点、学习与实践索引同步性能专题停止点及S02-C准备任务。README、项目区入口和能力地图同步导航，旧条款及替代依据见 [[02_Projects/AI-Career-Transition/Current Maintenance Records/职业定位与实践优先级调整-2026-11-18]]。全局检查点仍负责学习恢复，实验记录仍负责运行事实；既有Phase关闭、证据等级及single_pass_recoverable=false保持原边界，未创建current文档组或新增运行结果。

## 2026-11-28 ai_cad流程对照与阶段证据迁入

按用户明确要求，以 [[02_Projects/ai_cad/SOR流程与实现对照]] 作为后续流程审查入口：SOR为主，Part补充构造，顺序疑点再查视频；暂停两个偏置实现，先核对需求与实现缺口。它仅替代此前实施优先顺序，不改变SOR、澄清回复或历史实测结论。实施步骤和实践跟踪追加反向说明，项目入口同步。

代码仓STEP34_RECONSTRUCTION、STEP5_REVIEW正文迁入ai_cad技术参考目录，按用户后续要求删除代码仓旧路径及相关导航；原文和验证边界保留，只修复迁移链接并加历史记录说明。未创建current文档组、提升正式知识或recoverability。原始需求仍由用户需求文档及签字版SOR负责，流程对照不替代它们。

## ai_cad知识树审计入口同步（2026-12-05）

项目继续由SOR流程对照承担总入口，新增 [[02_Projects/ai_cad/知识树需求工序检查映射与能力审计]] 及逐步明细承接新版知识树映射和能力审计。实施步骤、开发方案、项目总览和实践跟踪已同步；历史技术验证记录保留，代码仓不恢复导航副本。本次未创建current文档组、未声明或提高single_pass_recoverable，未提升正式知识或CAD/DS证据等级。

## 2026-12-05 ai_cad统一架构与当前文档收敛

按用户明确批准的实施方案，当前入口由项目总览分流至用户需求、架构与开发方案、实施与验收。原SOR流程对照的阶段映射合入 [[02_Projects/ai_cad/方向盘骨架实施步骤]]，接替上两条审计记录中的旧流程入口；知识树两篇移为受控附录，实践跟踪转为历史记录。来源快照、哈希及双向替代说明见 [[02_Projects/ai_cad/历史记录/2026-12-05架构迁移前/归档说明]]。

能力状态统一由代码能力目录及实测证据维护，知识库不重复手工统计。此次变更保留step3至step4、step5等验证原文，只同步迁移链接；不更改SOR、用户澄清或历史实测结论，不提高CAD/DS证据等级，不声明single_pass_recoverable。CAA插件按用户授权暂缓，临时HTTP客户端局部通过不能替代插件或完整骨架验收。

## 2026-12-05 ai_cad CAA前置条件更新

用户后续明确CAA/RADE已验证并授权继续完整方案，因此上一节的“CAA暂缓”仅保留为当时记录，当前状态由 [[02_Projects/ai_cad/方向盘骨架实施步骤#1.6 CAA前置条件解除与四关口证据]] 替代。该节反向说明替代原因及历史边界，登记源码、DLL与冻结注册日志证据。项目总览、技术方案和项目区入口同步为构建/加载通过，界面可见及实际点击驱动流程待验收；未把日志推定为完整插件通过。

本次不新增文档组、不迁移事实源、不改变SOR/澄清决定和历史CAD结果，不提升正式知识、DS状态或recoverability。原PID已退出只影响恢复操作，不撤销其历史加载事实。

## 2026-12-05 ai_cad关联基准局部证据同步

按已授权的实施及进度持久化要求，在实施步骤1.7补充关联原点、轴系与等效距离参考的合成内存创建/改参证据，并同步项目入口。代码索引`D:/ai_cad/migration/native-datum-progress.json`绑定报告路径与哈希；真实种子身份、保存重开、完整输入和DS仍未完成。原step3→step4记录只涉及另一段已保存流程，检索命中“轴系”不构成对本次B10证据的反证，原文不修改。保留原对称基准试验和保存失败事实，不提升历史证据、正式知识或recoverability，不另建当前文档。

同日后续证据见`D:/ai_cad/migration/native-basis-inputs.json`：真实样件六设计输入隔离后新建B10，替代前一阶段仅有夹具构造的当前判断；实施步骤1.7首尾显式说明替代范围并保留旧事实，两个总览同步。该样件证据不等于输入历史生成、完整CAS检查、保存重开、HTTP整链或DS通过，不改变事实源和正式知识等级。缺项收敛到保存环境、持久消费与后续轮圈能力，不另增能力统计文档。

## 2026-12-05 ai_cad轮圈引导局部证据同步

按已授权的能力补齐及进度持久化要求，在实施步骤1.8记录真实A面上多重提取、外推和比例分割的创建/改参证据，更新B30行及两个总览。代码索引`D:/ai_cad/migration/rim-guides-progress.json`绑定失败、恢复与改参报告哈希。preflight命中旧step3至step4记录，原文核对表明它是沿用既有轮圈引导的辐条流程；本次是新建上游引导，二者不构成矛盾，旧保存重开结论不改写。保存环境、复杂截面、完整轮圈和DS仍待完成，不提升正式知识或recoverability，不新增事实源或手工统计文档。


## 2026-12-05 ai_cad标准V5及持久流程状态同步

按用户“仅标准V5、记录环境注意事项、授权新窗口重建”的明确要求，实施步骤1.8.2替代上两条阶段记录中保存/HTTP链待验证的当前判断，并在1.8.1及两个总览设置后续入口。新证据索引为`D:/ai_cad/migration/save-entry-diagnosis.json`与`D:/ai_cad/migration/standard-rim-guides-acceptance.json`，分别绑定启动对照和五步真实HTTP重建、5→6mm局部重跑、重开读回报告。恢复5mm被重复候选规则拒绝，未宣称恢复成功。

Preflight命中的旧step3至step4原文是沿用轮圈的辐条阶段，与本轮从六输入新建基准/引导不矛盾，原文不改。历史失败、旧任务和来源保留，未提升正式知识、DS或recoverability。用户另行编辑的开发方案保持不动；长期插件构建与标准V5约束已写代码README，不另建重复当前方案。


## 2026-12-05 ai_cad宿主原生偏置局部状态同步

按已批准的能力补齐、验证与进度持久化要求，实施步骤1.8.3接替1.8中原生读回和创建待完成的当前判断，原段增加反向入口，两个总览同步。`D:/ai_cad/migration/caa-positioned-section-acceptance.json`绑定真实创建、改参、保存重开及测量证据，本次核对全部索引哈希一致；完整截面、服务消费、插件点击及DS仍未完成。历史失败事实不删除，开发方案用户改动保持不动。

写前preflight为manual_review：结论替代及旧step3至step4验证记录命中。已读取该原文，所述为已有轮圈上的辐条阶段，与本次新建轮圈截面偏置不冲突；仅按用户已明确授权更新该局部实测进度，原验证记录及受保护历史不改写。未新增事实源、正式知识或手工能力统计，不声明recoverability提高。当前待返回调用只记录观察事实，不猜测对话框内容或宣称接入成功。
