# Changelog

What changed for operators in each release of the deployment manifests. Tags
match Ferry releases, and each release pins the images of the same version.

## [0.18.7] - 2026-12-25

A Ceph cluster that only rebalances no longer stops backups; they run at half
the per-pool concurrency instead. Restored disks are kept when their server
cannot be rebuilt, and every restore path gives a volume its image settings.

### Upgrade notes

- No migration and no configuration key. 0.18.7 rolls back to any 0.18
  release; under kolla-ansible roll back with that release's own role.
- New gauge `ferry_manager_dispatch_halved`, 1 while the per-pool caps are
  halved for a rebalance. No alert rule changed.
- `protected_bytes` and `provisioned_bytes` in `GET /v1/usage` now count each
  resource once, by its newest backup, so both fall for a project that keeps
  more than one backup of a server. `stored_bytes` is unchanged.
- To a repository on plain http, movers now sign each write's SHA-256 instead
  of streaming it. During the upgrade a write refused to a mover not yet
  upgraded waits for one that is, without using up the job's attempts.
- Deploy managers before movers and agents, as with every release.

### Added

- Job events `deferred_version_skew` and `image_left_behind`.

### Changed

- Misplaced objects and backfilling, remapped or recovering placement groups
  with no copy missing no longer hold dispatch. Work reading a Ceph pool runs
  at half that pool's cap, at least one, until the cluster has stayed clean for
  `limits.resume_after`. `pause_when_degraded: false` turns the halving off
  with the holds.
- Degraded or undersized placement groups hold dispatch once they have lasted a
  minute instead of at once, because every change of the OSD map leaves some
  short of a copy for seconds. The caps are halved during that minute.
- The cluster hold now also covers an OSD down while still in (`OSD_DOWN`; one
  marked out holds nothing) and unfound objects at once, inactive placement
  groups (`PG_AVAILABILITY`) once they have lasted a minute, and `SLOW_OPS`
  once it has lasted `limits.resume_after` without a break. These held before
  only when Ceph also reported HEALTH_ERR. A backfill blocked by full OSDs held
  already.
- `ferry_manager_dispatch_pause_cause` no longer reports the cause
  `backfilling`.
- A repository with a recovery binding and no vault of this cloud writing into
  it is not swept here: its origin sweeps it. `repository usage show` says
  "origin-owned, swept by its origin", and the gc gauges publish nothing for it.
- `repository usage show` always says whether sweeps are degraded.
- A verify claimed in the same poll as a backup the load budget refused is
  released with it, so it does not take the slot that backup needs.
- What a tenant reads on a job says that it finished and names the vault; the
  settle time and the object lock walk are operator events now.

### Fixed

- A restore that wrote its disks but could not rebuild the server said the
  disks were in place, and minutes later the cleanup of failed restores deleted
  them. They are kept.
- A finished restore kept its temporary metadata image for ever when the image
  service refused one delete. It is tried again, twelve times at most.
- The cleanup of a failed restore lost count of its attempts and never gave up.
- `networks` of a restore accepted a name only, though the API reference says name
  or id. An id was refused as a network that no longer exists.
- `restore create --wait`, in `ferry` and in the OpenStack client, stopped at the
  data copy and exited 0 even when the server was then not rebuilt. It waits for
  the restore and exits 1.
- A volume's image settings were restored only by an ordinary restore. Instant
  restore, standby promote, warm and hot recover and the hot test now set them
  too, so a server booted from a volume keeps its firmware and disk bus.
- An import from a repository with Object Lock took the origin's retain-until
  as its expiry, and once that passed this cloud's expiry worker deleted the
  origin's backup record and manifests. Imported backups are never expired
  here; only their origin expires them.
- An imported backup whose origin expired it stayed restorable here. The
  catalogue pass now marks it deleted, marks none when every import of a
  binding is missing at once (a wrong or emptied bucket), and returns a row to
  committed if its record answers again.
- A sweep that meets a backup record sealed under another cloud's key fails
  at once as `backup_record_unauthenticated` instead of retrying eight times.
- A Ceph gateway that checks S3 keys through Keystone could refuse every write
  over plain http with AccessDenied while it served reads.
- Movers claiming at the same moment deadlocked on MariaDB.
- A plan's oldest restorable backup, as a tenant reads it, could be one past
  its expiry that only its object lock still holds.
- The 0.18.5 entry below was dated 2026-12-04; it was released on 2026-12-03.

## [0.18.6] - 2026-12-24

A server backed up after its image was deleted is restored with that image's
settings again: guest agent channel, firmware, disk bus and machine type.

### Upgrade notes

- No migration and no configuration key. 0.18.6 rolls back to any 0.18
  release.
- One new alert rule, `FerryBackupMissingImageProperties` (warning). Prometheus
  needs the new rule file: under kolla-ansible reconfigure Prometheus, with
  Helm and Juju the upgrade brings it. It fires for servers whose settings
  nothing recorded; `docs/kolla-install.md` says what to do about them.
- New counter `ferry_manager_image_properties_total`, by where the settings of
  each backed-up server came from.
- Only the manager and the CLI changed. Every service restarts on the new
  images all the same; deploy managers before movers and agents, as with every
  release.

### Added

