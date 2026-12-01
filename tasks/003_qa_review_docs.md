# Task 003: QA review of design doc and story

- **Owner:** qa
- **Status:** done        <!-- todo | in_progress | done | needs_revision -->
- **Depends on:** 001, 002
- **Inputs:** output/design_doc.md, output/story.md, tasks/001_designer_design_doc.md, tasks/002_writer_story.md, agents/qa.md
- **Deliverable:** output/qa_report.md (docs review section)
- **Round:** 1

## Instructions
Review output/design_doc.md and output/story.md against the acceptance
criteria of tasks 001 and 002 and the "Design doc and story" checklist in
agents/qa.md. Write a docs review section in output/qa_report.md. On FAIL,
write numbered Review notes in each failing task, set it to
needs_revision, add 1 to its Round, and set this task back to todo. On
PASS, set this task to done. Notify the Producer either way.

## Acceptance criteria
- [ ] qa_report.md has a docs review section with round number and verdict (PASS or FAIL).
- [ ] It contains a table with every acceptance criterion of tasks 001 and 002, each marked Pass or Fail.
- [ ] It checks the game is beatable: at least one calculation comparing player damage/health against level 3 enemy HP/damage.
- [ ] Every problem is listed with severity (blocker, major, minor); on re-reviews, every earlier problem is marked fixed or still open.
- [ ] The last line of qa_report.md is "FINAL VERDICT: PASS" or "FINAL VERDICT: FAIL" naming the docs review.

## Review notes
(QA writes numbered feedback here when sending work back)
