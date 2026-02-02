# Daily News Digest - 产品文档

> 自动化 AI/科技新闻日报系统，基于 Claude AI + GitHub Actions + React Admin UI

---

## 产品简介

Daily News Digest 是一套完全运行在 GitHub 上的自动化新闻日报系统。每天定时从 50+ 个 RSS 源抓取 AI/科技新闻，通过 Claude AI 筛选、分类和摘要，生成精美的 HTML 邮件发送给订阅者。

**核心特点：**
- 无需服务器 — 完全依赖 GitHub Actions + GitHub Pages
- AI 驱动 — Claude 自动筛选相关新闻、去重、排序、生成摘要
- 可审核 — 30 分钟人工审核窗口，支持编辑/删除/添加新闻
- 可视化管理 — React Admin UI 管理所有配置

---

## 文档目录

| 页面 | 内容 |
|---|---|
| [[快速开始]] | 部署和首次配置指南 |
| [[系统架构]] | 整体架构、数据流和技术栈 |
| [[管理后台]] | Admin UI 各页面功能说明 |
| [[新闻抓取]] | RSS 源管理、抓取逻辑、AI 分类 |
| [[邮件发送]] | SMTP 配置、邮件模板、发送流程 |
| [[草稿审核]] | 审核流程、编辑新闻、手动添加 |
| [[定时任务]] | GitHub Actions 工作流详解 |
| [[配置参考]] | settings.json 完整字段说明 |
| [[常见问题]] | FAQ 和故障排查 |

---

## 系统要求

- GitHub 仓库（启用 Actions 和 Pages）
- Anthropic API Key（Claude API）
- QQ 邮箱或其他 SMTP 邮箱（用于发送）
- 现代浏览器（Admin UI）
