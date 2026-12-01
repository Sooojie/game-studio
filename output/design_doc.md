# Game Design Doc: Top-Down Dungeon Crawler

Working title: [GAME TITLE]

All text that appears on screen is written as a [BRACKETED PLACEHOLDER] for the
Writer to fill in. The full list is in section 10.

---

## 1. Concept

Each level is a single room of a dungeon, shown top-down. The player is a
square hero who moves through stone corridors and swings a short-range melee
attack at enemies. The exit stays locked until every enemy on the level is
dead. After that, the player walks onto it to go to the next level. Clearing
all 3 levels wins the game. If the player's health reaches 0, the game is
lost and they can retry the level.

**Core loop:** enter level → read intro text → explore → fight enemies (dodge
projectiles and charges, pick up health potions) → when all enemies are dead
the exit unlocks → step on the exit → next level.

### Technical frame (applies to the whole doc)
- One HTML file with an 800 × 600 px `<canvas>` and plain JavaScript. No
  libraries, images, sounds, or fonts other than the browser default
  `sans-serif`.
- **Tile size: 32 px.** Every level is **25 columns × 17 rows** (800 × 544 px).
  The map is drawn at canvas y = 56 px. The top 56 px is the HUD bar.
  No camera or scrolling is needed.
- Coordinates in this doc are written as (column, row), counted from 0 at the
  top-left tile.
- Use a fixed-timestep or delta-time update. All speeds are px per second and
  all times are milliseconds (ms).
- Collision: each entity has an axis-aligned square hitbox centered on its
  position. Entities collide with wall tiles (`#`) using AABB vs. tile checks.
  Resolve X and Y separately so entities slide along walls. Enemies do not
  collide with each other or with the player's body. They pass through each
  other and touch the player to deal contact damage.

---

## 2. Controls

| Input | Action |
|---|---|
| W / Arrow Up | Move up |
| S / Arrow Down | Move down |
| A / Arrow Left | Move left |
| D / Arrow Right | Move right |
| Space | Melee attack in the facing direction |
| Enter | Title screen: start game. Level intro: begin level. Win screen: return to title. |
| R | Lose screen: retry the current level |
| Esc | During play: pause / unpause |

- Diagonal movement is allowed (two direction keys at once). Normalize the
  diagonal vector so diagonal speed equals straight speed (150 px/s).
- **Facing** is one of 4 directions (up/down/left/right). It updates to the
  most recently pressed movement key that is still held. When no key is held,
  facing keeps its last value. Facing starts as "right" on each level.
- Holding Space attacks again each time the cooldown ends.
- No mouse input.

---

## 3. Player

| Stat | Value |
|---|---|
| Max health | 100 HP |
| Starting health per level | 100 HP (fully restored at the start of each level and on retry) |
| Move speed | 150 px/s |
| Hitbox | 24 × 24 px square |
| Attack damage | 25 HP per hit |
| Attack cooldown | 400 ms (from the start of one swing to the next) |
| Attack hitbox | 36 × 36 px square placed directly in front of the player in the facing direction. Its near edge touches the player's hitbox edge and it is centered on the player's other axis. |
| Attack active time | 100 ms. Every enemy overlapping the hitbox during this window takes damage **once per swing**. |
| Knockback dealt | Enemies hit are pushed 16 px directly away from the player's center, stopped by walls |
| Invulnerability after taking damage | 800 ms. Player flashes (drawn on alternate 100 ms intervals). No damage can be taken during this time. |

**Appearance:** blue `#3a7bd5` square, 24 × 24 px. A white 6 × 6 px square on
the facing side shows the direction. While the attack is active, draw the
attack hitbox as a semi-transparent white square (`rgba(255,255,255,0.5)`).

**Health potion (`H` tile):** a red `#e03c3c` circle, radius 8 px, at the
tile center. Touching it restores 30 HP (capped at 100) and removes it. If the
player is already at 100 HP, the potion is **not** picked up and stays on the
map.

---

## 4. Enemies

General rules for all enemies:
- An enemy dies the moment its HP reaches 0 or less. It is removed right away.
- **Contact damage:** if an enemy's hitbox overlaps the player's hitbox and the
  player is not invulnerable, the player takes that enemy's contact damage.
  This starts the player's 800 ms invulnerability, which is what limits
  contact damage over time.
- When an enemy takes damage, it flashes white for 100 ms.
- "Distance" means the straight-line distance between entity centers, in px.
  Walls do not block detection (no line-of-sight checks), to keep the game
  simple.
