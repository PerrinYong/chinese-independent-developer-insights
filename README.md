# 中国独立开发者洞察

**简体中文** · [English](./README.en.md)

**动手做产品之前，先看看同行解决了什么，又把哪一步留给了用户。**

CID Insights 是一个面向独立开发者和产品团队的研究网站。这里汇集了中国独立开发者公开分享的作品。你可以按需求找同类产品，比较使用流程、技术选择和收费方式，跟踪不同领域的新动向。

**[进入网站](https://cidinsight.cn/)** · [项目库](https://cidinsight.cn/projects) · [数据与趋势](https://cidinsight.cn/analytics) · [分析报告](https://cidinsight.cn/reports)

[![CID Insights 首页，在搜索框输入 PDF，也可以从同类项目、数据与趋势或分析报告开始探索](assets/screenshots/zh/home.png)](https://cidinsight.cn/)

## 同样做 PDF，谁才是你的同行？

[在项目库里搜 PDF](https://cidinsight.cn/projects?q=PDF)，可以按目标用户、任务和产品形态缩小范围。试着比较其中两款都在浏览器里处理文件的工具。

- 跨境卖家打开 **[CrossTool](https://cidinsight.cn/projects/project-972397c06a0d1fbe9201)**，把一批商品图片合成一份 PDF，准备发给客户。
- 合同审阅者打开 **[PdfCompare](https://cidinsight.cn/projects/project-57644837e205f70de35d)**，对照两份 PDF，核对条款、金额，甚至印章的位置。

**一份 PDF 是卖家的交付成果，却是审阅者的工作起点。** 判断两款产品会不会互相替代，可以先看用户带着什么来、要带着什么走。

[![PdfCompare 项目详情，展示合同核对场景、文字标红与图像叠加的做法，以及技术实现和来源入口](assets/screenshots/zh/pdfcompare.png)](https://cidinsight.cn/projects/project-57644837e205f70de35d)

如果你想做合同审阅工具，值得留意 PdfCompare 为什么做了两种比对。金额改了，文字标红能让人一眼看见。印章挪了，叠加两页图像更容易发现。

再打开[本地优先的网页工具](https://cidinsight.cn/projects?form=web&delivery=local_first)，看看其他领域的开发者怎样处理用户不愿上传的文件。下一次聊需求时，可以从一份真实的合同问起。

> 上次收到一份不能上传到外部网站的合同，你是怎么核对两个版本的？哪一步最怕漏看？

## 还有哪些做法值得借鉴？

[![数据与趋势页面，可进入总体统计、月度观察、趋势分析和关系图谱](assets/screenshots/zh/data-and-trends.png)](https://cidinsight.cn/analytics)

| 研究问题 | 可以从这里开始 |
| --- | --- |
| 同一群用户还有哪些事要做？ | 在[关系图谱](https://cidinsight.cn/analytics/relationships)里交叉查看目标用户和任务，再找具体案例。比如创作者除了生成内容，还要编辑、校对和交付。 |
| 开源项目靠什么收费？ | 筛选[有商业化记录的开源项目](https://cidinsight.cn/projects?openSource=yes&monetization=commercial)，核对哪些功能可以自己部署，托管、用量或服务如何收费。 |
| 最近某类工具变多了吗？ | 从[月度观察](https://cidinsight.cn/analytics/monthly)查看新增项目，再用[趋势分析](https://cidinsight.cn/analytics/trends)对比不同时期的数量和占比。一类工具可能数量增加，占比却下降。 |
| 一篇报告的结论依据是什么？ | 在[分析报告](https://cidinsight.cn/reports)里找代表项目，回到[图表目录](https://cidinsight.cn/analytics/research/charts)查看统计范围、样本量和明细。 |

## 从公开资料到分析报告

项目线索主要来自 [1c7/chinese-independent-developer](https://github.com/1c7/chinese-independent-developer)。感谢名录维护者、贡献者和分享作品的开发者。CID Insights 独立开展研究，与上游名录没有隶属或官方合作关系。

1. **整理名录。** 程序提取开发者、项目简介、链接、状态和收录日期，统一格式并合并重复记录。
2. **研究每个项目。** AI 辅助阅读项目介绍、官网、文档和公开代码。产品分析关注谁在用、怎么用、哪些功能收费。技术分析关注在哪里运行、用了哪些技术、AI 在哪一步发挥作用。分析区分公开事实和推断，资料不足的地方保留为未知。
3. **比较一组项目。** 程序按统一口径计算数量、占比和不同特征的交集，再比较各期新收录的项目。AI 结合这些统计结果和代表案例解释变化，读者可以沿着项目链接核对原始资料。

**读图时，先看时间和分母。** 收录日期记录项目何时进入社区名录，可能晚于上线日期。图表中的占比只描述收录样本。项目变多，不能直接推断用户需求增长。公开的收费方案也无法说明实际收入。

**[去项目库，搜一个你正在考虑的方向 →](https://cidinsight.cn/projects)**

---

由 [石心（Perrin Yong）](https://perrinyong.com/profile/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_profile) 独立开发与维护 · [石心的博客](https://perrinyong.com/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_blog) · [GitHub](https://github.com/PerrinYong) · [关于本站](https://cidinsight.cn/about)

本仓库用于介绍网站及其研究方法，未开放生产代码或完整数据的使用许可。除第三方内容外，保留所有权利。
