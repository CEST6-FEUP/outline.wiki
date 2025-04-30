### Issue 1: Only show installed integrations in settings sidebar

Originally, the Settings sidebar lists every available integration, which resulted in a visual clutter as the list grows, making it harder for users to find active ones. This issue proposes filtering the sidebar to display only installed integrations and moving the full list into a dedicated “Integrations” page, in order to improve focus and scalability.

* GitHub Issue: [#9028](https://github.com/outline/outline/issues/9028)
* Opened PR: [#9050](https://github.com/outline/outline/pull/9050)

### Issue 2: Misalignment between comment @mention and email @mention
This issue addresses a bug related to email notifications: when a user is deleted, mentions in the UI render as `@unknown` but emails still show the original name (e.g., `@First Last`). This inconsistency can confuse users, our fix ensures both UI and emails consistently display `@unknown`.

* GitHub Issue: [#8976](https://github.com/outline/outline/issues/8976)
* Opened PR: [#9069](https://github.com/outline/outline/pull/9069)

### Issue 3: Add ability to configure commenting feature per collection
Commenting is currently controlled by a workspace-wide team preference. This enhancement introduces a per-collection setting (enabled/disabled/use default), which will give administrators the flexibility to tailor commenting behavior as needed across individual collections.

* GitHub Issue: [#8778](https://github.com/outline/outline/issues/8778)
* Opened PR: [#9104](https://github.com/outline/outline/pull/9104)