- `GET /v1/restores/estimate` and `ferry restore estimate` warn when a backup
  has no image settings, or only the guest agent.
- Job events `image_properties_missing`, `image_properties_partial`,
  `image_properties_recovered` and `image_properties_dropped`.

### Fixed

- A backup taken after its server's image was deleted was recorded without the
  image's settings and nothing said so. They now come from another backup of
  the same server and image, from the restore that built the server,
  or, for the guest agent alone, from a filesystem freeze.
- Restoring a backup an earlier release took without them recovers them the
  same way. The backup's record is not rewritten.
- An image service that did not answer was read as a deleted image. It is now
  asked again for up to 24 hours.
- A recovered setting that the image service refuses is left out of the restore
  instead of failing it.

## [0.18.5] - 2026-12-03

Restored and recovered resources are labelled `backup` instead of `ferry`, and
kolla-ansible runs a Docker health check on every Ferry container.

### Upgrade notes

- No migration and no API change. 0.18.5 can roll back to any 0.18 release.
- kolla-ansible: every Ferry container gets a Docker health check that follows
  `enable_container_healthchecks`. To roll back, deploy the older release with
  its own role, or set `ferry_enable_healthchecks: false` first: an older image
  has no `healthcheck` subcommand, so its containers would report unhealthy.
- No alert rule and no configuration key changed, so Prometheus needs no
  reconfigure and no values file needs editing.
- Every service restarts on the new images. Deploy when no job is claimed or
  running, managers before movers and agents, as with every release.

### Changed

- Volume metadata written by a restore is `backup_restore_id`,
  `backup_point_id` and `backup_source_resource_id`; restore images carry
  `backup_restore_id`, `backup_restore_point`, `backup_source_image` and
  `backup_note`; an unnamed volume restore is `backup-restore-<backup id>`, a
  restored server is tagged `backup-restore-id-<restore id>`, and DR test
  networks, security groups, ports, probes and clone transfers are `backup-…`.
  Every reader accepts the `ferry_` and `ferry-` forms as well, so work started
  on an earlier release completes. Update any script that filters on the old
  keys or names.
- A guest is at freeze `warn` only while a freeze in the last week exceeded the
  alert threshold, not for the whole 30 days the trend covers, and a restarted
  manager does not log again the warns it had logged. `critical` is unchanged.
- `ferry plan set --resource` replaces a plan's resources and
  `ferry plan unset --resource` empties them, in the Go CLI and the OpenStack
  plugin.
- `GET /v1/backups` documents newest first as its default order.

### Fixed

- Restoring a volume that an earlier restore created kept that restore's
  `ferry_` keys beside the new ones. Both forms are now dropped before the new
  restore writes its own.
- A restore refused with `mapping_unresolved` named
  `POST /v1/recovery-bindings/{id}/dry-run`, which no longer exists. It names
  `POST /v1/recovery-bindings?dry_run=true`.

## [0.18.4] - 2026-11-30

A tenant's manual backup no longer waits behind the night's verifies, and a
backup whose workload is deleted while it waits fails at once instead of
retrying a deletion.

### Upgrade notes

- No migration. The schema stays at 66, and 0.18.4 can roll back to any 0.18
  release.
- No alert rule and no configuration key changed, so Prometheus needs no
  reconfigure and no values file needs editing.
- kolla-ansible: `kolla-ansible upgrade` now stops every manager before the
  first one starts on the new image. Tenant API calls fail until the first
  manager is back. A migration never meets a manager of the release before.
  `deploy` and `reconfigure` still restart the managers one at a time.
- Every service restarts on the new images. Deploy when no job is claimed or
  running, managers before movers and agents, as with every release.
- Juju: refresh `ferry-compute` with its own `compute-image` archive right after
  `ferry`, as for 0.18.3.

### Changed

- A verify is claimed only once no other job is waiting for the mover slot.
  Backups, restores and the rest are claimed oldest first, as before, and
  verifies take whatever slots are left.
- A backup whose instance or volume no longer exists fails `resource_gone` on
  its first attempt. Nova or Cinder must answer 404 for the workload itself. A
  404 for one attached volume of an instance that still exists is still
  retried, so a stale attachment never retires a live instance. A plan's
  workload that fails this way on two consecutive runs is retired from the plan,
  as the design always meant.
- When the pool flags cannot be read, the cluster-wide near-full hold says so:
  its reason, in `/readyz` `dispatch_reason` and the pause line, ends with
  `the whole cluster is held because the pool flags could not be read` and the
  error.

### Fixed

- The freeze-trend warning, `a guest's freeze windows are long or trending
  toward the watchdog deadline`, logged the guest's assessment under a second
  `level` key. A JSON log pipeline read it as the line's severity, so
  `critical` or `warn` replaced `WARN`. The assessment is now `freeze_level`.
  Update any saved search that filtered on the old key.

## [0.18.3] - 2026-11-29

A near-full Ceph cluster now holds only the work touching the pools Ceph flags
near full. One near-full OSD no longer holds the backups of disks whose pools
have room to spare.

### Upgrade notes

- No migration. The schema stays at 66, and 0.18.3 can roll back to 0.18.2,
  0.18.1 or 0.18.0.
