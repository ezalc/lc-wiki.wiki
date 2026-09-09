# LC Test Infra Runbook

Covers the test/staging setup only (test-1/2/3, the build host, controller devices), not production.

## Apps in this project

- **backend** (`ezalc/backend`): Postgres schema, business logic (plpgsql), Directus, PostgREST. Runs on test-1/2/3.
- **process-app** (`ezalc/process-app`): controller-app, runs on the RFID station controllers (cabinet, workbench, conveyor).
- **driver-app** (`ezalc/driver-app`): driver-facing mobile/web app.
- **lc-packaging** (`ezalc/lc-packaging`): Tauri packaging for the controller-app client.
- **hotel-handheld-app** (`ezalc/hotel-handheld-app`): handheld RFID scanner app for hotel-side staff.
- **qr-details-app** (`ezalc/qr-details-app`): QR code lookup/detail view.
- **simulation-test** (`ezalc/simulation-test`): load/simulation test harness against a test server.
- **vgtag-scrape** (`ezalc/vgtag-scrape`): RFID tag inventory scrape/sweep scripts.

## Machines

| Machine | Where | Postgres port |
|---|---|---|
| test-1 / test-2 / test-3 | containers on the jump host | 5432 / 5442 / 5452 |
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
- Jump host: `~/configs/test-1.nix`, `~/configs/test-2.nix`, `~/configs/test-3.nix`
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

Does not reset the database.

### 1.2 Full db reset (drop + recreate from latest schema)

Only if you need a fresh db, destructive, take a safety dump first.
```
# safety dump, adjust port per machine (test-1=5432, test-2=5442, test-3=5452)
sudo machinectl shell test-1 /usr/bin/env pg_dump -h 127.0.0.1 -p 5432 -U postgres -d lc -Fc -f /tmp/predump.dump

# drop db (requires "ephemeral" in that machine's lc.tests, or this refuses to run)
sudo systemd-run --machine=test-1 --pipe --wait --quiet /run/current-system/sw/bin/bash -l -c "
systemctl stop postgresql nixos-rebuild-switch-to-configuration
nixos-rebuild switch --file /etc/nixos/target/reset.nix
"

# then rebuild normally (1.1) to recreate the db fresh
```
Check row counts and a couple of app pages before trusting it.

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
Or `infra/scripts/ship-update-url.sh <previous-good-version> <bad-version>`.

Direct install: old builds stay under `/srv/controller_<version>`. `infra/scripts/deploy-controller.sh <previous-good-version>` doubles as rollback, skips the copy if that version is already under `/srv` and just re-points the symlink. Needs that dir to still exist.

### 2.6 Troubleshooting

Crash-loops on a fresh/reset local db: check `sudo journalctl -u controller-app.service -n 50`. `no such table: data_sync` means schema-less db, wipe it like in 2.4.

## 3. Maintenance

### 3.1 Free up disk space (nix store bloat)

Old generations pile up in the nix store, on the host and inside each container. Run on the host, and on whichever container is tight on space:
```
sudo nix-collect-garbage -d
sudo machinectl shell test-1 /usr/bin/env nix-collect-garbage -d   # repeat per container
```
Check with `df -h` before and after.

## 4. Scripts

Scripts for sections 1-3 live in `infra/scripts/`. Each host has `~/lc` checked out with no remote of its own, your dev repo has a remote per host instead, shipping code there is a push not a pull:
```
git push -f 13.212.173.17 master     # controller build host
git push -f test-api-1.ezatech.net master   # jump host
```
(`git remote -v` lists them; target repo has `receive.denyCurrentBranch=updateInstead`, so push updates the working tree directly.)

Then ssh in and run the matching script from `~/lc`:
- `infra/scripts/rebuild-server.sh <test-1|test-2|test-3> [--reset-db]`, section 1
- `infra/scripts/build-controller.sh <update|portable>`, section 2.1
- `infra/scripts/ship-update-url.sh <new-version> <old-version>`, section 2.2, run on the jump host
- `infra/scripts/gc.sh [container ...]`, section 3.1

`infra/scripts/deploy-controller.sh <version>` is standalone, controllers don't have `~/lc` checked out, copy it onto the device with the build's `result` dir and run it there. Also doubles as rollback, see 2.5. Tunnel setup in 2.3.

All scripts ask before anything destructive (dirty git, db reset), and sanity-check themselves at the end.
