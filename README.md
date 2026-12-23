# 微信数据接口：公众号文章、阅读数、视频号、微信搜一搜

**公众号文章接口 · 公众号历史文章 · 公众号阅读数在看数 · 视频号数据 API · 微信搜一搜 · 微信指数。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-wechat-api) 的微信公众号、微信视频号、微信搜一搜接口示例：44 个接口在线可用，一个 API Key 调用，按次计费（$0.012 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新 key 自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-wechat-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-wechat-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-wechat-api)

## 接口清单

### 微信公众号

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [公众号搜索](https://okdata.online/zh/apis/wechat_mp/accounts/search/?src=gh-wechat-api) | 按名称或关键词找公众号，返回原始 ID（gh_…）。按返回的账号数计费；余额不够一整页时，第一页按余额能付的条数返回。 | 每条 $0.064（最少 $0.064） | `GET /v1/wechat_mp/search/accounts` |
| [公众号历史文章](https://okdata.online/zh/apis/wechat_mp/accounts/articles/list/?src=gh-wechat-api) | 公众号已发布的文章，从新到旧，不用扫码登录：默认是主页的“文章”栏，也可取“视频”或“贴图”栏。 | $0.022 / 次 | `GET /v1/wechat_mp/list/account_articles` |
| [公众号文章详情](https://okdata.online/zh/apis/wechat_mp/articles/get/?src=gh-wechat-api) | 文章全文（纯文本），带公众号和发布时间。 | $0.022 / 次 | `GET /v1/wechat_mp/get/article` |
| [公众号资料](https://okdata.online/zh/apis/wechat_mp/accounts/get/?src=gh-wechat-api) | 按原始 ID 取公众号资料：名称、IP 属地、原创文章数、关联的视频号和是否被封禁。这里微信不给简介、头像和粉丝数。 | $0.022 / 次 | `GET /v1/wechat_mp/get/account` |
| [公众号文章评论](https://okdata.online/zh/apis/wechat_mp/articles/comments/list/?src=gh-wechat-api) | 按文章链接取公众号文章的精选评论：内容、评论者、点赞、回复数、发布时间、IP 属地和是否置顶。评论的 id 可传给 wechat_mp.comments.replies.list 取回复。 | $0.035 / 次 | `GET /v1/wechat_mp/list/article_comments` |
| [公众号文章互动数据](https://okdata.online/zh/apis/wechat_mp/articles/metrics/?src=gh-wechat-api) | 按文章链接取这篇文章此刻的数字：阅读、点赞、在看（view=full 时见 ext.recommends）、分享、收藏和评论。只有数字：标题和正文用 wechat_mp.articles.get 取。 | $0.035 / 次 | `GET /v1/wechat_mp/metrics/article` |
| [公众号评论回复](https://okdata.online/zh/apis/wechat_mp/comments/replies/list/?src=gh-wechat-api) | 按评论 ID 和文章链接取公众号文章一条评论下面的回复：内容、回复者、点赞、发布时间和 IP 属地。只返回第一批，不翻页。 | $0.035 / 次 | `GET /v1/wechat_mp/list/comment_replies` |
| [公众号主体信息](https://okdata.online/zh/apis/wechat_mp/accounts/owner/get/?src=gh-wechat-api) | 按原始 ID 取公众号背后的主体：公司、机构或个人的名称、类型、登记证照号码和国家或地区，认证状态、认证类型和日期，公众号注册日期，以及授权过的第三方服务商。 | $0.19 / 次 | `GET /v1/wechat_mp/get/account_owner` |
| [互选公众号达人搜索（腾讯互选）](https://okdata.online/zh/apis/wechat_mp/huxuan/creators/search/?src=gh-wechat-api) | 在腾讯互选里按关键词和粉丝范围搜公众号：粉丝量级、近 30 天平均阅读、点赞和评论，以及报价（元）。 | $0.19 / 次 | `GET /v1/wechat_mp/huxuan/creators/search` |
| [互选公众号达人详情（腾讯互选）](https://okdata.online/zh/apis/wechat_mp/huxuan/creators/get/?src=gh-wechat-api) | 腾讯互选里一个公众号给广告主看的资料：粉丝、类目、阅读数据和报价。 | $0.095 / 次 | `GET /v1/wechat_mp/huxuan/creators/get` |
| [互选公众号文章（腾讯互选）](https://okdata.online/zh/apis/wechat_mp/huxuan/creators/articles/list/?src=gh-wechat-api) | 互选公众号在一段日期内的文章，可选全部或互选订单，可按标题关键词：标题、链接、时间、阅读、点赞和转发。 | $0.19 / 次 | `GET /v1/wechat_mp/huxuan/creators/articles/list` |
| [互选公众号文章详情（腾讯互选）](https://okdata.online/zh/apis/wechat_mp/huxuan/articles/get/?src=gh-wechat-api) | 按文章 ID 取腾讯互选里一篇公众号文章：标题、链接、时间、阅读、点赞和转发。 | $0.095 / 次 | `GET /v1/wechat_mp/huxuan/articles/get` |
| [公众号文章详情（含阅读数）](https://okdata.online/zh/apis/wechat_mp/articles/full/get/?src=gh-wechat-api) | 按文章长链接一次取文章和数据：标题、全文、HTML（ext.html）、公众号、发布时间、封面和图片，以及阅读、点赞、在看（view=full 时见 ext.recommends）、分享、收藏和评论数。相当于 wechat_mp.articles.get 加 wechat_mp.articles.metrics 一次拿到。 | $0.075 / 次 | `GET /v1/wechat_mp/get/article_full` |
| [公众号热门文章榜](https://okdata.online/zh/apis/wechat_mp/articles/trending/?src=gh-wechat-api) | 近三天公众号热门文章榜，每天更新，每页 50 篇，按名次：标题、链接、公众号、发布时间、阅读数（10万+ 记为 100001）、点赞、在看、转发、评论、热度和分类。ext.board_date 是榜单日期；翻页时日期变了请从第一页重新取。 | $0.075 / 次 | `GET /v1/wechat_mp/trending/articles` |
| [公众号绑定的视频号](https://okdata.online/zh/apis/wechat_mp/accounts/channel/get/?src=gh-wechat-api) | 按原始 ID（gh_ 开头）或公众号任一篇文章的链接，取这个公众号绑定的视频号：视频号 ID（v2_…@finder，视频号相关接口都用它）和名称；ext 里是公众号本身的原始 ID、名称、头像、简介和 IP 属地。没有绑定视频号的公众号返回 not_found。 | $0.38 / 次 | `GET /v1/wechat_mp/get/account_channel` |
| [公众号低粉爆文榜](https://okdata.online/zh/apis/wechat_mp/articles/breakouts/list/?src=gh-wechat-api) | 公众号低粉爆文榜：阅读数远超账号平时水平的文章，按爆文指数排名，每页 50 篇：标题、链接、公众号、发布时间、阅读数（10万+ 记为 100001）、点赞、在看、转发和评论。ext 里有这篇是账号平时阅读的多少倍（boost_ratio）、爆文指数，以及账号近 90 天的阅读水平（基准、平均、中位、最高）。默认统计近 7 天，也可选 3 天或 30 天；不填日期为昨天的榜。 | $0.075 / 次 | `GET /v1/wechat_mp/list/breakout_articles` |
| [公众号10万+和原创爆文榜](https://okdata.online/zh/apis/wechat_mp/articles/top/list/?src=gh-wechat-api) | 公众号两份榜，按分类和日期取：阅读过 10 万的文章（100k，默认）或原创爆文（original），最多 50 篇：标题、链接、摘要（text）、公众号、发布时间、阅读数（10万+ 记为 100000）、点赞、转发、评论、在看和封面。每天约 18:30（中国时间）出前一天的数据，默认取最近一天。全文用 wechat_mp.get.article。 | $0.012 / 次 | `GET /v1/wechat_mp/list/top_articles` |
| [公众号头条阅读增长榜](https://okdata.online/zh/apis/wechat_mp/accounts/trending/?src=gh-wechat-api) | 公众号头条阅读增长榜：按头条文章阅读量的周环比增长排名，可按分类取，每页 20 个，最多 100 个：原始 ID（gh_…）、名称和分类；ext 里有本周和上周的头条阅读数、增长值和增长百分比。一周从周一到周日，每周一 16:30（中国时间）出上一周的榜，默认取最近一周。 | $0.012 / 次 | `GET /v1/wechat_mp/trending/accounts` |

### 微信视频号

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [视频号视频搜索](https://okdata.online/zh/apis/wechat_channels/videos/search/?src=gh-wechat-api) | 通过微信搜一搜按关键词搜视频号视频，可按相关、最新或最热排，可按发布时间筛选：描述、账号名称和头像、发布时间、时长和封面（url）。点赞数常常没有，往往整页都没有，评论、转发和收藏数一直没有：这些字段返回 null，meta.unavailable 会列出来；要数字就用 wechat_channels.videos.get。id 是 export/ 开头的加密 ID，传给 wechat_channels.videos.get 可以拿到视频、数字 ID 和账号 ID；它会过期，搜到后尽快用。 | $0.022 / 次 | `GET /v1/wechat_channels/search/videos` |
| [视频号账号搜索](https://okdata.online/zh/apis/wechat_channels/users/search/?src=gh-wechat-api) | 通过微信搜一搜按名称找视频号账号：账号 ID（v2_…@finder）、名称、头像和认证主体。搜一搜通常只返回名称最匹配的那一个。 | $0.022 / 次 | `GET /v1/wechat_channels/search/users` |
| [视频号账号信息](https://okdata.online/zh/apis/wechat_channels/users/get/?src=gh-wechat-api) | 按账号 ID 取视频号账号：名称、签名、头像、IP 属地、作品数、累计直播时长和关联的公众号。微信不公开时，粉丝数和获赞数为 null。 | $0.022 / 次 | `GET /v1/wechat_channels/get/user` |
| [视频号账号作品](https://okdata.online/zh/apis/wechat_channels/users/videos/list/?src=gh-wechat-api) | 账号发布的视频，从新到旧，每页约 15 条：描述、发布时间、点赞、评论、转发和收藏、时长。url 是视频文件地址（已加密，用同一次返回的 ext.decode_key 解密）。 | $0.045 / 次 | `GET /v1/wechat_channels/list/user_videos` |
| [视频号作品详情](https://okdata.online/zh/apis/wechat_channels/videos/get/?src=gh-wechat-api) | 按作品 ID、搜索结果的 export/ 加密 ID 或分享链接取一个视频：描述、作者（含账号 ID）、发布时间、点赞、评论、转发、收藏和位置。url 是视频文件地址（已加密，用同一次返回的 ext.decode_key 解密）。 | $0.022 / 次 | `GET /v1/wechat_channels/get/video` |
| [视频号作品评论](https://okdata.online/zh/apis/wechat_channels/videos/comments/list/?src=gh-wechat-api) | 视频的一级评论，按热度排：内容、评论者、点赞、回复数、发布时间和 IP 属地。 | $0.022 / 次 | `GET /v1/wechat_channels/list/video_comments` |
| [视频号评论回复](https://okdata.online/zh/apis/wechat_channels/comments/replies/list/?src=gh-wechat-api) | 按评论 ID 和所在作品 ID 取一级评论下的回复：内容、回复者、点赞、发布时间和 IP 属地。 | $0.022 / 次 | `GET /v1/wechat_channels/list/comment_replies` |
| [视频号直播回放](https://okdata.online/zh/apis/wechat_channels/users/live_replays/list/?src=gh-wechat-api) | 账号的直播回放，从新到旧，每页最多约 50 条：标题、时间、点赞、评论和转发。url 是视频文件地址（已加密，用同一次返回的 ext.decode_key 解密）。 | $0.022 / 次 | `GET /v1/wechat_channels/list/user_live_replays` |
| [视频号作品分享链接](https://okdata.online/zh/apis/wechat_channels/videos/share_link/get/?src=gh-wechat-api) | 按作品 ID 生成一条能在微信里打开的分享链接（weixin.qq.com/sph/ 开头）。每次生成的链接都不同，旧链接仍然有效；链接无法用 ID 自己拼出来。 | $0.022 / 次 | `GET /v1/wechat_channels/get/video_share_link` |
| [视频号账号合集](https://okdata.online/zh/apis/wechat_channels/users/collections/list/?src=gh-wechat-api) | 视频号账号公开的全部合集，一次返回：名称、简介、封面、视频数和最近更新时间。合集的 id 传给 wechat_channels.collections.videos.list 取里面的视频。 | $0.022 / 次 | `GET /v1/wechat_channels/list/user_collections` |
| [视频号合集视频](https://okdata.online/zh/apis/wechat_channels/collections/videos/list/?src=gh-wechat-api) | 视频号合集里的视频，按合集自己的顺序（从最早的开始），每页 20 条：描述、账号、发布时间、点赞、评论、转发和收藏、时长。url 是视频文件地址（已加密，用同一次返回的 ext.decode_key 解密）。 | $0.022 / 次 | `GET /v1/wechat_channels/list/collection_videos` |
| [视频号作品互动数据](https://okdata.online/zh/apis/wechat_channels/videos/metrics/?src=gh-wechat-api) | 按作品 ID 取视频号作品最近的数字：点赞、评论、转发和收藏，带作品描述和发布账号。数字可能是几小时前的，ext.counted_at 写明取数时间。比取整个作品（wechat_channels.videos.get）便宜。 | $0.022 / 次 | `GET /v1/wechat_channels/metrics/video` |
| [互选视频号达人详情（腾讯互选）](https://okdata.online/zh/apis/wechat_channels/huxuan/creators/get/?src=gh-wechat-api) | 腾讯互选里一位视频号达人给广告主看的资料：粉丝、类目、近期表现和报价。 | $0.095 / 次 | `GET /v1/wechat_channels/huxuan/creators/get` |
| [互选视频号达人作品（腾讯互选）](https://okdata.online/zh/apis/wechat_channels/huxuan/creators/videos/list/?src=gh-wechat-api) | 互选视频号达人在一段日期内的视频：正文、封面、播放、点赞、评论、转发和收藏；可选全部、互选订单、热门或个人作品。 | $0.19 / 次 | `GET /v1/wechat_channels/huxuan/creators/videos/list` |
| [互选视频号视频数据（腾讯互选）](https://okdata.online/zh/apis/wechat_channels/huxuan/videos/get/?src=gh-wechat-api) | 按 export ID 取腾讯互选里一条视频号视频的数据：播放、点赞、评论、转发和收藏。 | $0.095 / 次 | `GET /v1/wechat_channels/huxuan/videos/get` |
| [互选视频号热门内容（腾讯互选）](https://okdata.online/zh/apis/wechat_channels/huxuan/videos/trending/?src=gh-wechat-api) | 腾讯互选的视频号月度热门内容榜，可按类目，按互动、播放、点赞、评论或转发排序。 | $0.095 / 次 | `GET /v1/wechat_channels/huxuan/videos/trending` |
| [视频号开播状态](https://okdata.online/zh/apis/wechat_channels/live/users/get/?src=gh-wechat-api) | 按账号 ID 查视频号此刻是否在直播。在播时带直播 ID、标题、开播时间、点赞数、累计观看人数和封面。以往的直播见 wechat_channels.users.live_replays.list。 | $0.022 / 次 | `GET /v1/wechat_channels/live/users/get` |
| [视频号直播间详情](https://okdata.online/zh/apis/wechat_channels/live/rooms/get/?src=gh-wechat-api) | 按直播 ID（wechat_channels.live.users.get 返回的 id）取视频号直播间：是否还在播、开播时间、点赞数、主播和封面，直播结束后还有回放观看人数。微信在这里标为「在线」的数其实是开播以来进过直播间的累计人数，所以放在 total_viewers；此刻在线的人数微信不给，viewers 为 null。微信查不到的直播 ID 返回 not_found，照常收费。 | $0.022 / 次 | `GET /v1/wechat_channels/live/rooms/get` |
| [视频号号内搜索](https://okdata.online/zh/apis/wechat_channels/users/videos/search/?src=gh-wechat-api) | 在一个视频号内按关键词搜它发过的视频：每条带文案、封面、发布时间、时长和点赞数。账号用视频号 ID（v2_…@finder）指定，可从 wechat_channels.search.users 取得。视频 ID（export/…）过一段时间会失效。 | $0.022 / 次 | `GET /v1/wechat_channels/search/user_videos` |
| [视频号视频文件地址](https://okdata.online/zh/apis/wechat_channels/videos/media/get/?src=gh-wechat-api) | 按分享链接取视频号视频的下载地址：视频文件（MP4）、封面和标题。链接带签名，几小时内会失效，取到后请尽快下载。 | $0.022 / 次 | `GET /v1/wechat_channels/get/video_media` |
| [视频号视频转文字](https://okdata.online/zh/apis/wechat_channels/videos/transcript/get/?src=gh-wechat-api) | 按分享链接取视频号视频里说的话：全文和带时间的分段，由视频声音转写。一般 10 到 60 秒出结果，长视频更久；没有人声的视频返回空文本。 | $0.19 / 次 | `GET /v1/wechat_channels/get/video_transcript` |

### 微信搜一搜

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [微信搜一搜综合搜索](https://okdata.online/zh/apis/wechat/posts/search/?src=gh-wechat-api) | 按关键词取微信搜一搜结果：公众号文章和视频号视频混排（type 标明是哪种），可按相关、最新或最热排、按发布时间筛，也可只搜文章或只搜视频。标题或描述、来源账号名称、发布时间；文章带链接（部分带阅读数档位），视频带点赞数和可传给 wechat_channels.videos.get 的 export/ 加密 ID。搜一搜不给账号 ID。 | $0.022 / 次 | `GET /v1/wechat/search/posts` |
| [微信公众号实时查找](https://okdata.online/zh/apis/wechat/accounts/search/?src=gh-wechat-api) | 按关键词在微信搜一搜里实时找公众号和服务号，最像的排前面（后面可能跟着不太相关的）：原始 ID、微信号、名称、简介、头像、是否认证和认证主体、原创文章数。按次计费；不带粉丝和阅读数（要估计值用 wechat_mp.accounts.search）。 | $0.022 / 次 | `GET /v1/wechat/search/accounts` |
| [微信指数](https://okdata.online/zh/apis/wechat/index/keywords/history/?src=gh-wechat-api) | 关键词最近 30 天的微信指数，一天一个数（points[].composite_index）。微信指数是微信综合搜一搜、文章、朋友圈等算出的热度分，不是搜索次数，不能和抖音、小红书的指数比；日期是中国时间（UTC+8）的自然日。 | $0.19 / 次 | `GET /v1/wechat/history/index_keyword` |
| [微信搜一搜推荐词](https://okdata.online/zh/apis/wechat/keywords/related/?src=gh-wechat-api) | 微信搜一搜在搜索框下给一个关键词的联想推荐词，按它列出的顺序，一次约 9 个（不含关键词本身）。只有词和名次，没有指数。 | $0.19 / 次 | `GET /v1/wechat/related/keywords` |
| [微信小程序搜索](https://okdata.online/zh/apis/wechat/miniprograms/search/?src=gh-wechat-api) | 按关键词在微信搜一搜里找小程序，取第一页（约 25 个）：名称、简介、图标、原始 ID 和 AppID（部分品牌小程序不显示）、主体和是否认证、平台显示的最近使用人数（取档位下限，如 10万+ 记为 100000）、是否小游戏。 | $0.19 / 次 | `GET /v1/wechat/search/miniprograms` |

## 快速开始

1. 在 [okdata 控制台](https://okdata.online/zh/signup/?src=gh-wechat-api) 用邮箱注册，拿到 `okd_` 开头的 Key。
2. 调一次接口：

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/wechat/search/posts" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=咖啡店开业'
```

Python 版在 [examples/quickstart.py](examples/quickstart.py)（只用标准库，会顺带演示翻页）：`python3 examples/quickstart.py`。

返回统一的结构：列表在 `data.items`，下一页用 `page.next_cursor` 传回 `cursor`，这次扣了多少钱在 `meta.billing.amount`，平台不提供的字段为 null 并在 `meta.unavailable` 里写明原因。

公众号历史文章不用扫码登录，一条命令取最新一页（这里是人民日报，原始 ID `gh_363b924965e9`）：

```bash
curl -G "https://api.okdata.online/v1/wechat_mp/accounts/articles/list" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'id=gh_363b924965e9'
```

### 真实输出（2026-11-25 实跑）

当天取回 10 篇，最新三篇（发布时间是 UTC）：

```console
2026-11-25 01:20  现场高清大图！神舟二十四号发射圆满成功
2026-11-24 23:35  男子手滑点错账户，100万元转错人了！急得立马报警，民警一句话点醒他
2026-11-24 22:34  领命出征！
花费 $0.02
```

完整响应在 [examples/wechat_mp.accounts.articles.list.json](examples/wechat_mp.accounts.articles.list.json)（10 篇，含标题、摘要、封面、发布时间和文章链接）。要全文，把文章链接传给 `wechat_mp.articles.get`。

## 让 AI 直接用（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

接好以后直接用中文说需求，比如「微信搜一搜综合搜索：咖啡店开业」。AI 会先用免费的 `find`、`describe` 找接口和看价格，再用 `call` 取数据。

## 常见问题

**要登录平台账号吗？** 不用。数据是公开内容，okdata 在服务端获取，你的账号完全不参与。

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新 key 自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-wechat-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-wechat-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-wechat-api

## English

Examples for the okdata WeChat Official Accounts, WeChat Channels, WeChat Search API: 44 live endpoints behind one API key, pay per call from $0.012, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-wechat-api, docs at https://okdata.online/apis/?src=gh-wechat-api, MCP at https://okdata.online/mcp/?src=gh-wechat-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
