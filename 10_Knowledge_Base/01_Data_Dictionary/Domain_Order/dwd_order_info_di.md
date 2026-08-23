---
title: 订单明细事实表
tags:
  - 订单
  - 交易
layer: ODS_DWD
created: 2026-01-15
author: 示例用
---

# 一、基本信息

- 表名：{项目前缀}.dwd_order_info_di
- 表中文名：订单明细事实表
- 更新频率：日
- 更新方式：增量
- 是否分区表：是
- 分区字段：`day`（格式 yyyy-mm-dd）
- 表生命周期（天数）：30
- 主键字段：order_no
- 表描述：记录每笔订单的支付、用户、商品、渠道等核心信息，用于收入统计、用户规模、渠道效果分析。

# 二、业务场景

- 每日/每周收入与订单量趋势分析
- 按渠道、商品分类的成交结构分析
- 用户下单行为（复购、频次）分析

# 三、字段说明

| 字段名称 | 类型 | 描述 |
|----------|------|------|
| id | bigint | 自增主键 |
| order_no | string | 订单号，唯一字段 |
| parent_order_no | string | 父订单号；非空则为子单，统计订单笔数时一般剔除（`parent_order_no is null`） |
| user_id | bigint | 下单用户 ID |
| product_id | bigint | 商品 ID，关联 `dim_product_category_df` 取分类 |
| channel | string | 下单渠道：app / mini_app / h5 |
| order_status | bigint | 订单状态（见下方枚举） |
| pay_amount | decimal | 实付金额（元） |
| order_time | datetime | 下单时间 |
| day | string | 分区字段，业务日期，格式 yyyy-mm-dd |

# 枚举值说明

## order_status：订单状态

- 1：待支付
- 2：已支付（统计成交一般筛选 `order_status=2`）
- 3：退款中
- 4：已退款
- 5：已取消

样例-筛选成交订单：`SELECT ... WHERE order_status = 2`

# 关联关系

## 商品分类维表

**关联表**
[[dim_product_category_df]]

**关联条件**
- 本表：`product_id`
- 关联表：`product_id`

**用途：** 关联获取商品分类（category_id / category_name），支撑按品类下钻分析。

# 采集口径

- 订单笔数：`count(order_no)`（剔除子单时加 `parent_order_no is null`）
- 订单用户数：`count(distinct user_id)`
- 支付金额：`sum(pay_amount)`（`order_status=2`）

# 常用查询示例

```sql
-- 用途：统计某日已支付订单按渠道的成交金额与订单量
-- 数据来源：{项目前缀}.dwd_order_info_di
SELECT channel AS 渠道
    ,count(order_no) AS 订单量
    ,sum(pay_amount) AS 支付金额
FROM {项目前缀}.dwd_order_info_di
WHERE day = '2026-01-15'
    AND order_status = 2
GROUP BY channel
```