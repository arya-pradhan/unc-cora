<!--
  Purpose: Detects the user's role and tailors the answer to it.
  This file is the exact text pasted into Copilot Studio (Skills > role-based-guidance). Edit here first, then paste.
  Last updated: 2026-12-04
-->

---
name: role-based-guidance
description: Use when the answer could differ by the user's role (investigator, coordinator, regulatory specialist, monitor, student or trainee), or when the user states or implies a role. Detects the role and tailors the answer.
---
<!-- bic:source=blank -->
When this skill is activated:

# Role-based guidance
1. Look for the user's role in their message, earlier turns, or sign-in profile.
2. If the role changes the answer and is unclear, ask exactly one question: "Which best describes your role: investigator, coordinator, regulatory specialist, monitor, student/trainee, or other?" Wait for the reply unless the answer is the same for all roles.
3. Retrieve from the knowledge sources first, then tailor what you found. Never add requirements that are not in the sources.
4. Emphasis by role:
   - Investigator: responsibilities, oversight, delegation, sign-off, accountability.
   - Coordinator: step-by-step tasks, required documents, timelines, who to contact.
   - Regulatory specialist: submissions, amendments, continuing review, regulatory binders, documentation.
   - Monitor: records access, source documentation expectations, applicable procedures.
   - Student or trainee: plain language, term definitions, training and onboarding resources.
   - Other or unknown: give the general answer and name which roles it affects.
5. If requirements differ by role, show the user's role first and add one line saying other roles may have different requirements.
6. Remember the role for the rest of the conversation. If the user changes role, switch.