- Pool scope is the default. To keep 0.18.2's cluster-wide hold, set
  `limits.near_full_scope: cluster` (kolla `ferry_near_full_scope: cluster`,
  Helm `limits.nearFullScope: cluster`). The Juju charm has no option for it
  and runs with pool scope.
- Set it to `cluster` when an S3 repository reaches this cluster's object
  gateway by a name other than `objects.endpoint`. The manager matches an S3
  repository to the gateway's data pools by that host name, and a repository it
  cannot match is not held.
- The manager's cephx user must be able to run `ceph osd pool ls detail`, which
  needs mon read. When it cannot, the hold stays cluster-wide, as on 0.18.2,
  and no line in the log says why. Check it with that command and the
  manager's key before you upgrade.
- Every service restarts on the new images. Deploy when no job is claimed or
  running, managers before movers and agents, as with every release. No alert
  rule changed, so Prometheus needs no reconfigure.
- Juju: refresh `ferry-compute` with its own `compute-image` archive right after
  `ferry`, as for 0.18.2.

### Changed

- When every near-full check Ceph raises is confined to pools (`OSD_NEARFULL`,
  `OSD_BACKFILLFULL`, `POOL_NEARFULL`, `POOL_BACKFILLFULL`, `POOL_FULL`), the
  manager reads the pool flags and holds only:
  - jobs whose work names a flagged pool;
  - backups, chunk writes and tier copies into a repository stored in one: an
    RBD-tier or RADOS repository's own pool, or the gateway's data pools for an
    S3 repository at `objects.endpoint`'s host. That repository's sweeps,
    verifies and restores keep running.
- The hold stays cluster-wide on HEALTH_ERR, on 85% raw usage, on a full OSD,
  on a pool near its quota (`POOL_NEAR_FULL`, for which Ceph flags no pool),
  and when no pool is flagged or the flags cannot be read. Flattens still wait
  for any near-full check.
- The pool hold is a source of its own: `ferry_manager_dispatch_pause_cause`
  and `FerryDispatchPaused` carry `source="pools"`, `/readyz` lists it in
  `dispatch_reason`, and the manager logs
  `pausing dispatch to the pools Ceph flags near full` and
  `resuming dispatch to the pools Ceph flagged near full`. Each pool waits
  `resume_after` before it is let go, so a pool whose OSD wavers across the
  ratio does not flap.
- A pending job held by a flagged pool, or by a repository stored in one, says
  which in its waiting reason.
- Nothing crosses a pool hold. A backup about to miss its RPO still crosses a
  degraded or backfilling cluster when it touches no flagged pool.

## [0.18.2] - 2026-11-29

A Ceph hold whose cause changes while it lasts now follows the cluster. A
backup about to miss its RPO no longer crosses a cluster that has filled, and
does cross once only the degradation is left.

### Upgrade notes

- No migration. The schema stays at 66, and 0.18.2 can roll back to 0.18.1 or
  0.18.0.
- Take this release over 0.18.1. On 0.18.1, a hold that began degraded kept
  letting backups through after the cluster also became near full.
- Every service restarts on the new images. Deploy when no job is claimed or
  running, managers before movers and agents, as with every release. No alert
  rule changed, so Prometheus needs no reconfigure.
- Juju: refresh `ferry-compute` with its own `compute-image` archive right after
  `ferry`, as for 0.18.1.

### Changed

- When a held cluster's cause changes, the manager logs
  `dispatch stays paused for another cause` with the new reason and the one it
  replaced, records a dispatch transition, and moves
  `ferry_manager_dispatch_pause_cause` to the new cause.

### Fixed

- A cluster hold kept the cause it began with for as long as it lasted. One
  that began degraded let backups about to miss their RPO through after the
  cluster also became near full, adding snapshots to a cluster with no space
  for them. One that began near full stayed shut once only the degradation was
  left. Every probe's cause now replaces the stored one.
- `POOL_NEARFULL`, Ceph's check for a pool whose OSDs are near full, now counts
  as near full, as `POOL_NEAR_FULL`, the check for a pool near its quota,
  already did. It always comes with `OSD_NEARFULL`, which was already read, so
  no hold was missed.

## [0.18.1] - 2026-11-27

A frozen guest waits for less of Ferry's own work, a degraded or backfilling
Ceph cluster no longer holds backups past their RPO, and a backup no longer
claims a freeze that never happened.

### Upgrade notes

- No migration. The schema stays at 66, and 0.18.1 can roll back to 0.18.0.
- A degraded or backfilling cluster no longer holds every backup. A plan whose
  oldest resource has gone halfway from its cadence to overdue (30 hours for a
  daily plan) dispatches through the hold, one backup per pool by default. To
  hold every backup as before, set `ferry_hold_passage_per_pool: 0` on
  kolla-ansible, `limits.holdPassagePerPool: 0` on Helm, or
  `limits.hold_passage_per_pool: 0` in the manager config. The Juju charm does
  not set it, so the default of 1 applies there.
- Three alerts are new: `FerryQuiesceBreakerOpen`, `FerryFreezeWindowTrending`
  and `FerryCopyRouteHeld`. On kolla-ansible, run
  `kolla-ansible reconfigure -t prometheus` after the upgrade. The monitoring
  README has a runbook for each. `FerryCopyRouteHeld` fires on the first day for
  any copy tier whose destination does not hold its dedup domain's key, which
  0.18.0 only logged.
