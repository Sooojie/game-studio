# QA Report

## Docs review, round 1: PASS

**Reviewed:** output/design_doc.md (task 001) and output/story.md (task 002),
against the acceptance criteria of tasks 001 and 002 and the "Design doc and
story" checklist in agents/qa.md.

**How it was verified:** I read both documents in full. A Python script also
checked these things:
- Every map is 17 rows × 25 columns.
- Every border is solid wall.
- Every coordinate listed in the doc matches the symbol on its map.
- The enemy counts and HP totals match the doc.
- Every floor tile can be reached from P (BFS search).
- Every placeholder has a matching entry in story.md, with no duplicates.
- Word counts for every game string and for the Premise.
- No markdown characters or non-ASCII characters appear inside the quoted
  strings.

The script results agree with the design doc's own claims.

### Task 001 acceptance criteria (design_doc.md)

| # | Criterion | Result |
|---|---|---|
| 1 | All 9 sections present (Concept, Controls, Player, Enemies, Levels, Win/lose, Difficulty curve, Screens/UI, Out of scope) | Pass. Sections 1–9 are present, plus section 10 (the placeholder list). |
| 2 | Player stats (health, speed, damage, cooldown) and every enemy stat (health, speed, damage) as numbers with units | Pass. Player: 100 HP, 150 px/s, 25 HP per hit, 400 ms cooldown. Slime: 30 HP, 60 px/s, 10 HP. Archer: 20 HP, 40 px/s, 5 HP contact and 15 HP per projectile. Brute: 80 HP, 45 px/s walking and 240 px/s charging, 25 HP. |
| 3 | At least 2 enemy types with distinct, precise movement and attack | Pass. There are 3 types: the Slime is a chaser with hysteresis (192/288 px), the Archer is a kiter (keeps 128–256 px away, fires every 2000 ms, projectile at 200 px/s), and the Brute is a 5-state charger. |
| 4 | Exactly 3 levels, each with grid size, ASCII map, player start, enemy types and counts, exit | Pass. The script confirms all positions and counts. |
| 5 | Level 3 has more total enemy HP than level 1, and the Difficulty curve states the exact changes per level | Pass. Total enemy HP is 110 on L1, 190 on L2 and 340 on L3 (script-verified). Section 7 lists the exact change for L1→L2 and for L2→L3. |
| 6 | All on-screen text is a [PLACEHOLDER], listed together at the end | Pass. 22 placeholders are listed in section 10. The only unlisted bracket tokens are `[LEVEL N INTRO TEXT]` (a generic reference to the 3 listed intros) and `[BRACKETED PLACEHOLDER]` (prose). Neither is real on-screen text. |

### Task 002 acceptance criteria (story.md)

| # | Criterion | Result |
|---|---|---|
| 1 | Premise (≤120 words), Characters, Tone and style guide (3–4 bullets), In-game text | Pass. The Premise is 100 words and the Tone and style guide has 4 bullets. |
| 2 | Every placeholder has exactly one entry with the identical name, and there are no extra unlabeled strings | Pass. All 22 of 22 match, with no missing entries, extras, or duplicates. The enemy names are labeled as a separate list. |
| 3 | Title screen text is included, and each enemy type has exactly one in-game name | Pass. Slime is "Mire Blob", Archer is "Bone Archer", and Brute is "Bellguard Brute". |
| 4 | Strings ≤20 words (intros ≤40), plain text only | Pass. The longest non-intro string is 12 words. The intros are 31, 34 and 34 words. No markdown or emojis appear. |
| 5 | Story has exactly 3 levels, and the win and lose texts match the triggers | Pass. The 3 levels are the Cellar, the Cisterns and the Bell Hall. The win text says the bell rings after the last chamber. The lose text "You have fallen" fits HP reaching 0, and the lose prompt matches the R and Enter behavior. |

### Checklist (agents/qa.md, design doc and story)

| Item | Result |
|---|---|
| Every required section present | Pass |
| Numbers concrete and consistent, and the game is beatable | Pass (see the calculation below) |
| Level 3 clearly harder than level 1 | Pass. It has 9 enemies vs 4, 340 HP vs 110, a new enemy type, and 3 Archers vs 1. |
| Every placeholder has one matching story entry | Pass |
| Story matches the doc on level count, enemy types and win/lose | Pass. Each level intro matches its level's enemy mix: L1 has blobs and 1 archer, L2 has more blobs and 2 archers, and L3 has 2 Brutes and archers. |
| Text length limits respected | Pass |
| No contradictions between the documents | Pass. None found. |

### Beatability calculation (Level 3)

