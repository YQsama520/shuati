# 刷题总站 · shuati

> 多科目刷题平台：11 个独立科目站、4,309 道题，纯前端静态站点，打开即用。

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-online-4c5fd7?style=flat-square&logo=githubpages&logoColor=white)](https://yqsama520.github.io/shuati/)
[![HTML / CSS / JS](https://img.shields.io/badge/HTML-CSS%20%2F%20JavaScript-e34f26?style=flat-square&logo=html5&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square)](LICENSE)

**在线体验：<https://yqsama520.github.io/shuati/>**

## 简介

shuati 是一个多科目刷题平台，包含 1 个总站和 11 个科目子站，共 4,309 道题。全部页面为单文件纯静态 HTML，不依赖框架、后端或构建工具；每个科目独立页面、独立进度，适配手机与桌面，支持夜间模式。

## 功能特性

- **多科目独立站点**：总站统一入口，按 25 级 / 24 级分区；每个子站只保留本科目内容，子站之间无互跳。24 级子站带「← 更多科目」返回按钮，25 级外科 / 妇产科 / 内科不设返回按钮。
- **完整刷题流程**：题型筛选（病例题 / 否定题 / 最值题 / 首选题 / 概念记忆题）、章节或分类选择、抽 10 / 50 / 100 题、重做本组、重置抽题记录、上一题 / 下一题、键盘作答。
- **错题与收藏**：答错自动进入错题集，答对自动移出；支持收藏、错题打乱、清空与移出。
- **规则分类筛选**：内科规则页支持按「板块（血液泌尿 / 消化 / 呼吸 / 循环）× 题型（病例 / 否定 / 最值 / 首选 / 概念）」两组按钮交叉筛选，按钮显示各自条数，筛选后可继续展开题目与选项。
- **规则速查**：内置规则引擎（题干关键词 → 答案选项），展示命中率并可展开查看对应题目与解析；外科护理站收录 12 章、95 条规律、417 题速记。
- **分类选择**：药理学 8 个科目分类、生物化学 2 个分类、生理学 3 套模拟卷 × 13 个章节。
- **进度独立保存**：每站的答题、错题、收藏、抽题记录保存在 `localStorage` 的独立命名空间；主题设置全站共享。
- **旧记录自动接续**：25 级外科 / 妇产科打开时自动读取旧站记录（`qbank_tool_v2` / `qbank_ob_v2`），按「题干 + 选项 + 答案」映射到新题号并接进新进度；旧键原样保留，已有新记录不覆盖。
- **响应式与夜间模式**：适配 320px 起手机宽度，支持白天 / 黑夜模式。

## 技术亮点

- **零依赖单文件**：样式、脚本、题库数据全部内嵌在单个 HTML 中，无需构建即可部署到任意静态托管平台。
- **单模板多站点**：一套模板 + 题库数据驱动生成 11 个科目站，保证交互与视觉统一。
- **数据清洗与规则重算**：从题库与模拟卷中解析并统一数据格式；按「题干 + 选项 + 正确答案」精确去重、重排连续题号、映射规则题号并重算命中率与覆盖率；全库校验答案有效性。
- **规则引擎校验**：对每条规则在全库题目上做正向预测，验证规则间无冲突、预测结果与标准答案一致。
- **自动化测试**：使用无头浏览器覆盖全部题目与选项（17,355 次真实 DOM 点击）、抽题耗尽、筛选器全量点击、规则页展开、站点间存储隔离与损坏数据容错。

## 站点一览

| 级别 | 科目 | 题量 | 特色 |
| --- | --- | --- | --- |
| 25 级 | [外科](https://yqsama520.github.io/shuati/surgery/) | 494 | 规则速查 28 条 |
| 25 级 | [妇产科](https://yqsama520.github.io/shuati/obgyn/) | 236 | 规则速查 70 条 |
| 25 级 | [内科](https://yqsama520.github.io/shuati/internal-medicine/) | 786 | 四大板块 · 200 条规则 |
| 24 级 | [外科护理](https://yqsama520.github.io/shuati/nursing-surgery/) | 529 | 规律速记 12 章 · 95 条 · 417 题 |
| 24 级 | [传染病护理](https://yqsama520.github.io/shuati/nursing-infectious/) | 453 | 分卷章节 |
| 24 级 | [儿科护理](https://yqsama520.github.io/shuati/nursing-pediatrics/) | 263 | 分卷章节 |
| 24 级 | [急危重症护理](https://yqsama520.github.io/shuati/nursing-emergency/) | 292 | 分卷章节 |
| 24 级 | [药理学](https://yqsama520.github.io/shuati/pharmacology/) | 574 | 8 个分类可选 |
| 24 级 | [生物化学](https://yqsama520.github.io/shuati/biochemistry/) | 432 | 题库 382 + 模拟卷 50 |
| 24 级 | [生理学](https://yqsama520.github.io/shuati/physiology/) | 150 | 3 套卷 + 13 个章节 |
| 24 级 | [健康评估](https://yqsama520.github.io/shuati/health-assessment/) | 100 | 19 个章节 |

合计 11 个子站、4,309 题。

## 目录结构

```
shuati/
├── index.html              # 总站（25 级 / 24 级分区入口）
├── surgery/                # 外科（25 级）
├── obgyn/                  # 妇产科（25 级）
├── internal-medicine/      # 内科（25 级，血液泌尿 / 消化 / 呼吸 / 循环）
├── nursing-surgery/        # 外科护理
├── nursing-infectious/     # 传染病护理
├── nursing-pediatrics/     # 儿科护理
├── nursing-emergency/      # 急危重症护理
├── pharmacology/           # 药理学
├── biochemistry/           # 生物化学
├── physiology/             # 生理学
├── health-assessment/      # 健康评估
├── .nojekyll
├── LICENSE
└── README.md
```

每个子站为单文件 `index.html`，内嵌样式、逻辑与题库数据。

## 本地运行

```bash
git clone https://github.com/YQsama520/shuati.git
cd shuati
python3 -m http.server 8000
# 打开 http://127.0.0.1:8000/
```

> 建议通过本地服务器或线上地址访问；`localStorage` 按域名隔离。

## 数据说明

- 同级重复题按「题干 + 选项集合 + 正确答案内容完全相同」去重，并重排为连续题号、同步重算规则统计。
- 不同分类 / 卷别（如题库与模拟卷、多套模拟卷）之间不互相删题。
- 当前版本聚焦单项选择题与判断题（判断题转为 A 对 / B 错）；填空、名词解释、简答、论述等主观题未包含。
- **25 级内科题库**：原始 806 题，去重 18 题、剔除 2 道题干/选项有缺陷题，收录 786 题；逐题核对答案后更正 3 道原答案有误的题（第 25、37、39 题），补全 1 道 AI 残题题干，1 道简答题改编为单选题；规则 200 条经全库交叉验证，覆盖 220 题、0 冲突、0 误判。
- 题库来源于公开学习资料整理，仅供学习交流使用。

## License

[MIT](LICENSE)
