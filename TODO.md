## Bugfixes
 - [ ] sequence error is not always correctly triggered
 - [ ] sequence error on stop
 - [ ] redirection issues (default page)
 - [ ] double "back to sequences" menu entry

## Tech Debt
 - [ ] Remove or refactor controller
 - [ ] Refactoring of INDI backend
  - [ ] Server -> Client
  - [ ] Devices initialization review
  - [ ] Singleton/controller?
 - [x] Rename "Sequence Item" to "Job"
 - [x] Rename "devices" to "drivers" in INDI service page
 - [x] rework exposure sequence job, as it's getting more and more confused (use new `BLOBClient` class)
 - [x] try gevent again as worker type - tested, doesn't work as well as threaded worker
