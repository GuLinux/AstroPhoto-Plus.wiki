## Features
 - new commands:
   - [ ] Pause/Stop sequence (timed, or with "Continue?" modal dialog)
   - [ ] Set work directory
   - [x] Set camera temperature (works with INDI property job, by setting the "wait" flag)
   - [ ] Dithering (depends on autoguider)
   - [ ] GoTo (might depend on telescope module and astrometry solver)
 - Notification system:
   - [ ] Native browser notifications (depends on ssl certificate)
   - [ ] Play sound on server for critical events
   - [ ] Mobile react native app might use its own notification system
 - [x] Allow to export/import sequences
 - [ ] Bulk edit (might be mitigated by export/import)
 - [x] Allow to resume sequences
 - [ ] Sequence and/or sequence item templates
 - [ ] focusing help (depends on image viewer)
 - [ ] Alignment moodule (using INDI alignment driver)
     - local alignment
     - online alignment
     - remote alignment (use INDI server on client)
 - [ ] Polar alignment module (depends on alignment module)
 - [ ] Telescope control
 - [ ] Autoguider (via PHD, or custom implementation - donuts?)
 - [ ] Keyboard shortcuts
 - [ ] Allow to specify display name for sequences and jobs
 - [ ] Disk space indicator/notification
 - [ ] Allow to use variables in sequence jobs (particularly for shell jobs)
 - [ ] File manager with FITS viewer

## Improvements
 - [x] Add min/max validation for exposure sequence item depending on camera values
 - [x] Better name for sequence files if no filter wheel is available
 - [x] fix reset to work also for running (stale) sequences, or autodetecting them
 - [ ] histogram in image viewer
 - [ ] `Enter` key to accept dialogs
 - [ ] Add binning in Camera tab
 - [ ] `Wait` in set property job should have a timeout setting
 - [ ] Retry connection
 - [ ] Support remote indi server devices (useful for alignment module)
 - [ ] Better management for existing files:
   - Skip shot if file exists
   - Overwrite
   - Change directory

## Bugfixes
 - [ ] handle colour images, or handle debayer
 - [x] histogram doesn't update correctly
 - [x] allow temporary values in input field
 - [ ] "busy" status for sequences (waiting for images to be saved)
 - [ ] bugged images handling (check for file existing, clean after reset)
 - [x] blob mode: source camera verification
 - [ ] loading indicator on Images
 - [x] switch properties not changeable in INDI Property sequence job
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
