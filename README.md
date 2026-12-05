# Vian Cao 的技术主页

使用 [Academic Pages](https://github.com/academicpages/academicpages.github.io) 的 Jekyll 模板构建，采用 [MIT 许可证](LICENSE)。

## 更新个人内容

| 内容 | 文件或目录 |
| --- | --- |
| 姓名、头像、邮箱及英文侧栏 | `_config.yml` |
| 中文侧栏、界面文字和实习岗位 | `_data/locales.yml` |
| 中英文首页正文 | `_pages/about.md`、`_pages/zh/about.md` |
| 教育背景、成绩与奖项 | `_data/education.yml` |
| 技术博客文章 | `_posts/` |
| 导航栏 | `_data/navigation.yml` |

将头像放在 `images/` 中，然后把 `author.avatar` 改成文件名。

在 `_posts/` 中新增 `YYYY-MM-DD-article-slug.md` 即可发布博文。将日期和文件名替换为文章的实际发布日期和英文短名。
博文默认进入英文 Blog。中文博文在文件开头添加 `lang: zh-CN`，它会进入中文版的 Blog。双语文章可以用 `alternate` 填写另一语言版本的站内路径。

```markdown
---
title: "文章标题"
---

文章正文写在这里。
```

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
