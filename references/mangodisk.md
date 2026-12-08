# MangoDisk

MangoDisk CLI 可补查应用、开发工具和包管理器的缓存。Mole 继续负责通用清理预览和 macOS 指定目录的占用分析。想自己浏览大文件或重复文件时，可用 MangoDisk 桌面端的磁盘分析、大文件查找或重复文件查找。

## 安装和版本

按当前安装授权选择官方发行包。macOS 有通用 DMG 和独立 CLI 压缩包，校验发布页对应的 SHA-256 后安装。GUI 安装到应用程序目录，CLI 放入已有的用户 PATH 目录。已装 Homebrew 时可分别用 `brew install --cask harry0703/tap/mangodisk` 和 `brew install harry0703/tap/mangodisk-cli`。Windows 可从官方发行页安装桌面端，CLI 可用 `winget install --id MangoDisk.CLI --exact --source winget`。[官方发行页](https://github.com/harry0703/MangoDisk/releases) · [上游安装说明](https://github.com/harry0703/MangoDisk#command-line-cli)

本 Skill 在 macOS 实测 MangoDisk `2.0.0`。Windows 的安装方式来自上游文档。每次调用前检查本机版本及子命令帮助，CLI 缺失时继续走 Mole 和限定目录的只读盘点。

## 与 Mole 一起盘点

```text
mangodisk --version
mangodisk clean --help
mangodisk clean --format json --no-progress --include-full-paths
```

- 按需把 JSON 写入私人审计目录。2.0.0 的 `data.rules[].sources[].path` 提供候选路径。记录 `accessLimited`、`readFailureCount`、`sourcesTruncated` 和各来源的 `blockReason`。路径缺失或受限时，用限定目录盘点核实。完整路径只在本机审计使用。
- 把 MangoDisk 的来源路径与 Mole 的预览按路径去重。父子路径会重叠，合计时按实际范围计一次。对每个候选继续核对来源、可重建性、Git 和使用状态，并以清理前后的磁盘读数报告净释放。
- 2.0.0 的 CLI 只提供 `clean`，执行选择粒度是 `recommended` 或 `all`。本流程用上面的只读调用发现候选，删除仍以 Skill 审核过的准确路径为准。GUI 的大文件和重复文件功能可直接永久删除，用户自行操作时先核实选中的路径。[MangoDisk 桌面使用说明](https://mangodisk.app/docs/getting-started)
