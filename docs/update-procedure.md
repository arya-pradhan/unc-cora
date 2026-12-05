<!--
  Purpose: How to change CoRA's configuration and keep this repository in sync.
  Last updated: 2026-12-04
-->

# Update procedure

This repository is the source of truth for CoRA's configuration. Change the file here first, then apply the same change in Copilot Studio, so the two never drift.

> Copilot Studio menu names and page layouts change often. The steps below name the area to look for rather than exact buttons; if a label differs, look for the closest match.

## Add or remove a knowledge source

1. Confirm the page is a public, approved UNC resource. TODO(team): name who approves new sources.
2. Edit the table in [agent/knowledge-sources.md](../agent/knowledge-sources.md): add or remove the row and renumber. For a `go.unc.edu` short link, record the destination in Notes.
3. In Copilot Studio, open the CoRA agent, go to **Knowledge**, and add a **Public website** source with the URL (or delete the existing one).
4. Wait for the source status to show it is ready before testing; new websites can take a while to index.
5. Re-run the evaluation set (below). A new source can change answers to unrelated questions.

## Edit the instructions or the greeting

1. Edit [agent/instructions.md](../agent/instructions.md) or [agent/greeting.md](../agent/greeting.md). Keep the header comment; update "Last updated".
2. In Copilot Studio, open the agent's **Overview** (or **Settings**), and replace the **Instructions** text with everything below the header comment. The greeting is the agent's welcome or conversation-start message.
3. Copy plain text. Copilot Studio may escape characters such as `*` and `_` in its export; that does not change the prompt.

## Edit a skill

1. Edit the file in [agent/skills/](../agent/skills/). Keep the `---` front matter and the `<!-- bic:source=blank -->` line exactly as they are; they are part of the text Copilot Studio stores.
2. In Copilot Studio, open the agent's **Skills** area, open the skill with the same name, and replace its content with everything below the header comment.
3. The `description` in the front matter decides when the agent uses the skill. Change it with care and re-test.
4. To add a skill, create a new file using an existing one as a template, then add it to the list in the README.

## Re-run the evaluation set

1. In Copilot Studio, open **Evaluation** (may appear as **Test sets** or similar).
2. Import the test set (question and expectedResponse columns) or open the existing one, and run it with the **Compare meaning** method.
3. Export the results. Do not commit the raw export; it is listed in [.gitignore](../.gitignore).
4. Update [docs/testing.md](testing.md): the results table, pass/fail counts, credits range, and Known gaps. Do not copy agent responses or any named individuals into the repo.

## Re-publish

1. In Copilot Studio, select **Publish**. Changes are not live on the website until the agent is published.
2. Open the WordPress page and run the manual tests in [docs/testing.md](testing.md#recommended-manual-tests).
3. The embed URL does not normally change on re-publish. If it does, update the `[iframe]` shortcode in the WordPress Footer Text widget. Drawer style changes go in [web/chat-drawer.css](../web/chat-drawer.css) first, then Additional CSS; bump the version in its BEGIN/END lines.
4. Optionally export the agent and check that the files in `agent/` and the settings table in the README still match it. Do not commit the export; it contains tenant identifiers and is listed in [.gitignore](../.gitignore).
5. Commit the changes with a message that says what changed in the agent.
