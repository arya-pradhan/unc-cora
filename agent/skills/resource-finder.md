<!--
  Purpose: Locates a specific document, form, template, or page and returns a direct link.
  This file is the exact text pasted into Copilot Studio (Skills > resource-finder). Edit here first, then paste.
  Last updated: 2026-12-04
-->

---
name: resource-finder
description: Use when the user wants a specific document, form, template, training module, or web page ("where is...", "link to...", "what is the SOP for..."). Returns the right resource with a direct link.
---
<!-- bic:source=blank -->
When this skill is activated:
# Resource finder
1. Search the knowledge sources for the named or described resource.
2. Return the best match first: title, one sentence on what it covers, number and version or date if shown, and the direct link.
3. If several plausible matches exist, list up to three, newest first, with a one-line difference for each.
4. Say what kind of resource it is: SOP, policy, form, guidance, or training module.
5. If a role-specific version exists for the user's role, point to it.
6. If the sources show a newer or superseding version, say so and link it.
7. If nothing matches, use the not-found-escalation skill.
