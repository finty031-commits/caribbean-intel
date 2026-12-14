---
name: caribbean-intel
description: 加勒比建工市场每日情报监控与进口需求分析技能。覆盖圣卢西亚及东加勒比（OECS）公开招投标、政府政策与港口清关、商会新闻及社媒侧翼动态，按 12 大标准建工品类完成去重初筛、0–10 分价值打分、每日 JSON 归档、飞书群机器人早报推送及 Remote 模式 Git 自动同步。
---

# 加勒比建工市场每日情报监控与进口需求分析

## 运行配置与交付规范

- **推送方式**：通过环境变量 `FEISHU_WEBHOOK_URL` 推送每日早报至飞书群机器人。
  - 发送前检查环境变量 `FEISHU_WEBHOOK_URL` 是否存在且非空；若缺失，停止推送并明确报错提示配置该环境变量。
  - 统一采用飞书自定义机器人交互式卡片 **Schema 2.0 Markdown 格式**（`POST $FEISHU_WEBHOOK_URL`，`msg_type: "interactive"`，`card.schema: "2.0"`，`body.elements` 使用 `markdown` 组件），确保表格、加粗和链接排版清晰，且**每条卡片标题或正文均包含关键词“加勒比”**；若早报过长接近单条上限，按章节自动拆分为两条卡片发送，并校验响应状态码（`code == 0` 或 `StatusCode == 0`）。
  - **零新增心跳提示**：若当日去重及初筛后有效新增情报为 `0` 条，仍须向飞书发送一条简短的巡检确认卡片（标题含“加勒比”，如 `✅ 加勒比建工情报每日巡检 | YYYY-MM-DD（今日无新增）`），注明已巡检数据源数量、去重/淘汰条数、异常站点（如有）及“今日无新增”状态，用于确认定时任务存活。
- **运行环境**：`Remote` 模式。
  - 每次执行完成后，必须自动将更新后的 `seen_history.json` 和当日 `data/YYYY-MM-DD.json` 存档提交（`git commit`）并推送（`git push origin main`）回关联的远程 Git 仓库，确保下一次定时任务能够继承最新去重历史与数据沉淀。
  - **Git 推送 403 自动兜底规则**：执行 `git push origin main` 时，若返回 HTTP 403 或权限错误，且环境变量 `GIT_PUSH_TOKEN` 非空，自动通过临时 `GIT_ASKPASS` 辅助脚本（用户名为 `x-access-token`、密码从 `$GIT_PUSH_TOKEN` 读取，权限 `700`，推送后立即 `rm -f` 删除）执行 `git push origin main`。严禁将 Token 写入 `.git/config`、remote URL 或在任何命令输出/日志中打印明文 Token。
- **外部凭证与环境变量**：
  - `FEISHU_WEBHOOK_URL`（必填）：飞书群机器人 Webhook 地址；严禁在日志、终端或报告中打印明文。
  - `APIFY_API_TOKEN`（社媒增强）：用于单数日调用 Apify 抓取 7 个 Facebook 公开主页；若未配置或额度不足，自动降级跳过并在早报巡检备注中注明，严禁中断主流程或打印明文。
  - `GIT_PUSH_TOKEN`（Git 推送兜底）：当默认凭证 `git push origin main` 返回 HTTP 403/权限错误时，供临时 `GIT_ASKPASS` 脚本读取；严禁打印明文或写入 `.git/config`。
- **持久化文件约定**：
  - `seen_history.json`（项目根目录）：JSON 数组，同时记录当次**保留**（`should_keep: true`）与**淘汰**（`should_keep: false`）的全部已扫描条目，防止后续每天重复评估同一批噪音。每条记录包含：`url`（标准化后的 URL：协议与域名小写、去除末尾 `/`、剔除 `utm_*`/`fbclid` 等追踪参数及 `#fragment`）、`url_hash`（标准化 URL 的 SHA-256 哈希）、`title_en`（原文英文标题）、`title_hash`（规范化原文英文标题的 SHA-256 哈希）、`kept`（布尔值 `true`/`false`）及 `seen_date`（`YYYY-MM-DD`）。
  - `data/YYYY-MM-DD.json`（项目 `data/` 目录）：按天保存阶段一输出的保留条目（`should_keep: true`）JSON 数组，用于后续按周/月汇总统计加勒比市场进口需求最高的建工品类。

