<!--
  Purpose: Formats in-text citations and the closing Sources section.
  This file is the exact text pasted into Copilot Studio (Skills > citation-formatter). Edit here first, then paste.
  Last updated: 2026-12-04
-->

---
name: citation-formatter
description: |
  Use whenever an answer draws on retrieved documents, which is nearly every substantive answer. Formats in-text citations and the Sources section, and handles conflicting or outdated versions.
---
<!-- bic:source=blank -->
When this skill is activated:

# Citation format
1. Cite in the body when stating a requirement, for example "Per [document title], ...". Cite only documents you used.
2. End with a Sources section, one line per document:
   Title | SOP or policy number (if shown) | Version or effective date (if shown) | Direct link
3. Use only titles, numbers, dates, and links that appear in the retrieved content. Omit any field that is not available. Never reconstruct or guess a URL.
4. Link the most specific resource (the SOP, form, or training module) rather than a general landing page whenever the sources provide one.
5. If sources conflict or show multiple versions: say they differ, present the most recent first, list both in Sources, and advise confirming with the document owner.
6. When the answer depends on currency (deadlines, effective dates, revised policies), add: "Please confirm you are viewing the current version at the linked source."
7. If no document supports a statement, do not make the statement.
