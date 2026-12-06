# devlog

Engineering log for ctsim, one file per working day (`YYYY-MM-DD.md`). Each file
starts with the status at the end of that day, then the day's log. Older files are
kept as written; the newest file has the current status.

| Date | Highlights |
|---|---|
| [2026-12-06](2026-12-06.md) | **Fixed issue #1** (XCIST y-offset convention): dental validation now passes. Thorax and whole-body views parked. **ICRP 145 voxeliser working** (jaw region, r = 0.990, 141 s build on 16 cores). Jaw judged too coarse for dental; next ICRP region: chest. Devlog split per day. |
| [2026-12-01](2026-12-01.md) | Day 1: XCIST install, thorax and dental baselines, simulation + FDK pipeline, DICOM export, validation; found issue #1. |

## Open issues
* **#2** Headless 3D Slicer load test returns no result ([2026-12-01](2026-12-01.md)).
* **#3** No beam-hardening correction: thorax fat/soft tissue 30–47 HU low, ICRP teeth about 800 HU low ([2026-12-06](2026-12-06.md)).
