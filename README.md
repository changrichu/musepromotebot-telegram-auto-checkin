# Muse 免费领取机器人操作教程（Muse Skill）

一个给 [Muse](https://muse.ai) 用的自定义 skill：让 Muse 在云端浏览器里扫码登录你的 Telegram 网页版，操作第三方机器人 [@MusePromoteBot](https://t.me/MusePromoteBot) 每日签到攒「机会」，攒够后提交你的 Muse 邀请码助力，并截图报告结果。

## 它能做什么

- 云端浏览器打开 Telegram 网页版，出二维码，你用手机 Telegram 扫码确认登录（手机号验证码经常收不到，扫码是实测走通的路）
- 搜索并核对机器人用户名 `@MusePromoteBot`，防止同名仿冒
- 每日签到（菜单按钮或 `/checkin`），读清连续天数和剩余机会，截图发给你确认
- 机会攒够后，按你确认的邀请码提交助力，确认兑换完成并报告剩余机会
- 自动领取模式（你开启后）：签到后自动领取机会并提交邀请码，不用每次再问，每次仍截图报告
- 你明确要求时，帮你设每日定时签到；没要求绝不自作主张

## 安全边界

@MusePromoteBot 是第三方机器人，不是 Meta / Muse 官方。本 skill 写死了红线：

- 只签到和提交你确认过的邀请码
- 绝不付费、不点广告和外部链接、不交出账号密码
- 不打开其他聊天读消息
- 登录会话在云端浏览器里，你随时能在电报「设置 → 设备」里踢掉

## 安装

把本仓库地址发给你的 Muse，让它安装就行：

> 帮我安装这个 skill：https://github.com/changrichu/musepromotebot-telegram-auto-checkin

Muse 会自己克隆到它的自定义 skill 目录并启用。装好后对它说「帮我电报签到」或「操作 Muse 免费领取机器人」，它就会按 [SKILL.md](SKILL.md) 的流程走：先征得你授权登录 Telegram，再一步步执行。

## 前置条件

- 手机上有 Telegram App 且已登录，能扫码
- 你自己的 Muse 邀请码（要用机会助力时提供给 Muse，不要写进任何公开文件）

## License

MIT
