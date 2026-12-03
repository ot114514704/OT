# Discord 社区内容导出 · GitHub 项目调研

核对日期为 2026 年 12 月 3 日。以下为开源项目与官方文档的索引。

| 项目 | 用途与输出 | 参考 |
|---|---|---|
| DiscordChatExporter | Windows 可用的图形界面和命令行。适合将指定频道或日期范围导出为 HTML、JSON、CSV、TXT，支持附件。GitHub 将 2.48 标为最新版。 | [GitHub](https://github.com/Tyrrrz/DiscordChatExporter) · [发布页](https://github.com/Tyrrrz/DiscordChatExporter/releases/tag/2.48) |
| bot-discord-backup | 社区管理员可用的 Python 备份脚本。通过授权 Bot 读取频道、线程、置顶和附件等数据，保存为 JSONL 与本地媒体。 | [GitHub 与 README](https://github.com/praetorlabs/bot-discord-backup) |
| discord.py | Python Discord API 库，适合实现按频道白名单和日期范围筛选的导出流程。 | [GitHub](https://github.com/Rapptz/discord.py) |

## 教程资料整理

如果用于「概况一」收集交易社区的教程，先请管理员提供明确授权的频道导出。优先保留 JSON 的时间戳、消息 ID、讨论串关系和附件索引，另留 HTML 供人工核对。只需获取本人发送过的内容时，可以申请 [Discord 官方数据包](https://support.discord.com/hc/en-us/articles/360004957991-Your-Discord-Data-Package)。

Bot 读取频道历史需要查看频道和读取历史消息权限，消息正文还受 Message Content 权限控制。Discord 禁止用个人账号做自动化爬取。将通过 API 得到的消息内容用于训练 AI 模型需要 Discord 的明确许可。

[消息 API](https://discord.com/developers/docs/resources/message#get-channel-messages) · [Self-Bot 规则](https://support.discord.com/hc/en-us/articles/115002192352-Automated-User-Accounts-Self-Bots) · [开发者政策](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy)

项目功能以公开 README 和发布页为依据。此快照保存调研笔记与原始来源链接。
