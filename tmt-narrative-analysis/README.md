# tmt-narrative-analysis

TMT Breakout 风格的日度与定期市场叙事分析。

分类：市场与宏观。当前版本以 [skill.json](skill.json) 为准；更新记录见 [CHANGELOG.md](CHANGELOG.md)。

## 什么时候用

TMT Breakout 风格的日度与定期市场叙事分析。本技能的具体执行步骤在 [SKILL.md](SKILL.md)，介绍文档不重复整套提示词。

## 需要提供什么

交易日期或复盘周期、当天主线、价格反应、多空论据与催化剂；可附原文或已有简报。

## 会得到什么

主叙事、盘面是否同意、一阶到三阶传导、具名多空与站边、仓位与定价、证伪条件，以及带日期的催化剂。

## 使用示例

- “使用 tmt-narrative-analysis：按 TMT Breakout 风格写今天的收盘叙事，先给 so what，再站边。”
- “使用 tmt-narrative-analysis：把这条网安新闻拆成一阶、二阶、证伪条件和我们的位置。”

## 边界与相邻技能

署名 TMT Breakout；价格另行复核。渠道调研、传闻和未独立核实的数字必须标注。不把未核实的重磅消息写进主线。市场日报和账户复盘仍走各自技能。

## 环境与依赖

- Agent 可用的网页/资料读取能力；使用最新信息时需联网核验

同仓库依赖：无强制的同仓库技能依赖；文中其他技能名是可选协作入口。

## 安装和复用

在仓库根目录运行 `python3 scripts/install.py tmt-narrative-analysis` 预览，再加 `--apply` 安装。已有同名目录时先比较；确认替换可加 `--replace`，安装器会备份。依赖技能会一并解析。共用目录默认使用链接；`--target` 指向 Agent 工作区时默认使用部署副本，更新后用同一命令同步。

手动安装时复制整个 `tmt-narrative-analysis/` 文件夹，保留 `references/`、`scripts/` 等实际存在的资源；跨机器使用时重新配置本地工具。安装只是让 Agent 找到说明，不会自动运行联网分析、读取账户或发送消息。

## 文件说明

- `CHANGELOG.md`
- `ORIGIN.md`
- `SKILL.md`
- `skill.json`

## 来源和维护

详见 [ORIGIN.md](ORIGIN.md)。更新时修改本技能，递增 `skill.json` 的版本，补充变更记录，再运行仓库校验；不要在不同 Agent 工作区各维护一个副本。
