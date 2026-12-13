# Rust MSVC Windows 一键安装包 · 打包文档

本文档是 Rust MSVC 打包链路的唯一权威说明。构建配置位于 [builders/rust](../builders/rust)：

| 文件 | 作用 |
| --- | --- |
| `build.ps1` | 构建脚本：版本发现 → 下载 → 组装暂存目录 → 冒烟测试 → 编译安装包 → 输出元数据与发布说明 |
| `setup.iss` | Inno Setup 6 安装器脚本 |
| `Languages/ChineseSimplified.isl` | 安装向导简体中文语言包（官方 Inno Setup 安装包不含此文件，必须随仓库携带） |
| `setup.ico` | 安装器图标（Rust 官方图标，随仓库保存） |

> 方案可行性、许可风险与历史验证记录见 [rust-msvc.md](rust-msvc.md)（实施前的调研文档，非本链路权威说明）。

## 1. 产物规格

| 项 | 值 |
| --- | --- |
| 产物文件 | `rust-<version>-msvc-setup-x64.exe`（LZMA2 固实压缩 + 128 MB 字典；2026-12 实测 1.100.1：安装包 202,801,986 字节 / 193.4 MiB。更早的 1.99.1 实测：官方默认组件归档合计 265.6 MiB / 278.5 MB、暂存树 2,021,339,090 字节 / 1.88 GiB、安装包 179.9 MiB——体积随组件增减浮动） |
| 附带文件 | `*.exe.sha256.txt`（校验值）、`build-info.json`（版本/来源元数据）、`release-notes.md`（Release 正文） |
| Release 标签 | `rust-<version>-msvc`；另有常青别名 `rust-latest`（资产名固定 `rust-setup-x64.exe`，README 下载链接指向它，每次构建原地覆盖，当前指向 `1.100.1`） |
| 规格 | 官方 Rust **`default` profile** 全部组件（`rustc` / `cargo` / `rust-std` / `rust-docs` / `rustfmt-preview` / `clippy-preview`）**外加 `rust-analyzer-preview`**（官方 `default` 不含它，但开发环境需要语言服务，见 §6）· x86_64-pc-windows-msvc · stable channel |
| 默认安装目录 | `C:\pf\rust`（安装向导中可修改，**不带版本号后缀**） |
| 安装后命令 | `rustc`、`cargo`、`rustfmt`、`cargo fmt`、`cargo clippy`、`rust-analyzer`（安装目录的 `bin` 加入系统 PATH，`%USERPROFILE%\.cargo\bin` 加入用户 PATH，新开命令行即可用） |
| 运行时依赖 | 无（免 Visual Studio：无系统 MSVC 工具链时用内置 LLD 链接器 + 经 xwin 提取的 Windows SDK / CRT 兜底；系统已有 VS C++ 工具 + SDK 时走官方默认） |
| 权限 | 需要管理员（在 C 盘根目录创建文件夹、改写系统 PATH、写系统级环境） |
| 卸载 | 控制面板 / 安装目录下 `unins000.exe`；文件、系统/用户 PATH 条目与 `%USERPROFILE%\.cargo\config.toml` 中的目标段一并清理（用户 PATH 条目仅在由本安装器新增时回收） |

## 2. 触发构建（GitHub Actions）

手动触发，构建成功后自动发布 Release；另有每周定时自动构建（北京时间每周五 02:00，cron `0 18 * * 4` = UTC 周四 18:00）。定时触发不携带 inputs：`rust_version` 留空即从官方 stable channel 自动发现最新版。

1. 仓库 **Actions** 页签 → **Build Rust MSVC** → **Run workflow**；
2. 输入参数：

| 参数 | 说明 |
| --- | --- |
| `rust_version` | 不带 `v` 的精确版本号，如 `1.100.1`；留空则从官方 `channel-rust-stable.toml` 取最新 stable |
| `draft_release` | 勾选后 Release 以草稿形式发布，不打公开标签 |

