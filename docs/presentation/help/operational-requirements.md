# Help — Operational requirements

**Summary:** Defines bounded work, lifecycle, readiness, failure isolation and evidence requirements.

## Limits and performance

These are initial acceptance targets for native help, not measured results. Use a documented test host and corpus. Report warm and cold results apart.

| Measure | Initial limit or target |
|---|---|
| Corpus | At least 10,000 topic variants across 100 sources; default maximum 50,000 variants |
| Topic body | 256 KiB UTF-8; reject larger topics rather than truncate instructions |
| Metadata and assets | 32 KiB metadata per topic; 10 MiB per local asset, 1 GiB total source assets per build |
| Search | 256 Unicode code points per query, 20 results by default, 100 maximum per page |
| Resolution | 8 fallback links, 32 related links per topic |
| Native latency | Warm p95 context resolution at most 100 ms and selected full-text search at most 250 ms, including the selected Search provider's execution, excluding external network and browser rendering |
| Presentation | Warm p95 visible native result at most 500 ms on the reference host and browser |
| Build | At most 60 seconds added processing for 10,000 variants, excluding dependency install and media transfer; at most 1 GiB additional peak memory |
| Runtime | At most 256 MiB additional memory for reference corpus; 32 concurrent queries per instance by default |
| Provider reads | Default deadline 2 seconds; total request deadline 5 seconds, including optional providers |

Publish limits and bounded host settings in the contract. Reject bad limits and excess input. Do not cut off instructions to meet a limit. Record hardware, corpus size, concurrent requests and how results were measured. A change to a target needs owner approval and evidence. Limit request rates and cancel work; do not let queues grow without bounds.

## Readiness and recovery

| State | Meaning |
|---|---|
| Disabled | Help is not selected. |
| Available | All selected required functions work. |
| Degraded | An optional provider or selected full-text feature fails; unaffected lookup and browse remain available. |
| Unavailable | The native corpus or a required trust check cannot be used. |

Show status for each function. Do not mark a missing required provider as healthy. Refuse protected requests when a required check fails, even if public help still works.

Help must not disrupt the task. A slow or failed provider gives a clear unavailable state. Cancel old work and ignore late replies. A missing topic leaves the source screen and its normal guidance intact. A search fault leaves browse and exact lookup working. A missing theme stops the GUI, not the core.

On startup, validate the selected settings, bindings, release and corpus before activation. Initialise only selected features. A failed required check blocks the affected operation; optional failures leave independent functions usable. On replacement activate the matching corpus as a whole. Rebuild from authoritative resources after failure and apply current suppression and access checks before restoring reads. Do not restore stale protected content. Keep per-instance work and memory within the declared limits; do not require distributed shared state. Horizontal instances use the same selected build and trusted policy. No cross-instance reading history or cached grants.

On shutdown, refuse new work, cancel outstanding reads and provider calls within declared deadlines, release readers, view registrations, streams and bounded caches, and drop late replies. Never claim a source action succeeded. No durable Help data needs restart replay or backup restoration. Provider recovery and authoritative publication remain with their owners.

## Diagnostics and reporting

Send safe, bounded codes, provider state and correlation to Logging when selected. A log failure cannot change a valid lookup. Use Logging's record severity levels below. These differ from Error Normalisation severity.

| Level | Use |
|---|---|
| debug | Routine technical detail |
| info | Corpus goes live or recovers |
| warn | Optional gaps or degraded providers |
| error | Bad required files, failed work or missing required providers |
| fatal | Confirmed severe security or availability incident only |

Limit repeated reports. Do not log normal no-match queries, raw queries or protected keys. Use Clock's public time contract when time is needed. Distinguish qualified time from missing time. Reporting may receive scoped total quality counts, not a personal click trail.

Help has no durable map commands, outbox or publication events. Do not copy Publisher's audit records. Use events or scheduled checks only for a justified provider link. Always trust current source reads over change notices.
Prevent recursive diagnostic submission or normalisation through a failed dependency. Keep required accountable evidence separate from Logging or Reporting results; [security](security.md#privacy-and-evidence) owns mandatory evidence and access rules. Report missing provider coverage truthfully.
