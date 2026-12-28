<p align="center">
  <a href="https://cidinsight.cn/en/"><img src="assets/brand/mark.svg" width="62" height="62" alt="CID Insights"></a>
</p>

<h1 align="center">Chinese Independent Developer Insights</h1>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

**Chinese Independent Developer Insights (CID Insights)** is a public research platform that documents software and services built by independent developers in China. It examines the people these products serve, the problems they address, and the design, engineering and business decisions behind them.

A common classification system allows independent developers and product teams to compare solutions to the same problem and assess trade-offs in scope, features and technology. Periodic statistics and research reports track changes in the mix of product categories, formats and technologies represented in the directory.

<p align="center">
  <a href="https://cidinsight.cn/en/"><img src="assets/brand/site.svg" width="174" height="40" alt="CID Insights website"></a>
</p>

<p align="center">
  <a href="https://cidinsight.cn/en/projects">Projects</a> &nbsp;·&nbsp;
  <a href="https://cidinsight.cn/en/analytics">Data &amp; trends</a> &nbsp;·&nbsp;
  <a href="https://cidinsight.cn/en/reports">Reports</a>
</p>

<p align="center">
  <a href="https://cidinsight.cn/en/projects?q=PDF">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/en/projects-dark.png">
      <img src="assets/screenshots/en/projects.png" alt="The English project directory with PDF in the search box and filters for category, audience, product format and technology" width="100%">
    </picture>
  </a>
</p>

## <img src="assets/brand/explore.svg" alt="" width="26" height="26" align="middle"> Project directory and profiles

The [project directory](https://cidinsight.cn/en/projects) combines keyword search with filters for product and technical characteristics. Profiles link product needs to implementation choices and cite public sources.

- **Product and business analysis** covers the intended audience, use cases, workflows, outcomes and published pricing.
- **Technical analysis** covers the software stack, runtime environment, data processing, the role of AI and documented implementation constraints.

[PDF tools](https://cidinsight.cn/en/projects?q=PDF) illustrate the distinction between a user task and a technical choice. [CrossTool](https://cidinsight.cn/en/projects/project-972397c06a0d1fbe9201) combines product photos into a PDF. [PdfCompare](https://cidinsight.cn/en/projects/project-57644837e205f70de35d) highlights text changes and overlays pages to identify differences between two PDFs. The tasks differ, but both tools are [local-first web applications](https://cidinsight.cn/en/projects?form=web&delivery=local_first).

<p align="center">
  <a href="https://cidinsight.cn/en/projects/project-57644837e205f70de35d">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/en/pdfcompare-dark.png">
      <img src="assets/screenshots/en/pdfcompare.png" alt="PdfCompare’s profile connects the audience and task to local processing, open-source status and the technology stack" width="100%">
    </picture>
  </a>
</p>

## <img src="assets/brand/compare.svg" alt="" width="26" height="26" align="middle"> Statistics and research reports

[Data & trends](https://cidinsight.cn/en/analytics) brings together findings from individual projects to show the composition of the directory, relationships between project characteristics and changes over time.

| View | Scope |
| --- | --- |
| [Charts](https://cidinsight.cn/en/analytics/research/charts) | Distributions by product category, format and technology, with metric definitions, sample sizes and underlying figures. |
| [Relationships](https://cidinsight.cn/en/analytics/relationships) | Combinations of characteristics within the same projects, such as audience and task, or product category and technology. |
| [Monthly](https://cidinsight.cn/en/analytics/monthly) and [Trends](https://cidinsight.cn/en/analytics/trends) | Counts and shares of new listings across time periods, distinguishing growth in the directory from changes in its composition. |
| [Reports](https://cidinsight.cn/en/reports) | Monthly reviews, trend reports and in-depth studies that interpret the figures and identify the projects and evidence behind each finding. |

<p align="center">
  <a href="https://cidinsight.cn/en/analytics">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/en/data-and-trends-dark.png">
      <img src="assets/screenshots/en/data-and-trends.png" alt="The Data and trends page offers six starting points, including monthly listings, feature combinations and technology coverage" width="100%">
    </picture>
  </a>
</p>

## <img src="assets/brand/research.svg" alt="" width="26" height="26" align="middle"> Sources and methodology

The primary source is the [1c7/chinese-independent-developer](https://github.com/1c7/chinese-independent-developer) community directory. CID Insights supplements its listings with product websites, documentation and public code. The project acknowledges the directory’s maintainers, contributors and participating developers. CID Insights conducts its research independently and has no official affiliation with the directory.

1. **Record preparation.** Software extracts developer and project names, descriptions, links, status and listing dates. It standardizes the records and merges duplicate entries.
2. **Project analysis.** Large language models assist with reviewing public sources and classifying product and technical characteristics. Profiles distinguish direct evidence from inference and retain unknown values where evidence is insufficient.
3. **Statistical analysis.** Software calculates counts, shares, intersections and changes over time for defined groups of projects. For example, [open-source projects with commercial offerings](https://cidinsight.cn/en/projects?openSource=yes&monetization=commercial) form a group for comparing how developers price similar software.
4. **Report preparation.** Language models assist with interpreting the computed statistics alongside representative projects. Automated checks verify metric references against the corresponding statistical results.

**Scope of the findings.** The statistics describe projects in the community directory. Counts and shares alone cannot establish market share, user numbers or revenue.

<details>
<summary><strong>Dates, denominators and missing information</strong></summary>

- **Dates.** Time periods reflect when projects entered the directory. A product may have launched earlier.
- **Denominators.** Each chart identifies the sample used for its percentages. Projects can have multiple technology or feature tags, so the corresponding shares can add up to more than 100%.
- **Unknown values.** Missing source code or pricing information does not establish that a product is closed source or free.

</details>

---

### Maintenance and repository scope

This is the official public repository for CID Insights. It contains the project overview, research methodology and screenshots of the website. The [CID Insights website](https://cidinsight.cn/en/) hosts the project directory, interactive charts and research reports.

CID Insights is built and maintained by [Perrin Yong](https://perrinyong.com/profile/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_profile) · [Blog](https://perrinyong.com/en/?utm_source=github&utm_medium=referral&utm_campaign=cid_insights&utm_content=readme_blog_en) · [GitHub](https://github.com/PerrinYong) · [About CID Insights](https://cidinsight.cn/en/about)

<sub>This repository contains neither the production source code nor the full dataset. No license to either is granted. All rights reserved except for third-party material.</sub>
