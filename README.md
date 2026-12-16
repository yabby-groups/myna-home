# Myna Home

Myna 的静态首页，用于介绍 AI 智能体工作空间，并提供中英文产品展示。

页面展示智能体任务执行示例、运行环境、应用场景。

## 技术栈

- 单文件 HTML、CSS 和原生 JavaScript
- Huabot CDN 提供样式和图像资源

本仓库不包含构建步骤、包管理清单或后端服务。

## 本地预览

项目可以直接在浏览器中打开 `index.html`。如需通过本地 HTTP 服务预览，在仓库根目录执行：

```sh
python3 -m http.server 8080
```

然后访问 [http://localhost:8080](http://localhost:8080)。

页面依赖 Huabot CDN 提供样式和图像。任务演示在浏览器中运行。

## 页面能力

- 中英文切换与明暗主题，偏好保存在浏览器 `localStorage`
- 可交互的任务演示与应用场景切换

## 目录

```text
.
├── index.html   # 页面结构、样式和交互逻辑
├── LICENSE      # MIT License
└── README.md
```

## License

本项目采用 [MIT License](LICENSE)。
