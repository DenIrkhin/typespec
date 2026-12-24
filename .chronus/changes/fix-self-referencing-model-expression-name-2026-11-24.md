---
changeKind: fix
packages:
  - "@typespec/compiler"
---

Fix a `Maximum call stack size exceeded` crash when naming a model or union expression that references itself, for example in a diagnostic message.
