---
name: marketplace-erp-ops
description: 电商 ERP 运营助手（库存管理 / 订单管理 / 退货退款 / 促销提报 / 销售与库存报表 / 卖家支持）——对齐 RetailTantra 商品页功能行，按渠道（Amazon / Walmart / Target / Home Depot / Wayfair 等）产出运营物料与 SOP；只产出方案与表格，后台操作一律人工执行。
license: proprietary
metadata:
  brand: Adventureretail（嘉兴砥石科技）
  route-platform-agnostic: true
  routes: pi
  fact-source: C:\Users\HD\adventureretail-skills\skills\marketplace-erp-ops\
  version: v0.1（2026-12-15，草稿；对齐 RetailTantra ERP 功能行）
  capability-source: 用户提供截图（2026-12-15）；benchmark 12-12/13 快照；页面 429 未在线复核
---

# 电商 ERP 运营助手（Marketplace ERP Ops）

**状态口径**：v0.1 **草稿**——未完成四步转正（DSH 加载实测 / e2e 复核 / 台账登记），**不计入「已可运行 skill」口径**。

## 能力对齐（RetailTantra 商品页功能行 → 本包模块）

| # | 功能行（原文） | 本包模块 | 状态 | 数据缺口（⬜） |
|---|---|---|---|---|
| 1 | Inventory management | 库存台账 / 补货阈值 / 滞销预警 | ⚠️ 模板 | 各渠道库存数据接入方式 ⬜ |
| 2 | Order management | 订单状态 / 异常单 / 取消 / SKU 映射 | ⚠️ 模板 | ERP/渠道 API 字段 ⬜ |
| 3 | Returns & Refund | 退货退款 SOP + 台账 | ⚠️ 模板 | 卖家侧退货费用/流程 ⬜（Target 消费者侧窗口 2026-12-14 已核） |
| 4 | Deals & Promotions | 促销提报清单 + 日历 | ⚠️ 模板 | 各渠道提报入口/截止 ⬜ |
| 5 | Reporting (Sales & Stock) | 销售 + 库存周报表字段 | ⚠️ 模板 | 数据源 / 字段定义 ⬜ |
| 6 | Seller Support | 卖家支持 case / 申诉 SOP | ⚠️ 模板 | 各渠道 case 入口/时效 ⬜ |

## 输入输出契约

**输入**：① 渠道 + 站点 ② 商品/SKU 清单 ③ 库存与订单导出（CSV/表格，用户提供）④ 业务目标（补货/清滞销/退货率/周报）⑤ 供应商档案（按需）。

**输出**（markdown 表格，落盘用户工作区）：
1. 库存台账（SKU / 在库 / 在途 / 安全库存 / 补货建议 / 滞销标记）
2. 订单异常清单（状态 / 原因 / 建议动作——人工处理）
3. 退货退款台账 + SOP
4. 促销提报清单
5. 销售与库存周报（指标 + 字段说明 + ⬜ 缺口）
6. Seller Support case 清单与话术

## 执行流程

1. 确认渠道/站点与数据文件（缺失则停下向用户要输入）。
2. 按 `templates/modules.md` 对应模块产出；未知字段 / 未核验数据 → ⬜ + 待核。
3. 所有后台动作（改价/取消订单/提报/开 case）写入「人工执行」清单。
4. 结尾口径声明：本包为 v0.1 草稿；数据来源与日期逐条标注；草稿不计入已可运行 skill 数。

## 红线

- **半自动**：不登录后台、不调整库存/订单/价格、不提交促销/申诉、不持凭据/API key；后台操作一律人工执行。
- **数据纪律**：每条数据带来源 + 核验日期；用户提供的内部数据标注「用户提供」；查不到写「无清单可核对」；UNVERIFIED 显式。
- **口径纪律**：草稿不宣称「已上线」；不虚报 ERP 对接能力（无 API 连接即写无）。
- **写边界**：只写工作区 markdown/表格物料。
