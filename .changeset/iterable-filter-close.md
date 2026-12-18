---
"effect": patch
---

Breaking out of a loop over `Iterable.filter` left the source iterator open. The filtered iterator now calls the source’s `return()` method when present, so generators can run their `finally` blocks.
