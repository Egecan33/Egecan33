# Egecan Aktan

**AI agents · Data engineering · Operations research**

I build Python systems that connect language models, data workflows and mathematical optimization. At **Cravio**, I work on founding and technical development, with experience in FastAPI, RAG and agent workflows. My academic background includes an MSc in Industrial Engineering at **Özyeğin University**.

My toolkit includes **Python, FastAPI, Docker, Airflow, PostgreSQL and Gurobi**. I am interested in opportunities where reliable software and explicit decision models meet.

## Featured: Migrate-Anything

<p>
  <a href="https://github.com/Egecan33/migrate-anything"><img alt="Migrate-Anything repository" src="https://img.shields.io/badge/repo-migrate--anything-0E5C8A?style=for-the-badge&logo=github"></a>
  <a href="https://egecan33.github.io/migrate-anything/"><img alt="Live migration reports" src="https://img.shields.io/badge/see-live%20reports-C9A227?style=for-the-badge"></a>
  <a href="https://github.com/Egecan33/migrate-anything/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/Egecan33/migrate-anything/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/Egecan33/migrate-anything/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Egecan33/migrate-anything?style=flat-square&color=0E5C8A"></a>
  <img alt="Python, no dependencies" src="https://img.shields.io/badge/Python-no%20dependencies-4B5E64?style=flat-square">
</p>

