# Task 005: QA review of the game

- **Owner:** qa
- **Status:** done        <!-- todo | in_progress | done | needs_revision -->
- **Depends on:** 004
- **Inputs:** output/game.html, output/design_doc.md, output/story.md, tasks/004_programmer_game.md, agents/qa.md
- **Deliverable:** output/qa_report.md (game review section, appended)
- **Round:** 1

## Instructions
Review output/game.html against task 004's acceptance criteria, the design
doc, the story, and the "Game" checklist in agents/qa.md. Append a game
review section to output/qa_report.md (keep earlier sections). On FAIL,
write numbered Review notes in task 004, set it to needs_revision, add 1 to
its Round, and set this task back to todo. On PASS, set this task to done.
Notify the Producer either way.

## Acceptance criteria
- [ ] qa_report.md has a game review section with round number and verdict, appended after the docs review.
- [ ] A table compares every CONFIG value in game.html with the design doc number, each marked match or mismatch.
- [ ] Every string from story.md is checked against game.html, and any mismatch is listed.
- [ ] The report states how the game was verified (run in a browser, or code reading only) and covers the win path, lose path and restart.
- [ ] The last line of qa_report.md is "FINAL VERDICT: PASS" or "FINAL VERDICT: FAIL" naming the game review.

## Review notes
(QA writes numbered feedback here when sending work back)
