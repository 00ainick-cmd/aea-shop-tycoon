# Resume here: AEA Member Shop Tycoon (shop-first refocus)

**Last worked:** 2026-12-08. **Where we are:** all six refocus phases are built, plus the five-pass review-driven overhaul (`docs/plans/2026-07-28-review-fix-overhaul.md`), plus the December ideas layered onto the July build (below). 67 self-tests pass. Fonts are embedded, so the single file is fully self-contained.

**December ideas, now in `index.html`:**

- **Owner types behind clues.** A lead is stamped with a hidden type when it hits the board. The player reads a ramp tell, the first words, and one to three question answers (charisma buys questions). A right read lights up the quote mood; a misread quotes blind.
- **Owners who walk on a quote.** `quoteWalkChance()`: never on a comfortable number, sometimes at the edge (they shop it), more often over budget. Loyal accounts and good reads walk less. A walk gets its own screen with the lesson.
- **Weekly pace call.** Steady, Push, or Overtime on the Floor (`PACES`). Push and Overtime cover two shifts a week. Push thins the work; Overtime costs pay (its own invoice line), fatigue, and culture. Judgment calls only fire in a Push or Overtime week, never in a Steady one.
- **Comeback squawks.** Every delivery shows a comeback risk with reasons (`comebackRisk()`): pushed weeks, cut corners, worn crew, budget box, lean consumables, slipped squawk. Due jobs settle a few weeks later on a Comeback screen. Rework lands on the next invoice. This replaces the random warranty event.
- **Techs grow toward CAET.** Each rung needs SKILL and STUDY. Study builds on the job, fastest in a steady week beside a senior tech. Gary now starts as an apprentice partway to his CAET with Dana as mentor.
- **Career records.** Each tech keeps a dated record (joined, first delivery, first hit, credentials, techs they brought up) shown under Crew, Train.
- **Balance pass.** Small installs run 2 to 3 shifts, a Steady week no longer wears the crew down, short and rushed jobs earn less rep, a 1 or 2 star review earns none, and the review wall sets how many prospects call and how much price room they give (`wallEdge()`). Floor rework now rides to the next invoice instead of touching cash.

**Live demo (shareable, plays on any device):** https://00ainick-cmd.github.io/aea-shop-tycoon/
**Repo (public):** https://github.com/00ainick-cmd/aea-shop-tycoon . Pages serves `index.html` from the `main` branch root, so every push to `main` updates the live demo automatically.

---

## How to pick up on your laptop

1. This whole folder lives in OneDrive, so it syncs to any device signed into the same OneDrive account. On the laptop, wait for OneDrive to finish syncing, then open this same folder:
   `OneDrive - Aircraft Electronics Association\aea-shop-tycoon\aea-shop-tycoon`
2. Open Claude Code in that folder and say:
   > Continue the AEA Member Shop Tycoon shop-first refocus. Read RESUME-HERE.md and docs/plans/2026-06-17-shop-tycoon-refocus.md, then build Phase 2 next, phase by phase, and let me review each phase before moving on.
3. To just play the current game, double-click `index.html` to open it in a browser.

---

## The plan (read these two files)

- **Design (the vision):** `docs/plans/2026-06-17-shop-tycoon-refocus-design.md`
- **Build plan (18 tasks, 6 phases):** `docs/plans/2026-06-17-shop-tycoon-refocus.md`

The game is one self-contained file: **`index.html`** (this is the shipping game; the `prototype/` folder is the original reference, do not edit it).

The big idea: the game now centers on running a great shop. One loop ties it together: train your people, do better work, earn better reviews, reviews build reputation and referrals, loyal customers fund more training and unlock dealers, repeat. AEA is the engine in the middle, Chief is the coach, reviews are the visible scoreboard.

---

## What is DONE (Phase 1: the heartbeat made visible)

- Customer model with relationships that climb (Cold, Acquaintance, Regular, Loyal, Champion).
- Recency-weighted shop star rating.
- A live Reviews wall and star rating on the Floor.
- A Customer Book screen (roster of named customers with relationship badges, personality, lifetime value, visit history).
- A built-in self-test (open the game with `?test=1` to see a green PASS / red FAIL banner).
- A mobile fix so it renders clean down to 375px (real iPhone width). Verified by rendering and looking.

## What is NEXT (still to build)

