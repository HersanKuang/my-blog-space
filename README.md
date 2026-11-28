# my-blog-space

基于 Next.js 的个人博客系统，支持 Markdown 文章渲染、分类管理与私有文章。

## 功能特性

- Markdown 文章渲染（marked + shiki 代码高亮 + DOMPurify 安全过滤）
- LRU 缓存 Markdown 转 HTML 结果，优化预获取性能
- 博客分类与私有文章
- 虚拟列表与时间线组件，优化长列表渲染
- Docker 部署支持

## 技术栈

Next.js 14 · React 18 · TypeScript · Ant Design 5 · Tailwind CSS · marked · shiki · lru-cache · SWR · Docker

## 快速开始

环境要求：Node.js >= 20，pnpm >= 9.4

```bash
pnpm install
pnpm dev
```

浏览器打开 http://localhost:3000 查看。

## 构建与部署

```bash
pnpm build
pnpm start   # 生产环境，默认 9090 端口
```
