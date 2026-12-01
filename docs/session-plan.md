# Note

This session plan was the conclusion of test-building the app interactively with a coding agent using Antigravity IDE BEFORE the live demo. During this building process, the coding agent had been explained the context of the session planned as well as the schedule. It also had access to the presentation slides in both PDF and TXT formats.

Once the test demo app had been built, the agent was then prompted to create a plan for the live demo session. While the plan below wasn't followed 1:1, the prompts used during the demo in the different cycles can be found below.

In case you are curious of the prompt that did heavy lifting for creating the plan, here goes:

```
Ok, I think this is a good plan, update simple bullets based on antigravity-demo-structure.md and this chat so I can do this on the fly. I think we have time for three cycles of updates:
0) Repo initialization. and the initial setup with ts and vite as well as GitHub Actions workflow. This honestly takes only a few minutes. The idea is to share the repository with the participants at the end.

I was thinking about the following iteration steps:

1) One-shot based on a prompt of building the feature (the prompt should be from context of the presentation and something I can copy paste)

2) Improvements based on the context added (color pdf, bpd md for budgeting, and the excel sheet example budget). 

3) A prompt to ask for suggestions with fixed costs vs. variable costs & asking for suggestions. Alternatively I can also ask the audience if there's something specific they would like to see here.

(the end) Meanwhile, I'm still not entirely sure which parts of antigravity ide to include in the presentation. I think there will be time also during the agent working. And I might have even less time available than I initially hoped to have... My plan is that I have an empty git repo set up at the beginning and start in a folder with that repo
```

Quite wordy, but it's not like AI dislikes wordy. Yet, keep in mind the more you tell the agent, the more context it gets from your prompt. This can work in your favor in case you want AI to follow specific guidelines, but also against you e.g. in brainstorming if the AI ends up over-emphasizing things you mentioned leaving out something you didn't even consider.

I don't claim the prompt above to be optimized, but it did get the job done. The prompt is there more for the sake of transparency in case you are curious *how the plan was created* :).

Now off to the AI:

---

# Antigravity IDE Live Cue Sheet — ESTIEM IEM Academy (Part 5)

**Goal:** Start in an empty Git repo → build the **ESTIEM Activity Week Budget Simulator** in **3 clean cycles** → ship live to **GitHub Pages** and share both the live app + GitHub repo with ~70 attendees.  
**Target Time:** **15–20 minutes** (includes **10–12 min emergency cut** at the bottom).

---

## 1. Pre-Flight Checklist (Next 15 Minutes)

- [ ] **Empty public GitHub repo** created & cloned locally (verify `git push` works with no password prompt).
- [ ] Keep the **3 ESTIEM reference files** in a folder right outside the repo ready to drag into `docs/` at Cycle 2:
  - `[BPD] Event Budget - Event Organisation 101.md`
  - `[TEMPLATE] Event Organisation Mastersheet Budget.xlsx`
  - `ESTIEM RGB & HEX - Sheet1.pdf`
- [ ] **Antigravity IDE zoomed to 140–160%** (`Ctrl + +`), OS **Do Not Disturb ON**, this file open on Monitor 2.
- [ ] **Browser tab open** (ready for `http://localhost:5173`).
- [ ] *Time-saver option:* If you think you'll have `<15 min` live, run **Cycle 0 during prep** so you start on stage with `npm run dev` already running.
- [ ] **Backup live URL** ready just in case: `https://p1ker1.github.io/demo-test/`

---

## 2. Opening Framing (30 Seconds)

> *"Earlier Fran showed an agent **checking** an Activity Week budget when costs spike. Remember Slide 17—'Do you need an agent at all?' Instead of asking an AI to recalculate every time, let's use Antigravity IDE to **build** a clean, zero-hallucination calculator grounded in ESTIEM's real docs, and ship it live to GitHub Pages so you can open it on your phones before we end."*

---

## 3. The Live Cycles (Simple Bullets + Copy-Paste Prompts)

### Cycle 0 — Repo Init + Vite / TS + GitHub Pages Workflow (`2–3 min`)

* **Do:** Paste **Prompt 0** into Sidebar Agent (**Planning Mode OFF**).
* **While agent works (showcase IDE):**
  * **File Explorer (Left):** *"Plain readable files—transparent, nothing hidden."*
  * **Terminal / Tool Calls:** *"Same model as a chatbot, except now it has hands (Act → Observe): writing config, running `npm install`, testing `npm run build`."*
* **After it finishes:** Start `npm run dev` (or let the agent start it) and open `http://localhost:5173`.

