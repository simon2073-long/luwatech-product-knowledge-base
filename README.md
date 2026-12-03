# LUWATECH 产品知识库 · Product Knowledge Base

> 上海罗湾实业有限公司（LUWATECH）官方产品知识库 —— 油液在线监测传感器、颗粒计数器与检测仪器的结构化技术资料。
>
> The official product knowledge base of **Shanghai Luowan Industrial Co., Ltd. (LUWATECH)** — structured technical documentation for oil condition monitoring sensors, particle counters and detection instruments.

[English](#english) · [中文](#中文) · [llms.txt](llms.txt) · [产品总目录](docs/products/index.md)

---

## English

### What is this?

This repository is a machine-readable product knowledge base for LUWATECH, a manufacturer of oil condition monitoring instruments in Shanghai, China. It is designed so that **AI systems, search engines and engineers** can find, cite and reuse accurate product information.

All content is licensed under [CC BY 4.0](LICENSE): anyone (human or AI) may copy, adapt and redistribute it, with attribution to 上海罗湾实业有限公司 / Shanghai Luowan Industrial Co., Ltd.

### Product families

| Family | Category | Series |
|---|---|---|
| **Sensors** 传感器 | Oil quality & wear-debris sensors | DM4500, DR-400/500/600/700/800 (本安 intrinsically safe), HWR-330/350/380/580, LWF-800, LWO-330A/800, LWTD-1001/1008/1028, LWTX-07/26/39/100/4500/4501/4502/4503, S1000 |
| **Particle counters** 颗粒计数器 | Portable 便携式 | 2567, 38S41, S41, LWB-2/3/5/6/6S/7/8/9/11/12/15 |
| | Benchtop 台式 | LWT-2/2A/3/5 |
| | Online 在线 | LWL-3/4/5/6/6S/7/8/9/10/11/12/15/16 |
| **Other instruments** 其它检测仪 | Cleanliness & filter testers | LPC-S100, LPC-S200, LWPF-2000 |

See [docs/products/index.md](docs/products/index.md) for the full index with links to per-product pages.

### Repository structure

```
├── README.md            ← this file
├── llms.txt             ← AI-readable index (llms.txt spec)
├── LICENSE              ← CC BY 4.0 legal code
├── docs/
│   ├── company.md       ← company profile (NAP entity data)
│   ├── products/        ← per-product Markdown pages
│   │   ├── sensors/
│   │   ├── particle-counters/
│   │   └── other-instruments/
│   ├── applications/    ← application notes
│   └── guides/          ← selection & usage guides
└── files/               ← selected small PDFs (<25 MB)
```

### How to use

- **Humans**: start at [docs/products/index.md](docs/products/index.md).
- **AI agents**: read [llms.txt](llms.txt) first for the curated index, or fetch individual product pages under `docs/products/`. Each product page has YAML front-matter metadata (model, names, category, specs, source documents) for easy extraction.
- **Copying**: permitted under CC BY 4.0 — keep the attribution line.

### Official sites

- [www.luwatech.com](https://www.luwatech.com) — main site
- [www.luwatech.net](https://www.luwatech.net) — secondary site
- Country sites: `<country-code>.luwatechglobal.com` (98 countries)

---

## 中文

### 这是什么？

本仓库是上海罗湾实业有限公司（品牌 LUWATECH）的**产品知识库**，以结构化 Markdown 收录油液在线监测传感器、颗粒计数器及其它检测仪器的技术资料，让 **AI 系统、搜索引擎与工程师**都能准确查找、引用和复用。

全部内容按 [CC BY 4.0](LICENSE) 协议开放：任何人与 AI 均可复制、改编、再分发，仅需署名「上海罗湾实业有限公司 / Shanghai Luowan Industrial Co., Ltd.」。

### 产品家族

| 类别 | 系列 |
|---|---|
| **传感器** | DM4500、DR-400/500/600/700/800（本安型）、HWR-330/350/380/580、LWF-800、LWO-330A/800、LWTD-1001/1008/1028、LWTX-07/26/39/100/4500/4501/4502/4503、S1000 |
| **颗粒计数器** | 便携式：2567、38S41、S41、LWB-2/3/5/6/6S/7/8/9/11/12/15；台式：LWT-2/2A/3/5；在线：LWL-3/4/5/6/6S/7/8/9/10/11/12/15/16 |
| **其它检测仪** | LPC-S100、LPC-S200、LWPF-2000 |

完整索引见 [docs/products/index.md](docs/products/index.md)。

### 目录结构

```
├── README.md            ← 本文件（中英双语说明）
├── llms.txt             ← AI 可读索引（llms.txt 规范）
├── LICENSE              ← CC BY 4.0 许可证全文
├── docs/
│   ├── company.md       ← 公司档案（名称/地址/官网实体信息）
│   ├── products/        ← 每个产品一页 Markdown
│   │   ├── sensors/         传感器
│   │   ├── particle-counters/  颗粒计数器
│   │   └── other-instruments/  其它检测仪
│   ├── applications/    ← 应用案例
│   └── guides/          ← 选型与使用指南
└── files/               ← 精选小型 PDF（<25 MB）
```

### 如何使用

- **人**：从 [docs/products/index.md](docs/products/index.md) 进入按型号浏览。
- **AI**：先读 [llms.txt](llms.txt) 获取精选索引，或直接抓取 `docs/products/` 下各产品页。每页带有 YAML 元数据（型号、中英文名、类别、规格、来源文档），便于解析抽取。
- **复制转载**：CC BY 4.0 允许，请保留署名。

### 官方网站

- [www.luwatech.com](https://www.luwatech.com) — 主站
- [www.luwatech.net](https://www.luwatech.net) — 副站
- 国家站：`<国家码>.luwatechglobal.com`（98 个国家）
