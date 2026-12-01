# Task 004: Build the game

- **Owner:** programmer
- **Status:** done        <!-- todo | in_progress | done | needs_revision -->
- **Depends on:** 003 (must be done, meaning QA passed the docs)
- **Inputs:** output/design_doc.md, output/story.md, output/qa_report.md, agents/programmer.md
- **Deliverable:** output/game.html
- **Round:** 1

## Instructions
Build the game as one self-contained output/game.html (canvas, shapes and
colors only, no external libraries, fonts, images or network requests),
following agents/programmer.md. Use the exact numbers from the design doc
and the exact text from story.md. Follow any clarifications in
output/qa_report.md. Run the self-test checklist and say how you tested
(browser or code reading) when you notify the Producer.

## Acceptance criteria
- [ ] Single file output/game.html with zero external URLs (no src= or href= to http/https, no fetch).
- [ ] A CONFIG object at the top of the script holds every player and enemy number from the design doc, with values matching the doc exactly.
- [ ] All 3 levels match the design doc's ASCII maps, player start, enemy counts and exit; reaching the exit on level 3 shows the win screen.
- [ ] Every enemy type from the design doc is implemented with its specified behavior, and enemies can damage and kill the player, which shows the lose screen.
- [ ] Title, HUD (at least player health and current level), win and lose screens exist, using the exact strings from story.md; restart works from both win and lose screens.
- [ ] An HTML comment at the top lists Assumptions (and, on revisions, a Revision log).

## Review notes
(QA writes numbered feedback here when sending work back)
