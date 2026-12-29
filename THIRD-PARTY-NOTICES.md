# 第三方组件与许可声明（THIRD-PARTY-NOTICES.md）

本项目（VCT监控室 / VCT Live Wall）自身代码以 MIT License 发布（见 [`LICENSE`](LICENSE)）。以下第三方组件按其各自许可使用；完整清单与许可原文由 `npm run licenses` 收集到 [`licenses/`](licenses/)（包列表见 [`licenses/INDEX.md`](licenses/INDEX.md)）。

## 随站点分发 / 运行时使用的组件

| 组件 | 版本 | 许可 | 用途 | 许可原文 |
| --- | --- | --- | --- | --- |
| [hls.js](https://github.com/video-dev/hls.js) | 1.7.5 | Apache-2.0 | 浏览器端 HLS（MSE）播放 Bilibili 直播流 | `public/vendor/hls.min.js`、`licenses/hls.js-LICENSE` |
| [mpegts.js](https://github.com/xqq/mpegts.js) | 1.8.2 | Apache-2.0 | 浏览器端 HTTP-FLV（MSE）播放斗鱼/虎牙/快手直播流 | `public/vendor/mpegts.js`、`public/vendor/mpegts.js.LICENSE.txt`、`licenses/mpegts.js-LICENSE` |
| [Express](https://github.com/expressjs/express) | 5.3.0 | MIT | Node.js HTTP 服务与路由 | `licenses/express-LICENSE` |
| [compression](https://github.com/expressjs/compression) | 1.8.2 | MIT | HTTP 响应压缩（SSE 弹幕流除外） | `licenses/compression-LICENSE` |
| [qrcode](https://github.com/soldair/node-qrcode) | 1.5.4 | MIT | 本地生成 B 站登录二维码 SVG（不调用外部二维码服务） | `licenses/qrcode-license` |
| [@napi-rs/keyring](https://github.com/Brooooooklyn/keyring-node) | 2.1.3 | MIT | 通过 N-API 调用 Windows 凭据管理器保存可选 B 站登录会话；不可用时仅内存 | `licenses/napi-rs-keyring-LICENSE`、`licenses/napi-rs-keyring-win32-x64-msvc-LICENSE.third-party.md` |

## 仅开发 / 测试使用的组件

| 组件 | 版本 | 许可 | 用途 | 许可原文 |
| --- | --- | --- | --- | --- |
| [playwright-core](https://github.com/microsoft/playwright) | 1.66.1 | Apache-2.0 | 驱动本机 Chrome 执行 `scripts/e2e.mjs` 端到端测试 | `licenses/playwright-core-LICENSE`、`licenses/playwright-core-NOTICE`、`licenses/playwright-core-ThirdPartyNotices.txt` |

## 传递依赖

`express`、`compression`、`qrcode` 与 `@napi-rs/keyring` 会安装若干小型传递依赖（MIT / ISC / Apache-2.0 等，详见 `licenses/INDEX.md`）。它们不包含在本仓库源码中，而是在 `npm install` 时由 npm 根据 `package-lock.json` 安装。再分发本项目的安装包或镜像时，请保留 `licenses/` 目录或随镜像携带 `node_modules` 中的许可文件。

## 第三方平台与内容

- 本项目**不使用**任何平台、赛事、战队或游戏的官方 Logo、宣传图、字体文件或原项目素材；界面图标为独立绘制 SVG。
- Twitch、YouTube、抖音的播放通过其**官方嵌入播放器**实现，受各自服务条款约束；本项目不下载、不转码、不二次分发其视频内容。
- Bilibili、斗鱼、虎牙、快手的直播流在本地个人使用模式下由用户浏览器直接连接平台公开返回的媒体地址；服务端不中转视频流。相关平台名称、直播内容、商标归各自权利人所有。
- 赛程信息来自 [VLR.gg](https://www.vlr.gg/matches) 公开页面，仅供参考，并已在界面中标注来源与跳转链接。
- 灵感来源：**PEL监控室（https://livewall.onrender.com/）**；仅参考其多路观赛产品思路，未使用其代码或素材，与原项目不存在官方关联。

## 许可文本

- Apache License 2.0：<https://www.apache.org/licenses/LICENSE-2.0>
- MIT License：见各组件 `licenses/*-LICENSE` 文件
- 完整收集结果：`licenses/INDEX.md`（106 个已安装包，107 份许可/声明文件，2026-12-22 生成）

> 如发现许可归属或署名遗漏，请通过部署实例的 `VCT_CONTACT_EMAIL` 或项目仓库反馈，我们会尽快更正。
