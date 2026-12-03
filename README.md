# 个人学术主页

使用 [Academic Pages](https://github.com/academicpages/academicpages.github.io) 的 Jekyll 模板构建，采用 [MIT 许可证](LICENSE)。

## 更新个人内容

| 内容 | 文件或目录 |
| --- | --- |
| 姓名、简介、单位、邮箱、头像和学术账号 | `_config.yml` |
| 首页自我介绍与研究方向 | `_pages/about.md` |
| 教育与研究经历 | `_pages/cv.md` |
| 论文 | `_publications/` |
| 研究项目 | `_portfolio/` |
| 学术报告与教学 | `_talks/` 与 `_teaching/` |
| 导航栏 | `_data/navigation.yml` |

将头像放在 `images/` 中，然后把 `author.avatar` 改成文件名。简历 PDF 可放入 `files/`，并在 `_config.yml` 中设置 `author.cv: "/files/cv.pdf"`。

论文等栏目每条使用一个 Markdown 文件。以下是 `_publications/` 下的元数据格式，添加真实论文时请替换标题、日期与期刊信息。

```yaml
---
title: "论文标题"
collection: publications
category: manuscripts
date: 2026-01-01
venue: "期刊名称"
paperurl: "https://doi.org/你的论文DOI"
---
```

会议论文使用 `category: conferences`，著作使用 `category: books`。

## 本地预览

安装 Ruby（含 Bundler）和 Node.js 后，在项目目录运行：

```sh
bundle install
npm install
npm run build:js
bundle exec jekyll serve
```

打开 [http://localhost:4000](http://localhost:4000)。

## GitHub Pages

个人站点仓库名为 `<GitHub 用户名>.github.io`。在仓库的 **Settings → Pages** 中将 **Source** 设为 **GitHub Actions**。默认分支的提交会触发 `.github/workflows/jekyll.yml`。首次启用 Pages 后，也可在 **Actions** 中手动运行工作流。

[GitHub Pages 发布源配置](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
