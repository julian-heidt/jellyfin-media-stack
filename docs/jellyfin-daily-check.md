# Jellyfin daily check (issue #25)

Issue #25 is about Jellyfin database locks and stalls with its config on NFS. PR #26 (write retries, Optimistic locking mode) is merged and live, and the config stays on NFS on TrueNAS. On Dec 10 Julian asked to keep a daily check for 14 more days, until Dec 24, and to close #25 if there are no stutters or database-lock errors by then.

Issue #25 was closed on Dec 13 when this check was set up. The cron job below is the tracker. Only the run on 2026-12-24 touches GitHub.

This doc describes live config that is not in the repo. The cron job lives in the Hermes home on rack-pc, and the queries run against Grafana, Prometheus and Loki. Nothing in this repo runs the check.

## Schedule

| Item | Value |
|---|---|
| Job name | `jf25-daily-check` |
| Job id | `35621c4caa22` |
| Host and profile | rack-pc, Hermes `default` profile, agent job |
| Cron expression | `0 7 * * *`, timezone America/New_York |
| Runs | 07:00 each day from 2026-12-14 to 2026-12-24, 11 runs |
| Repeat | 11 |
| Delivery | `local` (nothing is sent to chat) |
| Results file | `C:/Users/julia/hermes-sessions/jf25/daily-checks.md`, one appended line per run |

The expression fires every day at 07:00, and repeat 11 stops the job after the 11th run. The first run is 07:00 on Dec 14, so the 11th and last run is the Dec 24 closing run.

The run uses the Grafana MCP tools `query_prometheus` (datasource uid `prometheus`) and `query_loki_logs` (datasource uid `loki`). Every query is an instant query over the trailing 24 hours. The run has no access to Jellyfin or the NAS. An empty Loki result means 0.

The run reports counts only. It never prints raw NPM log lines, because the query string in them holds a Jellyfin ApiKey.

## Measures

Readings are from the test run on 2026-12-13 about 01:30 EST, over the trailing 24 hours.

| Name | Counts as | Reading |
|---|---|---|
| Lock | any value above 0 is a lock | 0 (empty result) |
| Unhealthy minutes | 3 or more is a stutter day | 32 |
| Playback 504s | any value above 0 is a stutter | 4 (19 across all endpoints) |
| FFmpeg failures | any value above 0 is a stutter | 0 (empty result) |
| Retry warnings | reported, not counted as a lock | 14 |
| Request latency p99 | reported only | no data, the metric does not exist yet |

Queries, in the same order.

Lock (Loki):

```
sum(count_over_time({job="docker",service="jellyfin",__stream_shard__=""} |= "database is locked" [24h]))
```

Unhealthy minutes (Prometheus):

```
1440 - (sum(sum_over_time((container_health_state{name="jellyfin"} == bool 1)[24h:1m])) or vector(0))
```

Playback 504s (Loki). The path filter limits the count to playback endpoints. Without it the count was 19.

```
sum(count_over_time({job="npm",site="other"} |= " 504 " |~ "Sessions/Playing|PlaybackInfo|/Videos/|/Audio/" [24h]))
```

FFmpeg failures (Loki):

```
sum(count_over_time({job="docker",service="jellyfin",__stream_shard__=""} |~ "FFmpeg exited with code [1-9]" [24h]))
```

Retry warnings (Loki, information only):

```
sum(count_over_time({job="docker",service="jellyfin",__stream_shard__=""} |= "Operation failed retry" [24h]))
```

Request latency (Prometheus, information only):

```
histogram_quantile(0.99, sum by (le) (increase(loki_process_custom_npm_request_seconds_bucket[24h])))
```

The latency metric has no data until the NPM log-metrics step in the runbook section 8 of app-monitoring PR #30 is done. Until then the run writes `no data`.

## Where the thresholds come from

The unhealthy-minutes limit of 3 is the proposed 7-day limit of 17 minutes (a Dec 9 comment on #25) divided by 7 and rounded up. The 504 and FFmpeg rules come from the same proposal. Julian approved only the health-metric form. The 504 and FFmpeg rules, the 3-minute limit and the latency measure are proposals he has not agreed to. The daily run reports against them anyway.

## Definitions

- A day is locked if the Lock count is above 0.
- A day is a stutter day if Unhealthy minutes is 3 or more, or Playback 504s is above 0, or FFmpeg failures is above 0.
- A day is clean if it is neither locked nor a stutter day.
- A day is unknown if a query returned an error and no other measure already made it locked or a stutter day.

Retry warnings and latency never change the classification.

## Results file

Each run appends one line to the results file, using the New York date:

```
YYYY-MM-DD | lock=<n> | unhealthy_min=<n> | 504=<n> | ffmpeg=<n> | retry=<n> | p99=<value or no data> | <locked|stutter|clean|unknown>
```

The test run on 2026-12-13 wrote this line, and it was removed from the file afterwards so the file holds only the 11 scheduled days:

```
2026-12-13 | lock=0 | unhealthy_min=32 | 504=4 | ffmpeg=0 | retry=14 | p99=no data | stutter
```

## Closing rule

Applied only by the run on 2026-12-24, after it appends its own line. On every other day the run writes to the file and does not touch GitHub.

1. The run reads the lines dated 2026-12-14 to 2026-12-24 and comments them on #25.
2. If all 11 lines are clean, #25 stays closed.
3. If any line is locked, stutter or unknown, or fewer than 11 lines exist, the run reopens it with `gh issue reopen 25 -R julian-heidt/jellyfin-media-stack`.

The Dec 13 reading (32 unhealthy minutes, 4 playback 504s) means a Dec 24 result with no stutter day is unlikely unless the cause goes away.

## Managing the job

Run these on rack-pc in the `default` profile, with Git on the PATH.

Show the job and its run count:

```sh
hermes cron list
```

Show past runs:

```sh
hermes cron runs
```

Pause and resume:

```sh
hermes cron pause 35621c4caa22
hermes cron resume 35621c4caa22
```

Change the schedule, repeat count or prompt. The prompt is stored in the job at creation, so a changed prompt needs an edit:

```sh
hermes cron edit 35621c4caa22 --schedule "0 7 * * *" --repeat 11
hermes cron edit 35621c4caa22 --prompt "<new prompt>"
```

Run it once outside the schedule (this appends a line to the results file):

```sh
hermes cron run 35621c4caa22
```

Remove it:

```sh
hermes cron remove 35621c4caa22
```

A cron run cannot remove its own job here, which is why the job uses `--repeat 11`. Changing the repeat count or restarting the job after Dec 14 moves the final run off Dec 24.
