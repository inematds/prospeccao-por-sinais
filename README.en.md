# 📡 Signal-Based Prospecting

[![Signal-Based Prospecting](guia/assets/banner-en.jpg)](https://inematds.github.io/prospeccao-por-sinais/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This is a free kit for people who sell to businesses and want to prospect without blasting cold email lists. The idea is to look for **signals**—public events that show a company may need you now, such as an open job, a product launch, or a new executive—and only then find the decision-maker and write a message that mentions that signal. Claude Code does the heavy lifting using Clay, a company and contact data platform, and delivers a spreadsheet for you to review. You need Claude Code, a Clay account (there's a free plan and a trial), and an afternoon to fill in the context for your business.

## 📖 User guide

Full guide (landing page + step-by-step instructions): **https://inematds.github.io/prospeccao-por-sinais/guia/en/**

## Before you start

- **Claude Code** ≥ 2.1.91 (requires a paid Claude subscription): `curl -fsSL https://claude.ai/install.sh | bash` (Mac/Linux), `irm https://claude.ai/install.ps1 | iex` (Windows) or `npm install -g @anthropic-ai/claude-code` — docs: https://docs.claude.com/en/docs/claude-code/overview
- **A Clay account** (free plan or 14-day trial).
- **git** (or download the [.zip](https://github.com/inematds/prospeccao-por-sinais/archive/refs/heads/main.zip)) and, only for the optional signals skill, **Node.js** (`npx`).

## How much it costs

The guide and the kit are free. You need a paid Claude subscription and a Clay account, which charges by credits: the free plan gives you 100 per month (checked on November 1, 2026). To send the emails, you may have to pay for a domain and a sending tool.

- **🧠 AI:** Claude Code reads your context, runs Clay, writes the messages, and builds the spreadsheet. This uses up your Claude plan's limit.
- **⚙️ Software, no AI:** The kit is just text files. Downloading it, filling in your context, adjusting the signals, and reviewing the spreadsheet by hand doesn't use any AI.
- **🔌 External service:** Clay finds companies, signals, people, and emails, and it uses credits from your account. The 14-day trial gives you 1,000 credits.

## What’s in the kit

This kit helps you find companies that have given a public signal that they may need you and reach the decision-maker with a message that mentions that signal. Here’s what you get:

**The main pieces**

- **[Agent rules (in Portuguese)](kit/CLAUDE.md)**: tells Claude Code to ask for your OK before spending credits, test 10 rows first, and never send anything.
- **[Prompts for the 7 steps (in Portuguese)](kit/prompts/passo-a-passo.md)**: gives you a ready-made prompt for each stage, from the company list to the final spreadsheet, so you control each one.
- **[Single prompt with a finish line (in Portuguese)](kit/prompts/goal-prospeccao.md)**: asks for the whole list at once and tells the agent what must be right in the spreadsheet before it stops.
- **[Signal list](kit/sinais.yaml)**: gathers 7 example signals, in Portuguese, each with an expiration date, a weight, and how to find it; you adjust them to your offer.
- **[Your business context files](kit/contexto)**: store, in 6 templates in Portuguese, your company's profile, offer, case studies, proof points, common questions, and tone of voice.

**What else is included**

- **[Filled-in example](kit/contexto/exemplo)**: shows the 6 context files completed, in Portuguese, for a made-up company, with a sample email, so you can see how to fill them in.
- **[Output spreadsheet template (in Portuguese)](kit/colunas-csv.md)**: explains the 19 columns of the final list, with examples, and which rows should be removed or redone.
- **[LGPD checklist (in Portuguese)](kit/checklist-lgpd.md)**: lists precautions to take under Brazil's personal data law before, during, and after sending; it doesn't replace a lawyer.
- **[Opt-out list](kit/supressao.csv)**: stores the email, date, and reason for anyone who no longer wants to be contacted; it comes empty, and the agent is instructed to honor it.

## The process, from start to finish

Who does what: 🧠 you in Claude Code · ⚙️ Clay/script · 🤖 agent (Claude Code working on its own)

| # | Step | Command | Who |
|---|-------|---------|------|
| 1 | Download the kit and open Claude Code in the folder | `git clone https://github.com/inematds/prospeccao-por-sinais.git` · `cp -r prospeccao-por-sinais/kit ~/minha-prospeccao` · `cd ~/minha-prospeccao` · `claude` | 🧠 |
| 2 | Install the Clay plugin (Claude Code ≥ 2.1.91) | `/plugin marketplace add clay-run/agent-plugins` · `/plugin install clay@clay-plugins` · "Run the clay:setup skill" | 🧠 |
| 3 | Fill in your business context | Edit `contexto/*.md` (template in `contexto/exemplo/`) | 🧠 |
| 4 | Define the signals | Edit `sinais.yaml` · optional: `npx skills add clay-run/clay-skill-creator --skill customer-signal-generator` | 🧠 + 🤖 |
| 5 | ICP: company list (start with 10 rows) | Step 1 of `prompts/passo-a-passo.md` | 🤖 + ⚙️ |
| 6 | Monitor hiring signals | Step 2 | 🤖 + ⚙️ |
| 7 | Research agent (product launch) | Step 3 | 🤖 + ⚙️ |
| 8 | Find decision-makers only when there is a signal (run condition: active signal weights add up to 30 or more) | Step 4 | 🤖 + ⚙️ |
| 9 | Email waterfall + verification | Step 5 | ⚙️ |
| 10 | Contextual message (subject + body mentioning the signal) | Step 6 — or do it all at once with `/goal` (`prompts/goal-prospeccao.md`) | 🤖 |
| 11 | Final CSV for review | `saida/leads-AAAA-MM-DD.csv` (columns in `colunas-csv.md`) | 🤖 |
| 12 | Human review | Read the rows with `revisar = sim` and make corrections | 🧠 |
| 13 | Import into your sequencer and send slowly | Import CSV → campaign; warmed secondary domain, few sends per day, spam complaints < 0.3% | 🧠 + ⚙️ |
| 14 | Suppression | Anyone who asks to opt out goes into `supressao.csv` the same day | 🧠 |

Golden rule (in `kit/CLAUDE.md`): the agent **never spends credits without asking**, **runs 10 rows first**, and **never sends anything**.

## The kit

The kit files are in Portuguese (Claude Code reads them in any language; translate the templates if you prefer).

```
kit/
├── CLAUDE.md                 agent rules (credits, 10 rows, review, opt-out, LGPD)
├── contexto/                 6 templates: perfil-do-negocio, oferta, casos, provas, faq, tom-de-voz
│   └── exemplo/              the same 6, filled in for a FICTIONAL company
├── prompts/
│   ├── goal-prospeccao.md    prompt for /goal with a verifiable finish line
│   └── passo-a-passo.md      one prompt per workflow step
├── sinais.yaml               sample signals with validity window and weight
├── colunas-csv.md            output spreadsheet columns
├── checklist-lgpd.md         practical checklist (not legal advice)
└── supressao.csv             people who asked to opt out
```

## Costs (Clay public documentation, checked on Nov 1, 2026)

- Free: 100 credits/month. 14-day trial: 1,000 credits. Launch plan: from US$ 185/month (2,500 credits + 15,000 actions).
- In the waterfall, the default email and mobile providers return the credit when they don't find a match; mobile is not available on the free plan or trial.
- Source: https://github.com/clay-run/public-docs

## References

- Clay plugin for agents: https://github.com/clay-run/agent-plugins
- Gmail — sender guidelines: https://support.google.com/a/answer/81126?hl=en
- LGPD (Brazil's General Data Protection Law, Law 13.709/2018): https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm · ANPD (Brazil's National Data Protection Authority): https://www.gov.br/anpd

---

Open and free content from [INEMA.CLUB](https://inema.club).