# The Compass Prompt Card

Every reusable AI prompt in this library — regardless of which team it belongs to — is written using the **Compass Prompt Card** format below. The goal is that anyone on the team (or any tool we build downstream) can open a prompt file, copy the `Task` and `Output Format` sections straight into Claude, paste in their own inputs, and get a usable result without needing to guess at context that lives only in someone's head.

This format is referenced by name ("Compass Prompt Card") across the rest of the Compass AI tooling portfolio, so the section names and their order should not change without a version bump to this file.

Do not treat any section as optional filler. If a section doesn't apply, write "Not applicable" and say why — don't delete it.

---

## Card Sections

### 1. Role
One to three sentences that tell the model who it is being asked to act as for this task. Should be specific enough to constrain tone and expertise (e.g. "You are a senior email copywriter for an online coaching business" rather than "You are a helpful assistant").

### 2. Context
The background information a competent human would need before starting the task: who Compass Coaching Co. is, which program or audience this applies to, any constraints, and where the input data normally comes from (e.g. a Zoom transcript, an Asana ticket, a client intake form).

### 3. Task
The actual instruction to the model, written as a direct, unambiguous command. This is the part that gets copy-pasted into Claude most often, so it should stand reasonably well on its own once Context is included above it.

### 4. Output Format
Exactly what the response should look like: headings, word/character limits, tone, whether it should be plain text or markdown, and how many variants to produce if relevant.

### 5. Guardrails
Explicit things the model must NOT do — brand voice lines it shouldn't cross, claims it must never make (e.g. no guaranteed outcomes, no medical/therapy claims), data it must never be shown or asked to retain, and escalation instructions ("if the transcript mentions self-harm, flag for human review rather than summarizing").

### 6. Example Input
A realistic, anonymized example of the kind of input a VA would paste in. Never real client data — see `governance/ai-usage-guardrails.md` for the redaction rules that apply to every example in this repo.

### 7. Example Output
The actual expected output for the Example Input above, written in full. This is what lets someone sanity-check that the prompt works before they run it live.

### 8. Version History
A running log of changes to this specific prompt, oldest first, in the format:

```
- vX.Y (YYYY-MM-DD): what changed and why
```

The first entry for any prompt is always `v1.0` with the date it was first put into use. Cross-prompt changes (i.e. changes that affect the format itself, or multiple prompts at once) are also logged centrally in `governance/prompt-versioning-changelog.md`.

---

## Blank Card (copy this to start a new prompt)

```markdown
# [Prompt Name]

**Department:** Marketing / Client Success / Operations
**Owner:** [name/role]
**Status:** Active

## Role


## Context


## Task


## Output Format


## Guardrails


## Example Input


## Example Output


## Version History
- v1.0 (YYYY-MM-DD): Initial version.
```
