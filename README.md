# AgileLens AI — backlog & sprint deck workstation

An AI-assisted delivery workstation for Scrum Masters, Agile leaders and
Product Owners: turn a product page or feature brief into INVEST-style
Jira user stories with BDD acceptance criteria, export them as
Jira-ready CSV, and compile sprint updates into standalone HTML slide
decks and executive memos.

Built by **Balaji Palani** (Senior Scrum Master, CSM®, SAFe® 6 SSM).

**Live:** https://diastudio.onrender.com
(Render free tier — first load after idle can take ~30–60 seconds.
Availability not re-verified at last check; see Limitations.)

**Repository:** https://github.com/layyzee/DiaStudio
(the repo name predates the AgileLens AI product name; the app, package
name `agilelens-ai`, and page title are AgileLens AI.)

---

## Key capabilities

- **"Push to Jira" story builder + RFC 4180 CSV export** — converts the
  active tab/brief into a SAFe-style user story (role–capability–benefit,
  Given–When–Then acceptance criteria, Definition-of-Ready quality gate)
  with one-click download of a Jira-importable RFC 4180 CSV file.
- **SlideKit presentation exporter** — compiles sprint updates into a
  self-contained single-file HTML slide deck with full-screen mode,
  keyboard navigation (←, →, Space), delivery metrics and speaker
  talk tracks.
- **ReportKit delivery memos** — structured status reports with
  clipboard export and Markdown download for stakeholder briefings.
- **URL spec extraction** — paste a product URL into the omnibar; the
  server fetches the page and extracts metadata/content to seed story
  and spec synthesis. (Server-side fetch of a single page — not a real
  browser, and pages that require login or heavy JavaScript may extract
  poorly.)
- **Assistant modes** — named delivery assistants (Agile Delivery
  Copilot, Backlog Synthesizer, Meeting Watcher, SlideKit, Autonomous
  Web Agent, and others) that shape the chat responses for each job.
  These are prompt/persona modes in one app, not independently browsing
  agents.
- **Demo workspace** — the app opens with seeded sample tabs (SAFe
  program board, Jira board, retrospective, docs) so the workflow can
  be explored immediately. Sample content is illustrative.
- **Simulated handoff & sandbox views** — the 2FA/CAPTCHA handoff and
  agent-sandbox telemetry panels are UI simulations for demonstrating
  human-in-the-loop patterns; they do not perform real authentication
  or OS-level sandboxing.

## Quick start

```bash
git clone https://github.com/layyzee/DiaStudio.git
cd DiaStudio
npm install
npm run build
npm start
```

Open **http://localhost:5183**.

For development with hot reload: `npm run dev` (Vite on port 5182).

### Optional AI configuration

Chat responses use OpenRouter when an `OPENROUTER_API_KEY` environment
variable is set on the server. Without a key (or if the provider is
rate-limited), the server falls back to a built-in procedural response
generator, so the app still runs end-to-end — with noticeably simpler
answers. Never commit a real key; set it in your host's environment
settings.

## How it works

- `src/` — React 18 app: top bar/omnibar, sidebar, tab canvas, artifact
  stage, assistant drawer, Jira export modal, agent registry and the
  SlideKit presentation exporter.
- `server/index.js` — Express + WebSocket (`ws`) server exposing
  `/api/health`, `/api/artifacts`, `/api/fetch-page` (URL extraction)
  and `/api/chat` (streamed assistant responses via Server-Sent
  Events), and serving the built frontend.
- `render.yaml` — Render free-tier deployment blueprint.

## Tech stack

- **Frontend:** React 18, Vite 5, Tailwind CSS 3, Lucide icons,
  Canvas Confetti.
- **Backend:** Node.js, Express 4, WebSockets (`ws`), Server-Sent
  Events.
- **Inference:** OpenRouter (optional, bring your own key) with a
  procedural fallback; no paid service is required to run the app.

## Limitations

- Free-tier hosting cold-starts; the live URL may be slow to wake.
- Assistant quality depends on the configured model; the procedural
  fallback is a demo aid, not a substitute for reviewing stories before
  they enter a real backlog.
- URL extraction is a plain server fetch — no login, no real browser
  automation.
- Seeded tabs, handoff and sandbox panels are demos/simulations.
- No test suite or CI yet.

## License

No license file is included, so default copyright applies. Ask before
reusing the code.
