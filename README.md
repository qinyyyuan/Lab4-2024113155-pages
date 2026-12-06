# Lab4-2024113155-pages

开源软件开发实践 Lab4 —— GitHub Actions 静态文档 CD 实践。

- 学号：2024113155
- 姓名：秦源
- GitHub：https://github.com/qinyyyuan

## 项目说明

本仓库使用 MkDocs Material 构建个人简历静态站点，通过 `.github/workflows/deploy.yml`
在 push 到 `main` 时自动构建并把 `site/` 部署到 `gh-pages` 分支，由 GitHub Pages 托管。

部署地址：https://qinyyyuan.github.io/Lab4-2024113155-pages/

## 目录结构

```
Lab4-2024113155-pages/
├── .github/workflows/deploy.yml   # 自动部署工作流
├── docs/
│   ├── index.md                   # 主页（简历）
│   ├── research.md                # 科研经历
│   ├── projects.md                # 项目经历
│   └── awards.md                  # 获奖情况
├── mkdocs.yml                     # MkDocs 配置（主题与导航）
└── README.md
```

## 本地预览

```bash
pip install mkdocs-material
mkdocs serve
```
