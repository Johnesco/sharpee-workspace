# Sharpee Games Workspace

This directory holds every Sharpee-engine interactive fiction project authored by John Googol. Each subdirectory is its own git repo with its own `CLAUDE.md`, spec, and version history. This file is **workspace-shared context**: conventions and references that apply to *every* game below it. The workspace repo itself holds only `tools/`, `reference/`, `CLAUDE.md`, `README.md`, and `.gitignore`; game folders are ignored.

**Games:**
- `hello-chord/` — Chord reference project (2026-09-07). Four rooms, one puzzle, a tests document, and the first game shipped to IF Hub through this workspace's `tools/build.py`. Copy its layout for new games.
- `no-signal-home-sharpee/` — the flagship. Chord edition migrated to 3.6.0 on 2026-09-08 under its ticket #32: full map, Act 1 with all five opening outcomes, NPC topics, two endings. TypeScript edition and the 3.0.0 draft in `legacy/`. Shipped to IF Hub 2026-09-08 (repo renamed to `no-signal-home-sharpee` to match). Three endings and the cargo/cryo gates remain on its board; nautical direction input landed 2026-09-08 (its #34). Upgraded to Sharpee 5.5.0 / Chord 4.0.0 and shipped 2026-10-27 (its #35), the second game after dungeo; bumped to 5.6.0 / Chord 4.0.1 on 2026-11-06 (its #36), then to 5.6.3 (its #37); shipped 2026-11-20.
- `fever-dream-sharpee/`, `guess-the-verb-sharpee/` — translated to Chord on 2026-09-08 and shipped to IF Hub; each keeps its TypeScript edition in `legacy/` until the Chord edition has been played through in the browser.
- `wumpus-sharpee/` — Hunt the Wumpus (story 0.3.2, 2026-09-12). 25 rooms on a 5x5
  lattice with tunnels cut and diagonal shafts added; one wumpus, one pit, one arrow,
  and a miss is fatal. The topology is machine-checked for connectivity, degree, unique
  warning signatures and winnability before the story is emitted. Built, gate-clean and
  **shipped 2026-09-15** (repo `Johnesco/wumpus-sharpee`, live on the hub). Its `docs/spike-findings.md` is the fullest
  record in this workspace of what Chord does and does not do. One thing to know before
  touching it: a `walkthrough.coverage.json` must never appear at its root, because a
  room-sweeping walkthrough cannot survive a cave where two rooms kill you.
- `dungeo-sharpee/` — Dungeon, the 1981 mainframe Zork, being translated into Chord
  from Dave Cornelson's TypeScript Dungeo (upstream `stories/dungeo`, vendored in its
  `legacy/`). Phases 1-2 of 12 shipped as a work in progress 2026-09-17; the plan is its
  `docs/translation-plan.md`. Upgraded to Sharpee 5.5.0 / Chord 4.0.0 on 2026-10-27 (branch
  `chord-4-upgrade`, verified and built, not yet shipped); modelling the MDL from phase 3. Not `dungeo`: `Johnesco/dungeo`
  holds John's earlier TypeScript build and must not be pushed to.
- `sample-sharpee/` — Chord twin of the Inform 7 "Sample" in `C:/code/text-games/i7/sample/`, translated 2026-09-08 for engine comparison.
- `sharpee-sound-test/` — TypeScript audio diagnostic pinned to 0.9.111, frozen, not a git repo. The build script's legacy mode re-lays its `browser/` output at the root if it is ever shipped.
- `website/` — dead. It mirrored the fork's Astro site and the fork is gone. Delete when convenient.

The old `oldzoo/` tutorial project is gone; its archive is `C:/code/familyzoo-final.bundle`.

---

## Toolchain (verified 2026-12-28)

