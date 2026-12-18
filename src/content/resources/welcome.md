---
title: "推荐学习资源投稿指南"
description: "这个板块收什么、怎么投，以及一篇好的资源推荐应该写清楚哪些事。"
publishDate: "2026-10-22"
tags: ["公告", "投稿指南"]
author: "联合公社技术小组"
draft: false
pinned: true
---
## 这个板块收什么

你用过、觉得值得推荐给别人的东西：

- 网站、文档站（MDN、GitHub Skills 这类）
- 书，包括实体书和电子书
- 视频课程、公开课
- 工具、软件、插件
- 线下资源（图书馆、课程、讲座）

**不限于能点开的链接** —— 实体书、线下讲座都没法跳转，照样可以推荐。这正是这个板块用文章而不是链接列表的原因。

## 怎么投

在 `src/content/resources/` 下新建一个 `.md` 文件，**文件名就是网址**：

```
src/content/resources/pro-git.md
        ↓
https://lianhegongshe.cn/content/cs/resources/pro-git/
```

文件名用英文小写加短横线，别用中文和空格。

## 开头的 frontmatter

```markdown
---
title: Pro Git —— 唯一的 Git 官方书
description: 免费在线阅读，从基础命令到内部原理都有。
publishDate: 2026-10-22
tags: [工具, 书籍]
author: 你的名字
link: https://git-scm.com/book/zh/v2
pinned: false
---

正文从这里开始……
```

### 字段说明

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `title` | ✅ | 资源名称，可以带上你的评价，如「《算法（第 4 版）》—— 适合啃的第一本算法书」 |
| `description` | ✅ | 一句话说明这是什么，列表页显示 |
| `publishDate` | ✅ | **必须 `年-月-日` 格式**，用来排序 |
| `tags` | ❌ | 数组，如 `[算法, 书籍]`。列表页可按它筛选 |
| `author` | ❌ | 署名，不写就不显示 |
| `link` | ❌ | 外部链接。**实体书、线下资源请直接删掉这行**，不要瞎填 |
| `pinned` | ❌ | 填 `true` 会置顶 |
| `draft` | ❌ | 填 `true` 变草稿 |

## 提交

```bash
git add src/content/resources/你的文件名.md
git commit -m "docs: 新增资源推荐：xxx"
```

推到 `main` 后 GitHub Actions 会自动构建部署。

或者：由主页的菜单栏进入**管理后台**，选择「内容后台」进入，在其中编辑文章并点击发布，几分钟后文章可见
