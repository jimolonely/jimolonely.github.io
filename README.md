# jimolonely.github.io

基于 [Hugo](https://gohugo.io/) 的个人博客，使用 [ananke](https://github.com/theNewDynamic/gohugo-theme-ananke) 主题（git submodule 引入），中文内容位于 `content/zh`，推送到 `master` 后由 GitHub Actions 自动构建并发布到 GitHub Pages。

## 环境准备

1. 安装 Hugo extended 版本（主题依赖 SCSS，必须用 extended）：

   ```bash
   # macOS
   brew install hugo

   # Linux (snap)
   snap install hugo

   # 或从官网下载二进制
   # https://github.com/gohugoio/hugo/releases
   ```

2. 克隆时带 submodule（主题在 `themes/ananke`，是独立仓库，不拉下来构建会报错）：

   ```bash
   git clone --recurse-submodules https://github.com/jimolonely/jimolonely.github.io.git

   # 已克隆过的补拉 submodule
   git submodule update --init --recursive
   ```

## 本地调试

```bash
hugo server -D
```

- 默认地址 <http://localhost:1313/>
- `-D` 表示包含草稿（front matter 里 `draft: true` 的文章）
- 改配置、文章、模板都会热更新，浏览器自动刷新

## 构建

```bash
hugo --minify
```

产物输出到 `public/`（已 gitignore），可直接扔到任意静态服务器上预览。

## 写新文章

```bash
hugo new zh/tech/my-post.md
```

目录即分类：`content/zh` 下目前有 `tech`、`life`、`read`、`ksa`，把文件放进对应目录即可。

## 部署

无需手动操作：push 到 `master` 会触发 [.github/workflows/gh-pages.yml](.github/workflows/gh-pages.yml)，自动执行 `hugo --minify` 并把 `public/` 发布到 `gh-pages` 分支，GitHub Pages 指向该分支。

## 目录结构

```
├── config.toml        # Hugo 配置（站点标题、语言、主题参数等）
├── content/zh/        # 中文文章（tech / life / read / ksa）
├── layouts/           # 覆盖主题的自定义模板
├── static/            # 静态资源（原样拷贝）
├── themes/ananke/     # 主题（git submodule，勿直接改动）
└── .github/workflows/ # CI 部署配置
```
