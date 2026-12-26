# 远程桌面

跨平台 C++ 远程桌面：被控端捕获屏幕并注入输入，控制端渲染画面并发送控制事件。
目标低延迟、高帧率、输入跟手。

## 当前进度

**默认分支是重写中的工程，尚未交付完整的远程桌面应用。**
Windows 平台已有 [DXGI Desktop Duplication 桌面采集](src/platform/win/desktop_duplication_win.cpp)
和 [SendInput 键鼠输入注入](src/platform/win/input_inject_win.cpp)的实现，
但这不等于已打通配对、桌面传输与 Android 远控。各模块的实现与验收状态见
[开发增量](docs/increments/README.md)和 [Windows 平台适配任务](docs/increments/003-platform-win/tasks.md)。

若要查阅此前基于 libwebrtc 的 Windows → Android 局域网原型，请打开
[M0 原型归档 `archive/m0-prototype`](https://github.com/Hex4C59/remote-desktop/tree/archive/m0-prototype)。
该快照保留旧版桌面采集、配对、视频传输和输入控制代码，不代表当前默认分支的能力或验收状态。

## 约束总纲

[AGENTS.md](AGENTS.md) 是强制约束：C++20 + CMake Presets/Ninja + CTest，SDD 规格先行，
TDD 红绿重构，线程模型与延迟预算不得为功能让步。任何代码变更先满足该文件。

与 AI 协作时，默认一次只做一个最小任务。怎样指定任务、哪些操作需要单独授权、交接时要看哪些证据，见[开发者与 AI 如何协作](docs/development.md)。

## 构建与验证

先将 `CACHE_ROOT` 设为仓库外的绝对路径。预设按工作树和配置分开写入
`$CACHE_ROOT/Build/<工作树目录名>/<预设名>/`。文档中的 `test-results/` 指
`$CACHE_ROOT/TestResults/<工作树目录名>/`，不在源码目录中生成。

本机在 Visual Studio x64 开发者 PowerShell 中进入仓库根目录。使用 Windows SDK 和
MSYS2 的 Clang，避免继承本机已失效的 LLVM 路径。下面的离线配置要求本地已有 GoogleTest v1.18.0：

```powershell
. E:\env.ps1
$env:CC = 'clang-cl.exe --target=x86_64-pc-windows-msvc'
$env:CXX = $env:CC
cmake --preset debug -DFETCHCONTENT_SOURCE_DIR_GOOGLETEST=E:/Cache/Packages/remote-desktop/googletest-1.18.0
cmake --build --preset debug -j 6
ctest --preset debug --output-on-failure
```

其他环境配置好编译器和 `CACHE_ROOT` 后，可直接用以下命令联网获取依赖、构建和测试：

```bash
cmake --preset debug          # 配置：Ninja + Debug + C++20 + BUILD_TESTING
cmake --build --preset debug  # 构建
ctest --preset debug --output-on-failure   # 全量测试
ctest --preset debug -R smoke --output-on-failure   # 只跑回路自检
```

另有 `release` preset（`cmake --preset release` 等），用于验证“断言降级为计数”的
Release 行为。它不出性能结论，只是让 Debug/Release 两种分支都被覆盖。

- `debug` preset 定义在 [CMakePresets.json](CMakePresets.json)，警告当错误（`RD_WARNINGS_AS_ERRORS=ON`）。
- GoogleTest 由 `FetchContent` 固定为 `v1.18.0`，来源与 tag 写在 preset 变量
  `RD_GTEST_REPOSITORY` / `RD_GTEST_TAG`，不在各处重复声明。
- 无法访问该仓库时，可把源码放到任意目录并加
  `-DFETCHCONTENT_SOURCE_DIR_GOOGLETEST=<目录>`；这只改变取源方式，不改变构建入口。
- 新增测试目标必须接 `gtest_discover_tests()`，否则 CTest 看不到用例。
- 两个非业务用例把文档约束变成可执行检查，任一失败即 `ctest` 失败：
  - `spec.structure` —— `docs/increments/` 的索引、状态、验收编号和文档顺序
  - `arch.layers` —— 依赖方向（DEP-01..05）与线程归属注释（THREAD-01/02）
  单独跑：`ctest --preset debug -R "spec.structure|arch.layers" --output-on-failure`。

## 文档

[文档索引](docs/README.md)汇总架构、控制协议、增量规格、开发模板和参考资料。

## 架构图

[![远程桌面目标架构](assets/architecture.png)](assets/architecture.png)

- [高清 PNG（3102 × 2104）](assets/architecture.png)
- [可编辑的 draw.io 源文件](assets/architecture.drawio)

图内容与 `docs/architecture/overview.md` 第 3、5.1、6.3 节对应。改图先改 `.drawio` 再导 PNG，
方法见 [drawio-architecture](.agents/skills/drawio-architecture/SKILL.md)。
参考报告自己的图在 `assets/references/`。
