---
name: "checklist-template"
description: "Turn a guide into a checklist or template."
---

Use this skill when the user has a guide or procedure and wants a checklist, form or reusable template from it.

Inputs to collect: the source guide, who fills the checklist, and when (before, during or after the work).

Process:
1. Extract only the actions and decision points; drop explanations.
2. Order by the time the person does them and group into 3-5 phases.
3. Each line is a checkable action with an owner and a done-condition.
4. Mark the items that must never be skipped.

Output: a checklist by phase with owner and done-condition per line.

Boundaries: do not add controls that are not in the source. Flag a missing step as a question instead of inventing it.

Before presenting, check: every checkbox is an action, and critical items are marked.

Example - a pre-publication checklist for an article: sources verified, numbers re-added, names spelled, links opened, legal line approved.
