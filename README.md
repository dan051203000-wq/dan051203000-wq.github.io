# 课程实验作业

👉 https://dan051203000-wq.github.io/

纯静态页面（单文件 `index.html`），无外部依赖。

## 内容

- 9 项实验，每项含编号、简介、技术栈、GitHub 仓库链接
- 运行说明

## 修改

| 改什么 | 位置 |
|---|---|
| 页头统计 | `.figures` 里的 `.fig` |
| 新增实验 | 复制一段 `<article class="row">…</article>`，改编号、标题、描述、`.meta` 里的 `<span>` 与链接 |
| 删除实验 | 删掉对应的 `<article class="row">…</article>` |
| 主题色 | `:root` 的 `--accent`（默认赭红 #9c3b26） |
| 纸色 / 字号 | `:root` 的 `--paper`、`--ink`、`--rule` 与 `body` 的 `font-size` |

样式是编辑排版风格：宋体标题、大号斜体编号、1px 细分割线的行式列表，无卡片、无阴影。

## 预览

双击 `index.html`。`design-samples/compare.png` 里是当初比对过的三套方向（A 已采用）。
