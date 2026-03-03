# RedDevils Blog

RedDevils 个人博客，使用 Next.js + TypeScript + Tailwind CSS 构建。

## 技术栈

- **Next.js 15** - React 框架
- **TypeScript** - 类型安全
- **Tailwind CSS** - 样式框架
- **gray-matter** - Markdown 解析

## 功能

- 📝 使用 Markdown 编写文章
- 🎨 支持暗黑模式
- 🏷️ 文章标签分类
- 📱 响应式设计

## 开始使用

### 安装依赖

\`\`\`bash
npm install
\`\`\`

### 开发模式

\`\`\`bash
npm run dev
\`\`\`

访问 http://localhost:3000

### 构建生产版本

\`\`\`bash
npm run build
npm start
\`\`\`

## 添加文章

在 `posts/` 目录下创建 Markdown 文件：

\`\`\`markdown
---
title: 文章标题
date: 2026-03-03
excerpt: 文章摘要
tags: [tag1, tag2]
---

文章内容...
\`\`\`

## 部署

### 本地部署

\`\`\`bash
npm run build
npm start
\`\`\`

### 公网访问

开放端口 3000：

\`\`\`bash
# CentOS / RHEL
firewall-cmd --permanent --add-port=3000/tcp
firewall-cmd --reload
\`\`\`

或

\`\`\`bash
# Ubuntu / Debian
ufw allow 3000/tcp
\`\`\`
