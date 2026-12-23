---
'@kotaio/adaptive-requirements-engine': patch
---

`getNextStepId` now ignores a navigation rule that points to the current step or an earlier one. Before, a rule that still matched after it had fired returned the same step again, so the user could not go past it.
