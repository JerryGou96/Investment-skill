# catalyst-calendar

为观点库做前瞻催化剂日历，覆盖宏观、流动性、AI 产业链与解禁，并生成每期重点关注图。

分类：市场与宏观。当前版本以 [skill.json](skill.json) 为准；更新记录见 [CHANGELOG.md](CHANGELOG.md)。

## 什么时候用

为观点库做前瞻催化剂日历，覆盖宏观、流动性、AI 产业链与解禁，并生成每期重点关注图。本技能的具体执行步骤在 [SKILL.md](SKILL.md)，介绍文档不重复整套提示词。

## 需要提供什么

观点库或关注清单里的标的和主题；没给就从研究库读。时间窗默认三层：本周逐日、未来 2–4 周、4–8 周只列硬日期。时区默认太平洋时间，中国事件同时注北京时间。

## 会得到什么

按 `**` / `*` 标记重要性的事件清单。每条一行写「看什么」，并挂到观点库编号；另有解禁一览、潜在变盘点、与外部清单的交叉核对、事后复盘钩子，以及每期一张重点关注图 PNG。AI 产业链节点见 [references/ai-supply-chain-nodes.md](references/ai-supply-chain-nodes.md)。

## 使用示例

- “使用 catalyst-calendar：按观点库做下周催化剂日历。”
- “使用 catalyst-calendar：把中国宏观、流动性截止日、解禁和 AI 产业链节点放进未来 2–4 周。”

## 边界与相邻技能

事件存在不等于买卖信号。未核实的日期写未确认。宣布、预期窗口、实际披露和生效执行分开写。解禁上限不等于实际卖出量。商品、能源和医药只在持仓或观点涉及时纳入。

## 环境与依赖

- Agent 可用的网页/资料读取能力；使用最新信息时需联网核验
- 无头浏览器（Playwright 或 Chromium）以及可显示中文的字体，用于把重点关注图截成 PNG

同仓库依赖：无强制的同仓库技能依赖；文中其他技能名是可选协作入口。

## 安装和复用

在仓库根目录运行 `python3 scripts/install.py catalyst-calendar` 预览，再加 `--apply` 安装。已有同名目录时先比较；确认替换可加 `--replace`，安装器会备份。依赖技能会一并解析。共用目录默认使用链接；`--target` 指向 Agent 工作区时默认使用部署副本，更新后用同一命令同步。

手动安装时复制整个 `catalyst-calendar/` 文件夹，保留 `references/`、`scripts/` 等实际存在的资源；跨机器使用时重新配置本地工具。安装只是让 Agent 找到说明，不会自动运行联网分析、读取账户或发送消息。

## 文件说明

- `CHANGELOG.md`
- `ORIGIN.md`
- `SKILL.md`
- `references/ai-supply-chain-nodes.md`
- `skill.json`

## 来源和维护

详见 [ORIGIN.md](ORIGIN.md)。更新时修改本技能，递增 `skill.json` 的版本，补充变更记录，再运行仓库校验；不要在不同 Agent 工作区各维护一个副本。
