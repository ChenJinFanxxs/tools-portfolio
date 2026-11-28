# 工具作品集

基于 React 18 与 Vite 的前端工具作品集，包含 Noir 视觉界面和二维码生成组件。

## 本地运行

```bash
npm ci
npm run dev
```

## 构建与预览

```bash
npm run build
npm run preview
```

构建结果位于 `dist/`。当前 Vite 配置的部署基础路径为 `/tools-portfolio/`；若修改仓库名称或部署目录，需要同步调整 `vite.config.js` 中的 `base`。

## 目录

- `src/App.jsx`：应用入口，加载 Noir 界面。
- `src/components/`：页面与工具组件，包括二维码生成器。
- `.github/`：GitHub 工作流配置。
- `vite.config.js`：开发与构建配置。

## 项目导航

其他项目见[账号项目清单](https://github.com/ChenJinFanxxs/ChenJinFanxxs.github.io#项目导航)。