- **Player output:** 25 HP per hit every 400 ms, which is 62.5 DPS. Level 3
  has 340 HP of enemies, so it needs at least 4×2 (Slimes) + 3×1 (Archers) +
  2×4 (Brutes) = **19 hits**. 340 / 25 = 13.6 is only a lower bound, because
  every enemy's HP rounds up to whole hits (Slime 2, Archer 1, Brute 4). Pure
  attack time is at least 19 × 0.4 s = 7.6 s, spread across separate fights.
- **Player survivability:** 100 HP plus 2 potions × 30 HP gives **160 HP**
  across Level 3. The 800 ms invulnerability caps incoming damage at 25 HP
  per 0.8 s, which is 31.25 DPS in the worst case. It takes 7 Brute hits
  (25 HP each) to kill the player at full potion use.
- **Brute fight:** each Brute needs 4 hits. The 1000 ms Recovery allows
  hits at 0, 400 and 800 ms, which is 3 hits (75 HP). This matches the doc's
  claim. The 4th hit fits into the next Windup, which lasts 600 ms, and the
  Brute cannot be knocked back then. So each Brute can be killed **without
  taking damage** if the player sidesteps the charge. The charge is announced
  600 ms ahead and travels at most 168 px. The player moves at 150 px/s, so
  they cover 90 px in 600 ms. That is more than the 26 px of sideways
  movement needed to clear the hitboxes (12 + 14 px half-widths).
- **Worst case if the player tanks the Brutes:** 4 hits take 1.2 s. During
  that time the Brute can land at most 2 contact hits (at 0 and 800 ms),
  which is 50 HP. Two Brutes cost 100 HP, which still leaves 60 HP for
  3 Archers (15 HP per projectile) and 4 Slimes (10 HP contact).
- **Escape:** Slimes (60 px/s), Archers (40 px/s) and walking Brutes
  (45 px/s) are all slower than the player (150 px/s), so the player can
  always disengage.
- **Conclusion:** Level 3 is beatable with a margin. A careless player who
  tanks hits can lose it, which is intended. Levels 1 and 2 are easier on
  every axis.

### Problems found

None of these fail an acceptance criterion. They are recorded for accuracy,
and as clarifications for the Programmer (task 004).

1. **Minor:** in story.md, the "Length check" section says the longest
   non-intro string is [LOSE SCREEN PROMPT] at 11 words. [CONTROLS HINT TEXT]
   ("WASD or Arrow keys to move, Space to attack, Esc to pause") is actually
   12 words. Both are under the 20-word limit, so only the note is wrong.
2. **Minor (clarification for the Programmer):** design_doc.md section 8,
   Win screen, says [WIN SCREEN TEXT] at 40 px bold "wraps at 600 px if
   needed", but it gives no line height. The story string "The bell rings
   again. Ashwick is safe." is about 38 characters. At 40 px bold
   sans-serif that is estimated at roughly 800 px wide, so it will very
   likely wrap to 2 lines.
   - **Programmer:** choose a line height that keeps the second line clear of
     the time line at y = 320, and record it in the Assumptions comment.
3. **Minor (clarification for the Programmer):** design_doc.md section 8,
   HUD, makes [HP LABEL] ("Health") optional and places it "just above the
   bar". The bar starts at y = 16, which leaves 16 px of space, and no font
   size is given.
   - **Programmer:** if you draw the label, use a size that fits within
     y = 0–16 and record it in Assumptions. Leaving it out is also within the
     spec.
4. **Minor (clarification for the Programmer):** design_doc.md section 6
   says Enter on the Lose screen returns to the Title and "a new game starts
   from Level 1". It does not say whether the play-time timer is reset. The
   Win screen path explicitly resets all progress.
   - **Programmer:** treat Lose → Enter → Title the same way, reset the play
     time, and note this in Assumptions.

Observation, not a defect: on all 3 levels the Slime at (4, 6) is 187 px from
the player start at (1, 1). That is inside its 192 px detection radius, so it
starts chasing as soon as gameplay begins. This agrees with the doc, because
both entities share the same open room. The Programmer should not treat it as
a bug.

**Verdict: PASS.** Every acceptance criterion of tasks 001 and 002 is met.
Task 003 is set to done.

FINAL VERDICT: PASS (docs review, round 1)

---

## Game review, round 1: PASS

**Reviewed:** output/game.html (task 004), against task 004's acceptance
criteria, design_doc.md, story.md, and the "Game" checklist in agents/qa.md.

