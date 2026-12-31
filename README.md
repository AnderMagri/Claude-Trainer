# Claude Trainer

A step-by-step course that takes someone with **no AI experience** to the point where they can pass the
*Claude Certified Associate – Foundations* exam and build and deploy simple AI solutions for small businesses.

- **Live artifact (share this):** https://claude.ai/artifact/AYd37GNtmYY9t7m9sRAdhF
- **Languages:** English and Hebrew (switch any time at the top). The Hebrew text is written simpler and shorter on purpose,
  with a "small dictionary" of English terms in every lesson, because the exam and the tools are in English.
- **Works on phones first:** bottom tab bar, large touch targets, no sideways scrolling.
- **Look:** black and grey, with the seven lines coloured like a sunset, from sun-gold (Line 1) to dusk violet (Line 7).
  Dark is the default. Learners switch to light (ghost white, grey text) with the sun/moon button in the top bar, or choose
  Dark, Light or "Like my device" in Settings.

> Independent study course. Not made by, affiliated with, or endorsed by Anthropic.

## The journey

The course is drawn as a transit map: each **line** is a module, each **station** is a lesson.

| Line | Title | Lessons |
|---|---|---|
| 1 | How AI like Claude works | What an LLM is · Tokens and the context window · How Claude was made · Apps, plans and models · Your first conversation · Prompting basics · Checking and improving answers · Using AI responsibly (Usage Policy, RSP, AI Fluency) · Plans, privacy and your data |
| 2 | Power user | Projects · Memory, styles and personal settings · Artifacts · Advanced prompting · Strategies: let Claude interview you · Tools and connectors · Claude in Microsoft 365, Adobe and everyday apps · Skills (use, find, create, improve) · MCP · Research with Claude · Creative work (stories, books, poems, your own style) · The right tool for each job · Workshop |
| 3 | Agents at work | How agents work (workflow patterns) · Long tasks and scheduled jobs in Claude (formerly Cowork) · Claude Code in depth (with an optional editor section on Cursor) · The shared brain (one team folder or Git repo) · Browser agents · QA with Claude (parallel testers) · Many agents, many models: Orca |
| 4 | FDE basics | What an FDE does · The terminal · Git and GitHub · How web apps work · The Claude API · Tools, vision and structured output · Building chatbots · Deploying · Keep it fresh: automatic and scheduled updates (optional) · AI solutions clients can trust · Capstone |
| 5 | Design with Claude | Design basics · Design systems and tokens · Claude Design · Figma and MCP · Paper, Orca and agent-native tools · Reviewing AI-made designs · Workshop |
| 6 | Claude at work | Map a workflow · One solution for the whole team · Playbooks: the office, the design studio, clinics/shops/services · Rolling out AI to a team |
| 7 | Exam simulation | Know your exam · How to answer scenario questions · Domain review · The full exam simulation |
| + | Extras: real-world builds (bonus) | Team tracker artifact · Morning inbox triage · Website lead form → Claude → Slack · Receipts → spreadsheet · Page watch with pull requests · Docs → help site with Q&A · Install your web app on phones (PWA) · Hugging Face · Image generation (Krea, Midjourney and more) · Gallery of useful links (incl. model rankings) |
| Final stop | Exam tab | Full simulation (60 questions weighted by the 7 domains, 120-minute timer, flags, review screen), quick 20, practice by domain, retry-my-mistakes |

The **Extras** section (`m8.js`, `extra: true`) sits after the exam station on the map. It does not count toward progress
or the completion card. Its code samples are the runnable files in `examples/`, and `scripts/build-extras.mjs` rebuilds
`content/m8.js` from them.

Lines run in order of their `n` number (in each content file), not their file name: `m6.js` is Line 3, `m3.js` is Line 4, `m4.js` is Line 5, `m7.js` is Line 6 and `m5.js` is Line 7.

Very advanced stations (Orca, Paper and agent-native tools, automatic updates) carry an **Optional** tag: `optional: true` on the lesson.

Every lesson has: a short summary, goals, key-idea cards, diagrams, an interactive exercise, a quick check, and a notes box.

### Interactive parts

- **Terminal simulator** with missions: files (`pwd`, `ls`, `cd`…), **Git** with a live history graph, `npm`/Vite,
  **Vercel** deploys, **Claude Code** (`claude`, `/init`, `claude mcp add`), **curl calls to the Claude API**
  (with realistic error messages), working in a **team brain** repository, and a **QA run** with Playwright MCP,
  parallel testers and `npx playwright test`. Tap-to-insert command chips so it works on a phone.
- Next-word predictor with a randomness slider, token counter, prompt builder, MCP config builder with a diagram,
  agent-loop walkthrough, API request builder with cost, monthly cost calculator, "spot the hallucination" checker,
  card-sorting games, and a **folder explorer** that shows how a shared brain is organised.
