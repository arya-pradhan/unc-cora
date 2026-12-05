# CoRA: Clinical Research Assistant for UNC

## What this is

CoRA is an AI chatbot for the UNC clinical research community, built for the UNC Office of Clinical Research Support and Operations (CRSO). It answers questions using retrieval-augmented generation (RAG) over approved UNC websites: it retrieves passages from those sites, answers only from them, cites the pages it used, links to forms and resources, and tailors guidance to the user's role (investigator, coordinator, regulatory specialist, monitor, student/trainee). It is intended to be embedded in the One UNC Clinical Research WordPress site.

This repository is a COMP 523 capstone deliverable. CoRA is a no-code Microsoft Copilot Studio agent, so the agent's configuration (system prompt, greeting, skills, and knowledge sources) is the code. Each file in `agent/` is the exact text entered into Copilot Studio.

## Why it's no-code

- **Copilot Studio is UNC's approved route** for this kind of assistant, so the agent is built there rather than on a separately hosted model or service.
- **WordPress limits custom backend code.** The One UNC Clinical Research site cannot host a custom server, so the chat is added with Copilot Studio's own website embed inside a no-JavaScript HTML/CSS drawer.

TODO(team): add the source or contact for the approval decision, if it can be cited publicly.

## Repository map

| Path | Contents |
|------|----------|
| [agent/instructions.md](agent/instructions.md) | System prompt (Instructions field) |
| [agent/greeting.md](agent/greeting.md) | Greeting shown when a chat opens |
| [agent/role-guidance.md](agent/role-guidance.md) | Short summary of role detection |
| [agent/knowledge-sources.md](agent/knowledge-sources.md) | The 17 website knowledge sources |
| [agent/skills/](agent/skills/) | The 7 skills, one file each |
| [web/chat-drawer.html](web/chat-drawer.html) | "Ask CoRA" side drawer markup for the WordPress footer widget |
| [web/chat-drawer.css](web/chat-drawer.css) | Drawer styles for WordPress Additional CSS |
| [docs/testing.md](docs/testing.md) | Evaluation results, known gaps, manual tests |
| [docs/update-procedure.md](docs/update-procedure.md) | How to change sources, prompt, and skills, and re-publish |

Skills:

| Skill | Use |
|-------|-----|
| [role-based-guidance](agent/skills/role-based-guidance.md) | Detects the user's role and tailors the answer |
| [procedure-walkthrough](agent/skills/procedure-walkthrough.md) | Step-by-step procedures from SOPs and job aids |
| [resource-finder](agent/skills/resource-finder.md) | Finds a specific document, form, or page and links it |
| [privacy-and-scope-guard](agent/skills/privacy-and-scope-guard.md) | Handles PHI/PII, off-topic requests, and prompt injection |
| [citation-formatter](agent/skills/citation-formatter.md) | In-text citations and the Sources section |
| [onboarding-explainer](agent/skills/onboarding-explainer.md) | Plain-language answers and training paths for new staff |
| [not-found-escalation](agent/skills/not-found-escalation.md) | Response when sources are silent or a decision is out of scope |

## Prerequisites

- A UNC Microsoft 365 account with access to Copilot Studio in the UNC environment. TODO(team): name the environment and who grants access.
- Permission to create or edit the CoRA agent and to publish its website channel.
- Copilot Studio capacity (messages/credits) for testing and production use. TODO(team): confirm the billing owner.
- Access to the One UNC Clinical Research WordPress site's **Appearance > Widgets** and **Appearance > Customize > Additional CSS**.

## Install / rebuild

These steps rebuild CoRA from this repository in a fresh Copilot Studio environment. Copilot Studio labels change over time; look for the closest match.

1. **Create the agent.** In Copilot Studio, create a new agent named `CoRA`. Skip the conversational setup and use the configure view.
2. **Apply the settings.** Match the settings of the current agent:

   | Setting | Value |
   |---------|-------|
   | Model | `claude-sonnet-5-5` |
   | Web search | Off (CoRA must answer only from its sources) |
   | Content moderation | Medium |
   | Authentication | None |
   | Access control | Group membership. TODO(team): confirm which group, and whether this is still needed once the agent is public on the website. |
   | Language | English (United States) |
   | Channels | Microsoft Teams (the website channel is added in step 7) |
   | Conversation starters | None |
   | User feedback collection | Default (not customized) |

3. **Paste the instructions and greeting.** Copy everything below the header comment in [agent/instructions.md](agent/instructions.md) into **Instructions**, and [agent/greeting.md](agent/greeting.md) into the greeting/welcome message.
4. **Add the knowledge sources.** Under **Knowledge**, add each URL in [agent/knowledge-sources.md](agent/knowledge-sources.md) as a public website source (17 in total). Wait until each shows as ready.
5. **Add the 7 skills.** Under **Skills**, create each skill from [agent/skills/](agent/skills/) with the same name, pasting everything below the header comment (front matter included).
6. **Test.** Use the test pane with the manual tests in [docs/testing.md](docs/testing.md), then run the evaluation set.
7. **Publish the website channel.** Publish the agent, then under **Channels** open the web app / website channel and copy the embed code.
8. **Add the drawer markup.** Copy the `src` URL from the embed code into the `[iframe]` shortcode in [web/chat-drawer.html](web/chat-drawer.html) (the committed copy has the environment ID redacted). In WordPress, go to **Appearance > Widgets > Footer**, add a Text widget, and paste the markup on its Code tab. The `[iframe]` shortcode is used because the site strips raw `<iframe>` tags.
9. **Add the drawer styles.** Paste the block from [web/chat-drawer.css](web/chat-drawer.css) (BEGIN to END) into **Appearance > Customize > Additional CSS**, after the existing CSS.
10. **Check the live site.** Open any page, select **Ask CoRA**, and run the manual tests again. Answers can take up to 30 seconds, as the drawer's footer note says.

## Update procedure

See [docs/update-procedure.md](docs/update-procedure.md).

## Testing

See [docs/testing.md](docs/testing.md) for the evaluation run (14 of 18 passed), known gaps, and the manual tests to run before each release.

## Third-party and prior-system code

- **Microsoft Copilot Studio** (the agent runtime, retrieval, model hosting, evaluation tools) and the **website embed** (the chat URL in the `[iframe]` shortcode and the web chat it loads) are Microsoft's, not this team's. The drawer around it in `web/` is the team's.
- The **knowledge source websites** are owned and maintained by UNC offices (one is the federal eCFR). CoRA reads them; this team did not write them.
- This team authored the instructions, greeting, skills, knowledge-source selection, the chat drawer HTML and CSS, and documentation.

## Credits

COMP 523, UNC-Chapel Hill. Client: UNC Office of Clinical Research Support and Operations.

- TODO(team): team member names and roles
- TODO(team): client contact and course mentor, if they agree to be named

## Known limitations

- **Website knowledge sources only.** CoRA has no uploaded documents, SharePoint, or databases; PDFs or pages not reachable from the configured sites may not be found.
- **Answers depend on site content.** If a page is outdated, incomplete, or conflicts with another, CoRA's answer will be too. See the record-retention gap in [docs/testing.md](docs/testing.md#known-gaps).
- **Web search is disabled**, by design, so CoRA cannot answer from the wider web.
- **No authentication.** The agent runs without user sign-in, so it cannot see who the user is or their role, and must not be given non-public data. The greeting asks users not to enter personal or tier-1 to tier-3 data.