- Enemy movement is a straight line toward or away from the player. There is
  no pathfinding. Enemies slide along walls using the same collision as the
  player.

### 4.1 Slime (map symbol `S`): melee chaser

| Stat | Value |
|---|---|
| Health | 30 HP (dies in 2 player hits) |
| Speed | 60 px/s |
| Contact damage | 10 HP |
| Hitbox | 24 × 24 px |
| Detection radius | 192 px (6 tiles) |
| Appearance | green `#4caf50` square, 24 × 24 px |

**Behavior:**
- **Idle:** stays still at its spawn point while the player is more than
  192 px away.
- **Chase:** while the player is within 192 px, it moves straight toward the
  player's center at 60 px/s.
- **Lose interest:** if the player gets more than 288 px (9 tiles) away, it
  goes back to Idle and stops where it is (it does not return to spawn).
- **Attack:** contact damage only.

### 4.2 Archer (map symbol `A`): ranged kiter

| Stat | Value |
|---|---|
| Health | 20 HP (dies in 1 player hit) |
| Speed | 40 px/s |
| Contact damage | 5 HP |
| Projectile damage | 15 HP |
| Hitbox | 22 × 22 px |
| Detection radius | 256 px (8 tiles) |
| Fire interval | 2000 ms |
| Projectile speed | 200 px/s |
| Projectile size | circle, radius 5 px |
| Appearance | purple `#9c27b0` triangle that fits a 22 × 22 px box, pointing at the player. Projectiles are orange `#ff9800` circles. |

**Behavior:**
- **Idle:** stays still while the player is more than 256 px away.
- **Engaged (player within 256 px):**
  - If the distance is under 128 px (4 tiles), it moves straight **away**
    from the player at 40 px/s.
  - If the distance is from 128 to 256 px, it stands still.
- **Firing:** while Engaged, it fires one projectile at the player's
  **current** center every 2000 ms. The first shot comes 1000 ms after it
  becomes Engaged. The fire timer pauses while Idle.
- **Projectile:** flies in a straight line at 200 px/s. It is destroyed when
  it touches a wall tile or the player, or after 3000 ms. If it hits a player
  who is not invulnerable, it deals 15 HP and starts invulnerability. If the
  player is invulnerable, the projectile is still destroyed and deals no
  damage. The player's attack does **not** destroy projectiles.

### 4.3 Brute (map symbol `B`): telegraphed charger (level 3 only)

| Stat | Value |
|---|---|
| Health | 80 HP (dies in 4 player hits) |
| Walk speed | 45 px/s |
| Charge speed | 240 px/s |
| Contact damage | 25 HP (both walking and charging) |
| Hitbox | 28 × 28 px |
| Detection radius | 256 px (8 tiles) |
| Charge trigger distance | 128 px (4 tiles) |
| Windup (telegraph) | 600 ms |
| Charge duration | up to 700 ms (ends early on hitting a wall) |
| Recovery after a charge | 1000 ms |
| Appearance | dark red `#8b1e1e` square, 28 × 28 px. During windup it alternates with yellow `#ffeb3b` every 100 ms. |

**Behavior (state machine):**
1. **Idle:** stays still while the player is more than 256 px away.
2. **Walk:** while the player is within 256 px, it moves toward the player at
   45 px/s. If the distance is 128 px or less, switch to Windup.
3. **Windup:** stands still for 600 ms and flashes yellow. When the windup
   **starts**, lock the charge direction as the unit vector toward the
   player's center at that moment.
4. **Charge:** moves in the locked direction at 240 px/s for up to 700 ms
   (at most 168 px). It stops right away if it touches a wall. It does not
   steer during the charge.
5. **Recovery:** stands still for 1000 ms. The player should hit it now.
   Then go back to Walk, or to Idle if the player is more than 256 px away.
- Knockback from the player's attack applies in Idle, Walk, and Recovery
  only. A Brute is **not** knocked back during Windup or Charge.

---

## 5. Levels

**Legend (all levels):**

| Symbol | Meaning |
|---|---|
| `#` | Wall: solid, color `#3b3b3b` |
| `.` | Floor: walkable, color `#1e1e1e` |
| `P` | Player start (floor underneath) |
| `E` | Exit (floor underneath, see below) |
| `S` | Slime spawn (floor underneath) |
| `A` | Archer spawn (floor underneath) |
| `B` | Brute spawn (floor underneath) |
| `H` | Health potion (floor underneath) |

