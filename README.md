# Hover Design

一个基于 [super-hover](https://github.com/danielpetho/super-hover) 的逐帧悬停命中检测演示。

原生 CSS 的 `:hover` 只在鼠标移动时更新——鼠标不动、列表滚动时高亮会卡住。
本项目用 `requestAnimationFrame` + `elementFromPoint` 每帧重做命中检测，
让高亮在滚动时也能持续跟随指针。

## 技术栈

- Vite 8 + React 19 + TypeScript 5
- Tailwind CSS v4（`@tailwindcss/vite`，零配置）
- 核心库：`super-hover`（React 适配器 `super-hover/react`）

## 快速开始

```bash
npm install      # 安装依赖
npm run dev      # 开发服务器 http://localhost:5173
npm run build    # 类型检查 + 生产构建
npm run preview  # 预览生产构建
```

## 怎么玩

把鼠标停在专辑列表上别动，滚动列表——高亮项会跟着指针实时切换，
右侧面板同步显示当前激活项与指针坐标。
