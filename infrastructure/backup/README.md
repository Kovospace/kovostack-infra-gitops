# backup — restic REST gateway to the Hetzner Storage Box

Daily backups run as K8up Jobs in each app's namespace (operator:
`infrastructure/k8up/`). They all write through one gateway in the `backup`
namespace, and the gateway stores to a Hetzner Storage Box.

```
app namespace                        backup namespace                 off-VM
┌───────────────────────┐   HTTP    ┌──────────────────────┐  SFTP   ┌──────────────────────┐
│ K8up backup Job        │ ────────► │ restic-gateway       │ ──────► │ Storage Box          │
│ (restic, PVC mounted   │ basic     │ rclone serve restic  │ :23,    │ sub-account, chroot  │
│  read-only)            │ auth      │ ClusterIP :8080      │ ssh key │ restic/<app>/…       │
└───────────────────────┘           └──────────────────────┘         └──────────────────────┘
```

**Why a gateway at all.** K8up's backends are local, s3, gcs, azure, swift, b2
and rest — there is no SFTP — and a Storage Box speaks nothing but SFTP (and
FTP/SMB/WebDAV). `rclone serve restic` speaks restic's REST protocol on one side
and any rclone remote on the other, so it bridges the two without anything
running on the Storage Box.

## Contract with charts/app

Everything below is relied on by the app chart. Changing any of it breaks every
app's backups at once, and a broken backup is silent until the restore.

