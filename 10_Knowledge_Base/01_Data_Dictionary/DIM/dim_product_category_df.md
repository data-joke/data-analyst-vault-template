---
title: 商品分类维表
tags:
  - 维度
  - 商品
layer: DIM
created: 2026-01-15
author: 示例用
---

# 一、基本信息

- 表名：{项目前缀}.dim_product_category_df
- 表中文名：商品分类维表
- 更新频率：日
- 更新方式：全量
- 是否分区表：否
- 分区字段：无
- 表生命周期（天数）：——
- 主键字段：product_id
- 表描述：商品与分类的映射关系，含分类层级（一级/二级分类），用于订单、商品明细按品类下钻分析。

# 二、业务场景

- 按商品分类维度统计销量、金额
- 品类层级的销售结构对比
- 维度表跨表关联使用（订单表、商品表 join 取分类）

# 三、字段说明

| 字段名称 | 类型 | 描述 |
|----------|------|------|
| product_id | bigint | 商品 ID，主键，关联「订单明细事实表.dwd_order_info_di.product_id」 |
| category_id | bigint | 分类 ID |
| category_name | string | 分类名称 |
| parent_category_id | bigint | 上级分类 ID（0 表示一级分类） |
| status | bigint | 状态（见下方枚举） |
| update_time | datetime | 最后更新时间 |

# 枚举值说明

## status：状态

- 0：停用（归档分类，历史订单仍可关联）
- 1：启用

# 关联关系

## 订单明细事实表

**关联表**
[[dwd_order_info_di]]

**关联条件**
- 本表：`product_id`
- 关联表：`product_id`

**用途：** 反向关联订单表，为订单补充商品分类维度。

# 采集口径

- 启用分类数：`count(distinct category_id)`（`status=1`）

# 常用查询示例

```sql
-- 用途：按一级分类统计启用商品数
-- 数据来源：{项目前缀}.dim_product_category_df
SELECT parent_category_id AS 一级分类
    ,count(DISTINCT product_id) AS 商品数
FROM {项目前缀}.dim_product_category_df
WHERE status = 1
GROUP BY parent_category_id
```