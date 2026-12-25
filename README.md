# 极光工坊 — 纵横前端工具聚合站

> 暗黑极简光影风格的前端开发与设计工具导航页，纯静态单文件架构，零后端依赖。  
> **作者：sxk**

## 核心特性

- **动态氛围背景**：内置原生 Canvas 2D 引擎，支持「极光流体 / 星尘连线 / 声波网格」三种背景与「极光紫 / 赛博青 / 冷冽银」三套配色实时切换。
- **精选前端工具库**：收录动效组件、界面与图标、框架与部署、设计灵感四大类共 16 款高频前端工具，支持查看详情、复制网址、直达官网与本地收藏夹。
- **快捷模糊搜索**：支持顶部按钮或键盘快捷键 `⌘K` / `Ctrl+K` 随时检索工具或切换氛围。
- **极致轻量部署**：单文件 `index.html` 约 30 KB，无需打包构建，可直接托管于 GitHub Pages、Cloudflare Pages、Nginx 或 Caddy。

## 本地预览

直接用浏览器打开 `index.html`，或在项目根目录运行任意轻量静态服务：

```bash
python3 -m http.server 8080
```

## 推送到 GitHub 并开启 Pages

```bash
git init
git add .
git commit -m "feat: 初始化极光工坊前端工具聚合站"
git branch -M main
git remote add origin <你的仓库地址>
git push -u origin main
```

推送后在 GitHub 仓库的 **Settings -> Pages** 中选择 `main` 分支根目录即可自动上线。

## 开源协议

MIT License © 2026 sxk
