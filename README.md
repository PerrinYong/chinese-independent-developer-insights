# [中国独立开发者洞察 · CID Insights](https://cidinsight.cn/)

**[打开中文站 → cidinsight.cn](https://cidinsight.cn/)** · **[Open English Edition → cidinsight.cn/en](https://cidinsight.cn/en/)**

[项目库](https://cidinsight.cn/projects) · [数据与趋势](https://cidinsight.cn/analytics) · [50 张研究图表目录](https://cidinsight.cn/analytics/research/charts) · [分析报告](https://cidinsight.cn/reports) · [English](#english)

**把中国独立开发者项目列表，转化为可追踪、可比较、可用于行动的产品与技术洞察。** 在 CID Insights，你可以按目标用户、首要任务、运行方式与技术栈检索中国独立开发者的作品，对比不同产品把问题解决到了哪一步，再从可复算的统计图表与跨期报告里看清趋势与空白。

本文与图表采用 **2026 年 12 月 27 日**正式版快照（`data-5967e3a000c356516a17`），涵盖 **2,802 名开发者的 4,806 个公开收录项目**（其中 **4,805 个**完成业务与技术双视角质量核查）。点击任一图表可打开对应线上交互页面，网站持续更新后数字可能变化。

---

## 一、全样本基线：45.3% 已确认机制的作品未使用 AI，而 70.0% 的核心 AI 藏在垂直分类里

打开[总体统计总览](https://cidinsight.cn/analytics/overview)，将主领域分布与 AI 在产品中的真实角色并排对照（分母为 4,805 个已分析项目）：

[![打开总体统计总览，查看 4,805 个项目的主领域分布与 AI 真实角色](assets/charts/zh/01-landscape-and-ai.png)](https://cidinsight.cn/analytics/overview)

- **确定性软件仍是主力底座**：明确完全未使用 AI 的项目有 **1,604 个（33.4%）**，占公开资料足以确认技术机制样本（3,537 个）的 **45.3%**；AI 作为核心能力的占 **25.2%（1,210 个）**，AI 作辅助功能的占 **11.3%（544 个）**，落地为 Agent 工作流的仅占 **3.7%（179 个）**，另有 1,268 个（26.4%）因公开资料不足保留为待确认。
- **只搜“AI 工具”会漏掉七成同行**：效率工具（20.0%，961 个）与开发工具（15.3%，734 个）依然位居前二，且近半数明确无 AI；而在全部 1,210 个以 AI 为核心能力的项目里，只有 363 个归在“AI 工具”主类下，**整整 70.0%（847 个）分布在内容创作（374 个）、媒体处理（171 个）等具体业务场景中**。

## 二、同一个“592”的两种分母：做创作者工具，先问第一稿交出去之后发生了什么

在[目标用户 × 首要任务交叉矩阵](https://cidinsight.cn/analytics/research/charts#chart-matrix-target_user__primary_jtbd)里，“面向内容创作者 × 生成内容”这一格有 **592 个项目**。换一个分母，看到的是两份截然不同的产品立项书：

[![查看目标用户与首要任务交叉分析：592 占生成工具 77.4%，占创作者工具 43.6%](assets/charts/zh/02-creator-jtbd-denominators.png)](https://cidinsight.cn/analytics/research/charts#chart-matrix-target_user__primary_jtbd)

- 在 **765 个**以“生成内容”为首要任务的项目里，这 592 个占 **77.4%**；
- 但在全部 **1,358 个**面向内容创作者的项目里，这 592 个只占 **43.6%**——其余 **766 个（56.4%）** 集中在交出初稿之后的媒体处理（285 个）、内容编辑（147 个）与改稿核对环节（例如核对配音台本漏录编号的[回棚单](https://cidinsight.cn/projects/project-0bdd0346f0e4b3c08fa7)、比对两版剪辑错位时间戳的改片工具，详见[创作者工具工作流专题报告](https://cidinsight.cn/reports/macro-report-26e58c4aad9d7b863620)）。

## 三、入口形态与运行位置分离：67.7% 隐私相关工具走本地优先，四成以上直接跑在网页里

对比[核心功能 × 运行方式热力矩阵](https://cidinsight.cn/analytics/research/charts#chart-matrix-capability__delivery_mode)与产品交付形态分布：

[![查看核心功能与运行方式交叉热力图及网页端与本地优先重叠比例](assets/charts/zh/03-privacy-local-first-matrix.png)](https://cidinsight.cn/analytics/research/charts#chart-matrix-capability__delivery_mode)

- **542 个**带隐私保护能力的项目中有 **367 个（67.7%）** 采用本地优先处理（全库本地优先基线 `24.2%` 的 **2.80 倍**），而 **1,393 个**带内容生成能力的项目中有 **796 个（57.1%）** 依赖云端算力。
- 全库 **66.1%（3,178 个）** 提供网页端；在 **1,162 个**本地优先项目中，有 **490 个（42.2%）** 同时提供网页端。面对合同比对、财务对账等敏感文件，“网页零安装入口 + 浏览器本地计算”能同时兼顾低试用阻力与数据不出本机（注：项目主页自述不上传文件无法替代独立代码与安全审计）。

## 四、跨季变化与下游移交：开发工具数量未减，聚合子类出现“日报 vs API”分化

打开[经验证的变化信号](https://cidinsight.cn/analytics/research/charts#chart-validated-signals)与[内容创作趋势报告](https://cidinsight.cn/reports/macro-report-1547e1091275e49470d6)，对比 2026 年 6–8 月（`n = 570`）与 9–11 月（`n = 1,077`）两个完整季度的新收录项目：

[![查看 2026 年跨季主领域变化信号（95% 置信区间）与聚合工具 API 暴露率对比](assets/charts/zh/04-cohort-shifts-and-handoff.png)](https://cidinsight.cn/analytics/research/charts#chart-validated-signals)

- 开发工具占比虽下降 **10.72 个百分点**（`23.16% → 12.44%`），但绝对数量从 **132 个微增至 134 个**，占比回落源于同期内容创作（`55 → 213`，`+10.13 pp`）与媒体处理（`38 → 140`，`+6.31 pp`）扩充了总分母。
- 在 9–11 月同样带“信息聚合”标签的两组相近样本里，**52 个开发工具中有 28 个（53.8%）提供 API**，而 **56 个效率工具中仅 4 个（7.1%）提供 API**——明天早上读取结果的是人还是脚本，直接决定了第一版交付界面。

## 五、保留图上容易被删掉的“未知行”：20.9% 还是 83.3% 开源？

查阅[开源情况与已确认技术栈图表](https://cidinsight.cn/analytics/research/charts#chart-snapshot-open_source)：

[![查看开源比例两种分母（20.9% vs 83.3%）与已确认高频技术栈](assets/charts/zh/05-missing-rows-and-stack.png)](https://cidinsight.cn/analytics/research/charts#chart-snapshot-open_source)

- 明确找到开源证据的 **1,006 个**项目除以全量 4,805 项为 **20.9%**；若剔除 **3,597 个（74.9%）** 公开资料不足的项目、仅除以有明确记录的 1,208 项则高达 **83.3%**。因为开源项目天然在首页展示代码仓，静默剔除未知行会严重高估整体开源率与特定开源技术栈的市场占比。

## 数据从哪里来，结论怎样核对？

感谢 [1c7/chinese-independent-developer](https://github.com/1c7/chinese-independent-developer) 的维护者和贡献者。CID Insights 以这份社区公开名录为主要资料来源，是独立研究与分析项目，与上游无隶属、授权或官方合作关系。

1. **单项目双视角研究**：程序清洗名录并合并重复记录；研究型 Agent 核查官网、文档和代码仓，分别拆解业务问题（用户、场景、机制、收费）与技术实现（运行方式、AI 角色、已确认技术栈），区分公开事实、合理推断与 `unknown` 未知项（如 [Magpie Insights](https://cidinsight.cn/projects/project-1e20ed78942043718789)、[榫卯](https://cidinsight.cn/projects/project-0d87980994c148308f7c)）。
2. **确定性程序统计**：所有数量、占比、集合交集与 95% 置信区间均由 Python 程序按统一分母计算，每张图均可展开数据表或对照[指标定义](https://cidinsight.cn/analytics/research/metric-definitions)。
3. **可回溯宏观报告**：从[分析报告](https://cidinsight.cn/reports)（含[效率需求变化](https://cidinsight.cn/reports/macro-report-d23b16cdc783704769aa)与 [2026 年 11 月月报](https://cidinsight.cn/reports/macro-report-5515b7e0871d6f5eac56)）可随时退回底层统计表与代表项目核对。时间按进入名录日期统计（可能晚于产品发布），公开收录占比不能直接推导市场规模或盈利情况。

**[去项目库按场景、任务与技术栈检索同类案例 →](https://cidinsight.cn/projects)**

---

## English

**[Open CID Insights (English) → cidinsight.cn/en](https://cidinsight.cn/en/)** · [Project Explorer](https://cidinsight.cn/en/projects) · [Analytics Overview](https://cidinsight.cn/en/analytics/overview) · [50 Research Charts](https://cidinsight.cn/en/analytics/research/charts) · [Reports](https://cidinsight.cn/en/reports)

**Turn public Chinese indie developer projects into structured, explorable and actionable product and technology insights.** CID Insights organizes public software projects built by independent developers in China across both a product lens and an engineering lens, pairing searchable case profiles with 50 deterministic statistical charts and cohort reports.

The **December 27, 2026** production release (`data-5967e3a000c356516a17`) covers **4,806 public listings across 2,802 developers**, with **4,805 projects** passing dual-perspective quality review:

1. **45.3% of confirmed stacks use zero AI, while 70.0% of core-AI tools live outside “AI Tools”**
   [![Open English Analytics Overview: Primary Domains & Actual Role of AI across 4,805 projects](assets/charts/en/01-landscape-and-ai.png)](https://cidinsight.cn/en/analytics/overview)
   Across all 4,805 analyzed listings, **33.4% (1,604)** use zero AI (**45.3%** of the 3,537 projects with confirmed mechanisms), **25.2% (1,210)** use AI as a core capability, **11.3% (544)** use AI as an assistive feature, and only **3.7% (179)** implement agentic workflows (`1,268` unconfirmed). Out of 1,210 core-AI projects, **70.0% (847)** sit inside vertical categories like content creation (374) and media processing (171) rather than standalone “AI tools.”

2. **One cell (`592`), two denominators: 56.4% of creator tools solve post-first-draft friction**
   [![Open Target User x Primary Job-to-be-Done Matrix](assets/charts/en/02-creator-jtbd-denominators.png)](https://cidinsight.cn/en/analytics/research/charts#chart-matrix-target_user__primary_jtbd)
   Tools generating content for creators (`592`) account for **77.4%** of all 765 content-generation projects, yet only **43.6%** of all 1,358 creator tools—leaving **766 projects (56.4%)** focused on media processing (285), editing (147), cut-to-cut timestamp diffing and studio script checks such as [Huipengdan (回棚单)](https://cidinsight.cn/en/projects/project-0bdd0346f0e4b3c08fa7).

3. **Web entry ≠ cloud upload: 67.7% of privacy utilities run local-first, and 42.2% of local-first tools ship on the Web**
   [![Open Core Capability x Runtime Environment Heatmap](assets/charts/en/03-privacy-local-first-matrix.png)](https://cidinsight.cn/en/analytics/research/charts#chart-matrix-capability__delivery_mode)
   **67.7% (367 / 542)** of privacy-focused tools run local-first (**2.80×** the 24.2% catalog baseline), whereas **57.1% (796 / 1,393)** of generation tools rely on cloud compute. Across 1,162 local-first tools, **490 (42.2%)** ship with a web interface, pairing zero-install URLs with in-browser execution.

4. **Cohort shifts & downstream handoffs: digest vs. API**
   [![Open Validated Cohort Shifts (95% CI) and Aggregation API Handoffs](assets/charts/en/04-cohort-shifts-and-handoff.png)](https://cidinsight.cn/en/analytics/research/charts#chart-validated-signals)
   From Jun–Aug (`n = 570`) to Sep–Nov 2026 (`n = 1,077`), developer tools fell 10.72 percentage points in share (`23.16% → 12.44%`) even as raw volume ticked up (`132 → 134`). Inside Sep–Nov multi-source aggregation cohorts, **28 of 52 (53.8%)** developer tools expose an API versus **4 of 56 (7.1%)** productivity tools.

5. **Keeping the missing row visible: 20.9% vs. 83.3% open source**
   [![Open Open-Source Denominators and Verified Tech Stack Signals](assets/charts/en/05-missing-rows-and-stack.png)](https://cidinsight.cn/en/analytics/research/charts#chart-snapshot-open_source)
   Confirmed open-source projects (`1,006`, e.g. [Magpie Insights](https://cidinsight.cn/en/projects/project-1e20ed78942043718789) and [Sunmao / 榫卯](https://cidinsight.cn/en/projects/project-0d87980994c148308f7c)) represent **20.9%** of all 4,805 analyzed projects, but jump to **83.3%** if you silently drop the `3,597` unconfirmed listings.

Dates track public directory entry in Beijing time, which can lag initial launch. Directory shares cannot establish market share or revenue. Deterministic Python computes all statistics; research agents assist with case analysis and report interpretation.

Thanks to the maintainers and contributors of [1c7/chinese-independent-developer](https://github.com/1c7/chinese-independent-developer), our primary source. CID Insights is an independent research project with no official affiliation with the upstream directory.

## 关于维护者 · Maintainer

CID Insights 由[石心（Perrin Yong）](https://perrinyong.com/profile/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_profile)独立开发和维护。我在博客里分享跨平台软件开发、开发者工具和 AI Agent 系统的实践。

[石心的博客](https://perrinyong.com/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_blog) · [English blog](https://perrinyong.com/en/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_blog_en) · [GitHub @PerrinYong](https://github.com/PerrinYong)

---

本仓库展示产品介绍、精选统计图表与研究发现摘要，未开放生产代码或完整数据的使用许可。除第三方内容外，保留所有权利。

This repository shares product previews, selected charts and research findings. No license to the production code or full dataset is granted. All rights reserved except for third-party material.
