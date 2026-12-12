---
'formik': patch
---

Fix touched state on submit when two fields share the same object value. The second field was left out of the touched object, so its errors stayed hidden after submitting.
