# 神·动漫规则包（Kazumi）

- 版本：v1.2.0
- 更新时间：2026-12-20 06:45:39
- 规则数：33 条（全部经无头浏览器搜索→选集→真实取流验证 m3u8/mp4）

## 怎么用
1. 云端 Kazumi 已自动写入本地规则（plugins.json），打开就能搜。
2. 手机/电脑 Kazumi：下载 `shen-kazumi-rules.json` → 我的 → 规则管理 → 从文件导入（或复制全文导入）。

## 规则清单（同站点已去重；标注来源与播放实测）

| # | 规则 | 来源 | 搜索关键词命中 | 版本 |
|---|---|---|---|---|
| 1 | cyfz | official | 3/3 | 1.1 |
| 2 | dalvdm | official | 3/3 | 1.2 |
| 3 | DM84 | official | 3/3 | 1.5 |
| 4 | Fantuan | official | 3/3 | 3.0 |
| 5 | giriGiriLove | official | 3/3 | 2.7 |
| 6 | lzizy | official | 3/3 | 1.0.1 |
| 7 | mgnacg | official | 3/3 | 1.2 |
| 8 | guangsu | JHeyzo-KazumiRules | 3/3 | 1.0 |
| 9 | mdzy | JHeyzo-KazumiRules | 3/3 | 1.0 |
| 10 | ziyuan360 | qianxi-extra-rules | 3/3 | 1.0 |
| 11 | yhdmat | violetACER-kazumirules | 3/3 | 1.0 |
| 12 | zakoway | official | 3/3 | 1.2 |
| 13 | Animoe | Kazumi-Plus-Rules | 2/3 | 1.1 |
| 14 | BILFUN | Kazumi-Plus-Rules | 3/3 | 1.1 |
| 15 | 哔咪动漫 | Kazumi-Plus-Rules | 3/3 | 1.0 |
| 16 | 影视森林 | Kazumi-Plus-Rules | 3/3 | 1.0 |
| 17 | 樱花动漫 | Kazumi-Plus-Rules | 3/3 | 1.0 |
| 18 | 樱花动漫-xyz | Kazumi-Plus-Rules | 3/3 | 1.0 |
| 19 | 海星动漫 | Kazumi-Plus-Rules | 3/3 | 1.0 |
| 20 | 路漫漫 | Kazumi-Plus-Rules | 3/3 | 2.7 |
| 21 | 风车动漫 | Kazumi-Plus-Rules | 3/3 | 1.1 |
| 22 | triomi-acfuns | HyperionHXH-triomi-anime-rules | 3/3 | 1.0 |
| 23 | triomi-hmgdm | HyperionHXH-triomi-anime-rules | 3/3 | 1.0 |
| 24 | triomi-jiujiu | HyperionHXH-triomi-anime-rules | 3/3 | 1.0 |
| 25 | triomi-ssrfun | HyperionHXH-triomi-anime-rules | 3/3 | 1.0 |
| 26 | triomi-windmill | HyperionHXH-triomi-anime-rules | 3/3 | 1.0 |
| 27 | triomi-xdm | HyperionHXH-triomi-anime-rules | 3/3 | 1.0 |
| 28 | ant | official | 3/3 | 0.0.2 |
| 29 | baimao | official | 3/3 | 1.0 |
| 30 | dmghg | official | 3/3 | 1.0 |
| 31 | gpjda | official | 3/3 | 1.0 |
| 32 | MXdm | official | 3/3 | 2.4 |
| 33 | omofun | official | 3/3 | 1.0.1 |

## 说明
- 规则不再只看搜索是否命中：已用无头浏览器真实打开播放页、拦截 m3u8/mp4/视频元素并直连 Range 校验，搜索能搜到但实际解析失败/重复站点的规则已剔除。
- 已剔除 AniWatch（JSON 播放接口 Kazumi 2.5 不支持）、akianime（站点提示无法播放）、7sefun/TvTFun/moonci/aafun/yishijie/sorani 等无法取流规则以及重复站点的冗余规则。
- 画质：在 Kazumi 播放页里选最高清晰度线路（1080p/原画）；软件自带 Anime4K 实时超分可提升清晰度。
