# MentionDock

查找 Instagram 与 TikTok 创作者，持续监控品牌账号、标签和广告，读取已保存的帖子、评论情绪与视频开头分析。

[Website](https://mentiondock.com) · [CLI on npm](https://www.npmjs.com/package/mentiondock) · [On skills.sh](https://skills.sh/pietrastudio/mentiondock-skill/mentiondock) · [Security and permissions](SECURITY.md)

This repository distributes the MentionDock Skill and agent integration metadata, with an explicit boundary for handling untrusted creator content. It contains no executable scripts, hooks, or MCP servers; the separately installed CLI performs login, data queries, and billing actions.

本 Skill 配套 `mentiondock@0.1.10`。现有找人、登录、积分与付款恢复继续可用，新增监控配置、运行记录、帖子和广告查询，以及按需视频前 5 秒分析。配置使用一组 cron 规则和用户所在的 IANA 时区，返回真实下次运行时间。

监控在服务端按排期持续执行，使用所属账户的现有积分；读取已有内容和分析免费。首次新建 Google 账号获赠 2,500 积分，有效期六个月。商品金额和各项消费费率从实时目录读取。

AI 保留完整查询结果，按用户目标读取必要证据并交付推荐。新增、暂停或调整监控前先读取当前完整目标列表；购买积分与订阅继续使用用户授权及 Stripe 页面确认。

## Requirements

- Node.js **22.20.0 or newer** and npm.
- An agent that supports Skills and can execute local CLI commands.
- Network access to MentionDock, plus a browser for Google sign-in and Stripe checkout.
- A MentionDock account and credits for data queries. Installing the Skill does not purchase credits or start a subscription.

## Install the CLI

Install the matching CLI once, before adding the Skill:

```sh
npm i -g mentiondock@0.1.10 --ignore-scripts
mentiondock --version
```

The version command should print `0.1.10`. Ensure npm's global command directory is on your `PATH`.

`--ignore-scripts` skips the CLI package's automatic Skill installation. Choose one of the following installation methods to let your agent manage its own copy of the Skill.

## Add the Skill

### Skills CLI

For Codex and other agents supported by the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add pietrastudio/mentiondock-skill --skill mentiondock
```

Choose the agent and installation scope in the installer. Review the [Skill instructions](skills/mentiondock/SKILL.md) before installation.

### Claude Code

Add MentionDock's publisher-maintained marketplace, then install the plugin inside Claude Code:

```text
/plugin marketplace add pietrastudio/mentiondock-skill
/plugin install mentiondock@mentiondock
```

This is MentionDock's own marketplace. Availability through this installation method does not mean the plugin has been listed in Anthropic's official directory or certified by Anthropic.

### Gemini CLI

Run this command in your terminal:

```sh
gemini extensions install https://github.com/pietrastudio/mentiondock-skill
```

Restart Gemini CLI after installation. The extension exposes the same `skills/mentiondock/SKILL.md` through Gemini CLI's [extension format](https://geminicli.com/docs/extensions/reference/#agent-skills). It installs no MCP server or hooks.

## Use MentionDock

Start a new agent session after installing, then ask:

> Use MentionDock to find 10 skincare creators on Instagram with 10,000 to 100,000 followers, and compare their recent stored posts.

持续监控也可以直接描述：

> Monitor #skincare on Instagram every day at 08:15 and 20:45 in Asia/Shanghai, and show the saved posts and recent run costs.

The agent checks your saved connection. An available API key can connect directly with `mentiondock login --api-key "<key>"`; omitting the key opens a hidden prompt. Google sign-in remains available in your browser:

```sh
mentiondock login
mentiondock account
mentiondock help
```

Data queries use existing credits. Credit purchases and subscriptions require your authorization and confirmation on Stripe's checkout page. A subscription continues until renewal is canceled; removing the Skill or CLI does not cancel it.

## What you can inspect

- [The Skill](skills/mentiondock/SKILL.md): the complete instructions your agent receives.
- [The published CLI source](https://www.npmjs.com/package/mentiondock/v/0.1.10?activeTab=code): the code that runs locally.
- [Security and permissions](SECURITY.md): local files, network destinations, login, payment, and the scope of available checks.

All integrations load the same Skill. A supported installation format, a directory listing, and a security assessment are different things; this repository makes no claim of platform security certification.

## License

Proprietary. The public repository makes the integration available for inspection and installation with MentionDock. No open-source license is granted for the Skill, CLI, service, or brand assets.
