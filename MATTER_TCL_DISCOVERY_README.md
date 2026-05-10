# matter-tcl-discovery (placeholder)

Branch reserved for the upcoming PR to `home-assistant/core` adding TCL Matter dehumidifier discovery schemas to the built-in Matter integration.

**This branch is intentionally a no-op against `dev` right now** — the actual diff cannot be filed until two upstream blockers clear:

1. [matter-js/matterjs-server PR #630](https://github.com/matter-js/matterjs-server/pull/630) — adds the `TclDehumidifierCluster` (`0x1334FC03`) decoder. **OPEN.**
2. A `matter-python-client` release that re-exports `TclDehumidifierCluster` from `matter_server.common.custom_clusters` (auto-generated when #630 merges + Python build runs).

Until then, importing the cluster class would fail HA core CI.

## Implementation plan

The full PR plan, including the new `humidifier.py` platform handler, all discovery schema additions, translation strings, and test fixture requirements, is committed to the consumer integration's repo:

> **[iamadamreed/ha-tcl-matter — MAINLINE_PR_PLAN.md](https://github.com/iamadamreed/ha-tcl-matter/blob/main/MAINLINE_PR_PLAN.md)**

That document is intentionally executable: someone (us, or any community member who wants to pick this up the moment the blockers clear) can follow it step-by-step to produce a mergeable diff.

## Live-now alternative

Until mainline lands, [`iamadamreed/ha-tcl-matter`](https://github.com/iamadamreed/ha-tcl-matter) is a HACS custom integration that delivers the same end-user experience using the patched matter-server addon at [`iamadamreed/addons`](https://github.com/iamadamreed/addons).
