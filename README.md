# 张娜丹 · 课程实验作业

👉 访问地址：**https://dan051203000-wq.github.io/**

面向任课老师的课程实验作业汇总页。纯静态 HTML（单文件 `index.html`），不依赖任何外部 CDN。

## 页面内容

- **页头**：学生姓名、页面用途说明、统计（8 项实验 / 全部公开 / Python 为主 / 8 份报告）
- **实验作业列表**：8 项实验，每项含编号、名称、内容简介、技术栈标签、GitHub 仓库链接
- **查看与运行说明**：如何看代码、如何本地复现、实验报告位置
- **页脚**：版权信息

## 汇总的实验（对应 GitHub 公开仓库）

| 编号 | 实验 | 仓库 |
|---|---|---|
| 01 | 本地文档智能审查与摘要 | doc-audit-summary |
| 02 | 用词云读懂「十五五」规划建议 | wordcloud-155-plan |
| 03 | 蒙特卡罗方法估计 π | monte-carlo-circle |
| 04 | 实验二 · 校园一卡通消费数据看板 | exp2-data-dashboard |
| 05 | 爬虫开发实验 | crawler-experiment |
| 06 | Python Vibe Coding · Lab 1 | python-vibe-coding-lab1 |
| 07 | P196 · 数据驱动的自动轨迹绘制 | auto-trace-drawing |
| 08 | P196 · 字符田字格绘制 | tianzige-homework |
| 09 | 科赫雪花的分形绘制 | koch-snowflake |

## 怎么改

| 想改什么 | 找哪里 |
|---|---|
| 页面标题 / 说明 | `<header>` 里的 `<h1>` 和 `.sub` |
| 新增一项实验 | 复制一段 `<article class="item">…</article>`，改编号、标题、描述、标签和链接 |
| 删除一项实验 | 删掉对应的整个 `<article class="item">…</article>` |
| 主题色 | 文件顶部 `:root` 的 `--accent`（默认学术蓝 #2563eb） |
| 统计数字 | `<div class="stats">` 里的数字与说明 |

改完保存，在 GitHub 网页上直接编辑提交，约 1 分钟自动重新发布。

## 本地预览

双击 `index.html` 用浏览器打开即可。

## 技术说明

- 纯 HTML + CSS + 一行原生 JS（年份）
- 系统无衬线字体，不加载外部字体文件，打开快
- 响应式，手机端自动变单列