**Prompt 0 (Copy-Paste):**
```text
Initialize a minimal Vite + Vanilla TypeScript starter in this repo with zero UI frameworks or extra runtime dependencies.

Create:
- package.json ("dev": "vite", "build": "tsc && vite build", "preview": "vite preview") with vite and typescript as devDependencies
- strict tsconfig.json
- vite.config.ts with base: './' (for GitHub Pages)
- .gitignore (node_modules, dist, .DS_Store, *.local)
- .github/workflows/deploy.yml to build and deploy ./dist to GitHub Pages on push to main and workflow_dispatch
- minimal placeholder index.html, src/style.css, and src/main.ts

Run `npm install` and `npm run build` to verify, then make an initial conventional commit: "chore: init vite ts and gh-pages".
```

---

### Cycle 1 — One-Shot Feature Build from Presentation Context (`4–5 min`)

* **Do:** Toggle **Planning Mode ON** → paste **Prompt 1**.
* **While agent plans (~15s):**
  * Point at **Planning Mode** (Slide 9): *"Good agents stop, propose a plan, and wait for your OK before touching code."* Click **Proceed**.
* **While agent builds (showcase IDE):**
  * **Sidebar Agent Loop:** Narrate *Think → Act → Observe* as it edits `src/budget.ts`, `src/main.ts`, `src/style.css`.
  * **Visual Diffs / Source Control:** Open a changed file or Git view briefly: *"You can inspect every line changed, and Git is our undo button if anything breaks."*
* **Verify live:** Switch to browser (Vite HMR auto-updates!) and click **`Scenario: Hostel +25%`** to confirm Slide 14's numbers turn red.

**Prompt 1 (Copy-Paste):**
```text
Role: You are a senior front-end TypeScript developer helping an ESTIEM Local Group treasurer.

Task: Build an interactive ESTIEM Activity Week Budget Simulator inside this Vite + Vanilla TypeScript app (index.html, src/budget.ts, src/main.ts, src/style.css). Do not add external packages or frameworks.

Context (from our IEM Academy session):
- An Activity Week organizer needs to test whether their budget still works (defaults: 30 participants, 5 nights, target fee €130).
- Inputs with synced sliders + number fields: Participants, Nights, Target Fee, Hostel/person/night (€12), Food/person/day (€9), Local transport total (€450), Activities/social total (€750), Sponsors & grants (€900 subtracted from costs).
- Outputs: Total Cost, Net Cost after sponsors, Break-even fee per participant, Surplus/Deficit vs target fee, and a clear green/amber/red status banner.
- Quick scenario buttons: "Scenario: Hostel +25%" and "Reset Defaults".

Format:
- Put pure typed calculation logic in src/budget.ts and DOM wiring in src/main.ts.
- Clean responsive card layout for desktop screen-share and mobile.

Limits:
- Format all currency in EUR (€).
- Handle 0 participants or negative inputs safely (never NaN or Infinity).
- Run `npm run build` (`tsc && vite build`) to verify zero errors, then commit with a conventional commit message.
```

---

### Cycle 2 — Add Real ESTIEM Context (`docs/`) & Upgrade (`4–5 min`)

* **Do:** Drag the 3 ESTIEM files into `docs/` → paste **Prompt 2** (with `@` mentions).
* **While agent works (showcase IDE):**
  * **`@` Mentions (Slide 15 — Context Engineering):** *"Instead of copy-pasting whole documents, `@docs/...` plugs real files directly into context."*
  * **Tool Calls (`Act → Observe`):** Point out Antigravity running a quick **Python script to read the `.xlsx`** and reading the **Brand `.pdf`** directly!
  * **Permissions & Model Picker:** Point out command approval guardrails (*"Anything risky asks your OK"*) and the model dropdown.
* **Verify live:** Show official ESTIEM Green (`#205e44`), the `3%` Unexpected Costs buffer, **`Host Participants (€0 Hostel)`** flipping to Orange *Excess Surplus* (non-profit rule!), and the **`Funding Gap (Uni / Sponsor)`** summary tab.

**Prompt 2 (Copy-Paste):**
```text
I added three official ESTIEM documents to docs/. Upgrade our simulator using:
- @docs/[BPD] Event Budget - Event Organisation 101.md (non-profit break-even principles, 3%–5% unexpected costs buffer, only 100% sure incomes, two export versions: break-even vs funding-gap loss pitch)
- @docs/[TEMPLATE] Event Organisation Mastersheet Budget.xlsx (inspect the "6. Budget" sheet with Python if needed for the 5 official expense categories: Food, Accommodation, Activities, Transportation, Materials, plus Organizers & Organizers' Fee and 3% Unexpected Costs)
- @docs/ESTIEM RGB & HEX - Sheet1.pdf (official ESTIEM Green, Red, Orange, Baby Blue, and Grey hex palette)

Keep the app zero-dependency and clean:
1. Apply the official ESTIEM color palette and add a Mastersheet Cost Breakdown bar.
2. Add Organizers + Organizers' Fee, Materials (€150), and Unexpected Costs % (default 3%).
3. Update status logic to 3 non-profit states: Loss (Red), Break-Even Target (Green), and Excess Surplus (Orange tip to lower fee/refund).
4. Add "Host Participants (€0 Hostel)" and "+€500 Sponsor" quick buttons, plus a 2-tab Export Summary ("Break-Even (Board)" and "Funding Gap (Uni / Sponsor)") with a Copy button.

Verify with `npm run build` and commit using conventional commits (feel free to split style vs feat commits).
```

