# Monitoring

[`ferry.rules`](ferry.rules) is the one source of Ferry's Prometheus alert rules.
Each deployer ships a copy, and `make rules` writes them:

| deployer | copy | how it is loaded |
|---|---|---|
| kolla-ansible | `kolla-ansible/ansible/roles/ferry/files/prometheus/ferry.rules` | with `ferry_prometheus_integration: true`, into kolla's Prometheus on the next `kolla-ansible reconfigure -t prometheus` |
| Helm | `helm/ferry/files/ferry.rules` | as a `PrometheusRule` for the Prometheus Operator |
| Juju | `juju/ferry/src/prometheus_alert_rules/ferry.rules` | through COS, over the `metrics-endpoint` relation |

CI fails if a copy differs from the source.

## Alerts

| alert | severity | fires when |
|---|---|---|
| `FerryTargetDown` | warning | a manager, mover or agent has not answered on its admin port for 10 minutes |
| `FerryNoMoverAlive` | critical | no mover has checked in for 10 minutes, so nothing is being backed up |
| `FerryDispatchPaused` | warning | backup dispatch has been paused for 30 minutes; the labels name the watch holding it and why. `source="pools"` holds only the work touching the pools Ceph flags near full, which the manager's `dispatch_reason` on `/readyz` lists |
| `FerryRepositoryDown` | critical | a repository has failed its health probe for 10 minutes |
| `FerryJobDeadLettered` | warning | jobs gave up in the last day; the labels give the kind and the error code |
| `FerryBucketRemovalGivenUp` | warning | a failed bucket restore still holds a bucket whose removal job gave up |
| `FerryPlanOverdue` | warning | a plan has resources past their cadence for 30 minutes |
| `FerryPlanUnsatisfied` | warning | a project has plans whose policy cannot be met, for an hour |
| `FerryCopyRouteHeld` | warning | for 30 minutes, no backup in a dedup domain has been copied from one repository to its copy tier, because the destination does not hold the domain's key |
| `FerryGCDegraded` | warning | a repository's sweep cannot enumerate every live backup, so it reclaims nothing |
| `FerryGCStale` | warning | a repository has not completed a sweep in three days |
| `FerryTenantUsageStale` | warning | sweeps keep finishing, but the repository's oldest tenant usage row is more than 12 hours behind the last one, so usage and quotas read old numbers |
| `FerryGuestStuckFrozen` | critical | a guest is still frozen past its deadline |
| `FerryThawFailed` | critical | a guest thaw failed |
| `FerryQuiesceBreakerOpen` | warning | an agent has stopped freezing a guest for 10 minutes, so its backups are crash-consistent |
| `FerryFreezeWindowTrending` | warning | a guest's freeze windows over 30 days reached `compute.max_freeze` or are trending into it within ten runs; the manager log names the guest |
| `FerryBackupMissingImageProperties` | warning | in the last day a server was backed up whose image is gone and whose image settings no earlier backup or restore holds; the manager log names the server |
| `FerryMissedTicks` | warning | scheduled backups were missed in the last hour |
| `FerryLoopErrors` | warning | a manager loop failed more than five times in 15 minutes |
| `FerryMoverCannotReachRepository` | warning | movers returned more than two jobs in an hour because they could not reach a repository |
| `FerryReferencedObjectMissing` | critical | a repository is missing an object a backup references |

[The kolla-ansible guide](../docs/kolla-ansible.md#when-ferryreferencedobjectmissing-fires)
has the runbook for `FerryReferencedObjectMissing`.

### When FerryQuiesceBreakerOpen fires

The agent on that compute node has seen a guest fail to freeze safely: a slow
freeze call, a freeze that timed out, or a thaw that failed. It no longer
freezes that guest, and the guest's backups go on, crash-consistent, with
`quiesce_breaker_open` as their downgrade reason. The agent's `GET /v1/breakers`
names the guest and the cause. After a cooldown the agent tries one freeze; if
the guest freezes cleanly, the breaker closes on its own, and each failed try
doubles the cooldown. Fix what the cause points at, usually the guest's
qemu-guest-agent or heavy I/O at backup time, and let the next try close it.

### When FerryCopyRouteHeld fires

Every object key in a dedup domain is derived from that domain's key, so a
copy written under another key would be unreadable at the destination. The
manager does not emit those copies, and the backups wait on the source alone.
`ferry_coverage_points_awaiting_copy` shows how many backups are waiting. Run
`ferry key list --repository <id>` against both repositories in the alert's
labels and compare the domain's fingerprint. If the destination does not list
the domain, export the key from the source with `ferry key export` and load it
with `ferry key import`. The next copy pass then sends the waiting backups and
logs that the copy tier can read its dedup domain now. If the destination lists
the domain under a different fingerprint, no import can fix it, because a
domain holds one key for life. Point the policy's copy tier at another
repository instead.

## Tests

[`ferry.rules.test.yml`](ferry.rules.test.yml) holds unit tests for the rules,
run by `promtool test rules` in CI and by `make test-rules`. A change to a rule
comes with a test that fails without it.