All entities spawn centered on their tile.

**Exit rules:** the exit is drawn as a 32 × 32 px square that fills its tile.
- **Locked** (while any enemy is alive): gray `#666666` with a dark `#333333`
  inner 16 × 16 px square. It is walkable but does nothing.
- **Unlocked** (as soon as the last enemy dies): bright green `#00e676`, and
  the HUD shows [EXIT OPEN MESSAGE] for 2000 ms.
- When the player's hitbox center is inside the unlocked exit tile, the level
  is complete (see section 6).

Each level starts with a level intro screen (section 8). Gameplay starts when
the player presses Enter.

### Level 1: grid 25 × 17

```
#########################
#P......#...............#
#.......#.......S.......#
#.......#...............#
#.......#####.....#######
#...........#.....#.....#
#...S.......#.....#..H..#
#...........#.....#.....#
#####...#####.....#.....#
#...............A.......#
#.......................#
#...#########...#####...#
#...#.......#...#...#...#
#...#...S...#...#.E.#...#
#...#...........#...#...#
#...#.......#...........#
#########################
```

- **Player start:** (1, 1)
- **Enemies:** 3 Slimes at (16, 2), (4, 6), (8, 13). 1 Archer at (16, 9).
  **Total 4 enemies, 110 HP.**
- **Potions:** 1 at (21, 6)
- **Exit:** (18, 13), inside a small walled room whose only opening is at
  the bottom (row 15)
- **Intro text:** [LEVEL 1 INTRO TEXT]

### Level 2: grid 25 × 17

```
#########################
#P..#...........#.......#
#...#...S.......#...A...#
#...#...........#.......#
#...#####...#####...#####
#.......................#
#...S...........S.......#
#####...#####...#####...#
#...#...#...#...#...#...#
#.A.#...#.H.#...#.S.#...#
#...........#...........#
#...#####...#####...#####
#.......................#
#.......S.........#####.#
#####.........#...#.E.#.#
#.............#.....#...#
#########################
```

- **Player start:** (1, 1)
- **Enemies:** 5 Slimes at (8, 2), (4, 6), (16, 6), (18, 9), (8, 13).
  2 Archers at (20, 2), (2, 9). **Total 7 enemies, 190 HP.**
- **Potions:** 1 at (10, 9)
- **Exit:** (20, 14), inside a walled pocket entered from the bottom-right
- **Intro text:** [LEVEL 2 INTRO TEXT]

### Level 3: grid 25 × 17

```
#########################
#P......#.......#.......#
#.......#...A...#...S...#
#...H...#.......#.......#
#####...####.####...#####
#.......................#
#...S.......B.......A...#
#.......................#
###.#####.#####.#####.###
#.......#.......#.......#
#...A...#...S...#...H...#
#.......#.......#.......#
####.######.######.######
#.......................#
#..S........B........E..#
#.......................#
#########################
```

- **Player start:** (1, 1)
- **Enemies:** 4 Slimes at (20, 2), (4, 6), (12, 10), (3, 14).
  3 Archers at (12, 2), (20, 6), (4, 10). 2 Brutes at (12, 6), (12, 14).
  **Total 9 enemies, 340 HP.**
- **Potions:** 2, at (4, 3) and (20, 10)
- **Exit:** (21, 14), in the open bottom hall, guarded by the second Brute
- **Intro text:** [LEVEL 3 INTRO TEXT]

I checked all three maps with a script: every row is exactly 25 characters,
there are 17 rows, and every floor tile, enemy, potion, and exit can be
reached from the player start.

---

## 6. Win and lose conditions

### Level complete
- **Trigger:** all enemies on the level are dead (exit unlocked) **and** the
  player's center enters the exit tile.
- **What the player sees:** gameplay freezes. A centered overlay shows
  [LEVEL COMPLETE TEXT] for 1500 ms. Then the next level's intro screen
  appears. Player HP resets to 100 at the start of the next level.

### Win (game complete)
- **Trigger:** completing Level 3 (same trigger as above, on Level 3).
- **What the player sees:** the Win screen (section 8) with [WIN SCREEN TEXT],
  [WIN SCREEN PROMPT], and the total play time. Pressing Enter returns to the
  Title screen.

### Lose
- **Trigger:** player HP reaches 0 or less from any source (contact or
  projectile).
