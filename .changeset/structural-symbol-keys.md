---
"mobx": patch
---

`compareStructural`, `compareShallow`, `observableStruct` and `computedStruct` now compare own enumerable symbol keys. Before, `compareStructural({ a: 1, [sym]: 2 }, { a: 1, [sym]: 3 })` returned `true`, so `observableStruct` ignored a replacement that only changed a symbol-keyed field and `computedStruct` did not notify its observers. Non-enumerable and inherited symbols stay ignored, and arrays still ignore symbol-keyed properties.
