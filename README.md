# [中国独立开发者洞察](https://cidinsight.cn/)

**[打开 CID Insights → cidinsight.cn](https://cidinsight.cn/)**

[项目库](https://cidinsight.cn/projects) · [数据与趋势](https://cidinsight.cn/analytics) · [分析报告](https://cidinsight.cn/reports) · [English](#english)

**想做一款产品，先看看谁解决过类似的问题。** 在 CID Insights，你可以按用户、任务和技术查找中国独立开发者的作品，比较不同产品的做法，再从图表和报告里看这些做法有多常见、最近有什么变化。

[![打开项目总览，查看主要领域、AI 在产品中的角色和项目状态](assets/screenshots/overview.png)](https://cidinsight.cn/)

本文和截图使用 **2026 年 9 月 5 日**的名录快照，涵盖 **2,905 个项目、1,736 名开发者**。点击任一截图可打开对应页面，网站更新后数字可能变化。

## 同样做 PDF 工具，用户最在意哪一步？

在[项目库搜索 PDF](https://cidinsight.cn/projects?q=PDF)，这份快照里有 108 个匹配结果。你可以按目标用户、任务、产品形态继续筛选，也可以导出筛选结果。先看两个都强调在浏览器里处理文件的工具。

[![打开项目库的 PDF 搜索结果，按用户、任务和产品形态筛选](assets/screenshots/projects.png)](https://cidinsight.cn/projects?q=PDF)

- **[CrossTool](https://cidinsight.cn/projects/project-972397c06a0d1fbe9201)** 让跨境卖家把商品图片合成 PDF，也能压缩商品视频。一次要处理几十份素材时，少一次上传能省下多少等待？
- **[PdfCompare](https://cidinsight.cn/projects/project-57644837e205f70de35d)** 让审阅者把两版合同并排对照。文字标红能找出改过的金额，图像叠加还能看出印章移了位置。如果合同不能外传，文件在哪里处理就成了选用工具的前提。

[![打开 PdfCompare 项目分析，查看使用场景、实现方式和公开来源](assets/screenshots/project-detail.png)](https://cidinsight.cn/projects/project-57644837e205f70de35d)

想找更多做法，可以换个筛选条件。打开[隐私保护 × 本地优先](https://cidinsight.cn/projects?capability=privacy_protection&delivery=local_first)，能看到 171 个符合这两个条件的项目。进入详情，看看哪些说法来自官网或代码，哪些属于分析推断。产品方对文件处理方式的描述无法替代独立安全审计。

## 带生成功能的项目多了 37 个，为什么占比反而下降？

打开[生成功能的趋势详情](https://cidinsight.cn/analytics/trends/insight-d122b4094fd193a518ea)，把两段时间新收录的项目总数放在一起看。

| 2026 年 | 带生成功能 | 新收录总数 | 占比 |
| --- | ---: | ---: | ---: |
| 3 至 5 月 | 105 | 265 | 39.6% |
| 6 至 8 月 | 142 | 569 | 25.0% |

后面三个月，名录新增的项目总数翻了一倍多。想找同类案例，你有了更多选择。想了解新收录项目的构成，每 100 个项目里带生成功能的却从约 40 个降到了约 25 个。

[![查看两期生成功能占比和代表项目，按未取整数据计算下降了 14.7 个百分点](assets/screenshots/generation.png)](https://cidinsight.cn/analytics/trends/insight-d122b4094fd193a518ea)

还可以用[月度观察](https://cidinsight.cn/analytics/monthly)查哪几个月收录最集中，或从[图表目录](https://cidinsight.cn/analytics/research/charts)按用户、收费方式、技术等主题继续查。引用数字时，记得一起写清比较时段和样本量。

## 自动化工具到底替人做了什么？

[半年趋势报告](https://cidinsight.cn/reports/macro-report-19f935b5fe30896b7ad4#business)显示，同期新收录项目中，带自动化功能的占比从 16.2% 升到 32.3%。一个产品可以同时提供生成和自动化功能，两类占比的变化不能说明它们在互相取代。

[![打开半年趋势报告的业务与商业章节，查看自动化案例、数据依据和其他可能解释](assets/screenshots/automation-report.png)](https://cidinsight.cn/reports/macro-report-19f935b5fe30896b7ad4#business)

拿 8 月收录的 [Vault Keeper](https://cidinsight.cn/projects/project-f04d2a650ce6f500dbc6) 来说，它会定期检查 Obsidian 笔记，把失效链接、孤立笔记和空白页列成报告。**把重复检查交给程序，把如何修改留给使用者。** 如果你正在设计类似工具，可以先找出用户每周都得手动检查一遍的事情。

## 数据从哪里来，结论怎样核对？

感谢 [1c7/chinese-independent-developer](https://github.com/1c7/chinese-independent-developer) 的维护者和贡献者。CID Insights 以这份社区名录为主要资料来源，是独立分析项目，与上游无隶属、授权或官方合作关系。

1. **查项目。** 程序整理名录、合并重复记录。AI 结合可获取的官网、文档和代码，分别梳理用户场景、产品机制、商业模式和技术选择。项目详情保留来源、推断与尚未确认的信息。
2. **看统计。** 程序按统一口径计算数量、占比和跨期差异。图表可以展开查看数据表，也可以查阅[指标定义](https://cidinsight.cn/analytics/research/metric-definitions)。
3. **读报告。** AI 根据已计算的统计结果解释变化。你可以从[分析报告](https://cidinsight.cn/reports)回到数据、代表项目和其他可能解释，判断结论是否适合自己的问题。

时间按项目进入名录的日期计算，可能晚于产品发布。样本只覆盖公开收录的项目，无法据此估算市场规模、付费意愿或盈利情况。

**[去项目库搜一件你最近觉得麻烦的事 →](https://cidinsight.cn/projects)**

## English

**[Open CID Insights](https://cidinsight.cn/)** · [Projects](https://cidinsight.cn/projects) · [Data and trends](https://cidinsight.cn/analytics) · [Reports](https://cidinsight.cn/reports)

Chinese Independent Developer Insights is a Chinese-language research site about products built by independent developers in China. Find tools for a task, compare how they work, and follow a chart back to individual projects and public sources.

- **Explore a design decision.** [Search for PDF tools](https://cidinsight.cn/projects?q=PDF) and compare [CrossTool](https://cidinsight.cn/projects/project-972397c06a0d1fbe9201) with [PdfCompare](https://cidinsight.cn/projects/project-57644837e205f70de35d). Both describe local file processing. A seller preparing product images may care about upload time. A contract reviewer may be unable to upload the document at all.
- **Check a trend.** [Projects with generation features](https://cidinsight.cn/analytics/trends/insight-d122b4094fd193a518ea) rose from 105 of 265 new listings in March–May 2026 to 142 of 569 in June–August. Their share fell from 39.6% to 25.0%. [Read the six-month report](https://cidinsight.cn/reports/macro-report-19f935b5fe30896b7ad4#business) for context and examples.

The September 5, 2026 snapshot covers 2,905 projects and 1,736 developers. Dates track directory entries, which can come after launch. The sample cannot establish market share or profitability. Software computes the statistics. AI assists with project research and interpretation.

Thanks to the maintainers and contributors of [1c7/chinese-independent-developer](https://github.com/1c7/chinese-independent-developer), our primary source. CID Insights is an independent project with no official affiliation with the directory.

## 关于维护者 · Maintainer

CID Insights 由[石心（Perrin Yong）](https://perrinyong.com/profile/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_profile)独立开发和维护。我在博客里分享跨平台软件开发、开发者工具和 AI Agent 系统的实践。

[石心的博客](https://perrinyong.com/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_blog) · [English blog](https://perrinyong.com/en/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_blog_en) · [GitHub @PerrinYong](https://github.com/PerrinYong)

---

本仓库展示产品介绍、截图和精选分析，未开放生产代码或完整数据的使用许可。除第三方内容外，保留所有权利。

This repository shares product previews and selected findings. No license to the production code or full dataset is granted. All rights reserved except for third-party material.