3. 构建完成后在 **Releases** 的 `rust-<version>-msvc` 标签下载安装包；工作流同时上传同名 build artifact。该标签已有公开（非草稿）Release 时本次不重复发布、不覆盖既有资产。随后把本次安装包以固定资产名 `rust-setup-x64.exe` 覆盖到常青别名 `rust-latest`（勾选 `draft_release` 时不更新），README 的下载链接只指向它。

## 3. 安装包行为

- 双击安装，向导默认目录 `C:\pf\rust`，可自行修改。
- 安装内容即暂存树 `build/stage/rust` 的原样释放：`bin\`（`rustc.exe` / `cargo.exe` / `rustfmt.exe` / `cargo-clippy.exe` 等）、`lib\rustlib\`（标准库与内置 LLD）、`share\doc\rust\html\`（官方 rust-docs 的离线 HTML 文档，对应 `rustup doc` 的内容）、`crt\` / `sdk\`（经 xwin 提取的 CRT/SDK 头文件与库），安装器不在安装期下载或拼装任何内容（唯一例外是"完成"页可选的 VS Build Tools 引导器，其下载发生在 Rust 安装完成之后、由用户勾选触发）。安装树里**没有** `.cargo\` 占位目录——兜底配置只写用户级 `%USERPROFILE%\.cargo\config.toml`。
- PATH（**必加，无安装选项**）：`{app}\bin` 加入**系统** PATH，保证新开命令行中 `rustc` / `cargo` / `rustfmt` 可直接使用。
  - 安装时幂等追加（不重复、不动无关条目、顺带去空条目），并广播 `WM_SETTINGCHANGE`；
  - 卸载时精确移除该条目，其余 PATH 内容保留。
- **用户级 PATH（对齐官方 rustup）**：安装时把 `%USERPROFILE%\.cargo\bin` 追加到**用户** PATH（`HKCU\Environment`）——
  - 条目内容与官方 rustup 写入的完全相同（保留 `%USERPROFILE%` 字面量），使 `cargo install` 装出的子命令可直接按名调用；
  - 比较条目时先把 `%USERPROFILE%` 展开，因此"字面量形式"与"已展开形式"视为同一条目，重复安装不会追加重复项；
  - 卸载时**仅当该条目由本安装器新增**才回收（依据 `HKCU\Software\win-env\rust` 的记录值）；机器上若已装官方 rustup 并自带该条目，则保持不动。
- **可选安装 C/C++ 编译工具链（收尾页勾选项，与 Rust 安装完全解耦）**：
  - Rust 全部装完、进入"完成"页后才出现该勾选项；**默认不勾选**，静默安装（`/SILENT`）时不显示也不执行（`skipifsilent`）。因此工具链装不装、装成功还是中途取消，都**不影响本包自身的安装结果**。
  - 仅在探测不到可用 MSVC 工具链（VS C++ 工具目录 + Windows SDK 注册**未同时成立**）时显示。
  - 勾选并点击"完成"后启动内嵌的微软官方 `vs_BuildTools.exe` 在线引导器（约 1.5 MB，释放到 `%TEMP%\win-env\`），参数为 `--norestart --nocache --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --lang zh-CN en-US`，**保留微软安装器自身的图形界面**（不加 `--quiet`）：用户能看到真实进度与成功/失败结果，也可随时取消。`--nocache` 避免残留 1–2 GB 包缓存。
  - 以 `nowait` 方式调起后安装向导立即退出，不阻塞、不接管其进度；引导器失败也不会让本安装包报错。
  - 该工具链由微软安装器独立管理（独立卸载项），**卸载本包时不会移除**；安装包对它的唯一职责是"提供入口并调起官方引导器"。
  - 若此前以"无 MSVC"状态安装过，`ssPostInstall` 写入的兜底 LLD 配置段会保留：`cargo` 仍用 rust-lld 链接，而 `cc` crate 会用新装的 `cl.exe` 编译 C 源码，两者可同时工作。
  - 构建期只下载并内嵌引导器本身（记录其文件版本到 `build-info.json`），不做离线 layout。
- **Cargo 链接器配置（"与官方一致"优先，安装时按环境决定）**：安装器在 `ssPostInstall` 探测系统是否已有可用的 MSVC 工具链——
  - **探测到**（系统存在 VS C++ 工具目录 `…\VC\Tools\MSVC`，且 Windows SDK 已注册）：**不写任何 cargo 配置**，与官方 rustup 行为一致，rustc 自行发现 `link.exe` 与 SDK 库路径；若此前在无 VS 机器上安装过并残留本段，安装时一并回收；
  - **探测不到**：写 `%USERPROFILE%\.cargo\config.toml`，新增/替换 `[target.x86_64-pc-windows-msvc]` 段——`linker` 指向安装目录内 rustc 自带的 `lib\rustlib\x86_64-pc-windows-msvc\bin\rust-lld.exe`（`{app}` 绝对路径，不依赖 PATH；**不能**指向 `gcc-ld\lld-link.exe`，原因见 §6），`rustflags` 追加 `-L` 指向 `crt\lib\x86_64`、`sdk\lib\ucrt\x86_64`、`sdk\lib\um\x86_64` 三个库目录；
  - **段级合并**：文件已存在时只替换本段，保留用户其他配置；本段首行是标记注释 `# win-env: fallback linker config (removed on uninstall)`，卸载（以及装入有 VS 机器时的清理）**只删除带该标记的段**，用户手写的 `[target.x86_64-pc-windows-msvc]` 段一律不动；若文件仅剩空白则删除文件。
  - 探测规则**偏保守**：误判为"不可用"最多是多写一份可用的兜底配置（无害），误判为"可用"却实际不可用才会让用户构建失败，因此要求 VS C++ 工具目录与 SDK 注册**同时**成立。
