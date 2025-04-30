**Issue** : [#8778](https://github.com/outline/outline/issues/8778) — Per-Collection Commenting Control

**Project**: [outline/outline](https://github.com/outline/outline)

**Fix PR**: [#9104 – Enable Commenting configuration per collection](https://github.com/outline/outline/pull/9104)

**Authors**: Mahmoud Ali, Tesnime Sebei


# 1 · Motivation and Context
A single workspace-wide Commenting flag limited Outline’s adaptability: teams that used collections for reference material could not disable comments without affecting discussion-oriented areas.
From a software-evolution standpoint, the change introduces a scoped feature toggle that reduces configuration friction while remaining compatible with existing deployments. The solution follows a common recommendation in the evolution literature: localise variability closer to the domain entities to ease future maintenance and reduce unintended side-effects.



# 2 · Functional Requirements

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

# 4 · Design Artefacts
## 4.1 Class Diagram
```mermaid
classDiagram
  class Team { +getPreference() }
  class Collection { +commenting:Boolean~?~ }
  class CollectionsStore { +canComment(id?):Boolean }
  Team "1" --> "0..*" Collection
  CollectionsStore --> Collection
```
## 4.2 Sequence (Page-Render Path)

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

## 4.3 State Diagram
```mermaid
flowchart LR
    A["Request to show comments"] --> B{Collection commenting null?}
    B -- "No" --> C["Use collection value (true / false)"]
    B -- "Yes" --> D{Workspace preference null?}
    D -- "No" --> E["Use workspace value (true / false)"]
    D -- "Yes" --> F["Fallback → true"]
```

# 5 · Implementation Highlights
```diff
// Migration
qi.addColumn('collections','commenting',
+  { type: Sequelize.BOOLEAN, allowNull: true, defaultValue: null });

// Model
+@AllowNull(true)
+@Default(null)
+@Column(DataType.BOOLEAN)
+commenting!: boolean | null;

// Store helper
canComment(id?: string | null): boolean {
  const workspace = !!this.rootStore.auth.team?.getPreference(TeamPreference.Commenting);
  if (id) {
    const c = this.data.get(id);
    if (c?.commenting != null) return c.commenting;
  }
  return workspace;
}
```
**Full diff is available in PR #9104.**