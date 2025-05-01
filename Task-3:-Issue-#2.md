**Issue** : [#8976](https://github.com/outline/outline/issues/8976) — Misalignment between comment @mention and email @mention

**Project**: [outline/outline](https://github.com/outline/outline)

**Fix PR**: [#9069 – Fix misalignment between email and comment mentions](https://github.com/outline/outline/pull/9069)

**Authors**: Mahmoud Ali, Tesnime Sebei

# Issue
### Bug:
When a user is deleted, the web interface converts their old @mention to @unknown, but the “You were mentioned” email still shows that user’s original username.

### Impact
- UI / Email mismatch – recipients see @unknown in the app but the real name in the email, giving conflicting information and reducing trust in notifications.
- Data leakage – exposes a name that should no longer be visible once the account is removed.

# Requirements
| Category   | Requirement |
|------------|-------------|
| **User story** | *As a workspace member, when I receive a notification email about a comment mention, I should see either the current username of the mentioned user or **@unknown** if that account has been deleted, so that emails match what I see in the web app.* |
| **Functional** | While building the comment-mention email, validate each `mention` node of type **User**:<br>• if the user exists → keep `label = user.name`<br>• if not → set `label = "unknown"` |
| **Scope** | Change confined to `CommentMentionedEmail` template; no database migration, no API contract changes, no client-side updates. |

# Source-code Files
| Layer            | File                                   | Role in the fix |
|------------------|----------------------------------------|-----------------|
| **Email template** | `server/emails/templates/CommentMentionedEmail.tsx` | **Changed** – adds logic to replace the label of a deleted user with `"unknown"` before rendering HTML. |
| **Domain model**   | `server/models/User.ts`              | Lookup `id → name` to verify if a mentioned user still exists. |
| **Shared enum**    | `shared/types/MentionType.ts`        | Distinguishes user-mention nodes from other mention types. |
| **Render helper**  | `server/utils/ProsemirrorHelper.ts`  | Converts the patched Prosemirror JSON to HTML; unchanged but reused. |


# 4 · Design of the Fix
### 4.1 Class Diagram – Data & Responsibility
```mermaid
classDiagram
    %% ──────────────── Domain objects ────────────────
    class Comment {
        +data : ProsemirrorJSON
        <<row in comments>>
    }

    class MentionNode {
        +id        /* user id  */
        +label     /* visible text */
        <<part of Comment.data>>
    }

    class User {
        +id
        +name
        <<row in users>>
    }

    %% ──────────────── Server logic ────────────────
    class CommentMentionedEmail {
        +buildEmail()
        <<server template>>
    }

    %% ──────────────── Relationships ────────────────
    Comment "1" --> "*" MentionNode : contains
    CommentMentionedEmail --> Comment       : reads
    CommentMentionedEmail --> User : lookup name
    CommentMentionedEmail --> MentionNode : patches label
```
The diagram centres on the two database tables touched by this bug-fix: comments (stores the rich-text JSON) and users (source of truth for current account names).
CommentMentionedEmail is the server-side template that now queries users for every @mention embedded in a comment; if the query returns no row the template substitutes the label "unknown".
The WebClient node is included only to show that the UI already does a similar fallback; no client code is changed in this PR.

### 4.2 Sequence Diagram – Email Generation Path
```mermaid
sequenceDiagram
    participant Template as CommentMentionedEmail
    participant DB as PostgreSQL
    participant Helper as ProsemirrorHelper
    participant Mail as MailService

    Template->>DB: fetch comment
    loop each mention node
        Template->>DB: SELECT name FROM users WHERE id = ?
        alt user exists
            Template-->>Template: keep label = user.name
        else user deleted
            Template-->>Template: set label = "unknown"
        end
    end
    Template->>Helper: toHTML(patchedJson)
    Helper-->>Template: HTML string
    Template->>Mail: send notification email
```
When the email is generated the template first loads the comment JSON, then iterates over its mention nodes.
Each mention results in a lightweight `SELECT` to the `users` table:

- if a row is found, the original username stays;

- if not, the label is replaced with `"unknown"`.
The cleaned JSON is then converted to HTML by `ProsemirrorHelper` and sent to the mail service.
This extra verification step brings the email’s behaviour in line with the web UI without altering database schema or client logic.

# 5 · Fix — Source Code
```diff
+ import { MentionType, NotificationEventType } from "@shared/types";
+ import { Collection, Comment, Document, User } from "@server/models";
... 
  protected async beforeSend(props: InputProps) {
...
+    for (const block of comment.data.content || []) {
+      if (block.type === "paragraph") {
+        for (const node of block.content || []) {
+          if (
+            node.type === "mention" &&
+            node.attrs?.type === MentionType.User
+          ) {
+            const user = await User.findByPk(node.attrs?.id as string);
+
+            node.attrs = {
+              ...node.attrs,
+              label: user?.name || "unknown",
+            };
+          }
+        }
+      }
+    }

    const body = await this.htmlForData(
      team,
      ProsemirrorHelper.toProsemirror(comment.data)
    );

    return {
      document,
      collection,
      body,
      unsubscribeUrl: this.unsubscribeUrl(props),
    };
  }
...
```
### Key lines
- Nested loops walk every node in the comment’s Prosemirror JSON; for each user-mention the code queries User.findByPk.
- If the query returns null (user deleted) the node’s label is replaced with "unknown"; otherwise the existing username is retained.
- The patched JSON is then rendered to HTML exactly as before, so all downstream mail logic stays untouched.
This single-file change resolves the inconsistency without altering the database schema or any client-side code.

# 6. Submit the fix
This bug fix was submitted in the following PR: [#9069 – Fix misalignment between email and comment mentions](https://github.com/outline/outline/pull/9069)