- 安装器固定 `AppId`（`{{7E3B9A2D-4C5F-4E8A-B1D6-9F0A3C7E2B51}`），重复安装/升级替换同一安装实例。

## 4. 组件来源（官方渠道）

| 组件 | 来源 | 取用内容 |
| --- | --- | --- |
| Rust 工具链 | <https://static.rust-lang.org/dist/channel-rust-stable.toml>（指定 `-RustVersion` 时改用该版本自己的 `channel-rust-<version>.toml`） | 版本、各组件精确 URL 与 **SHA-256**；下载 `rustc` / `cargo` / `rust-std` / `rust-docs` / `rustfmt-preview` / `clippy-preview` 的 `-x86_64-pc-windows-msvc.tar.gz`（即官方 `[profiles] default`），逐个校验后合并为暂存树（rustfmt / clippy 的**归档文件名**为 `rustfmt` / `clippy`，无 `-preview`，见 §6） |
| LLD 链接器 | **rustc 组件自带**，无独立下载 | `lib\rustlib\x86_64-pc-windows-msvc\bin\rust-lld.exe`（多 flavor 通用驱动，`linker` 直接指向它；`gcc-ld\{ld.lld,ld64.lld,wasm-ld,lld-link}.exe` 只是它的 flavor 包装器，本包不使用） |
| Windows SDK / CRT | 微软官方 CDN（`https://aka.ms/vs/17/release`），经 [xwin](https://github.com/Jake-Shadle/xwin) 提取 | `crt\`（VC 头文件与 `msvcrt`/`vcruntime` 导入库）、`sdk\`（UCRT 与 Windows SDK 头文件/`kernel32` 等导入库） |
| 版本发现 | GitHub API（xwin 最新 release） | 自动取最新 xwin 的 Windows MSVC `.tar.gz` 资产，避免硬编码版本被清理后 404 |
| VS Build Tools 引导器（可选任务） | 微软官方 `https://aka.ms/vs/17/release/vs_BuildTools.exe` | 仅内嵌约 1.5 MB 的**在线引导器**（不做离线 layout：完整 layout 约 2+ GB，超出 GitHub Release 单资产 2 GB 上限）；构建期记录其文件版本到 `build-info.json` |
| 安装器 | [Inno Setup 6](https://jrsoftware.org/isinfo.php) | GitHub windows runner 预装；缺失时 workflow 用 Chocolatey 兜底安装 |

## 5. 本地构建

前置：Windows + PowerShell 5+；编译安装包需要 Inno Setup 6（仅组装阶段可跳过）。本机执行策略禁止未签名脚本时，用 `powershell -NoProfile -ExecutionPolicy Bypass -File ...` 调起。

```powershell
# 完整构建（自动发现最新 stable，产物在 build\output）
powershell -NoProfile -ExecutionPolicy Bypass -File .\builders\rust\build.ps1

# 只做下载与组装，不编译安装包（产物在 build\stage\rust）
powershell -NoProfile -ExecutionPolicy Bypass -File .\builders\rust\build.ps1 -SkipCompile

# 指定版本
powershell -NoProfile -ExecutionPolicy Bypass -File .\builders\rust\build.ps1 -RustVersion 1.100.1
```

构建脚本参数：

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `-RustVersion` | 空（自动发现） | 不带 `v` 的精确版本号，如 `1.100.1` |
| `-BuildDir` | `<repo>\build` | 缓存/暂存/输出目录（rust 暂存树在 `build\stage\rust`，与其他环境隔离） |
| `-SkipCompile` | 关 | 只组装不编译 |

ISCC 查找顺序：`ISCC` 环境变量 → `C:\Program Files (x86)\Inno Setup 6` → `C:\Program Files\Inno Setup 6` → PATH。

输出：

- `build\output\rust-<ver>-msvc-setup-x64.exe`
- `build\output\rust-<ver>-msvc-setup-x64.exe.sha256.txt`
- `build\output\build-info.json`（版本、channel 日期、目标、组件 URL、LLD 版本与来源、xwin 版本、大小、SHA-256）
- `build\output\release-notes.md`（Release 正文）

## 6. 设计约定

- **不硬编码版本**：Rust 补丁版本从官方 channel TOML 解析（`[pkg.rust].version` 去括号后缀，顶层 `date` 为 channel 日期），组件 URL 亦直接取自该文件，不猜测；解析为空立即终止。TOML 解析（PS 5.1 无内置解析器，只能按行扫描）需同时兼容 `[table]` 与 `[[array-of-table]]`：2026-11-08 实测 live `channel-rust-stable.toml` 的 per-target 组件节是**单括号** `[pkg.rustc.target.x86_64-pc-windows-msvc]`（旧版本的 `[[...]]` 双括号回忆已过时，但两种都接受，避免上游序列化方式变化时静默解析为空）。节名匹配用 `^\[+(.+?)\]+$` 一次性吃掉 `[` 与 `[[`（剥掉全部方括号得到节路径）再按路径取字段；取组件名必须用**节路径**而非 `$Matches[0]`——后续行内 `url = "..."` 的正则会覆盖 `$Matches`。
- **钉版本不再拼 URL**：`channel-rust-stable.toml` 只描述**当前** stable 的 URL 与日期目录，拿它 + 旧版本号重建 URL 必然 404（旧代码正是如此）。现在指定 `-RustVersion X.Y.Z` 且与 stable 不同时，改为读取该版本自己的 `https://static.rust-lang.org/dist/channel-rust-X.Y.Z.toml`（每个已发布版本都有，内容不可变），其中的 URL、日期目录与 SHA-256 一次到位；文件不存在或版本号不符立即报错。
- **下载完整性校验（强制）**：channel TOML 的每个 per-target 节都带 `hash = "<sha256>"`，`Download-File` 对**缓存命中**与**每次新下载**都做 SHA-256 校验，不一致/为空即删除重试（最多 3 次）。这堵住了"上次中断留下半截文件 → 后续每次构建都复用坏包"的静默失败；xwin 资产则取其同名 `.sha256` 资产（GitHub Release 提供）校验。
- **组件名 ≠ 归档文件名**：channel 中 rustfmt / clippy 的组件名是 `rustfmt-preview` / `clippy-preview`，归档文件名却是 `rustfmt-<ver>-<target>.tar.gz` / `clippy-<ver>-<target>.tar.gz`（无 `-preview`）。现在**不再由组件名拼 URL**（URL 直接来自 channel TOML，`FileStem` 已删除），组件名只用于取 URL/哈希与匹配内层合并目录。实测内部布局：`rustfmt-preview/` 含 `bin\rustfmt.exe`、`bin\cargo-fmt.exe`，`clippy-preview/` 含 `bin\clippy-driver.exe`、`bin\cargo-clippy.exe`，`rust-docs/` 含 `share\doc\rust\html\`；三者的可执行文件都落在 `bin\`，与 `cargo.exe` 同处加入系统 PATH 的目录。
- **官方 `default` profile 一个不少**：`[profiles] default = ["rustc", "cargo", "rust-std", "rust-mingw", "rust-docs", "rustfmt-preview", "clippy-preview"]`。其中 `rust-mingw` 在 channel 里**没有** `x86_64-pc-windows-msvc` 的 per-target 节（只有 gnu/gnullvm），rustup 在 MSVC 主机上同样装不上，故本包也不包含；`rust-docs` 有该节且属默认组件，此前漏装，现已补齐（离线文档落在 `share\doc\rust\html`），构建后强制断言该目录存在。**外加 `rust-analyzer-preview`**：它不在官方 `default` profile（属 `complete`），但这是开发环境——缺了它 VS Code / Qoder 的 Rust 语言服务直接不可用、用户还得自己找匹配版本的二进制；该组件对每个受支持目标都有发布，合并后断言 `bin\rust-analyzer.exe` 存在并真实启动验证（见 §6 冒烟第 8 条）。
- **只删确定无用的 PDB**：rustc 组件带 `gcc-ld\{ld.lld,ld64.lld,wasm-ld}.pdb` 与 `bin\wasm-component-ld.pdb`，这几个 flavor 本包永远不会调用（只跑 COFF/link flavor，且没有 rustup 就无法产出 ELF/Mach-O/wasm），组装阶段删除（1.99.1 为 4 个文件、19,906,560 字节 = 18.98 MiB 未压缩）。`rustc` / `rustdoc` / `lld-link` 的 PDB 与其余官方文件**全部保留**，ICE 回溯与链接器调试不受影响。
- **LLD 必须指向 `rust-lld.exe`，不能指向 `gcc-ld\lld-link.exe`（致命，CI 实测）**：rustc 会**按链接器文件名识别 LLD**，并自动在命令行最前面加 `-flavor link`；`gcc-ld\lld-link.exe` 包装器又会追加一份自己的 `-flavor link`，于是 `rust-lld` 收到两份——第一份被通用驱动消费后，第二份连同裸词 `link` 一起被转发给已选定的 COFF 驱动，得到 `rust-lld: warning: ignoring unknown argument '-flavor'` + `error: could not open 'link': no such file or directory; did you mean '/link'`，**任何 cargo 构建都链不上**（实测 `workflow_dispatch` run `42483684688` 即因此失败）。改为 `linker` 直接指向 `rust-lld.exe`（通用驱动从 `argv[1]` 正确消费 `-flavor link`）后本地复现即消失，仅剩"本机缺 SDK 库"的预期报错。构建期冒烟、`setup.iss` 兜底 config 与 `SdkLldPath` 三处必须一致。
- **LLD 不额外下载**：rustc 组件已内置 `rust-lld` 与其 `gcc-ld` per-flavor 包装器，无需任何额外下载；同样因为上面的 `-flavor` 冲突，也不要把包装器搬到 `bin\` 或另行改名（包装器按自身文件名分派，改名会报 `lld-wrapper: executable has unexpected name`）。此前从 LLVM Release 下载并解压 `lld-link.exe` 的做法已移除。
- **"与官方安装一致"优先**：官方 rustup 在 MSVC 下**不写任何 cargo 配置**、使用系统 VS 的 `link.exe`。本包只在系统确实没有可用 MSVC 工具链时才偏离这一默认（写 LLD + 内置 SDK 的兜底配置），有 VS 的机器上与官方行为一致。不能用 `-C link-self-contained=+linker` 这类官方机制"零配置启用内置 LLD"——该选项目前仅在 `x86_64-unknown-linux-gnu` 上稳定，Windows MSVC 目标不适用（见 [rustc codegen-options](https://doc.rust-lang.org/rustc/codegen-options/index.html)）。
- 暂存目录（`build/stage/rust`）根目录即安装后的 `C:\pf\rust`。组件 tar.gz 内层多一层版本目录、再内层才是真正的组件目录，且**内层目录名并不统一**：`rustc-<ver>-<host>.tar.gz` / `cargo-...` 里是 `rustc/`、`cargo/`（等于组件名），`rust-std-<ver>-<host>.tar.gz` 里却是 **target 后缀名** `rust-std-<target>/`。按 `Join-Path <版本目录> 'rust-std'` 取会落空；一旦 fallback 成"整个版本目录"，载荷就被多套一层（std 落到 `<stage>\rust-std-<target>\lib\rustlib\<target>\lib`），而 rustc 的 sysroot 是 `bin\` 的父目录、期望 `<stage>\lib\rustlib\<target>\lib`，`cargo build` 于是报 `error[E0463]: can't find crate for 'std'`，还误导性地提示 `rustup target add …`（其实 rust-std 已合并）。因此解包后一律按"版本目录下唯一的子目录"通用取（优先匹配 `组件名` 或 `组件名-*`），合并后立即断言 `lib\rustlib\<target>\lib` 存在，把 E0463 提前成明确报错。
- 下载缓存于 `build/cache`，重复构建不重复下载；下载失败自动重试 3 次。
- **xwin 同盘约束**：xwin `splat` 用 move（rename）语义把文件从 unpack 目录移到输出目录，跨盘会以 `failed to move ... to \\?\D:\...` + `os error 17`（The system cannot move the file to a different disk drive）失败——CI 上 `--temp` 固定把 unpack 放 `%TEMP%`，与 D 盘 output 跨盘。因此 `--cache-dir` 指向 `build/cache`（与暂存树同盘），**不要**用 `--temp`；cache 命中还能复用已下载的包。旁证：`splat` 会自动串联 download+unpack，无需分步执行；`--disable-symlinks` 对 Windows 暂存树**没有**意义（`symlink()` 在 Windows 上是空操作，见下一条）。通用表述见 [lessons.md §10](lessons.md)。
- **重解析点清理（强制）**：xwin 在 Windows 上把 `symlink()` 实现为空操作（`#[cfg(windows)] fn symlink -> Ok(())`），但 `symlink_on_windows_too()` **不是**空操作——处理 SdkLibs / SdkHeaders 时它会创建 `sdk\lib\<sdkversion>` 与 `sdk\include\<sdkversion>` 两个**目录链接**，目标硬编码为 `"."`，即指向自己的**父目录**，构成环（`sdk\lib\10.0.26100.0` → `sdk\lib`）；这两个链接在 `if config.enable_symlinks` 之外，**`--disable-symlinks` 挡不住**。交给 ISCC 前必须枚举并**非递归**删除暂存树内所有重解析点（`[IO.Directory]::Delete($p, $false)`；`Remove-Item -Recurse` 会顺链接删掉父目录里的真实文件），否则 `[Files] recursesubdirs` 绕环溢出，报无行号的 `The system cannot find the path specified` + exit 2。setup.iss 只用不带版本号的 `sdk\lib\...` 路径，这些版本别名链接对本包无用，删除无副作用。通用规则与错误消息分流表见 [lessons.md §14](lessons.md)。
- **生成的 `config.toml` 引号平衡**：安装器写入的 `[target.x86_64-pc-windows-msvc]` 段含连续单引号字面量，别手数引号——在 Pascal Script 的 `[Code]` 顶层定义全局常量 `Q = ''''`（一个单引号字符）再拼接，可证明引号平衡；过程内不能写 `const` 块（否则 ISCC 报 `'BEGIN' expected`，见 [lessons.md §13](lessons.md)）。
- 组装完成有强制冒烟测试，任一失败即 throw，不产出坏包：
  1. 暂存 `rustc.exe --version` 必须与解析出的版本号逐字一致；
  2. 暂存 `cargo.exe --version` 退出码为 0；
  3. 暂存 `rust-lld.exe -flavor link --version` 退出码为 0（按 rustc 的调用方式验证通用驱动的 flavor 分派）；
  4. `rustc -vV` 必须报 `host: x86_64-pc-windows-msvc`，`rustc --print sysroot` 必须**等于暂存树根**——排除 rustc 把 sysroot 解析到机器上别的工具链；
  5. **真实 `cargo new` + `cargo build --release -v`**：用临时 `CARGO_HOME` 写指向内置 `rust-lld.exe` 与三个 SDK 库目录的 config，清空 `RUSTC` / `RUSTUP_*` 环境变量后构建一个二进制 crate，必须产出 `helloworld.exe`；
     - 冒烟 crate 的 `main.rs` 被替换为**真实调用 Win32 API** 的最小程序（`#[link(name = "iphlpapi")]` + `GetNumberOfInterfaces`）：`iphlpapi.lib` 不在 std 默认链接集里，能链上就证明 `sdk\lib\um\x86_64` 的 `-L` 路径确实生效（旧版只验"能编译"的 hello world，std 自带的默认依赖可能掩盖 UM 路径错误）；
     - `-v` 的 rustc 命令行里必须出现暂存的 `rust-lld.exe`，否则说明 cargo 没吃到兜底 config（在有 VS 的 runner 上，配置被忽略也会"构建成功"，这条断言专门堵住这种假阳性）；
     - 构建出的 exe 必须**实际运行**并以 0 退出、输出 `ifaces=<n>`。
  6. 暂存 `bin\rustfmt.exe --version` 退出码必须为 0，且 `bin\rustfmt.exe`、`bin\cargo-fmt.exe`、`bin\cargo-clippy.exe`、`bin\clippy-driver.exe` 四个文件必须存在（合并布局错误在此提前暴露）。
  7. 在冒烟 crate 上真实执行 `cargo fmt --check` 与 `cargo clippy`：前者证明 `cargo-fmt` 能经 PATH 被 cargo 解析且代码通过格式检查，后者证明 clippy 能真实 lint 该 crate。任一失败即 throw。
  8. 暂存 `bin\rust-analyzer.exe` 必须存在且能真实启动（编辑器按绝对路径调起它，退出码非 0 即 throw）。
- **本地安装闭环验证**：静默安装到**非默认目录** → 用注册表 Machine+User PATH 拼出新进程环境验证裸命令 `rustc` / `cargo` → 按本机环境核对 cargo 配置（无系统 MSVC 工具链时 `%USERPROFILE%\.cargo\config.toml` 应出现指向实际安装目录的目标段；有则不应出现本段）→ 核对 `HKCU\Environment` 的 `Path` 是否含 `%USERPROFILE%\.cargo\bin` → 静默卸载 → 确认文件、系统 PATH 条目、本安装器新增的用户 PATH 条目与 config 目标段都消失。

## 7. 已知限制

- **许可**：包内含从微软官方 CDN 提取的 CRT/SDK 文件，微软条款要求再分发对象为"已授权的 Visual Studio 使用者"，用户需自行确认。见 [rust-msvc.md §五](rust-msvc.md)。
- **PDB / 调试信息**：MSVC 目标用 **CodeView / PDB**，调试器为 VS / WinDbg / CDB（`gdb` / `lldb` 读不了 PDB，它们要 DWARF，只有 `*-windows-gnu` 目标才产出 DWARF）。官方 LLD 文档明确声明其 PDB 与 `link.exe` **同级（at parity）**，唯一缺口是已废弃的 `/DEBUG:FASTLINK`（VS 2026 起该选项已被移除）；另外 `link.exe` 在超大 PDB（单流 > ~2 GB）上会链接失败，LLD 反而更能扛。因此对**纯 Rust** 的调试体验，本包（LLD）与原生 `link.exe` 实际等同，发布构建更无影响。机器上已装 VS（C++ 工具 + Windows SDK）时，安装器会自动走官方 `link.exe` 路径、不写任何配置（见 §3），无需手工覆盖；只有在**无 VS** 的机器上才由本包提供 LLD 兜底，此时若确需 `link.exe`（如重度 C++ 互操作调试、Edit-and-Continue），再自备 VS 并设 `CARGO_TARGET_X86_64_PC_WINDOWS_MSVC_LINKER=link.exe`。
  - 提示：`cargo build` 的 debug profile 默认已带 `debug = true`（等价 `-C debuginfo=2`）；release 默认 `-C debuginfo=0`，如需发布版也能调试可显式设 `[profile.release] debug = true`。
- **含 C 依赖的 crate / `.rc` 资源**：安装时勾选可选任务即可装好 VS Build Tools（含 `cl.exe` 与 `rc.exe`），之后 `rusqlite`(`bundled`)、`zstd-sys`、`openssl-sys` 以及 Tauri 这类在 `build.rs` 里嵌 `.rc` 的项目都能直接构建；未勾选或安装失败时，本包不含 C/C++ 编译器，需自行准备（`cc` crate 在 MSVC 目标下优先找 `cl.exe`）。
- **兜底 cargo 配置为当前用户级**（仅在没有系统 MSVC 工具链的机器上出现）：`config.toml` 写在执行安装的用户的 `%USERPROFILE%` 下；同一机器的**其他用户**没有该段配置，其 `cargo build` 需自行补 `linker` / `rustflags`（机器级方案未落地）。用户 PATH 条目（`%USERPROFILE%\.cargo\bin`）同样只作用于执行安装的用户。
- **提权到其他管理员账户时 HKCU 会写错人**：安装器需要管理员权限，若用户通过 UAC"输入另一位管理员账户"提权，则 `%USERPROFILE%` 与 `HKCU\Environment` 都属于那位管理员，真正的日常用户既不会得到 `.cargo\bin` 用户 PATH，也得不到兜底 `config.toml`（系统 PATH 与文件本身不受影响）。要修复得在 Inno 中枚举登录会话并写入原用户 hive，目前未实现。
- **与官方 rustup 共存时的可见性**：用户级 PATH 在有效 PATH 中排在系统 PATH 之前，若机器上已装 rustup，`%USERPROFILE%\.cargo\bin\rustc.exe` 垫片会先命中，本包的 `C:\pf\rust\bin` 被遮蔽（`rustc -vV` 显示 rustup 选中的工具链）。这是 rustup 的既有设计，本包不改写 rustup 的 `settings.toml`；判断当前生效的是哪一个用 `where rustc` / `rustc --print sysroot`。
