# 自动打包周期 · 定时构建排期

本文档是各环境**定时构建排期**的唯一权威来源：README 的「自动打包周期」、[AGENTS.md](../AGENTS.md) §3.1 与 §二 的仓库结构表都只引用这里，不重复维护 cron。

## 1. 排期表

每个环境每周自动打包一次，时间统一错开（同一时刻只跑一个环境）。cron 一律以 **UTC** 表达，同时给出对应的**北京时间**（UTC+8）；表按**北京时间**的周次排序。

| 环境 | 工作流 | 执行时间（北京时间） | cron（UTC） | 打包文档 |
| --- | --- | --- | --- | --- |
| PHP | `build-php.yml` | 周一 02:00 | `0 18 * * 0` | [php-8.5.md](php-8.5.md) |
| LLVM | `build-llvm.yml` | 周一 04:00 | `0 20 * * 0` | 未编写（见 §5） |
| pnpm | `build-pnpm.yml` | 周一 14:00 | `0 6 * * 1` | [pnpm.md](pnpm.md) |
| Git | `build-git.yml` | 周二 02:00 | `0 18 * * 1` | [git.md](git.md) |
| GitHub CLI | `build-gh.yml` | 周二 14:00 | `0 6 * * 2` | 未编写（见 §5） |
| PowerShell 7 | `build-pwsh.yml` | 周三 02:00 | `0 18 * * 2` | [pwsh.md](pwsh.md) |
| Node.js | `build-node.yml` | 周四 02:00 | `0 18 * * 3` | [node.md](node.md) |
| Rust | `build-rust.yml` | 周五 02:00 | `0 18 * * 4` | [rust.md](rust.md) |
| PostgreSQL | `build-postgres.yml` | 周六 02:00 | `0 18 * * 5` | [postgres.md](postgres.md) |
| Chromium | `build-chromium.yml` | 周六 14:00 | `0 6 * * 6` | [chromium.md](chromium.md) |
| Python | `build-python.yml` | 周日 02:00 | `0 18 * * 6` | [python.md](python.md) |
| Notepad3 | `build-notepad3.yml` | 周日 14:00 | `0 6 * * 0` | [notepad3.md](notepad3.md) |

> 北京时间 = UTC+8，所以 UTC 的周日 `18:00` 在本地是周一 02:00、UTC 的周日 `20:00` 是周一 04:00——按表里的北京时间读，不要照 cron 的星期几自己推。

`build-opencv-shim.yml` **不在本表**：它产出裸 `opencv_shim.dll` artifact、不发 Release，也没有 `schedule`，只能手动触发（见 [opencv-msvc.md](opencv-msvc.md)）。

## 2. 触发方式与并发

- **两种触发**：`workflow_dispatch` 手动（可指定版本、可发草稿）与 `schedule` 每周定时；两者产物路径相同，都走"带版本号 Release + 常青别名"的双通道（见 [AGENTS.md](../AGENTS.md) §3.1）。
- **同环境串行**：`concurrency: group: build-<env>` + `cancel-in-progress: false`。定时与手动构建若撞车会排队而不是并行，避免互相覆盖 `build/stage/<env>` 与常青别名资产。
- **定时不带 inputs**：`schedule` 触发时 `inputs.*` 为空（不是 input 的 `default`）。因此所有输入必须 `required: false`，且空值要落到"自动发现官方最新版本"的路径；任何会锁死旧版本的默认值都算缺陷（如 PHP 的 `nilpack_version` 空值回落 `0.2`）。
- **上游跟进**：环境自动发现上游最新版本，上游发版后在下一次周期内自然跟进，无需人工介入；想立刻拿到就用 `workflow_dispatch` 手动触发。

## 3. 运维事实（解读"为什么这周没跑"时先看这几条）

- **定时只在默认分支生效**：GitHub 的 `schedule` 只读默认分支上的 workflow 文件，改在特性分支上的 cron 不会生效。
- **60 天静默会被自动停用**：仓库连续 60 天无提交活动后，GitHub 会自动停用 `schedule`；重新有提交或手动触发后才恢复。

## 4. 维护规则

- **改 cron = 改两处**：workflow 里的 `on.schedule.cron` 与本文档 §1 的表必须同时改，否则表立刻失真。改完顺手核对 YAML 注释里的北京时间。
- **新增环境**：在 §1 表里登记一行，并挑一个尚未被占用的时间点（避免与既有环境撞车），同时在 README 打包清单登记该环境。
- 各环境**手动触发的输入参数、可指定的版本写法**属于该环境自己的细节，写在对应 `doc/<name>.md` 的「触发构建」一节，本文档不重复。

## 5. 已知缺口

- **`gh`（GitHub CLI）与 `llvm`（LLVM + Clang）两个环境已在实际打包并发布**（各有 workflow、`builders/<name>/` 与 `-latest` 别名），但既没有 `doc/<name>.md`，也没有登记进 README 打包清单——先把排期登记在这里保证本表与实际 workflow 一致，文档与清单待补。
