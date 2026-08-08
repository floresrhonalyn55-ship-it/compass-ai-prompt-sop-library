# Prompt Versioning Changelog

This is the central log of changes across the prompt library. Every prompt file keeps its own Version History section (per the Compass Prompt Card format in `templates/prompt-template-format.md`), but changes are also logged here so the team has one place to scan for "what changed recently and why" without opening every file.

Entries are grouped by prompt, oldest first. When a change affects more than one prompt at once (e.g. a guardrail added library-wide), it's logged once under "Library-Wide Changes" at the bottom.

---

## prompts/client-success/onboarding-welcome-email.md
- v1.0 (2026-01-10): Initial version.
- v1.1 (2026-02-18): Added a guardrail against referencing unsupplied intake-form details, after a draft welcome email speculated about a client's reason for joining based on assumed context rather than supplied fields. Caught in review before sending, but the prompt needed a stronger explicit constraint.

## prompts/client-success/session-recap-summarizer.md
- v1.0 (2026-01-08): Initial version.
- v1.1 (2026-02-25): Added a mandatory "flag for human review" instruction for any transcript containing content suggesting a mental health crisis or self-harm, after a transcript touched on a sensitive personal topic that should have been escalated rather than auto-summarized. This is now the highest-priority guardrail in the prompt.
- v1.2 (2026-04-14): Added a redaction rule for third-party names after a client recap included a colleague's full name that wasn't necessary for the client's action item.

## prompts/marketing/email-nurture-sequence-writer.md
- v1.0 (2026-01-22): Initial version.
- v1.1 (2026-03-10): Tightened the Email 5 call-to-action guardrail after the founder felt the original closing email read as too salesy for what's meant to be a warm, low-pressure nurture sequence. The CTA language now explicitly requires an "invitation," not a "close."

## prompts/operations/meeting-notes-to-action-items.md
- v1.0 (2026-02-05): Initial version.
- v1.1 (2026-04-22): Added a guardrail against inferring task ownership from role or past pattern, after a task was auto-assigned to the wrong VA based on who "usually" does that kind of task rather than who was actually named in the meeting.

---

## Library-Wide Changes
- 2026-01-05: Compass Prompt Card format finalized (`templates/prompt-template-format.md` v1.0) and adopted as the required structure for every prompt going forward. All 9 prompts in this library were written directly in this format from the start.
- 2026-03-15: Added the client-data redaction standard to `governance/ai-usage-guardrails.md` and cross-referenced it from every prompt whose example input could plausibly include client-identifying details (session recap, progress report, VA task handoff).
