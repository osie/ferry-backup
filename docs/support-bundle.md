# Support bundles

A support bundle is one tar.gz archive an operator sends when asking for help. It is built so that
someone who has nothing but the archive can diagnose the problem: the service's records for a
window of time, every manager's, mover's and compute agent's version, checks, warnings and errors,
and a page of findings worked out in advance. Credentials, keys and the content of backups are never
collected, and every file is scanned for secrets before the archive is kept.

## Building one

```
ferry support-bundle create --wait                       # the last 72 hours, everything
ferry support-bundle create --wait --since 6d            # a longer window, up to 45d
ferry support-bundle create --wait --job JOB_ID          # one job, with its plan and backups
ferry support-bundle create --wait --project PROJECT_ID  # one project's records
ferry support-bundle create --dry-run                    # what would be collected, with row counts
ferry support-bundle create --wait --hash-names          # names replaced with hashes
ferry support-bundle create --wait --file - > b.tar.gz   # the archive on standard output
```

Without `--wait`, `create` prints the bundle's id and returns. Save the archive once it is ready
with `ferry support-bundle show BUNDLE_ID --file PATH`.

`ferry` is an API client: run it wherever you keep your OpenStack credentials, and the archive lands
in the current directory. If you run it inside the manager's container instead, write the archive to
standard output so it lands on the host and nothing is left in the container. Every message then
goes to standard error. Do not allocate a terminal (`-t`), which would alter the bytes:

```
docker exec -e OS_AUTH_URL -e OS_USERNAME -e OS_PASSWORD -e OS_PROJECT_NAME \
  -e OS_USER_DOMAIN_NAME -e OS_PROJECT_DOMAIN_NAME -e OS_IDENTITY_API_VERSION \
  ferry_manager ferry support-bundle create --wait --file - > support.tar.gz
```

`--file` writes into a device or pipe in place and never replaces it. With `--hash-names`, the
mapping cannot go next to an archive on standard output; save it afterwards with
`ferry support-bundle show BUNDLE_ID --names-file names.json`, using the id the command printed.

It needs an operator token (a system-scoped admin; the policy rule is `support:bundle`). The
manager asks every component for its own report and waits up to `support.deadline` (90 seconds by
default) for them, and up to a minute longer for a manager replica still writing its own, then builds
the archive and keeps it for 24 hours. With `--wait`, the command polls until the archive is ready
(for up to `--timeout`, ten minutes by default), downloads it, checks its SHA-256 against the
bundle's record and writes it with mode 0600. One bundle builds at a time per site.

A scope (`--job`, `--plan`, `--project`) narrows the tenant records: jobs, events, backups, plans,
restores, usage. The fleet, Ceph, the logs and the repositories stay whole, because the cause of a
failed job is often somewhere else.

## When the manager is down

The same bundle can be built without a running manager. It reads the database and the node's own
log files directly and asks the compute agents itself. Movers only report through a running manager,
so their side comes from the movers table, the job events and the manager logs. It reads and never
writes.

```
ferry-manager support-bundle --config /etc/ferry/manager.yaml --since 72h --out /tmp/support.tar.gz
```

Run it where the manager's configuration and log files are, and stream the archive out with
`--out -`:

- kolla-ansible: `docker exec ferry_manager ferry-manager support-bundle --out - > support.tar.gz`
- Helm: `kubectl exec deploy/<release>-manager -- ferry-manager support-bundle --out - > support.tar.gz`
- Juju: `juju ssh ferry/0 'sudo podman exec ferry-manager ferry-manager support-bundle --out - > /tmp/support.tar.gz'`,
  then `juju scp ferry/0:/tmp/support.tar.gz .`

With `--hash-names` and `--out -`, name a file for the mapping with `--names-out`, for example one on
the host's log volume. There is no running manager to keep it for later.

## What is in it

| path | what |
|---|---|
| `README.md` | what Ferry is, every file, how to join records, a glossary of states |
| `summary.md`, `summary.json` | findings: failed jobs, pauses, jobs returned by each mover, RPO misses, version skew, silent components, failing checks |
| `manifest.json` | what was collected and from where, what could not be and why, every truncation, the number of redactions |
| `data/*.jsonl` | the service's records for the window, one JSON object per line, with full ids and UTC timestamps |
| `components/*.json` | each component's build, redacted effective configuration, self-checks and state |
| `logs/<component>/<instance>.jsonl` | warnings, errors and every line but routine access logging in the window; `.tail.jsonl` is the newest lines unfiltered |
| `metrics/*.prom` | a scrape of each component's metrics at collection time |
| `ceph/*.json` | `ceph status`, `health detail` and `osd df` as the building manager saw them |
| `catalog/error-codes.json` | the meaning and next step of every error and event code |
| `alerts.json` | firing alerts, when `support.alertmanager_url` is set |

Logs are read from each component's configured log file, across its rotated copies, so a window
reaches back as far as the files do. A component without a log file reports its newest lines from
memory instead. A message repeated more than 100 times in the window keeps its first and last 50
occurrences, and the component's report counts the rest under `repeated`. Dispatch pauses and
resumes, repository health changes, restarts and returned jobs are always kept, however much else the
window holds.

Self-checks: a manager resolves and connects to Keystone and every repository endpoint, reads its
database and asks Ceph for its health. A mover does the same for the manager and the repositories it
has opened, and asks the Ceph cluster its last work order read. A compute agent connects to libvirt.
Every report lists the resolvers in `/etc/resolv.conf`, and the manifest gives each component's
clock skew against the manager.

## What is never in it

- Encryption keys and key-manager material, repository and S3 credentials, Keystone passwords and
  tokens, application credentials, database passwords, and the password part of any URL.
- Chunk content, file-level restore paths, bucket object keys, job payloads, and labels tenants put
  on plans.
- Libvirt domain XML.

Every table is read column by column from a list; a column added to the schema is not collected
until someone decides it should be. For jobs of buckets, shares, file-level restore and attach, the
free text of errors and events is withheld and the codes stay. Log attributes named `key`,
`object`, `path`, `file`, `prefix` or `marker` are redacted, as is any attribute whose name says it
is a credential.

Each component scans its own report for the secrets it holds before sending it, and withholds
everything but its identity and checks if one is found. The manager scans the finished archive for
private keys, tokens, URLs and DSNs carrying passwords, credential fields, and the exact values of
every secret in its configuration. A match fails the bundle and names the rule, never the secret.

With `--hash-names`, project, plan, protection group, member and bucket names become salted hashes
(`h:` and 12 hex digits), the same name hashing the same way within one bundle. IDs are kept, so
records still join. The command writes the mapping next to the archive as `<file>.names.json`: keep
it and do not send it.

## Configuration

| key | default | |
|---|---|---|
| `support.deadline` | `90s` | how long a bundle waits for reports |
| `support.alertmanager_url` | empty | Alertmanager whose firing alerts a bundle includes |
| `support.alertmanager_username`, `support.alertmanager_password` | empty | basic auth for it |
| `loops.support` | every 5s | how often a manager replica looks for a bundle to answer |
| `loops.replica_beat` | every 30s | how often a manager replica records itself in `manager_replicas` |
