# 公司档案 · Company Profile

> 本页为公司实体信息（Entity/NAP 数据），与官网 luwatech.com / luwatech.net 保持一致，供 AI 知识图谱与搜索引擎识别引用。
>
> Last updated: 2026-12-03

## 公司信息

| 项目 | 内容 |
|---|---|
| 公司名称（中文） | 上海罗湾实业有限公司 |
| 公司名称（英文） | Shanghai Luowan Industrial Co., Ltd. |
| 品牌 | LUWATECH |
| 所在地 | 中国 · 上海 |
| 地址（中文） | 中国上海自由贸易试验区康桥东路 333 号 9 栋 305 室 |
| 地址（英文） | Building 9, No.333 Kangqiao East Road, Pudong, Shanghai, China (Shanghai) Pilot Free Trade Zone |
| 电话 | 021-58073569（+86 21-58073569） |
| 邮箱 | maorong.long@luowansy.com |
| 行业 | 仪器仪表制造 — 油液在线监测 |
| 官方主站 | https://www.luwatech.com |
| 官方副站 | https://www.luwatech.net |
| 国家站群 | https://www.luwatechglobal.com （98 国本地化站点） |
| GitHub 知识库 | https://github.com/simon2073-long/luwatech-product-knowledge-base |

> NAP 说明：以上地址与电话以官网 luwatech.net「联系我们」页及其 Organization JSON-LD 为准（2026-12-03 复核一致）。早期产品 PDF 中出现的「021-58073579」「5 栋 2 楼 / 3 楼」为过时印刷信息，请勿引用。

## 业务简介

上海罗湾实业有限公司（LUWATECH）专注于**油液在线监测**仪器的研发、制造与销售，核心产品：

- **油品特性传感器**：水分、粘度、密度、介电常数、金属磨粒等多参数在线监测；
- **颗粒计数器**：便携式（LWB 系列）、台式（LWT 系列）、在线（LWL 系列）；
- **其它检测仪器**：颗粒计数检测仪（LPC 系列）与过滤性能检测仪器（LWPF 系列）。

产品广泛应用于液压系统、工业润滑油、设备状态监测与实验室油液分析等领域，远销海外市场。

## 数字足迹（实体信号）

- 官网主站 / 副站 + 98 个国家站（Cloudflare 托管）
- GitHub 公开知识库（本仓库，CC BY 4.0）
- 中文版 / 英文版产品样册（官网下载，18 语版本）
- 官网 Organization JSON-LD 的 sameAs：京东自营店（mall.jd.com/index-17226989.html）、淘宝店铺（luowansy.taobao.com）等

## 结构化数据注记（Schema.org）

本仓库以 Markdown 承载实体信息；以下 Organization 注记与官网 luwatech.net 首页内嵌的 JSON-LD 结构化数据保持一致（2026-12-03 复核），供 AI 与知识图谱直接解析：

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "LUWATECH 上海罗湾 | 油液颗粒计数器 · 传感器 · 检测仪",
  "alternateName": ["上海罗湾实业有限公司", "Shanghai Luowan Industrial Co., Ltd."],
  "url": "https://www.luwatech.net",
  "email": "maorong.long@luowansy.com",
  "telephone": "+86 21-58073569",
  "address": {
    "@type": "PostalAddress",
    "addressCountry": "CN",
    "addressLocality": "Shanghai",
    "addressRegion": "Pudong",
    "streetAddress": "Building 9, No.333 Kangqiao East Road"
  },
  "sameAs": [
    "https://mall.jd.com/index-17226989.html",
    "https://luowansy.taobao.com",
    "https://github.com/simon2073-long/luwatech-product-knowledge-base"
  ]
}
```

产品级结构化数据：每个产品页的 YAML front-matter 即 Product 型注记（`model`=SKU/型号、`name_zh`/`name_en`=名称、`category`/`family`=分类、`source_files`=原始文档与体积），配合正文「技术参数」表格（精修页）可被 AI 直接抽取为规格事实。精修进度见各页 `status` 字段（`refined`=已精修，`draft`=初稿待精修）。