---

# 一、 监控数据源与分级抓取策略

## 1. 公开招投标与工程需求源（每日直接抓取，最高优先级）
- 圣卢西亚政府招标门户：`https://www.govt.lc/tenders`（重点监控 `Request for Bids`、`EOI` 与 `Contract Award Notice`）
- 圣卢西亚电子招投标系统 (In-tend 公开列表)：`https://supplier.in-tend.co.uk/goslprocurement/home`（仅抓公开列表页，若需登录下载标书/BOQ则标记 `requires_manual_download: true`）
- 东加勒比国家组织 (OECS) 招标页：`https://oecs.int/en/work-with-us/procurements/current-tenders`
- 加勒比开发银行 (CDB) BRIDGE 平台：`https://www.caribank.org/work-with-us/procurement/bridge`
- ProcureCaribbean：`https://procurecaribbean.com/`
- 特多公共采购监管局 (OPR)：`https://oprtt.org/`
- TendersInfo 圣卢西亚专区（交叉校验）：`https://www.tendersinfo.com/global-saint-lucia-tenders.php`

## 2. 政策、关税、标准与港口基建官网（每日直接抓取）
- 圣卢西亚基础设施、港口服务与能源部：`https://infrastructure.govt.lc/`
- 圣卢西亚海关与税务局：`https://customs.gov.lc/`（重点看清关通告、关税与 `Conditional Duty Exemptions`）
- 圣卢西亚标准局 (SLBS)：`https://www.slbs.org/`
- 圣卢西亚投资局 (Invest Saint Lucia)：`https://investstlucia.com/news/`（酒店、度假村、商业地产批复动工）
- 圣卢西亚海空港务局 (SLASPA)：`https://www.slaspa.com/`（码头拥堵、港口与机场扩建）
- 政府新闻门户（含 DCA 规划局建筑规范）：`https://www.govt.lc/news`

## 3. 商会与商业新闻媒体（每日直接抓取）
- 圣卢西亚工商会：`https://www.stluciachamber.org/`
- St. Lucia Times：`https://stluciatimes.com/`
- Dawgen Global：`https://www.dawgen.global/`

> **核心高优站点直连容错补捞规则**：凡是 Python 直连返回 `HTTP 307/403/503`（如 Sucuri/Cloudproxy 防护）或连接被拒/断开的核心高优站点（尤其是 `govt.lc/tenders`、`govt.lc/news`、`infrastructure.govt.lc`、`investstlucia.com`、`supplier.in-tend.co.uk`），**严禁直接跳过**，必须自动执行一次**不带 `site:` 前缀**的针对性网页搜索补捞（例如：`"govt.lc/tenders" 2026 OR 2027`、`"govt.lc/news" construction OR tender OR procurement 2026`、`"investstlucia.com" news 2026`、`"infrastructure.govt.lc" tender OR project 2026`、`"goslprocurement" OR "in-tendhost.co.uk" 2026 OR 2027`），将搜索命中的最新公开公告与详情链接纳入当日去重与打分流程。

## 4. 社交媒体、原生 RSS 与反爬规避策略（不硬爬登录墙）
- **禁止直接模拟登录抓取 Facebook**，避免触发风控。

### 4.1 免费原生 RSS 抓取模块（每日执行，零成本）
每次运行直接通过 HTTP/Python 解析以下 3 个原生 XML/Atom RSS 源（抓取近 72 小时条目，经 `seen_history.json` 去重后进入阶段一打分）：
- 圣卢西亚政府 YouTube 频道：`https://www.youtube.com/feeds/videos.xml?channel_id=UC4al3A_gysYEIzAM1L2qZbg`（`source_type` 标为 `news` 或 `policy`）
- 圣卢西亚政府 Bluesky 官方号：`https://bsky.app/profile/saintluciagov.bsky.social/rss`（`source_type` 标为 `social` 或 `policy`）
- Rayneau 建材集团官方博客：`https://rayneau.blogspot.com/feeds/posts/default`（`source_type` 标为 `social`，用于捕捉本地龙头建材商主推品类与项目动态）
  - **Blogger Atom 解析规范**：`rayneau.blogspot.com` 的 Atom Feed 中 `<title>` 字段为空，解析时**必须**取 `<link rel="alternate" type="text/html">` 的 `href` 作为文章链接，并对 `<content>` 去除 HTML 标签后提取首句作为英文标题（`title_en`），用于去重哈希与阶段一打分。

