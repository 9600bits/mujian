# 幕间 Mujian

幕间是一个部署在 Cloudflare Workers 上的单文件影视搜索和播放界面。它可以聚合多个影视源的搜索结果，按年份、类型和地区筛选影片，并在浏览器里保存收藏和观看集数。

## 本次优化

- **界面与品牌**。站名改为「幕间」，加入独立站标和标签页图标。全站使用小米 MiSans，常用字形由 Worker 直接提供。搜索、收藏、影视源管理和播放会切换浏览器标题。
- **首页与搜索**。首页展示《星际穿越》和豆瓣电影 Top 250。250 张海报随 Worker 一起部署，点榜单海报按片名搜索。搜索结果可按相关度、年份或来源数量排序，也可以直接点击结果或收藏中的海报播放。
- **播放和换源**。播放页显示各线路的响应延迟，默认优先尝试测速最快的源。检测到失败或超时时，会尝试有同一集的其他源。视频嵌在第三方网页内时，页面打开后的播放错误可能需要手动换源。
- **弹幕和导航**。站内播放器支持本地弹幕、XML 或 JSON 导入，以及按片名、年份和集数自动匹配在线弹幕。浏览器后退可回到原列表，前进可重新打开对应影片和集数。

## 部署到 Cloudflare Workers

准备 Node.js 和 Cloudflare 账号后，在终端执行以下命令。Wrangler 会引导首次登录。

```bash
git clone https://github.com/9600bits/mujian.git
cd mujian
npx wrangler deploy worker.js --name mujian --compatibility-date 2026-12-01
```

部署完成后，打开 Wrangler 输出的站点地址。`worker.js` 包含页面、API、榜单海报和常用字体资源。收藏、影视源设置和弹幕显示偏好保存在当前浏览器。

## Worker 配置

在 Cloudflare 控制台打开 Worker 的 **Settings → Variables and Secrets**。配置后重新部署即可生效。

| 名称 | 用途 |
| --- | --- |
| `ALLOWED_HOSTS` | 搜索源的域名白名单，以英文逗号分隔。公开部署时可填入实际使用的可信源域名。留空时不启用白名单。 |
| `ALLOWED_ORIGIN` | 允许跨域读取 API 的站点源，例如 `https://app.example.com`。多项用英文逗号分隔，默认允许同源。 |
| `DANMAKU_GATEWAY_URL` | 兼容 `danmu_api` 的 HTTPS 服务地址，建议存为 Secret。服务需要访问路径时将路径写入地址，末尾保留在 `/api/v2` 之前。 |

配置弹幕网关后，站内播放器可以自动查找爱奇艺、腾讯视频、优酷和 B 站弹幕。播放直链时，展开「弹幕」也可以手动粘贴同一集的正片链接。B 站链接或 BV 号可直接查询。 [danmu_api 部署说明](https://github.com/huangxd-/danmu_api#部署到-cloudflare)

## 数据和资源

- 电影名次、评分和海报来自 2026 年 11 月 29 日的榜单快照。 [豆瓣电影 Top 250](https://movie.douban.com/top250)
- 字体使用小米 MiSans，Web 字体子集来自 `misans`。运行中的站点可在 `/assets/misans/license.txt` 查看随包提供的许可。 [小米 MiSans](https://hyperos.mi.com/font/) · [MiSans Web 字体包](https://github.com/dsrkafuu/misans)
- 站内播放器按需加载 HLS.js 以播放 M3U8。片源的可用性和内容由各影视源提供。 [HLS.js](https://github.com/video-dev/hls.js)
