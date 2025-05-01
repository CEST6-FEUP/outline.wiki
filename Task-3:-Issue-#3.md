**Issue** : [#8778](https://github.com/outline/outline/issues/8778) — Per-Collection Commenting Control

**Project**: [outline/outline](https://github.com/outline/outline)

**Fix PR**: [#9104 – Enable Commenting configuration per collection](https://github.com/outline/outline/pull/9104)

**Authors**: Mahmoud Ali, Tesnime Sebei


# 1 · Motivation and Context
A single workspace-wide Commenting flag limited Outline’s adaptability: teams that used collections for reference material could not disable comments without affecting discussion-oriented areas.
From a software-evolution standpoint, the change introduces a scoped feature toggle that reduces configuration friction while remaining compatible with existing deployments. The solution follows a common recommendation in the evolution literature: localise variability closer to the domain entities to ease future maintenance and reduce unintended side-effects.



# 2 · Requirements

### User story

> As a workspace administrator,
> I can set the commenting state (Enabled / Disabled / Workspace default) per collection
> so that documentation-only collections remain read-only while others allow discussion.

### Constraints
- Existing collections default to the current workspace preference (commenting = NULL).
- Presenter payload size must not increase appreciably (one extra Boolean/nullable field).

Workspace-wide setting to enable or disable commenting:
<img width="1784" alt="image" src="https://github.com/user-attachments/assets/fd14f3e6-c86c-465f-83d6-ea9379d56a5f" />

**New** ability to enable/disable commenting on the collection level: 
<img width="1404" alt="image" src="https://github.com/user-attachments/assets/578a9517-059b-4011-b565-92917eb0bb77" />


# 3 · Files and Responsibilities

| Layer            | File(s) (PR #9104)                                            | Purpose                              |
|------------------|---------------------------------------------------------------|--------------------------------------|
| **Migration**    | `server/migrations/20250429130521-add-collection-commenting.js` | Add `commenting` column              |
| **Model**        | `server/models/Collection.ts`                                 | Field definition                     |
| **Validation**   | `server/routes/api/collections/schema.ts`                     | Zod rules                            |
| **API**          | `server/routes/api/collections/collections.ts`                | Persist on create/update             |
| **Presenter**    | `server/presenters/collection.ts`                             | Include in JSON                      |
| **Client model** | `app/models/Collection.ts`                                    | Observable property                  |
| **MobX store**   | `app/stores/CollectionsStore.ts`                              | `canComment()` helper                |
| **UI**           | `app/components/Collection/CollectionForm.tsx`                | Tri-state switch                     |
| **Consumers**    | `openDocumentComments`, `DocumentMeta.tsx`                    | Query helper                         |

Total lines changed: 310.

# 4 · Design of the fix
## 4.1 Class Diagram — Data model snapshot
```mermaid
classDiagram
    %%  ── Core Tables with only fields relevant to commenting logic ──
    class teams {
        +id : UUID PK
        +preferences : JSONB   /* stores TeamPreference.Commenting */
    }

    class collections {
        +id : UUID PK
        +team_id : UUID FK → teams.id
        +name : text
        +commenting : boolean?  /* NEW override column */
    }

    class documents {
        +id : UUID PK
        +collection_id : UUID FK → collections.id
    }

    %%  ── Application helper (no DB columns) ──
    class CollectionsStore {
        +canComment(collectionId?) : boolean
        <<service>>
    }

    %%  ── Relationships ──
    teams "1" --> "0..*" collections : team_id
    collections "1" --> "0..*" documents : collection_id
    CollectionsStore --> collections : queries
```
This diagram zooms in on the pieces of the schema that affect comments visibility.

- `collections.commenting` (nullable BOOLEAN) is the new override we added. if that column is `NULL`, the code falls back to `teams.preferences` (where the workspace setting is stored).
- `documents` just links each doc to its collection via `collectionId`.
- On the client side, `CollectionsStore.canComment()` reads these values and hides the rest of the table details so the UI can ask one straightforward question.

## 4.2 Sequence Diagram - (Page-Render Path)

```mermaid
sequenceDiagram
  participant Browser
  participant ReactApp
  participant CollectionsStore
  Browser->>ReactApp: Load /doc
  ReactApp->>CollectionsStore: canComment(collectionId)
  CollectionsStore-->>ReactApp: true/false
  ReactApp-->>Browser: Render comments UI conditionally
```
Opening a document triggers a short dialogue:

1. The browser loads the page.
2. React calls canComment(collectionId).
3. The store returns true/false after running the override rule.
4. React shows or hides the comment UI.
No database round-trip happens here; the presenter already sent the needed flag with the collection payload.

## 4.3 State Diagram — Override rule in one glance
```mermaid
flowchart LR
    A["Request to show comments"] --> B{Collection commenting null?}
    B -- "No" --> C["Use collection value (true / false)"]
    B -- "Yes" --> D{Workspace preference null?}
    D -- "No" --> E["Use workspace value (true / false)"]
    D -- "Yes" --> F["Fallback → true"]
```
The flowchart captures the order of checks the code makes every time it needs a comment flag:
1. Collection override present? → use it.
2. Otherwise, workspace preference present? → use that.
3. If both are NULL, default to enabled for backward compatibility.

# 5 · Fix source code - Implementation Highlights

> Below is the highlights of the implementation steps and files changed. **Please refer to PR [#9104](https://github.com/outline/outline/pull/9104) for the full version of the diffs**


### Step 1 · Database migration
Creates storage for the override.
```
# server/migrations/20250429130521-add-collection-commenting.js
 await queryInterface.addColumn("collections", "commenting", {
   type: Sequelize.BOOLEAN,
   allowNull: true,
   defaultValue: null,          // ← nullable means “inherit workspace”
 });
```
### Step 2 · Server model
Adds the column to the Sequelize model.
```
# server/models/Collection.ts
 /** Allows the configuration of commenting per collection. */
 @AllowNull(true)
 @Default(null)
 @Column(DataType.BOOLEAN)
 commenting: boolean | null;    // ← now part of the domain object
```
### Step 3 · API validation (Zod)
Lets clients send the field on create / update.
```
# server/routes/api/collections/schema.ts
+commenting: z.boolean().nullish(),
```
### Step 4 · API routes (create + update)
```
# server/routes/api/collections/collections.ts
 const {
   ...,
   sharing,
+  commenting,                 // ← extracted from body
 } = ctx.input.body;
 ...
 if (commenting !== undefined) {
   collection.commenting = commenting;   // ← save override
 }
```

### Step 5 · Presenter
Exposes the value to the frontend
```
# server/presenters/collection.ts
 permission: collection.permission,
+commenting: collection.commenting,
 sharing: collection.sharing,
```
### Step 6 · Shared & client types
Keeps TypeScript aware of the new field.
```
# app/models/Collection.ts
 commenting?: boolean | null;  // observable in the client model
```
### Step 7 · MobX helper
Centralises the precedence rule.
```
# app/stores/CollectionsStore.ts
 canComment(collectionId?: string): boolean {
   const teamDefault = !!this.rootStore.auth.team?.getPreference(
     TeamPreference.Commenting
   );
   if (collectionId) {
     const col = this.data.get(collectionId);
     if (col?.commenting != null) return col.commenting;  // ← override wins
   }
   return teamDefault ?? true;  // final fallback
 }
```
### Step 8 · Settings UI (CollectionForm)
Adds the tri-state switch.
```
# app/components/Collection/CollectionForm.tsx
+commenting: collection?.commenting ?? null,
 ...
 <Controller
   name="commenting"
   render={({ field }) => (
     <Switch
       checked={
         field.value === null
           ? team.getPreference(TeamPreference.Commenting) // ← inherit
           : field.value
       }
       onChange={(e) => field.onChange(e.currentTarget.checked)}
     />
   )}
 />
```
### Step 9 · Consumers (runtime checks)
AuthenticatedLayout — sidebar visibility
```
- team.getPreference(TeamPreference.Commenting)
+ collections.canComment(ui.activeCollectionId ?? undefined)
```
DocumentMeta — “Comment” link
```
-{team.getPreference(TeamPreference.Commenting) && can.comment && (
+{collections.canComment(document.collectionId) && can.comment && (
```
openDocumentComments action — command palette entry
```
- can.comment && teamPref
+ can.comment && collections.canComment(activeCollectionId)
```
### Step 10 · i18n strings
```
# shared/i18n/en_US/translation.json
+"Commenting": "Commenting",
+"Enable or disable comments for this collection.": "Enable or disable comments for this collection.",
```



# 6 . Submit the fix
These updates were submitted under this PR: [#9104 – Enable Commenting configuration per collection](https://github.com/outline/outline/pull/9104)

***
> 