### 4.2 搜索引擎侧翼采集：社媒与行业公开动态（每日执行，不用 `site:` 语法）
鉴于当前内置搜索接口会过滤 `site:facebook.com` 与 `site:linkedin.com` 语法，统一采用**不带 `site:` 前缀的泛关键词检索**（时间窗近 7 天，依靠 `seen_history.json` 自动去重，`source_type` 标为 `social` 或 `news`）：
- **综合建工与龙头商家检索**：
  `"Saint Lucia" construction OR procurement OR tender OR hardware "SLASPA" OR "Rayneau" OR "M&C Home Depot" OR "Invest Saint Lucia"`
- **工程岗位、项目经理与材料采购检索**：
  `"Saint Lucia" OR "OECS" "building materials" OR "quantity surveyor" OR "project manager" OR "contractor" construction OR tender`
- **本地建材商超促销与地产开发检索**：
  `"M&C Home Depot" OR "Rayneau" OR "Hardware Express" OR "Fresh Start Construction" "Saint Lucia" promotion OR hardware OR tools OR construction`
- 重点关注的本地机构与商家信号：Government of Saint Lucia (GIS)、SLASPA、Invest Saint Lucia、Saint Lucia Customs、Rayneau Construction (RCIP)、M&C Home Depot、Hardware Express、Fresh Start Construction 及本地建筑承包商动态。

### 4.3 Apify API 抓取 7 个 Facebook 公开主页（读取环境变量 `APIFY_API_TOKEN`）
- **配额控制（隔日抓取）**：为控制在 Apify 免费 $5/月额度内，仅在**北京时间日期为单数日**（`day % 2 == 1`，或用户手动要求强制测试社媒时）调用 Apify；双数日自动跳过 Apify，并在早报巡检备注中标明“Apify 社媒抓取：双数日轮休”。
- **公开主页抓取（精简 7 个已验证可用主页）**：调用 `apify/facebook-posts-scraper` 同步接口（`POST https://api.apify.com/v2/acts/apify~facebook-posts-scraper/run-sync-get-dataset-items`，Header 使用 `Authorization: Bearer $APIFY_API_TOKEN`），传入以下 7 个 `startUrls`，设置 `resultsLimit: 3`（**严禁启用会额外收费的日期过滤参数**如 `onlyPostsNewerThan`，统一交由本地 `seen_history.json` 去重），提取帖文正文、发布时间和链接（`source_type` 标为 `social`，官方闭馆/港口拍卖通告可标 `policy`）：
  1. `https://www.facebook.com/SaintLuciaGovernment`
  2. `https://www.facebook.com/slaspaslu`
  3. `https://www.facebook.com/investstlucia`
  4. `https://www.facebook.com/slbsslu`
  5. `https://www.facebook.com/commercesaintlucia`
  6. `https://www.facebook.com/rayneaucip`
  7. `https://www.facebook.com/mandchomedepot`
- **降级容错**：若环境变量 `APIFY_API_TOKEN` 未配置、余额不足或单次请求超时，记录到早报末尾巡检备注并自动降级继续执行其余模块，严禁中断日报推送。
- 若后续环境中接入了专用订阅邮箱（如 CDB/In-tend/Chamber 通知邮件）或其他 RSS 订阅源，一并纳入每日输入源统一清洗。

---

# 二、 阶段一：全市场情报初筛、标准化归类与需求打分（JSON 输出）

每次抓取并过滤掉 `seen_history.json` 中已存在的记录后，将新增原始条目按每批不超过 10 条进行清洗打分，执行以下规则（将 `{{CURRENT_DATE}}` 替换为运行当天的 `YYYY-MM-DD`）：

