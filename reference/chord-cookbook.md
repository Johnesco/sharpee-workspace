# Chord cookbook

Lessons that are true in this workspace and are not spelled out, or not spelled out plainly, in the upstream guide. The upstream guide at https://sharpee.net/chord/ and its grammar reference are the language's source of truth; this file is what we learned by compiling games here. Every entry says when it was verified and against which Chord version, so a stale entry is easy to spot. The language version is not enough on its own: Chord stayed 3.6.0 from engine 5.3.0 to 5.4.1 while engine behaviour under it changed, so an entry re-checked since then also names the engine version. On 2026-09-16 every entry recording a limitation — something that does not work, or works surprisingly — was re-checked against engine 5.4.1; the entries describing working behaviour come from games that still pass their tests on 5.4.1.

`hello-chord/hello-chord.story` is the worked example for most of this.

## The loop

```
npx sharpee compose --check <id>.story     # the load gates: named, line-anchored diagnostics, nothing written
printf 'north\nlook\n' | npx sharpee play  # a transcript without recording anything
npx sharpee test                           # replay <id>.tests.json
```

A story that is gate-clean loads. Write, check, play, and only then write the tests document from real output. Verified Chord 3.6.0, 2026-09-07.

## Header

```
story
  title: Hello Chord
  authors:
    John Googol
  id: hello-chord
  story-version: 0.1.0
  ifid: BAEEF4A3-1ABC-4D82-8F61-96E068FAC715
  description: One sentence. It is the card blurb and the info.description channel.
  themes: modern-dark, retro-terminal, paper, system-6
  use scoring
    rank "Visitor" at 0
    rank "Sexton" at 10
    rank "Bell-Ringer" at 20
```

- `authors:` is a list, one name per line, indented under the key. An inline name is `parse.header-inline-list`. (3.6.0)
- `ifid:` is required to publish. `sharpee init` mints it into the header and `<id>.config.json`; `sharpee ifid` mints one for a story written by hand.
- `themes:` names the built-in themes the build wires into the page. The player picks them from the Settings menu.
- Rank announcements are automatic: "You have risen to the rank of a Sexton." prints on the turn the threshold is crossed.

## Rooms and exits

```
create the Nave
  a room
  aka church, aisle
  east to the Vestry
  up to the Bell Loft through the hatch
  south is blocked: no-leaving

  first time
    Text shown on the first visit only.

  The description, shown on later visits and on LOOK.
```

- Exits are two-way unless `, one-way`. A blocked exit names a phrase key; the phrase prints instead of moving. `is blocked while <condition>: key` makes it conditional.
- `first time` before the description is the first-visit paragraph. The status line shows the room name upper-cased.

## Doors and keys

```
create the hatch
  a door, lockable with the brass key
  aka loft hatch, trapdoor, door

  A square hatch with a keyhole set into its frame.
```

A door needs no `in`: the exit line `through the hatch` places it on both sides. It starts closed and locked; UNLOCK, OPEN, CLOSE, LOCK work with no rules written. Going through a locked door prints "The hatch is locked." (3.6.0)

## Where things sit

```
create the iron hook
  aka hook
  scenery, a supporter with capacity 1
  in the Vestry

create the brass key
  aka key
  on the iron hook
```

`in the <room or container>` and `on the <supporter>`. The room description gets "On the iron hook you see a brass key." for free, and TAKE KEY prints "You take the brass key from the iron hook." (3.6.0)

## A verb needs its trait

Standard verbs check a trait before the story's `on` clause runs. Without the trait the engine refuses first, in its own words, and the story never speaks.

| The player will | The thing needs |
|---|---|
| PULL | `pullable` |
| READ | `readable` |
| OPEN / CLOSE | `openable` (doors have it) |
| UNLOCK / LOCK | `lockable with the <key>` |
| PUT X ON | `a supporter with capacity N` |
| PUT X IN | `a container` |
| WEAR | `wearable` |
| EAT | `edible` |

Seen 2026-09-07: three ropes declared `scenery` with `on the player pulling` clauses. PULL RED ROPE answered "The red rope is not something you can pull." until the ropes became `scenery, pullable`. (3.6.0)

## Rules

```
create the white rope
  aka white, white bell rope
  scenery, pullable
  in the Bell Loft
  states: slack, pulled

  on the player pulling
    the red rope must be pulled: white-too-early
    the white rope must be slack: white-already-rung
    change the white rope to pulled
    phrase white-note
      Inline phrase text, indented under the key.
  end on
```

- Rule heads name the actor: `on the player pulling`, `after the player entering`, `after Marguerite taking`. The old `after entering it` form is `parse.removed-head-it`. (3.6.0)
- `on` runs before the action commits and may stop it; `after` runs once it has happened. `must` and `refuse` lines are legal only in `on` blocks.
- `must` lines read like prose: `<thing> must be <state>: <refusal-key>`, `the player must hold the key: key`, `the player must be in the Loft: key`. The first failing line prints its phrase and the action stops.
- `, once` on a head runs the clause a single time. `first time` / `second time` / `third time` inside a clause pick a body by visit count.
- Statements that do the work: `phrase`, `change <thing> to <state>`, `change the story to <state>`, `move <thing> to <place>`, `award <name>`, `win [<phrase>]`, `lose [<phrase>]`, `kill the player [<phrase>]`, `remove <thing>`, and the acting statement `<character> <verb> <object>`.

## States

- `states: slack, pulled` is one-way: a state can only move forward through the list. Add `, reversible` to go back. Reverting an irreversible state is `analysis.irreversible-state`.
- A state names what a thing *is*. Boolean pairs (`lit, unlit`) and negations are refused by `analysis.boolean-state` and `analysis.negated-state`. Put the fact on a thing you can examine instead: the thrusters are `cold` or `burned`, not `braked` true or false.
- Conditions: `when the red rope is pulled`, `while the fountain is flowing`, `the player has the key`, `the player is in the Nave`, `and`, `or`, `not`, parentheses.
- Four words cannot be state names, although `states:` accepts them: `fresh`, `recent` and `stale` are recency words and `concluded` is a thread word (ADR-320). Standing alone at the end of a condition or before `and`/`or`, `the Hall is fresh` is read as that predicate rather than a state check, and it fails when the rule runs: *"`recency` needs an owner (`it`) in scope — it holds only inside an entity's own rows."* Seen with `fresh`; the grammar gives the other three the same reading. No game here uses any of them. (Chord 3.6.0, engine 5.4.1, 2026-09-16)

## Text

```
define phrases en-US
  no-leaving:
    You look out at the rain. The rain looks back. Not yet.
  hello-chord:
    The win text. `win hello-chord` speaks it as the story ends.
```

