<p align="center">
  <a href="https://cidinsight.cn/"><img src="assets/brand/mark.svg" width="62" height="62" alt="CID Insights"></a>
</p>

<h1 align="center">中国独立开发者洞察</h1>

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

**中国独立开发者洞察（CID Insights）** 是一个公开的产品与技术研究平台，长期关注中国独立开发者的创作实践。平台以公开的软件和服务为研究对象，分析用户需求、产品设计、技术实现与商业模式之间的关系。

平台按统一标准建立项目档案，使独立开发者和产品团队能够比较同一需求的不同解决方案，为产品选题、功能取舍和技术选型提供依据。跨期统计和专题报告记录各类产品与技术在新收录项目中的变化，为持续观察中国独立开发者生态提供参考。

<p align="center">
  <a href="https://cidinsight.cn/"><img src="assets/brand/site.svg" width="174" height="40" alt="CID Insights 官方网站"></a>
</p>

<p align="center">
  <a href="https://cidinsight.cn/projects">项目库</a> &nbsp;·&nbsp;
  <a href="https://cidinsight.cn/analytics">数据与趋势</a> &nbsp;·&nbsp;
  <a href="https://cidinsight.cn/reports">分析报告</a>
</p>

<p align="center">
  <a href="https://cidinsight.cn/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/zh/home-dark.png">
      <img src="assets/screenshots/zh/home.png" alt="CID Insights 首页的项目检索、数据与趋势及分析报告入口" width="100%">
    </picture>
  </a>
</p>

## <img src="assets/brand/explore.svg" alt="" width="26" height="26" align="middle"> 项目库与项目分析

[项目库](https://cidinsight.cn/projects)支持关键词检索和多条件筛选。项目详情将产品需求与实现方式关联起来，并附上可供核对的公开来源。

- **产品与业务**　目标用户、使用场景、主要任务、操作流程、交付结果及公开的收费方式。
- **技术与实现**　技术栈、运行环境、数据处理方式、AI 的作用，以及公开资料能够确认的实现限制。

以 [PDF 工具](https://cidinsight.cn/projects?q=PDF) 为例，[CrossTool](https://cidinsight.cn/projects/project-972397c06a0d1fbe9201) 将商品图片合成为 PDF，[PdfCompare](https://cidinsight.cn/projects/project-57644837e205f70de35d) 则通过文字标记和图像叠加比对两份 PDF。从用户任务看，一款用于制作文档，另一款用于核对版本。从技术实现看，两者都属于[本地优先的网页应用](https://cidinsight.cn/projects?form=web&delivery=local_first)。

<p align="center">
  <a href="https://cidinsight.cn/projects/project-57644837e205f70de35d">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/zh/pdfcompare-dark.png">
      <img src="assets/screenshots/zh/pdfcompare.png" alt="PdfCompare 项目详情，展示合同核对场景、文字标红与图像叠加的做法，以及技术实现和来源入口" width="100%">
    </picture>
  </a>
</p>

## <img src="assets/brand/compare.svg" alt="" width="26" height="26" align="middle"> 统计分析与研究报告

[数据与趋势](https://cidinsight.cn/analytics)汇总项目级分析，展示收录样本的构成、不同特征之间的关联及其随时间的变化。

| 研究视图 | 内容与用途 |
| --- | --- |
| [图表目录](https://cidinsight.cn/analytics/research/charts) | 按领域、产品形态、技术栈等维度展示分布，提供指标说明、统计范围和数据明细。 |
| [关系图谱](https://cidinsight.cn/analytics/relationships) | 交叉分析用户与任务、产品领域与技术选型等特征，呈现同一批项目中常见的组合。 |
| [月度观察](https://cidinsight.cn/analytics/monthly)与[趋势分析](https://cidinsight.cn/analytics/trends) | 对比各期新增项目的数量和占比，区分收录总量变化与项目构成变化。 |
| [分析报告](https://cidinsight.cn/reports) | 通过月报、趋势报告和专题研究解释统计结果，列出代表项目与结论依据。 |

<p align="center">
  <a href="https://cidinsight.cn/analytics">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/zh/data-and-trends-dark.png">
      <img src="assets/screenshots/zh/data-and-trends.png" alt="数据与趋势页面，可进入总体统计、月度观察、趋势分析和关系图谱" width="100%">
    </picture>
  </a>
</p>

## <img src="assets/brand/research.svg" alt="" width="26" height="26" align="middle"> 数据来源与分析方法

主要资料来源是 [1c7/chinese-independent-developer](https://github.com/1c7/chinese-independent-developer) 社区名录。CID Insights 在名录基础上，结合项目官网、产品文档及公开代码开展独立研究。感谢名录维护者、贡献者及分享作品的开发者。CID Insights 与上游名录没有隶属或官方合作关系。

1. **资料整理**　程序提取开发者、项目名称、简介、链接、状态和收录日期，统一记录格式并合并重复条目。
2. **项目研究**　大语言模型辅助阅读公开资料，按统一分类体系整理产品和技术特征。分析区分直接证据与推断，资料不足的项目属性保留为未知。
3. **统计计算**　程序按明确的样本范围计算项目数量、占比、特征交集和跨期变化。例如，[开源且有商业化记录的项目](https://cidinsight.cn/projects?openSource=yes&monetization=commercial)构成一个可单独研究的样本，便于比较同类软件的收费方式。
4. **报告编制**　大语言模型依据程序生成的统计结果和代表案例辅助撰写分析报告。程序校验报告中的指标引用与对应统计结果。

**研究范围**　统计结果描述社区名录收录的项目。收录数量与占比不能直接用于估算市场份额、用户规模或实际收入。

<details>
<summary><strong>时间、分母与未知项的处理</strong></summary>

- **时间**　项目按进入名录的日期归入相应时段。收录日期可能晚于产品发布日期。
- **分母**　各项占比以对应图表标明的样本范围为准。一个项目可以具有多项技术或功能标签，因此各标签占比之和可能超过 100%。
- **未知项**　未找到公开代码或收费说明时，相应属性保留为未知，不能据此判定项目闭源或免费。

</details>

---

### 项目维护与仓库范围

本仓库为 CID Insights 的官方公开仓库，提供项目介绍、研究方法说明和网站界面截图。项目资料、交互式图表和研究报告持续更新于 [cidinsight.cn](https://cidinsight.cn/)。

CID Insights 由 [石心（Perrin Yong）](https://perrinyong.com/profile/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_profile) 独立开发与维护 · [石心的博客](https://perrinyong.com/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_blog) · [GitHub](https://github.com/PerrinYong) · [关于本站](https://cidinsight.cn/about)

<sub>本仓库不包含生产系统源代码或完整数据集，也未授予其使用许可。除第三方内容外，保留所有权利。</sub>
