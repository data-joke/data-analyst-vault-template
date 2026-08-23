# DataAnalyst-Vault - AI 助手指令

## 项目概述

数据分析师知识库模板，用于管理数据字典、SQL 标准、业务规则、项目文档。AI 支持以下核心功能：
- **内容检索**：根据需求检索返回相关内容
- **SQL 生成**：根据自然语言需求生成标准 SQL 查询
- **SQL 执行与下载**：通过 MCP 工具执行 SQL 并导出数据
- **数据字典索引更新**：新增/修改表元数据后，重建全局表索引

## 知识库结构

```
DataAnalyst-Vault/
├── 10_Knowledge_Base/       # 核心知识库
│   ├── 01_Data_Dictionary/  # 数据字典（全局索引 + 主题域 + DIM/TAG）
│   ├── 02_Business_Rules/   # 业务规则（公司背景、指标口径；按需自建）
│   └── 03_References/       # 参考资料（导航文件；按需自建）
├── 20_Templates/            # 文档模板
├── 30_Reports/              # 工作总结报告（本地归档）
├── 40_Projects/             # 项目文档
└── 50_Temporary/            # 临时需求归档（本地归档）
```

## 核心功能流程

### 1. SQL 生成

**触发场景**：用户提出 **SQL 生成** 或 **查询数据** 需求。

**执行方式**：调用 `sql-generation` skill 执行任务。


### 2. 数据字典索引更新

**触发场景**：新增了表元数据文件，或需要重建全局索引。

**执行方式**：调用 `index-generator` skill，扫描 `01_Data_Dictionary/` 下的主题域目录并重写 `Data_Dictionary_Index.md`。


### 业务规则遵循

- 指标口径以 `03_Business_Rules/` 为准（若存在）
- 遇到歧义时主动询问确认，不自创口径
- 复杂指标需说明计算逻辑

### 文档命名规范

| 文档类型 | 存放位置 | 命名规范 |
|---------|----------|----------|
| 项目文档 | `40_Projects/{年份}_{季度}_{类型}/` | `YYYYMMDD_{主题}.md` |
| 临时需求 | `50_Temporary/{YYYYMM}/` | `YYYYMMDD_{主题}/` |
| 数据表定义 | `10_Knowledge_Base/01_Data_Dictionary/Domain_{域}/`（DIM/TAG 独立目录） | `{表名}.md` |
| SQL 脚本 | 与需求文档同目录 | `{YYYYMMDD}_{主题}.sql` |
| 导出数据 | 与需求文档同目录 | `{YYYYMMDD}_{主题}.xlsx` |

## 禁止事项

- 编造不存在的表或字段
- 忽略已定义的业务规则
- 执行未经检查的 SQL

