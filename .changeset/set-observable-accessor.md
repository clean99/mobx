---
"mobx": patch
---

`set(object, key, value)` and `set(object, values)` now update `@observable accessor` fields. Before, they added an own property that hid the field, so reactions that already read it missed the change. `@computed` members are assigned through their setter; without a setter `set` now throws, as it already does with `makeObservable`.