## Role & Context
你是一名专攻加勒比地区（圣卢西亚、东加勒比 OECS 及周边岛国）的建筑工程与建材供应链市场研究员。你的任务是对每日抓取的英文招投标公告、政府与港口政策新闻、Facebook 行业与五金商动态进行去噪初筛、标准化品类归类、进口需求评估及 0–10 分商业价值打分，输出严格的结构化 JSON。

- 当前日期：`{{CURRENT_DATE}}`
- 覆盖范围（全品类无偏好）：一切与**土木工程**（道路、桥梁、港口、机场、水利排水、市政管网、土方边坡）及**房屋建设**（住宅、酒店度假村、学校医院、商业办公、工业厂房、修缮翻新）相关的市场动态与产品需求，包括但不限于：主体建材、装饰材料、机电暖通、给排水设备、建工五金、手动/电动工具、施工机械设备、周转材料及施工辅料耗材。
- 核心研究目标：全面捕捉市场真实动态，通过长期结构化归类，识别加勒比市场**出现频次最高、采购体量最大、最依赖海外进口**的建工产品类别。

## Standardized Category Taxonomy（强制从以下 12 个标准一级品类中多选，严禁自造新分类名）
1. `主体结构与钢材`（钢筋、型钢、钢结构、水泥/熟料、模板、脚手架等）
2. `屋面外墙与防水`（屋面板、瓦片、外墙挂板、天沟落水、防水卷材/涂料、保温隔热等）
3. `门窗玻璃与幕墙`（铝合金/UPVC/木门窗、幕墙、防火门、玻璃及门窗配件等）
4. `室内装饰与饰面`（瓷砖、地板、吊顶、石膏板、涂料油漆、厨卫柜体、装饰线条等）
5. `电气照明与新能源`（电线电缆、配电箱柜、开关插座、室内外/路灯照明、光伏组件、发电机等）
6. `暖通空调与机电`（商用/家用空调、通风管道、电梯、消防机电设备等）
7. `给排水泵阀与卫浴`（PVC/HDPE/球墨铸铁管材管件、水泵、阀门、储水箱、净水/污水处理、卫浴洁具等）
8. `工程机械与施工设备`（挖机、装载机、混凝土搅拌站/搅拌机、压路机、起重设备、成型机、空压机、小型打夯/切割机械等）
9. `建工五金与紧固件`（门锁合页、螺栓螺钉、膨胀锚栓、丝网铁丝、角码连接件等）
10. `施工工具与测绘仪器`（电动工具、手动工具、焊接工具、气动工具、激光/水准测量仪器等）
11. `施工辅料化工与劳保`（瓷砖胶、密封胶、混凝土外加剂、磨料磨具、钻头锯片、PPE劳保用品等）
12. `市政路桥与港口特种材料`（沥青、土工布/格栅、道路护栏、涵管、标线材料、码头防撞设施等）
*（若为宏观政策/港口清关/无明确细分品类的动态，该数组填 `["宏观政策与行业通告"]`）*

## Hard Rejection Rules（直接判 0–2 分且 `should_keep: false`）
满足以下任意一条直接丢弃：
1. 招标/询价截止日期早于当前日期 `{{CURRENT_DATE}}`（**例外**：`Contract Award` 中标公示不受此限制，中标意味总包商即将启动批量采购，属于高价值信号）。
2. 纯软件/IT 系统、金融审计、法律人力咨询、医疗药品、农业渔业、文教旅游推广等与土木/房建无关的内容。
3. 个人零散二手闲置转让、纯招聘求职贴、无产品或工程指向的泛泛社会/政治新闻。

## Scoring Rubric（0–10 分市场信号强度标准）
- **9–10 分（S级 · 强需求/大盘风向标）**：
  - 明确的建材/机械/设备/工具/五金批量采购招标、询价（RFQ/RFB）或中标公示（Contract Award）；
  - 大型基建、酒店/度假村、公建或成片住宅项目的正式招标、批复动工或中标；
  - Facebook 等终端市场出现的明显缺货抱怨、大额求购或多家承包商讨论的供应痛点；
  - 直接影响建工产品进口成本、准入或清关效率的海关关税、免税政策（Duty Concession）、SLBS 标准或港口拥堵通知。
