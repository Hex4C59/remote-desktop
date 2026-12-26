# 测试与验收

先按改动类型确定要核对的结果，再从下表选择相关用例。功能验收沿用各增量 `spec.md` 的编号，`tasks.md` 记录计划覆盖，实际命令和结果写入 `test-results/`。目标用例按任务用于记录基线、复现缺陷或确认红灯和绿灯。交付时按[工程约束](../../AGENTS.md#2-构建与验证commands-first)和任务要求运行回归，按[开发者与 AI 如何协作](../development.md)交接。

本文与各增量中 `test-results/` 表示仓库外的证据根目录 `$CACHE_ROOT/TestResults/remote-desktop/`（本机 `E:\Cache\TestResults\remote-desktop\`）。历史记录按原相对路径查找；需要长期保留的原始证据另行归档。

## 按改动类型记录检查结果

先看[怎样选择开发步骤](../../.agents/skills/sdd-loop/SKILL.md#第-0-步判断这次要改什么)，再记录本次实际做过的检查：

| 改动类型 | 交接时要说明什么 |
| --- | --- |
| 讨论、读代码或给建议 | 只读结论和依据；不改文件，不把讨论当作运行过验证。 |
| 纯文档 | 核对了哪些事实、链接和章节锚点；RED/GREEN 不适用。若任务另要求构建回归，单独报告，不能用构建通过代替文档检查。 |
| 不改变约定行为的配置修改 | 列出配置应产生的效果及实测结果，例如 CTest 新用例是否真的出现在清单中并能运行。只读配置文本不能证明接线已生效。 |
| 纯重构 | 记录修改前的相关用例基线，以及修改后同一组用例和要求的回归结果。通过的基线不是红灯。 |
| 不改变已批准行为或门槛的性能优化 | 保留修改前后同条件的原始测量，记录设备、负载、构建条件、指标和采样口径。条件不一致或缺样时，说明为什么不能比较，不判通过。 |
| 新功能或约定行为变更（含开发工具），以及架构或公共接口变更 | 附获批规格和对应任务、验收编号及实测结果；行为验证按 TDD 记录真实红灯、绿灯和回归。 |
| 修复偏离已确认行为的缺陷 | 保留按原约定复现的失败断言和修复后同一用例的结果；编译或环境错误不算复现。 |

## 按改动选择验证

| 改动范围 | 目标用例或验收编号 | 核对内容 |
| --- | --- | --- |
| 增量索引、规格、方案、任务 | `spec.structure` | 文档结构、审批状态和索引一致性 |
| 模块依赖、线程归属 | `arch.layers` | 分层依赖和线程归属声明 |
| CMake、测试接线、公共头文件 | `smoke.*` | 测试可发现、可运行，公共头文件可用 |
| `RD_ASSERT` 或依赖其行为的代码 | Debug `core.assert.AssertDebug.*`、Release `core.assert.AssertRelease.*` | Debug 终止行为与 Release 计数行为 |
| 帧池、单槽移交、帧写入视图 | `capture.frame_handoff.*`，见下表 | 两个构建配置中的帧所有权和写入约束 |
| Windows 采样判定及原生资源报告解析 | 003 `PW-27`、`PW-28` | 预算边界、峰值回落、净减少、缺失/乱序记录，以及命名资源的缺失、残留、重复地址 |
| Windows 采集提交与资源释放 | 003 `PWH-01`～`PWH-08` | 三个独立 60 秒进程、一次 600 秒持续采集及独立诊断构建十轮释放；全部通过才关闭 T006 |
| Android 投屏授权、生命周期、像素和尺寸处理 | `AC-01`～`AC-08` | 按 Android 任务清单执行自动化用例 |
| Android 被控端候选 APK | `ACH-01`～`ACH-04` | 按 004 在 Android 14+ ARM64 真机验证授权、首帧和停止等行为，记录设备与产物 |
| Android 控制端 | `AN-01`～`AN-07` | 按 007 用固定 Gradle Wrapper 跑 `testDebugUnitTest` 和 `connectedDebugAndroidTest`，用 Debug CTest 验证共用 C++ |
| M1 首发组合 | `ANH-01`～`ANH-03`、`M1H-01`～`M1H-06` | Android 10+ ARM64 真机与 Windows 电脑局域网直连。保存设备、构建标识、链路与原始证据到 `test-results/m1/` |

[004 Android 被控端验收](../increments/004-android-screen-capture/tasks.md) · [007 Android 控制端验收](../increments/007-android-controller/tasks.md) · [001 M1 真机验收](../increments/001-android-controls-windows-over-lan/spec.md#42-真机验收)

```bash
# 查看可运行的用例名
ctest --preset debug -N
ctest --preset release -N

# 按改动选跑目标测试，例如帧移交
ctest --preset debug -R '^capture\.frame_handoff\.' --output-on-failure

# 全量 Debug 验证
cmake --preset debug
cmake --build --preset debug -j
ctest --preset debug --output-on-failure

# 涉及 NDEBUG 分支时加跑 Release
cmake --preset release
cmake --build --preset release -j
ctest --preset release --output-on-failure
```

### 帧移交现有用例

下表中的 CTest 名称统一带 `capture.frame_handoff.` 前缀。表内记录已接线的断言范围。 [帧移交规格](../increments/002-screen-frame-handoff/spec.md) · [测试源码](../../tests/unit/capture/frame_handoff_test.cpp)

| 规格编号 | CTest 名称后缀或构建检查 | 已接线的断言 |
| --- | --- | --- |
| `FH-01` | `FrameSlotTest.EmptySlotReturnsNullAndKeepsCounts` | 空槽返回与池计数 |
| `FH-02` | `FrameSlotTest.PublishedFrameKeepsDescAndPixelSize` | 同一帧、描述符与像素大小 |
| `FH-06` | `FrameSlotTest.PublishNullIsNoOp` | 空发布保留槽状态与池计数 |
| `FH-07` | `FramePoolTest.ExhaustedPoolReturnsNull` | 池耗尽时的空返回与计数。采集端跳过、分配和时延仍需证据 |
| `FH-08` | `FramePoolTest.ReleasingAllRestoresCapacity` | 释放后恢复池容量 |
| `FH-19` | `frame_handoff.h` 中的 `static_assert` | 构建目标上的原子类型无锁约束。以构建结果为证据 |
| `FH-23` | `FrameWriteViewTest.WritableBeforePublish`，以及 Debug 的 `FrameWriteViewTest.ClosedAfterPublishAbortsInDebug`、Release 的 `FrameWriteViewTest.ClosedAfterPublishInRelease` | 发布前视图可用，发布后 Debug 的描述符访问触发断言，Release 的描述符与像素视图返回空值。其余规格断言仍需证据 |

## 属性测试与复现

先从已批准的规格确定要检查的不变量。以 `FH-09` 为例，生成合法的帧发布、取得和释放序列，按规格在每步结束的快照检查池容量守恒，并在清理后检查容量恢复。保存失败输入、种子、复现命令和被测版本。能缩减输入时保留最小反例，并把有效反例加入固定回归用例。

## Windows 内存验收口径

003 在 2026-11-27 明确批准进程提交预算：原 40 帧预热后，PWH-01 的每个 60 秒进程和 PWH-07 的一次 600 秒采集，末样相对首样净增最多 64 KiB，逐秒样本的最大增量最多 256 KiB。三个固定的 PWH-01/06 独立进程均须通过。保存实际采样时间，不从原始 `PrivateUsage` 扣除估计的运行库开销，末样在排序、打印和销毁前获取。

提交预算不能独立证明无泄漏。项目热路径分配或引用泄漏须修复；PWH-08 在独立诊断构建中检查十轮正常/在途销毁，确认在用资源确被识别、作用域结束后两秒内无项目命名对象残留，帧池归零。诊断能力不足或缺少报告均保持开放。PWH-06 的全部调用 ≤ 6 ms 仍在原 60 秒窗口判定，PWH-07 另存长时间统计。 [完整 Windows 条款](../increments/003-platform-win/spec.md#52-真机testsintegration需交互式桌面) · [运行说明](../../tests/integration/platform/win/README.md)

## 记录实际验收

每次验证记录被测 Git SHA、相关未提交改动范围、平台和构建配置。按检查项、验收编号或 CTest 名称记录实际命令、观察结果和日志路径。区分 `通过`、`失败` 和 `未运行`：失败写明实际结果与预期的差异，未运行写明原因，不能当作通过。新增行为同时记录红灯的失败原因和绿灯的结果。候选 APK 另记版本、产物标识和真机型号，首帧和回调耗时按增量规格记录。仅执行了部分断言时，列出尚无证据的验收条件。自动化结果不代替真机结果或开发者最终验收。
