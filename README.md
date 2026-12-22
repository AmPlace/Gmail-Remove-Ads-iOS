# Gmail 去广告（Loon / Surge / Quantumult X / Shadowrocket / Stash / Egern）

直接在接口层拦截 iOS 版 Gmail 应用内的推广/社交/收件箱原生广告、广告图片素材与广告追踪打点，不留空白占位，同时保留正常的邮件同步和 Google 账号存储空间显示功能。

## 目录结构

采用常见的多客户端通用命名与目录规范，方便后续在同一仓库扩展更多规则或脚本：

```text
Gmail-Remove-Ads-iOS/
├── Loon/
│   └── Gmail_Remove_Ads.lpx          # Loon 插件
├── Surge/
│   └── Gmail_Remove_Ads.sgmodule     # Surge 模块
├── QuantumultX/
│   └── Gmail_Remove_Ads.conf         # Quantumult X 重写规则
├── Stash/
│   └── Gmail_Remove_Ads.stoverride   # Stash 覆写
├── Egern/
│   └── Gmail_Remove_Ads.yaml         # Egern 模块
├── LICENSE
└── README.md
```

## 功能特性

- **直接去掉原生广告**：拦截 Gmail 广告前端接口（`mail.google.com/mail/adsfe/`），返回空 HTTP 200（合法的空 Protobuf 响应），客户端收到 0 条广告，不留空白占位。
- **拦截广告素材**：拦截 Gmail 广告图片素材（`ci*.googleusercontent.com/ads_fe/`），返回 1×1 透明图片，避免裂图。
- **拦截追踪打点**：拦截 Google 广告曝光与交互打点（`www.google.com/pagead/adview`、`www.google.com/pagead/interaction/`）。
- **零误伤**：保留正常邮件收发、OAuth 登录、通知推送与 Google 账号存储空间配额展示。

## 安装方式

### Loon

- **一键导入**：[点击导入到 Loon](loon://import?plugin=https://raw.githubusercontent.com/AmPlace/Gmail-Remove-Ads-iOS/main/Loon/Gmail_Remove_Ads.lpx)
- **订阅链接**：
  ```text
  https://raw.githubusercontent.com/AmPlace/Gmail-Remove-Ads-iOS/main/Loon/Gmail_Remove_Ads.lpx
  ```

### Surge / Shadowrocket

在 **Surge 模块（Modules）** -> **安装新模块**，或 **Shadowrocket 模块** 中直接填入：

```text
https://raw.githubusercontent.com/AmPlace/Gmail-Remove-Ads-iOS/main/Surge/Gmail_Remove_Ads.sgmodule
```

### Quantumult X

在 **重写（Rewrite）** -> **引用（Resource）** 中添加：

```text
https://raw.githubusercontent.com/AmPlace/Gmail-Remove-Ads-iOS/main/QuantumultX/Gmail_Remove_Ads.conf
```

### Stash

- **一键导入**：[点击导入到 Stash](https://link.stash.ws/install-override/raw.githubusercontent.com/AmPlace/Gmail-Remove-Ads-iOS/main/Stash/Gmail_Remove_Ads.stoverride)
- **覆写链接**：
  ```text
  https://raw.githubusercontent.com/AmPlace/Gmail-Remove-Ads-iOS/main/Stash/Gmail_Remove_Ads.stoverride
  ```

### Egern

在 **模块（Modules）** 中导入：

```text
https://raw.githubusercontent.com/AmPlace/Gmail-Remove-Ads-iOS/main/Egern/Gmail_Remove_Ads.yaml
```

## 使用说明

1. 确保已在对应客户端中开启 **MITM** 功能，并已安装、信任根证书。
2. 启用插件/模块后，请**彻底划掉 Gmail 后台并重新打开**（或下拉刷新）。如果启用后仍看到之前的旧广告（但图片已无法加载且不再更新），属于 Gmail 本地缓存——手动隐藏/删除这些旧广告（或退出账号重登 / 卸载重装 Gmail）即可清掉缓存，后续不会再刷出新广告。
3. 如在旧版本或特定区域发现新的广告域名/路径，欢迎提 Issue 或 PR（**提交前请务必脱敏，不要上传包含 Cookie 或 OAuth Token 的原始 `.har` 抓包文件**）。

## 规则说明

### 已拦截接口

| 接口 / 路径 | 作用 | 处理方式 |
| --- | --- | --- |
| `https://mail.google.com/mail/adsfe/*` | Gmail 广告前端接口（下发广告列表、HTML 创意、广告位配置与广告遥测） | `reject-200` |
| `https://ci*.googleusercontent.com/ads_fe/*` | 广告创意图片（JPEG / PNG） | `reject-img` |
| `https://www.google.com/pagead/adview*` | 广告曝光统计打点 | `reject-200` |
| `https://www.google.com/pagead/interaction/*` | 广告交互统计打点（GIF） | `reject-img` |

### 刻意保留的接口（不拦截）

| 接口 / 域名 | 作用 |
| --- | --- |
| `inbox.google.com/sync/*` | 正常的 Gmail 邮件与会话同步接口 |
| `ogads-pa.googleapis.com` | OneGoogle 异步数据服务，实际包含 Google 账号存储空间配额信息（如已用空间 / 总空间），拦截可能影响账号菜单显示 |

## 免责声明

- 本项目仅用于个人网络调试与学习交流，请勿用于任何商业或违反相关服务条款的用途。
- 使用本插件产生的一切后果由使用者自行承担。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