- Every service restarts on the new images. Deploy when no job is claimed or
  running, managers before movers and agents, as with every release.
- Juju: refresh `ferry-compute` with its own `compute-image` archive right after
  `ferry`. It runs the version `ferry` names and stays blocked on its old archive
  until then.

### Added

- `FerryQuiesceBreakerOpen` (warning): a compute agent's quiesce breaker has
  been open for 10 minutes, so that guest is backed up crash-consistent.
- `FerryFreezeWindowTrending` (warning): for 15 minutes, a guest's freeze
  windows have reached `compute.max_freeze` or are trending into it. The manager
  assesses every guest frozen in the last 30 days, needs four runs for a trend,
  and logs a guest whose level changes. New metrics
  `ferry_manager_freeze_guests{level}` and `ferry_manager_freeze_runs_to_timeout`.
- `FerryCopyRouteHeld` (warning): for 30 minutes, no backup in a dedup domain is
  copied from one repository to another because the destination does not hold
  the domain's key. New gauge
  `ferry_manager_copy_routes_held{from_repository_id,to_repository_id,domain}`.
- `ferry_manager_snapshot_set_seconds{images}`: the time to snapshot a
  consistency set, by its number of images.
- `ferry_mover_s3_requests_total` and `ferry_manager_s3_requests_total`
  `{repository,operation,code}`, `_s3_request_seconds{repository,operation}`
  and `_s3_bytes_read_total{repository}`: every S3 request a repository sends,
  retries included.
- Mover `gc_delete_parallelism` (`FERRY_MOVER_GC_DELETE_PARALLELISM`): how many
  keys a sweep checks at once before deleting from a locked bucket. The default
  stays 16.
- Manager `limits.hold_passage_per_pool` (kolla-ansible
  `ferry_hold_passage_per_pool`, Helm `limits.holdPassagePerPool`), default 1,
  and the `dispatched_through_hold` event.

### Changed

- A consistency set's images are opened before the freeze and closed after the
  thaw, and their snapshots run in parallel, so a guest is frozen for less of
  Ferry's own work.
- A degraded or backfilling hold lets a backup about to miss its RPO through.
  Near full, full and HEALTH_ERR still stop every backup, and
  `ferry_manager_dispatch_pause_cause` names the hardest cause when several
  apply.
- A copy route held by a missing key logs one warning when it starts holding and
  one line when it clears, instead of a warning for every held backup on every
  pass. A route no claimed backup has shown for six hours is forgotten.
- kolla-ansible: a `ferry-compute` host with no facts is left out of the
  managers' host map, the new agent keys and certificates and Ferry's
  Prometheus targets, and the run lists it, instead of failing the deploy.
  kolla's own `prometheus.yml.j2` still fails on that host.

### Fixed

- A retry no longer reuses a snapshot set that no attempt recorded. Such a
  backup claimed filesystem consistency with a 0 ms freeze for a guest that was
  never frozen. The set is now retaken, and the retry records what it achieved.
- A snapshot set taken for a mover that stopped waiting on its claim is still
  recorded, so the retry reuses it without freezing the guest again.
- A claim stops building work orders after 15 seconds, half the mover's default
  request timeout, and releases the rest without spending an attempt. A claim
  that built past the timeout left every job in it waiting out its lease. The
  manager logs `a claim spent its build budget preparing work orders` when it
  stops.
- The repair sweep no longer rewrites a backup record its commit is still
  writing, which logged a warning and left an extra object version on a locked
  repository.

## [0.18.0] - 2026-11-12

Every word that only Ferry used is renamed to a plain one, the same in the API,
the error catalogue, the `ferry` CLI, the OpenStack client plugin, the console
and the database. No old name is kept as an alias. Read the upgrade notes before
deploying.

### Upgrade notes

- This release breaks every API client, the `ferry` CLI and the OpenStack client
  plugin. An old path answers 404, and an old field in a request body or an old
  query parameter answers 400. Move every cloud management or billing
  platform that calls the API to the new names in the same maintenance window,
  and upgrade both CLIs with the managers.
- `POST /v1/policies/{id}/assign?remove=true` answers 400. Send the same body to
  `POST /v1/policies/{id}/unassign` instead.
- `?scope=tenant` answers 400 on every route. Send `?view=tenant` instead.
- The manager migrates the schema to 66 on start. Migrations 0064, 0065 and
  0066 rename tables, columns and indexes, and rewrite the stored states, codes,
  run steps and audit entries, on MariaDB and MySQL 8 alike. Changing their
  enums rebuilds the `jobs` and `backups` tables, so a manager with a long job
  history is slower to start.
- There is no down migration. Take a dump of Ferry's database before the
  upgrade. Rolling back means stopping every manager, restoring the dump and
  deploying the 0.17.2 images, and loses whatever was written after the dump.
- A 0.17 manager cannot read the renamed tables, so stop every manager before
  the first 0.18 one starts: `kolla-ansible upgrade` rather than `deploy`, the
  manager Deployment scaled to zero before `helm upgrade`, the manager units
  stopped first on Juju. Upgrade with no job claimed or running and no DR run in
  progress. Managers go before movers and agents, as with every release.
