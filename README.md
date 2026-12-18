# 神·动漫规则包（Kazumi）
- 版本：v1.1.0
- 更新时间：2026-12-18 23:44:19
- 规则数：22 条（全部通过播放实测：搜索→选集→播放页实际取到 m3u8/mp4 视频流或接口直链）
- 更新频率：每 7 天自动更新（拉取 Predidit/KazumiRules 及社区规则仓库 → 去重 → 搜索实测 → 跳过不可播放/重复规则 → 推送）

## 怎么用
1. 云端 Kazumi 已自动写入本地规则（plugins.json），打开就能搜。
2. 手机/电脑 Kazumi：把 `shen-kazumi-rules.json` 下载下来 → 我的 → 规则管理 → 从文件导入（或整段复制到剪贴板导入）。

## 规则清单（2026-12-18 逐条验证可播放）

| # | 规则 | 来源 | 实测速度 | 多线路 | 版本 |
|---|---|---|---|---|---|
| 1 | mgnacg | official | 735ms | ✅ | 1.2 |
| 2 | gpjda | official | 741ms | ✅ | 1.0 |
| 3 | omofun | official | 950ms | ✅ | 1.0.1 |
| 4 | dalvdm | official | 967ms | ✅ | 1.2 |
| 5 | DM84 |  | ms | ✅ | 1.5 |
| 6 | mdzy | JHeyzo-KazumiRules | 1051ms | ✅ | 1.0 |
| 7 | cyfz | official | 1135ms | ✅ | 1.1 |
| 8 | yhdmat | violetACER-kazumirules | 1366ms | ✅ | 1.0 |
| 9 | guangsu | JHeyzo-KazumiRules | 1609ms | ✅ | 1.0 |
| 10 | fcdm | official | 1706ms | ✅ | 1.0 |
| 11 | ant | official | 2136ms | ✅ | 0.0.2 |
| 12 | giriGiriLove |  | ms | ✅ | 2.7 |
| 13 | dmghg | official | 2569ms | ✅ | 1.0 |
| 14 | MXdm |  | ms | ✅ | 2.4 |
| 15 | 哔咪动漫 | Kazumi-Plus-Rules | 454ms | — | 1.0 |
| 16 | 大千视界 | Kazumi-Plus-Rules | 964ms | — | 1.4 |
| 17 | 路漫漫 | Kazumi-Plus-Rules | 1032ms | — | 2.7 |
| 18 | 量子资源 | Kazumi-Plus-Rules | 1118ms | — | 1.0 |
| 19 | 次元方舟 | Kazumi-Plus-Rules | 1324ms | — | 1.2 |
| 20 | animoe | violetACER-kazumirules | 1231ms | ✅ | 1.0 |
| 21 | AniWatch |  | ms | — | 1.0 |
| 22 | akianime | official | 3418ms | ✅ | 1.4 |

## 本次已剔除（21 条：不能播放或重复）

| 规则 | 原因 |
|---|---|
| 7sefun | 播放页解出的线路 lmm85.com 404，已失效 |
| moonci | 播放页跳到 next.xifanacg.com，无头浏览器也取不到视频流 |
| aafun | 同 moonci（重复指向同一站点），取不到视频流 |
| yishijie | 播放器返回失效的 Tuzimi token，无视频流 |
| triomi-haixingdmx | 详情页 class 改为 movurl-bgm，规则 chapterRoads 匹配不到 |
| blbl | 视频线路 vip.dytt-tvs.com 无法访问（DNS 污染/超时） |
| 风车动漫 | 与 fcdm 完全重复（同站同源） |
| TvTFun | 播放线路指向 dyttm3u8（dytt-tvs.com 无法访问），无头浏览器取不到视频流 |
| AGE | agedm.io 无法访问（直连/代理均失败） |
| 1hani-me | 规则抓的是成人站搜索结果且章节只取 canonical，无法正常选集 |
| baimao | 详情页改版，chapterRoads 定位路径匹配不到 |
| 囧次元 | 播放线路 vip.dytt-tvs.com 无法访问 |
| 次元城 | play-url 接口返回 401 unauthorized，已加鉴权 |
| 月之祠 | 同 moonci，跳到 next.xifanacg.com 取不到视频流 |
| 青空次元 | 页面 playUrl 全为 null，浏览器也取不到视频流 |
| 橘子动漫 | 与 mgnacg 完全重复（同站同源） |
| sorani | 与青空次元同站，页面 playUrl 全为 null，取不到视频流 |
| BILFUN | 视频 CDN vodcnd01.ajupf.com 域名解析失败 |
| zakoway | SPA 页面取不到视频流，搜索接口不稳定 |
| ani-girigirilove-com | 与 giriGiriLove 完全重复（同站同源） |
| Animoe动漫 | 与 animoe 完全重复（同站同源） |

## 说明
- 收集官方 + 社区仓库候选去重后，先测搜索，再逐条走「详情页→选集→播放页」，用 HTTP 解码播放器数据 + 无头 Chrome 真实打开嗅探 m3u8/mp4，取到可取视频流才保留。
- `excluded_rules.json` 记录被剔除规则，每周更新会自动跳过，不再把不能播放的加回来。
- 画质：在 Kazumi 播放页里选最高清晰度线路（1080p/原画）；软件自带 Anime4K 实时超分可提升清晰度。
