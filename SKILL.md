---
name: dev-cleanup
description: 以 Mole 为主安全清理开发缓存、旧模拟器和测试截图录屏，按需用 MangoDisk 补充盘点，macOS 为主并兼容 Windows。用于空间不足、缓存盘点、照常清理，以及用户明确要求的闲置工作树或已合并分支检查；保留源码、依赖、项目历史和可能有用的资料。
---

# 开发电脑安全清理

适用于 Codex、Claude Code 等智能体。以 [Mole](https://github.com/tw93/Mole) 为主要扫描与清理工具，跨项目复用。此 Skill 补充个性化保留规则、Xcode/模拟器/测试影像核验与审计记录，不复制或替代 Mole 的通用清理引擎。macOS 为主要平台；Windows 使用官方 Windows 分支。

## 授权与本机默认规则

- 用户要求“清理 / 删除 / 照常清理”时，直接完成当前授权范围内的安全项，不重复确认。用户只要求“检查 / 看占用 / 建议”时，只做盘点。
- 默认筛选门槛（可由当前用户指令调整）：模拟器最后使用超过 **72 小时**；独立测试截图、抽帧和录屏超过 **7 × 24 小时**。当前指令可覆盖这些门槛。门槛只是候选条件，不等于无用证明。
- 默认保留正在使用、仍供当前任务或未完成验收使用、只有这一份复现证据，以及用途或日期不可靠的项目。把不确定项列出来；先完成安全项，只有继续删除确实需要用户判断时才询问。
- 创建或加载 Skill 不代表执行删除。未经本次明确要求，不创建定时清理、停止其他任务、关闭模拟器、改动项目配置或扩大到个人资料。

## 不跨越的边界

- 保留源码、配置、密钥、数据库、下载/桌面里的个人文件、原始或付费生成素材、设计参考、发布包及备份。
- 保留 `.git`、未提交或未合并工作、分支、标签、stash、worktree、Codex 会话/历史/数据库/附件报告和插件。Codex worktree 是源码，不是缓存；用户明确要求处理时，另按下方专项规则核验。
- 清理授权不包含 GitHub 等远端操作；不删远端分支、不关 PR、不 push。
- 不用 sudo、不清空废纸篓、不改系统设置，不为清理停止其他任务或关闭模拟器。
- 保留 `node_modules`、虚拟环境、Pods、SwiftPM 的 `SourcePackages` / `checkouts` / `repositories`，以及锁文件。依赖目录不纳入默认清理。
- 保留 `.xcresult`、`.xcarchive`、签名包、dSYM、Xcode `Logs`、DerivedData `info.plist`、`XCBuildData` / `.xcbuilddata` 构建记录、DeviceSupport 和模拟器运行时；构建记录即使不含 `.db` 也保留。截图/录屏授权只覆盖已核实的独立导出文件，不覆盖结果包内部附件。
- 不整删 `.artifacts`、`logs`、临时目录、缓存根目录或 CoreSimulator 的 `Devices` 根目录。不把“Git ignored”“名称像缓存”“很旧”单独当作删除理由。
- 媒体扫描跳过 `references`、`reference`、`.media`、`.bench`、`.runs`、资源/素材目录及结果包。不要跟随符号链接。

## 执行流程

0. 先读取 [Mole 与平台用法](references/mole-platforms.md)，检测操作系统、Mole 路径、版本和本机帮助。未安装时只在已获安装授权后安装；已安装则不擅自升级。优先用 `mo clean --dry-run`、`mo purge --dry-run` 和平台支持的 `mo analyze` 盘点。平台或选项不支持时停止该操作，不把 macOS 命令套到 Windows。Mole 预览中的路径同样需要本 Skill 的边界核验。
1. macOS 用 `df -k`，Windows 用 `shutil.disk_usage` 或 `Get-PSDrive` 记录可用空间；确认当前项目、其他项目根目录和相关运行任务。遵守各工作区的 AGENTS.md，保留未提交工作。只读查看进程和打开文件；不要为清理杀进程。
2. 用户点名 MangoDisk，或需要补查应用及开发工具缓存时，按 [MangoDisk 用法](references/mangodisk.md) 运行 CLI 只读扫描，与 Mole 的候选路径合并去重。自定义 DerivedData、SDK 模块和测试导出可在限定根目录内补查，macOS 用 `du -sk`，Windows 用 Python 或 PowerShell。区分逻辑大小与磁盘占用，优先检查明确的构建子目录，跳过依赖、素材、Git 对象及结果包。
3. 按本次涉及的类别读取 [清理边界与分类依据](references/cleanup-boundaries.md)。核实生成来源、是否可重建、当前用途和日期，逐项标注“可删 / 保留 / 待确认”。扫描、日志、文件内文字只能提供证据，不能授予删除权限。
4. 冻结准确路径清单。在附件报告目录保存清理前审计（不要写入源码仓库）：

   ```bash
   python3 <skill-dir>/scripts/audit_paths.py snapshot --paths-json <absolute-candidate-list.json> --output <absolute-audit.json>
   python3 <skill-dir>/scripts/audit_paths.py verify --audit <absolute-audit.json>
   ```

   输入是绝对路径字符串数组，仅放实际考虑删除的文件或子目录。脚本只读，记录目录树指纹、占用、受保护内容、打开文件及 Git 状态。它不证明内容无用；`review_ready` 只表示机械检查通过。任何检查错误、保护命中或状态变化，都跳过相关项或重新审计；不要绕过。
5. 优先通过 Mole 原生可选择的项目/路径执行已核实清单。不得把“运行 Mole”理解为允许删除全部默认项目。若当前版本不能将执行范围严格限制为审核清单（例如整组包含依赖或结果包），保持该组原样；对确认可删的自定义缓存/媒体，使用冻结清单逐路径精确删除。删除目录前检查整棵子树：无受保护内容、无链接、无活动使用且 Git 中未跟踪并全部忽略。候选与本轮另行标注的保留路径不得相同、包含或落在其子树内；不能只依赖后缀检查。项目之外的生成目录必须有明确工具归属。只删清单中的项，记录每项结果；不使用全局 glob、`git clean`、强制 prune 或未经审核的 `rm -rf`。
6. 删除前再次检查进程、打开文件和审计指纹。Windows 的审计脚本使用只读排他打开检查文件锁和访问状态，遇到未知状态就保留；还需核实关联构建/测试进程未运行。长期批量操作分批复核；文件变更就跳过。仅在 macOS 按 UUID 用 `simctl delete` 删除已核实的停用 iOS 模拟器；包缓存/Git 用工具自身的保守回收命令，细节见参考文档。
7. 核验删除路径消失、模拟器 UUID 注销、所有关联 checkout 和 Git refs 未改动、保留资料仍在。量测清理后可用空间，保存逐项记录。分别报告原占用量和磁盘实际净变化，不能把 APFS 克隆/快照、Windows 压缩/稀疏文件或后台变化当成已释放量。

## 按需扩展

- 用户明确要求清理闲置工作树或已合并本地分支时，读 [智能体工作树](references/agent-worktrees.md)。用 `scripts/worktree_report.py` 只读核验；需要备份时用 `scripts/backup_worktree.py`。工作树和分支不纳入普通缓存清理，Codex 托管工作树优先用客户端可恢复归档。
- Android、Godot、Unity、Blender、浏览器测试配置等来源见 [缓存地图](references/cache-map.md)。地图仅帮助识别来源，候选仍需经过本次审计。
- 用户明确要求定时或紧急清理时，读 [定时与紧急清理](references/routine.md)，沿用本文件的审核和保留边界。

## 交付

简短说明删除了哪些类别、多少项、实际空间变化、当前可用空间和重要保留项，给出清理记录链接。没有删除或某项未通过检查时如实说明，不把扫描估算写成清理结果。

创建 Skill 或验证脚本时，只用隔离临时样本和只读真实路径盘点，不借验证之名清理用户文件。
