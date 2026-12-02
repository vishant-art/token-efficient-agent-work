# token-efficient-agent-work

Cut token use with scripts that print pass/fail, cropped screenshots, bulk API jobs, fewer agents and fresh chats.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/token-efficient-agent-work ~/.claude/skills/token-efficient-agent-work
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. The browser examples assume Playwright or Puppeteer; the contact sheet examples assume `ffmpeg` or ImageMagick, if you use them.

## First run

Say to Claude: "We are using too many tokens. Apply token-efficient-agent-work to this project."

You should see a short list of where the tokens go in this setup (always-loaded files, MCP servers, hooks, long chats, agents), an estimate in tokens (characters divided by 4), and specific cuts that keep every quality check.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
