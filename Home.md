# LC Test Infra Runbook

Covers the test/staging setup only (test-1/2/3, the build host, controller devices), not production.

## Apps in this project

- **backend** (`ezalc/backend`): Postgres schema, business logic (plpgsql), Directus, PostgREST. Runs on test-1/2/3.
- **process-app** (`ezalc/process-app`): controller-app, runs on the RFID station controllers (cabinet, workbench, conveyor).
- **driver-app** (`ezalc/driver-app`): driver-facing mobile/web app.
- **lc-packaging** (`ezalc/lc-packaging`): Tauri packaging for the controller-app client.
- **handheld-app** (`ezalc/handheld-app`): handheld RFID scanner app for hotel-side staff.
- **qr-details-app** (`ezalc/qr-details-app`): QR code lookup/detail view.
- **simulation-test** (`ezalc/simulation-test`): load/simulation test harness against a test server.
- **vgtag-scrape** (`ezalc/vgtag-scrape`): RFID tag inventory scrape/sweep scripts.

## Machines

| Machine | Where | Postgres port |
|---|---|---|
| test-1 / test-2 / test-3 | containers on the jump host | 5432 / 5442 / 5452 |
| test-4 | container on the jump host, throwaway schema-diff reference box (see 1.3), not a stable target | 5462 |
| controller devices (cabinet, workbench, conveyor) | physical, tailscale-only, reached via jump-host tunnel | n/a |

Controller tailscale IPs (re-check with `ssh admin@test-api-1.ezatech.net tailscale status`, they can change):

| Device | Tailscale IP |
|---|---|
| cabinet | 100.64.202.62 |
| workbench | 100.124.103.94 |
| conveyor | 100.91.176.27 |

## Access

- Jump host (test-1/2/3 containers live here): `ssh -i ~/.ssh/lc-testing-3.pem admin@test-api-1.ezatech.net`
- Controller build host: `ssh -i ~/.ssh/lc-testing-3.pem admin@13.212.173.17`
- Controllers: only via a tunnel through the jump host, see 2.3.

One config file per machine, kept outside the repo so `git checkout` never wipes them:
- Jump host: `~/configs/test-1.nix`, `~/configs/test-2.nix`, `~/configs/test-3.nix`, `~/configs/test-4.nix`
- Build host: `~/configs/test-controller.nix`

Each config sets `lc.tests`, test-only flags:

| Flag | Turns on |
|---|---|
| `ephemeral` | allows the db reset in 1.2 to run at all |
| `time` | mock clock (`test.mock_time`), needed by most other flags below |
| `test-controls` | OliveTin quick-action panel, controller-app `MOCK_MODE`, driver-app mock API |
| `api` | extra test-only API surface |
| `unit-tests` | runs the schema unit test suite on init |
| `test-suite` | runs the test-suite scripts on init |
| `simple-init` | minimal seed data instead of the full seed |
| `public-ports` | exposes dashboard/postgrest/uploads directly, instead of localhost-only |
| `test-optimisations`, `test-ephemeral-optimisations` | relaxed db durability for speed, needs `ephemeral` |

Before building from `~/lc`: `cd ~/lc && git status && git log -1`, must be clean, on the commit you intend to ship (no remote here, updated by hand not `git pull`). If wrong and local changes don't matter: `git checkout master && git reset --hard master`.

## 1. Server (test-1 / test-2 / test-3)

### 1.1 Rebuild

On the jump host:
```
MACHINE=test-1   # or test-2 / test-3
sudo rm -r /var/lib/machines/$MACHINE/etc/nixos
sudo cp -Lr ~/lc/infra/server /var/lib/machines/$MACHINE/etc/nixos
sudo cp ~/configs/$MACHINE.nix /var/lib/machines/$MACHINE/etc/nixos/config.nix
sudo machinectl shell $MACHINE /usr/bin/env bash -c 'nixos-rebuild switch --file /etc/nixos/target'
```
Sanity check: `sudo machinectl shell $MACHINE /usr/bin/env systemctl status postgresql dashboard postgrest haproxy`, all active, no failed units.