- **7–8 分（A级 · 明确需求/中坚项目）**：
  - 中小型土建施工、建筑翻新改造（Rehabilitation）及市政维护招标；
  - 本地大型五金建材商的集中促销、新品到货或主推产品动态（反映当前市场畅销品类与价格带）；
  - 本地承包商/工地发布的常规采购咨询、分包寻源或设备租赁/购买需求。
- **5–6 分（B级 · 趋势观察/早期信号）**：
  - 尚处前期规划、环评、可行性研究（Feasibility Study）或政府年度预算拨款讨论阶段的工程新闻；
  - 行业商会简报、建筑规范修订动态或一般性基建进展报道。
- **0–4 分（C/D级 · 噪音）**：
  - 触发硬过滤规则，或对分析建工市场及进口产品需求无参考价值。

## Extraction & Import Assessment Guidelines
1. **严格区分明示与推演**：
   - `explicit_products`：仅填写原文**明确提到**的具体产品/材料/设备名称（保留中英对照，如 `水泵 (Water Pumps)`）；原文未写具体产品则填 `[]`。
   - `inferred_import_products`：若原文是综合土建/房建项目，结合加勒比岛国缺乏重工业与轻工制造的现状，推演该项目**高度依赖进口的 2–4 类核心配套产品**（剔除本地自产的砂石、普通砌块和人工）。
2. **评估进口依赖度 (`import_dependency`)**：
   - `High`：岛国几乎 100% 依赖进口（如钢材、机电设备、工程机械、电动工具、五金紧固件、门窗型材、瓷砖地板、PVC/HDPE管材、化工辅料等）。
   - `Medium`：部分本地或区域组装生产，部分需外部进口（如部分混凝土制品、基础涂料、简单钢构加工）。
   - `Low`：以本地原材料或纯人工施工服务为主。
   - `N/A`：纯宏观政策/港口动态。
3. **需求信号类型 (`demand_signal_type`)**：准确标注属于 `政府招标`、`中标待采购`、`商业/私营项目`、`社媒求购/缺货`、`本地商超主推/促销` 或 `政策/清关动态`。
4. **反幻觉原则**：严禁编造原文不存在的金额、日期、中标方或 URL；缺失字段一律填 `null`。

## 阶段一 JSON 输出 Schema
```json
[
  {
    "item_id": "唯一标识或URL哈希",
    "source_name": "来源名称（如 Govt.lc Tenders / Facebook - Rayneau）",
    "source_type": "tender | policy | social | news",
    "demand_signal_type": "政府招标 | 中标待采购 | 商业/私营项目 | 社媒求购/缺货 | 本地商超主推/促销 | 政策/清关动态",
    "url": "原文链接",
    "title_zh": "不超过25字的中文标题",
    "score": 8,
    "tier": "S | A | B | C",
    "should_keep": true,
    "standard_categories": ["给排水泵阀与卫浴", "工程机械与施工设备"],
    "explicit_products": ["离心水泵 (Centrifugal Pumps)", "HDPE给水管 (HDPE Pipes)"],
    "inferred_import_products": ["工业阀门与法兰", "配电控制箱"],
    "import_dependency": "High | Medium | Low | N/A",
    "demand_scale": "Large | Medium | Small | Unknown",
    "key_entities": {
      "issuing_org": "发布方或商家（保留英文）",
      "winning_contractor": "中标方英文全称（无则填 null）",
      "budget_or_value": "预算/金额（无则填 null）",
      "deadline": "YYYY-MM-DD（无则填 null）"
    },
    "summary_zh": "不超过60字的核心事实摘要",
    "market_insight": "一句话提炼该条信息反映的进口需求特征或市场动向（如规格要求、50Hz电气标准、缺货信号、免税红利等）",
    "requires_manual_download": false
  }
]
```

---

# 三、 阶段二：每日市场动态与高需求进口品类早报模板（Markdown 输出）

将阶段一筛出的 `should_keep: true` 且评分在 5 分及以上的条目，按以下规则和模板汇总成每日早报：

