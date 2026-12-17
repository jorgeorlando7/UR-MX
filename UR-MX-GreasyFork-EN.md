# UR-MX — Update request assistant for Waze Map Editor

**UR-MX** helps Waze editors manage map update requests (URs) through quick replies, initial messages, templates and configurable follow-up stages.

**Author:** Jorge Orlando — GWM_  
**License:** MIT

## Main features

- **Spanish and English interface:** automatic WME language detection or manual selection.
- **Custom quick replies:** titles, icons, emoji, images and colors; menu, button or compact-icon display.
- **After-send actions:** keep open/reopen, mark Solved or Not identified; keep, activate or remove the star.
- **Initial messages by report type:** configurable code and keyword rules, including `SCHOOL_ZONE`, `SPEED_BUMP`, `TOLL_BOOTH`, `MISSING_TRAFFIC_LIGHT` and `MISSING_STATIC_SPEED_CAMERA`.
- **Follow-up templates:** initial message, calendar days, manual or automatic stages and resulting status.
- **Empty descriptions:** use the active template, select an alternative or skip these reports.
- **User rules and blocks:** allow, skip or apply a configured action by username.
- **Country and area filters:** selected countries, visible area or custom geometry, with a configurable time zone.
- **Batch processing:** current page or all available issue tracker pages.
- **Manual navigation:** Previous UR and Next UR buttons immediately above Solved.
- **Simulation mode:** preview comments without publishing or changing status.
- **Comment translation:** base language, reporter's language or bilingual format.
- **JSON import/export** and recent activity.

## Installation and first setup

1. Install **Tampermonkey** in your browser.
2. Install UR-MX and reload [Waze Map Editor](https://www.waze.com/editor).
3. Open the **UR-MX** sidebar tab.
4. Review the scope, time zone and base language under **Country and area**.
5. Configure your community's initial messages, quick replies and templates.
6. Review after-send actions and the policy for starred URs.
7. Start with **Simulation mode** before enabling publication.

Each editor's settings determine what is sent and when. Review keywords, texts, links and deadlines for the community where you use the script.

## Interface and message languages

Choose **Automatic**, **Español** or **English** under **Automation → Interface language**.

Automatic follows WME's language and recognizes variants such as `es-MX`, `es-419`, `es-ES`, `en-US` and `en-GB`. Languages without their own interface translation fall back to English.

**Changing the interface language does not translate or overwrite saved messages, reply titles, template names or keywords.** Default messages are in Spanish and can be edited. The language you write in and the reporter's language are configured separately.

## How follow-up stages work

An example template could use:

| Days since the initial message | Example action |
| --- | --- |
| 0 | Ask for missing information |
| 1 | Send a reminder |
| 3 | Send a final message and mark Not identified |

This is an example, not a required workflow. You can change days, messages, modes and statuses.

Deadlines use **calendar days in the configured time zone**. A new day begins at local midnight, without waiting for a full 24 hours. Stages run when the script processes URs; they are not background tasks that run while WME is closed.

The script checks the conversation before acting. It may skip a report if the reporter replied, the description already provides useful information, authorship cannot be verified or a user/star rule blocks the action. Enabled specific-code rules have their own handling.

Recognized responses by other editors, including **Map_Team** and **MapRaidMX**, may anchor follow-ups. Manual stages require editor intervention. An overdue final closure can take priority over missed reminders.

## Navigating between reports

**◀ Previous UR** and **Next UR ▶** appear immediately above **Solved**. They follow issue tracker order and can move to the adjacent page when appropriate.

- They do not send comments, change status or save edits.
- An unsent draft prompts for confirmation before switching UR.
- Navigation is blocked during sending, automation, batches or another navigation.
- Buttons are disabled at available boundaries or when a selected card cannot be identified.
- The lower native Next-only row is hidden while the new navigation is available.

**Reports opened using these buttons are reserved for manual review for that opening.** Open-trigger automation and automatic pending-status recovery are suppressed. You can reply manually, use quick replies or explicitly start processing. Opening another report from the tracker restores normal behavior.

## Publishing comments and saving

The script verifies comment publication before applying configured status or star actions.

A batch may mark multiple URs and move on to the next request. **Final saving is manual: review pending edits and click Save in WME when finished.**

## Translation and data

Interface translations are bundled and do not contact an external translation service.

Comment translation uses `translate.googleapis.com`, sending the requested text to that Google service. It may return errors or rate limits such as **HTTP 429**. If required translation fails, the draft is preserved and is not automatically published untranslated.

Configuration, activity and recovery data are stored locally in your browser. Backups can contain configured messages and usernames; review them before sharing.

Included geographic boundaries are approximate. They do not grant editing permissions or define legal borders. WME permissions still apply.

## Compatibility and support

Designed for production and beta WME with Tampermonkey. WME changes may require script updates. Automated validation uses mocked SDK and DOM responses and does not replace testing in a live WME session.

When reporting an issue in this script's feedback section, include:

- UR-MX version, browser and userscript manager.
- What you did, the expected result and the actual result.
- Relevant activity or a screenshot without personal information.
- An example configuration if needed, with sensitive information removed.

UR-MX assists volunteer editors. **It is not an official Waze product** and does not replace report review or community practices.