- **What the player sees:** gameplay freezes and the Lose screen
  (section 8) appears with [LOSE SCREEN TEXT] and [LOSE SCREEN PROMPT].
  - Pressing **R** restarts the **current level** from scratch: map, all
    enemies, all potions, and player at 100 HP at the start tile. The level
    intro screen is skipped on retry.
  - Pressing **Enter** returns to the Title screen. A new game starts from
    Level 1.
- There are no lives. Retries are unlimited.

### Balance check (can each level be beaten?)
- The player deals 25 damage per 400 ms, which is 62.5 DPS. Clearing Level 3
  (340 HP) takes at least 14 hits, about 5.6 s of pure attacking.
- A Slime (60 px/s) is slower than the player (150 px/s). An Archer's
  projectile (200 px/s) can be sidestepped from 128+ px away. A Brute's charge
  is announced 600 ms ahead and covers at most 168 px. After it, the Brute
  stands still for 1000 ms, which is enough time for 3 hits (75 HP).
- Damage is limited by 800 ms of invulnerability, so the most incoming damage
  possible is 25 HP per 800 ms. The player has 100 HP plus potions per level
  (L1 +30, L2 +30, L3 +60). That is enough margin for a player who dodges
  charges and projectiles most of the time.

---

## 7. Difficulty curve

Enemy stats are the **same** on every level. Difficulty rises only through
enemy count, enemy mix, total enemy HP, and layout:

| | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Slimes | 3 | 5 (+2) | 4 |
| Archers | 1 | 2 (+1) | 3 (+2 vs L1) |
| Brutes | 0 | 0 | 2 (new enemy type) |
| Total enemies | 4 | 7 | 9 |
| **Total enemy HP** | **110** | **190** (+73% vs L1) | **340** (+209% vs L1) |
| Health potions | 1 (+30 HP) | 1 (+30 HP) | 2 (+60 HP) |
| Layout | Large open rooms. Enemies far apart, so usually only 1 chases at a time. | Many 1-tile doorways. Slimes at (4,6) and (16,6) share the open middle row. 2 Archers cover separate rooms. | 3 Archers spread across rooms, so shots come from several directions. Brutes sit in open halls with room to charge. The exit hall holds a Brute and a Slime. |

**Exact changes per level:**
- **Level 1 → Level 2:** +2 Slimes, +1 Archer, total enemy HP from 110 to
  190. The corridor layout makes it more likely that 2 enemies engage at once.
- **Level 2 → Level 3:** −1 Slime, +1 Archer, +2 Brutes (new charging enemy
  with 80 HP and 25 contact damage), total enemy HP from 190 to 340. One
  extra potion offsets the Brutes' higher damage.

---

## 8. Screens and UI

All text is drawn with the canvas `fillText` in `sans-serif`, color `#ffffff`
unless noted. All screens have a `#000000` background.

### Title screen
- [GAME TITLE]: 48 px bold, centered horizontally, y = 220.
- [TITLE SUBTITLE]: 20 px, centered, y = 270.
- [TITLE START PROMPT]: 20 px, centered, y = 380. Blinks (visible 500 ms,
  hidden 500 ms).
- [CONTROLS HINT TEXT]: 14 px, color `#aaaaaa`, centered, y = 560.
- Enter → Level 1 intro screen.

### Level intro screen (before each level)
- [LEVEL LABEL] followed by the level number (for example "[LEVEL LABEL] 1"):
  32 px bold, centered, y = 200.
- [LEVEL N INTRO TEXT] (N = 1, 2, 3): 18 px, centered, starting at y = 260.
  Wrap at 600 px width with a 26 px line height. At most 6 lines.
- [CONTINUE PROMPT]: 16 px, color `#aaaaaa`, centered, y = 520.
- Enter → gameplay starts and the play-time timer runs.

### HUD (during gameplay, top 56 px bar, background `#111111`)
- **Health bar:** at (16, 16), 200 × 24 px. Background `#550000`, fill
  `#e03c3c`, width proportional to HP/100, white 1 px border. Text label
  [HP LABEL] drawn just above the bar is optional. The numeric value
  "current/100" is drawn in 14 px white, centered inside the bar.
- **Level indicator:** [LEVEL LABEL] + " N/3", 18 px, x = 260, y = 34
  (left-aligned).
- **Enemies remaining:** [ENEMIES LABEL] + " " + count of living enemies,
  18 px, x = 420, y = 34.
