# myy1966.github.io

基于 [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) 的个人主页与技术博客。

## 🚀 快速开始

### 前置要求
- Python 3.10+
- pip 或 conda

### 安装和配置

1. **克隆仓库**
   ```bash
   git clone https://github.com/myy1966/myy1966.github.io.git
   cd myy1966.github.io
   ```

2. **安装依赖**
   ```bash
   pip install -r requirements.txt
   ```

3. **本地预览**
   ```bash
   mkdocs serve
   ```
   然后在浏览器中访问 `http://localhost:8000`

## 📁 项目结构

```
myy1966.github.io/
├── mkdocs.yml              # MkDocs 配置文件
├── requirements.txt        # Python 依赖
├── .gitignore              # Git 忽略文件
├── README.md               # 项目说明
├── docs/                   # 文档目录
│   ├── index.md            # 首页
│   ├── about.md            # 关于页面
│   ├── projects.md         # 项目页面
│   ├── 404.md              # 自定义 404 页面
│   ├── robots.txt          # SEO 爬虫规则
│   └── blog/               # 博客目录
│       ├── index.md        # 博客首页
│       └── posts/          # 博客文章
│           └── *.md
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Actions 自动部署
```

## ✏️ 编写内容

### 添加新页面

1. 在 `docs/` 目录下创建 `.md` 文件
2. 在 `mkdocs.yml` 的 `nav` 部分添加导航链接

### 添加博客文章

在 `docs/blog/posts/` 下创建 `.md` 文件，需包含 frontmatter：

```yaml
---
date: 2026-01-01
categories:
  - 分类名
---

# 文章标题

摘要内容...

<!-- more -->

正文内容...
```

## 🚢 部署

### 自动部署（推荐）

每次推送到 `main` 分支时，GitHub Actions 自动构建并部署到 GitHub Pages。

**首次配置：**
1. 在 GitHub 仓库 Settings → Pages
2. Source 选择 **Deploy from a branch**
3. Branch 选择 `gh-pages` / `/ (root)`

### 手动部署

```bash
mkdocs gh-deploy
```

## 📚 参考资源

- [MkDocs 官方文档](https://www.mkdocs.org/)
- [Material 主题文档](https://squidfunk.github.io/mkdocs-material/)

## 📝 许可证

- **代码和配置文件**（`mkdocs.yml`、`deploy.yml` 等）：[MIT License](LICENSE)
- **文章和文档内容**（`docs/` 目录下的 `.md` 文件）：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
