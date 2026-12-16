# Investment-skill

Jerry 的投资研究与交易框架技能库。每个技能独立一个文件夹，包含人可读的用途说明、Agent 执行规则、版本记录及来源说明。

`Finance-Skill` 的技能已直接整合到本仓库根目录，与其他技能使用相同结构。每个技能只保留一个维护目录；来源说明和原始许可放在对应技能文件夹内。

本仓库提供 24 个投资相关技能目录，覆盖公司研究、财报研究、市场宏观、组合复盘、交易框架及数据分析。包括个人框架、定制流程和注明来源的第三方改编；详细来源见各目录的 `ORIGIN.md`。

## 从哪里开始

- [完整技能目录](CATALOG.md)：按用途、分类和版本选择技能。
- [版本与维护约定](docs/MAINTENANCE.md)：如何修改、验证和复用。
- [本次迁移说明](docs/MIGRATION.md)：技能合并、改名及兼容路径。
- [Finance 合并说明](docs/FINANCE-MERGE.md)：4 个技能的对应目录、同名内容取舍与来源记录。

## 从 Finance 整合的技能

| 技能 | 位置与处理方式 |
|---|---|
| COMEX 交割分析 | [comex-delivery-analysis](comex-delivery-analysis/README.md)，新增独立技能包 |
| 每日账户复盘 | [daily-portfolio-review](daily-portfolio-review/README.md)，保留已整理维护版及完整资源 |
| 非农分析 | [nfp-labor-market-analysis](nfp-labor-market-analysis/README.md)，原内容一致，统一维护 |
| 跨资产周报 | [us-weekly-cross-asset-recap](us-weekly-cross-asset-recap/README.md)，保留已修正触发范围与关联引用 |

这些技能均可通过同一套安装器选择安装。完整 Finance 仓库目录已从当前文件树移除；原文件仍可通过 Git 历史追溯。

## 常用入口

| 要做什么 | 技能 |
|---|---|
| AI 基建公司研究 | [ai-infra-five-factor-investing](ai-infra-five-factor-investing/README.md) |
| 行业与 AI 产业链轮动 | [analyze-equity-rotation](analyze-equity-rotation/README.md) |
| 把新闻转成研究假设 | [serenity-alpha](serenity-alpha/README.md) |
| 财报事实速览 | [earnings-recap](earnings-recap/README.md) |
| 财报后的投资判断 | [post-earnings-investment-review](post-earnings-investment-review/README.md) |
| 电话会与问答摘要 | [summarizing-earnings-calls](summarizing-earnings-calls/README.md) |
| 账户完整复盘 / Tiger 简报 | [daily-portfolio-review](daily-portfolio-review/README.md) / [trading-review](trading-review/README.md) |
| 箱体突破或缺口回踩 | [frank-trading-setups](frank-trading-setups/README.md) |
| 短线抄底、反弹或突破回测 | [short-signal-backtest](short-signal-backtest/README.md) |
| 美股日报 / 跨资产周报 | [us-market-close-recap](us-market-close-recap/README.md) / [us-weekly-cross-asset-recap](us-weekly-cross-asset-recap/README.md) |
| 美国通胀数据解读 | [inflation-data-read](inflation-data-read/README.md) |
| TMT 风格日度叙事 | [tmt-narrative-analysis](tmt-narrative-analysis/README.md) |

## 一个技能的结构

```text
skill-name/
├── README.md       用途、输入输出、示例、依赖和复用方式
├── SKILL.md        Agent 执行规则
├── skill.json      独立版本、分类、依赖和来源记录
├── CHANGELOG.md    本技能变更历史
├── ORIGIN.md       原始来源及本地改动
├── references/     按需存在的详细框架
└── scripts/        按需存在的辅助脚本
```

## 本地安装

在仓库根目录运行：

```bash
python3 scripts/validate.py --check-lock
python3 scripts/install.py frank-trading-setups
python3 scripts/install.py frank-trading-setups --apply
```

默认先预览；`--apply` 在共用目录 `~/.openclaw/skills` 创建源码链接。已有同名目录时先比较，再使用 `--replace`，安装器会备份旧目录。可以用 `--target` 指定 Agent 工作区；`auto` 模式会使用受管理的文件副本，因为当前 OpenClaw 工作区默认不加载跨目录符号链接。依赖按需安装，例如 trading-review 会包含 daily-portfolio-review。

本仓库是唯一维护源；共用目录使用链接，不要随意移动 checkout。工作区安装副本只用于部署，更新仓库后再次运行安装命令同步，不独立编辑。跨机器复用可复制完整技能文件夹，但本地账户配置和运行依赖需重新配置。

## 当前验证范围

结构、内容哈希、依赖和本地链接校验用于防止整理漂移，不代表所有技能已经完成联网或金融数据端到端验证。SaaS 旧解析原型和第三方科技深研脚本的限制在各自 README 中说明。

所有技能保留详细介绍、原作者与参考来源，并区分本地定制和第三方改编。来源说明不等于统一的许可证授权；各技能的来源与许可记录见 `ORIGIN.md` 和 `skill.json`。
