# The Reliable Handoff — Last Planner System Game

A multiplayer pull planning simulation game built on the Last Planner System (LPS).

## Play

Live at: `https://<your-username>.github.io/<your-repo-name>/`

## Deploy to GitHub Pages

1. Create a new GitHub repository
2. Upload `index.html` and `README.md` to the repo root
3. Go to **Settings → Pages**
4. Set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`
5. Save — your game will be live within a minute

## Features

- Multi-user rooms (admin + trade users)
- Mode 1 — Level by Level pull planning
- Mode 2 — Sequential weeks with mixed layers
- User-defined target model (+ / − trades per layer)
- Execution with configurable reliability %
- Recovery: replan or do-nothing after failures
- Final analysis report with KPIs, swimlane, optimised schedule comparison
- Downloadable HTML report

## Tech

Single self-contained HTML file. No build step, no dependencies, no server required beyond GitHub Pages static hosting. State is synced via the Anthropic API.
