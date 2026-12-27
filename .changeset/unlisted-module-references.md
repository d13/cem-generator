---
"@wc-toolkit/cem-generator": patch
---

Resolve references to project files that have no module entry in the manifest, such as `inheritedFrom.module` for a mixin in its own file, instead of emitting the absolute source path.
