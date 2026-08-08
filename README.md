# Compass AI Prompt & SOP Library

This repo is the foundational AI asset library for Compass Coaching Co. — the reusable prompts, standard operating procedures, and governance rules that our small team (founder Maren Ellison, 4 VAs, 5 coaching programs) uses day to day. Before this library existed, AI use at Compass was ad hoc: whoever needed something wrote a one-off prompt, results were inconsistent, and nothing was reused or improved on. This is the fix — one place where every AI-assisted workflow lives in a standard, tested, versioned format.

If you're new to the team (or new to this repo), start here, then read `templates/prompt-template-format.md` before opening anything in `/prompts`.

## How This Library Is Organized

```
templates/    - The standard formats every prompt and SOP must follow
prompts/      - Reusable AI prompt cards, grouped by department
  marketing/
  client-success/
  operations/
sops/         - Standard operating procedures for recurring processes
governance/   - Versioning history and AI usage/data-handling rules
metrics/      - Time savings tracking for the prompts in active use
```

Prompts are grouped by the department that owns and runs them most often, not by which tool or platform they touch — a prompt lives in `client-success/` because Priya or Ben owns it and its output serves a client relationship, even if the underlying task also involves Slack, Asana, or ActiveCampaign.

## The Compass Prompt Card Format

Every prompt in `/prompts` is written using the same structure, called the **Compass Prompt Card**. This format is defined in full in `templates/prompt-template-format.md` and is referenced by name elsewhere in the Compass AI tooling work, so the section names and order are stable:

1. **Role** — who the model is acting as
2. **Context** — the background needed to do the task well
3. **Task** — the direct instruction (the part you usually copy-paste)
4. **Output Format** — exactly what the response should look like
5. **Guardrails** — what the model must never do
6. **Example Input** — a realistic, redacted sample input
7. **Example Output** — the full expected output for that input
8. **Version History** — a dated log of changes to that specific prompt

The point of the format is that anyone — a VA who's never touched a given prompt before, a new hire, or a future automation — can open the file and use it without needing anyone to explain it first. Every prompt below is fully written out in this format with real, usable text, not a placeholder.

SOPs follow their own parallel structure, defined in `templates/sop-template.md`: Purpose, When to Use, Steps, Tools Required, Owner, Review Cadence.

## Prompt Library Summary

| Prompt | Department | Path | Est. Time Saved |
|---|---|---|---|
| Blog Outline Generator | Marketing | `prompts/marketing/blog-outline-generator.md` | ~20 min per outline |
| Sales Page Headline Variants | Marketing | `prompts/marketing/sales-page-headline-variants.md` | ~30 min per headline test set |
| Email Nurture Sequence Writer | Marketing | `prompts/marketing/email-nurture-sequence-writer.md` | ~90 min per 5-email sequence |
| Social Caption Repurposer | Marketing | `prompts/marketing/social-caption-repurposer.md` | ~15 min per source post |
| Onboarding Welcome Email | Client Success | `prompts/client-success/onboarding-welcome-email.md` | ~20 min per new client |
| Session Recap Summarizer | Client Success | `prompts/client-success/session-recap-summarizer.md` | ~25 min per client session |
| Client Progress Report Generator | Client Success | `prompts/client-success/client-progress-report-generator.md` | ~45 min per milestone report |
| Meeting Notes to Action Items | Operations | `prompts/operations/meeting-notes-to-action-items.md` | ~20 min per meeting |
| VA Task Handoff Brief | Operations | `prompts/operations/va-task-handoff-brief.md` | ~15 min per handoff |

Full monthly volume and hours-saved math lives in `metrics/time-savings-tracker.csv` — as of the last VA huddle review, the Session Recap Summarizer is the single highest-impact prompt in the library by volume, since it runs after nearly every 1:1 coaching session across all five programs.

## SOPs

| SOP | Covers |
|---|---|
| `sops/SOP-001-content-calendar-with-claude.md` | Building the monthly content calendar (blog, email, social) with Claude assist |
| `sops/SOP-002-lead-magnet-production.md` | Producing a new or refreshed lead magnet and its nurture sequence |
| `sops/SOP-003-client-onboarding-ai-assist.md` | Client onboarding from signed contract to fully onboarded |
| `sops/SOP-004-weekly-va-ai-huddle.md` | The weekly VA sync that keeps this library current |

## Governance

- `governance/ai-usage-guardrails.md` — brand voice rules and, critically, client-data handling rules (what can and can't be pasted into an AI tool, how third-party names and sensitive disclosures are handled, and the mandatory human-escalation rule for any crisis content).
- `governance/prompt-versioning-changelog.md` — a dated, cross-referenced log of every meaningful revision made to a prompt in this library and why, kept in sync with each prompt's own Version History section.

## How Other Repos in This Portfolio Reference This Library

This is the foundational repo in a set of related Compass AI tooling repos. Other repos (client-facing dashboards, automation scripts, reporting tools, etc.) do not duplicate prompt text — they cite prompts and SOPs from here by relative path, e.g. "session recaps are generated using `compass-ai-prompt-sop-library/prompts/client-success/session-recap-summarizer.md`." If a citing repo needs a prompt that doesn't exist yet, the correct move is to add it here first, in the Compass Prompt Card format, not to write a one-off version elsewhere. This keeps prompt logic and its version history in a single source of truth instead of forked and drifting across repos.
