---
"@magnitudedev/cli": patch
---

Fix multi-GPU requests failing on memory when a drafter is selected: load the drafter's largest weights one at a time, and read a prompt in smaller rounds when a full-width round is refused (#989).
