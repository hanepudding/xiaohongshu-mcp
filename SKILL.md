---
name: xiaohongshu-mcp
description: "在小红书上找个人的一手经验帖：搜索笔记、读笔记正文和评论、看作者主页。Trigger：问题明显依赖具体的个人经验（住过、用过、去过、踩过坑），而网页搜索没给出有用结果时；或用户提到小红书、让你去小红书上看看。"
---

# 小红书

工具来自 `xiaohongshu` MCP：`search_feeds` 搜索，`get_feed_detail` 读笔记正文和评论，`user_profile` 看作者主页，
`check_login_status` / `get_login_qrcode` / `delete_cookies` 处理登录。只读。服务在 `http://10.0.0.4:18060/mcp`
（要能访问家中 LAN）。工具不在会话里时，先告诉用户要配置这个 MCP。

## 怎么用

- 先 `search_feeds`，按标题和点赞、收藏、评论数挑几条，再 `get_feed_detail`。读详情要带搜索结果里那条的
  `id` 和 `xsecToken`，看作者主页要带 `userId` 和同一个 `xsecToken`。
- 搜索和读详情都要求已登录。返回「未登录」时调 `get_login_qrcode`，把二维码给用户，等用户用小红书 App 扫码确认后再重试。
- 评论区常比正文更有用：反驳、补充和"后来怎样了"多在评论里。

## 怎么读结果

- 这是个人经验，不是事实：只代表发帖人的一次经历。多条帖子说法一致时才当作规律转述，并说明来源是小红书。
- 小红书软广多：通篇夸、带店名或联系方式、评论区一边倒的，按广告处理。
