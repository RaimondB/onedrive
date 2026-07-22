# First-sync stream fix — removing the O(n²) `/delta` enumeration stall

**Fork note.** This documents the `gc-stream-fix` branch change
(`fix: stream-process /delta enumeration to remove O(n^2) first-sync stall`) and why it
exists. Upstream driveone/onedrive v2.5.10 cannot complete the first full sync of a very
large personal drive on a memory-constrained host; this branch makes it linear.

## Symptom

On a large personal drive (~400k–666k items) the **first full sync never completes**. The
client enumerates `/delta`, climbs to ~3 GB RAM, then stalls: CPU pinned in GC, progress dots
frozen, no errors, no downloads, no completions. Small drives (a `sync_list` subset, the
secondary drive) work fine. `--resync`, more/fewer threads, and a multi-hour grind all fail —
they don't touch the real bottleneck.

## Root cause

In `src/sync.d`, the `/delta` enumeration `while(true)` loop appends **every** non-filtered
item's JSON to the in-memory array `jsonItemsToProcess`, holding the **whole drive** before
processing it in 500-item chunks. D's garbage collector re-marks that ever-growing array on
allocations, so total GC cost is **O(n²)** in item count — the enumeration effectively stalls
on large drives. (An earlier `gc-throttle-fix` branch only throttled the forced
`GC.collect()` calls; that divides the constant but leaves the quadratic accumulation, so it
still stalled.)

## Fix — flush during enumeration, not after

Process and clear the accumulator **during** enumeration instead of after it:

- **`flushAccumulatedJSONItems()`** runs the existing 500-item `processJSONItemsInBatch` loop
  + a **passive** DB checkpoint, drains `fileJSONItemsToDownload` (default `transfer_order`
  only), then clears both arrays and GCs. Peak memory becomes **~O(threshold)**, not
  **O(drive)**.
- Called at each **bundle boundary** once `jsonItemsToProcess` reaches
  `streamFlushThreshold` (**5000**). Bundle-boundary flushing preserves the API's
  **parent-before-child ordering** (each batch upserts parents into `items.sqlite3` before
  later batches' children look them up via `idInLocalDatabase`), so no global sort or
  deferral is needed.
- The post-loop block now just flushes the residual tail.

**Invariants preserved:**

- `deltaLink` is still saved **only once**, at the end, in `processDownloadActivities()` — a
  mid-stream crash safely re-enumerates on the next run.
- `skippedItems` is not cleared mid-stream.
- "No changes" is keyed off `processedCount` so it isn't printed when items were applied
  during streaming.

**Result:** first sync is now ~linear in items and memory; after the `deltaLink` is saved,
subsequent runs are cheap incremental changesets as before.

## Build & deploy (as used on the nuc-deploy NUC)

Built from `contrib/docker/Dockerfile-debian` and tagged
`raimondb/onedrive:2.5.10-streamfix`. Both drives (`onedrive-rb`, `onedrive-sb`) run this
image in `onedrive/docker-compose.yml`.

Real-world outcome on the ~666k-item drive:

- First full sync **completed** with peak RAM **151–262 MiB at a 1 GB `mem_limit`** — old
  builds died at 3 GB.
- deltaLink persisted; a restart proved the next cycle is a cheap incremental
  ("No changes discovered", ~51 MiB).
- The drive `download_only=true`, `cleanup_local_files=false`, so the NAS copy stays a full
  backup.

> Worth filing upstream. The change is self-contained to the `/delta` enumeration path and
> keeps all existing batch/DB/deltaLink semantics.
