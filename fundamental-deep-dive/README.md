# fundamental-deep-dive

按李录 Timberland 八步法做个股基本面分析。

分类：公司研究。当前版本以 [skill.json](skill.json) 为准；更新记录见 [CHANGELOG.md](CHANGELOG.md)。

## 什么时候用

按李录 Timberland 八步法做个股基本面分析。本技能的具体执行步骤在 [SKILL.md](SKILL.md)，介绍文档不重复整套提示词。

## 需要提供什么

公司或 ticker、研究时点；可附公开财报、卖方材料或已有研究笔记。

## 会得到什么

错杀、合理定价或正在衰退的一句话结论，八步证据表，担忧量化表，悲观、基准与乐观估值区间，站边、信心、认错条件，以及未获取数据清单。

## 使用示例

- “使用 fundamental-deep-dive：判断这只股票是被错杀还是正在衰退，并写出认错条件。”
- “使用 fundamental-deep-dive：按八步法写个股研究底稿，把市场担忧量化到收入和利润占比。”

## 边界与相邻技能

估值低只进入研究名单。成长股、科技股和 AI 基础设施不照搬案例里的低 PE 与 PB 阈值。文中点名的 analyzing-earnings-quality、analyzing-industry-supply-chains、analyzing-competitive-dynamics、reflexivity-analysis 不在本仓库，只作可选协作入口。拿不到的数字写「未获取」。

## 环境与依赖

- Agent 可用的网页/资料读取能力；使用最新信息时需联网核验

同仓库依赖：无强制的同仓库技能依赖；文中其他技能名是可选协作入口。

## 安装和复用

在仓库根目录运行 `python3 scripts/install.py fundamental-deep-dive` 预览，再加 `--apply` 安装。已有同名目录时先比较；确认替换可加 `--replace`，安装器会备份。依赖技能会一并解析。共用目录默认使用链接；`--target` 指向 Agent 工作区时默认使用部署副本，更新后用同一命令同步。

手动安装时复制整个 `fundamental-deep-dive/` 文件夹，保留 `references/`、`scripts/` 等实际存在的资源；跨机器使用时重新配置本地工具。安装只是让 Agent 找到说明，不会自动运行联网分析、读取账户或发送消息。

## 文件说明

- `CHANGELOG.md`
- `ORIGIN.md`
- `SKILL.md`
- `skill.json`

## 来源和维护

详见 [ORIGIN.md](ORIGIN.md)。更新时修改本技能，递增 `skill.json` 的版本，补充变更记录，再运行仓库校验；不要在不同 Agent 工作区各维护一个副本。
