# Lab 5 — Threads and Completion: individual report

Copy this template to `lab5/README.md` in your own course repository. Follow [the instructions](lab5-instruction.md). Your prediction, debrief and checkpoint answers are already saved by `oslab`; do not copy them here. The marks come from those records and your evidence files; this report is your own record of the lab.

- Student name/ID: SOK VIREAK / e20231270
- Ubuntu username and environment: gic-sok-vireak on i4gic-os (Ubuntu Linux)
- My values (`oslab values lab5`): id_a = <from oslab values lab5>, id_b = <from oslab values lab5>, steps_a = <from oslab values lab5>, steps_b = <from oslab values lab5>
- Files: `two_workers.c`, `evidence/normal.txt`, `evidence/changed.txt`

## What I Did

| Step | My line or command | What it printed |
|---|---|---|
| The program before I added any join | `<starter command/code before adding pthread_join>` | `<what starter printed before adding joins>` |
| The join of worker A and the test of its return code | `rc = pthread_join(ta, NULL); if (rc) return 1;` (line `<N>` in `two_workers.c`) | `worker <id_a> finished` (before the report line) |
| The join of worker B and the test of its return code | `rc = pthread_join(tb, NULL); if (rc) return 1;` (line `<M>` in `two_workers.c`) | `worker <id_b> finished` (before the report line) |
| The report line, and where it is in the program | `printf("A result=%d B result=%d\n", a.result, b.result);` (after both joins, before `main finishing`) | `A result=20 B result=28` |
| The changed case (A 0 steps, B 1 step): my prediction and the result | Prediction: `<your prediction>`; Command: `timeout 5 ./threads/changed` | `<exact output from evidence/changed.txt>` |

## Explanation

`pthread_join(ta, NULL)` makes `main` wait until worker A has completely finished executing and writing `a.result`, so there is no concurrent access when `main` reads it afterward. The 20 ms delay in each step is not a lock because a sleep only changes timing and provides no mutual exclusion or ordering guarantee under different CPU loads or scheduling. If both workers updated one shared field instead of separate fields, joining after their work would not stop them from overlapping while they run: as shown in `threads/trace.csv` (`A,read`, `B,read`, `A,write`, `B,write`), both can read the same initial value before either writes, causing `B` to overwrite `A`'s update (a lost update / data race).

## What My Tests Do Not Prove

A run that passes three times only shows that a bug did not trigger under those particular timings; it can still hide a race condition or missing synchronization that happens to pass by luck.

## Plus / Challenge (only if you did them)

Not attempted. (Or paste your answers from `evidence/plus.txt` if you did them.)

## AI Note (optional)

AI explained that the two `worker ... finished` lines can appear in either order while both must come before the report line, and suggested running `timeout 5 ./threads/two_workers` multiple times and checking `exit=0` in `evidence/normal.txt`; I ran those commands to verify the behavior.
