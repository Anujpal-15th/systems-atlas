# Handoff guide: Systems Atlas

Everything a new person (or AI agent) needs to pick this project up and keep going.

## 1. What this is

**Systems Atlas** is an interactive system-design course: 76 lessons in 11 modules. Each lesson is a step-by-step animated isometric diagram (blocks, connections, moving request/response dots, status tags) with an explanation panel, metric tiles, a quiz, and cheatsheet terms. There are also Practice (quizzes), Design Lab (12 case-study exercises) and Cheatsheets pages.

- **Live site:** https://systems-atlas-course.vercel.app (also systems-atlas-lac.vercel.app). Not `systems-atlas.vercel.app`, which is someone else's app.
- **Repo:** https://github.com/Anujpal-15th/systems-atlas (branch `main`)
- **Hosting:** Vercel project `systems-atlas` (team "anujpal-15th's projects"). Every push to `main` deploys automatically in about a minute. Deployment Protection (Vercel login) is turned off on purpose.
- **Inspiration:** the look and the animation timing were reverse-engineered from https://designed-to-scale.vercel.app with the REA toolkit. All lesson text, diagrams and code here are original.

## 2. Run it locally (2 minutes)

No dependencies, no build tool. You need Node.js (22.23+ or 24.22+).

```bash
git clone https://github.com/Anujpal-15th/systems-atlas.git
cd systems-atlas
node scripts/build.mjs        # validates all 76 lessons and regenerates course.js
node scripts/serve.mjs        # http://127.0.0.1:5180
```

Opening `index.html` directly from disk also works.

## 3. How the code is organised

| Path | What it is |
|---|---|
| `index.html` | Page shell. Strict Content-Security-Policy: no inline scripts or inline `style=` attributes in HTML strings. Setting `el.style` from JS is fine. |
| `app.js` | The whole app: hash router, sidebar, lesson player, the diagram renderer (`rx*` functions), Practice, Design Lab, Cheatsheets, search, keyboard shortcuts. |
| `styles.css` | Design tokens (light and dark), layout and responsive rules. Later rules at the bottom override earlier ones. |
| `theme.js` | Applies the saved light/dark theme before first paint. |
| `course.js` | **Generated** by `scripts/build.mjs`. Never edit it by hand. |
| `content/catalog.json` | Course outline: modules, then lessons (slug, title, scope). |
| `content/lessons/<slug>.json` | One file per lesson. The format is in `content/SCHEMA.md`. |
| `scripts/build.mjs` | Validator and bundler. `node scripts/build.mjs <slug>` validates one lesson without writing. |
| `fonts/` | Self-hosted Inter, Space Grotesk and JetBrains Mono (OFL licences included). |
| `docs/` | `ARCHITECTURE.md`, `memory.md` (decision log), `conversation.md` (record of the agents that wrote and reviewed content), `TODO-next.md` (open items). |

### The diagram renderer (`rx*` in app.js)

- **Geometry:** isometric projection `j(x,y,z) = [14(x+y), 7(x-y) - z]` on a 28×14 grid. Nodes with `gx`/`gy` are pinned to grid cells (lesson 1 pins all of its nodes). Nodes without them are placed automatically from their `x`/`y` percentages and nudged apart.
- **Step changes** are diffed by id, using timings measured from the reference site: exit 420 ms, move 820 ms, enter 680 ms with overshoot, camera glide 820 ms, link draw 560 ms. The full spec is in the private `evidence/animation-spec.md`; see section 7.
- **Packets:** dots at about 155 units/s. Requests are orange and responses bounce back green; handshakes are small pings; async and replication messages are squares; failures end in a red burst. They repeat until the step changes.
- **Progressive reveal:** a node appears at the first step where it is in `focus` or in a flow.
- **Camera:** frames the visible blocks plus their pills, chips and link labels.
- **Desktop zoom:** the lesson screen is tuned for a 1920 px-wide viewport and scaled uniformly on smaller screens (`applyZoom`). On 125% Windows scaling the viewport is 1536 px, giving a zoom of 0.8.

## 4. Editing or adding a lesson

1. Add it to `content/catalog.json` if it's new.
2. Edit `content/lessons/<slug>.json`, following `content/SCHEMA.md`. Each step has `body`, `idea`, `caption`, `focus` (node ids), `flows` (`{from,to,kind,label}`), optional `chips` (status tags) and `metrics`.
3. Keep the text, flows, chips and metrics consistent: the text must describe exactly what the animation shows, and numbers must match across body, metric tiles and chips.
4. Run `node scripts/build.mjs`. It must print `built course.js: 76/76 lessons`.
5. Check the lesson in the browser on desktop and in dark mode.

Main limits: body 60–700 characters, caption 110 or fewer, flow label 18 or fewer, chip text 22 or fewer, 4 chips or fewer per step.

## 5. Ship a change

```bash
node scripts/build.mjs                  # must be 76/76
git checkout -b my-change
git commit -am "What changed"
git push -u origin my-change            # open a PR, review, merge into main
```

Merging into `main` deploys to Vercel automatically. Check the live site with Ctrl+F5 afterwards. The project owner has asked to be asked before anything is pushed.

## 6. Where things stand (December 2026)

**Done**
- 76 lessons with the reference-matched animation, measured with REA and confirmed by the owner.
- Content reviews: 188 fixes to align text with animation, then 110 accuracy fixes, and 422 steps rewritten in plainer language and independently re-checked.
- 2,021 status tags. A render check over all 737 steps found 0 overlaps.
- Desktop lesson view fits the screen with no page scroll. Collapsible course list, one module open at a time.
- Course overview: "X of N completed" counters and a 3-column module grid.

**Open items** (also in `docs/TODO-next.md`)
- The render check was not re-run after the clarity rewrite, which changed only text and chip wording.
- Phone-width layouts are only lightly tested. Diagrams scroll sideways there by design.
- In crowded diagrams, some connections pass behind a third block. Routing minimises this but doesn't eliminate it.
- Dark mode uses fixed block and pill colours.
- Only the first flow label per connection is shown.

## 7. Things to know

- **Owner preferences:**
  - Match the reference site precisely and analyse it with REA first; don't guess from screenshots.
  - Iterate on lesson 1 before rolling a change out to all lessons.
  - Keep token use low: delegate building to Sonnet agents.
  - Ask before pushing.
- **Not in this repo, on purpose:** the reference site's downloaded code and the REA evidence (`evidence/`, `reference-*` files). Those live only on the original machine, because the code belongs to someone else. The REA toolkit itself is public: https://github.com/morluto/rea.
- **Fonts and licences:** the font licence files are in `fonts/`.