- Design tools: a WCAG **contrast checker**, a **design-token playground** that outputs CSS variables and
  DTCG-format JSON, a **Figma-to-code mission** in simulated Claude Code (Figma MCP: design context, variables,
  screenshot comparison), and a design-review spot-check.
- Exam tools: an **answer-elimination drill**, and an **exam simulation** with a 2-hour timer, flags and an
  exam-style review screen before you submit.
- **Practice with real Claude:** inside claude.ai the chat and prompt-builder widgets send prompts to Claude
  (on the viewer's own account, after they allow it). Everywhere else they show a sample answer and an "Open in Claude" button.

### Study tools

- Progress tracker (rings and filled stations), **Continue where you stopped**, and **bookmarks** that mark an exact spot.
- **Select any text** in a lesson to highlight it, add a note, save it, copy it, or (inside claude.ai) send a comment to you, the author.
- **Notebook** with highlights, lesson notes, saved key ideas, bookmarks and free pages. Search it, copy everything as Markdown,
  or save it as a file.
- Listen button (read-aloud) where the viewer's Claude app supports it. Text size setting.
- **Named backups:** type a name and save a snapshot of all progress. Inside claude.ai it is saved in the learner's
  private space in their account; elsewhere in the browser. Restore or delete any backup, download it as a `.json`
  file, or restore from a file.
- Backup code to move progress to another device.

## Where learners' progress is saved

- Always in the learner's browser (localStorage).
- Inside claude.ai, for signed-in people who can use the page (Contributor or higher), it is also synced to their own
  **private** space in the artifact's database (`data/users/<their id>/state`). Nobody else, including you, can read it.
- People who only have view access (for example someone outside your organization opening a public link) keep progress in
  their browser. The Settings page tells each learner which mode they are in and offers a backup code.

## Sharing

The artifact starts **private**. To share it, open it on claude.ai and use the **Share** menu. Choose who can open it
(people in your organization, specific people, or a public link). To let learners sync progress to their account,
give them at least Contributor access.

## Project layout

```
index.html          Page shell: markup, the stylesheet links and the script tags (published as the artifact page)
css/tokens.css      Design system: black-and-grey neutrals, sunset line colours, fonts, light and dark themes
css/app.css         Components and layout (uses only the variables from tokens.css)
assets/stickers/    Character stickers (transparent, no outline): sheet.webp plus one file per pose;
                    chat-robot is on the Hebrew home page
assets/stickers/robot/  One robot sticker per line, plus the home sticker, for the English edition (no people)
assets/stickers/lines/  One sticker per line for the Hebrew edition; sheet-lines.webp is the full set.
                    Made with Krea (GPT Image) using the character sheet as reference: dark chocolate-brown hair,
                    warm brown eyes, black leather jacket over a cream knit sweater
assets/stickers/source/  Full-resolution (4K) sheets from Krea, kept as the source for re-cutting
scripts/cut-stickers.py  Cuts a transparent sheet into one file per sticker (Python: Pillow, numpy, scipy)
js/core.js          Helpers: escaping, inline markdown, icons
js/icons.js         Icon paths, generated by scripts/build-icons.mjs (do not edit by hand)
assets/icons/       The Lucide SVG icons the course uses, with their ISC licence
js/app.js           Engine: routing, language switch, progress, highlights, notebook, quizzes, exam, saving
js/widgets.js       Interactive widgets and the terminal simulator
content/ui.js       Interface text (EN + HE) and the exam domains with weights
content/m1.js       Line 1 lessons (how AI works)
content/m2.js       Line 2 lessons (power user)
content/m6.js       Line 3 lessons (agents at work)
content/m3.js       Line 4 lessons (FDE basics)
content/m4.js       Line 5 lessons (design)
content/m7.js       Line 6 lessons (Claude at work)
content/m5.js       Line 7 lessons (exam simulation)
content/m8.js       Extras: real-world builds (generated by scripts/build-extras.mjs)
examples/           Runnable code for the Extras recipes (lead form, receipts, page watch, help site, PWA)
content/exam.js     125-question bank (mock: false = extras kept out of mock exams; m = which line quiz uses it)
content/glossary.js Glossary
scripts/validate.mjs  Checks every lesson and question has both languages and valid answers
scripts/build.mjs     Builds dist/ for static hosting (Vercel, Netlify, GitHub Pages)
scripts/build-icons.mjs  Rebuilds js/icons.js from assets/icons/ (the name map is at the top of the file)
vercel.json         Vercel settings (build command and output folder)
```

## Editing the course

All words live in `content/`. You can ask Claude (in Claude Code or on claude.ai with this repository) to make changes,
for example: *"In lesson 2.6 add a paragraph about the Notion connector, in English and simple Hebrew."*

A lesson looks like this:

```js
{
  id: 'm1-l2', minutes: 8, domains: ['d4', 'd7'],
  title: { en: 'Tokens and the context window', he: 'טוקנים וחלון ההקשר' },
  tldr:  { en: '…', he: '…' },
  goals: { en: ['…'], he: ['…'] },
  terms: [['Token', 'טוקן: …']],          // shown only in Hebrew
  blocks: [ /* see below */ ],
  check: [ /* quick-check questions */ ]
}
```

Block types you can use in `blocks`:

| Type | Fields | Shows as |
|---|---|---|
| `p`, `h`, `h3`, `quote` | `en`, `he` (text) | paragraph, heading, sub-heading, pull quote |
| `list`, `steps` | `en`, `he` (arrays) | bullets, numbered steps |
| `callout` | `kind` = analogy, tip, warn, exam, simple, try, note | coloured box |
| `key` | `{title, body}` | key-idea card with a Save button |
| `table` | `{head: [...], rows: [[...]]}` | table |
| `compare` | `{badT, bad: [...], goodT, good: [...]}` | weaker vs stronger |
| `flow` | `{title, steps: [{t, d, ic}], loop}`; add `h: true` for horizontal on wide screens | step diagram |
| `stack` | `{title, items: [{label, v, c}], note}` | stacked bar |
| `cards` | `[{title, tag, body, c}]` | card grid |
| `code` | `lang`, `file`, `code` | code box with Copy |
| `prompt` | `en`, `he` (prompt text), optional `label` | prompt box with Copy and "Try in Claude" |
| `checklist` | `id`, `title`, `en`, `he` | ticks that are saved |
| `quiz` | `q` (a question object) | inline question |
| `widget` | `name`, `cfg` | interactive widget |

Text supports `**bold**`, `*italic*`, `` `code` `` and `[links](https://…)`.
To point to another station, write `[[m6-l3]]` (shows as "3.4") or a whole line as `[[m6]]` (shows as "Line 3").
The numbers update by themselves if lessons move, and the validator reports any reference that points nowhere.

**Lesson and line IDs are permanent.** Learners' progress, notes and bookmarks are saved by ID, so to move a lesson,
move its object to another file or position and keep its `id`. Never reuse an old ID for different content.
A block with only `he` appears only in Hebrew (extra help). Questions use `a` for the index (or indexes) of the right options.

After editing, run:

```bash
node scripts/validate.mjs
```

## Updating the live artifact

The artifact is published from this repository. In a Claude session that has this repo, ask:
*"Republish the Claude Trainer artifact at https://claude.ai/artifact/AYd37GNtmYY9t7m9sRAdhF from index.html with all the css/, js/ and content/ files."*
If you add a new content file, also add its `<script>` tag at the bottom of `index.html` and its name in `scripts/validate.mjs`.
The link stays the same, and learners' saved progress is kept.

## Deploying elsewhere (optional)

The same files run as a normal website, saving progress in the browser.

- **Vercel:** import this repository on vercel.com. `vercel.json` already sets the build (`node scripts/build.mjs`) and output (`dist`).
- **Any static host / GitHub Pages:** run `node scripts/build.mjs` and publish the `dist/` folder.
- **Locally:** `node scripts/build.mjs`, then open `dist/index.html` through a local server, for example `cd dist && python3 -m http.server`.

## Changing the look

All colours live in `css/tokens.css`. Each line colour has four values: the colour itself (`--l3`), a darker or lighter
version for text (`--l3-ink`), a soft tint for backgrounds (`--l3-soft`) and the text colour that reads on it (`--on-l3`).
Change them in both the light block and the two dark blocks, and keep text contrast at 4.5:1 or more.

## Accuracy notes

Claude models and prices, Claude Design, structured outputs, Claude Code commands and the AI market map were checked on 31 December 2026; everything else was checked in November 2026. Public study guides report a new exam guide (v1.1, 7 December 2026: 70 questions, six domains). It is not confirmed against Anthropic's official guide, so the exam section still teaches the earlier format. The redesigned Projects (one conversation with threads, beta since September 2026) and the Ultra plan were added on 25 November 2026 from code.claude.com/docs and support.claude.com. The exam domains and weights come from public
2026 study guides (Prompting 14%, Output Evaluation 21%, Solution Design 16%, Model Selection 12%, Configuration 12%,
Responsible Use 15%, Troubleshooting 10%). Check Anthropic's official certification page and docs
(platform.claude.com/docs) before relying on them.

Design and agent tools (Lines 3 and 5) move fastest. Facts used: Claude Design launched April 2026 and moved into Claude as an artifact type in December 2026 (every plan,
team design systems, export to PDF/PNG/ZIP; Slides decks export to PowerPoint); Figma's official MCP server (remote and desktop; tools such as
`get_design_context`, `get_variable_defs`, `get_screenshot`, Code Connect); Paper (paper.design, HTML/CSS canvas with an
MCP server via Paper Desktop); Orca (onorca.dev, desktop app for parallel coding agents in Git worktrees); DTCG design
tokens format 2025.10; Cowork (launched January 2026, merged into the regular Claude app on 16 September 2026); Cursor 3 (April 2026, agent-first editor); Playwright MCP
(`claude mcp add playwright npx @playwright/mcp@latest`). Plan names, privacy settings and admin features (SSO, SCIM,
audit logs) change often too. Re-check these before teaching a client.