- Refusal keys, blocked-exit keys, and `win`/`lose` phrases live in one `define phrases en-US` catalog. The block ends by dedent; no `end`.
- Inline `phrase key` with indented text inside a rule is fine for one-offs.
- `{br}` forces a line break inside a paragraph, for boards, signs, and letters. Lines inside a paragraph otherwise join with spaces.
- A paragraph break is a blank line, everywhere prose lives: create descriptions (consecutive bare paragraphs append as separate paragraphs), `first time`, `phrase` bodies, and `define phrases` entries. Never fake one with `{br}` on the sentence and a lone `{br}` line; that renders two hard breaks inside one paragraph. The No Signal Home port did exactly that for every TypeScript `

` (16 markers, cleaned 2026-09-09) because the translation mapped each `
` to `{br}` without asking whether the break was a line or a paragraph.
- Every bare `{marker}` must name something the story declares, or the gate fails.

## Player

```
create Rowan
  a person
  playable
  starts in the Porch

  Damp, but curious.

before the game starts
  change the player to Rowan
end before
```

The player is a role assigned in exactly one `before the game starts` block. `create the player` is gone (`parse.removed-create-player`); a story with no start block is `analysis.start-block-missing`. (3.6.0)

## Scoring and endings

- `use scoring` in the header; `score <name> worth N` on the thing or room that owns the points; `award <name>` in a rule. Awards are idempotent, so awarding twice counts once. SCORE prints "You have scored 10 out of 20, earning you the rank of a Sexton."
- `win <phrase>` inside an `on` clause ends the story after the phrase and the final rank announcement. After that only the meta commands work. RESTART starts a fresh game; anything else, in a piped `sharpee play` and in `sharpee test` alike, answers `Error: Cannot executeTurn(): the engine is in the 'stopped' phase … The game has ended; only meta commands (RESTART, RESTORE, QUIT, UNDO) are accepted`. (Engine 5.4.1, 2026-09-16)

## Story verbs live in traits, not on entities

```
define action breaking
  grammar
    break the target
    smash the target
    break the target with the instrument
  the target must be reachable
  otherwise refuse break-cant

define trait breakable
  on the player breaking
    the player must hold the pipe wrench: break-need-tool
    it must be intact: break-already
    change it to shattered
    move the brass key to the Patient
    play sound glass-break when client has sound
    phrase break-glass
      You swing the wrench. The glass shatters cleanly.
  end on
end trait

create the glass case
  scenery, breakable
  states: intact, shattered
```

A verb the story defines dispatches through traits. An `on the player breaking` clause written directly in the entity's `create` block passes the gates and then fails at load: "entity `on` clauses never fire on the dispatch path". Put the clause in a `define trait`, refer to the entity as `it`, and add the trait word to the entity's kind line. `otherwise refuse <key>` on the action covers every target without the trait. Standard verbs (`turning`, `touching`, `examining`) still take entity clauses. Add a pattern to a standard verb with `extend action touching` / `grammar` / `reach into the target`. (3.6.0, Fever Dream, 2026-09-08)

## Prose that changes with state

Two mechanisms, different jobs:

- `on the player examining` with one `phrase … when <condition>` line per state **replaces** the description. Conditions can combine: `when the iron valve is idle and corruption`. Use it for things whose whole text changes.
- `phrase detail while <condition>:` **appends** to the description, inside the same paragraph, and works on rooms as well as things. Several `detail` phrases with exclusive conditions on one entity are fine. Give the room a short neutral base sentence and put the state-specific text, including the exit sentence, in each detail; otherwise the appended text lands after the exits.

Story states are bare words in conditions: `while normal`, `when clarity`, `while not normal`, `phrase x when corruption`. (3.6.0, Fever Dream)

## Text and state are rendered after the turn's clauses run

Changing a state in `after the player entering` (or in an `on every turn` daemon that fires the same turn) changes the room description the player is about to read: the text is rendered after the clauses, not before. To let the player see a description once before a state flips, delay the flip a turn with a sequence:

```
create the Cistern
  states: sealed, breached
  after the player entering while clarity, once
    change the Cistern to breached
  end after

define sequence the spray exposure
  when the Cistern becomes breached
  1 turns later
    change the story to corruption
    play sound spray-hiss when client has sound
    phrase spray-exposure
end sequence
```

Sequence steps are `at turn <n>`, `<n> turns later` (always "turns", even for 1), or `when <owner> becomes <state>`. (3.6.0, Fever Dream)

## Containers, keys, and things out of play

