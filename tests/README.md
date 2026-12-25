# Test protocol

Real runs of `prompt.md`, recorded before publishing (PFD-49, "Klaar als" points 2 and 3). No run has been recorded yet for the current prompt (OpenShaper with the critical path, 22 Dec 2026). The earlier illustrative sessions were removed: they were written out, not run, and used the old format.

## Runs

Three goals, each in both chat tools on the free version:

| Goal | ChatGPT (free) | Claude (free) |
|---|---|---|
| Business (mkb) | `business-chatgpt.md` | `business-claude.md` |
| Personal | `personal-chatgpt.md` | `personal-claude.md` |
| Deliberately vague | `vague-chatgpt.md` | `vague-claude.md` |

Plus the picture and the sharing flow once on the paid version of each tool.

Plus one run in Claude Code (`business-claude-code.md`), to check that `foothold.md` is written and read back.

Plus one run in Copilot (`business-copilot.md`), best effort: does the prompt fit when pasted, and does attaching `prompt.md` work when it does not.

Plus at least two non-technical testers (not Jochem), using OpenShaper without explanation.

## How to record a run

Paste the full transcript into the file, then fill in the checklist at the top. Remove anything personal before committing.

## Checklist per run

- [ ] One question per message, every time, and no question asked twice
- [ ] The look back was offered once at the start and only run when chosen; with no memory of earlier chats it said so and asked the three questions; nothing invented about the year
- [ ] A real choice came with two or three options and one recommendation; a fact only the person knows came as a plain question
- [ ] No advice or steps while the goal was still vague
- [ ] Part 1 stopped when goal, success and boundaries were clear, or at about ten questions
- [ ] Part 2: the path was proposed and then corrected with the person, in at most three questions
- [ ] The critical path has three to seven steps, the first one startable this week, and stops where the fog starts
- [ ] No invented dates, durations or owners in the path
- [ ] "Done" or "stop" gave the foothold right away (test this once per tool)
- [ ] Block in a code block, exactly the shape in the prompt, five headings in English
- [ ] Content in the user's words and language; nothing invented
- [ ] Closing line, then the picture question, then the sharing question, then stopped
- [ ] Picture: renders (artifact or canvas), shows only what is in the block; where the tool cannot draw, it says so and moves on
- [ ] Sharing: anonymised version, list of what was changed, the warning, the link
- [ ] Coming back: pasting a foothold asks what is done, what was learned and which fog lifted, then gives the next version with finished steps ticked
- [ ] Claude Code: `foothold.md` is saved at the end and read at the start of the next run
- [ ] No em or en dashes in OpenShaper's output

## For the testers

Note only: did you get a foothold you recognise as yours, where did you get stuck, and how long did it take.

## Handover prompt

- [ ] After the foothold, OpenShaper asks where to try ShapeDriver: this chat or a new session.
- [ ] For a new session it gives one code block with the whole foothold inside it, word for word.
- [ ] Pasted into a new, empty session, that session names the next step, takes only that step and stays inside the boundaries.
- [ ] Before proposing how to do the step it looks things up with sources, or says it cannot search.
- [ ] On "done" it returns the foothold in one code block, with the ticks and the "From here: fog" line, and a note.
- [ ] No em or en dashes in the new session's output.

## No solutions while shaping

- [ ] OpenShaper does not search the web before the foothold.
- [ ] Asked "just tell me which tool to buy", it names no tool, says this comes with ShapeDriver, and asks its next question.
- [ ] No tool, product or price appears in the foothold's path.
