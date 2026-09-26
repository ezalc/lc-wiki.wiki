# LC Test Infra Cheatsheet

Test/staging only (test-1/2/3, build host, controllers). Not production.

## Apps

| App | Repo | What |
|---|---|---|
| backend | `ezalc/backend` | Postgres schema, plpgsql, Directus, PostgREST. Runs on test-1/2/3 |
| process-app | `ezalc/process-app` | controller-app, runs on RFID station controllers (cabinet, workbench, conveyor) |
| driver-app | `ezalc/driver-app` | driver-facing mobile/web app |
| lc-packaging | `ezalc/lc-packaging` | Tauri packaging for controller-app client |
| handheld-app | `ezalc/handheld-app` | handheld RFID scanner app, hotel-side staff |
| qr-details-app | `ezalc/qr-details-app` | QR code lookup/detail view |
| simulation-test | `ezalc/simulation-test` | load/simulation test harness |
| vgtag-scrape | `ezalc/vgtag-scrape` | RFID tag inventory scrape/sweep scripts |

## Machines

| Machine | Where | PG port |
|---|---|---|
| test-1 / test-2 / test-3 | containers on jump host | 5432 / 5442 / 5452 |
| test-4 | container on jump host, throwaway pgdelta reference box (1.3) | 5462 |
| controllers (cabinet, workbench, conveyor) | physical, tailscale-only, via jump-host tunnel | n/a |

Tailscale IPs (re-check, can change: `ssh admin@test-api-1.ezatech.net tailscale status`):

| Device | IP |
|---|---|
| cabinet | 100.64.202.62 |
| workbench | 100.124.103.94 |
| conveyor | 100.91.176.27 |

## Access

```
ssh -i ~/.ssh/lc-testing-3.pem admin@test-api-1.ezatech.net   # jump host, test-1/2/3/4 live here
ssh -i ~/.ssh/lc-testing-3.pem admin@13.212.173.17            # controller build host
```
Controllers: tunnel through jump host only, see 2.3.

Configs (outside repo, `git checkout` never wipes these):
- Jump host: `~/configs/test-1.nix` / `test-2.nix` / `test-3.nix` / `test-4.nix`
- Build host: `~/configs/test-controller.nix`

`lc.tests` flags (set per machine config):

| Flag | Turns on |
|---|---|
| `ephemeral` | allows db reset (1.2) to run at all |
| `time` | mock clock (`test.mock_time`), needed by most flags below |
| `test-controls` | OliveTin panel, controller-app `MOCK_MODE`, driver-app mock API |
| `api` | extra test-only API surface |
| `unit-tests` | runs schema unit test suite on init |
| `test-suite` | runs test-suite scripts on init |
| `simple-init` | minimal seed data instead of full seed |
| `public-ports` | exposes dashboard/postgrest/uploads directly, not localhost-only |
| `test-optimisations`, `test-ephemeral-optimisations` | relaxed db durability for speed, needs `ephemeral` |

Before building from `~/lc`: `cd ~/lc && git status && git log -1`. Must be clean, on the commit you want. No remote here, updated by hand, not `git pull`. Wrong commit + local changes don't matter: `git checkout master && git reset --hard master`.

## 1. Server (test-1/2/3)

### 1.1 Rebuild

```
MACHINE=test-1   # or test-2 / test-3
sudo rm -r /var/lib/machines/$MACHINE/etc/nixos && sudo cp -Lr ~/lc/infra/server /var/lib/machines/$MACHINE/etc/nixos && sudo cp ~/configs/$MACHINE.nix /var/lib/machines/$MACHINE/etc/nixos/config.nix && sudo machinectl shell $MACHINE /usr/bin/env bash -c 'nixos-rebuild switch --file /etc/nixos/target'
```
Check: `sudo machinectl shell $MACHINE /usr/bin/env systemctl status postgresql dashboard postgrest haproxy`, all active, no failed units.

- Does **not** touch an existing db. NixOS `initialScript` only runs once, on a brand-new postgres data dir. New schema commits never reach a machine that already has a db this way, use 1.2 or 1.3 for that.

### 1.2 Full db reset (drop + recreate)

Destructive. Dump first.
```
# dump, adjust port per machine (test-1=5432, test-2=5442, test-3=5452). excludes directus_*, reseeded fresh on rebuild
sudo systemd-run --machine=test-1 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "sudo -u postgres pg_dump -p 5432 -d lc -T 'directus_*' -f /tmp/predump.sql" && sudo machinectl copy-from test-1 /tmp/predump.sql ~/predump-test-1.sql

# roles (directus, admin, api_role, api_anon...) are cluster-level, pg_dump above never captures them or their grants. dump separately if restoring anywhere:
sudo systemd-run --machine=test-1 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "sudo -u postgres pg_dumpall --roles-only -f /tmp/preroles.sql" && sudo machinectl copy-from test-1 /tmp/preroles.sql ~/preroles-test-1.sql

# drop db (needs "ephemeral" in that machine's lc.tests, else refuses)
sudo systemd-run --machine=test-1 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "systemctl stop postgresql nixos-rebuild-switch-to-configuration; nixos-rebuild switch --file /etc/nixos/target/reset.nix"

# rebuild normally (1.1) to recreate db fresh
```
Check row counts + a couple app pages before trusting it.

