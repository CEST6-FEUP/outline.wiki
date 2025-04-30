> **Issue** : [#8778](https://github.com/outline/outline/issues/8778) — Per-Collection Commenting Control
> **Project**: [outline/outline](https://github.com/outline/outline)
> **Fix PR**: [#9104 – Enable Commenting configuration per collection](https://github.com/outline/outline/pull/9104)
> **Authors**: Mahmoud Ali, Tesnime Sebei


# 1 · Motivation and Context
A single workspace-wide Commenting flag limited Outline’s adaptability: teams that used collections for reference material could not disable comments without affecting discussion-oriented areas.
From a software-evolution standpoint, the change introduces a scoped feature toggle that reduces configuration friction while remaining compatible with existing deployments. The solution follows a common recommendation in the evolution literature: localise variability closer to the domain entities to ease future maintenance and reduce unintended side-effects.