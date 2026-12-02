# Mihomo Route Indicator

Chrome、Chromium 和 Edge 的 Manifest V3 扩展。它将浏览器标签页的请求与 Mihomo（Clash Meta）External Controller 中的连接关联，把命中的策略组叠加为原有标签页图标上的角标。用于查看某个页面的实际代理链和分流状态。

## 构建与加载

使用 CI 所用的 Node.js 24，在仓库根目录执行以下命令。

```bash
npm ci
npm run build
```

在 `chrome://extensions/` 或 `edge://extensions/` 打开开发者模式，选择「加载已解压的扩展程序」，指向构建生成的 `dist/`。

## 连接与配置

1. 在 Mihomo 中启用 External Controller，例如 `external-controller: 127.0.0.1:9090`。如果控制器配置了 `secret`，在扩展设置中填写同一密钥。
2. 在扩展设置中填写主机、端口和 TLS 选项，点击「测试连接」后保存。默认使用 `127.0.0.1:9090`、关闭 TLS、密钥为空。远端控制器可通过 TLS 连接。
3. 通过 `GET /proxies` 从控制器导入策略组，或手动填写精确、包含或正则匹配规则。可调整优先级、颜色和形状，图标最多显示四个角标。打开扩展弹窗查看标签页连接详情和代理链。

设置、规则和控制器密钥存放在扩展的 `chrome.storage.local` 中。扩展通过 `/version` 和 `/connections` 测试连接，优先订阅 WebSocket `/connections` 快照，断开时回退到 HTTP 轮询。

## 实现与限制

- [src/background](./src/background) 的 Service Worker 负责连接控制器、关联浏览器请求及处理跨域图标。[src/shared](./src/shared) 定义配置、规则匹配和角标绘制。[src/content](./src/content) 更新 HTTP(S) 页面中的标签页图标。
- 匹配规则使用连接的 `chains`，每条连接至多归属一个策略组。控制器没有浏览器 `tabId`，无法区分可能对应多条不同代理链的同域请求时，扩展会标记为未知或歧义。
- Chromium 内部页面和商店等受限页面无法注入内容脚本，因此不会更新其中的图标。

## 开发与测试

```bash
npm run typecheck
npm test
npm run build
```

esbuild 将 TypeScript 入口与静态扩展文件打包到 `dist/`。开发中可以用 `npm run watch` 持续构建；更新后在浏览器扩展页重载扩展。Vitest 覆盖规则匹配、连接客户端、请求关联与标签页状态。
