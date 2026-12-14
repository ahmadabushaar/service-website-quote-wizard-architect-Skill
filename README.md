# Service Website Quote Wizard Architect

Designs a website's service structure, service cards and the multi-step request-a-quote wizard, grounded in UX research.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-AR-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in Arabic; the agent answers in your language.

## Features

- Designs the information architecture of a service website: services, sub-services and how they connect.
- Builds a step-by-step request / quote wizard that asks the right questions per service.
- Researches competitors when useful, then builds the result as working components.
- Fill in the short project-context block once, and it fits any business.

## Example prompts

Just ask in plain language, in any language. For example:

> Design the service structure for an electrician's website

> Build a quote request wizard for my cleaning company

> Turn my long contact form into a step-by-step flow

## What you get

A site structure, the wizard flow with its questions, and ready-to-use components.

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/service-website-quote-wizard-architect-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/service-website-quote-wizard-architect-Skill.git ~/.claude/skills/service-ia-and-request-flow-architect   # Claude Code
git clone https://github.com/ahmadabushaar/service-website-quote-wizard-architect-Skill.git .agents/skills/service-ia-and-request-flow-architect     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## Works well with

- [service-cards-conversion-builder-Skill](https://github.com/ahmadabushaar/service-cards-conversion-builder-Skill)
- [service-website-ux-audit-Skill](https://github.com/ahmadabushaar/service-website-ux-audit-Skill)

## License

MIT.

<div dir="rtl">

## بالعربي

بتبني هيكلة الخدمات بموقعك ونموذج طلب عرض سعر خطوة بخطوة، جاهز للاستعمال.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/service-website-quote-wizard-architect-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
