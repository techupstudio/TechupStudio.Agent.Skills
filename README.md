# Techup Studio agent skills

Skills that teach coding agents to integrate Techup Studio's hosted APIs into an app:

| Skill | Covers |
|---|---|
| `techupstudio-auth-api` | Sign-up/sign-in, tokens, OTP and passwordless (account mode), OAuth (incl. X),  passkeys, authenticator app (TOTP), Telegram, sessions and back-channel logout, verifying tokens |
| `techupstudio-payments-api` | Receiving and paying out (mobile money, bank, card, cash), statuses and callbacks, settlement accounts, account-name lookup and Ghana Card / Voter ID checks, mandates, subscriptions, ledger, fees |
| `techupstudio-push-api` | Sending SMS, email and mobile push, delivery callbacks, the SMS log, limits, SMS credits and sender IDs |
| `techupstudio-media-api` | Storing user files: multipart, base64 and pre-signed uploads, public links, deletes, upload callbacks, image and video thumbnails |

Each skill is a folder with a short `SKILL.md` (rules and "which endpoint do I need") and one reference file per
topic. They point at the live docs and OpenAPI specs for exact fields, so they stay correct as the APIs change.

## Claude Code

```bash
claude plugin marketplace add techupstudio/TechupStudio.Agent.Skills
claude plugin install techupstudio@techupstudio
```

Or from a local checkout: `claude plugin marketplace add ./TechupStudio.Agent.Skills`.

The source is Azure DevOps (`frontend/TechupStudio.Agent.Skills`); `github.com/techupstudio/TechupStudio.Agent.Skills`
is a public mirror of it. Commit to Azure, not GitHub.

## Other agents

- Copy `plugins/techupstudio/skills/<skill>/` into the agent's skills or rules folder (the `SKILL.md` format with
  YAML frontmatter is read by several agents), or paste `SKILL.md` into its instructions and keep the reference files
  next to it.
- Agents that browse can use the docs directly: `https://platform.techupstudio.com/llms.txt` lists every guide and
  API reference as Markdown.

## Rules for editing

- Write for people integrating an app, not for people running the services: no server configuration, infrastructure,
  database or provider internals, and no dashboard-only endpoints.
- The live OpenAPI specs are the source of truth for paths and fields; the public guides at
  `https://platform.techupstudio.com/docs` for behaviour.
- Bump `version` in `plugins/techupstudio/.claude-plugin/plugin.json` when skills change.
