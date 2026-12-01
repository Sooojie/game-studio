# Task 001: Game design doc

- **Owner:** designer
- **Status:** done        <!-- todo | in_progress | done | needs_revision -->
- **Depends on:** none
- **Inputs:** request.md, agents/designer.md
- **Deliverable:** output/design_doc.md
- **Round:** 1

## Instructions
Write the design doc for a top-down 2D dungeon crawler that runs in a single
HTML/JS file on a canvas (shapes and colors only, no assets or libraries).
Follow the required sections in agents/designer.md. The game has exactly 3
levels, at least 2 enemy types, and a clear win and lose condition. Do not
write story text or names; leave placeholders in square brackets (for
example [LEVEL 1 INTRO TEXT], [WIN SCREEN TEXT]) for the Writer to fill.
Keep scope small enough for one programmer to build in one file.

## Acceptance criteria
- [ ] All 9 sections from agents/designer.md are present (Concept, Controls, Player, Enemies, Levels, Win/lose, Difficulty curve, Screens/UI, Out of scope).
- [ ] Player stats (health, speed, attack damage, attack cooldown) and every enemy stat (health, speed, damage) are given as numbers with units (e.g. px/s, ms, tiles).
- [ ] At least 2 enemy types, each with a distinct, precisely described movement and attack behavior.
- [ ] Exactly 3 levels, each with grid size, an ASCII map, player start, enemy types and counts, and the exit/goal.
- [ ] Level 3 has more total enemy HP than level 1, and the Difficulty curve section states the exact changes per level.
- [ ] Every piece of on-screen text is a [BRACKETED PLACEHOLDER], and all placeholders are listed together in one list at the end of the doc.

## Review notes
(QA writes numbered feedback here when sending work back)
