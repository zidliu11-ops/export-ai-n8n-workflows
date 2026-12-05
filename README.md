# 跨境外贸与企业 AI 自动化 5 合 1 n8n 实战工作流套件（v1.0）

本套件专为外贸定制工厂、跨境电商团队与 AI 自动化实施顾问设计，内置 **5 套真实可直接导入 n8n 的生产级 JSON 工作流**，涵盖从独立站询盘核价、Shopify/国际站批量上架、17TRACK 国际物流告警、海外客户背调开发信到社媒周排期的核心链路。

## 包含文件清单

| 序号 | 文件名 | 核心业务场景 | 关键环境变量 |
| :--- | :--- | :--- | :--- |
| 01 | `01_inquiry_bom_quote_dingtalk.json` | 独立站询盘自动按 BOM/MOQ 算 FOB/DDP 报价 + AI 生成英文邮件 + 钉钉审批群通知 | `LLM_API_KEY`, `DINGTALK_ACCESS_TOKEN` |
| 02 | `02_shopify_alibaba_batch_listing.json` | 输入中文 SKU 规格 → 自动生成 Shopify + 阿里国际站 SEO 英文 Listing 并写入 Shopify 草稿箱 | `LLM_API_KEY`, `SHOPIFY_SHOP_DOMAIN`, `SHOPIFY_ADMIN_TOKEN` |
| 03 | `03_logistics_17track_dingtalk_alert.json` | 每 6 小时自动巡检 17TRACK 在途运单，识别清关异常或超 96 小时停滞件并钉钉告警 | `TRACK17_API_KEY`, `DINGTALK_ACCESS_TOKEN` |
| 04 | `04_overseas_lead_research_cold_email.json` | 输入海外采购商网址 → 抓取核心业务简介 → 自动撰写 110 词高回复率个性化开发信 | `LLM_API_KEY` |
| 05 | `05_social_media_matrix_scheduler.json` | 每周一自动生成 IG Reels / TikTok / LinkedIn 5 天英文社媒脚本与分镜并推送钉钉群 | `LLM_API_KEY`, `DINGTALK_ACCESS_TOKEN` |

## 3 分钟快速导入指南

1. 打开您的 n8n 后台（自托管 Docker 或 n8n Cloud），点击右上角 **`+` → `Import from File`**。
2. 依次导入上述 5 个 `.json` 文件，所有节点与连线会自动还原。
3. 在 n8n 环境变量（`.env` / Variables）中配置您的 `LLM_API_KEY`（兼容 OpenAI / DeepSeek / 通义千问等 OpenAI 协议接口）与 `DINGTALK_ACCESS_TOKEN`。
4. 在「工厂透明 BOM 核价」Code 节点中将毛坯/加工/礼盒成本替换为您工厂的真实数字，即可正式启用！

## 配套在线 3D 定制演示工作台与效率工具
- **CrystalCraft Studio 3D 光学水晶定制与外贸 BOM 报价台**：https://zidliu11-ops.github.io/crystal-ai-demo/
- **票汇 Pro 纯本地电子发票批量汇总 Excel & A4 双拼打印台**：https://zidliu11-ops.github.io/piaohui/
- **企业私有化部署 / 深度定制开发联系**：`zid.liu11@gmail.com`

---

### 支持开源作者
如果这 5 套开箱即用的 n8n 工作流帮您省下了数小时调试时间，欢迎微信扫码请作者喝杯咖啡：

<img src="./wechat-tip-qr.jpg" width="180" alt="微信赞赏码" />