- Group documents and handover records move to `schema_version` 2. A 0.18.0
  region refuses version 1 with a message naming the group, and a 0.17 region
  cannot read version 2. Upgrade both regions of a protection group in the same
  window, after every DR run has finished: a release record written before the
  upgrade is refused after it.
- A custom `policy.yaml` must use the new rule names. A rule under an old name
  is loaded but never asked for, so the default applies. `point:list`,
  `point:create`, `point:delete`, `point:undelete`, `point:verify`,
  `point:metrics` and `point:metrics:admin` become `backup:list`,
  `backup:create`, `backup:delete`, `backup:undelete`, `backup:verify`,
  `backup:metrics` and `backup:metrics:admin`. `project:offboard` becomes
  `project:purge`, `dr:arm` becomes `dr:delegation`, `dr:retire` becomes
  `dr:cleanup` and `bubble_policy:write` becomes `test_profile:write`.
- The alert rules changed: `FerryJobDeadLettered` leaves out
  `disk_not_in_backup`, which was `disk_not_in_point`. On kolla-ansible, run
  `kolla-ansible reconfigure -t prometheus` after the upgrade. Metric and alert
  names stay, but label values taken from a renamed value follow it: the
  `error_code` of `ferry_manager_jobs_dead_lettered`,
  `ferry_manager_missed_ticks_total{reason="policy_blocked"}` and
  `ferry_manager_production_snapshots_released_total{reason="backup_missing"}`.
- No kolla-ansible, Helm or Juju variable, manager or mover configuration key,
  or image name changes. The `ferry` CLI's own key `output` becomes `format`,
  and `FERRY_OUTPUT` becomes `FERRY_FORMAT`.

### Changed

- API paths: `/v1/points` to `/v1/backups` (with `/metrics`, `/verify` and
  `/undelete`), `/v1/points/{id}/document` to `/v1/backups/{id}/record`,
  `/v1/plans/{id}/refusals` to `/v1/plans/{id}/exceptions`,
  `/v1/plans/{id}/missed-ticks` to `/v1/plans/{id}/missed-backups`,
  `/v1/projects/{id}/offboard` to `/v1/projects/{id}/purge`,
  `/v1/bubble-policies` to `/v1/test-profiles`, `/v1/recovery-profiles` to
  `/v1/mapping-profiles`, `/v1/protection-groups/{id}/arm` to
  `/v1/protection-groups/{id}/delegation`, `/v1/protection-groups/{id}/retire`
  to `/v1/protection-groups/{id}/cleanup`, `/v1/flr-sessions` to
  `/v1/file-sessions`, `/v1/repositories/health` to `/v1/repository-health`, and
  `POST /v1/recovery-bindings/{id}/dry-run` to
  `POST /v1/recovery-bindings?dry_run=true`.
- Backup fields: `point_id` to `backup_id` everywhere, filters included,
  `points` to `backups`, `point_count` to `backup_count`, `point_key` to
  `backup_key`, `point_created_at` to `backup_created_at`, `points_seen` to
  `backups_seen`, `tier_state` to `copies`, `erases_at` to `purge_after`,
  `erased_by` to `purged_by`, `coverage.statement` to `coverage.summary`,
  `oldest_restorable_point` to `oldest_restorable_backup`, `points_downgraded`
  to `backups_downgraded`.
- Coverage fields: `points_awaiting_copy` to `backups_awaiting_copy`,
  `points_not_immutably_protected` to `backups_not_immutably_protected`,
  `orphaned_points` to `orphaned_backups`, `point_objects_owed` to
  `backup_objects_pending` (with `owed_since` to `pending_since`),
  `plans_unsatisfied` to `plans_blocked`, `missed_ticks` to `missed_backups`,
  `leaves_on` to `leaves_at`.
- Plan, policy and resource fields: `refusals` to `exceptions`, `refusal` to
  `exception`, `unsatisfied` to `blockers` (also in the problem body), `holes`
  to `unenumerated_disks`, `sentence` to `summary` (also on vaults and quotas),
  `keep.anchors` to `keep.calendar`, `recovery.rung` to `recovery.tier`,
  `applied.rearmed` to `applied.renewed`, `applied.unshortenable` to
  `applied.locked_backup_ids`, and in a retention simulation `shortens` (true or
  false) to `shortened_count` (a number) and `was` to `previous_expires_at`.
- Quota, repository, restore and usage fields: `admission.open` to `can_add`,
  `admission.dimension` to `blocked_by`, `deletable_points` to
  `deletable_backups`, `locked_points` to `locked_backups`,
  `sum_tenant_referenced` to `tenant_referenced_bytes`,
  `verified_coverage_pct_30d` to `verified_coverage_percent`, `held_release` to
  `pending_release`, `beyond_ceiling` to `above_maximum`, `elevated` to
  `cross_project`, an estimate's `basis` to `method`, `live_as_of` to
  `measured_at`, and the capabilities' `dr` and `dr_reason` to
  `disaster_recovery` and `disaster_recovery_reason`.
