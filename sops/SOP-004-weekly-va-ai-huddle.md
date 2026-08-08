# SOP-004: Weekly VA AI Huddle

**Owner:** Tomas (VA — Scheduling & Operations)
**Review Cadence:** Quarterly
**Last Reviewed:** 2026-06-15

## Purpose
AI tooling only stays useful if the people using it regularly compare notes on what's working, what's producing bad output, and what new prompt is needed. Without a standing checkpoint, prompt drift and one-off workarounds happen silently and never make it back into this library. This SOP creates a short weekly forcing function for that.

## When to Use
Every Friday, 20 minutes, all 4 VAs (Priya, Tomas, Ana, Ben).

## Steps
1. Tomas runs the meeting from the recurring Zoom link; it is recorded per the standing consent notice in the meeting invite.
2. Each VA gives a 2-minute round-up: any prompt from the library that produced unusually good or bad output that week, and why (if known).
3. If a prompt needs a revision, agree on the change in the meeting and assign someone to update both the prompt file's Version History and `governance/prompt-versioning-changelog.md` by end of day.
4. Discuss any recurring task that doesn't yet have a prompt card — if it comes up two weeks in a row, assign someone to draft one using `templates/prompt-template-format.md` before the next huddle.
5. Run `prompts/operations/meeting-notes-to-action-items.md` against the huddle transcript immediately after the call and post the resulting action items to the "VA Ops" Asana project.
6. Ben gives a 1-minute check on `metrics/time-savings-tracker.csv` — any prompt whose usage has dropped off is flagged for discussion on whether it's still needed or needs a refresh.

## Tools Required
Zoom, Claude, Asana, the shared prompt/SOP library repo, `metrics/time-savings-tracker.csv`.

## Owner
Tomas runs the huddle and ensures action items get logged; each VA owns updating any prompt they flagged for revision.

## Review Cadence
This SOP itself is reviewed quarterly by Tomas. Last reviewed 2026-06-15.
