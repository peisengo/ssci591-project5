# LA County DMV Office Finder

SSCI 591 · Project 5

这个地图可以查找洛杉矶县的 DMV 办公室。输入名称、地址或 ZIP code，就可以筛选地点；点击列表或地图上的点，可以查看详细地址。

[打开网站](https://la-county-dmv-project5.peisengo.workers.dev/)

## 这次加了什么

这是之前 Project 3 的改进版。Project 5 新增了 **Get directions** 按钮：选中一家办公室后，点击按钮就能在 Google Maps 里查看前往那里的路线。起点在 Google Maps 里选择，这个网站不会获取你的位置。

搜索、地点列表、县界和手机布局是原来就有的功能。

## 网站放在哪里

网站放在 **Cloudflare Workers Static Assets** 上。Cloudflare 负责托管网页，DMV 和 Census 提供地图数据，搜索和筛选在浏览器里完成，路线由 Google Maps 提供。

这种托管方式可以按 PaaS 理解：我负责网页代码和上传，Cloudflare 负责服务器、HTTPS 和网页分发。

## 文件和更新方法

- `index.html`：完整网页，包含样式和脚本，需要联网使用。
- `README.md`：这份项目说明。

部署时，在 Cloudflare 的 **Workers & Pages** 中创建应用，上传包含 `index.html` 的文件夹，再点击发布即可。不需要安装工具或配置数据库。

以后改了网页，就在原项目里点击 **New deployment** 重新上传。GitHub 用来保存和提交代码；修改 GitHub 文件不会自动更新这个网站。只改 README 不需要重新部署。

## 费用和安全

按 2026 年 12 月 3 日的[官方说明](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)，直接提供静态文件的请求免费且不限次数，静态文件存储也没有额外费用。

如果保持现在的静态网站、不增加付费服务，按每月 30 天算：

| 每天访问次数 | 每月访问次数 | Cloudflare 托管费用估算 |
| --- | ---: | ---: |
| 100 | 3,000 | $0 |
| 100,000 | 3,000,000 | $0 |

访问变多会增加请求和流量，但按目前的静态托管规则，不会直接增加 Cloudflare 费用。以后如果加服务端计算、数据库等功能，就需要重新算。外部地图和数据服务的限制要另外考虑。

上传的网页文件是公开的，代码里没有密码或私密 API key。平台用量可以在 **Metrics** 和 **Workers & Pages** 总览里查看。

## 测试情况

电脑和手机都已经打开过网站并加载了 34 个地点，截图中的数量可能随数据更新而变化。Arleta 的路线按钮已打开 Google Maps，目的地与所选办公室一致。

提交前还需要完成手机蜂窝数据测试、请另一个人测试，并根据实际发现的问题做一次改进。

## 来源和致谢

- [California DMV 办公室数据](https://www.arcgis.com/home/item.html?id=ca1d87b21cb14989bf2946976244c3c9)
- [Census TIGERweb 县界数据](https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1)
- [Esri FeatureLayer 示例](https://developers.arcgis.com/javascript/latest/sample-code/intro-featurelayer/)：原地图的参考，使用 ArcGIS Maps SDK for JavaScript 5.1。
- [Google Maps URLs](https://developers.google.com/maps/documentation/urls/get-started)：路线按钮的链接格式。
- 使用 OpenAI Codex / ChatGPT 协助检查代码、添加路线按钮和编写项目说明。

这是课程项目，不是官方 DMV 网站。这里不提供实时等待时间或营业状态，出发前请到 [DMV 官网](https://www.dmv.ca.gov/portal/locations/field-offices/)确认服务和预约信息。