- Engine: latest `@sharpee/*` is **5.8.4** on npm (2026-12-28), language **Chord 4.5.0**. 5.8.4 (ADR-400, ADR-401, ADR-421, ADR-422) moves the compiled format to `story language 9`, so every story must be compiled again. A sound reaches another room only through an exit marked `, audible`, and nothing warns when the mark is missing. An `override message` is checked against its message's variables, and a broken one stops the story compiling (`npx sharpee overrides` lists them). Two `phrase` lines of one `initiative` row or `conclusion:` that can both apply no longer compile. Characters react to each other and can interrupt each other. A rank prints without an article ("the rank of Sexton", upstream #1048), so a test that quotes "the rank of a …" must change; that was the only test change here. 5.8.3 (2026-12-21) only rewords the tools' messages and the browser-entry template's comments, which `check_games.py` then reports in every game. 5.8.2 (2026-12-19; ADR-413, ADR-414) changes how prose is read. A bracket in prose is styling (`[em:word]`, `[center:line]`, `[br]`, `[p]`), and a bracket with a colon whose name is not registered is a compile error (`analysis.bracket-unregistered`): register the story's own names in a `define browser classes … end classes` block, or write `\[` to print a bracket. A header `prologue:` is read as a phrase (`{br}` breaks the line, any other marker is a placeholder). A variant of a phrase with a strategy fills in its markers, and a marker other than `{br}` in a `present` phrase or in a phrase set into a room's description is refused (`analysis.marker-unbindable`). 5.8.1 (2026-12-12) changes nothing a story can see: VERSION prints 5.8.1, the examinable lens rewords its closing note, and `world-index` marks scenery for the editor (Chord Ava 3.0.0). The rest of the release is the editor. 5.8.0 (2026-12-02) refuses every older story: a separate `aka` line is gone, the words join the `create` line (`create the welcome sign aka sign`, ADR-410), and every thing and door declares `singular` or `plural` on its kind line (ADR-409, Chord 4.2.0), writing `plural of <singular>` or `singular of <plural>` where the compiler says it cannot work out the other form. A thing then answers to its name in either number (EXAMINE BOOTHS), though not to its `aka` words. `sharpee test` also gains an advisory examinable lens (nouns EXAMINE does not answer) that never fails a run. Upstream keeps migrated copies of the familyzoo stories in `branch-stories/`; their `at turn` numbers predate familyzoo #16. 5.7.1 makes an `emit` print nothing (ADR-405, upstream #724): prose comes only from `phrase` and `say`, and every story must be compiled again (the compiled format moved). 5.7.0 (2026-11-19, ADR-404) makes the opening a routine outside the turn count: the first typed command is turn 1, so `at turn N` and counted clauses fire one command later (lower N by one to keep the moment); the `boot` test card is gone (fold it into the `opening` card with `tools/fold_boot_cards.mjs`; `reference/tests-document.md`); Chord 4.1.0 adds `when the game starts … end when` to order the opening's routines. 5.6.3 only changes the browser page (a reload restores the room name and the story's panels); 5.6.2 (2026-11-17) refuses a project folder holding two `.story` files and makes `sharpee play` print a title banner first. 5.6.1 (Chord 4.0.2, 2026-11-14) brought much faster `sharpee test` (a branch restores a save at its fork), new trait words (`wearable on the <part>`, `smelly`, `loud`, `opens when unlocked`), and compile-time guards: a `define action` may not repeat a standard action's grammar (`analysis.repeats-standard-grammar`; release the words with `remove from action <standard>` above the story action, or give the thing's trait an `on the player <gerund>` clause) nor test which thing was named. 5.6.0 (Chord 4.0.1, 2026-11-06) added `servings <n>` and makes a fully eaten or drunk thing leave the world; 5.5.1 (2026-10-30) keyed Chord saves by author-written names so a save restores after the story is edited. Release notes: upstream `docs/releases/`. **Every game here except `dungeo-sharpee` is live on 5.8.4 (shipped 2026-12-29): `familyzoo` and its sixteen steps (its #20), Hello Chord (#5), Fever Dream (#8), Guess the Verb (#6), No Signal Home (#41), Sample (#5) and Wumpus (#6). Every story compiled unchanged. On the 5.8.0 move Wumpus also had kinds folded onto its `create` lines (`create the Cistern, a room`), which 5.8.0 refuses (`parse.removed-folded-kind`); the kind goes on the next line. `dungeo-sharpee` stays on 5.5.0 on purpose. Fever Dream's tests keep three room-detail checks on the main line: the detail registry is per process, so a test branch restored from a fork save after another load of the story loses `phrase detail` text (met on 5.7.1, confirmed on 5.8.4 with a small story; play is unaffected).** Chord 4.0.0 (5.5.0, 2026-10-27) was a major: every `create` block names its kind first, hatches are gone, regions list rooms from the rooms' side, the tests document is a directory (`reference/chord-cookbook.md`, "Chord 3.6 to 4.0"). No game here is on Chord 3.6 any more; cookbook sections dated before 2026-10-27 describe 3.6 and may be stale. The language and the engine are versioned separately; what an engine bump touches in a game is in `reference/chord-cookbook.md` ("Moving a game to a new engine release"). `@sharpee/devkit` owns the `sharpee` command: `init`, `build`, `publish`, `compose --check`, `test`, `play`, `introspect`, `ifid`.
- Install once for scaffolding: `npm install -g @sharpee/devkit`. Every scaffolded game pins its own devkit and engine; inside a game folder `npx sharpee` uses the pinned copy.
- `sharpee init <name> -y` scaffolds a Chord project (`<id>.story`, `<id>.config.json` with the IFID, `package.json`, `src/browser-entry.ts`, `browser/<id>.css`, `assets/`, `feelies/`). `--ts` scaffolds TypeScript.
- Docs: the Chord guide and grammar reference at https://sharpee.net/chord/ are the source of truth. The upstream repo (https://github.com/ChicagoDave/sharpee) keeps the ADRs (214–331 cover Chord) and `packages/chord/chord.ebnf`. The old read-only clone at `C:/code/fork/sharpee` **no longer exists**; nothing here should depend on it.
- `C:/code/npmsharpee/` is the 0.9.x-era tooling workspace. Its `ship.py`, `sharpee_adapter.py`, guide mirror, and the `sync-sharpee` skill all predate 5.x and the fork's removal. `probe.js` and `transcript-runner.js` there still work for the 0.9.x TypeScript games. Treat everything else in it as historical.
- The IDE is Chord Ava (formerly Chord Writer), and it runs on Windows since 3.0.1: https://sharpee.net/chord-writer/download. **Keep Ava on the same engine as the games' pins.** It compiles with the toolchain bundled inside it, not the game's pinned copy, while the page it builds uses the game's pinned engine. Ava 3.0.1 bundles 5.8.1, so on 2026-12-21 it built Hello Chord (pinned to 5.8.2) into a page that said "Unsupported IR format `story language 7` — this loader reads `story language 8`"; 3.1.1 to 3.1.3 bundle 5.8.2, 3.1.4 carries 5.8.3, and 3.2.0 was released with 5.8.4 (not run here yet), so a game on 5.8.4 needs Ava 3.2.0. Ava does not update itself, so check it on every engine bump. The cure for a game it has already built is `npx sharpee build` in that game's folder. Each build in Ava also rewrites `src/story-ir.ts` and `src/version.ts`, which are committed: look at `git status` before committing. `tools/build.py` stays the way to build for shipping.

## Building and shipping

```bash
python tools/new_game.py <id> --title "Title" --description "One sentence."   # scaffold a Chord game with docs
python tools/new_game.py --adopt <game>                                      # write missing docs into an existing game
python tools/check_games.py [<game>] [-v]                                    # docs, layout and browser-entry gate; build.py does not run it, so run it before shipping
python tools/build.py <game> [--force] [--no-test] [--skip-install]          # gates, build, tests, hub folder
python C:/code/ifhub/tools/ship.py <game> --local                             # register on disk, preview
python C:/code/ifhub/tools/ship.py <game>                                     # publish + list on the live hub
```

## Docs model (one fact, one home)

The workspace is a library; each game is a thin consumer, the same way every project consumes sdlc-baseline. Claude Code loads this file from any game folder because it reads `CLAUDE.md` up the directory tree, so nothing below repeats what is here.

| Fact | Home | Everyone else |
|---|---|---|
| Chord language, engine API | https://sharpee.net/chord/ and the upstream ADRs | link, never mirror |
| Engine and Chord version verified here | the toolchain line above | link, or the game's `package.json` pin |
| Build, test, ship commands | `tools/*.py` docstrings, summarized above | link |
| Hub folder contract | `C:/code/ifhub/docs/publishing.md` | link |
| Lessons that are true here | `reference/chord-cookbook.md`, `reference/tests-document.md` | link |
| SDLC process | sdlc-baseline | the link block in each game's `CLAUDE.md` |
| Game design, status, deviations | the game's `CLAUDE.md` and `docs/` | never upstream |

Each game holds only what must be local: `CLAUDE.md` from `tools/templates/` (identity, design, deviations, status, the sdlc link block, and the marker `<!-- workspace: ../CLAUDE.md -->`), `README.md`, `ifhub.conf`, the `.github` templates GitHub reads from fixed paths, and its own `docs/`. `new_game.py` writes all of that, `check_games.py` keeps it true, and a game doc that restates an engine version fails the gate.

`build.py` lays the hub contract out at the game root: `play.html` (the built page, titled, `theme-listener.js` wired), `game.js` and the CSS, wired themes under `lib/themes/` (the hub's Pages workflow deploys `lib/`, not `themes/`), the `.story` itself fetched raw and highlighted by the hub (its Chord highlighter landed 2026-09-09; no `source.html`, no `sourceBrowser`), `tests.html`, `walkthrough.txt`, `walkthrough_output.txt`. Contract: `C:/code/ifhub/docs/publishing.md`. Preview: the `hub-site` launch config, then `http://127.0.0.1:8892/ifhub/app.html?game=<game>`.

**Where a change belongs.** A game owns how it plays; the hub owns how it ships. Story, tests, engine version, and this folder's own docs are the game's business. Anything that would force more than one game repo to move — a new `ifhub.conf` key, a new source extension, what the hub renders, what `ship.py` or `publish.py` write into a game folder — is a hub decision: ticket it in `Johnesco/ifhub` and do not change the contract from here. See "Who decides what" in `C:/code/ifhub/docs/sdlc.md`.

Known gap: the hub's Pages workflow copies only `web lib assets audio sfx src` plus root files by extension (`.story` included since 2026-09-09), so flat media a Chord build lays beside the page will not deploy until the template in `ifhub/tools/publish.py` learns about it. Sound is unaffected: the build keeps it in `sfx/`, which deploys, and Fever Dream's sounds are live. A `feelies/` folder does not deploy; `assets/` does.

`ifhub.conf` for a Chord game: `engine = sharpee`, `title`, `author`, `description`, `tags`, `source = <id>.story`, `sourceLabel`, `walkthrough = walkthrough.txt`, `hub = no` (ship flips it). The old `binary = dist/web` line is ignored by the hub.

---

## Testing Standard (applies to every game here)

Two test worlds, by project type:

**Chord projects** — `sharpee test` replays the **`<id>.tests/`** directory beside the story (ADR-355; a single `<id>.tests.json` before Chord 4). It is the source of truth: a tree of cards (`opening`, `boot`, `turn`) with `contains`, `notContains`, `exact`, `states`, `events`, and `channels` assertions, and `branches` on any card for alternate lines. `.transcript` files are refused by name. On Windows the document is written through `@sharpee/branch-tester` (never edited by hand: `sharpee test` refuses a tree that is not byte-canonical; Chord Ava records it as you play, which has not been tried here on Windows yet). `hello-chord/hello-chord.tests/` is the worked example: the main line through the win, one branch of wrong-order refusals, and the ending-and-restart branch every game with an ending carries (`reference/tests-document.md`). Useful `states` forms: `player.inventory contains brass key`, `player.location = Bell Loft`, `the red rope is pulled`.

Iterate with `npx sharpee compose --check <id>.story` (line-anchored diagnostics, nothing written) and `printf 'north\nlook\n' | npx sharpee play` (a quick transcript without recording).

**TypeScript projects (0.9.x)** — the transcript standard still applies: write a `.transcript` first; `probe.js` is the escape hatch. Assertions `[OK:]`, `[EVENT:]`, `[STATE:]`; runners `transcript-test`, `npx sharpee build --test`, `node C:/code/npmsharpee/transcript-runner.js <game-dir>` (blank-output detection), `node C:/code/npmsharpee/probe.js <game-dir> "cmd" [":state"]`. The player entity is named `yourself` in `[STATE:]` expressions. Full syntax: `C:/code/npmsharpee/docs/guides/transcript-testing.md` (mirror frozen at 2026-04-15).

**The hub report differs by platform, by design (decided 2026-09-08).** Each text platform tests in its own harness and ships its own `tests.html`, or none; the only hub requirements are a self-contained page and the hub theme (`C:/code/ifhub/docs/publishing.md`). For Chord games `build.py` renders the full `sharpee test --json --capture-output --capture-world` stream through `tools/tests_report.py`: lines, cards, every check with match highlights, the world after each turn, and the raw records, each level one press to open, in ifPlayer's class names so the hub's test-report theme applies. Levels and the by-hand command: `reference/tests-document.md`.

**Silent output is almost always a bug.** If a command produces no text, a message or phrase lookup failed.

---

## Conventions inherited by all games

- Chord first for new games. Reach for TypeScript hatches (`define text ... from "./src/x.ts"`, ADR-259) only when the language cannot say it.
- All player-facing text lives in the story: descriptions, `phrase` blocks, and a `define phrases en-US` catalog for refusal and blocked-exit keys. Never hardcoded English in TypeScript actions.
- Chord refuses boolean and negated state pairs: a state names what a thing *is* (`slack, pulled`), never the absence of something.
- Things the player acts on with a stdlib verb need the matching trait: `pullable` for PULL, `readable` for READ, `openable`/`lockable with the <key>` for doors and containers, `a supporter with capacity N` to hold things. Without it the engine refuses before the story's `on` clause can speak.
- TypeScript custom actions follow the four-phase pattern: `validate` → `execute` → `report` / `blocked`.
- Each game pins `@sharpee/*` to one version and bumps deliberately. Version drift between games is expected.
- SDLC workflow: ticket-first, documentation-aware (see `C:/code/SDLC-baseline/`). Each game adapts its own `CLAUDE.md` from that template.

---

*Add workspace-wide conventions here as they emerge. Game-specific details belong in the per-repo `CLAUDE.md`.*
