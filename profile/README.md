<p align="center">
  <img src="https://raw.githubusercontent.com/WishingSkin/WishingSkin/master/docs/assets/logo.svg" alt="WishingSkin Logo" width="96" height="96" />
</p>

<h1 align="center">WishingSkin</h1>

<p align="center">
  开源自托管 Minecraft 皮肤站、外置登录平台与官方插件生态
</p>

---

## 核心项目

| 仓库 | 定位 | 核心栈 | 快速入口 |
| --- | --- | --- | --- |
| [WishingSkin/WishingSkin](https://github.com/WishingSkin/WishingSkin) | 皮肤站本体、Yggdrasil 外置登录、主题系统、备份迁移与运维 CLI | Go 1.26 / Vue 3 / MySQL 8 / PostgreSQL | [Releases](https://github.com/WishingSkin/WishingSkin/releases) / [使用手册](https://github.com/WishingSkin/WishingSkin/blob/master/docs/user-guide.md) |
| [WishingSkin/plugins](https://github.com/WishingSkin/plugins) | 官方 Plugin Runtime v2 动态插件与静态市场索引 | Go 1.26 / Ed25519 / GitHub Pages | [市场 JSON](https://wishingskin.github.io/plugins/catalog.json) / [插件列表](https://github.com/WishingSkin/plugins#官方插件目录) |
| [WishingSkin/website](https://github.com/WishingSkin/website) | 官方网站主页与中文 Wiki 文档中心（交互式主题与 3D 预览） | VitePress / Vue 3 / GitHub Pages | [在线访问](https://wishingskin.github.io/website/) / [文档 Wiki](https://wishingskin.github.io/website/docs/) |

## 官方插件市场一键接入

自 `WishingSkin v0.3.0` 起已内置官方 Ed25519 验签公钥，后台插件市场选择「填入官方市场源」或订阅下方地址即可一键校验安装：

```text
https://wishingskin.github.io/plugins/catalog.json
```

当前官方插件已涵盖合规审核（`moderation`）、装扮叠层（`skin-overlays`）、在线像素编辑器（`skin-editor`）、格式与调色工具（`skin-tools`）、角色渲染与名片（`render-card`）、社群与游戏服联动（`server-sync`）以及 AI 皮肤工坊测试版（`ai-skin`）。

## 社区、行为准则与安全反馈

- **交流与问答**：欢迎使用 [GitHub Discussions](https://github.com/WishingSkin/WishingSkin/discussions) 进行部署配置、主题与启动器兼容交流。
- **行为准则**：参与本组织任一仓库互动前请遵守 [社区行为准则](https://github.com/WishingSkin/.github/blob/main/CODE_OF_CONDUCT.md)。
- **漏洞反馈**：发现宿主或插件安全问题，请勿公开披露，请分别通过主仓库与插件仓库的 GitHub Private Vulnerability Reporting 私密提交。