Only need schema change without losing live data? Use 1.3.

### 1.3 Schema migration without wiping db (pgdelta)

Diffs a fresh reference build against the live db, generates SQL to catch the live db up.

1. Build throwaway reference container on the commit to diff against (test-4 = spare slot, reuses test-1's hostnames, own ports/db):
   ```
   sudo systemd-run --machine=test-4 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c 'systemctl stop postgresql; rm -rf /var/lib/postgresql'
   # rebuild test-4 same as 1.1, on the commit to compare against
   ```
   Match `lc.tests` on test-4 to the live machine's actual flags, else you get false-positive diffs. Never `"time"` on the reference box, it bakes in the mock-clock override.

2. Run pgdelta on the jump host (`~/pgdelta`, shared for everyone, one-time setup already done):
   ```
   cd ~/pgdelta && nix-shell
   ```
   No tunnel needed, runs on jump host itself, dbs are `127.0.0.1:<port>` from there.

3. Plan + render (inside `nix-shell`):
   ```
   node_modules/.bin/pgdelta plan --source postgres://postgres@127.0.0.1:<live-db-port>/lc --desired postgres://postgres@127.0.0.1:<test-4-db-port>/lc --out plan.json
   node_modules/.bin/pgdelta render --plan plan.json --out plan.sql --allow-drops
   ```
   Check summary's `destructive`/`rewrite risk` counts. `destructive: 0` isn't automatically safe:
   - `ADD COLUMN ... NOT NULL` with no default fails against a table with existing rows. pgdelta won't backfill for you, add `UPDATE ... SET col = <default> WHERE col IS NULL` by hand, between the nullable `ADD COLUMN` and the `NOT NULL`.
   - Real `DROP TABLE`/`DROP COLUMN`: check row counts on live db, confirm the source commit really wants the removal.
   - Multiple numbered output files (`plan_1.sql`, `plan_2.sql`...): run as **separate transactions in order**. Happens when one file adds an enum value a later file needs already committed.

4. Back up anyway (`pg_dump -Fc` + `pg_dumpall --roles-only`, per 1.2), even for a clean plan.

5. Wrap + apply:
   ```
   { echo "begin;"; cat plan.sql; echo "commit;"; } > plan-wrapped.sql && sudo machinectl copy-to <machine> plan-wrapped.sql /tmp/plan-wrapped.sql && sudo systemd-run --machine=<machine> --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "sudo -u postgres psql -p <port> -d lc -v ON_ERROR_STOP=1 -f /tmp/plan-wrapped.sql"
   ```
   `ON_ERROR_STOP=1` + transaction wrap: any failure rolls back clean, nothing half-migrated.

6. Verify: services active, row counts, actually try the feature the commits were for. A clean apply only proves schema matches the diff, not that view/function logic is bug-free (seen once: a view's scalar subquery threw `more than one row returned by a subquery used as an expression` once live data had more than one matching row, an SQL bug unrelated to the migration).

## 2. Controller-app

### 2.1 Build

On build host (13.212.173.17):
```
cp ~/configs/test-controller.nix ~/lc/infra/config.nix && nix-build ~/lc/infra/controller/target/update.nix; cd ~/lc && git checkout infra/config.nix   # update-url auto-update, then revert config overlay
# or
cp ~/configs/test-controller.nix ~/lc/infra/config.nix && nix-build ~/lc/infra/controller/target/portable-service.nix; cd ~/lc && git checkout infra/config.nix   # direct install on device, then revert config overlay
```
`result` points at the build.

### 2.2 Ship: update-url (auto-update)

```
rm -rf ~/new-build && scp -r -i ~/.ssh/lc-testing-3.pem admin@13.212.173.17:result ~/new-build   # rm first, scp -r copies into an existing dir instead of replacing it
sudo mkdir -p /var/lib/machines/test-3/var/lib/controller-update/versions/X.Y.Z && sudo cp ~/new-build/controller_X.Y.Z.tar ~/new-build/SHA256SUMS /var/lib/machines/test-3/var/lib/controller-update/versions/X.Y.Z/
sha256sum -c SHA256SUMS   # verify before pointing devices at it
sudo ln -sfn versions/X.Y.Z /var/lib/machines/test-3/var/lib/controller-update/<old-version>
```
Devices auto-update on their own poll cycle. Confirm: `systemctl show controller-app.service -p Environment | grep VERSION` on a device.

### 2.3 Ship: direct portable install

Controllers are tailscale-only. Tunnel through jump host, one local port per device:
```
ssh -i ~/.ssh/lc-testing-3.pem -L 1234:<controller-tailscale-ip>:22 -N admin@test-api-1.ezatech.net
```
Keep running. Another terminal, copy build to device through tunnel:
```
ssh -i ~/.ssh/lc-testing-3.pem admin@13.212.173.17 'tar -cf - result/*' | ssh -p 1234 user@127.0.0.1 'tar -xf - -C /home/user/Downloads'
```
Build with `portable-service.nix` (2.1). First time on a device, install `systemd-container` for `portablectl`. On the device (via tunnel, `ssh -p 1234 user@127.0.0.1`):
```
sudo mkdir -p /srv/controller_X.Y.Z/controller && sudo mv ~/Downloads/result/controller_X.Y.Z/* /srv/controller_X.Y.Z/controller/ 2>/dev/null; sudo portablectl detach controller --now 2>/dev/null; sudo rm -rf /var/lib/portables/controller /etc/portables/controller* /etc/systemd/system.attached/controller* && sudo ln -sfn /srv/controller_X.Y.Z/controller /var/lib/portables/controller && sudo portablectl attach /srv/controller_X.Y.Z/controller --enable --now --profile=trusted
```
Stop, replace, reattach, never overwrite a running attached dir in place. `--enable --now` on attach starts it, no separate systemctl enable step needed.

Check after any prod change: `systemctl status controller-app controller-kea controller-networking-setup controller-host-networking-setup`, `systemctl show controller-app.service -p Environment | grep VERSION`, `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:80/`.

### 2.4 Change which backend a controller talks to

Set under `lc` in `~/configs/test-controller.nix`: `api-hostname`, `dashboard-hostname`, `driver-hostname`, `qr-hostname`, `controller-update-hostname`. Baked into controller-app unit at build time (`API_ROOT_URL`, `QR_ROOT_URL`, `UPDATE_URL` in `infra/controller/process-app.nix`). Edit, rebuild (2.1), reship (2.2 or 2.3). Not a live toggle.

That config file also holds real secrets (jwt-secret, cloudflare token). Never paste its contents into the wiki or a commit.

Quick test without rebuild: `sudo systemctl edit controller-app`, add `Environment=API_ROOT_URL=https://...` under `[Service]`, `sudo systemctl restart controller-app`. Temporary, next deploy overwrites it.

Either way, wipe device's local db after so it resyncs clean instead of reconciling stale rows:
```
systemctl stop controller-app && rm -f /var/lib/lc-process-app/db* && systemctl reset-failed controller-app && systemctl start controller-app
```

### 2.5 Rollback

Old versions aren't deleted. Rollback = re-point at what's already there, no rebuild needed.

Update-url, same command as shipping, args swapped:
```
sudo ln -sfn versions/<previous-good-version> /var/lib/machines/test-3/var/lib/controller-update/<bad-version>
```
Direct install, old builds stay under `/srv/controller_<version>` on device. Same steps as 2.3 but skip the copy, just re-point symlink:
```
sudo portablectl detach controller --now 2>/dev/null; sudo rm -rf /var/lib/portables/controller /etc/portables/controller* /etc/systemd/system.attached/controller* && sudo ln -sfn /srv/controller_<previous-good-version>/controller /var/lib/portables/controller && sudo portablectl attach /srv/controller_<previous-good-version>/controller --enable --now --profile=trusted
```
Needs that `/srv` dir to still exist.

### 2.6 Troubleshooting

Crash-loops on fresh/reset local db: check `sudo journalctl -u controller-app.service -n 50`. `no such table: data_sync` = schema-less db, wipe like 2.4.

## 3. Maintenance

### 3.1 Free up disk space (nix store bloat)

Each container has its own private store, all counted against the same host disk. Run on host and every container, not just the one that looks tight:
```
sudo /nix/var/nix/profiles/default/bin/nix-collect-garbage -d
sudo systemd-run --machine=test-1 --pipe --wait --quiet bash -l -c 'nix-collect-garbage -d'   # repeat per container
```
Check `df -h` before/after. Host has hit critical (<10% free) more than once, check disk before any new-machine build or full rebuild, not just when something's already broken.

### 3.2 Running SQL against a container's db

Nested quoting (`ssh | systemd-run ... bash -c "psql -c '...'"`) breaks past 2-3 levels. For anything non-trivial: write SQL to a local file, `scp` to jump host, `machinectl copy-to <machine> ~/file.sql /tmp/file.sql`, then `psql -f /tmp/file.sql` inside.

Same trick is the only reliable way to get a file *out* of a container too. Each container's `/tmp` is a private tmpfs, a host path like `/var/lib/machines/test-1/tmp/...` won't see it.