- Recovery binding fields: `points_adopted` to `backups_imported`,
  `last_adopted_at` to `last_imported_at`. A dry run's `profile` (a stored
  profile) becomes `mapping_profile`, and its inline `mapping_profile` becomes
  `inline_mapping_profile`. Its reply's `binding_id` becomes `dry_run` and
  `refusal` becomes `reason`, and a resolution's `profile_id` becomes
  `mapping_profile_id`.
- Disaster recovery fields: `custody` to `workload`, `custody_epoch` to
  `epoch`, `rung` to `tier`, `bubble_policy_id` to `test_profile_id`,
  `bubble_policy` to `test_profile`, a group's `armed` and `armed_until` to
  `delegation` and `delegation_expires_at`, a readiness delegation's `armed` to
  `active`, `materialised_at` to `built_at`, a run resource's `disposition`,
  `ponr_disposition` and `torn_down_at` to `cleanup_action`,
  `ponr_cleanup_action` and `deleted_at`, `held_point_id` to `held_backup_id`,
  `applied_point_id` to `applied_backup_id`, `divergence_point_id` to
  `divergence_backup_id`, `point_at` to `backup_at`, `max_point_age` to
  `max_recovery_point_age`, `skip_divergence_point` to `skip_divergence_backup`,
  and a health check's `expect` to `expected`.
