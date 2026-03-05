# 电报搜索 · tgsousuo.com

> 免费 Telegram 中文聚合搜索引擎，搜电报群组、频道、机器人，一站搜全。

**在线访问：[tgsousuo.com](https://tgsousuo.com)**

---

## 功能

- **搜索中心** — 聚合极搜、XTEA、搜索大师等主流 Telegram 搜索引擎，输入关键词一键直达
- **发现页** — 中文频道榜单 + 分类浏览，快速发现优质电报资源
- **博客** — Telegram 使用技巧、安全隐私、频道评测等原创中文教程

## 技术栈

- React 18 + TypeScript
- Vite
- React Router v6
- 纯 CSS（无 UI 框架）

## 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产包
npm run build

# 预览构建产物
npm run preview
```

## 目录结构

```
src/
├── pages/
│   ├── Search.tsx      # 搜索首页
│   ├── Discover.tsx    # 发现页
│   ├── Blog.tsx        # 博客列表
│   └── Article.tsx     # 文章详情
├── components/
│   ├── Header.tsx      # 顶部导航
│   └── BottomNav.tsx   # 底部 Tab 栏
└── data/
    └── articles.ts     # 博客文章数据（在此添加新文章）
```

## 添加新文章

编辑 `src/data/articles.ts`，在 `ARTICLES` 数组追加条目，在 `ARTICLE_CONTENT` 追加正文，然后在 `public/sitemap.xml` 加入对应 URL，重新 build 即可。详见文件内注释。

## License

MIT
