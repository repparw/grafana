# Fleet coredump alert

Grafana Cloud owns `fleet_cloud_coredump`. Git Sync covers only dashboards.
The following definition was read back on 2026-12-25.

## Signal

In **Fleet Cloud Pilot** / `fleet-cloud-pilot`, query A runs against
`grafanacloud-logs` as an instant query.

```logql
sum by (host) (count_over_time({source="journald",identifier=~"systemd-coredump|[(]coredump-worker[)]",level="crit"} |~ "^Process [0-9]+ [(]" !~ "^Process [0-9]+ [(]wine64-preloade" [15m]))
or (sum by (host) (count_over_time({source="journald",identifier=~"systemd-coredump|[(]coredump-worker[)]",level="crit"} |~ "^Process [0-9]+ [(]" !~ "^Process [0-9]+ [(]wine64-preloade" [1h])) * 0)
```

Both journal identifiers matter. Alpha and Pi sent `(coredump-worker)`
in the last day. Match the process header to exclude the truncated Wine
preloader name without filtering unrelated stack frames.

- Condition B is `$A > 0`, with no pending period. The rule keeps the last
  state on errors and missing data. The one-hour branch supplies a zero
  after a quiet 15 minutes so an incident can resolve.
- One firing instance can cover several crashes on a host. Its fingerprint
  and start time identify the incident. Neither identifies a collector event.

## Routing and cutover

The enabled rule carries `severity=warning`, `service=systemd-coredump` and
`agent_triage=true`. For `alpha|pi|epsilon`, the **Hermes triage** webhook
sends firing and resolved events to Epsilon. This policy continues matching.
The rule lacks `pilot=grafana-cloud`, so it currently bypasses Discord.
The separate failed-unit and deployment-pause Hermes rules are paused.

After approval, use **one** notification path. Preview the policy with the
current labels, then with `agent_triage` replaced by `pilot=grafana-cloud`.
Expect only **Grafana Cloud Alerts** (Discord) for the latter. Verify the
notification volume is acceptable before switching. Keep the separate
Hermes policy unchanged for unrelated alerts.

Before retiring the old path, reconcile the last collector run, Alpha's
outbox and seen IDs, Epsilon receipts, inbox, rejected events, gate dispatches
and final delivery outcomes. Hold removal on any mismatch or in-flight work.
Keep the receiver available through the last resolution. Preserve receipts
and cursors for rollback. Restore the original labels together if routing
fails. [Nix #885](https://github.com/repparw/nix/pull/885) and
[Hermes #3](https://github.com/repparw/hermes-config/pull/3) are proposals.
