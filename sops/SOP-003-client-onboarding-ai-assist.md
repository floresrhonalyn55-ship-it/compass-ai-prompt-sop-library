# SOP-003: Client Onboarding with AI Assist

**Owner:** Priya (VA — Client Communications & Onboarding)
**Review Cadence:** Quarterly
**Last Reviewed:** 2026-06-10

## Purpose
New client onboarding is the first real experience a client has of working with Compass, and inconsistent onboarding (delayed welcome emails, missed next-step instructions) was a recurring source of client confusion before this SOP. This SOP standardizes onboarding so every new client gets a fast, warm, complete welcome regardless of which VA is covering client comms that week.

## When to Use
Immediately when a signed contract and payment are confirmed for any of the five Compass programs (trigger: Asana "New Client" card is created by Tomas from the sales pipeline).

## Steps
1. Within one business day of the "New Client" Asana card being created, pull the client's first name, enrolled program, and assigned coach from the card.
2. Confirm coach assignment with the coach directly (Slack) if it isn't already noted on the card.
3. Run `prompts/client-success/onboarding-welcome-email.md` with the client's name, program, coach, and the program-specific next steps (see the "Next Steps by Program" reference doc for the current list per program).
4. Review the drafted email for accuracy — confirm no fields were guessed or left as placeholders — before sending.
5. Send the welcome email from Priya's account, and set a personal reminder to confirm within 3 business days that the client has completed their next steps (intake form, intro call booking).
6. If a next step hasn't been completed after 3 business days, send a brief, low-pressure personal check-in (not AI-drafted — this one is short enough and benefits from being visibly personal).
7. Mark the "New Client" Asana card as onboarded once all next steps are confirmed complete.

## Tools Required
Claude, Asana, Slack, Gmail, the "Next Steps by Program" reference doc.

## Owner
Priya owns execution of every onboarding; Maren is escalation contact if a client doesn't respond after the Step 6 check-in.

## Review Cadence
Reviewed quarterly, or immediately if a program's next-steps list changes. Last reviewed 2026-06-10.