Rebuilding does **not** touch an existing database. NixOS's `initialScript` only runs once, on a brand-new postgres data directory. Newer schema commits in `~/lc` never reach a machine that already has a db this way. Use 1.2 (destructive) or 1.3 (non-destructive) for that.

### 1.2 Full db reset (drop + recreate from latest schema)

Only if you need a fresh db, destructive, take a safety dump first.
```
# safety dump, adjust port per machine (test-1=5432, test-2=5442, test-3=5452)
# excludes directus_*, that data is reseeded fresh on rebuild, restoring old rows collides with the seed
sudo systemd-run --machine=test-1 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "sudo -u postgres pg_dump -p 5432 -d lc -T 'directus_*' -f /tmp/predump.sql"

# pull the dump out of the container to the jump host (containers have a private /tmp, host bind paths don't reach it)
sudo machinectl copy-from test-1 /tmp/predump.sql ~/predump-test-1.sql

# roles (directus, admin, api_role, api_anon, ...) are cluster-level, pg_dump never captures them or their grants. Dump separately if you'll restore this anywhere:
sudo systemd-run --machine=test-1 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "sudo -u postgres pg_dumpall --roles-only -f /tmp/preroles.sql"
sudo machinectl copy-from test-1 /tmp/preroles.sql ~/preroles-test-1.sql

# drop db (requires "ephemeral" in that machine's lc.tests, or this refuses to run)
sudo systemd-run --machine=test-1 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "
systemctl stop postgresql nixos-rebuild-switch-to-configuration
nixos-rebuild switch --file /etc/nixos/target/reset.nix
"

# then rebuild normally (1.1) to recreate the db fresh
```
Check row counts and a couple of app pages before trusting it.

If you only need a schema change applied without losing the machine's live data, use 1.3 instead.

## 1.3 Schema migration without wiping the db (pgdelta)

Applies newer schema commits to a machine with real/live-ish data, without wiping it (unlike 1.2). Diffs a fresh reference build against the live db and generates the SQL to catch the live db up.

