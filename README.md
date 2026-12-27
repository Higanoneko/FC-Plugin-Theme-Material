# Google Material You

[下载主题 v2.0.0](https://github.com/Higanoneko/FEC-Plugin-Theme-Material/releases/download/v2.0.0/furrycons-theme-material-v2.0.0.zip) · [主题商店](https://github.com/Higanoneko/FEC-Plugin-Theme) · [设计指南](https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/docs/authoring.md) · [FurryCons 插件](https://github.com/Higanoneko/astrbot_plugin_furrycons)

蓝色列表把编号、日期和地点放进同一张圆角卡片。详情配色随海报变化，灰度或缺失封面沿用主色。默认主色为 `#0b57d0`。

| 展会列表 | 单场详情 |
| --- | --- |
| [![展会列表](docs/light-list.png)](docs/light-list.png) | [![单场详情](docs/light-detail.png)](docs/light-detail.png) |

[浅色列表](docs/light-list.png) · [浅色详情](docs/light-detail.png) · [深色列表](docs/dark-list.png) · [深色详情](docs/dark-detail.png)

预览使用插件离线生成的示例活动与示意封面。

## 安装

FurryCons 插件 v0.7.0 已经内置这款设计。机器人管理者可以直接在「快速配置 → 主题」选用，也可以从[商店索引](https://github.com/Higanoneko/FEC-Plugin-Theme/blob/main/themes.yaml)试览和安装独立版本。手动安装时，请下载上方的主题 ZIP，在「本地主题包」导入。GitHub 自动打包的整个仓库包含文档与图片，无法直接导入。

安装独立版本不会切换默认主题。试览满意后，在管理页选择全局或会话默认。支持浅色、深色和紧凑、海报、网格三种排版。

## 修改外观

[theme/](theme/) 内只有作品声明和 CSS。展会名称、日期、地点、缺图提示、页码、按钮说明和数据来源由插件统一生成。程序补齐缺少主办方的标题，已包含主办方时保留原标题。

[layout.css](theme/layout.css) 控制排版，[material.css](theme/material.css) 处理色面、字级和细节。 用[离线设计器](https://github.com/Higanoneko/FEC-Plugin-Theme/releases/tag/v0.7.0)选择「Google Material You」即可开始修改。发布衍生作品时使用自己的标识和署名。

| 主题 ID | 作品版本 | 主题包格式 | 兼容的插件 |
| --- | --- | --- | --- |
| `material` | 2.0.0 | 2 | `>=0.7.0,<1.0.0` |

仍在用 v0.4 至 v0.6 系列插件时，请使用[旧主题 v1.4.0](https://github.com/Higanoneko/FEC-Plugin-Theme-Material/releases/tag/v1.4.0)。升级到 v0.7.0 后请改用纯样式包。旧模板不会执行。