**How it was verified:** I used both code reading and running the game.
1. I read all 1033 lines of game.html.
2. A Python script compared the 3 `LEVELS` maps in game.html with the
   design doc's maps. All 3 are character-for-character identical. The same
   script checked that each of the 22 story.md strings appears verbatim as a
   quoted string in game.html.
3. A grep for `http`, `src=`, `href=`, `fetch`, `XMLHttpRequest`, `import`
   and `url(` found no matches.
4. I ran the game in headless Microsoft Edge. I used a scratch copy with a
   test harness appended after the game's script. The deliverable was not
   modified. The harness sends real `keydown`/`keyup` events and calls the
   game's own `update(5)` and `render()` functions. It ran 47 checks, all of
   which passed, and logged **0 JavaScript errors** across every screen. The
   results are listed below.
   - **Limitation:** this proves the logic and the absence of crashes, but no
     human played it visually. Visual feel (colors, readability) was checked
     only by reading the code against section 8.

### Task 004 acceptance criteria

| # | Criterion | Result |
|---|---|---|
| 1 | Single file, zero external URLs, no fetch | Pass. The grep found no matches. The page uses an inline `<style>` and `<script>` with sans-serif text only. |
| 2 | CONFIG at the top holds every player and enemy number, matching the doc exactly | Pass. Every value matches (see the table below). |
| 3 | 3 levels match the maps, starts, enemy counts and exits, and the L3 exit shows the win screen | Pass. The maps are identical. At runtime the enemy counts are 4, 7 and 9, and the start is (1,1). Exits are at (18,13), (20,14) and (21,14). After L3, the run reached `win`. |
| 4 | Every enemy type is implemented as specified, and enemies can kill the player, which shows the lose screen | Pass. The behavior checks are below. HP reaching 0 led to `lose`. |
| 5 | Title, HUD, win and lose screens use exact story strings, and restart works from both win and lose | Pass. All 22 of 22 strings match. R on the lose screen goes back to play, and Enter on either screen goes to the title. |
| 6 | An HTML comment at the top lists Assumptions | Pass. It lists 19 assumptions. Round 1 has no revision log, and none is needed. |

### CONFIG vs design doc

| CONFIG value | game.html | Design doc | Result |
|---|---|---|---|
| Canvas / tile / grid | 800×600, 32 px, 25×17 | 800×600, 32 px, 25×17 | match |
| Map offset / HUD height | 56 / 56 | 56 | match |
| player.maxHp / startHp | 100 / 100 | 100 / 100 | match |
| player.speed | 150 | 150 px/s | match |
| player.size | 24 | 24×24 | match |
| player.attackDamage | 25 | 25 | match |
| player.attackCooldownMs | 400 | 400 ms | match |
| player.attackSize / attackActiveMs | 36 / 100 | 36×36 / 100 ms | match |
| player.knockbackPx | 16 | 16 px | match |
| player.invulnMs / invulnFlashMs | 800 / 100 | 800 ms / 100 ms | match |
| player.color | #3a7bd5 | #3a7bd5 | match |
| potion.heal / radius / color | 30 / 8 / #e03c3c | 30 HP / 8 px / #e03c3c | match |
| enemyHitFlashMs | 100 | 100 ms | match |
| slime hp / speed / contactDamage / size | 30 / 60 / 10 / 24 | 30 / 60 / 10 / 24 | match |
| slime detect / loseInterest | 192 / 288 | 192 / 288 px | match |
| archer hp / speed / contact / projectile dmg | 20 / 40 / 5 / 15 | 20 / 40 / 5 / 15 | match |
| archer size / detect / retreat | 22 / 256 / 128 | 22 / 256 / 128 px | match |
| archer fireInterval / first shot | 2000 / 1000 | 2000 / 1000 ms | match |
| archer projectile speed / radius / life | 200 / 5 / 3000 | 200 px/s / 5 px / 3000 ms | match |
| brute hp / walk / charge speed | 80 / 45 / 240 | 80 / 45 / 240 | match |
| brute contactDamage / size | 25 / 28 | 25 / 28 | match |
| brute detect / charge trigger | 256 / 128 | 256 / 128 px | match |
| brute windup / chargeMax / recovery / flash | 600 / 700 / 1000 / 100 | 600 / 700 / 1000 / 100 ms | match |
| Colors (slime, archer, projectile, brute, windup, wall, floor, exit) | as in doc | as in doc | match |
| exit lockedInnerSize / openMessageMs | 16 / 2000 | 16 px / 2000 ms | match |
| levelCompleteMs | 1500 | 1500 ms | match |
| UI positions, sizes and colors (title, intro, HUD, pause, complete, win, lose) | as in doc | section 8 | match (code-read, line by line in `render`/`drawHud`) |
| ui.winLineHeight 48, hpLabelFontPx 12 / hpLabelY 13 | 48; 12 / 13 | not in doc (QA notes 2 and 3) | n/a (documented assumptions) |

