# AntV L7 气泡图项目

基于 Vue 3 + Vite + AntV L7 的气泡图可视化项目，使用高德地图作为底图。

## 功能特性

- 使用高德地图作为底图
- 基于数据的气泡大小映射
- 基于数据的颜色渐变映射
- 交互式气泡展示

## 安装依赖

```bash
npm install
```

## 配置高德地图 API Key

**重要**：为了避免 `INVALID_USER_DOMAIN` 错误，您需要配置自己的高德地图 API Key。

1. 前往 [高德地图开放平台](https://lbs.amap.com/api/javascript-api/guide/abc/prepare) 申请 API Key
2. 在项目根目录创建 `.env.local` 文件（此文件已被 gitignore，不会提交到仓库）
3. 在 `.env.local` 文件中添加：

```
VITE_AMAP_KEY=your_amap_api_key_here
```

将 `your_amap_api_key_here` 替换为您申请的实际 API Key。

4. 重启开发服务器

## 运行项目

```bash
npm run dev
```

项目将在浏览器中自动打开。

## 构建项目

```bash
npm run build
```

## 技术栈

- Vue 3 - 渐进式 JavaScript 框架
- Vite - 下一代前端构建工具
- AntV L7 - 地理空间数据可视化引擎
- @antv/l7-maps - 地图适配器（高德地图）

## 注意事项

- 如果不配置 API Key，将使用默认的 Demo Token，可能会出现域名验证错误
- 生产环境务必配置自己的 API Key 以确保服务稳定
- 高德地图 API Key 申请地址：https://lbs.amap.com/api/javascript-api/guide/abc/prepare