- **Phase 2:** Reviews wired to real job outcomes, plus the respond-to-review recovery beat.
- **Phase 3:** Chief becomes a contextual mentor on the Floor (the dealer-wave coaching example).
- **Phase 4:** Training depth: annual currency, the apprenticeship flagship, teaching-through-play.
- **Phase 5:** Slim the AEA Show to one consequential modal, demand waves, reweight the Shop-of-the-Year award.
- **Phase 6:** One art-polish cohesion pass, then a full playthrough.

---

## For the next Claude Code session (working notes)

- Build phase by phase. Nick reviews each phase before the next. Award-winning bar.
- Delegate the mechanical build to a Sonnet subagent (Nick is credit-conscious); keep design and quality judgment at the top level.
- ALWAYS verify visuals by rendering to PNG and looking, not by trusting code review. Fast render command (PowerShell):
  ```
  $edge = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"; if (-not (Test-Path $edge)) { $edge = "C:\Program Files\Microsoft\Edge\Application\msedge.exe" }
  $base = "file:///c:/Users/nickb/OneDrive%20-%20Aircraft%20Electronics%20Association/aea-shop-tycoon/aea-shop-tycoon/index.html"
  & $edge --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --virtual-time-budget=2500 --window-size=375,900 --screenshot="$env:USERPROFILE/Downloads/check.png" "$base"
  ```
  (On the laptop the path will differ if the OneDrive folder is in a different location; adjust the `$base` path. Use `?screen=NAME` to jump to a screen and `?test=1` to run the self-tests.)
- Verification screenshots get saved to the Downloads folder, which does NOT sync. That is fine; they are disposable. Everything that matters is in this game folder.
- Decisions locked: refocus on the shop (board-campaign endgame deferred), fictional brands (Meridian, not Garmin), real FAA references kept, north star is fun and award-winning.
- Git: this game folder is its own dedicated repo (root = this folder) with remote `origin` = https://github.com/00ainick-cmd/aea-shop-tycoon (private). Commit and push here freely (end commit messages with the Claude co-author trailer). The surrounding home directory is a SEPARATE, unrelated git repo, never commit/push that one. The folder also syncs via OneDrive, so either `git clone` on the laptop or just open the synced OneDrive folder.


## Hangar rebuild (December)

`index.html` was rebuilt from scratch around the hangar. The old text-screen shell is gone.

- Layout: HUD on top, the hangar (SVG stage) as the game board, one contextual dock under it. On wide screens the dock sits beside the hangar. A NEXT bar always says what to do, and a pulsing ring marks what to tap.
- Loop: tap an owner at the door (clues, approach, quote in one dock), crew the bay, set pace, RUN THE WEEK, deliver, one invoice, review.
- Hands-on tasks, one per week, up to +20 quality: pin the connector, crimp, catch the transponder reply, find the static leak, half-split fault trace, sign the logbook. A squawk on delivery and every comeback is a fault trace. Certification has a practical.
- Kept: hidden owner types, walk-aways, comebacks, Steady/Push/Overtime, tech ladder to Master, dealers and kickback, eras, AEA convention reveal (one product per tap), Shop of the Year.
- Floor judgment calls only appear under Push or Overtime, so they are a consequence of the pace chosen.
- Self-test: open `index.html?test=1` (45 checks). `tools/economy-trace.mjs` is stale and targets the old build.
- Balance from bot runs: second bay around week 25, Shop of the Year around year three to four.

## Repair station layer

Added so the shop behaves like a Part 145 repair station, not a generic garage.

- Capability list: work not on the list cannot be quoted. Adding it is a self-evaluation (data and tooling cost, plus a trained tech). SHOP has a certificate panel grouping capabilities by rating.
- Test equipment: pitot-static and transponder test sets carry calibration due dates. Using one overdue is a recorded corner cut.
- Final inspection: a CAET Advanced or higher on the roster buys back each job. Skill decides whether a defect is caught, and an inspector who also worked the job catches less. No inspector means paying for a contract buy-back.
- Return to service: each release lists its records by job type (logbook entry, Form 337, STC data, weight and balance, Appendix E or F test).
- FSDO visit every summer: findings come only from the player's own record (overdue calibration, skipped steps, work above training, releases without a rostered inspector). Costs land on the next invoice.
- Copy now says "dealer margin" where the spec says "kickback".
- Regulatory details were written from general knowledge and need a subject-matter review.
