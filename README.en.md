# OpenClaw SSH Bootstrap Skill

This repository packages a reusable AgentSkill for **deploying OpenClaw to a remote Linux / Ubuntu VPS over SSH**.

The workflow is distilled from a real deployment session, but **all sensitive data has been removed**, including:
- server IPs
- SSH usernames / passwords
- API keys
- Telegram bot tokens
- Gateway tokens
- pairing codes

## Public links

- GitHub repository: `https://github.com/hollowayboy/openclaw-ssh-bootstrap`
- Marketplace asset: `https://openclawmp.cc/asset/s-85b4e23a39d83463`

## What this skill does

This skill is designed for tasks such as:

- reading the official OpenClaw docs before deployment
- probing a remote Linux server over SSH
- installing Node and OpenClaw
- running non-interactive onboarding with **API-key model providers** such as Google Gemini
- setting the requested primary model and fallback behavior explicitly
- configuring the **Telegram bot** channel
- choosing safer defaults for a first VPS deployment:
  - `gateway.bind = loopback`
  - `channels.telegram.dmPolicy = pairing`
  - `channels.telegram.groupPolicy = disabled`
- restarting and verifying the OpenClaw Gateway
- completing Telegram pairing
- redacting secrets when publishing notes or repository artifacts

## Best-fit scenarios

Use this skill for:
- Ubuntu / Debian VPS hosts
- remote deployment over SSH
- API-key model providers, especially Google Gemini
- OpenClaw setups that need Telegram bot access

## Repository layout

```text
openclaw-ssh-bootstrap/
├─ README.md
├─ README.en.md
├─ skill/
│  └─ openclaw-ssh-bootstrap/
│     ├─ SKILL.md
│     ├─ references/
│     │  ├─ linux-vps-workflow.md
│     │  └─ redaction-and-placeholders.md
│     └─ scripts/
│        └─ ssh_run.py
└─ dist/
   └─ openclaw-ssh-bootstrap.skill
```

## Skill contents

### `SKILL.md`
The skill entry point. It defines:
- trigger conditions
- the main deployment workflow
- decision rules for bind mode and pairing mode
- expected outputs

### `references/linux-vps-workflow.md`
A reusable end-to-end deployment reference covering:
- doc reading order
- remote host probing
- install commands
- onboarding command
- Telegram configuration
- restart and verification
- pairing flow

### `references/redaction-and-placeholders.md`
A publication hygiene reference describing what must be redacted and which placeholders to use.

### `scripts/ssh_run.py`
A minimal Paramiko-based SSH helper.
Useful when the local machine does not have `sshpass` and you need a simple password-auth remote command runner.

## Design principles

This skill follows five rules:

1. **Read the official docs first**
2. **Default to safer settings**, especially bind mode on public VPS hosts
3. **Get to a minimal working deployment first** before expanding exposure
4. **Never publish secrets**
5. **Keep the workflow real and reproducible** without inventing commands

## Recommended secure defaults

If the goal is simply to:
- run OpenClaw on a remote server
- connect Google Gemini API
- connect a Telegram bot
- chat with OpenClaw through Telegram

then the default recommendation is:

- `gateway.bind = loopback`
- `dmPolicy = pairing`
- `groupPolicy = disabled`

In most cases this means the OpenClaw Gateway itself does **not** need to be publicly exposed.

## Packaging the skill

If you have the OpenClaw skill-creator tooling available, package it with:

```bash
python scripts/package_skill.py path/to/openclaw-ssh-bootstrap ./dist
```

This repo already includes a packaged artifact:
- `dist/openclaw-ssh-bootstrap.skill`

## Placeholder examples

The docs and example commands use placeholders such as:

- `<SERVER_IP>`
- `<SSH_USER>`
- `<SSH_PASSWORD>`
- `<GEMINI_API_KEY>`
- `<TELEGRAM_BOT_TOKEN>`
- `<GATEWAY_TOKEN>`
- `<PAIRING_CODE>`

## Notes

This is the **public repository version** of the workflow. It preserves the method, experience, and execution order, but does not include live credentials.

It can be extended further to support:
- OpenAI / Anthropic / Moonshot providers
- Discord / WhatsApp / Signal channels
- Tailscale / Tailnet binding
- host hardening steps such as UFW / SSH tightening / fail2ban