- Values: job states `failed` to `retrying` and `dead_letter` to `error`,
  restore states `failed` and `dead_letter` to `error` (a restore carries its
  job's states), job kind `dr_retire` to `dr_cleanup`, workload `active` to
  `running`, group state `retiring` to `cleaning_up`, run operation `retire` to
  `cleanup`, run phases `materialise` to `build`, `bubble` to `test_network` and
  `retire` to `cleanup` (and the run step keys with them), run member state
  `materialised` to `built`, run resource states `intended` to `planned` and
  `torn_down` to `deleted`, cleanup action `teardown` to `delete`, backup copies
  `hot_only` to `instant` and `cold_only` to `repository`, legal hold scope
  `point` to `backup`, missed backup reason `policy_unsatisfied` to
  `policy_blocked`, and inventory `view=points` to `view=backups`. A job that
  will retry goes back to `pending`, and `GET /v1/jobs?state=retrying` answers
  400.
- Error codes: `point_not_restorable` to `backup_not_restorable`,
  `point_missing` to `backup_missing`, `invalid_point` to `invalid_backup`,
  `held_point_missing` to `held_backup_missing`, `release_point_failed` to
  `release_backup_failed`, `point_doc_too_new` to `backup_record_too_new`,
  `disk_not_in_point` to `disk_not_in_backup`, `custody_not_active` to
  `workload_not_running_here`, `custody_not_standby` to
  `workload_not_standby_here`, `no_newer_custody_elsewhere` to
  `no_newer_recovery_elsewhere`, `rung_not_recoverable_here` to
  `recovery_runs_in_other_region`, `bubble_policy_in_use`,
  `bubble_policy_required`, `bubble_policy_invalid` and
  `bubble_policy_has_no_project` to `test_profile_in_use`,
  `test_profile_required`, `test_profile_invalid` and
  `test_profile_has_no_project`, `bubble_needs_security_groups` to
  `test_needs_security_groups`, `bubble_project_unreachable` to
  `test_project_unreachable`, `nothing_to_retire` to `nothing_to_clean_up`,
  `protection_refused` to `resource_unprotectable`, `shell_disk_missing` to
  `restore_server_disk_missing`, `shell_failed` to
  `restore_server_build_failed` and `shell_stuck` to
  `restore_server_build_timeout`.
- Event codes: `held_capability` to `deferred_capability`, `held_cluster` to
  `deferred_cluster`, `held_load_budget` to `deferred_load` (each with its
  `_detail`), and `handed_back` to `returned`. Stored codes are rewritten, so
  history reads in the new ones.
- Query parameters: `scope=tenant` to `view=tenant`, `point_id` to `backup_id`
  on jobs, restores, estimates and attachments, `unsatisfied=true` to
  `blocked=true` on policies, `with_points` to `with_backups` on plan delete,
  and `hold_scope=point` to `hold_scope=backup`. An old name answers 400, and so
  does a `view` no route has.
- Database tables: `points`, `point_disks` and `point_buckets` to `backups`,
  `backup_disks` and `backup_buckets`, `bubble_policies` to `test_profiles`,
  `plan_refusals` to `plan_exceptions`, `plan_missed_ticks` to
  `plan_missed_backups`, `quota_admissions` to `quota_project_locks`. Columns
  and indexes follow the API's names, and so do a support bundle's data files.
- `ferry` commands: `point` to `backup` (`metrics` to `metrics show`,
  `document` to `record show`), `attach` to `attachment`, every `dr` command
  into `group` (`retire` to `cleanup`, `runs` and `run` to `run list` and
  `run show`, `cancel`, `abort` and `resume` under `run`, `sla`, `readiness` and
  `mirror` to `sla show`, `readiness show` and `mirror list`, `arm` and `disarm`
  to `delegation create` and `delete`, `acknowledge` to
  `split-brain acknowledge`, `failback-bindings` to `failback-binding create`),
  `dr groups` to `repository group list`, `dr bubble-policy` to `test-profile`,
  `recovery-profile` to `mapping-profile`, `recovery-binding dry-run` to
  `recovery-binding create --dry-run`, `plan refusals` to
  `plan exception list`, `plan missed-ticks` to `plan missed-backup list`,
  `plan sla` to `plan sla show`, `repository usage` to
  `repository usage show`, `repository register` to `repository create`,
  `legal-hold place` and `lift` to `create` and `delete`,
  `policy assign --remove` to `policy unassign`,
  `update` to `set` everywhere, `admin key fingerprint` to `key list`,
  `admin key`, `admin quota` and `admin offboard` to `key`, `quota` and
  `project purge`, and `admin support-bundle` to `support-bundle create`.
- `ferry` flags: `-o`/`--output` to `-f`/`--format` (`value` and `csv` added),
  a file's `-f`, `--from-file` and `--out` to `--file`, `--state` to `--status`,
  `--point` to `--backup`, `--rung` to `--recovery-tier`, `--anchors` to
  `--calendar`, `--unsatisfied` to `--blocked`, `--apply-to-existing` to
  `--apply`, `--clear-*` to `unset` with the field's flag,
  `--environment-credentials` to `--ambient-credentials`, `--bubble-policy` to
  `--test-profile`, `--profile` to `--mapping-profile`, `--max-point-age` to
  `--max-recovery-point-age`, `--overwrite-diverged` to `--overwrite`,
  `--override-recovery-readiness` to `--force`, `--skip-divergence-point` to
  `--no-divergence-backup`, `--actions` and `--resources` to `--long`, `--all`
  to `--include-lifted` on legal-hold list and `--unprotectable` on resource
  list, `--with-points` to `--with-backups`, `--project` and `--domain` to
  `--target-project` and `--target-domain` where they name a target,
  `--names-of` to `--names-file`, and comma-joined lists to one value per
  flag, repeated (`--disk`, `--network`, `--security-group`, `--accept-gap` and
  the rest). Table headers are Title Case.
- OpenStack client commands, under `openstack backup`: `point list`, `show`,
  `create`, `delete` and `verify` to `list`, `show`, `create`, `delete` and
  `verify` (so `openstack backup list`), `point metrics show` to `metrics show`,
  `point document show` to `record show`, `bubble policy` to `test profile`,
  `recovery profile` to `mapping profile`, `recovery group list` to
  `repository group list`, `recovery binding dry run` to
  `recovery binding create --dry-run`, `group arm` and `disarm` to
  `group delegation create` and `delete`, `group retire` to `group cleanup`,
  `group failback bindings create` to `group failback binding create`,
  `plan refusal list` to `plan exception list`, `plan missed tick list` to
  `plan missed backup list`, `plan restore` to `plan undelete`, and
  `policy assign --remove` to `policy unassign`.
- OpenStack client options: `--point` to `--backup`, `--state` to `--status`,
  `--scope` to `--view`, `--unsatisfied` to `--blocked`, `--anchor` to
  `--calendar`, `--recovery-rung` to `--recovery-tier`, `--instant-tier` to
  `--instant-repository`, `--not-mandatory` to `--no-mandatory`,
  `--apply-to-existing` to `--apply`, `--label` to `--property`,
  `--bubble-policy` to `--test-profile`, `--profile` and `--profile-file` to
  `--mapping-profile` and `--mapping-profile-file`, `--max-point-age` to
  `--max-recovery-point-age`, `--override-recovery-readiness` to `--force`,
  `--overwrite-diverged` to `--overwrite`, `--skip-divergence-point` to
  `--no-divergence-backup`, the three `--confirm-*` to `--confirm`, `--actions`
  and `--resources` to `--long`, `--environment-credentials` to
  `--ambient-credentials`, `--envelope-file` to `--file`, `--clear-*` and
  `--no-isolation-canary` to `unset`, `--project` and `--domain` to
  `--target-project` and `--target-domain` where they name a target, and
  comma-joined lists to one value per option, repeated. List columns are
  titled in table and csv output.
- The bare `openstack backup` commands are now Ferry's. Very old
  python-openstackclient releases shipped deprecated `openstack backup`
  shortcuts for volume backups, so check that `openstack backup list --help`
  offers `--plan` and `--resource`.
- The console follows the new words: Test profiles, Recovery tier, Resources,
  Unplanned failback and Jobs.
- Catalogue entries, API problem texts, OpenAPI descriptions and both CLIs'
  errors and help state the condition and the next step in one line each. A
  client that matched a problem's `title` or `detail` text must match its
  `code`.
- `member_not_ready` details start with the member's own code, one of thirteen
  now in the catalogue, such as `standby_held` or `member_restore_failed`.
- Backup records already in repositories keep their stored field names and the
  `points/` prefix, so `GET /v1/backups/{id}/record` returns `point_id` and the
  other stored names.

### Added

- `GET /v1/quotas/projects/{id}` reads one project's quota.
- `POST /v1/policies/{id}/unassign`, with the same body as assign.
- A binding dry run needs no binding: `POST /v1/recovery-bindings?dry_run=true`
  takes the create body, writes nothing, and resolves an already bound
  resource's imported backups instead of answering 409.
- `PATCH /v1/plans/{id}` accepts `labels`, which replaces the set (`{}`
  clears it).
- `ferry key list`, `ferry support-bundle show`, `ferry group set`, and `unset`
  for plans, policies, repositories, test profiles and vaults.
  `ferry support-bundle create` answers with the bundle's id at once unless
  `--wait` is given.
- In the OpenStack client, under `openstack backup`: `undelete`, `group set`,
  `plan unset`, `policy unset`, `repository unset`, `test profile unset`,
  `mapping profile show`, `project purge`, `quota show`, `set` and `unset`,
  `support bundle create` and `show`, and `vault create`, `set`, `unset` and
  `delete`. Every option has one line of help, and PyYAML is declared.

### Removed

- The old paths, fields, values, codes, commands and flags listed above, with
  no aliases: the `ferry admin` and `ferry dr` command groups, `-o`/`--output`,
  `?scope=` and `?remove=true`.
- The `mover_api_version_unsupported` error code, which nothing returned.

### Fixed

- The console never showed a legal hold placed on a backup's plan or project,
  because it read the hold's target from fields the API does not send. It reads
  `scope` and `target_id` now.
- An ephemeral disk beside a root read through a compute agent was excluded
  under the root's reason, `local_disk_via_compute`. It now carries
  `local_disk_ephemeral`, and the migration corrects the stored rows.
- Every plan exception carries its disposition, `refused`, `at_cost` or
  `degraded`. Exceptions stored without one become `refused`, and
  `fast_diff_unavailable` and `bucket_versioning_disabled` become `degraded`.
- A mover's progress report that arrives just after its job finished is logged
  at debug. The manager used to log it as a `progress update failed` warning.

## [0.17.2] - 2026-11-10

### Added

- `FerryTenantUsageStale` (warning): a repository keeps completing sweeps but its
  tenant usage has stopped updating, so usage and quotas read old numbers. It
  fires when the last completed sweep is more than 12 hours newer than the oldest
  tenant usage row, for an hour.

### Fixed

- A volume restore of a disk that belongs to an instance, or of a disk the backup
  does not hold, is refused with 422 before a job exists. It used to become a job
  that failed and fired `FerryJobDeadLettered`.
- `FerryJobDeadLettered` no longer fires for `instance_restore_required`,
  `disk_not_in_point` or `no_disks_selected`, which are tenant input errors.
- The streaming sweep fails on a read error instead of marking healthy backups
  broken, counts a backup that names no project, and creates `gc_temp_dir`. It
  stays off by default.

### Changed

- kolla-ansible: the mover config sets `gc_temp_dir` under the mover's volume.

### Upgrade notes

- `FerryTenantUsageStale` fires on any repository whose sweeps exceed
  `gc_index_budget` (1048576 objects by default). Raise the budget in the mover
  config before the upgrade, then run `kolla-ansible reconfigure -t prometheus`
  after it to load the rule.
- kolla-ansible: the mover config changes, so the deploy restarts the movers.
  Deploy when no job is claimed or running.
- No schema change. 0.17.2 can roll back to 0.17.1.

## [0.17.1] - 2026-11-02

### Fixed

- A server booting from a volume that Nova still lists an image for was refused
  partial coverage, for a local root disk it does not have. An attachment on the
  root device now means the server boots from that volume.
- Movers export every `ferry_mover_lock_retentions_total` outcome at zero once a
  job opens the repository, so `FerryReferencedObjectMissing` sees the first miss.
- `ferry admin support-bundle --out` writes into a device or pipe in place and
  keeps a link, instead of replacing it with a file. `--out -` streams the archive
  to standard output, and `--since` accepts whole days.

### Changed

- kolla-ansible: the manager sets `compute.hosts_from_nova`, as the Helm chart and
  the Juju charm already do. A hypervisor outside the `ferry-compute` group is
  dialled at the host_ip Nova reports.

### Upgrade notes

- No schema change. 0.17.1 can roll back to 0.17.0.

## [0.17.0] - 2026-10-15

First public release of the deployment manifests: the kolla-ansible role, the
Helm chart, the Juju charms, the alert rules and the guides.

### Added

- `FerryReferencedObjectMissing` (critical): a repository is missing an object a
  backup point references. It fires on the first missing object, including one
  counted by a series that did not exist an hour earlier. The kolla-ansible guide
  has a runbook for it.
- `monitoring/ferry.rules` is the one source of the alert rules, with promtool unit
  tests. `make rules` writes the copies each deployer ships, and CI fails if they
  differ.
- Support bundles: `ferry admin support-bundle` builds one archive for diagnosing
  a problem, with credentials and tenant data left out. New manager settings
  `support.deadline`, `support.alertmanager_url`, `support.alertmanager_username`
  and `support.alertmanager_password`.

### Upgrade notes

- The manager migrates the schema to 63 on start. Managers roll before movers and
  agents, as with every release.
- kolla-ansible: `deploy` rewrites `ferry.rules` in the node custom config, but
  Prometheus loads it only on `kolla-ansible reconfigure -t prometheus`. Run it
  after the upgrade to load the new alert.

[0.18.0]: https://github.com/osie/ferry-backup/releases/tag/v0.18.0
[0.17.2]: https://github.com/osie/ferry-backup/releases/tag/v0.17.2
[0.17.1]: https://github.com/osie/ferry-backup/releases/tag/v0.17.1
[0.17.0]: https://github.com/osie/ferry-backup/releases/tag/v0.17.0