- `scenery, a container, openable, lockable with the brass key` starts closed but **unlocked**. Add `starts locked` for a cabinet the key must open. Doors do start locked.
- A thing created with no `in`/`on` line is out of play until a rule moves it: `move the trapdoor to the Corridor`, `move the brass key to the Patient` (into a person's inventory). That is the way to conceal something Chord has no flag for. Moved straight into a carrier, such a thing lists without its article: Fever Dream's inventory reads "a pipe wrench, brass key". Moved into a room first, it lists normally ("You can see a brass key here."). Cosmetic, and still open at engine 5.4.1 (2026-09-16).
- Chord cannot rename an entity. Carry a transformed name as an `aka` alias.
- Something that shows only while a garment is worn (Fever Dream's spectacles): `the player wears the spectacles` is a condition, `remove the trapdoor` takes a thing back out of play, and a state that must go back needs `states, reversible: hidden, revealed` (`analysis.irreversible-state` otherwise). Undo the reveal in a header daemon, `on every turn while the trapdoor is revealed and not the player wears the spectacles`, not in `after the player taking_off`: the derived rule tests type `take off spectacles` without being able to arrange the garment as worn, and fail the rule with `ENTITY_NOT_FOUND`. The daemon is skipped by them (`predicate-wears`), so cover it with an authored card. (Engine 5.8.2, 2026-12-27)
- A test branch that forks after a garment is worn or a thing's state changed can read wrong after the runner restores the fork: Fever Dream's `phrase detail while the trapdoor is lifted` and `while the player wears the spectacles` both stopped printing in a branch forked below the trapdoor, while the same commands typed from the start pass and the browser's own session restore is right. Fork such a branch from the root and replay the setup. (Engine 5.8.2, 2026-12-27)
- When a wandering character tries a locked door in the player's room, the player reads the refusal: a `wanderer with move-chance 100` beside a locked iron door prints "The iron door is locked." on every WAIT. An engine bug, the same on 5.8.2 and 5.8.4, seen in No Signal Home (Lis at the cargo bulkhead). In John's bug report of 2026-12-29. (2026-12-28)

## Small syntax that bites

- A room whose name has no article (`create Cold Storage`) cannot be a placement target: `in Cold Storage` is read as a trait line (`analysis.trait-not-declared`: *"Trait `in cold storage` is not declared"*). Give rooms the article (`create the Cold Storage`) and use it everywhere.
- A `##` comment needs a blank line before and after it (`lex.comment-blank-lines`).
- Media: `define sound glass-break from "sfx/glass.ogg"` with the file at `assets/sfx/glass.ogg`. The build keeps the `sfx/` folder beside the page, and the hub's Pages workflow deploys `sfx/`, so no layout tricks are needed for sound: Fever Dream's three sounds are live on the hub this way (checked 2026-09-16). Play with `play sound glass-break when client has sound`; a region's `after the player entering` / `after the player leaving` pair carries `play ambient` / `stop ambient`.

## What the standard library already has (3.6.0)

Before defining a verb, check the standard action ids: `looking_under`, `looking_behind`, `searching`, `digging`, `climbing`, `using`, `turning`, `pulling`, `pushing`, `inserting`, `putting`, `unlocking`, `switching_on`, `wearing`, `reading`, `inventory`, `help`, `hints`, `smelling`, `listening`, `touching`, `throwing`, `giving`, `entering`, `attacking`, `eating`, `drinking`, `waiting`, `sleeping` and the rest. Underscored names are written as they are in rule heads (`on the player switching_on`). A synonym is one `extend action` line; the slot word must be the one the action already uses: `taking` calls it `the item`, `examining`, `pushing`, `pulling`, `searching`, `opening` call it `the target`, `inserting` uses `the item` and `the container`. Guess the Verb carries about fifty of these lines. (Guess the Verb, 2026-09-08)

A story verb whose pattern restates a standard one wins for every target: `turn the target` under a story `dialing` action stole the kitchen faucet from the standard `turning`. Give the story verb only the patterns the standard library lacks.

## Refusal, mutation, and the one order they may come in

- `refuse` lines must precede every `change`, `move`, `set`, and `award` in a clause (`analysis.refusal-after-mutation`). A clause either refuses or mutates; it cannot do the work and then stop the standard action.
- `refuse when not …` is not a form (`analysis.negated-requirement`). State the requirement positively: `the player must hold the garden trowel: dig-need-tool`, `it must hold the clock spring: wind-missing-spring`, `the player must be in the Garden: dig-nothing`. Plain `refuse when <condition>: key` is legal; in the gate's own words it is "for hazards that are present", not requirements that are missing. (Engine 5.4.1, 2026-09-16)
- When the standard action refuses after your `on` clause ran (a scenery thing being taken or pushed without the matching trait), everything the clause did is discarded, text included. To let a standard verb mutate the world, the action has to commit: give the thing the trait (`pushable`, `pullable`, `climbable`, `diggable with the tool`) or make it portable and act in `after`. The doormat in Guess the Verb is portable so that `take mat` commits; its `after the player taking` reveals the key, awards the point, and moves the mat back. (Re-checked against engine 5.4.1, 2026-09-16: a scenery boulder's `on the player pushing` changed its state and spoke, and after "The boulder is fixed in place." neither had happened.)
- An `on` clause that speaks replaces the standard action's own text for that turn; a clause that only mutates lets the standard text print. `search overcoat` printed only the story's line.
- `it` is only a word inside `define trait`. In a `create` block, name the thing.
- The player cannot be made to act (`the player opens the trunk` is `analysis.act-player-actor` in a reaction, and `analysis.act-in-intercept` in an action body, where no character may act), and `set the trunk to open` is not a form (`analysis.unknown-entity`: it reads `open` as a thing). (Engine 5.4.1, 2026-09-16) A container the story wants "unlocked" by an event is a state (`latched`, `released`) gated in `on the player opening`; the player still types OPEN.
- Scores awarded from more than one place, or from a trait or action body, belong in the story header (`score iron-key worth 1` under `use scoring`). A score declared on an entity is only awardable from that entity's own clauses.

## Movement synonyms, and winning on a score

```
extend action going
  grammar
    head north
      means direction north
    proceed up
      means direction up
```

A `means <key> <value>` line under a pattern sets that pattern's semantic default, which is how the standard going rules carry their direction. Twelve literal patterns cover `head` and `proceed` for the six directions; a slot (`head the direction`) does not work, and still does not at engine 5.4.1: HEAD EAST answers "You can't see any such thing." (Sample, 2026-09-08; re-checked 2026-09-16)

Chord has no score condition, so a game that wins "when the score reaches 10" gives each scored discovery a state and checks them in a header daemon:

```
  on every turn while the dusty journal is consulted and the rusty coin is polished and the golden ring is found and the silver locket is glowing
    win victory
  end on
```

It fires on the turn the last one flips, after that turn's own text, which is what Inform's every-turn rule did. (Sample)

`use the item on the other` cannot be an `extend action unlocking` line: the first noun binds as the action's target whatever the slot is called, so the key becomes the thing being unlocked (USE KEY ON DOOR: "The iron key can't be unlocked." — still so at engine 5.4.1, 2026-09-16). Keep USE as a hint action. A plain thing can be `openable` on its own (a journal); OPEN then commits, `after the player opening` awards and speaks, and READ carries the same passage through `on the player reading`.

## Clocks, regions, NPCs, and the rest of the toolbox (No Signal Home)

No Signal Home exercises most of what the language has. The forms below all compiled and ran at 3.6.0 on 2026-09-08.

- **Clocks.** `define sequence <name>` with steps `at turn 10`, `when <owner> becomes <state>`, `N turns later`; each step holds statements, and `kill the player <key> when <condition>` inside one is a timed death. Every command spends a turn.
- **Regions.** `create the Lower Deck / a region / containing <rooms>` with `after the player entering, once` on the region: the moment the player crosses in, the story's own state flips (`change the story to boarded`) and a sequence keyed on `when the story becomes boarded` starts counting.
- **A daemon that nags.** `on every turn while the proximity alarm is screaming / phrase alarm-nag` in the header, with `define phrase alarm-nag, cycling … or … or … end phrase` rotating three lines. This is the Chord stand-in for a global action interceptor, which the language does not have.
- **People.** `a person, proper, passive` / `guard` / `wanderer with move-chance 30`, `pronouns she`, a `states:` line for their arc, and `define topics for <name> / about "the cargo", "the hold": phrase <key> / end topics` for ASK. A guard announces "Okafor blocks your way!"; a wanderer follows and "notices you".
- **Doors and openings.** A door between rooms is `a door` named on both rooms' exit lines (`through the pressure hatch`). One that should stand open needs `openable` and `starts open`, and the gate then lives on the room (`south is blocked while the docking controls is not sealed: key`). A keyed door is `a door, lockable with the <key>` and starts locked; a keyed container needs `starts locked` as well.
- **Scenery that reads.** `readable` alone prints "The sign reads:" and nothing else. Give it `on the player reading / phrase <key>` with the text. (Still so at engine 5.4.1, 2026-09-16.)
- **Hidden things.** `concealed` on a thing placed in a room; the standard SEARCH in that room reveals it ("Hidden here, you discover: a data chip").
- **Cutting.** `scenery, plural, cuttable with the cable snips` plus `on the player cutting`; the standard `cutting` action carries the tool check, the clause carries the story.
- **Grammar patterns are literal words.** `fire thrusters` is a phrase; `fire the thrusters` declares a slot named `thrusters` (`analysis.slot-shadows-entity`). Never write `the` in a pattern unless you mean a slot.
- **Turns are visible.** The alarm clock's `at turn 10` counts every command including LOOK and EXAMINE; the tests document has to spend exactly that many.

## Things that compile but do nothing

All three re-checked against engine 5.4.1 on 2026-09-16 (Chord 3.6.0).

- Per-entity `phrase taking-fixed-in-place:` (and the other standard-message aliases) inside a `create` block passed the gates and never changed the output. Use `on the player taking` / `refuse desk-heavy` with your own phrase instead.
- A free-text slot (`the code is a topic`, `the code takes the rest of the line`) never reaches the action body. At engine 5.3.0 it was parsed as an entity (`dial 739` answered "You can't see any such thing."); at 5.4.1 both forms answer "You can't do that." whatever is typed. An entity slot (`poke the target`) runs its body normally, so it is these two slot types that fail, not slots. Digits are not allowed in grammar patterns either. Guess the Verb dropped typed combinations and opens the safe from the known numbers.
- `extend action going` with `head the direction` treated the direction as an entity. Only the *slot* fails: literal patterns with `means direction <dir>` work (see "Movement synonyms" above). Guess the Verb carries thirty of them — `head/walk/proceed <dir>` for all six, plus `upstairs`, `downstairs`, `ascend`, `descend`, `climb stairs` — and each one moves the player. (2026-09-17)
- `means target <alias>` on a pattern of a *non-going* action compiles and does nothing: bare `dig` with `means target bed` still answered "Dig what?". `means` appears to be wired for the going rules' direction only. (Guess the Verb, engine 5.4.1, 2026-09-17)

## `win` does not stop the clause

A `win` (or `lose`, or `kill the player`) that fires conditionally does **not**
halt the statements after it. They all still run, so a naive fallthrough prints
after the ending:

```
> shoot east
The arrow goes into the dark and something very large stops breathing.

*** You have killed the wumpus ***

The arrow clatters off bare rock. Somewhere, something wakes up.
```

Every statement after a conditional ending needs its own guard. Naming the
condition twice (once positive for the `win`, once negated for the rest) works
but duplicates a long predicate. Cheaper: have the winning case set a state, and
key everything off the state.

```chord
  change the wumpus to shot when the player is in the Cave Mouth and the wumpus is in the Font
  ...
  win kill-wumpus when the wumpus is shot
  phrase arrow-missed when not the wumpus is shot
  move the wumpus to a random adjacent room when not the wumpus is shot
```

(Hunt the Wumpus, 3.6.0, 2026-09-10; still so at engine 5.4.1, 2026-09-16)

## Advancing a one-way state ladder, written backwards

Statements run in order, so stepping `states: sleeping, stirring, hunting` one
stage per event has to be written from the far end back, or a sleeping thing
advances twice in the same turn:

```chord
  change the wumpus to hunting when the wumpus is stirring
  change the wumpus to stirring when the wumpus is sleeping
```

Forwards, the first line makes it `stirring` and the second immediately sees
`stirring` and pushes it to `hunting`. (Hunt the Wumpus, 3.6.0, 2026-09-10)

## Adjacency: no predicate, but there is a destination

There is no adjacency condition — "is X next to Y", "the room north of here" —
and the ADR names that a deliberate non-goal. But `move <thing> to a random
adjacent room` **is** a statement, and works. So a wandering hazard is easy; a
rule that reasons about the map is not, and the map, being hand-authored, is
authoring-time data anyway. A room can name its own neighbours in a `detail`
condition, and an action can carry one line per square of the map:

```chord
  phrase detail while the wumpus is in the Font or the wumpus is in the Sump:
    Blood is smeared along the walls here.
```

Because the condition tests where the thing *is*, it stays correct when the thing
moves. (Hunt the Wumpus, 3.6.0, 2026-09-10)

## A thing in the room the player should not see listed

`concealed` on a thing keeps it out of the room listing. Without it a hazard the
player walks into announces itself one line before it acts: "You can see wumpus
here." (Hunt the Wumpus, 3.6.0, 2026-09-10)

## Asking about the room the player is standing in

There is no working `the player's location is …` condition — the possessive
parses, but a state on it is `analysis.unknown-value` (*"`strange` is not a state
or a known trait"*, engine 5.4.1, 2026-09-16) — so "how does this room
compare" looks like one line per room. It is not. A condition that mentions `it`
is **open** — a predicate over entities — and `any <condition>` asks whether
anything satisfies it. Put the player in the condition and `any` finds the one
room that is both in that state and holding the player:

```chord
define condition here-new: it is seen-once and the player is in it
define condition here-again: it is seen-twice and the player is in it

define action recalling
  grammar
    map
    remember
  phrase recall-new when any here-new
  phrase recall-again when any here-again
```

Three lines instead of one per room per state. `no <condition>` is the negative
form. Applying `any`/`no` to a *closed* condition (one that never says `it`) is
`analysis.closed-condition-selection`, and testing an open one for plain truth is
`analysis.open-condition-truth`. (Hunt the Wumpus, 3.6.0, 2026-09-11)

## `after the player entering` does not fire for the starting room

Being placed somewhere is not entering it. A room whose state is stepped on the
way in stays on its initial state while the player stands in it at turn one,
which reads as a bug and gates nothing. Seed it in `before the game starts`
alongside whatever else that room needs. (Hunt the Wumpus, 3.6.0, 2026-09-11; still so at engine 5.4.1, 2026-09-16)

## `move the player` in a start block: gate-clean, and wrong

```chord
before the game starts
  change the player to the hunter
  move the player to the Shambles      ## gate-clean, and the story will not load
  move the hunter to the Shambles      ## works
end before
```

The first form passes every gate. What happens next depends on the engine. At
5.3.0 it did nothing, leaving the character wherever `starts in` put them; the
same block was placing hazards, so they moved and the player did not, which is
how Hunt the Wumpus first started a playthrough already inside the slime pit. At
5.4.1 the story refuses to load: `Error loading story: No player entity exists
yet.` That settles why — `the player` is not bound until the start block has
run, even after `change the player to`. Louder than before, and still not caught
by the gates. Name the character, not the role. (Chord 3.6.0; engine 5.3.0 on
2026-09-11, engine 5.4.1 on 2026-09-16)

## `phrase detail` is prose, not layout

A `detail` must carry a `while <condition>` (`analysis.detail-unconditional`:
unconditional detail belongs in the description), it appends *inside* the
description's paragraph, and it **silently drops `{br}`** — at the start of the
text, in the middle, anywhere. So a detail can never be given a line of its own.
It is the detail and not the client: at engine 5.4.1 an ordinary phrase broke its
line on `{br}` in the same run, while the detail joined both halves with a space
(2026-09-16).

Anything the player needs to find at a glance — an exit list, a readout — wants
a header daemon instead, whose output is its own block:

```chord
  on every turn
    phrase tunnels-cistern when the player is in the Cistern
    ...
  end on
```

A bare `on every turn` with no `while` is legal, and it correctly prints nothing
on a turn the player dies, because the kill ends the turn first. (Hunt the
Wumpus, 3.6.0, 2026-09-11)

## Computed text, if a hatch is genuinely warranted

Verified while building (and then removing) an ASCII map drawn from live world
state. Useful the next time the language truly cannot say something:

- `sharpee build` handles a hatch-bearing story — `hasHatches` selects a build
  route rather than failing it, and the build prints a notice that the bundle now
  carries author code.
- A `define text` producer can read the world. Entities are enumerable by walking
  the id space, which is **base 36** with a kind prefix (`r01`..`r0p` for 25 rooms,
  `a02` an actor, `o01` an object) — `r10` does not exist, so a decimal probe stops
  at `r09` and looks like a dead end. `entity.traits.room` carries `visited` and
  `exits`; `world.getContainingRoom(id)` locates anything.
- The prose pipeline collapses every run of whitespace. The exemption is on the
  phrase: `{ kind: 'literal', whitespace: 'verbatim', text: … }`. That puts real
  spaces in the DOM; the browser still needs `white-space: pre-wrap` from the
  author stylesheet.
- **Fixed-width text is a platform feature, but not from Chord.** `decorations.css`
  ships an ADR-174 vocabulary — `sharpee-font-mono`, `sharpee-code`,
  `sharpee-command`, plus colours, sizes, `center`, `indent`. The bracket spelling
  `[font-mono:…]` in phrase text does **not** reach it at 3.6.0; it renders
  literally in the terminal and the browser both (still so at engine 5.4.1, with
  no `sharpee-font-mono` span in the page, 2026-09-16). A hatch can attach it
  structurally, and that does produce a real span:

  ```ts
  decorations: [{ className: 'sharpee-font-mono', content: [grid] }]
  ```

(3.6.0, 2026-09-11)

## Combat, light, and containment (Dungeon, 2026-09-17)

Found translating Dungeo's opening; engine 5.4.1, Chord 3.6.0. Detail and the transcripts behind each line are in `dungeo-sharpee/docs/translation-notes.md`.

- **A combat kill is invisible to Chord, so watch what the body drops.** Chord cannot read a combatant's health (`analysis.unknown-counter`), and an `after the player attacking` clause on a combatant never fires: the extension owns that seam. Give the villain `drops-inventory true` and key everything on the dropped weapon: `north is blocked while the troll holds the bloody axe`, and a region daemon `on every turn while the troll is in the Troll Room and not the troll holds the bloody axe` that speaks and `remove`s the body. Blows draw on the seeded stream, so a pinned tests seed fixes the fight.
- **`guard` is a bare adjective** (`a person, guard, combatant with …`); `a guard` is `analysis.unknown-kind-noun`. The player needs `combatant with health N` or villain blows do nothing. The extension's miss line is unconjugated for a villain ("swings … but miss!"); `override message attacking-combat-attack-missed` with `{You} {swing} at {the target} but {miss}!` fixes it.
- **`is in` counts carried things.** `the bloody axe is in the Troll Room` is true while the troll in that room holds it. Use `holds` to tell the two apart.
- **No statement can switch a light off.** `set` writes only fields of a story's own `define trait` data, never the engine's light source, and the light-source fuel model does not burn. A battery is a story counter burned by a header daemon; at zero, move a separate dead lamp into the holder's hands (or the lamp's location) and `remove` the lit one. Gate the daemon on a state the swap advances: a removed thing keeps its lit flag, and a daemon still firing on it throws `Cannot move to <thing>'s location — <thing> is offstage` every turn.
- **Walking into the dark is allowed; there is no grue.** The engine only withholds the description. A grue is a header daemon over a story counter, with dark rooms listed in a region and light sources in a named condition.
- **A room is a direct member of one region only** (`analysis.region-double-membership`); nest the smaller region inside the larger instead.
- **A two-way exit line infers its reverse.** Classic maps are full of exits that do not mirror (north out, west back); write each on its own room with `, one-way`.
- **`room name:` is not in this engine** (`analysis.trait-not-declared`), so rooms need distinct names.
- **Naming the playable character `you`** passes the gates and fails to load: `No player entity exists yet.`

## Random exits, counting, and several blocks on one exit (Dungeon, phase 2, 2026-09-17)

Engine 5.4.1, Chord 3.6.0; transcripts in `dungeo-sharpee/docs/translation-notes.md`.

- **Moving the player from a room's `on the player going` clause does not stick.** The new room's description prints, then the move is rolled back and the player is where they started, with an engine warning about a missing `if.event.went`. Going moves the actor from the location it read at the start of the command.
- **A room whose exits lead somewhere at random is a transit room.** Point every direction one-way at a transit room whose exits are the real destinations and whose `after the player entering` clause is `move <the character> to a random adjacent room`. A moved arrival prints the destination and fires its entering clauses, the draw is seeded, and a destination listed twice keeps double odds. The cost: the transit room's heading and description show on the way through, so make the description the line the player should read.
- **Counting what the player carries works:** a story counter reset in a header daemon, then `each carried-item / raise baggage by 1 / end each` over `define condition carried-item: the adventurer holds it`. `holds` counts direct contents only, so a full sack counts once. Exits can then read it: `up is blocked while baggage > 2: too-much`.
- **One direction can carry several blocked lines**; the first whose condition holds speaks. Order them from most specific to least.
- **A `light-source` that is never switched** (a torch that is always lit) lights the room from a hand or the floor, but `is lit` reads false for it. Test where it is instead. Switching off another lamp while carrying it still prints "plunging the area into darkness", though the room stays lit.

## `override message`, and what it will not reach (Guess the Verb, 2026-09-17)

Chord's answer to Inform 7's `printing a parser error` activity. Engine 5.4.1, Chord 3.6.0.

- **The catalog is closed and action-scoped.** `override message <alias>` validates against
  `MESSAGE_OVERRIDE_ALIASES` — 742 aliases across 58 standard actions
  (`@sharpee/chord/message-alias-catalog.js`). A misspelling is
  `analysis.unknown-message-alias` with a nearest-match suggestion, so the gate teaches the
  names. `override messages <locale>` takes a whole block of `alias: text` entries instead.
- **True parser errors are outside it.** `parser.error.unknownVerb`,
  `parser.error.entityNotFound` and their siblings
  (`@sharpee/lang-en-us/data/messages.js:24-67`), and the `core.entity_not_found` /
  `core.command_failed` fallbacks (`language-provider.js:69-82`), have no alias. "I don't
  understand that." and the bare "You can't see any such thing." **cannot be reworded from
  Chord.** A game that wants fewer of them has to push work down a layer: more `aka` nouns
  and more grammar patterns, so the parser is reached less often.
- **Only the simple template forms substitute.** `{You}`, `{can't}`, `{have}`, `{are}`,
  `{find}`, `{the item}`, `{the target}` all resolve. `{capitalize the item}` and
  `{verb:is item}` — both of which appear in the stdlib's own defaults — print **literally**,
  braces and all. Copy a default message as your starting point and you will ship
  `{capitalize the item} {verb:is item} fixed in place.` to the player. Rewrite around them.
- **An override only fires for a thing already in scope, so half the tempting aliases are
  dead.** Guess the Verb shipped sixteen and had to delete six after probing each one:
  `examining-cant-see`, `examining-not-visible`, `examining-nothing-special`,
  `searching-not-visible`, `taking-cannot-take` (an unknown or out-of-scope noun fails in
  the parser, before any action runs) and `going-no-exit` (`going-no-exit-that-way` gets
  there first). Probe every alias with a command that should trigger it — a dead override
  compiles, reads as working, and never prints. The corollary is Inform 7's own finding:
  for an unknown noun the only defense is the noun layer.
- **A multi-variant override does not substitute at all.** With `, first-time` (or any
  strategy) and `or`-separated variants, *every* `{…}` printed literally, in both variants.
  One variant per override until this is fixed.

## `discard` prints nothing (engine 5.4.1)

`discard` is in the engine's dropping vocabulary (`@sharpee/lang-en-us/data/verbs.js:158`,
alongside `drop`, `put down`, `throw away`) and produces **no output at all** — the item is
dropped, silently. It stays silent whether or not the story declares `discard the item` on
`extend action dropping`, so it is not a shadowing problem. `drop` and `throw away` are
fine. Shadow it with a story action if you care about the workspace rule that silent
output is a bug. Found by sweeping every grammar pattern through `sharpee play` and
flagging empty responses, which is worth doing once per game.

## Sweeping the noun layer (Guess the Verb, 2026-09-17)

Inform 7's findings call the noun layer the hidden killer, and it is the one layer that
cannot be spot-checked: a missing alias is indistinguishable from a word the author never
considered. Two sweeps, both cheap, both worth keeping as tests-document branches:

- **Alias sweep.** Parse every `aka` out of the story, examine each one in the room where
  its thing is in scope, and compare the response against that thing's *canonical* name.
  Comparing to the canonical response — not merely checking for "can't see any such
  thing" — is what catches a word that silently resolves to the *wrong* entity, which is
  the disambiguation hazard. Guess the Verb: 267 aliases, all exact.
- **Prose sweep.** Tokenise every room description and the descriptions of the things in
  it, drop a stopword list, and examine what is left in that room. Expect a long tail of
  verbs and adjectives; triage the residue by hand. Guess the Verb's first run flagged
  131 words and 19 of them were real nouns, including `numbers` — the entire clue to the
  safe combination, which until then answered "You can't see any such thing."

Adding aliases can *create* ambiguity, so re-run the alias sweep afterwards and check for
"Which do you mean" as well as for misses.

## An action body carries requirements and mutations (Guess the Verb, 2026-09-17)

A `define action` body is not limited to `phrase <key>`. This whole block is gate-clean and
runs, which is how a bare verb gets real behaviour without a target to hang a trait on:

```
define action digging-here
  grammar
    dig
    dig here
  the player must be in the Garden: dig-nothing
  refuse when the flower bed is dug: dig-already
  the player must hold the garden trowel: dig-need-tool
  change the flower bed to dug
  move the brass mechanism to the Garden
  award mechanism-found
  phrase dig-here-found
```

The `refuse`-before-`change` ordering rule still applies. This is the Chord answer to I7's
"bare verbs need a separate action applying to nothing, with location-based context".

Note the scope trap on hint actions: a slot only matches something **in scope**, so
`go to the target` never fires for `go to kitchen` (the Kitchen is not in scope from the
porch) — it falls through to the parser instead. Name the real destinations as literal
patterns and keep the slot form as a fallback.

## Visual effects from the story (Fever Dream, 2026-09-21)

Engine 5.4.1, Chord 3.6.0. The design is `fever-dream-sharpee/docs/adr/0001-mood-overlay-story-signals-page-renders.md`.

- **The story can signal the page without a hatch.** `transition <kind>` and `emit media-transition with kind "<k>" and durationMs <n> when client has transitions` both compile. The standard `transition` channel carries `{kind, durationMs}`, and the browser adds the class `transition-<kind>` to `.sharpee-window` for `durationMs` (default 250), then removes it. Removing the class stops a CSS animation, so anything longer than a blink needs the `emit` form. Payload keys are taken literally: `duration ms` stays two words, so write `durationMs`.
- **The tests document can see it.** `"channels": [{ "id": "transition.kind", "is": "glass" }]` passes, and the harness has the `transitions` capability, so a gated `emit` fires there. `is` takes a string only: a numeric field like `durationMs` cannot be asserted.
- **Page JavaScript has one home, and it costs a gate warning.** Devkit bundles only `src/browser-entry.ts` and copies only the author CSS and `assets/`, while `build.py --force` rewrites `play.html`. An entry that imports page code must carry `custom-entry:`, and `check_games.py` WARNs on it. Regenerate it by hand after every engine bump.
- **Mood colours belong on the `--theme-*` tokens.** Scope them to `html[data-theme="<default>"][data-…]` so a theme the player picks wins, and the hub's `!important` override wins over both. Register the colour tokens with `@property` to fade them (every built-in theme uses plain hex values for them; `--theme-desktop-bg` is a `var()`, so leave it out).
- **Scenery is never listed**, so a thing the player must find needs a `phrase detail while …` line on its room. The Fever Dream translation dropped one of those, and the glass case the key hangs in went invisible (its #3).
- **Verifying effects in the desktop preview:** a hidden pane runs no animation frames, so a CSS transition sits at time 0 and a computed colour reads as the old value. Read values with `transition: none` injected, and check `animationName` rather than watching for motion. `127.0.0.1` and `localhost` keep separate browser storage, so a test run on one leaves the user's save on the other untouched.

## Sound and effects on the page: three engine faults (5.8.4, 2026-12-29)

Each was reproduced with a small story, and all three are in John's bug report of that date.

- **Only the last sound and the last transition of a turn reach the page.** Two clauses that each `play sound` on one turn lose the first cue, with no warning, and the tests still pass because `sound.emitted` fires for both. Fever Dream's `src/cues.ts` works around it (its ADR 0002); copy that before adding a second cue to any game.
- **`play ambient` and `play music … looping` start again from the beginning on every command.** Do not add a long bed or music until that is fixed.
- **A sound's file plays even when the player is out of earshot,** at full volume. Only the text (`heard:`, `heard from afar:`) follows `audible` exits.

## Chord 3.6 to 4.0 (Dungeon, engine 5.5.0, 2026-10-27)

Verified by upgrading `dungeo-sharpee`; the other games followed on 2026-11-18 (next section). Each break has a diagnostic that names the fix, and a script does the bulk of it.

- **The kind leads every block.** A bare scenery thing, treasure or key starts `a thing`; `a container` / `a supporter` moves to the front instead of following `scenery`. Diagnostics: `analysis.missing-kind-noun`, `analysis.kind-not-first`. The inline form `create the Potting Shed, a room` is also legal.
- **`with max items N` / `with max weight N` / `with capacity N` become `holds N`**, a line of its own on a container or supporter (`parse.removed-capacity-setting`).
- **Regions are declared from the rooms.** A room carries `in the <region>`; `containing` is gone (`parse.removed-containing`); regions do not nest and a room is in one region only; a region with no rooms is `analysis.region-memberless`. A region that existed only to host a daemon can usually fold into the room.
- **Hatches (`define text|action|chain ... from`) no longer exist.** A story is pure IR.
- **`use state-machines` is an error**; `define machine` is core.
- **The tests document is a directory**, `<id>.tests/` (ADR-355): `manifest.json` (`version` 3, `story`, `seed`) and one `<segment id>.json` per run of cards between fork points, each naming its `parent` and fork `ordinal` (0 is the line's continuation, 1..n its branches); every card has an 8-character `id`. `sharpee test` refuses a tree that is not byte-for-byte canonical, so never hand-edit it: convert and edit through `@sharpee/branch-tester`'s `tree-document.js` (`ensureSegmentIds`, `segmentTree`, `assembleTree`, `checkCanonicalTree`), reading `node_modules` by absolute path. Add `<id>.tests/*.json text eol=lf` to `.gitattributes` or a Windows checkout turns the tree CRLF and the gate fails. The workspace's `tools/testdoc.py` reads both forms, and `check_games.py`, `build.py` and `tests_report.py` use it.
- **A command sent to a finished game is a test error now**, not recorded output (the 3.6-era `The game has ended` probe card is a failing card). Keep the fatal command and the `restart` card.
- **Seeded draws shift between releases**: a card that depends on a random outcome (a grue, a fight) can move a turn at the same seed. Re-capture it.
- **The derived rule tests** (ADR-356) run beside the authored tree, and a daemon whose guard the arranger cannot satisfy fails them. `is lit` cannot be arranged for a switched lamp; gate on `is on`.
- **Re-derive `src/browser-entry.ts`** as always (`tools/check_games.py` catches a stale one). `{{THEMES_JSON}}` is the pretty-printed `{ id, name }` object array the previous entry already carries (`{ id: 'modern-dark', name: 'Modern Dark' }`, eight-space items, a six-space `]`), not a list of id strings. The gate's regex needs that exact shape.
- **An entity-keyed topic about a `concealed` thing fails the derived tests** instead of being skipped: the arranger moves the thing next to the speaker, it stays concealed, and the ask answers `unknown_topic`. In play it works once the player has found the thing. No Signal Home's fix (its #35) keys the topic on text and gates the phrase on holding the thing: `about "the data chip", "the chip": phrase vasik-chip when the player holds the data chip`. Before the find, the character gives the stock "doesn't know" line.
- **Converting a 3.6 tests document:** mint the root and every branch `id` with `createSegmentId`, drop the old `branch` numbers (unknown keys are malformed), run `ensureSegmentIds` for card ids and continuations, write `segmentTree`'s files, then confirm with `checkCanonicalTree`. No Signal Home's 147 cards became 18 files.
- **In a git worktree,** run `npm ci` in the worktree and pass the worktree *path* to `check_games.py` and `build.py`. They read `node_modules` relative to the game, and a bare game name resolves to the main checkout.
- **What closed:** a vehicle kind (the bucket example in the guide is a two-stop line whose `position` reads whether it holds the water), `light-source ... starts unlit` with PUT OUT, `powered by <thing>` (remove the battery and the room goes dark by itself, the switch stays on), `settable` dials with word-named states, `attached to` / `detachable`, `breakable` / `fragile` / `flammable`, `night-vision`, backdrops, hidden exits (`north to X while <condition>`), `rooms Maze 1 to 12`.
- **What did not** (spiked at 5.5.0): `after the player attacking` on a combatant never fires and health is unreadable; `move ... to a random adjacent room` out of a going clause still prints the new room and then moves from there; no revival policy, no negative scores; no free text reaching an action.

## Moving the last 3.6 games to Chord 4.0.3 (engine 5.6.3, 2026-11-18)

Hello Chord, Sample, Fever Dream and Guess the Verb went from 5.4.1 / Chord 3.6.0 to 5.6.3, and No Signal Home and Wumpus were bumped. What the section above does not say:

- **`remove from action <name>` takes the standard action's name as the diagnostic prints it** (`switching_on`, `looking_under`), and each line under it must be a whole standard rule. A rule with an alternation is written `talk to or with the target`; `|` is a parse error, and `talk to the target` alone is `analysis.unmatched-removal-pattern`, whose message lists the action's rules. Releasing `talk to|with` also releases TALK WITH, so give the story action the same `to or with` line or that wording falls to nobody.
- **Releasing the words keeps the old behaviour.** Before 5.6.1 a story action that repeated standard grammar silently won, so `remove from action` above the story action changes nothing in play. It is the fix for a game being moved, not redesigned.
- **`breaking` and `breakable` are platform words.** A story trait named `breakable` is `analysis.trait-name-taken`, and `on the player breaking` is `analysis.breaking-after-only`. Fever Dream's verb became `smashing` on a `smashable` trait.
- **`play sound` takes no `when client has sound`** (`analysis.play-sound-client-has`); `play ambient` and `stop ambient` still do.
- **`play sound` from a thing that has left the world fails the turn** with "One of the story's rules failed here: Expected an entity". A fully eaten thing leaves the world (since 5.6.0), so a sound in its `after the player eating` clause breaks, and moving it to `on the player eating` does not help. Fever Dream plays it from the header: `on every turn while clarity, once`. A sequence with `0 turns later` compiles and did not play it on that turn.
- **The story header takes no `##` comment** (`parse.header-field`), and a comment elsewhere needs a blank line on both sides (`lex.comment-blank-lines`).
- **A card with `ending` must be the last card on its line.** `sharpee test` counts an ending as reached only on a card that carries `"ending": "<id>"`, and reports any card after it as never run. The restart branch therefore leaves `ending` off its fatal card and goes on to `restart`.
- **An `events` assertion catches what the output cannot**: `"events": ["sound.emitted"]` proves a cue fired on that turn.
- **Two engine changes showed up in Guess the Verb's 802 cards.** TURN on a thing that cannot turn now gives the story's `override message turning-cant-turn-that` where the engine used to say "You turn the brass doorbell." And a direction phrase such as `climb staircase / means direction up` now also matches CLIMB THE STAIRCASE.
- **A custom `src/browser-entry.ts`** (Fever Dream's mood hook) is re-derived by rendering the template with the game's four values and putting the custom lines back. The 5.4.1 entry imported `./hatch-modules.js`, which no longer exists in the template.

## Known limits

- **A finished story used to be unrecoverable; it is not any more.** Between
  2026-09-10 and 2026-09-11 the engine stopped at `win` / `lose` / `kill the
  player` and *everything* after it — typed commands and the browser client's own
  File → Restart — threw `Engine is not running`, leaving the player with a raw
  error on every keystroke and no way back but reloading. Fixed upstream: RESTART
  after an ending yields a genuinely fresh game, random placement re-rolled
  (verified 2026-09-12). Other commands still get an error rather than prose,
  though now one that names the way out — see Scoring and endings above. If you
  meet `Engine is not running`, the toolchain is behind.

- The direction set is closed: eight compass points plus up and down. But new direction *words* are easy: `extend action going` with bare-word patterns (`fore` / `means direction north`, `aft` / south, `port` / west, `starboard` / east, plus the `go fore` forms) compiled and played correctly in No Signal Home on 2026-09-08. Where there is no exit the engine still answers "You can't go that way."
- No global action interceptor. A whole-room verb catcher exists only for death (`deadly:`); use an `on every turn while <condition>` daemon to nag instead of block.
- Chord Ava (formerly Chord Writer) records tests documents while you play. It has a Windows build since 3.0.1, but recording has not been tried here yet, so the documents are still written by hand; see `tests-document.md`.

## Migrating a 3.0-era story to 3.6

The 3.0.0 draft of No Signal Home (now `no-signal-home-sharpee/legacy/story/`) failed 19 gates at 3.6.0, all mechanical; the migration was done on 2026-09-08 and these were the fixes:

| Diagnostic | Fix |
|---|---|
| `parse.header-inline-list` | `authors:` takes one name per line beneath it |
| `parse.removed-head-it` | `after examining it` becomes `after the player examining` |
| `parse.removed-create-player` | create the character by name, mark it `playable` |
| `analysis.start-block-missing` | add `before the game starts` with `change the player to <character>` |

Also since 3.0: `import "<file>"` is the single generalized import (`.chord` assumed, story-rooted paths); `import phrasebook` is gone.

## Moving a game to a new engine release

The language and the engine are versioned separately, and a clean compile says
nothing about the engine. Chord stayed 3.6.0 while all 23 games here moved from
engine 5.3.0 to 5.4.1 (2026-09-11 and 2026-09-12), and the engine API under every
one of them changed.

- **Re-derive `src/browser-entry.ts` on every bump.** It is story-owned source
  that `sharpee init` scaffolds once, and nothing refreshes it. 5.4.0 renamed
  `GameEngine.setStory` to `installStory`, stopped taking `player` in the
  constructor (the template no longer creates a player entity at all), and
  changed `story.config.author` to `authors`; 5.4.1 then removed `ENGINE_VERSION`
  from the entry. After installing, diff the game's entry against
  `node_modules/@sharpee/devkit/templates/browser/chord-browser-entry.ts.template`
  and regenerate it from the template with the game's four values
  (`{{STORY_TITLE}}`, `{{STORAGE_PREFIX}}`, `{{DEFAULT_THEME}}`, `{{THEMES_JSON}}`).
  No game here customizes its entry, so this is mechanical; keep each file's line
  endings. A project with no `src/browser-entry.ts` at all builds from the
  current template.
- **Neither the build nor the tests will notice a stale entry.** `sharpee build`
  bundles it with esbuild and does not typecheck it, and `sharpee test` never
  loads it. With `engine.setStory(story)` left in the entry at 5.4.1 — a method
  the engine no longer has — the build printed `✅ Build complete!` and exited 0,
  the tests passed, and the page threw `TypeError: a.setStory is not a function`
  on load, showing its menus and no story. Open `dist/web/<id>/index.html` and
  play a turn before trusting an upgrade. A live page holds a few hundred
  characters of text; a dead one about fifty. `python tools/check_games.py` now
  catches this without a browser: it compares every entry with the installed
  devkit template and fails the game when they differ.
- **Every game with an ending tests that it can be restarted**, in a branch of its
  tests document (`tests-document.md`, "The ending-and-restart branch"), so
  `build.py` stops a release that strands a player after the ending.
- **Pin the whole `@sharpee/*` scope with an npm `overrides` block**, not only
  the direct dependencies. With `^` ranges the transitive `@sharpee/*` packages
  resolve forward on their own, which is how 5.3.1's broken publish reached games
  whose direct pins were correct.
- **Run `npm install` yourself after changing the pins.** `build.py` installs only
  when `node_modules/` is missing, so a game that already has one builds, tests
  and passes on the old engine with the new pins in `package.json`. Confirm with
  `npx sharpee --version` (or the Chord version `compose --check` prints) before
  trusting a result. Found 2026-11-14 moving Family Zoo's sixteen steps to 5.6.1.

- **Replay the walkthrough yourself where `walkthrough.coverage.json` exists.** With
  that marker (21 of the 23 games on 2026-12-28) `build.py` keeps
  `walkthrough_output.txt` as it is, so an unchanged file says nothing about the
  new engine. Run `Get-Content walkthrough.txt | npx sharpee play`, drop the
  banner, and compare with the stored text. Family Zoo from v16 (the parrot) and
  No Signal Home (Lis) differ a little on every run because they use chance.

(Re-checked 2026-09-16 against engine 5.4.1: a stale entry builds clean and passes
its tests.)

## Multi-file stories

A `.story` file imports `.chord` fragments: `import "regions/harbor"`. The header stays in the `.story`; a fragment holds whole declarations only. Convention: `regions/`, `npcs/`, `voices/`. Nothing here is split yet; `hello-chord` is one file on purpose.
