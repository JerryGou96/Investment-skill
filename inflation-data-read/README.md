# inflation-data-read

美国通胀数据解读（CPI、PPI、PCE）。

分类：市场与宏观。当前版本以 [skill.json](skill.json) 为准；更新记录见 [CHANGELOG.md](CHANGELOG.md)。

## 什么时候用

美国通胀数据解读（CPI、PPI、PCE）。本技能的具体执行步骤在 [SKILL.md](SKILL.md)，介绍文档不重复整套提示词。

## 需要提供什么

刚公布或指定日期的 CPI、PPI 或 PCE。当天没有发布时，说明后改用最近一期。

## 会得到什么

简体中文、结论先行的解读：整体与核心对比、突出细项、市场与 X 上的解读，以及 FedWatch 和 Polymarket 的利率定价变化。

## 使用示例

- “使用 inflation-data-read：解读今天公布的美国 CPI。”
- “使用 inflation-data-read：拆开这次 PCE，看 FedWatch 和 Polymarket 怎么定价。”

## 边界与相邻技能

只覆盖美国 CPI、PPI、PCE。没拿到的数据写「未获取」，不编造。非农、盘后日报和账户复盘仍走各自技能。

## 环境与依赖

- Agent 可用的网页/资料读取能力；使用最新信息时需联网核验

同仓库依赖：无强制的同仓库技能依赖；文中其他技能名是可选协作入口。

## 安装和复用

在仓库根目录运行 `python3 scripts/install.py inflation-data-read` 预览，再加 `--apply` 安装。已有同名目录时先比较；确认替换可加 `--replace`，安装器会备份。依赖技能会一并解析。共用目录默认使用链接；`--target` 指向 Agent 工作区时默认使用部署副本，更新后用同一命令同步。

手动安装时复制整个 `inflation-data-read/` 文件夹，保留 `references/`、`scripts/` 等实际存在的资源；跨机器使用时重新配置本地工具。安装只是让 Agent 找到说明，不会自动运行联网分析、读取账户或发送消息。

## 文件说明

- `CHANGELOG.md`
- `ORIGIN.md`
- `SKILL.md`
- `skill.json`

## 来源和维护

详见 [ORIGIN.md](ORIGIN.md)。更新时修改本技能，递增 `skill.json` 的版本，补充变更记录，再运行仓库校验；不要在不同 Agent 工作区各维护一个副本。
