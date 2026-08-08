# SOP-001: Building the Monthly Content Calendar with Claude

**Owner:** Ana (VA — Content & Publishing)
**Review Cadence:** Quarterly
**Last Reviewed:** 2026-06-01

## Purpose
Before this SOP existed, the content calendar was built ad hoc each month, which meant blog topics, email sends, and social posts weren't coordinated around the same theme, and Ana regularly hit the last week of the month short on ideas. This SOP standardizes how the calendar gets built so every piece of content in a given month supports the same program push, using Claude to accelerate the ideation and outline stages without losing human review at each gate.

## When to Use
The last week of every month, to plan the following month's content across blog, email, and social.

## Steps
1. Pull the upcoming month's program focus from the marketing calendar (Maren Ellison, Compass's founder, sets which of the 5 programs gets the primary promotional push each month).
2. In Claude, brainstorm 6-8 blog topic ideas tied to that program's core pain points. Review and select 2-3 with Maren's input.
3. For each selected topic, run `prompts/marketing/blog-outline-generator.md` to produce a full outline. Save outlines to the "Content Calendar" Google Doc.
4. Assign outlines to the ghostwriter (external contractor) with a due date at least 5 business days before the planned publish date.
5. Once a blog draft is back and approved, run `prompts/marketing/social-caption-repurposer.md` against the final draft to generate the accompanying social posts, and schedule them in Later against the blog's publish date.
6. If the month's program push includes a sales page refresh, run `prompts/marketing/sales-page-headline-variants.md` and take the output to Maren for headline A/B test selection before Tomas loads it into the site.
7. Log the finalized calendar (blog dates, social dates, any email sends) in the shared "Content Calendar" sheet so Priya and Ben have visibility for cross-referencing in reporting.

## Tools Required
Claude, Google Docs, Later, the coaching site CMS, the shared "Content Calendar" Google Sheet.

## Owner
Ana is accountable for the calendar being built and populated on schedule; Maren reviews program focus and headline selections.

## Review Cadence
Reviewed quarterly by Ana and Maren together, or sooner if a program launch changes the usual monthly cadence. Last reviewed 2026-06-01.
