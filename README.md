# Google Material You

作者 **Higanoneko** · 主题 1.0.0

[下载主题 v1.0.0](https://github.com/Higanoneko/FC-Plugin-Theme-Material/releases/download/v1.0.0/furrycons-theme-material-v1.0.0.zip) · [主题商店](https://github.com/Higanoneko/FC-Plugin-Theme) · [设计指南](https://github.com/Higanoneko/FC-Plugin-Theme/blob/main/docs/authoring.md) · [FurryCons 插件](https://github.com/Higanoneko/astrbot_plugin_furrycons)

蓝色列表把编号、日期和地点放进同一张圆角卡片。组合标签保留两端圆角，编号和缩写按字形居中。详情页展示完整海报，下方接续日程、地点、预估规模和联系方式。详情配色随海报变化，灰度或缺失封面沿用主色。默认蓝色种子为 `#0b57d0`，使用 Material 3 Tonal Spot 生成配色。

| 展会列表 | 单场详情 |
| --- | --- |
| [![展会列表](docs/light-list.png)](docs/light-list.png) | [![单场详情](docs/light-detail.png)](docs/light-detail.png) |

[浅色列表](docs/light-list.png) · [浅色详情](docs/light-detail.png) · [深色列表](docs/dark-list.png) · [深色详情](docs/dark-detail.png)

预览使用插件离线生成的示例活动与示意封面。

## 安装

[FurryCons 兽聚查询插件](https://github.com/Higanoneko/astrbot_plugin_furrycons) v1.0.0 内置这款设计。机器人管理者可以直接在「快速配置 → 主题」选用，也可以从[商店索引](https://github.com/Higanoneko/FC-Plugin-Theme/blob/main/themes.yaml)试览和安装独立版本。手动安装时，请下载上方的主题 ZIP，在「本地主题包」导入。

试览满意后，在管理页选择全局或会话默认。支持浅色、深色和紧凑、海报两种单列排版。希望使用双列宽图的作者可以从离线设计器派生自己的版本。

编号、缩写、状态和页码会按实际字体校准位置。插件 1.0.0 首次在聊天中出图时获取 MiSans VF，正文 400、标题和编号 450。下载失败或缺字时使用系统字体。管理员可以自行选用字体。长展名换行时从首行文字起点续排。列表和详情的状态标签会显示开展倒计时、进行中或已结束天数。

## 修改外观

[theme/](theme/) 内只有作品声明和 CSS。展会名称、日期、地点、缺图提示、页码、按钮说明和数据来源由插件统一生成。程序补齐缺少主办方的标题，已包含主办方时保留原标题。

[layout.css](theme/layout.css) 控制排版，[material.css](theme/material.css) 处理色面、字级和细节。用[离线设计器](https://github.com/Higanoneko/FC-Plugin-Theme/releases/tag/v1.0.3)选择「Google Material You」即可开始修改。发布衍生作品时使用自己的标识和署名。

| 主题 ID | 作品版本 | 主题包格式 | 兼容的插件 |
| --- | --- | --- | --- |
| `material` | 1.0.0 | 2 | `>=0.11.0,<2.0.0` |
