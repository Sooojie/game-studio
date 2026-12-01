# One-Person Game Studio (Herdr multi-agent project)

You are the boss. You only talk to the Producer.

## Layout
- agents/    instruction files, one per role
- tasks/     task files created by the Producer (template: tasks/_TEMPLATE.md)
- output/    all deliverables
- baseline/  single-AI comparison
- request.md your request; STATUS.md the Producer's log

## Team and tools
| Role       | Tool         |
|------------|--------------|
| Producer   | Claude Code  |
| Programmer | Claude Code  |
| Designer   | Claude Code  |
| Writer     | Claude Code  |
| QA         | Claude Code  |

## Setup in Herdr
1. Open this folder as a space in Herdr.
2. Add 5 tabs (or panes) with the + button, one per role. Name them:
   producer, designer, writer, programmer, qa.
3. In each, start the tool (claude or gemini) from inside this folder.
4. Paste that role's startup prompt (below) into its terminal.
5. Only then, talk to the Producer (see "Run it").

## Startup prompts
Producer (Claude Code):
  Read agents/producer.md and follow it. Also read ~/.config/herdr-app/AGENTS.md
  and run `hc --skill` so you know how to message the other agents. Do not start
  until I give you the request.

Designer (Gemini CLI):
  Read agents/designer.md and follow it. Wait until the Producer messages you.

Writer (Gemini CLI):
  Read agents/writer.md and follow it. Wait until the Producer messages you.

Programmer (Claude Code):
  Read agents/programmer.md and follow it. Wait until the Producer messages you.

QA (Gemini CLI):
  Read agents/qa.md and follow it. Wait until the Producer messages you.

## Run it
In the Producer's terminal say:
  The request is in request.md. Create the tasks, then start the team.

## After the run
- Check STATUS.md, tasks/ (Round numbers), output/qa_report.md
- Run the baseline (baseline/BASELINE_PROMPT.md) and compare
- Screenshot the Herdr workspace and keep the files as evidence
