---
changeKind: fix
packages:
  - "@typespec/json-schema"
---

Report an `inline-cycle` diagnostic instead of crashing when a type that cannot be referenced by name, such as a model expression, contains itself.