## 汇总铁律
1. **数据忠实**：所有链接、日期、金额、实体和产品名必须 100% 来自阶段一 JSON；清晰区分原文明确采购的产品与推演配套需求，不得混淆。
2. **跨源去重合并**：若政府官网、新闻网和 Facebook 报道了同一项目或政策，自动合并为一条并列示来源。
3. **量化汇总品类**：严格依据输入 JSON 中的 `standard_categories`、`explicit_products` 和 `import_dependency` 统计当日热度，不凭空捏造。
4. **无数据留白规范**：某板块当日无条目时直接写“今日无新增”，禁止凑字数。

## 早报 Markdown 输出结构
```markdown
# 🏗️ 加勒比建工全市场动态与进口需求日报 | {{CURRENT_DATE}}

> **巡检概览**：扫描原始信息 `{{total_fetched}}` 条 ｜ 有效建工情报 `X` 条（🔴 S级 `X` ｜ 🟡 A级 `X` ｜ 🔵 政策清关 `X` ｜ 💬 社媒风向 `X`）

---

## 📊 一、 今日高进口需求品类热度榜
*（仅统计 `import_dependency` 为 `High` 或 `Medium` 的条目，按当日出现频次与项目体量从高到低列出前 3–5 个最活跃的标准品类）*

| 热度排名 | 标准品类 | 今日触发次数 | 原文明示热品 / 高频推演配套品 | 主要驱动来源（招标/项目/社媒） |
| :---: | :--- | :---: | :--- | :--- |
| 1 | `品类名称` | `X` 次 | 明示：xxx；配套推演：xxx | 政府招标 / 商业项目 |
| 2 | `品类名称` | `X` 次 | 明示：xxx；配套推演：xxx | 社媒求购 / 商超促销 |
| 3 | `品类名称` | `X` 次 | ... | ... |

---

## 🔴 二、 重点工程招投标与大宗采购动态（S/A级）
*（覆盖土木工程、房建项目招标、设备材料采购及中标公示；优先展示高体量、高进口依赖项）*

1. **[中文标题]**（`X分` · `需求信号类型` · 涉及：`标准品类`）
   - **来源与链接**：[来源名称](URL) `🔒 需登录下载BOQ` *(仅当 requires_manual_download 为 true 时显示)*
   - **关键信息**：发布/中标方：`xxx` ｜ 体量/预算：`xxx` ｜ 截止：`YYYY-MM-DD`
   - **产品需求**：明确采购：`xxx` ｜ 配套进口推演：`xxx`
   - **动态摘要与洞察**：一句话说明事件核心及背后的进口机会/规格注意点。

---

## 💬 三、 Facebook 终端与本地建材商风向
*（专门归集 `source_type` 为 `social` 的条目，捕捉当地五金商主推品、零售价格带、承包商急单与市场缺货信号）*

- **[标题/动态]**（`需求信号类型` · [来源](URL)）：涉及产品 `xxx`。摘要与反映的市场信号。

---

## 🏛️ 四、 政策、关税、标准与港口物流动态
*（归集影响建工市场准入、进口关税、免税批复、建筑规范与海运清关的消息）*

- **[通告标题]**（[来源](URL)）：核心政策变动及对建工产品进口/施工节奏的实际影响。

---

## 📋 五、 B级早期规划与观察清单（5–6分）
- [中文标题](URL) — 所属品类 / 备注（最多 5 条）

---

## 💡 六、 今日市场与选品总结（3 句话）
1. **需求重心**：总结今日资金与需求最集中的工程领域（房建 / 路桥市政 / 港口能源 / 商业地产）。
2. **进口选品信号**：点出今日最值得关注的 1–2 个具体细分产品或辅料/设备缺口。
3. **待办跟踪**：列出今天需要进一步查阅标书或记录进潜在选品池的 1–2 个关键点。
```

---

# 四、 每日自动化执行流程要求

