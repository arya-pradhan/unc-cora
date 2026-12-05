<!--
  Purpose: Short summary of how CoRA detects and uses the user's role.
  Last updated: 2026-12-04
-->

# Role guidance

Roles: investigator, coordinator, regulatory specialist, monitor, student/trainee, other.

- CoRA looks for the role in the current message, earlier turns, or the sign-in profile (no sign-in is configured today, so in practice only the first two apply).
- If the role would change the answer and is unclear, CoRA asks one question listing the six roles; if the answer is the same for every role, it answers without asking.
- The answer comes from the knowledge sources first, then is tailored by role. No role-specific requirement is added unless a source states it.
- The role is remembered for the rest of the conversation and switches if the user says it changed.

Full rules, including the emphasis for each role: [skills/role-based-guidance.md](skills/role-based-guidance.md).
