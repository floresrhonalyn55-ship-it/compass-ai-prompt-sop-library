# AI Usage Guardrails

This document sets the rules every VA and coach at Compass Coaching Co. follows when using Claude (or any AI tool) for work related to clients, marketing, or operations. These rules apply on top of, not instead of, the guardrails written into individual prompt cards — a prompt card guardrail is task-specific; this document is the baseline that never gets waived.

## Brand Voice Rules

Compass communications — whether AI-assisted or not — follow these voice principles:

1. **Direct over hype.** We don't use "crush your goals," "10x," "unlock your potential," or similar hustle-culture language. If a draft sounds like it could belong to any coaching business, it needs another pass.
2. **Warm, not effusive.** One exclamation point per piece of client-facing writing, maximum. No stacked exclamation points, no all-caps for emphasis.
3. **No outcome guarantees.** We never promise a specific result, timeline, or transformation. Use "designed to," "built to support," "many clients find," instead of "you will."
4. **No clinical or diagnostic language.** Compass is a coaching business, not a therapy or medical practice. Avoid words like "symptoms," "diagnosis," "treatment," "disorder" — even if a client uses this language about themselves, reflect it back in coaching terms, not clinical ones.
5. **No fabricated specifics.** Never let AI output invent a statistic, client count, testimonial, or specific result that wasn't supplied as a verified fact. If a draft includes a number or quote you didn't provide as input, remove it before it goes out — don't assume the model sourced it correctly.

## Client Data Handling Rules

1. **Never paste unredacted client PII into any AI tool.** This includes full legal names, email addresses, phone numbers, billing details, and any identifying details about a client's family, employer, or health. Before pasting a transcript or notes into Claude, replace the client's name with their first name only (first names alone are treated as acceptable working identifiers within Compass tools, but never combine a full name with other identifying details in a prompt).
2. **Third-party names get redacted by default.** If a client mentions a colleague, family member, or friend by name in a session, don't carry that name into any AI-drafted output unless it's essential to an action item — and even then, prefer a role description ("your business partner") over a name.
3. **Sensitive disclosures are summarized at a higher level, never quoted directly.** Health details, financial specifics, and relationship details that come up in coaching sessions should be generalized in any AI-drafted recap or report rather than quoted verbatim.
4. **Crisis content is never processed by AI — it's escalated to a human immediately.** If a transcript or note contains any indication of self-harm, harm to others, or a mental health crisis, stop and route it directly to the assigned coach and Maren. Do not attempt to summarize, draft around, or otherwise process that content with AI. `prompts/client-success/session-recap-summarizer.md` has this built in as a hard stop, but the rule applies to every prompt and every VA regardless of tool.
5. **No client data leaves approved tools.** Client-related AI work happens in the Compass Claude workspace only — not personal accounts, not other AI tools that haven't been reviewed for data handling by the founder.
6. **When in doubt, ask before pasting.** If a VA is unsure whether something is safe to paste into a prompt, the default answer is to redact further or ask Maren — not to guess.

## Review Expectations

AI-drafted output is a first draft, not a final one. Every AI-assisted client-facing communication is read in full by the VA running the prompt before it's sent — no output goes out unread. Coach-facing internal notes get the same read-before-use standard, even though the bar for polish is lower.