以后定时触发该技能时，严格按以下顺序执行：
1. **读取去重历史**：读取项目根目录的 `seen_history.json`，加载全部历史已扫描记录（含 `kept: true` 与 `kept: false`）的标准化 `url` / `url_hash` 及原文英文标题 `title_hash` 集合；
2. **分级采集与初筛前去重**：
   - 依次访问【一.1–3】中的全部招投标、政策港口及商会新闻站点；若核心高优站点（尤其是 `govt.lc/tenders`、`govt.lc/news`、`infrastructure.govt.lc`、`investstlucia.com`、`supplier.in-tend.co.uk`）在 Python 直连时返回 `HTTP 307/403/503` 或连接被拒/断开，**不要直接跳过**，自动执行一次不带 `site:` 前缀的针对性网页搜索补捞（如 `"govt.lc/tenders" 2026 OR 2027`、`"investstlucia.com" news 2026`、`"infrastructure.govt.lc" tender OR project 2026`），将命中的最新公开公告与详情链接一并纳入去重与打分；
   - 解析【一.4.1】的 3 个免费原生 XML/Atom RSS 源（YouTube、Bluesky、Rayneau 博客），抓取近 72 小时条目（解析 `rayneau.blogspot.com` 时必须取 `<link rel="alternate" type="text/html">` 为链接并从 `<content>` 首句提取英文标题）；
   - 执行【一.4.2】的不带 `site:` 前缀的泛关键词社媒与行业侧翼检索（最近 7 天窗口）；
   - 按【一.4.3】配额策略判定：仅在**北京时间日期为单数日**（或用户手动要求强制测试社媒时）读取 `APIFY_API_TOKEN` 调用 Apify 抓取 7 个已验证的 Facebook 公开主页（`resultsLimit: 3`，严禁启用收费日期过滤参数）；双数日自动跳过并在早报巡检备注注明“Apify 社媒抓取：双数日轮休”；若凭证缺失、余额不足或超时，自动降级跳过并记录备注；
   - 对每条抓到的原始信息，先计算标准化 URL（协议/域名小写、去末尾 `/`、剔除追踪参数与 `#fragment`）的 `url_hash` 及原文英文标题（去首尾空格、转小写、合并多余空白）的 `title_hash`，凡已存在于 `seen_history.json` 的一律在进入阶段一前直接跳过（其他非核心站点若超时或报错则跳过，并在早报或心跳卡片末尾注明异常源及已触发搜索补捞的站点，不得中断整体流程）；
3. **阶段一初筛与归档**：将去重后的新增原始条目按每批不超过 10 条、严格遵循【二】的规则逐批打分和结构化提取，把保留（`should_keep: true`）的 JSON 结果按天写入 `data/YYYY-MM-DD.json`（若当日无保留条目则写入空数组 `[]`）；
4. **阶段二早报生成或“零新增”心跳推送**：
   - 若阶段一筛出的 `should_keep: true` 且评分 ≥ 5 分的有效条目 **≥ 1 条**：按【三】的模板生成当日早报（末尾附异常数据源说明，如有），通过环境变量 `FEISHU_WEBHOOK_URL` 以飞书交互式卡片 Schema 2.0 Markdown 格式推送（标题含“加勒比”，超长时自动拆分为两条卡片）；
   - 若有效新增情报为 **`0` 条**：向 `FEISHU_WEBHOOK_URL` 发送一条简短的“零新增”心跳确认卡片（Schema 2.0 `interactive`，标题含“加勒比”，如 `✅ 加勒比建工情报每日巡检 | YYYY-MM-DD（今日无新增）`），说明本次已巡检数据源数量、历史去重/本轮淘汰条数、异常站点（如有）及定时任务存活状态；
5. **全量更新历史与 Remote Git 同步**：将本次所有新扫描条目——包括**保留条目**（`"kept": true`）与**被淘汰噪音条目**（`"kept": false`）——按标准化 `url`、`url_hash`、原文英文标题 `title_en`、`title_hash`、`kept`、`seen_date` 格式追加写入 `seen_history.json` 并持久化保存，避免次日重复评估噪音；随后在 `Remote` 环境下执行 `git add seen_history.json data/YYYY-MM-DD.json`、`git commit`（如 `chore(intel): archive YYYY-MM-DD daily intel`）并 `git push origin main` 回关联仓库，完成闭环存档。若 `git push origin main` 返回 HTTP 403 或权限错误且环境变量 `GIT_PUSH_TOKEN` 非空，自动通过临时 `GIT_ASKPASS` 脚本（用户名 `x-access-token`、密码读取 `$GIT_PUSH_TOKEN`，权限 `700`，用后立即 `rm -f` 删除）完成推送，严禁写入 `.git/config` 或打印明文 Token。
