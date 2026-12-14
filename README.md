# Yahya Zekry · The Bear Code 🐻

<div align="center">
  <img src="./img/banner.png" width="60%" style="border-radius: 8px;" />
</div>

<div align="center">

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Inter&size=20&duration=3000&pause=1200&color=62789c&center=true&width=560&lines=Co-founder+%40+SYNAX;Full-stack+Developer;WhatsApp+AI+Agents+%26+n8n+Workflows;Linux+Tools+%26+Android+Apps;Next.js+%26+React+Native)](https://git.io/typing-svg)

**Yahya Zekry** · Full-stack developer · Cairo, Egypt
Co-founder of [**SYNAX**](https://synax.cloud): AI WhatsApp booking and clinic management for clinics in Egypt 🐻
Built with bear-like strength, fueled by: </br>
<img src="./img/monster.png" width="10%" align="top" />

_"Zero sugar, zero fluff, just code that ships"_

</div>

---

I build AI WhatsApp agents for clinics, Linux desktop apps, Android utilities, browser extensions, and Claude Code skills. Mostly tools I got tired of not having. And if I fork your repo, it leaves better than it came.

`Next.js` · `TypeScript` · `Python` · `Supabase` · `n8n` · `Claude API` · `OpenAI API` · `Kotlin` · `Bash`

_"One can in, one shipped tool out"_ 🐻

---

## Building

**[SYNAX](https://synax.cloud)**: AI-powered WhatsApp booking and clinic management. Patients book, confirm, and get reminders 24/7 through a conversational agent in Egyptian Arabic; staff get a dashboard with patient records, calendar sync, and payments. Multi-tenant, offline-capable PWA, n8n as the execution layer.

My slice of it: the clinic **dashboard and CRM** (Next.js + TypeScript), the **Supabase backend** (Postgres schema, row-level security, auth, real-time), and the **n8n workflows** that drive the agent — booking, confirmations, reminders, follow-ups, with Stripe and Google Calendar integrations.

`Next.js 16 · Supabase · Prisma · n8n · WhatsApp API`

## Shipped

| Project | What it is | Stack |
| --- | --- | --- |
| [**LeadsHive**](https://addons.mozilla.org/en-US/firefox/addon/leadshive-google-maps-scraper/) 🐝 | Firefox extension that scrapes Google Maps results to CSV/Excel/Markdown. No result cap, no account, 100% local | WebExtensions |
| [**Monk Mode**](https://github.com/YahyaZekry/MonkMode) ⛩ | Android blocker that actually takes you offline. Blocked apps can't open, lose network, and drop their process | Kotlin · Compose |
| [**Basecamp for Linux**](https://github.com/YahyaZekry/basecamp-linux) 🖥 | Unofficial Basecamp desktop client with native notifications, tray badge, and full BC5 support | Electron |
| [**Odysseus**](https://github.com/YahyaZekry/odysseus) 🏛 | My fork of the self-hosted AI workspace. I built the 3-pane webmail with real-time push, the full RSS reader (nested groups, AI summaries, TTS), agent shell/sudo tooling, the theme system, and automated upstream sync | Python · SSE |
| [**AI Job Hunt Agent**](https://github.com/YahyaZekry/job-hunter-agent) 🎯 | Heavily reworked fork: resume-driven role selection, a real preferences/step-flow dashboard, full posting text instead of summaries, a drafter-reviewer apply stage, and a tailored Typst CV per job with an ATS check | Python · Claude |
| [**Rovyl for Linux**](https://github.com/YahyaZekry/rovyl-linux) 🖱 | Radial launcher for Linux — hold the middle mouse button, aim, release. Ported Rovyl to Wayland and X11 with a C evdev gesture engine, virtual pointer injection, and a full CI build matrix | TypeScript · Electron · C |
| [**Agora RoundTable**](https://github.com/YahyaZekry/Agora-RoundTable) 🎭 | Plugin that builds a persona from anyone's real interviews and writings, then lets you talk to them solo or convene several at once to debate a question | Python · Plugin |
| [**Shamela Linux**](https://github.com/YahyaZekry/shamela-linux) 📚 | Reverse-engineered the frozen Shamela Islamic library app back to source, plus tools to migrate 29,278 legacy books into the Linux build | Python · Qt |

## Open Source

Merged upstream:

- [**omniget**](https://github.com/tonhowtf/omniget): 3 merged PRs (Rust). AppImages installable via Gear Lever, bundled SQLite symbols kept out of the global symbol table, hardcoded Portuguese strings routed through i18n
- [**libreget**](https://github.com/OpenSelena/libreget): 4 merged PRs. GStreamer plugins bundled into the AppImage, local media streaming on WebKitGTK, CSP fix for localhost streams
- [**drawdb**](https://github.com/drawdb-io/drawdb): merged fix resolving foreign keys to existing tables on SQL import
- [**diagram-design**](https://github.com/cathrynlavery/diagram-design): 2 merged docs PRs
- [**freshcart**](https://github.com/abdallaah791/freshcart): 3 merged PRs. Wishlist context wired into the product components, routing cleanup, docs (React)

Open:

- [**odysseus**](https://github.com/odysseus-dev/odysseus): derive button text colour from accent luminance
- [**conky-arabic-support**](https://github.com/faisal-oead/conky-arabic-support): port the config tool from Python 2 to Python 3

## Agent Skills

Skills I wrote because I kept doing the same thing by hand. Packaged as installable `.skill` files.

| Skill | What it does | Repo |
| --- | --- | --- |
| `concise-mode` | Strips narration, preambles, and closings. ~75% fewer tokens, identical reasoning and code | [agent-skills](https://github.com/YahyaZekry/agent-skills) |
| `code-craft` | Minimal-code mode: the least code that solves the task, matched to the codebase's abstraction level, and nothing you didn't ask for | [agent-skills](https://github.com/YahyaZekry/agent-skills) |
| `project-knowledge` | Keeps a `.project-knowledge/` folder per project: one file per concern, an `INDEX.md` that tells a fresh session exactly which files to open | [project-knowledge-skill](https://github.com/YahyaZekry/project-knowledge-skill) |
| `connect` | Real `[[wikilinks]]` from reading notes, pointed at the matching heading. Not embedding similarity | [obsidian-skills](https://github.com/YahyaZekry/obsidian-skills) |
| `vault-check` | Broken links, orphaned attachments, duplicate filenames, unrenamed pasted images. Reports, never auto-fixes | [obsidian-skills](https://github.com/YahyaZekry/obsidian-skills) |
| `kunnasha` | Builds a themed كناشة الفوائد: scattered فوائد from across the vault gathered by facet, each traced to its source | [obsidian-skills](https://github.com/YahyaZekry/obsidian-skills) |

---

<div align="center">

Open for collab!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yahyazekry/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yahyazekry@gmail.com)
[![SYNAX](https://img.shields.io/badge/SYNAX-synax.cloud-1A1F36?style=for-the-badge&logo=googlechrome&logoColor=white)](https://synax.cloud)

<sub>🐻⚡</sub>

</div>
