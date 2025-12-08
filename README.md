# 🎨 Personal Portfolio Website (Freya Moore Theme)

> 一个基于 Nuxt 3 和 Tailwind CSS 构建的高保真、响应式个人作品集网站模板。具有优雅的滚动动画和现代化的设计风格。

![Project Status](https://img.shields.io/badge/status-active-success.svg)
![Nuxt 3](https://img.shields.io/badge/Nuxt-3.x-00DC82.svg?logo=nuxt.js)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.x-38B2AC.svg?logo=tailwind-css)
![VueUse Motion](https://img.shields.io/badge/Motion-VueUse-orange)

## ✨ 特性 (Features)

- **⚡️ 高性能**: 基于 Nuxt 3 构建，SSR/SSG 支持，加载速度极快。
- **📱 完全响应式**: 完美适配桌面端、平板和移动端设备。
- **🎨 现代设计**: 采用 Dark Navy (`#0B1120`) 和 Beige (`#F5F2E9`) 的高级配色。
- **✨ 交互动画**: 集成 `@vueuse/motion`，实现平滑的滚动显现 (Scroll Reveal) 和悬停效果。
- **🛠 易于定制**: 组件化结构，轻松替换图片、文案和主题配置。

## 📸 预览 (Preview)

*(此处可以放置项目截图，建议将截图放入 public 目录或图床)*

| Hero Section | Services Section |
|:---:|:---:|
| ![Hero](https://images.unsplash.com/photo-1531746020798-e6953c6e8e04?q=80&w=400&auto=format&fit=crop) | ![Services](https://images.unsplash.com/photo-1551836022-d5d88e9218df?q=80&w=400&auto=format&fit=crop) |

## 🚀 快速开始 (Getting Started)

### 前置要求

确保您的环境中安装了 [Node.js](https://nodejs.org/) (推荐 v18+)。

### 安装

1. 克隆仓库或下载源码：
   ```bash
   git clone <your-repo-url>
   cd portfolio-vue-nuxt
   ```

2. 安装依赖：
   ```bash
   npm install
   ```

### 开发模式

启动本地开发服务器：

```bash
npm run dev
```

访问 [http://localhost:3000](http://localhost:3000) 查看效果。

### 构建部署

构建生产环境代码：

```bash
npm run build
```

生成静态站点 (用于部署到 GitHub Pages / Netlify 等)：

```bash
npm run generate
```

## 📂 项目结构 (Project Structure)

```text
.
├── assets/
│   └── css/           # 全局样式 (Tailwind 引入)
├── components/        # 页面组件 (功能板块)
│   ├── HeroSection.vue
│   ├── AboutSection.vue
│   ├── ServicesSection.vue
│   ├── TestimonialsSection.vue
│   └── ContactSection.vue
├── pages/             # 页面路由
│   └── index.vue      # 主页
├── public/            # 静态资源 (favicon, robots.txt)
├── nuxt.config.ts     # Nuxt 配置文件
└── tailwind.config.js # Tailwind 配置文件
```

## 🔧 定制指南 (Customization)

### 1. 替换图片

您可以在 `components/` 目录下的对应 `.vue` 文件中修改图片链接。

- **在线图片**: 直接替换 `src` 属性中的 URL。
- **本地图片**: 将图片放入 `public/images/` 目录，然后使用 `/images/filename.jpg` 引用。

### 2. 修改配色

在 `tailwind.config.js` 中修改自定义颜色变量：

```javascript
theme: {
  extend: {
    colors: {
      'dark-navy': '#0B1120', // 修改深色背景
      'beige': '#F5F2E9',     // 修改浅色背景
    },
  },
}
```

### 3. 修改字体

项目默认使用 Google Fonts (Playfair Display 和 Lato)。如果需要更换，请修改 `assets/css/main.css` 中的 `@import` 和 `tailwind.config.js` 中的 `fontFamily` 配置。

## 📦 部署 (Deployment)

本项目可以轻松部署到 Vercel、Netlify 或任何支持 Node.js/静态托管的平台。

**Vercel (推荐)**:
1. 安装 Vercel CLI: `npm i -g vercel`
2. 运行命令: `vercel`

## 📄 许可证 (License)

[MIT](./LICENSE) License © 2025