1. **Build a throwaway reference container** on the commit to diff against (test-4 is the spare slot, reuses test-1's hostnames to dodge ACME/DNS setup, own ports, own db):
   ```
   sudo systemd-run --machine=test-4 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c 'systemctl stop postgresql; rm -rf /var/lib/postgresql'
   # then rebuild test-4 same as 1.1, on the commit to compare against
   ```
   Match `lc.tests` on test-4 to the live machine's actual flags, or you'll get false-positive diffs from features the live machine never had on. Never include `"time"` on the reference box, it bakes in the mock-clock override.

2. **Run pgdelta on the jump host** (lives at `~/pgdelta` there, so anyone with jump host access can use it, not just off one person's laptop). One-time setup already done, just needs `nix-shell`:
   ```
   cd ~/pgdelta && nix-shell
   ```
   No tunnel needed since it runs on the jump host itself, both dbs are just `127.0.0.1:<port>` from there.

3. **Plan, then render** (inside the `nix-shell`):
   ```
   node_modules/.bin/pgdelta plan --source postgres://postgres@127.0.0.1:<live-db-port>/lc --desired postgres://postgres@127.0.0.1:<test-4-db-port>/lc --out plan.json
   node_modules/.bin/pgdelta render --plan plan.json --out plan.sql --allow-drops
   ```
   Check the summary's `destructive`/`rewrite risk` counts. `destructive: 0` isn't automatically safe, also check:
   - `ADD COLUMN ... NOT NULL` with no default fails against a table with existing rows. pgdelta won't add a backfill for you, insert `UPDATE ... SET col = <default> WHERE col IS NULL` by hand, between the nullable `ADD COLUMN` and the `NOT NULL`.
   - Any real `DROP TABLE`/`DROP COLUMN`: check row counts on the live db, confirm the source commit actually intends the removal.
   - Multiple numbered output files (`plan_1.sql`, `plan_2.sql`...) must run as **separate transactions in order**. Happens when one file adds an enum value a later file depends on already being committed.

4. **Back up anyway** (`pg_dump -Fc` + `pg_dumpall --roles-only`, per 1.2) even for a clean plan.

5. **Wrap and apply**:
   ```
   { echo "begin;"; cat plan.sql; echo "commit;"; } > plan-wrapped.sql
   sudo machinectl copy-to <machine> plan-wrapped.sql /tmp/plan-wrapped.sql
   sudo systemd-run --machine=<machine> --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "sudo -u postgres psql -p <port> -d lc -v ON_ERROR_STOP=1 -f /tmp/plan-wrapped.sql"
   ```
   `ON_ERROR_STOP=1` + the transaction wrap: any failure rolls back clean, nothing half-migrated.

6. **Verify**: services active, row counts, and actually exercise the feature the commits were for. A clean apply only proves the schema matches the diff, not that the view/function logic is bug-free (seen once: a view's scalar subquery threw `more than one row returned by a subquery used as an expression` once live data had more than one matching row, an SQL bug, unrelated to the migration itself).

## 2. Controller-app

### 2.1 Build

On the build host (13.212.173.17):
```
cp ~/configs/test-controller.nix ~/lc/infra/config.nix
nix-build ~/lc/infra/controller/target/update.nix          # for update-url auto-update
# or
nix-build ~/lc/infra/controller/target/portable-service.nix   # for direct install on a device
cd ~/lc && git checkout infra/config.nix   # revert the config overlay, don't leave it dirty
```
`result` now points at the build.

### 2.2 Ship: update-url (auto-update)

Pull the build onto the jump host, place it in test-3's update tree:
```
rm -rf ~/new-build   # scp -r copies into an existing dir instead of replacing it
scp -r -i ~/.ssh/lc-testing-3.pem admin@13.212.173.17:result ~/new-build
sudo mkdir -p /var/lib/machines/test-3/var/lib/controller-update/versions/X.Y.Z
sudo cp ~/new-build/controller_X.Y.Z.tar ~/new-build/SHA256SUMS /var/lib/machines/test-3/var/lib/controller-update/versions/X.Y.Z/
sha256sum -c SHA256SUMS   # verify before pointing devices at it
sudo ln -sfn versions/X.Y.Z /var/lib/machines/test-3/var/lib/controller-update/<old-version>
```
Devices auto-update on their own poll cycle. Confirm with `systemctl show controller-app.service -p Environment | grep VERSION` on a device.

### 2.3 Ship: direct portable install (skip update-url, install now)

Controllers are tailscale-only, reachable only if you're on that tailnet. Tunnel through the jump host, one local port per device:
```
ssh -i ~/.ssh/lc-testing-3.pem -L 1234:<controller-tailscale-ip>:22 -N admin@test-api-1.ezatech.net
```
Keep it running. In another terminal, copy the build from the build host to the device through the tunnel:
```
ssh -i ~/.ssh/lc-testing-3.pem admin@13.212.173.17 'tar -cf - result/*' | ssh -p 1234 user@127.0.0.1 'tar -xf - -C /home/user/Downloads'
```

Build with `portable-service.nix` (2.1). First time on a device, install `systemd-container` for `portablectl`. Then on the device, via the tunnel (`ssh -p 1234 user@127.0.0.1`):
```
mkdir -p /srv/controller_X.Y.Z/controller
mv ~/Downloads/result/controller_X.Y.Z/* /srv/controller_X.Y.Z/controller/
sudo systemctl disable controller-app controller-kea controller-networking-setup controller-host-networking-setup
sudo portablectl detach controller --now
sudo rm -f /var/lib/portables/controller
sudo ln -sfn /srv/controller_X.Y.Z /var/lib/portables/controller
sudo portablectl attach controller --enable --now --profile=trusted
```
Stop, replace, reattach, never overwrite a running attached dir in place. `--enable` is required or services stay inactive after attach/reboot, fix with `sudo systemctl enable --now controller-app controller-kea controller-networking-setup controller-host-networking-setup`.

Sanity check, standing rule for any prod change: `systemctl status controller-app controller-kea controller-networking-setup controller-host-networking-setup`, `systemctl show controller-app.service -p Environment | grep VERSION`, `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:80/`.

### 2.4 Change which backend a controller talks to

Set under `lc` in `~/configs/test-controller.nix`: `api-hostname`, `dashboard-hostname`, `driver-hostname`, `qr-hostname`, `controller-update-hostname`. Baked into the controller-app unit at build time (`API_ROOT_URL`, `QR_ROOT_URL`, `UPDATE_URL` in `infra/controller/process-app.nix`), so edit, rebuild (2.1), reship (2.2 or 2.3). Not a live toggle.

That config file also holds real secrets (jwt-secret, cloudflare token), never paste its contents into the wiki or a commit.

For a quick test without a rebuild, override the unit on the device: `sudo systemctl edit controller-app`, add `Environment=API_ROOT_URL=https://...` under `[Service]`, `sudo systemctl restart controller-app`. Temporary, next deploy overwrites it.

Either way, wipe the device's local db after so it resyncs clean instead of reconciling stale rows:
```
systemctl stop controller-app
rm -f /var/lib/lc-process-app/db*
systemctl reset-failed controller-app
systemctl start controller-app
```

### 2.5 Rollback

Old versions aren't deleted, rolling back is just re-pointing at what's already there, no rebuild needed.

Update-url: same command as shipping, args swapped, since old `versions/<version>` dirs stay under `controller-update`:
```
sudo ln -sfn versions/<previous-good-version> /var/lib/machines/test-3/var/lib/controller-update/<bad-version>
```
Direct install: old builds stay under `/srv/controller_<version>` on the device, they aren't deleted automatically. Rolling back is the same steps as 2.3 but skip the copy, just re-point the symlink:
```
sudo systemctl disable controller-app controller-kea controller-networking-setup controller-host-networking-setup
sudo portablectl detach controller --now
sudo rm -f /var/lib/portables/controller
sudo ln -sfn /srv/controller_<previous-good-version> /var/lib/portables/controller
sudo portablectl attach controller --enable --now --profile=trusted
```
Needs that `/srv` directory to still exist.

### 2.6 Troubleshooting

Crash-loops on a fresh/reset local db: check `sudo journalctl -u controller-app.service -n 50`. `no such table: data_sync` means schema-less db, wipe it like in 2.4.

## 3. Maintenance

### 3.1 Free up disk space (nix store bloat)

Each container has its own private store, all counted against the same host disk. Run on the host and every container, not just the one that looks tight:
```
sudo /nix/var/nix/profiles/default/bin/nix-collect-garbage -d
sudo systemd-run --machine=test-1 --pipe --wait --quiet bash -l -c 'nix-collect-garbage -d'   # repeat per container
```
Check with `df -h` before and after. This host has hit critical (<10% free) more than once, so check disk before any new-machine build or full rebuild, not just when something's already broken.

### 3.2 Running SQL against a container's db

Nested quoting (`ssh | systemd-run ... bash -c "psql -c '...'"`) breaks past 2-3 levels. For anything non-trivial: write the SQL to a local file, `scp` to the jump host, `machinectl copy-to <machine> ~/file.sql /tmp/file.sql`, then `psql -f /tmp/file.sql` inside. Same trick is the only reliable way to get a file *out* of a container too. Each container's `/tmp` is a private tmpfs, so a host path like `/var/lib/machines/test-1/tmp/...` won't see it.
