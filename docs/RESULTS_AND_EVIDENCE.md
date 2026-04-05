# Results and Evidence

This file is for verified engineering evidence only.

## Verified Internal Evidence

The following items are grounded in the current project history and notes:

- local-first project model introduced as the primary product entry point
- real backend contracts for:
  - project CRUD
  - project presets and render presets
  - job draft import/list/get/update/validate
  - single render start and run summary
  - batch inspect/start/status
- active render runs are surfaced in outputs/history without waiting for fully materialized artifact directories
- single render workflow has truthful preflight, run start, and run-state visibility
- batch backend baseline exists with successful multi-job execution

## Engineering Metrics You Can Publish If You Can Defend Them

Use only metrics you can verify in an interview.

Examples of safe engineering-style metrics:
- successful batch run count
- average time to produce one output
- measured speedup vs serial batch duration sum
- reduction in manual production steps
- number of reusable project presets

## Metrics Template

Replace with real values before publishing:

- `Time saved per video`: `[replace]`
- `Batch throughput improvement`: `[replace]`
- `Single-run success rate in internal smoke/demo runs`: `[replace]`
- `Average operator steps reduced`: `[replace]`
- `Any business outcome you can prove`: `[replace]`

## What Not To Claim

Do not publish claims like these unless you have direct evidence:
- user growth numbers
- revenue impact
- channel view counts
- conversion impact
- accuracy percentages you did not formally measure

## Suggested Evidence Bundle

Before publishing this repo, gather:
- 1 demo video
- 3 to 5 screenshots
- 1 architecture diagram
- 1 short table of validated metrics
- 1 short paragraph describing the operational impact