| What | Value |
|---|---|
| Gateway URL | `http://restic-gateway.backup.svc.cluster.local:8080` |
| Repository per app | `rest:http://restic-gateway.backup.svc.cluster.local:8080/<name>/` (`<name>` = the chart's `name`) |
| Where that lands on the box | `<sub-account home>/restic/<name>/` |
| Credentials | Infisical `/backup`: `RESTIC_REST_USERNAME`, `RESTIC_REST_PASSWORD`, `RESTIC_PASSWORD` |
| Store for reading them | `ClusterSecretStore/infisical-backup` (rendered here; reference it, do not render another of that name) |

Repositories are created on first use: K8up runs `restic init` when the path is
empty, and the gateway serves any number of `/<path>/` repositories under one
endpoint.

**`RESTIC_REST_PASSWORD` must be URL-safe — letters and digits only.** K8up does
not pass REST credentials as restic's `RESTIC_REST_*` variables; it splices them
into the repository URL (`rest:http://$(USER):$(PASSWORD)@host/…`) without
escaping. A `/`, `@`, `:` or `%` in the password makes restic fail to parse the
URL. `openssl rand -hex 32` produces a safe one.

All apps share one REST user and one `RESTIC_PASSWORD`. That means any app
namespace holding them can read or delete any other app's repository. It is a
deliberate simplification for one owner on one cluster. Per-app credentials
would need `--htpasswd` plus `--private-repos` on the gateway and a key per app
in Infisical.

## Schedule

Every backup, check and prune runs between **03:00 and 07:00 Europe/Bratislava**
(the K8up operator's time zone). Each app gets a 15-minute **slot**, starting at
03:00, in the order it was added:

- **backup** daily at its slot;
- **check** on Wednesdays and **prune** on Sundays, 1 h 30 min after its slot.
  restic locks the repository for both, so they must not overlap the app's own
  backup. They may overlap *other* apps' backups, which use other repositories
  through the same gateway.

16 slots fit before 07:00, but the check/prune offset limits the window to
**ten apps**: slot 10 backs up at 05:15 and checks/prunes at 06:45. `02:xx` is
outside the window on purpose, because on DST change days it runs twice or not
at all.

| Slot | App | Backup (daily) | Check (Wed) | Prune (Sun) | What |
|---|---|---|---|---|---|
| 1 | kovo-old | 03:00 | 04:30 | 04:30 | volumes + SQLite |
| 2 | taric | 03:15 | 04:45 | 04:45 | Postgres (in-namespace) |
| 3 | kovo | 03:30 | 05:00 | 05:00 | volumes + Postgres (host) |
| 4 | nsr | 03:45 | 05:15 | 05:15 | volumes + SQLite |
| 5 | roulage | 04:00 | 05:30 | 05:30 | volumes + SQLite |
| 6 | istatdb | 04:15 | 05:45 | 05:45 | volume + SQLite |
| 7 | paster-backend | 04:30 | 06:00 | 06:00 | volume + Postgres (host) |
| 8 | new-tab-links-backend | 04:45 | 06:15 | 06:15 | Postgres (host) |
| 9 | inzeratnik-backend | 05:00 | 06:30 | 06:30 | Postgres (host) |
| 10 | — next app (last that fits) — | 05:15 | 06:45 | 06:45 | |

**Deliberately not backed up:**

- **music-pages-scraper-backend.** Its Postgres is a cache of scraped pages.
  Losing it loses nothing that the next scrape does not rebuild.
- **taric-eu.** Every table is imported from public sources or from files in
  the image, and nothing is written by users. An empty database is complete
  again after one updater run (about 15 minutes). Unlike `taric`, which has
  tables no importer fills.
- **Apps without a volume or a database** (frontends, inzeratnik-basemap/photon/
  valhalla, matejkovac-frontend). There is nothing in them that git and the
  image registry do not already hold.

The cron lines live in each app's `applications/<app>/values.yaml` under
`backup.schedule`; this table is the place to pick a slot. **Set all three keys
when you add an app.** An empty key falls back to the chart's derived slot,
which can land outside this window.

## Infisical `/backup`

| Key | Used by | Value |
|---|---|---|
| `STORAGEBOX_HOST` | gateway | `uXXXXXX-subN.your-storagebox.de` — the **sub-account's** hostname |
| `STORAGEBOX_USER` | gateway | `uXXXXXX-subN` |
| `STORAGEBOX_SSH_PRIVATE_KEY` | gateway | the whole OpenSSH private key, `-----BEGIN…` to `-----END…-----`, no passphrase |
| `STORAGEBOX_KNOWN_HOSTS` | gateway | one line: `[uXXXXXX-subN.your-storagebox.de]:23 ssh-ed25519 AAAA…` |
| `RESTIC_REST_USERNAME` | gateway, every backup Job | any name, e.g. `k8up` |
| `RESTIC_REST_PASSWORD` | gateway, every backup Job | letters and digits only (see above) |
| `RESTIC_PASSWORD` | every backup Job, restores | repository encryption password. **Losing it loses every backup.** Keep a copy outside Infisical, which runs on the same VM. |

The gateway's ExternalSecret lists the six keys it needs explicitly. Until all six
exist, it reports `SecretSyncedError` and the Pod stays in
`CreateContainerConfigError`. `RESTIC_PASSWORD` is not copied into the `backup`
namespace, because the gateway only ever handles ciphertext.

## Settled decisions

- **SSH key authentication on port 23.** Port 23 is the Storage Box's extended
  SSH service and takes keys in normal OpenSSH format. Port 22 wants RFC4716,
  so don't mix the two up. No password is stored anywhere.
- **Host key pinned, never skipped.** `known_hosts_file` plus
  `host_key_algorithms: ssh-ed25519`. The algorithm pin matters: without it Go's
  SSH client may negotiate RSA or ECDSA and reject an ed25519-only known_hosts
  with `knownhosts: key mismatch`. A wrong key makes rclone exit at startup, so
  the symptom is a crash-looping Pod, never backups quietly sent to an
  impostor.
- **Not append-only.** K8up's prune deletes through the gateway, which is how
  retention works. Protection against deletion and ransomware comes from
  **Storage Box snapshots**, which are taken by Hetzner, outside the reach of
  anything holding these credentials.
- **Basic auth via `--user`/`--pass`**, fed as `RCLONE_USER`/`RCLONE_PASS` from
  the Secret, not an htpasswd file. On the wire it is the same thing, but an
  htpasswd means bcrypt, and bcrypt verification on each of the thousands of
  requests a backup makes is CPU this VM does not have.
- **`connections: 4`.** Hetzner allows 10 simultaneous connections per Storage
  Box account, and rclone's default is unlimited.
- **Image `docker.io/rclone/rclone:1.75.1`**, run as `nobody` with a read-only
  root filesystem. Requests are 10m CPU and 48Mi, with a 256Mi limit. It
  measured about 32Mi streaming a 300 MB backup.

## First-time setup (manual, outside git)

1. **Sub-account.** Hetzner Console → Storage Box → *Sub-accounts* → create one.
   Set its base directory to a dedicated one, e.g. `/kovostack`. Two settings
   **must both be on**:
   - **SSH support**, which also enables SFTP;
   - **External reachability.** Without it the sub-account only accepts logins
     from inside Hetzner's network. The VM (Netcup) and your laptop are both
     outside it, so every login is refused with `Permission denied`, even with
     the correct password.

   Samba and WebDAV can stay off. Note the username `uXXXXXX-subN`; its hostname
   is `uXXXXXX-subN.your-storagebox.de`. Any change to these settings takes a
   few minutes to become active, so a `Permission denied` straight after saving
   may just be the delay.
2. **Key pair** (on your machine, no passphrase — the Pod cannot type one):
   ```bash
   ssh-keygen -t ed25519 -N '' -C restic-gateway -f storagebox-restic
   cat storagebox-restic.pub | ssh -p 23 \
     -o PubkeyAuthentication=no -o PreferredAuthentications=password \
     uXXXXXX-subN@uXXXXXX-subN.your-storagebox.de install-ssh-key
   ```
   The trailing `install-ssh-key` is a command run on the box, and it is
   required. Without it, ssh just tries to open a shell. It asks for the
   sub-account password once and adds the key without overwriting existing
   ones. The two `-o` options force the password prompt; see troubleshooting
   below. Check the key with
   `sftp -P 23 -o IdentitiesOnly=yes -i storagebox-restic uXXXXXX-subN@uXXXXXX-subN.your-storagebox.de`.
   Then create the repository root there: `mkdir restic`. rclone would create
   it on its own, but checking now proves the write path.
3. **Host key.**
   ```bash
   ssh-keyscan -p 23 -t ed25519 uXXXXXX-subN.your-storagebox.de > storagebox-known_hosts
   ssh-keygen -lf storagebox-known_hosts
   ```
   The fingerprint must be `SHA256:XqONwb1S0zuj5A1CDxpOSuD2hnAArV1A3wKY7Z3sdgM`,
   the ED25519 fingerprint Hetzner publishes for Storage Boxes. If it is not,
   stop. The line starts with `[host]:23`, which is correct for a non-22 port.
4. **Infisical** → project `kovostack`, environment `prod`, folder `/backup`:
   the seven keys in the table above. Paste the private key and the known_hosts
   line as multi-line values. A missing trailing newline is fine; that was
   tested.
5. **Snapshots.** Storage Box → *Snapshots* → *Automatic snapshots*: daily, some
   time after the backups finish (backups run at night, e.g. 03:00 → snapshot
   at 06:00). Keep as many as the plan allows (BX11: 10 slots). This is the
   deletion/ransomware protection. It covers the whole box, sub-accounts
   included.
6. Then shred the local private key, or keep it in a password manager. It is in
   Infisical now.

## Troubleshooting the Storage Box login

- **`Permission denied` with the right password:** external reachability is off
  on the sub-account, SSH support is off, or a change was saved less than a few
  minutes ago. See step 1.
- **`Too many authentication failures` on port 23:** your SSH client offered
  every key in its agent and `~/.ssh` before it got to the password prompt, and
  the server gave up. For the one-time `install-ssh-key` step, add
  `-o PubkeyAuthentication=no -o PreferredAuthentications=password`. When
  testing the new key, add `-o IdentitiesOnly=yes -i storagebox-restic` so it
  is the only key offered.
- **Port 22 disconnects immediately:** normal. Port 22 is SFTP-only and closes
  interactive shell sessions. Use port 23 for `ssh … install-ssh-key`; the
  gateway uses 23 as well.

## Checking it works

```bash
kubectl -n backup get externalsecret,pods
kubectl -n backup logs deploy/restic-gateway
#   NOTICE: sftp://uXXXXXX-subN@…:23/restic: Serving restic REST API on [http://[::]:8080/]
```

rclone connects to the box before it starts listening. A Ready Pod therefore
already proves the key, the host key and the sub-account. What it does not prove
is a backup — see the restore test below.

## Restore

A backup that has never been restored is a guess. Do procedure A once per app
after its first backup.

K8up takes one snapshot per PVC, with path `/data/<pvc>`. A database dump
streamed from a `PreBackupPod` or backup-command annotation is its own snapshot
holding a single file, `/<namespace>-<container><file-extension>`. The
namespace is the app name.

### A. restic CLI through the gateway (inspect, fetch files, test)

From your machine, with the admin kubeconfig:

```bash
kubectl -n backup port-forward svc/restic-gateway 8080:8080 &

export RESTIC_REPOSITORY=rest:http://localhost:8080/<app>/
export RESTIC_REST_USERNAME=…   # Infisical /backup
export RESTIC_REST_PASSWORD=…   # Infisical /backup
export RESTIC_PASSWORD=…        # Infisical /backup

restic snapshots
restic ls <snapshot-id>
restic restore <snapshot-id> --target ./restore-<app>
restic dump <snapshot-id> /<app>-<container>.sql > dump.sql    # a DB stdin backup
restic check --read-data-subset=5%                               # occasional integrity check
```

restic reads `RESTIC_REST_USERNAME`/`PASSWORD` itself (restic ≥ 0.17), so
the URL needs no credentials here. For SQLite, check a restored file with
`sqlite3 restored.db 'PRAGMA integrity_check'`.

### B. K8up `Restore` into a PVC (put data back in the cluster)

Stop the app first. `selfHeal` reverts a `kubectl scale`, so this is a git
change: set the app's `replicas: 0` in `applications/<app>/values.yaml` and
push. That push is a deploy, so it needs the usual permission. Restore into the
existing claim, then revert the commit.

```yaml
apiVersion: k8up.io/v1
kind: Restore
metadata:
  name: restore-<app>-<yyyymmdd>
  namespace: <app>
spec:
  # Always name the snapshot: every PVC has its own, so "latest" may be a
  # different volume's.
  snapshot: <snapshot-id>
  restoreMethod:
    folder:
      claimName: <pvc>
  backend:
    repoPasswordSecretRef:
      name: <secret the chart renders with the /backup keys>
      key: RESTIC_PASSWORD
    rest:
      url: http://restic-gateway.backup.svc.cluster.local:8080/<app>/
      userSecretRef:
        name: <same secret>
        key: RESTIC_REST_USERNAME
      passwordSecretReg:          # sic — K8up's field name has this typo
        name: <same secret>
        key: RESTIC_REST_PASSWORD
```

`kubectl apply` this by hand: it is a one-shot operation, not desired state, and
ArgoCD neither tracks nor prunes it. Files land at the claim's root; K8up strips
the `/data/<pvc>` prefix. Existing files are overwritten but extra files are
kept unless you set `delete: true`. When it is done,
`kubectl -n <app> delete restore restore-<app>-<yyyymmdd>`.

A database is restored from its dump (`restic dump`, procedure A) with the
database's own tools. K8up does not restore it.

### Losing the whole VM

You need, from outside the VM: this repo, the Storage Box credentials, and
`RESTIC_PASSWORD`. Infisical runs on the same VM, so keep those three in a
password manager as well. Rebuild the cluster from `bootstrap/`, recreate
`/backup` in Infisical, then do B for each app.

## Adding the Raspberry Pi later

Planned, not built. The Pi runs restic's own `rest-server` on the home network,
reachable from the VM over WireGuard/Tailscale set up on the host. The Pi
speaks the REST API directly, so it needs no gateway:

1. **Here:** a selector-less Service `restic-pi` in this chart plus a
   hand-written EndpointSlice pointing at the Pi's tunnel address. That is the
   same pattern charts/app uses for `externalServices`. The URL then stays
   in-cluster:
   `http://restic-pi.backup.svc.cluster.local:8000/<name>/`. Pod traffic leaves
   through the node, so the host's tunnel route has to cover it. Check that with
   a `curl` from a Pod before relying on it.
2. **Infisical `/backup`:** `PI_RESTIC_REST_USERNAME`,
   `PI_RESTIC_REST_PASSWORD` (URL-safe, same reason), matching the Pi's
   `rest-server --htpasswd-file`. Reuse `RESTIC_PASSWORD`, or use a second one
   if the Pi should be independently recoverable.
3. **charts/app:** a second destination — a second K8up `Schedule` with the Pi's
   URL and credential keys, offset by an hour so the two don't contend for the
   PVC. The chart only has to accept a list of destinations instead of one.

Decide on the Pi whether `rest-server` runs `--append-only`. If it does, K8up's
prune fails for that destination and retention must run on the Pi itself
(`restic forget --prune` from a cron job there). In exchange, the Pi copy cannot
be deleted from the cluster.
