# Steven (`stevengongqwe-code`)

独立产品构建者与软件工程师，专注 **端侧本地优先 Web 应用**、**AI Agent 工作流调度与安全边界**、**互动产品设计** 与 **原生 HTML5 独立游戏开发**。

---

## 核心方向与代表项目

### 1. NOVIP · 大学生免费工具箱（产品设计 & 端侧工程）
- **[novip-open](https://github.com/stevengongqwe-code/novip-open)**（`React` / `TypeScript` / `Vite`｜[在线站点](https://novip.site)）
  - 面向大学生的免费、免登录、无下载水印在线工具箱（源码快照注册 **74 个工具入口**：PDF 合并拆分压缩、证件照裁剪与体检、纯端侧 OCR、手写模拟、课程表与 ICS 导出、论文排版检查及校园计算器）。
  - **工程实践**：基于 `pdfjs-dist`、`pdf-lib`、`tesseract.js`、`xlsx` 等端侧引擎尽量在浏览器本地处理文件；配套可选 EdgeOne 边缘 AI 代理（严格域名校验 + IP 限流）与受限资源的 LibreOffice 容器化保真后端，以及 1300+ 单元测试、SEO 预渲染门禁与 Gitleaks 密钥扫描 CI。

### 2. AI Agent 调度与安全边界
- **[sg-okx-bridge](https://github.com/stevengongqwe-code/sg-okx-bridge)**（`Node.js 22` / `Model Context Protocol` / `Zod`）
  - 从私有 OKX MCP 桥导出的本地只读安全预览：仅绑定 `127.0.0.1`、随机 Bearer Token 鉴权、拒绝跨源浏览器请求、默认完全离线，在 MCP 处理层与 CLI 白名单层双重强制禁用所有交易写入接口，并保留纯函数风控预检（`risk.mjs` / `order-mode.mjs` / `decimal.mjs`）与 51 项安全/风控单测。
- **[zhihu-operations-skill](https://github.com/stevengongqwe-code/zhihu-operations-skill)**（`Agent Skill` / `Markdown` / `CI Lint`）
  - 将可复现的浏览与内容发布流程封装为可控的 AI Agent 操作规程（含人工审批门、发布后回读核验、编辑器假保存避坑方案与验证码/安全警告立即移交人类的停止边界）。

### 3. 互动产品设计与原生独立游戏开发
- **[graybird-space](https://github.com/stevengongqwe-code/graybird-space)**（`Vanilla JS` / `HTML5` / `中英日多语言`｜[在线访问](https://graybird.space)）
  - 原创角色 **Graybird** 的地球观测站与互动宇宙：无框架原生静态架构，集成多语言首页、叙事档案与多款浏览器小游戏，配合标准库自动化测试与全站链接/锚点校验。
- **[lidong-snow-gift-preview](https://github.com/stevengongqwe-code/lidong-snow-gift-preview)**（`React 18` / `TypeScript` / `Canvas 2D` / `Web Audio`｜[在线预览](https://stevengongqwe-code.github.io/lidong-snow-gift-preview/)）
  - 移动端优先的双模式互动祝福 H5：15 秒粒子爱心与字海叙事、Web Audio API 实时合成八音盒，以及 URL 参数严格过滤与 XSS 防护。
- **[stevengongqwe-code.github.io](https://github.com/stevengongqwe-code/stevengongqwe-code.github.io)** — **《蛇变 MUTASNAKE》**（[在线试玩](https://stevengongqwe-code.github.io/)）：零外部依赖的单文件策略肉鸽贪吃蛇小游戏（20 种基因构筑、3 区域 9 关卡）。
- **[echo-game](https://github.com/stevengongqwe-code/echo-game)** — **《ECHO · 回响》**（[在线试玩](https://stevengongqwe-code.github.io/echo-game/)）：基于原生 WebGL、Canvas 2D HUD 与程序化 Web Audio 合成的单文件交互探索游戏。
- **[wwyj-playtest](https://github.com/stevengongqwe-code/wwyj-playtest)** — **《万物有价 · 永夜审判庭》**（[在线试玩](https://stevengongqwe-code.github.io/wwyj-playtest/)）：浏览器试玩构建产物展示。

---

## 技术栈与工程习惯

- **前端与端侧引擎**：`TypeScript`、`React`、`Vite`、`Canvas 2D`、`WebGL`、`Web Audio API`、`pdfjs-dist` / `pdf-lib` / `Tesseract.js`
- **Agent 与服务端**：`Node.js`、`Python`、`Model Context Protocol (MCP)`、`FastAPI`、Edge Functions
- **质量与安全门禁**：自动化单测（Node `--test` / Python `unittest`）、GitHub Actions CI、Gitleaks 敏感信息扫描、Fail-Closed 权限设计

> **版权说明**：`novip-open`、`sg-okx-bridge`、`zhihu-operations-skill` 按仓库内 MIT License 开源；原创游戏、视觉设计、插画及 Graybird 角色 IP 相关项目保留所有权利（All Rights Reserved），未开放开源二次授权。
