# ESTIEM Activity Week Budget Simulator

**Live Demo:** https://p1ker1.github.io/estiem-budget-simulator-demo/

An interactive, zero-dependency event budgeting web app built live in ~40 minutes during **Part 5** of the **ESTIEM IEM Academy — *Getting Started with AI Agents*** online session (25 November 2026, ~70 attendees, hosted by Ari Hietanen and Fran López Soler).

The primary purpose of this demo was to show basic use of modern AI coding agents in creating a simple web app for an audience which included plenty of non-technical participants. The scope was intentionally kept small to keep focus on the tool and process, rather than the app.

---

## Features

- **ESTIEM Mastersheet & Best-Practice Model ([`src/budget.ts`](./src/budget.ts)):**
  - Models all 5 official `6. Budget` expense categories (**Food**, **Accommodation**, **Activities**, **Transportation**, **Materials**) plus the BPD-recommended **Unexpected Costs %** buffer (`3%` default; `3%–5%` recommended).
  - Applies the **100% sure incomes only** rule (**Participants' Fee**, **Organizers' Fee**, and **Confirmed Sponsors & Grants**).
  - Accounts for local organizers in meal calculations (`participants + organizers`) while calculating accommodation for incoming participants.
- **Non-Profit Financial Health Banner:** Three-state status indicator reflecting ESTIEM's non-profit goal:
  - **Loss** (`Red`): Uncovered deficit below break-even.
  - **Break-Even Target** (`Green`): Balanced within a `≤ 5%` buffer.
  - **Excess Surplus** (`Orange`): Surplus `> 5%` above expenses, reminding organizers to lower the participation fee, reinvest in the programme, or refund unused funds.
- **Quick Treasurer Scenarios:** One-click toggles for **`Host Participants (€0 Hostel)`**, **`+€500 Sponsor`**, **`Scenario: Hostel +25%`**, and **`Reset Defaults`**.
- **6-Segment Mastersheet Breakdown & Fixed-vs-Variable SVG Chart ([`src/chart.ts`](./src/chart.ts)):**
  - Stacked bar and itemized cost/income breakdown across all Mastersheet lines.
  - Pure inline SVG break-even chart showing the **Fixed Costs** floor, sloping **Total Expenses**, **Confirmed Income**, the exact break-even participant crossover (`BE`), and a live cursor for current attendance.
- **Dual Export Summaries:** Copy-ready **Break-Even (Board)** summary for members/board and **Funding Gap (Uni / Sponsor)** pitch showing external support needed before confirmed sponsorships.
- **Official ESTIEM Palette ([`src/style.css`](./src/style.css)):** Styled with exact hex values from `ESTIEM RGB & HEX - Sheet1.pdf` (`#205e44`, `#761214`, `#f78f1e`, `#3491bd`, `#808285`).

---

## How It Was Built Live (Prompts & Commit History)

Every copy-paste prompt and live presenter cue used during the session is documented in **[`docs/session-plan.md`](./docs/session-plan.md)**. You can follow the exact progression through the Git history:

| Live Cycle | What Happened | Commits |
| :--- | :--- | :--- |
| **Cycle 0 — Setup** | Scaffolded Vite + strict Vanilla TypeScript (`base: './'`) and `.github/workflows/deploy.yml` | `24cae52` (`chore: init vite ts and gh-pages`) |
| **Cycle 1 — One-Shot Build** | Used **Planning Mode** + a structured *Role / Task / Context / Format / Limits* prompt to build the baseline simulator | `9567d04` (`feat: build ESTIEM Activity Week budget simulator`) |
| **Cycle 2 — `@docs/` Grounding** | Attached the real ESTIEM BPD `.md`, Mastersheet `.xlsx` (inspected via Python), and Brand `.pdf` via `@` mentions | `421c2ba` (`style: apply official ESTIEM color palette and Mastersheet layout`)<br>`a58fdbe` (`feat: upgrade simulator with ESTIEM Mastersheet model and dual exports`) |
| **Cycle 3 — Fixed vs. Variable** | Asked the agent for zero-dependency visual options and implemented the inline SVG break-even chart | `4f15513` (`feat: add inline SVG break-even and fixed-vs-variable chart`) |

---

## Repository Structure & Reference Docs

```text
.
├── .github/workflows/deploy.yml   # GitHub Actions build & deploy to GitHub Pages
├── docs/
│   └── session-plan.md            # Live cue sheet & exact copy-paste prompts used
├── src/
│   ├── budget.ts                  # Pure typed budget calculations, scenarios & exports
│   ├── chart.ts                   # Pure inline SVG break-even & fixed-vs-variable chart
│   ├── main.ts                    # DOM wiring, synced sliders/inputs & live updates
│   └── style.css                  # Official ESTIEM palette & responsive layout
├── index.html                     # Semantic app shell
├── package.json                   # Vite + TypeScript scripts (zero runtime deps)
├── tsconfig.json                  # Strict TypeScript configuration
└── vite.config.ts                 # Vite config with `base: './'` for GitHub Pages
```

### Reference Documents in `docs/`
- [`docs/session-plan.md`](./docs/session-plan.md) — Included in this repository; contains the full live demo cue sheet, Antigravity IDE feature map, and all copy-paste prompts.
- **Internal ESTIEM docs (gitignored locally):** The three Cycle 2 reference files (`[BPD] Event Budget - Event Organisation 101.md`, `[TEMPLATE] Event Organisation Mastersheet Budget.xlsx`, and `ESTIEM RGB & HEX - Sheet1.pdf`) are excluded via [`.gitignore`](./.gitignore) and not distributed in this public repository. ESTIEM members can obtain them from ESTIEM's internal resources / Elium and place them in `docs/` locally to replay Cycle 2.

---

## Getting Started Locally (DIY Guide)

### Prerequisites
- **Node.js** (includes `npm`; Node 22+ / 24 LTS recommended)
- **Git**
- *(Optional)* **GitHub CLI (`gh`)** if you want an agent to configure and monitor GitHub Pages from the terminal.
- *(Optional)* **Python** if you want a coding agent to be able to write (tool) files for itself, e.g. for reading Excel files.

### Run & Build

```bash
git clone https://github.com/P1ker1/estiem-budget-simulator-demo.git
cd estiem-budget-simulator-demo
npm install
npm run dev
```

Other available scripts from [`package.json`](./package.json):
- `npm run build` — Runs `tsc && vite build` to type-check and output production assets to `./dist`.
- `npm run preview` — Previews the production `./dist` bundle locally.

### GitHub Pages Deployment
[`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) automatically builds `./dist` and deploys to GitHub Pages on every push to `main` (or manual `workflow_dispatch`). [`vite.config.ts`](./vite.config.ts) sets `base: './'` so relative asset paths work cleanly under `/<repo-name>/`. To enable this on a fork, go to **Settings → Pages** and set **Source** to **GitHub Actions**.

---

## License

Licensed under the [MIT License](./LICENSE) — Copyright (c) 2026 Ari Hietanen.