**[Migrate-Anything](https://github.com/Egecan33/migrate-anything)** makes the old system the judge of a port or rewrite. `mga record` saves what the old code does on hand-written and generated inputs, `mga compare` replays them on the new code and fails the build on any difference. It ships as a skill, so a coding agent can carry a migration through on its own and ask a person only when it has to.

- **Any two things that should behave the same:** a program in any language, an HTTP service started for the test or already running on another platform, a Python function.
- **Differences you can read:** each failing input is shrunk to the smallest one that still differs. In the JavaScript-to-Python example a first port differed on 162 outputs, and the smallest case is a single emoji.
- **Small enough for an agent's context:** `mga status` names the one next step in about 250 characters.
- **Many services, many secrets:** one cutover board for all services, and a settings comparison that prints names and never values.

## Featured: Balance-Anything

<p>
  <a href="https://github.com/Egecan33/balance-anything"><img alt="Balance-Anything repository" src="https://img.shields.io/badge/repo-balance--anything-0E5C8A?style=for-the-badge&logo=github"></a>
  <a href="https://egecan33.github.io/balance-anything/"><img alt="Live balance reports" src="https://img.shields.io/badge/see-live%20reports-C9A227?style=for-the-badge"></a>
  <a href="https://github.com/Egecan33/balance-anything/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/Egecan33/balance-anything/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/Egecan33/balance-anything/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Egecan33/balance-anything?style=flat-square&color=0E5C8A"></a>
  <img alt="Python, no dependencies" src="https://img.shields.io/badge/Python-no%20dependencies-4B5E64?style=flat-square">
</p>

**[Balance-Anything](https://github.com/Egecan33/balance-anything)** simulates any game and tests its balance. A game's rules become a small headless model, bots of different skill play it thousands of times, and the results are tested against bands the designer sets, such as "going first wins 47–53% of mirror matches". `ba check` fails the build when a band breaks; `ba tune` searches the game's numbers for a setting that passes. It ships as a skill for coding agents (Claude Code, Codex and anything that reads `AGENTS.md`).

- **Balance as a test:** every metric carries a 95% interval, and a band passes only when the whole interval is inside it. Matches are seeded, so the same seed gives the same numbers on any machine.
- **The meta, solved:** every deck or unit plays every other, and the matchup matrix is solved exactly as a zero-sum game by linear programming. An option that loses to the equilibrium field is flagged as dead.
- **A tuner that checks itself:** it replays identical matches under each setting and reports on seeds the search never saw. In the three example games it took a card game's first-player win rate from 74.7% to 50.2%, a roguelite's new-player clear rate from 1.8% to 10.6%, and an auto-battler from five dead units out of six to none.
- **Numbers from runs:** the README tables are written by a script that plays the matches, and CI fails when they disagree with a fresh run.

## Featured: Gabalio's Den

<p>
  <a href="https://egecan33.github.io/galios-den/play/"><img alt="Play Gabalio's Den in the browser" src="https://img.shields.io/badge/play-in%20the%20browser-C9A227?style=for-the-badge&logo=unity&logoColor=white"></a>
  <a href="https://github.com/Egecan33/galios-den"><img alt="Gabalio's Den repository" src="https://img.shields.io/badge/repo-galios--den-0E5C8A?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Egecan33/galios-den/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Egecan33/galios-den?style=flat-square&color=0E5C8A"></a>
  <img alt="Unity, C#, WebGL" src="https://img.shields.io/badge/Unity-C%23%20%C2%B7%20WebGL-4B5E64?style=flat-square">
</p>

**[Gabalio's Den](https://github.com/Egecan33/galios-den)** (formerly Galio's Den) is a timing-duel roguelite made in Unity, playable [in the browser and on a phone](https://egecan33.github.io/galios-den/play/). A family sends its heirs one at a time into a den: you parry, dodge and counter with taps, swipes and holds, bank gold at each gate or risk it deeper, and when an heir falls a relative with inherited genes carries the name on.

- **Rules apart from the engine:** combat, runs, genes, gear and the economy live in plain C# with no Unity types, covered by more than 1,000 tests; Unity only presents them.
- **Balance by simulation:** scripted novice, average and perfect players run thousands of descents, and band tests fail the build when a boss or a reward leaves its target range.
- **Made in code:** the low-poly characters, the interface art and the sound effects are built by C# at runtime instead of imported assets.
- **Grew from a Java console game:** the original is still in the repository beside the Unity edition.

## Featured: Design Conductor

<p>
  <a href="https://github.com/Egecan33/design-conductor"><img alt="Design Conductor repository" src="https://img.shields.io/badge/repo-design--conductor-7A3E9D?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Egecan33/design-conductor/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/Egecan33/design-conductor/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/Egecan33/design-conductor/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Egecan33/design-conductor?style=flat-square&color=7A3E9D"></a>
  <img alt="18 rulings" src="https://img.shields.io/badge/rulings-18-7A3E9D?style=flat-square">
  <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-4B5E64?style=flat-square">
</p>

**[Design Conductor](https://github.com/Egecan33/design-conductor)** is one router over the three leading design skill packs for coding agents (Emil Kowalski's skills, Impeccable and taste-skill), with a numbered ruling for every place they disagree.

- **Surface first:** the task is named `marketing`, `product`, `native` or `game`, and goes to the pack that owns that surface, by exact skill or command.
- **18 rulings:** springs, durations, easing curves, Inter, contrast, line length and modals each get one value per surface, with the upstream file it comes from.
- **Ground the packs leave open:** original skills for in-game HUDs, charts and design tokens.
- **Checks, no dependencies:** a linter for the machine-checkable rulings, a CSS-to-DTCG token exporter with contrast pairs, and an install checker, all in standard-library Python.
- **Linked, not copied:** upstream packs stay in their own repositories; a lock file pins the commits the rulings were written against.

## Featured: 70-Token Skills

<p>
  <a href="https://github.com/Egecan33/70-token-skills"><img alt="70-Token Skills repository" src="https://img.shields.io/badge/repo-70--token--skills-0E5C8A?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Egecan33/70-token-skills/actions/workflows/validate.yml"><img alt="CI status" src="https://github.com/Egecan33/70-token-skills/actions/workflows/validate.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/Egecan33/70-token-skills/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Egecan33/70-token-skills?style=flat-square&color=0E5C8A"></a>
  <img alt="30 skills" src="https://img.shields.io/badge/skills-30-0E5C8A?style=flat-square">
  <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-4B5E64?style=flat-square">
</p>

**[70-Token Skills](https://github.com/Egecan33/70-token-skills)** puts 30 agent skills on call for about 70 tokens of context. It is an open-source skill catalog for coding agents (Claude Code, Codex and anything that reads `AGENTS.md`), built around one constraint: instructions should cost as little context as possible.

- **Working agreement:** a 229-word `AGENTS.md` block (about 350 tokens) with eight rules for scoping, small diffs, root causes and proof. One `curl` adds it to any repository.
- **Skill router as retrieval:** one installed skill finds the other 29 on disk with BM25, character n-grams and reciprocal rank fusion, so only one description stays in context. On held-out queries in English and Turkish the right skill is ranked first 80% of the time and is in the top three 94% of the time, and the README reports the ablation.
- **RAG pack:** chunking audit, hybrid retrieval, retrieval metrics with a paired bootstrap (recall, MRR, nDCG), citation checking and failure triage, each with a runnable script.
- **Ops pack:** pod triage and manifest review for Kubernetes, Dockerfile review, GitHub Actions hardening, SQL migration review and flaky-test triage.
- **Web pack:** HTML accessibility audit against WCAG 2.2 and HTTP security header review.
- **Tested on real systems:** BM25 reproduces the published BEIR SciFact baseline (nDCG@10 0.667 against 0.665), the linters ran on 26 well-known public repositories without a crash, and pod triage named 12 of 12 planted failures on a live Kubernetes cluster. In live agent sessions on held-out tasks, an agent with the Dockerfile skill found 22 of 22 planted problems in every run against 17 on average without it. 260 tests and word budgets for every file run in CI; scripts use only the Python standard library.

## Featured: USA Energy Market

<p>
  <a href="https://github.com/Egecan33/USA_Energy_Market"><img alt="USA Energy Market repository" src="https://img.shields.io/badge/repo-USA__Energy__Market-0E5C8A?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Egecan33/USA_Energy_Market/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/Egecan33/USA_Energy_Market/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-0E5C8A?style=flat-square">
  <img alt="Built with AI agents" src="https://img.shields.io/badge/built%20with-AI%20agents-4B5E64?style=flat-square">
</p>

**[USA Energy Market](https://github.com/Egecan33/USA_Energy_Market)** is a knowledge base and teaching system for US electricity and gas markets, built with AI coding agents under strict, test-enforced rules. It turns energy podcasts, papers and grid-operator documents into cited evidence and linked notes, then into bilingual lessons and calculators.

- **Pipeline:** RSS feeds, publisher transcripts and local speech-to-text (Parakeet on MLX) for 1,000+ episodes, plus open-access papers and reports.
- **Quote gate:** every mined claim, number and prediction must quote its source exactly, or it fails validation.
- **Teaching:** 71 lessons in English and Turkish, 13 calculators (LMP, capacity auctions, FTRs, spark spreads and more), and an Obsidian vault of 6,000+ notes.
- **Market data:** `usgrid`, an eptr2-style client over `gridstatus` for the seven US grid operators.

**What's next** ([full roadmap](https://github.com/Egecan33/USA_Energy_Market/blob/main/docs/roadmap.md)):

| When | Plan |
| --- | --- |
| Nov–Dec 2026 | PJM and FERC EQR data through PUDL, daily data snapshots, primary-source lesson audits, weekly podcast sync |
| Q1 2027 | Settlement rule tables, `usgrid` on PyPI, a battery arbitrage backtester, the dashboard on GitHub Pages |
| Q2 2027 | FTR and congestion analytics, a capacity auction model, live market panels in lessons |
| H2 2027 | Interconnection-queue and data-center tracker, forecast baselines, a podcast prediction scoreboard, a cited Q&A agent and MCP server |

## Featured: Puzzle-Anything

<p>
  <a href="https://github.com/Egecan33/puzzle-anything"><img alt="Puzzle-Anything repository" src="https://img.shields.io/badge/repo-puzzle--anything-0E5C8A?style=for-the-badge&logo=github"></a>
  <a href="https://egecan33.github.io/puzzle-anything/"><img alt="Live level reports" src="https://img.shields.io/badge/see-live%20reports-C9A227?style=for-the-badge"></a>
  <a href="https://github.com/Egecan33/puzzle-anything/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/Egecan33/puzzle-anything/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/Egecan33/puzzle-anything/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Egecan33/puzzle-anything?style=flat-square&color=0E5C8A"></a>
  <img alt="Python, no dependencies" src="https://img.shields.io/badge/Python-no%20dependencies-4B5E64?style=flat-square">
</p>

**[Puzzle-Anything](https://github.com/Egecan33/puzzle-anything)** turns the rules of a puzzle into a level pack. You write the rules and a generator that scatters pieces at random; the tool solves every level in full, measures how hard it is, and picks the levels that sit on the difficulty curve you ask for. `pz check` solves the pack again and fails the build when a level is unsolvable, duplicated or off the curve. It ships as a skill for coding agents, and is the sibling of Balance-Anything above.

- **Solvable by proof:** each level's whole state space is explored, so the shortest solution is exact. In the crate-pushing example 89% of 6,000 random rooms were impossible; the 30-level pack has none.
- **Difficulty with a meaning:** the share of moves a simulated player must get right to clear the level half the time. The crate pack lands within 0.09 points of its sawtooth curve on average.
- **Checked against known mathematics:** on the 8-puzzle the solver reproduces the 181,440 reachable positions, the 31-move maximum and the parity rule for unsolvable shuffles.
- **A report you can play:** every level in the [live reports](https://egecan33.github.io/puzzle-anything/) has a solution player.

## Forge: local deck builders for card games

Three free, open-source deck builders that share one design: a pure TypeScript engine, SQLite, card images on disk and a Next.js interface on localhost. No account and no AI at runtime; every score is computed from card text, rules and synced data, and is shown with its reasons. Each ships as a portable download for macOS and Windows.

| Tool | Game | What it does | Download |
| --- | --- | --- | --- |
| [Commander Forge](https://github.com/Egecan33/mtg-commander-deck-builder) | Magic: The Gathering (Commander) | Bracket-aware auto-build, 0–100 card scores per commander, deck rating, improve suggestions, printable proxies, a deck finder for your collection. | [![Latest release](https://img.shields.io/github/v/release/Egecan33/mtg-commander-deck-builder?style=flat-square&color=0E5C8A)](https://github.com/Egecan33/mtg-commander-deck-builder/releases/latest) |
| [Riftbound Forge](https://github.com/Egecan33/riftbound-deck-builder) | Riftbound | Auto-builds legal decks, scores every card, rates a list, finds synergies and win conditions, gives matchup and side-deck lines for 1v1, 2v2 and FFA. | [![Latest release](https://img.shields.io/github/v/release/Egecan33/riftbound-deck-builder?style=flat-square&color=0E5C8A)](https://github.com/Egecan33/riftbound-deck-builder/releases/latest) |
| [Snap Forge](https://github.com/Egecan33/marvel-snap-deck-builder) | Marvel Snap | Brews off-meta decks that still clear a power floor, with a deck rating, a separate novelty score against synced meta lists, energy curve and draw odds, and swap suggestions. | [![Latest release](https://img.shields.io/github/v/release/Egecan33/marvel-snap-deck-builder?style=flat-square&color=0E5C8A)](https://github.com/Egecan33/marvel-snap-deck-builder/releases/latest) |

These are unofficial fan projects built with AI coding agents in staged, test-gated workflows. Ratings are heuristic construction checks, not win-rate predictions; each repository states what is measured and what is not. Card data and images are downloaded to the user's machine and are not part of the repositories.

## Selected technical projects

| Project | What to explore |
| --- | --- |
| [Agent Lot Sizing](https://github.com/Egecan33/lot-sizing-agent) | SmolAgents and a local language model connected to deterministic Gurobi tools; separate capacitated and uncapacitated planning models. |
| [Multi-Item Perishable Lot Sizing](https://github.com/Egecan33/multi-item-perishable-lot-sizing) | Compact mixed-integer formulations and branch-and-price experiments for production capacity and shelf-life constraints. Research code with several model iterations. |
| [Coil Stacking with Q-Learning](https://github.com/Egecan33/coil-stacking-q-learning) | A custom stacking environment and tabular Q-learning experiment with support, blocking and urgency rules. An experimental policy, with validation work still ahead. |
| [Explainable Road-Repair Prioritization](https://github.com/Egecan33/explainable-road-repair-prioritization) | An Ataşehir prototype combining OSM roads, simulated damage/POIs, XGBoost and SHAP. Heuristic training targets and distance-unit validation remain research limitations. |

## Side projects

- [EPİAŞ Price Explorer](https://github.com/Egecan33/epias-market-price-dashboard) — a Streamlit date selector and table viewer built around the external `eptr2` electricity-market data client.
- [Mechabellum Build Assistant](https://github.com/Egecan33/mechabellum-build-assistant) — a fan tool for counter lookups, composition vulnerabilities and tier-aware suggestions using structured game data.
- [Galio's Den](https://github.com/Egecan33/galios-den) — a Java console dungeon game with randomized encounters, resource choices and boss fights.

I use side projects to turn an idea into an interface, work with imperfect data and explore game mechanics. Repository maturity varies; research prototypes should be read with their assumptions and limitations.

## Open-source context

[eptr2](https://github.com/Egecan33/eptr2) and [Catan-AI](https://github.com/Egecan33/Catan-AI) are **forks of upstream projects**. They are separate from the original projects above; these links do not imply authorship of the upstream code.

You can explore my work and contact me through [GitHub](https://github.com/Egecan33).
