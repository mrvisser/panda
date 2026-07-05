---
'@pandacss/generator': patch
---

Remove unused `HTMLPandaProps` import from the generated `jsx/is-valid-prop.d.ts`. The name only exists in the generated types when `jsxFactory` is `panda`, so with any other factory the import was dangling and broke strict d.ts bundlers (e.g. `rolldown-plugin-dts` failed with MISSING_EXPORT).
