# THE DUEL 🥊

Weekly 1v1 grind scoreboard for two people. Red corner vs blue corner. Tasks, projects, points, streaks — and the loser below the minimum spins the punishment wheel.

**Stack:** one static HTML file + a GitHub repo as the database (JSON via the GitHub Contents API). No server, no build step, no cost.

---

## Setup (10 minutes)

### 1. Create the data repo (private)
1. Create a **private** repo, e.g. `duel-data`.
2. Add the file `data/state.json` from this project to it (copy it in via the GitHub web UI or git).
3. Edit the player names in `state.json` → `players.p1.name` / `players.p2.name` (or do it later in ⚙ settings in the app).

### 2. Host the app
Two options:

**Option A — separate public app repo (recommended):**
1. Create a **public** repo, e.g. `duel`.
2. Add `index.html` to it.
3. Settings → Pages → deploy from branch `main`, root. Done: `https://<you>.github.io/duel/`.
4. The app itself contains no secrets — tokens live only in each person's browser.

**Option B — everything in one repo:** put `index.html` and `data/state.json` in the same repo. Note: GitHub Pages on a **private** repo requires GitHub Pro. If the repo is public, your task list is public too.

### 3. Tokens (one per player)
Each of you creates a **fine-grained personal access token**:
1. GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token.
2. Repository access: **only** the `duel-data` repo.
3. Permissions: **Contents → Read and write**. Nothing else.
4. Set an expiry (e.g. 90 days) and renew when it dies.

The other player needs access to the data repo: add them as a **collaborator** on `duel-data`.

### 4. Log in
Open the Pages URL → pick your corner → enter `owner/duel-data` and your token. The token is stored only in your own browser (localStorage).

---

## How the game works
- Tasks are worth **1 / 3 / 5 points**. Completing them scores points for the current week.
- Shared-board tasks give points to whoever completes them first.
- **Streak**: complete at least one task per day.
- **End Week** (⏱ button, do it Sunday night): declares the winner, and if the loser scored below the **minimum requirement** (default 80% of their planned points, configurable in ⚙), the punishment wheel decides their fate. Completed tasks are archived, unfinished ones roll into the new week.
- The punishment pool is managed in ⚙ settings — both players can add to it. Keep it embarrassing but legal.

## Claude quick-add (optional)
Paste an Anthropic API key in ⚙ settings and the ⚡ box lets you type plans in plain language ("gym mon/wed/fri, finish report by thursday 5pts") — Claude parses them into structured, dated, pointed tasks. The key is stored only in your browser.

## Claude Desktop / Claude Code integration (MCP)
Because the database is just `data/state.json` in a repo, any Claude with the **GitHub MCP server** (or Claude Code in a clone of the repo) can manage your board:

1. Connect the GitHub MCP server in Claude Desktop (or open the repo in Claude Code).
2. Drop `SCHEMA.md` from this project into the data repo so Claude understands the format.
3. Then just talk: *"Add gym and 2 hours of report work to my dashboard for tomorrow, 3 points each"* — Claude edits `data/state.json` and commits. The dashboard picks it up on its next sync (it polls every 45 s).

## Sync model & honest limitations
- Single JSON file, last-write-wins with one conflict retry. Fine for two people; not built for teams.
- The dashboard polls every 45 seconds — near-live, not instant.
- Don't both hammer "End Week" at the same moment. One referee per fight.
- All history is in git. **You cannot cheat. The commits remember.**
