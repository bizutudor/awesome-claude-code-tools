# Awesome Claude Code Tools

Free Claude Code plugins, skills, agents and prompts, each one tested and explained in a 30-second video.
Every entry has the exact install command, copied from the tool's own README.

📺 New tools every day on [Instagram @tudordigitalsystems.en](https://www.instagram.com/tudordigitalsystems/) and [TikTok @claude.code.ai.to](https://www.tiktok.com/@claude.code.ai.to).  
🌐 Made by [Tudor Digital Systems](https://www.tudordigitalsystems.fr): thought by a human, accelerated by AI.

> Comment the **keyword** under the matching video on Instagram and you get the full guide in DM.

## Contents

- [🧩 Claude Code plugins & skills](#claude-code-plugins-skills)
- [🎨 Design & frontend](#design-frontend)
- [🧠 Better code, fewer tokens](#better-code-fewer-tokens)
- [🗺️ Understand any codebase](#understand-any-codebase)
- [🤖 Agents that do the work](#agents-that-do-the-work)
- [📚 Research, writing & marketing](#research-writing-marketing)
- [✍️ Prompts that work everywhere](#prompts-that-work-everywhere)
- [⚡ Dev productivity](#dev-productivity)
- [💸 Free alternatives to paid tools](#free-alternatives-to-paid-tools)

## 🧩 Claude Code plugins & skills

### [Official Claude Code plugins](https://github.com/anthropics/claude-plugins-official) ![stars](https://img.shields.io/github/stars/anthropics/claude-plugins-official?style=social)

Anthropic's official marketplace. Our 4 picks: frontend-design, superpowers, code-review, context7.  
🎬 Video keyword: **PLUGINS**

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install frontend-design@claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install code-review@claude-plugins-official
/plugin install context7@claude-plugins-official
```

### Context7 

Feeds Claude the current, version-specific docs so generated code stops breaking. Add `use context7` to your prompt.  
🎬 Video keyword: **DOCS**

```
/plugin install context7@claude-plugins-official
```

### [Grill Me & Handoff](https://github.com/mattpocock/skills) ![stars](https://img.shields.io/github/stars/mattpocock/skills?style=social)

Grill Me makes Claude interview you before it builds. Handoff moves a long chat into a fresh one without losing anything.  
🎬 Video keyword: **GRILL**

```
# install the grill-me and handoff skills from:
https://github.com/mattpocock/skills
/grill-me I want to ...
/handoff
```

### [Karpathy rules](https://github.com/forrestchang/andrej-karpathy-skills) ![stars](https://img.shields.io/github/stars/forrestchang/andrej-karpathy-skills?style=social)

One CLAUDE.md with Andrej Karpathy's rules: think before coding, simplicity first, surgical changes, verify until it passes.  
🎬 Video keyword: **KARPATHY**

```
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

### [ECC](https://github.com/affaan-m/ECC) ![stars](https://img.shields.io/github/stars/affaan-m/ECC?style=social)

A full harness for Claude Code: skills, memory, security and research-first development in one setup.  
🎬 Video keyword: **TOP5**

```
npx ecc-universal@2.2.3 setup
```

### [gstack](https://github.com/garrytan/gstack) ![stars](https://img.shields.io/github/stars/garrytan/gstack?style=social)

Garry Tan's (CEO of Y Combinator) setup: a CEO, a designer and a reviewer inside Claude Code.  
🎬 Video keyword: **SETUP**

```
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

## 🎨 Design & frontend

### [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) ![stars](https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=social)

Builds a full design system for your product first (layout, colors, fonts, what to avoid), then Claude builds with it.  
🎬 Video keyword: **DESIGN**

```
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

### [Humanizer](https://github.com/blader/humanizer) ![stars](https://img.shields.io/github/stars/blader/humanizer?style=social)

Rewrites text so it stops sounding like AI.  
🎬 Video keyword: **HUMAN**

```
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
```

## 🧠 Better code, fewer tokens

### [Ponytail](https://github.com/DietrichGebert/ponytail) ![stars](https://img.shields.io/github/stars/DietrichGebert/ponytail?style=social)

Makes Claude reuse what exists and write only what's missing. Author's benchmark: 53% less code, 26% lower cost.  
🎬 Video keyword: **PONYTAIL**

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

### [Caveman](https://github.com/JuliusBrussee/caveman) ![stars](https://img.shields.io/github/stars/JuliusBrussee/caveman?style=social)

Shrinks logs, JSON and test output before Claude reads them. Author's test: 33% fewer input tokens per session.  
🎬 Video keyword: **CAVEMAN**

```
/plugin marketplace add JuliusBrussee/caveman
/plugin install caveman@caveman
```

### [ccusage](https://github.com/ccusage/ccusage) ![stars](https://img.shields.io/github/stars/ccusage/ccusage?style=social)

Shows Claude Code tokens and cost by day, session or 5-hour window, from the logs on your machine.  
🎬 Video keyword: **COST**

```
npx ccusage@latest daily
npx ccusage@latest session
npx ccusage@latest blocks
```

## 🗺️ Understand any codebase

### [Graphify](https://github.com/Graphify-Labs/graphify) ![stars](https://img.shields.io/github/stars/Graphify-Labs/graphify?style=social)

Turns your codebase into a knowledge graph Claude can query. Code is parsed locally.  
🎬 Video keyword: **MAP**

```
pip install graphifyy   # double y
graphify install
# then in Claude: /graphify .
```

### [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) ![stars](https://img.shields.io/github/stars/Egonex-AI/Understand-Anything?style=social)

An interactive map of any codebase you can click through and ask questions.  
🎬 Video keyword: **MAP**

```
/plugin marketplace add Egonex-AI/Understand-Anything
/plugin install understand-anything
```

## 🤖 Agents that do the work

### [Sellbird (formerly Harvey)](https://github.com/ethanplusai/sellbird) ![stars](https://img.shields.io/github/stars/ethanplusai/sellbird?style=social)

Open-source outreach agent on Claude Code: finds companies, writes personal emails, handles replies. Nothing is sent without your approval. Respect cold-email law (GDPR in the EU).  
🎬 Video keyword: **CLIENTS**

```
git clone https://github.com/ethanplusai/sellbird.git
cd sellbird
claude   # then: "set up Sellbird for me"
```

### [career-ops](https://github.com/career-ops-hq/career-ops) ![stars](https://img.shields.io/github/stars/career-ops-hq/career-ops?style=social)

Paste a job: it checks if it's still open and fits you, tailors your CV and drafts your answers. You press Submit.  
🎬 Video keyword: **JOBS**

```
npx @santifer/career-ops init
```

### [ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) ![stars](https://img.shields.io/github/stars/ai-job-search-dev/ai-job-search?style=social)

Fork it, fill in your profile, and let Claude evaluate jobs, tailor your CV and prepare interviews.  
🎬 Video keyword: **JOBS**

```
git clone https://github.com/ai-job-search-dev/ai-job-search
cd ai-job-search && claude
```

## 📚 Research, writing & marketing

### [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) ![stars](https://img.shields.io/github/stars/Imbad0202/academic-research-skills?style=social)

Plan, research, write, review, revise. `/ars-plan` asks questions until your paper's structure is clear. Check your university's AI rules.  
🎬 Video keyword: **THESIS**

```
/plugin marketplace add Imbad0202/academic-research-skills
/plugin install academic-research-skills
```

### [Marketing Skills](https://github.com/coreyhaines31/marketingskills) ![stars](https://img.shields.io/github/stars/coreyhaines31/marketingskills?style=social)

Copywriting, SEO and conversion skills built by a real marketer.  
🎬 Video keyword: **MARKETING**

```
npx skills add coreyhaines31/marketingskills -a claude-code
```

### [Last 30 Days](https://github.com/mvanhorn/last30days-skill) ![stars](https://img.shields.io/github/stars/mvanhorn/last30days-skill?style=social)

Researches any topic across Reddit, X and YouTube from the last 30 days.  
🎬 Video keyword: **MARKETING**

```
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```

## ✍️ Prompts that work everywhere

### The 2-examples prompt 

Examples beat descriptions.  
🎬 Video keyword: **EXAMPLE**

```
Here are two examples I like:
1) [example 1]
2) [example 2]
Write 5 more in exactly this style. Match length, tone and structure.
```

### The 4-line template 

Role, context, task, format.  
🎬 Video keyword: **TEMPLATE**

```
You are [role].
Context: [who it's for, what you have].
Task: [exactly what to produce].
Format: [length, structure, tone].
```

### The self-critic line 

Add at the end of any prompt.  
🎬 Video keyword: **CRITIC**

```
Before you give me the final version, list the 3 biggest weaknesses of your first draft, then rewrite it fixing them.
```

## ⚡ Dev productivity

### Git rescue commands 

Undo almost anything.  
🎬 Video keyword: **GIT**

```
git reflog
git switch -c rescue <hash>
git commit --amend --no-edit
git reset --soft HEAD~1
git switch -
```

### VS Code & Windows shortcuts 

The ones we use daily.  
🎬 Video keyword: **SHORTCUTS**

```
Ctrl+D  next match      Alt+Up/Down  move line
Ctrl+P  quick open      Win+V        clipboard history
F2      rename symbol   Ctrl+Shift+L select all matches
```

## 💸 Free alternatives to paid tools

### [Dyad (instead of Lovable / v0 / Bolt)](https://github.com/dyad-sh/dyad) ![stars](https://img.shields.io/github/stars/dyad-sh/dyad?style=social)

Local, open-source AI app builder. Describe the app and it builds it on your own machine. Bring your own AI key, no sign-up.  
🎬 Video keyword: **BUILD**

```
# download for Mac or Windows:
https://www.dyad.sh/#download
```

### [Cline (instead of Cursor, now Grok Build)](https://github.com/cline/cline) ![stars](https://img.shields.io/github/stars/cline/cline?style=social)

Open-source coding agent for VS Code, the terminal and desktop. Edits files across the project, runs commands, asks before every change. Works with any model.  
🎬 Video keyword: **CLINE**

```
npm i -g cline
```

### [n8n (instead of Zapier)](https://github.com/n8n-io/n8n) ![stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social)

Self-hosted workflow automation with 1500+ integrations and built-in AI agents. Fair-code license, needs Docker.  
🎬 Video keyword: **FLOW**

```
curl -fsSL https://get.n8n.io | sh
```

### [Vane, formerly Perplexica (instead of Perplexity)](https://github.com/ItzCrazyKns/Vane) ![stars](https://img.shields.io/github/stars/ItzCrazyKns/Vane?style=social)

Open-source AI answering engine that searches the web and cites its sources, running on your own hardware with Ollama, Claude, OpenAI, Gemini or Groq.  
🎬 Video keyword: **SEARCH**

```
docker run -d -p 3000:3000 -v vane-data:/home/vane/data --name vane itzcrazykns1337/vane:latest
```

### [Coolify (instead of Vercel / Heroku / Netlify)](https://github.com/coollabsio/coolify) ![stars](https://img.shields.io/github/stars/coollabsio/coolify?style=social)

Open-source, self-hosted platform for deploying apps, databases and services on your own server. Nothing is locked behind a paywall.  
🎬 Video keyword: **DEPLOY**

```
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

### [Bruno (instead of Postman)](https://github.com/usebruno/bruno) ![stars](https://img.shields.io/github/stars/usebruno/bruno?style=social)

Open-source, offline-only API client. Collections are plain files in your project, versioned with Git. No cloud sync.  
🎬 Video keyword: **BRUNO**

```
# download:
https://www.usebruno.com/downloads
```

### [Ollama + Open WebUI (instead of ChatGPT)](https://github.com/ollama/ollama) ![stars](https://img.shields.io/github/stars/ollama/ollama?style=social)

Run AI models on your own laptop with Ollama, then add Open WebUI (github.com/open-webui/open-webui) for a ChatGPT-style chat window. Chats stay on your machine.  
🎬 Video keyword: **LOCAL**

```
curl -fsSL https://ollama.com/install.sh | sh
ollama run gemma4
```

### [AppFlowy (instead of Notion)](https://github.com/AppFlowy-IO/AppFlowy) ![stars](https://img.shields.io/github/stars/AppFlowy-IO/AppFlowy?style=social)

The open-source alternative to Notion: an AI workspace where your data stays under your control. Desktop, iPhone, Android, self-hostable.  
🎬 Video keyword: **WORKSPACE**

```
# download for Mac, Windows or Linux:
https://github.com/AppFlowy-IO/AppFlowy/releases
```

### [Penpot (instead of Figma)](https://github.com/penpot/penpot) ![stars](https://img.shields.io/github/stars/penpot/penpot?style=social)

Open-source design platform you can self-host. CSS Grid and Flex layouts, native design tokens, and an MCP server so AI tools can read your designs.  
🎬 Video keyword: **PENPOT**

```
# self-hosting guide:
https://help.penpot.app/technical-guide/getting-started/
```

### [Umami (instead of Google Analytics)](https://github.com/umami-software/umami) ![stars](https://img.shields.io/github/stars/umami-software/umami?style=social)

Open-source, privacy-first web and product analytics with no cookies. Self-host with Docker or use their cloud.  
🎬 Video keyword: **STATS**

```
git clone https://github.com/umami-software/umami.git
cd umami
docker compose up -d
```

### [ComfyUI (instead of Midjourney)](https://github.com/comfyanonymous/ComfyUI) ![stars](https://img.shields.io/github/stars/comfyanonymous/ComfyUI?style=social)

Modular AI engine for images, video, 3D and audio with a visual node graph. Runs locally on Windows, Mac and Linux.  
🎬 Video keyword: **COMFY**

```
# desktop app:
https://www.comfy.org/download
```

### [NocoDB (instead of Airtable)](https://github.com/nocodb/nocodb) ![stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social)

A spreadsheet interface for your database, with Grid, Gallery, Form, Kanban and Calendar views. Starts with one Docker command.  
🎬 Video keyword: **TABLES**

```
docker run -d --name noco -v "$(pwd)"/nocodb:/usr/app/data/ -p 8080:8080 nocodb/nocodb:latest
```

### [Immich (instead of Google Photos)](https://github.com/immich-app/immich) ![stars](https://img.shields.io/github/stars/immich-app/immich?style=social)

Self-hosted photo and video management: automatic phone backup, search by faces and objects, albums and shared albums, mobile and web apps.  
🎬 Video keyword: **PHOTOS**

```
# install guide:
https://docs.immich.app/install/requirements
```

### [Plane (instead of Jira)](https://github.com/makeplane/plane) ![stars](https://img.shields.io/github/stars/makeplane/plane?style=social)

Open-source project management: work items, cycles, modules, views, pages and analytics. Free cloud account or self-hosted.  
🎬 Video keyword: **PLANE**

```
# self-hosting guides:
https://developers.plane.so/self-hosting/overview
```

### [Cap (instead of Loom)](https://github.com/CapSoftware/Cap) ![stars](https://img.shields.io/github/stars/CapSoftware/Cap?style=social)

The open-source alternative to Loom: record screen, camera and mic, get an instant share link, edit with zooms and captions. Imports Loom videos.  
🎬 Video keyword: **RECORD**

```
# download for Mac, Windows or Linux:
https://cap.so/download
```

### [Whisper (instead of paid transcription)](https://github.com/openai/whisper) ![stars](https://img.shields.io/github/stars/openai/whisper?style=social)

OpenAI's open-source speech recognition model: multilingual transcription and speech translation into English, running on your own machine.  
🎬 Video keyword: **WHISPER**

```
pip install -U openai-whisper
whisper audio.mp3 --model turbo
```

## Contributing

Know a free Claude tool that deserves a spot? Open an issue with the repo link and what it does.
Only free, open-source tools, installed from their official repo.

---
⭐ Star this repo to get the new tools first · [Instagram](https://www.instagram.com/tudordigitalsystems/) · [TikTok](https://www.tiktok.com/@claude.code.ai.to) · [tudordigitalsystems.fr](https://www.tudordigitalsystems.fr)
