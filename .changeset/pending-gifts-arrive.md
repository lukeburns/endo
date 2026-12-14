---
'@endo/ocapn': patch
---

Passing a promise for a pending answer to a third party now works. Previously
the exporter's `deposit-gift` refused the promise and the recipient waited
forever.
