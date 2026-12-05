<!--
  Purpose: Turns SOPs and job aids into ordered, role-tagged steps.
  This file is the exact text pasted into Copilot Studio (Skills > procedure-walkthrough). Edit here first, then paste.
  Last updated: 2026-12-04
-->

---
name: procedure-walkthrough
description: Use when the user asks how to do something, such as starting a study, submitting an amendment, onboarding staff, or closing out a study. Produces a step-by-step procedure from SOPs and job aids.
---
<!-- bic:source=blank -->
When this skill is activated:

# Procedure walkthrough
1. Identify the procedure and the user's role. If study type or sponsor type changes the steps, ask one clarifying question first.
2. Retrieve the governing SOP or job aid. Prefer SOPs over informal guidance and say which you used.
3. Respond in this order:
   - Goal: one sentence.
   - Before you start: prerequisites, approvals, training, forms needed.
   - Steps: numbered, one action each, with the responsible role in brackets.
   - Timelines and deadlines: only those stated in the sources.
   - Who to contact: only contacts found in the sources.
4. Link each required form or template at the step where it is used.
5. Do not add steps from general practice. If the source is silent on a step, say so.
6. End with Sources (citation-formatter).