## Lesson tools

Every lesson has four tools under its title:

- **Bookmark** saves the exact place.
- **Listen** reads the lesson aloud, one part at a time with a short pause between parts, and outlines the part being read (claude.ai only).
- **Contents** opens a bottom sheet with the lesson's sections, to jump to any part.
- **Ask Claude** opens a small chat about the open lesson. It uses the artifact `sample` capability, so it runs on the reader's own Claude account; the lesson text and the short conversation are sent with each question. Outside claude.ai the question opens in a new Claude chat instead.

Lessons flagged `optional: true` show an "Optional" badge on the map and at the top of the lesson. Use it for advanced topics and third-party apps (Orca, Paper, Figma MCP, QA with Playwright, API tools, scheduled updates).

## Icons

Icons are [Lucide](https://lucide.dev) (ISC licence), drawn at a 1.5 stroke. To add one: copy its SVG into `assets/icons/`,
add a `name: 'file-name'` pair to `MAP` in `scripts/build-icons.mjs`, and run `node scripts/build-icons.mjs`.

## Settings: colours, update status and stickers

- **Colours:** dark, light or "like my device", chosen in Settings (there is no button in the top bar).
- **Palettes:** Sunset (default, in `css/tokens.css`), Ocean and Forest. The extra palettes are generated by
  `node scripts/build-palettes.mjs`, which writes `css/palettes.css` and prints a contrast check
  (text ≥ 4.5:1 on its tinted background and on the page, line colours ≥ 3:1 on the page, in both modes).
- **Update status:** the top of Settings shows "Up to date", the last update and the next monthly check.
  The last update date is `CT.meta.lastUpdate` in `content/ui.js`; the monthly check updates it.
- **Stickers (secret):** in Settings, tap anywhere in the "About this course" box 7 times to turn the stickers on; a "Show stickers" switch then appears in that box to turn them off.
  It is saved per reader.

## AI market map (Extras)

The "AI market map: who's who" station shows the main AI companies and the others, in four tabs (chat AI, images,
video, build & code), with each company's best model and an independent score from Artificial Analysis
(Intelligence Index for chat models, arena Elo for images and video; build tools have no shared score).
Rows sort by score, company or model, and open to a short description and a link.

- Data: `content/market.js` (`CT.market`): `checked` date, sources, tabs and items, with blurbs in both languages.
- Logos: `assets/logos/` (company marks, shown only to identify each company). Items without a logo show an initial.
- The monthly check refreshes the scores, the best model of each company and the `checked` date.

## Interactive widgets added for deeper, hands-on lessons

- `decide` — answer a few questions and get a recommended solution (apps, steps). Config: `questions` with options that add
  points to `results`; the result with most points wins. Used in [[m7-l7]] to choose how to deliver a team pipeline.
- `imgprompt` — builds an image prompt from subject, scene planes, shot, angle, lens, film stock, light, style and ratio.
- `market` — the AI market map (data in `content/market.js`).

## Line 6 · Writing with Claude (optional)

`content/m9.js` (id m9, shown as Line 6, colour `--l7`): the writer's method, teaching Claude a literary style and your
own voice (voice sheet + rules builder), books (story bible, chapter summaries, revision passes), short stories (story
card), poetry (forms, workshop steps), getting unstuck (a "what kind of stuck" picker and ten techniques), and working
as a professional writer. Claude at work is now Line 7 and the exam simulation Line 8; Extras are n 9.

## Robot illustrations in lessons

`assets/illustrations/robot/` holds the course robot in six poses (git, webapp, tools, agent, qa, chat), made with Krea
from the robot stickers as reference (source sheet: `assets/stickers/source/robot-lessons-4k.webp`). Lessons show them
with an image block: `{ t: 'img', src: 'assets/illustrations/robot/git.webp', alt: { en, he } }`. Unlike the stickers,
these are always visible.
