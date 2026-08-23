# Data Analyst Vault · 数据分析师知识库模板（Claude Code）

> 一个可复用的「数据分析师 + Claude Code」知识库模板：**数据字典（模板 + 示例）+ SQL 生成 skill + 索引自动更新**。
> 克隆后把示例表换成你的真实表即可开用。如需执行sql，需再补充一个sql mcp工具。
> 本仓库**不含任何真实业务数据**，表名 / 字段 / 索引均为脱敏示例，可放心公开与二次开发。

# 项目适用范围
本项目核心在解决日常80%的sql生成与查询，而非100%，不适用大型项目，比如几千张表。

sql生成准确性取决于如下几点要素：
1. 提示词准确性及AI可读性
2. 逻辑复杂性，这个通常可以通过提示词工程规避
3. 数据治理：完善的数据字典信息（很重要），构建数据宽表，如将维度冗余到事实表里


## 这个模板解决什么

1. **数据结构化管理**：表元数据模板 + 全局索引 + 分层检索规则，新表照模板建、索引一键刷。
2. **AI 协作取数**：告诉 AI「查 XX 表上周数据」→ 它先读全局索引定位表、再读表字段、按硬规则写 SQL

## 上手（2 分钟）

1. `git clone` 本仓库，用 Claude Code 打开根目录。
2. 配置数据源 SQL MCP：复制 `.mcp.json.example` 为 `.mcp.json`，填入你自己的数据库凭据。可以使用ai基于自己数据库编写一个mcp数据查询工具。
3. 问 AI：「查一下订单表上周的数据」即可。核心规则在 [CLAUDE.md](CLAUDE.md)。

## 目录结构

```
DataAnalyst-Vault/
├── CLAUDE.md                 # AI 使用规则（检索铁律 / SQL 硬规则 / 禁止事项）
├── .mcp.json.example         # MCP 配置示例（复制为 .mcp.json 后填你的凭据）
├── .claude/skills/
│   ├── sql-generation/       # SQL 生成与执行
│   └── index-generator/      # 数据字典全局索引生成/更新
├── 10_Knowledge_Base/
│   ├── 01_Data_Dictionary/   # 数据字典：Data_Dictionary_Index 全局索引 + 主题域表元数据
│   ├── 02_Business_Rules/    # 业务规则（公司背景 / 指标口径，放你自己的）
│   └── 03_References/        # 参考资料导航
├── 20_Templates/             # 表元数据模板
├── 00_Inbox/                 # 收集箱（待整理内容）
├── 30_Reports/               # 周报月报产出（本地归档，不入库）
├── 40_Projects/              # 项目文档
└── 50_Temporary/             # 临时需求归档（本地归档，不入库）
```

## 数据字典怎么用（核心链路）

1. AI **先读** `10_Knowledge_Base/01_Data_Dictionary/Data_Dictionary_Index.md` 全局索引定位表。
2. **再读**对应 `Domain_XX/表名.md` 获取字段、枚举、关联关系。数据字典按主题/表罗列
3. **新增表**：复制 `20_Templates/table_metadata_template.md` 建 `表名.md`，再让 AI 跑 `index-generator` 更新索引。

> 本示例内置 2 张脱敏表：`Domain_Order/dwd_order_info_di.md`（订单事实表）、`DIM/dim_product_category_df.md`（商品分类维表），配合索引演示完整链路。

## 如何改成你自己的

| 要做的事 | 怎么做 |
|---|---|
| 换成本项目的表 | 把 `01_Data_Dictionary/` 下的示例表元数据替换成你的真实表；索引让 AI 用 `index-generator` 重建 |
| 加主题域 | 在 `01_Data_Dictionary/` 下建 `Domain_XX/`（技能会自动扫描目录，无需改代码） |
| 业务背景 / 指标口径 | 放进 `03_Business_Rules/`（口径单一来源，取数以它为准） |
| 用其他数据源 | 改 `.mcp.json`（MySQL / PostgreSQL / 其他 MCP 服务器均可） |
| 扩展能力 | 在 `.claude/skills/` 下加你自己的 skill（SKILL.md 通用格式） |

## 可移植到其他 agent

CLAUDE.md 的规则与 SKILL.md 技能是通用格式，可搬到 Cursor / WorkBuddy / 其他 Claude 客户端，改法见 [_For_Other_Agents.md](_For_Other_Agents.md)。



---

> 本仓库用于演示与参考；如发布到公网，请把示例内容替换为适合你团队的分发形式（例如脱敏后的模板 + 自解释文档）。