- **Exit status:** right-aligned at x = 784, y = 34, 16 px. Shows
  [EXIT LOCKED LABEL] in gray `#888888` while enemies remain, and
  [EXIT OPEN LABEL] in green `#00e676` once unlocked.
- **Exit open message:** when the exit unlocks, [EXIT OPEN MESSAGE] appears in
  20 px bold yellow `#ffeb3b`, centered at y = 100 (over the map), for
  2000 ms.

### Pause overlay (Esc)
- Semi-transparent black `rgba(0,0,0,0.6)` over the whole canvas.
- [PAUSED TEXT]: 36 px bold, centered, y = 280.
- [PAUSED PROMPT]: 16 px, centered, y = 330.
- All timers (cooldowns, enemy timers, play-time timer) stop while paused.

### Level complete overlay
- Semi-transparent black `rgba(0,0,0,0.6)` over the map.
- [LEVEL COMPLETE TEXT]: 36 px bold, color `#00e676`, centered, y = 300.
- Shown for 1500 ms, then automatically goes to the next level intro (or the
  Win screen after Level 3).

### Win screen
- [WIN SCREEN TEXT]: 40 px bold, color `#00e676`, centered, y = 220. Wrap at
  600 px if needed.
- [TIME LABEL] + " " + play time formatted as `m:ss` (gameplay time only,
  intros and pauses excluded, summed across all levels and retries): 20 px,
  centered, y = 320.
- [WIN SCREEN PROMPT]: 18 px, color `#aaaaaa`, centered, y = 480.
- Enter → Title screen. All progress is reset.

### Lose screen
- [LOSE SCREEN TEXT]: 40 px bold, color `#e03c3c`, centered, y = 240.
- [LOSE SCREEN PROMPT]: 18 px, color `#aaaaaa`, centered, y = 400. It should
  say that R retries the level and Enter returns to the title.
- R → retry current level (gameplay starts right away). Enter → Title screen.

---

## 9. Out of scope

Deliberately left out to keep this buildable in one file by one programmer:
- Sound and music
- Images, sprite sheets, animation frames, and custom fonts (colored shapes
  only)
- Scrolling camera or maps larger than 25 × 17
- Pathfinding (enemies move in straight lines and slide along walls)
- Line-of-sight checks for enemy detection or shooting
- Inventory, items other than health potions, weapons, armor, XP, leveling,
  or stat upgrades
- Saving or loading, high-score tables, or settings menus
- Mouse, gamepad, or touch controls
- Lives systems or difficulty selection
- Boss fights, cutscenes, or dialogue during gameplay (story text appears
  only on the title, intro, and end screens)
- Random or procedural level generation (all 3 maps are fixed, as above)
- Enemy-to-enemy collision and friendly fire
- Projectile deflection or destruction by the player's attack

---

## 10. Placeholder list (all on-screen text)

Every piece of on-screen text in the game is one of these placeholders. Only
numbers are computed at runtime: HP values, level number, enemy count, and
play time.

1. [GAME TITLE]: title screen heading
2. [TITLE SUBTITLE]: one-line tagline under the title
3. [TITLE START PROMPT]: for example, tells the player to press Enter
4. [CONTROLS HINT TEXT]: one line summarizing the controls (section 2)
5. [LEVEL LABEL]: the word used before the level number (intro screen and HUD)
6. [LEVEL 1 INTRO TEXT]: up to 6 lines
7. [LEVEL 2 INTRO TEXT]: up to 6 lines
8. [LEVEL 3 INTRO TEXT]: up to 6 lines
9. [CONTINUE PROMPT]: on intro screens, press Enter to begin
10. [HP LABEL]: optional label above the health bar
11. [ENEMIES LABEL]: label before the enemies-remaining count
12. [EXIT LOCKED LABEL]: HUD exit status while locked
13. [EXIT OPEN LABEL]: HUD exit status once unlocked
14. [EXIT OPEN MESSAGE]: 2-second banner when the last enemy dies
15. [PAUSED TEXT]: pause overlay heading
16. [PAUSED PROMPT]: press Esc to resume
17. [LEVEL COMPLETE TEXT]: level-complete overlay
18. [WIN SCREEN TEXT]: victory message
19. [TIME LABEL]: label before the total play time
20. [WIN SCREEN PROMPT]: press Enter to return to the title
21. [LOSE SCREEN TEXT]: defeat message
22. [LOSE SCREEN PROMPT]: R to retry, Enter for the title
