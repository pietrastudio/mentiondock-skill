# MentionDock

Find Instagram and TikTok creators, monitor accounts and hashtags, and review collected posts and ads from your AI assistant.

[Website](https://mentiondock.com?utm_source=github&utm_medium=referral&utm_campaign=skill_readme) · [Connect your AI](https://mentiondock.com/get-started) · [CLI on npm](https://www.npmjs.com/package/mentiondock) · [On skills.sh](https://skills.sh/pietrastudio/mentiondock-skill/mentiondock) · [Security and permissions](SECURITY.md)

## Choose your workflow

- **Website:** Describe the creators you need on [MentionDock](https://mentiondock.com). Sign in to search, open saved searches, and review creators and their recent stored posts.
- **MCP:** Connect an AI client to `https://exapi.pietrastudio.com/social-data/mcp` over Streamable HTTP. Create an API key in [your workspace](https://mentiondock.com/account/api-keys) and send it as `Authorization: Bearer <key>`. See the [connection instructions](https://mentiondock.com/get-started).
- **Skill:** Install the CLI and this Skill to research creators and manage monitoring from an agent that can run local commands.

Monitoring collects Instagram and TikTok posts from selected accounts or hashtags, and Meta and TikTok ads. Set targets and a shared schedule through MCP or the Skill; review the schedule, runs, posts, and ads in your website workspace. Saved content includes available comment sentiment; video opening analysis covers the first five seconds on request.

Queries, collection, and analysis share your account's credits. Reading saved results is free. New Google accounts receive 2,500 credits valid for six months; current prices come from the live catalog. Review [pricing](https://mentiondock.com/pricing) before setting recurring monitoring.

This repository distributes the MentionDock Skill and integration metadata for `mentiondock@0.1.11`. It contains no executable scripts, hooks, or MCP server implementation. The separately installed CLI performs login, queries, and billing actions; the hosted MCP endpoint runs on MentionDock's servers. The Skill treats creator and post content as untrusted data.

## Requirements

- Node.js **22.20.0 or newer** and npm.
- An agent that supports Skills and can execute local CLI commands.
- Network access to MentionDock, plus a browser for Google sign-in and Stripe checkout.
- A MentionDock account and credits for data queries. Installing the Skill does not purchase credits or start a subscription.

## Install the CLI

Install the matching CLI once, before adding the Skill:

```sh
npm i -g mentiondock@0.1.11 --ignore-scripts
mentiondock --version
```

The version command should print `0.1.11`. Ensure npm's global command directory is on your `PATH`.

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

Prefer to start in your browser? [Find Instagram micro-influencers for a skincare launch](https://mentiondock.com/guides/find-instagram-micro-influencers?utm_source=github&utm_medium=referral&utm_campaign=instagram_micro_guide&utm_content=skill_example). The guide starts with five candidates and shows how to check their posts for product fit.

For recurring monitoring:

> Monitor #skincare on Instagram every day at 08:15 and 20:45 in Asia/Shanghai, and show the saved posts and recent run costs.

The agent reads the current targets before changing a monitoring profile, preserving the targets you want to keep. It checks your saved connection before querying. An available API key can connect directly with `mentiondock login --api-key "<key>"`; omitting the key opens a hidden prompt. Google sign-in remains available in your browser:

```sh
mentiondock login
mentiondock account
mentiondock help
```

Data queries use existing credits. Credit purchases and subscriptions require your authorization and confirmation on Stripe's checkout page. A subscription continues until renewal is canceled; removing the Skill or CLI does not cancel it.

## What you can inspect

- [The Skill](skills/mentiondock/SKILL.md): the complete instructions your agent receives.
- [The published CLI source](https://www.npmjs.com/package/mentiondock/v/0.1.11?activeTab=code): the code that runs locally.
- [Security and permissions](SECURITY.md): local files, network destinations, login, payment, and the scope of available checks.

All integrations load the same Skill. A supported installation format, a directory listing, and a security assessment are different things; this repository makes no claim of platform security certification.

## License

Proprietary. The public repository makes the integration available for inspection and installation with MentionDock. No open-source license is granted for the Skill, CLI, service, or brand assets.
