# 中国地图 Web 应用

基于 Vite + Vue 3 + ECharts 的中国地图可视化应用。

## 功能特性

- 🗺️ 交互式中国地图展示
- 🎨 美观的现代化 UI 设计
- 📱 响应式布局，支持不同屏幕尺寸
- 🔍 地图缩放和拖拽功能
- 💡 悬停显示地区信息

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

应用将在 `http://localhost:3000` 启动

### 构建生产版本

```bash
npm run build
```

### 预览生产构建

```bash
npm run preview
```

## 技术栈

- **Vite** - 快速的前端构建工具
- **Vue 3** - 渐进式 JavaScript 框架
- **ECharts** - 强大的数据可视化库

## 项目结构

```
.
├── index.html          # HTML 入口文件
├── vite.config.js     # Vite 配置文件
├── package.json       # 项目依赖配置
├── src/
│   ├── main.js        # 应用入口
│   ├── App.vue        # 主应用组件
│   └── style.css      # 全局样式
└── README.md          # 项目说明
```

## 使用说明

1. 安装依赖后运行 `npm run dev`
2. 浏览器会自动打开应用
3. 可以在地图上进行缩放和拖拽操作
4. 鼠标悬停在省份上可查看详细信息

## 自定义数据

你可以在 `src/App.vue` 中的 `generateRandomData()` 函数中修改数据，或者从 API 获取真实数据。