---

### Cycle 3 — Fixed vs. Variable Costs Suggestions OR Audience Pick (`3–4 min`)

*Skip this cycle if short on time and jump straight to **Ship**.*

* **Option A (Guided Fixed vs. Variable Highlight):**
  1. Paste **Prompt 3A** so the audience sees the agent *propose design options* first:
     ```text
     Looking at our current budget simulator, how could we better highlight fixed costs vs. variable costs so an organizer immediately sees how participant count changes expenses—without adding external charting libraries? Give 3 short, practical options.
     ```
  2. Pick Option 1 (or say *"Let's implement option 1"*) with **Prompt 3B**:
     ```text
     Implement the pure inline SVG Break-Even Chart showing the shaded Fixed Costs floor, sloping Total Expenses, sloping Confirmed Income, exact break-even turnout count, and a live cursor for current participants. Verify with `npm run build` and commit with a conventional commit.
     ```
* **Option B (Pure Audience Pick):** Ask the 80-person chat for 1 quick tweak and paste **Prompt 3C**:
  ```text
  Keep existing math intact and implement this request from our live audience: "[INSERT CHAT IDEA]". Keep the UI clean and mobile-friendly, verify with `npm run build`, and commit with a conventional commit.
  ```
* **While agent works (showcase IDE + Jan 13 teaser):**
  * Mention **`.agents/rules/` / `AGENTS.md`** (Slide 24/32) as plain-text rules you can save in a folder, and **Skills** (like *Ponytail* for minimalism or *Superpowers* for structured TDD workflows) → **"We'll dive into building your own AI Skills on 13 January!"**

---

### Ship — Push Live to GitHub Pages & Share Links (`2 min`)

* **Do:** Paste **Prompt 4** into Sidebar Agent and approve any `git`/`gh` command prompt.
* **While GitHub Actions runs (~20–30s):**
  * Deliver **Slide 31 (*Three things to remember*)**: Model + tools + loop + goal · Start small on a folder · Rules + always check before trusting.
* **Finale:** Open the live `github.io` URL, paste **both the live app URL and the GitHub repo URL** into chat, and hand off to **Slide 29**.

**Prompt 4 (Copy-Paste):**
```text
Push `main` to `origin` and ensure GitHub Pages is enabled with workflow builds using `gh` if needed. Watch the "Deploy to GitHub Pages" workflow run until it finishes green, verify the live URL returns HTTP 200, and print both the GitHub repo URL and live GitHub Pages URL.
```

---

## 4. Antigravity IDE Features Cheat Map (Zero Extra Time)

Show these **naturally during agent wait times**—do not turn this into a separate tour:

| When to Mention | Antigravity IDE Feature | Slide Tie-In |
| :--- | :--- | :--- |
| **Cycle 0** | **File Explorer + Integrated Terminal** | *Transparent files* (Slide 24) & *Agent has hands* (Slide 8) |
| **Cycle 1** | **Planning Mode** (plan review before code) | *Good agents stop and ask* (Slide 9) |
| **Cycle 1** | **Visual Diffs / Source Control** | *Human-in-the-loop review* (Slide 25) |
| **Cycle 2** | **`@` Mentions + Tool Calls** (Python reading `.xlsx` + PDF) | *Context engineering & grounding* (Slides 7, 15) |
| **Cycle 2** | **Command Approvals + Model Selector** | *Guardrails* (Slides 12, 25) |
| **Cycle 3** | **`.agents/rules/` / `AGENTS.md` + Skills teaser** | *Portable rules* (Slide 24) → **13 Jan session** (Slide 30) |

**Skip today to save time:** Tab autocomplete, `Ctrl+I` inline command, and multi-agent parallel panes (mention only if asked in Q&A).

---

## 5. Emergency Time-Cutter (If You Only Have 10–12 Min Live)

1. Run **Cycle 0** during prep before going on stage (start with `npm run dev` already live).
2. Run **Cycle 1** (one-shot prompt + Planning Mode) → test `Hostel +25%`.
3. Run **Cycle 2** (`@docs/` upgrade with official ESTIEM PDF + Excel + BPD).
4. Skip Cycle 3 → run **Ship (Prompt 4)** and drop the live GitHub Pages + repo links in chat!
