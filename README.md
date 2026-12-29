# VCT-Monitor（VCT监控室）— Windows x64 公开发行

**当前版本：v1.3.0 — Windows x64 Public Test（公开测试版）**

VCT监控室是一款免费、非商业、非官方的《无畏契约》多路直播聚合工具，支持 B 站、抖音、斗鱼、虎牙、快手、Twitch、YouTube。Windows 发行包已内置最新 22.x LTS 安全版本 Node.js **22.24.0**，**无需安装 Node.js**，解压后双击 BAT 即可在 `http://localhost:3000/` 使用。

> 本仓库是公开发行与反馈渠道，只保存发行说明和许可文档，**不包含开发源码、私人开发仓库或 Git 历史**。运行所需的 JS 源码以可读文本形式随发行包 `app/` 目录分发。本版为公开测试版：已有网友反馈实际观看 B 站直播，但完整外部验收尚未完成，不承诺所有平台和所有直播间稳定可用。

## 下载 v1.3.0

- **发行包（ZIP）**：[VCT-Monitor-v1.3.0-win-x64.zip](https://github.com/fsisiiilm/vct-monitor-releases/releases/download/v1.3.0/VCT-Monitor-v1.3.0-win-x64.zip)（45,978,585 字节，约 43.85 MiB）
- **SHA256 校验文件**：[VCT-Monitor-v1.3.0-win-x64.zip.sha256](https://github.com/fsisiiilm/vct-monitor-releases/releases/download/v1.3.0/VCT-Monitor-v1.3.0-win-x64.zip.sha256)
- **Release 页面**：<https://github.com/fsisiiilm/vct-monitor-releases/releases/tag/v1.3.0>

ZIP 的 SHA256：

```text
ca7f65739b658372025c75a52769597a104f43116afda37d8a242b5cb4a7fb40
```

> 只从本仓库的 Release 页面下载。本项目免费，如在其他渠道被收费请勿付款。GitHub Release 页面自动生成的 “Source code” 压缩包只是本发行说明仓库的文档，不是 Windows 程序；请下载上面的 `VCT-Monitor-v1.3.0-win-x64.zip`。

## 快速开始

1. 下载 ZIP 和 `.sha256` 文件，用 PowerShell 校验：
   ```powershell
   Get-FileHash .\VCT-Monitor-v1.3.0-win-x64.zip -Algorithm SHA256
   ```
   结果应为 `ca7f65739b658372025c75a52769597a104f43116afda37d8a242b5cb4a7fb40`。
2. 将 ZIP **完整解压**到普通文件夹（不要在压缩软件窗口里直接运行）。
3. 双击 `启动 VCT监控室.bat`，保持命令行窗口开启。
4. 浏览器打开 `http://localhost:3000/`（默认会自动打开）。首次会弹出精简版《使用须知》，确认后不再自动弹出，可在“使用帮助”中重看。

> 无需安装 Node.js，无需管理员权限。Windows 可能因未购买商业代码签名弹出“未知发布者”提示；确认 SHA256 无误后可选择“更多信息 → 仍要运行”。

## 文档

- [下载与安装说明（含校验、故障排查、更新、备份与卸载）](docs/INSTALL.zh-CN.md)
- [v1.3.0 发行说明与更新日志](docs/RELEASE_NOTES-v1.3.0.md)
- [法律、合规与平台政策说明](LEGAL.md)
- [第三方组件与许可声明](THIRD-PARTY-NOTICES.md)
- [第三方许可清单](licenses/INDEX.md)
- [MIT License](LICENSE)

发行包根目录还提供完整的 `使用说明.txt`、`LEGAL.md`、`LICENSE`、`THIRD-PARTY-NOTICES.md`、`licenses/` 与 `runtime/LICENSE`。

## 重要提示

- **B 站登录为可选功能**：仅用于按账号实际权限获取直播清晰度，不解锁付费/会员/地区限制；第三方本地软件登录存在账号安全与平台风控风险，建议优先使用游客模式，不要用重要账号做非必要测试。凭据只保存在本机内存或 Windows 凭据管理器，不进入项目文件、日志、浏览器存储或导出配置；但本程序无法保证账号绝对安全。
- **B 站游客清晰度以平台实际返回为准**：可能为超清 720P，也可能为原画等更高档位，不同直播间、时间与平台策略下结果可能不同；页面只展示真实返回档位，不会强行切换。公开弹幕无需登录。
- **不保证观看时长/亲密度**：本版本不调用 B 站观看心跳、观看时长、亲密度或直播间任务上报接口；通过本工具观看不等同于官方客户端或官方网页直播间观看，请使用官方渠道完成观看任务。
- **抖音为本地实验性直连**：未获官方授权，可能因平台改版、签名过期或风控失效；1–5 路自动 HD1、6 路及以上自动 SD1，手动优先，仅验证到 6 路；暂不支持抖音弹幕。PK 画面由抖音平台合成，本工具只播放平台实际返回的公开流，不拆分双方，也不保证 PK 期间可用。
- **虎牙、斗鱼部分直播间仍可能播放失败**：可能因平台 CDN 403/404、防盗链、平台改版或网络限制无法播放；其他平台也可能因平台接口变化失败。虎牙会按平台有效期生成签名，并在平台提供的候选 CDN 间有限回退，全部不可用时会给出提示并停止自动重试；请尝试“打开原直播间”。
- 本工具不提供录播下载、去广告/去水印、视频代理/转码，也不绕过登录、付费、地区限制或 DRM。
- 本项目与 Riot Games、腾竞体育、各直播平台及 PEL监控室均无官方关联；直播内容、主播头像/名称、平台商标归各自权利人所有。

## 反馈

请通过 [GitHub Issues](https://github.com/fsisiiilm/vct-monitor-releases/issues) 反馈问题，附版本号、Windows 版本、平台/直播间链接、复现步骤与 `%APPDATA%\VCT-Monitor\launcher.log` 相关片段。

**提交日志、截图或播放地址前，请先删除敏感信息**：包括 Cookie、Token、账号昵称/ID、本机用户名与个人路径，以及带 `auth_key`、`sign`、`token`、`expires` 等鉴权或时效参数的直播流播放地址。**请勿上传**账号密码、Cookie、登录凭据、登录二维码截图或已扫码确认的授权信息。

## 许可

项目自身代码采用 [MIT License](LICENSE)。第三方组件与 Node.js 运行时按各自许可分发，详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) 与 [licenses/INDEX.md](licenses/INDEX.md)。