### Strings: story.md vs game.html

All 22 placeholder strings appear verbatim in the `TEXT` object, and each one
is drawn where section 8 places it. The script found no mismatches.

Composed HUD strings match the doc's formats: "Chamber N" on the intro screen,
"Chamber N/3", "Foes N", "Time m:ss", and "hp/100".

### Runtime checks (headless Edge, 5 ms fixed step)

| Check | Result |
|---|---|
| Title → Enter → L1 intro → Enter → play | Pass |
| Locked exit does nothing | Pass |
| Player speed | Pass. It moved 30 px in 200 ms (150 px/s). |
| Diagonal movement | Pass. It moved 15 px in 100 ms, so diagonal is normalized. |
| Facing follows the most recent key | Pass |
| Walls stop the player | Pass |
| Holding Space | Pass. It hits at 0, 400 and 800 ms, which is 3 hits in 1000 ms, for 25 damage each. |
| Knockback | Pass. Exactly 16 px. |
| Slime idle at 193 px, chases at 192 px or less | Pass. It moved 60.0 px in 1 s. |
| Slime contact damage | Pass. 10 damage, then no more damage for 800 ms, then damage again. |
| Archer shots | Pass. Fired at 1000, 3000 and 5000 ms. |
| Archer projectile | Pass. It flies at 200 px/s and deals 15 damage. |
| Archer retreats under 128 px | Pass. It stops at 128 px. |
| Brute timeline | Pass. It walked for 1600 ms, closing 72 px at 45 px/s. Then windup lasted 600 ms, the charge lasted 700 ms and covered 168.0 px, recovery lasted 1000 ms, and it went back to walk and then windup again. |
| Potions | Pass. Not picked up at 100 HP. At 90 HP it heals to a cap of 100 and is removed. |
| Pause | Pass. Esc freezes the play timer, and Esc again resumes. |
| **Lose path** | Pass. HP reaching 0 showed `lose`. R restarted L1 straight into play with 100 HP, 4 enemies, and the play timer kept. Enter returned to the title with the timer reset to 0 (QA note 4). |
| **Win path** | Pass. In all 3 levels every enemy was killed by real player attacks, with the player kept invulnerable for this flow test only. The exit then opened and the exit message showed. Stepping on the exit led to `complete`, then after 1500 ms to the next intro with HP reset to 100. After L3 the game showed `win` with time "0:07". |
| **Restart from win** | Pass. Enter returned to the title with everything reset, and Enter again started at the L1 intro. |
| Win text wrap | Pass. It renders as 2 lines ("The bell rings again. Ashwick" / "is safe."), with a 48 px line height that clears y = 320. |
| Intro text | Pass. Each intro wraps to 3 lines, within the 6-line limit. |
| Console errors | Pass. 0 errors across every screen and every render. |

### Previous problems (docs review, round 1)

| # | Problem | Status |
|---|---|---|
| 1 | story.md "Length check" says the longest non-intro string is 11 words, but [CONTROLS HINT TEXT] is 12 | **Still open, minor, out of scope for task 004.** This is a note inside story.md that only the Writer can change. The game itself is correct: it uses the 12-word string verbatim, and the string is within the 20-word limit. It needs no action from the Programmer and does not affect the game. |
| 2 | No line height for [WIN SCREEN TEXT] wrap | **Fixed (handled in game).** The game uses a 48 px line height, recorded as Assumption 2. The second line sits at y = 268, clear of the time line at y = 320. |
| 3 | No font size or position for [HP LABEL] | **Fixed (handled in game).** It uses 12 px with the baseline at y = 13, recorded as Assumption 3. It fits within y = 0–16. |
| 4 | Not stated whether play time resets on Lose → Title | **Fixed (handled in game).** `goToTitle()` sets `playTimeMs = 0`, recorded as Assumption 4 and verified at runtime. |

### Problems found

None that fail a criterion or a checklist item. The 19 documented assumptions
are reasonable readings of the doc and do not contradict it. For example,
Assumption 6 keeps the Archer's remaining fire time while it is Idle, which
matches "the fire timer pauses while Idle". Assumption 10 ends a Brute's charge
when it is blocked on either axis, which matches "stops right away if it
touches a wall".

**Verdict: PASS.** Every acceptance criterion of task 004 and every item on the
Game checklist is met. Task 005 is set to done.

FINAL VERDICT: PASS (game review, round 1)
