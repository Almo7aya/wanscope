# AGENTS.md: working on wanscope

This is the handover for an agent picking up wanscope. Read it before changing anything.
- **What it does:** `README.md` describes every page, option and ubus method; this file doesn't repeat it.
- **What's here:** how the work is done, the owner's rules, where the code lives, what's running, and what's open.
- **Machine details:** the router's address, its interfaces and plans, and what is configured on it are in **`AGENTS.local.md`**. It is git-ignored and never committed. If it's missing, ask the owner.

## The project in one paragraph

wanscope is a bandwidth monitor for OpenWrt routers with more than one way out: several WANs or SIMs, VPN tunnels, mwan3. It is two parts:
- **A daemon** (`cmd/wanscope`), written in Go 1.26 with CGO off. It is a static binary, cross-compiled for every OpenWrt CPU.
  - Every second it reads `/proc/net/dev` (the truth per uplink) and conntrack over netlink (per device, uplink and service).
  - It names traffic by sniffing DNS answers and TLS/QUIC server names on the LAN only.
  - It keeps history on disk, and it enforces limits, schedules, quotas and blocks in an nftables table of its own.
  - It publishes everything as the ubus object `wanscope`, through its own ubus client.
- **LuCI pages** (`luci-app-wanscope`) under Network → wanscope.

An optional third package, `wanscope-data`, adds about 1,100 service names and an IPv4 owner table.

It was started on 2026-11-20 for the owner's own multi-WAN router (see `AGENTS.local.md`), where it replaced bandix. It is built as a general package for any OpenWrt router.

There is one owner. The repo is **public** on GitHub (`Almo7aya/wanscope`, `origin`, branch `main`).

## Hard rules (the owner's)

1. **The repo is public: nothing from the owner's network goes into it.**
   - Before every push, scan the diff (and any new history) for:
     - addresses and subnets: the router, LAN, LTE links, VPN peers and servers;
     - the owner's domains and email addresses;
     - tokens (the Telegram bot token and chat id);
     - MAC addresses, device names and hostnames from the router;
     - anything copied out of the router's data dir or `uci show`.
   - Docs and code use example values, as the README does.
   - The router's details live only in the git-ignored `AGENTS.local.md` and `scripts/deploy.local.ps1`.
2. **Commit and push only when the owner asks.**
   - Work is often deployed to the router and left uncommitted until the owner says "commit and push".
   - A push that carries a new package version publishes a release for everyone. The owner's router then announces it on Telegram within a day.
3. **Secrets are never printed, logged, committed or copied anywhere.** Only their location may appear in docs.
   - The Telegram bot token and chat id are in `/etc/config/wanscope`, as `notify.telegram_token` and `notify.telegram_chat`.
   - `uci show wanscope` prints them, so mask them:
     `uci show wanscope | sed -E 's/(telegram_token|telegram_chat)=.*/\1=<masked>/'`
   - The daemon already strips the token from its own error messages; keep it that way.
4. **Ask before rebooting the router or running WAN checks.**
   - WAN checks include `mwan3 interfaces`, `mwan3 use …`, and pings or downloads on a WAN device.
   - This holds even when a test seems to need one. Never chain a reboot or a check onto another command; stop, say what is needed and why, and wait.
5. **Leave the rest of the router alone.**
   - wanscope only reads the network. Its own writes are:
     - its config;
     - its data dir;
     - the nftables table `inet wanscope` (only while a limit or block applies);
     - the `nf_conntrack_acct` sysctl.
   - Don't change network, firewall, mwan3, pbr, netmode, engarde or AdGuard Home settings.
   - Avoid network reloads: on the owner's router they re-pin tunnel host routes.
   - wanscope stays passive unless the owner sets a limit or a block.
6. **Mobile data is precious.**
   - Every uplink on the owner's router is LTE. All background monitoring together may use about 40 MB a day.
   - wanscope's own internet use is one GitHub API call a day plus the alerts. Keep it that way: no polling of outside services, and no downloads at start.
   - The data package's sources are fetched in CI. Don't fetch them on the router or the PC: the PC's traffic goes over the same LTE links.
   - An update downloads a few MB of packages. Don't install releases again and again to test; use a dev deploy over the LAN.
7. **Ask the owner before anything destructive or outward-facing.** That includes:
   - deleting or rewriting anything in the data dir. The history is the owner's real record since 2026-11-20;
   - `forget` on a device;
   - changing the owner's plans, devices, limits, blocks, rules or alert settings;
   - publishing a release (a version bump on `main`, or a manual CI run);
   - turning on `update_auto`;
   - installing or removing packages on the router.
8. **Clean up after a live test.**
   - A test block, rule or device section comes out when the test is done. For example, the 2026-11-21 service-block test used a throwaway site and its device section was removed afterwards.
   - Say what was tested.
9. **Looking at pages:** use the owner's browser, where LuCI is logged in.
   - If your browser tool isn't connected, ask the owner to reconnect it.
   - Don't build a stand-in, such as a local harness with stubbed LuCI.

## Day-to-day workflow

Go 1.26 and Node 24 are on the Windows PC. Run these from the repo root in PowerShell:

```powershell
gofmt -l ./internal ./cmd                               # must print nothing (CI fails otherwise)
$env:GOOS='linux'; go vet ./...; Remove-Item Env:GOOS   # vet as Linux: some packages are Linux-only
go test ./internal/names/                               # the only tests; `go test ./...` doesn't build on Windows
.\scripts\deploy.ps1                                    # dev build (arm64) + LuCI pages to the router over SSH; restarts wanscope
.\scripts\deploy.ps1 -UIOnly                            # only the LuCI pages and menu/ACL (no restart)
.\scripts\deploy.ps1 -DaemonOnly                        # only the daemon (and the data lists, when they are in openwrt/wanscope-data/data)
```

- **CI checks.** CI runs `gofmt`, `GOOS=linux go vet ./...` and `go test ./...` on Linux. It also parses every LuCI `.js` (as `new Function(...)`) and `.json` file with Node. To parse the LuCI files locally:
  `Get-ChildItem openwrt\luci-app-wanscope -Recurse -Filter *.js | % { node -e "new Function(require('fs').readFileSync(process.argv[1],'utf8'))" $_.FullName }`
- **Dev deploy** (`scripts/deploy.ps1`):
  - **Where it goes:** the router comes from `-Router`, `$env:WANSCOPE_ROUTER` or the git-ignored `scripts\deploy.local.ps1`, which is set up on the owner's PC.
  - **What it does:**
    - builds with version `<PKG_VERSION>-dev`;
    - copies the files with `scp -O`;
    - installs `/usr/bin/wanscope`, the init script and the sysupgrade keep list;
    - keeps an existing `/etc/config/wanscope`;
    - copies the LuCI files into `/www` and `/usr/share`;
    - clears LuCI's caches and reloads rpcd.
  - **Files it replaces:** opkg-owned files. The Settings page then shows the daemon as "dev", and offers the release, because a dev build counts as older than the release of the same version. **Update** there puts the packaged build back with `--force-reinstall`.
  - **After a page change:** reload the page without the browser cache.
- **A restart costs a few seconds.** For those seconds there is no live data and no limits or blocks: stopping the service deletes `inet wanscope`.
  - A dev deploy, an update, and **Save** on the Settings page all restart wanscope. Settings restarts it through the procd reload trigger on `/etc/config/wanscope`.
  - The ubus write methods (`set_device`, `set_plan`, `block_service`, …) don't restart anything. They write the config through `uci batch` (with a commit) and reload in-process. `kill -HUP` and `ubus call wanscope reload` do the same.
- **Looking at it on the router:**
  - `logread -e wanscope`: the daemon logs to procd without timestamps and is quiet when healthy;
  - `/etc/init.d/wanscope status`;
  - `ubus call wanscope status`. Any read call counts as an open page: conntrack is then read every second for 15 s.
  - Don't start a second daemon by hand while the service runs: both would claim the ubus object and the nft table.
- **Commits:**
  - Stage explicit paths. Never `git add -A`.
  - Subject style, from `git log`: `Area: what changed, in plain words`. For example, "Updates: download in the daemon and check SHA-256".
  - Line endings are LF (`.gitattributes`). The router runs the init script and shell scripts as they are.

### Releases

1. **Bump the version** in all three Makefiles:
   - `PKG_VERSION` in `openwrt/wanscope/Makefile`, `openwrt/luci-app-wanscope/Makefile` and `openwrt/wanscope-data/Makefile`. CI fails if they differ.
   - `PKG_RELEASE`: reset it to 1 for a new version, or raise it for a packaging-only fix. Keep it the same in all three too. The updater looks for every package's file under the release's `<version>-r<release>`.
2. **Push to `main`, only when the owner asks.** CI (`.github/workflows/build.yml`) then:
   - runs the checks;
   - cross-compiles 12 Go targets;
   - packages `wanscope` per architecture with the OpenWrt SDK: 24.10 gives `.ipk` and 25.12 gives `.apk`, about 60 jobs;
   - builds `luci-app-wanscope` and `wanscope-data`. That job fetches the v2fly list and DB-IP's ASN Lite and runs `cmd/wanscope-data`;
   - publishes the release `v<PKG_VERSION>-r<PKG_RELEASE>`. It does this only if that tag has no release yet.

   A full run takes 30–40 minutes. Watch it with `gh run list -R Almo7aya/wanscope`.
3. **Manual CI runs:** a `workflow_dispatch` run always releases, even when the version already has a release. Don't start one unless asked.
4. **Asset names, which the updater relies on:**
   - `wanscope_<ver>_<arch>.ipk` and `wanscope-<ver>_<arch>.apk`;
   - `luci-app-wanscope_<ver>_all.ipk` and `luci-app-wanscope-<ver>.apk`;
   - `wanscope-data_<ver>_all.ipk` and `wanscope-data-<ver>.apk`;
   - plus the bare daemon per Go target as `.tar.gz`.
5. **Updating a router.** Once a day the router asks GitHub for the latest release (`update_check`, on by default). Then use either:
   - **Settings → Updates → Check now / Update**; or
   - `ubus call wanscope update '{"check":true}'` followed by `ubus call wanscope update_start`.

   How the update runs:
   - The daemon downloads this router's packages itself and checks each one against GitHub's SHA-256 digest. It has to, because uclient-fetch can't complete TLS to GitHub on the owner's router.
   - It then starts the embedded `wanscope-update.sh` detached, in its own session and outside the service's cgroup.
   - The script runs `opkg install --force-reinstall --force-overwrite` or `apk add --allow-untrusted --force-overwrite`, without `opkg update`.
   - It keeps `/etc/config/wanscope`, removes `/etc/config/wanscope-opkg` and restarts wanscope.
   - Progress is in `/tmp/wanscope-update.json`.

   `update_auto '1'` installs on its own between 03:00 and 05:00. It is off on the owner's router; leave it off.

### Shell gotchas

- **SSH and scp:**
  - OpenWrt's SSH server has no SFTP. `scp` needs `-O`, and `deploy.ps1` passes it.
  - Piping a PowerShell string into `ssh` carries `\r`. Strip it with ``-replace "`r", ""`` before sending, or shell lines fail on the far side.
- **Time zone:** Go can't read OpenWrt's POSIX `/etc/TZ`. The daemon embeds `time/tzdata` and uses `zonename` from `/etc/config/system`.
- **ubus message size:** a ubus message is at most 1 MB, so long numeric series travel as CSV strings (`"d,u,d,u,…"`, unpacked by `ws.unpack` in `ui.js`).
- **ACL:** every ubus method LuCI calls must be in `root/usr/share/rpcd/acl.d/luci-app-wanscope.json` (read or write) and needs an rpcd reload. Otherwise the page gets "access denied".

## Where things live

### Daemon (`internal/`, `cmd/`)

| Package | What |
|---|---|
| `cmd/wanscope` | Flags `-version`, `-v` (debug), `-data <dir>`. Tuned for small routers: `SetGCPercent(50)`, memory limit 96 MiB. SIGHUP reloads the config. |
| `cmd/wanscope-data` | Builds the data package's `services.txt` (from v2fly/domain-list-community, without the China-only lists) and `owners.bin.gz` (from DB-IP ASN Lite, IPv4 only, format `WSOWN1`). Runs in CI. |
| `flows` | Conntrack. `rawdump.go` dumps the table with plain syscalls into one big buffer, and `ctnetlink.go` parses only the attributes in use. `tracker.go` turns counters into per-interval deltas and catches short connections through destroy events. A flow's key is the kernel id plus the original tuple. |
| `names` | Names for traffic. `frame.go` holds the kernel BPF filter (only DNS answers, TLS ClientHellos on 443 and QUIC long headers reach user space). `sniff_linux.go` reads AF_PACKET per LAN device. `quic.go` decrypts Initial packets and reassembles Chrome's shuffled CRYPTO frames. `parse.go` parses DNS and TLS. `cache.go` maps client+address to a name and can seed from AdGuard Home's query log. `services.go` holds the built-in list (by domain, plus a few CIDRs) and `Site()`. `data.go` reads the data package. |
| `store` | History at four resolutions (seconds in memory, minutes, hours, days). Append-only `*.wsb` files of frames: `K` adds a dictionary string, `B` is a bucket. Buckets with the same start are summed when read. |
| `sys` | `/proc/net/dev`, addresses and neighbours over rtnetlink, dnsmasq leases and static names, the time zone. |
| `procs` | Which process on the router owns a socket (from `/proc/net/*` and `/proc/<pid>/fd`): its pid and program name (`comm`). |
| `ubus` | The ubus wire protocol: publishes the `wanscope` object and calls `network.interface dump`. |
| `uci` | Reads UCI files; writes through `uci batch`, which ends with a commit. |

`internal/engine/`, by feature:

| Feature | Files |
|---|---|
| The tick | `engine.go`. Every second it reads link counters (minus Ethernet overhead) and polls conntrack: every second while a page asked in the last 15 s, otherwise every `idle_interval`. `place()` decides device, direction and uplink. `name()` and `label()` decide the service. Then it stores everything. |
| Interfaces | `topology.go`: netifd's dump plus the firewall zones (`lan` → LAN; masq or `wan` → uplink) plus mwan3's marks. Tunnel protocols get the kind `tunnel`. |
| Devices | `devices.go` (registry in `devices.json`, keyed by MAC or `ip:<addr>`; the router is `router`), `discover.go` (NetBIOS and unicast mDNS names, LAN only) |
| Tunnels and the router's own traffic | `system.go`: `refreshTunnels` reads `wg show all endpoints` every 30 s. A WireGuard peer endpoint maps a connection to its tunnel. A loopback endpoint means a relay (engarde): `relayOf` gives a connection the tunnel whose endpoint *the same process* (pid) listens on, so two clients of one program stay apart. The owner is looked up when a connection is placed, so a restarted relay is recognised at once. The same file checks `nf_conntrack_acct` and flow offloading, and finds AdGuard Home's log. |
| ubus API | `api.go`: the method table (`ubusObject`), read methods, `set_device`, `set_wan`, `set_guest`, `forget`. Write handlers are wrapped in `soft()`, so LuCI sees `{ok:false,error}` instead of a dropped reply. |
| Config | `config.go`: UCI parsing, defaults, schedule and quota syntax |
| Data plans | `plans.go`: plan windows, the 7-day pace and run-out date, `topup` ("I bought more", `purchases.json`), `calibrate` ("Correct it" → `adjust_mb`) |
| Limits and blocks | `policy.go`: builds and applies the `inet wanscope` script (blocks, pauses, limits as `limit rate over`, schedules, quotas, guest policy). It rechecks every 30 s that the table survived a firewall restart. |
| Service blocking | `svcblock.go`: one IPv4 set `svc_<hash>` per blocked service. Addresses are learnt from live flows and from DNS answers and kept for 6 h after last seen. `rules.go` handles "Name it" (`set_rule` → `config rule 'rule_<slug>'`). |
| Data package | `data.go`: re-reads `services.txt` and `owners.bin.gz` only when they change |
| Alerts | `alerts.go`: `alerts.json` keeps the last 500. Delivery is Telegram or a command (with the message as the last argument). |
| Updates | `update.go`, `update_linux.go` (setsid), `wanscope-update.sh` (embedded) |

### LuCI app (`openwrt/luci-app-wanscope/`)

| Path | What |
|---|---|
| `htdocs/luci-static/resources/wanscope/ui.js` | Shared code: rpc declarations, number formatting (decimal bytes; limits shown in MB/s, kept in kB/s), colour slots, the SVG charts. |
| `htdocs/luci-static/resources/view/wanscope/` | One view per page. With menu order: overview (10), activity (15), blocked (17), devices (20), uplinks (30), connections (40), history (50), alerts (60), settings (70). |
| `root/usr/share/luci/menu.d/luci-app-wanscope.json` | The menu under Network → wanscope |
| `root/usr/share/rpcd/acl.d/luci-app-wanscope.json` | Which ubus methods are read and which are write |

### Packaging and CI

| Path | What |
|---|---|
| `openwrt/wanscope/Makefile` | Packages the prebuilt binary from `prebuilt/wanscope`, which CI puts there. A local SDK build can pass `WANSCOPE_BINARY=`. Depends on `kmod-nf-conntrack-netlink`. Its prerm deletes the nft table. |
| `openwrt/wanscope/files/wanscope.upgrade` | Installed as `/lib/upgrade/keep.d/wanscope`: the history in the default `data_dir` (`min/`, `hour/`, `day/`, `devices.json`, `alerts.json`, `purchases.json`) survives a sysupgrade that keeps settings. The data package's lists and `update.json` are left out on purpose: the lists come back with the package, and `update.json` holds assets for one package format. |
| `openwrt/wanscope/files/wanscope.init` | procd service: `START=95`, respawn, a reload trigger on the config (a reload is stop + start). Stopping deletes `inet wanscope`. |
| `openwrt/wanscope/files/wanscope.config` | The default config, a conffile: existing routers keep theirs. A new option therefore needs a default in `config.go` and can't rely on this file. |
| `openwrt/wanscope-data/` | `PKGARCH:=all`. `data/` is generated and git-ignored. Its postinst calls `ubus call wanscope reload`. |
| `.github/workflows/build.yml` | check → binaries → packages (matrix) + luci → release |
| `scripts/deploy.ps1` | The dev install (see above) |

### On a router (paths only)

| Path | What |
|---|---|
| `/usr/bin/wanscope`, `/etc/init.d/wanscope` | The daemon and its service |
| `/lib/upgrade/keep.d/wanscope` | The sysupgrade keep list for the history (since 0.2.2) |
| `/etc/config/wanscope` | Settings, plans, devices, rules, blocks, and the Telegram token (rule 3) |
| `/usr/share/wanscope/` | The default `data_dir`: `min/YYYYMMDD.wsb`, `hour/YYYYMM.wsb`, `day/YYYY.wsb`, `devices.json`, `alerts.json`, `purchases.json`, `update.json`. The data package's `services.txt` and `owners.bin.gz` always go here (`names.DataDir`), even when `data_dir` is moved. |
| `/tmp/wanscope-update.json`, `/tmp/wanscope-update.sh`, `/tmp/wanscope-update.d/` | A running or finished update |
| `/www/luci-static/resources/view/wanscope/`, `/www/luci-static/resources/wanscope/ui.js` | The pages |
| `/usr/lib/opkg/info/wanscope*.control` (or `/lib/apk/db/installed`) | Installed versions. With no package record, the files count as "dev". |
| nft table `inet wanscope` | Exists only while a limit or block applies |

### Data

- **The history is the owner's** and is meant to last:
  - 365 days of minutes (`minute_days`);
  - 731 days of hours (`hour_days`), with services, sites and programs per device;
  - days for good.

  On the owner's router that is about 0.5 MB a day. Don't delete, rewrite or "repair" the files.
- **Keep the file format readable backwards.** Add new frame kinds or new keys; don't change what existing ones mean.
- **Series keys:**
  - `i:<iface>`: link counters;
  - `d:<dev>`: a device's internet traffic;
  - `dw:<dev>|<wan>`: a device's traffic on one uplink;
  - `t:<wan>|<tunnel>`: tunnel transport, kept apart so it is not counted twice;
  - `l:<dev>`: LAN-only traffic.
- **Label prefixes** within a group: `s:` service, `h:` site, `a:` address, `p:` program (router only).
- **Plans:** `purchases.json` is each plan's top-up history (the last 100 per plan). `adjust_mb` in the config is the carrier correction.

## Product decisions to respect

- **Counting:**
  - Uplinks are counted on the link itself, in IP bytes, as carriers count. Devices and services come from conntrack.
  - It doesn't count per MAC with eBPF, as bandix does. On a one-armed router (the LAN and all LTE links on one Ethernet port), per-MAC counting double-counts and can't tell which SIM a device used.
  - A connection's uplink is the interface that owns its NAT/reply address, else mwan3's mark.
- **Units:**
  - Speeds and amounts are in bytes with decimal units (MB/s, kB/s; 1 MB = 1,000,000 bytes).
  - Limits are typed in MB/s on the pages and stored in kB/s in UCI.
- **Data plans** model how the owner pays: prepaid bundles with no monthly cycle and no auto-renew. You buy one, use it up and buy again.
  - A plan groups the uplinks that draw from one bundle.
  - "I bought more" starts a new bundle; "Correct it" matches the carrier.
  - The owner cares about the predicted **run-out date**, not the expiry.
  - The pace is the average over up to the last 7 days of history, not since the purchase, and it needs at least 1 h of history. The run-out date is shown even when it falls past the expiry.
- **Lists:**
  - The device list order never jumps by itself; it sorts only on a header click.
  - The Activity page's rows hold still while a mouse is over the list, so nothing moves under a click.
  - No "private address" badge.
  - No IPv6 link-local ghost devices: the owner's LAN has no IPv6.
- **Settings:** the policy for new devices ("guest") lives in Settings.
- **Service blocking:**
  - It is by IPv4 address, never in DNS. The owner asked for that explicitly.
  - The Block dialog asks "Only <device>" or "Every device".
  - Block is not offered for the router, tunnels, protocols, "Other" or LAN traffic.
  - The Blocked page lists the blocks, with addresses, drop counters and Unblock.
- **The data package is IPv4 only** ("only ipv4").
- **The DB-IP credit must stay visible** (CC BY 4.0) in four places: the Activity page footer, the README, the release notes and the package description.
- **It stays a general package.** Settings for one router (a game's port range, say) go in that router's UCI as a `config rule`, not in the built-in list.
- **Updates work like bandix's:** a daily check, an alert once per version, one-click install from Settings. A dev build counts as older than the release of the same version.
- **Copy for the UI and docs:**
  - plain English, sentence case, British spelling ("colour", "recognised");
  - no marketing tone;
  - say what happens, and name things the way the user sees them;
  - match the README's voice.

## External services, the gentle way

- **GitHub:** one releases-API call a day per router, retried hourly after a failure. Packages are downloaded only on Update, or at night with `update_auto`.
- **Telegram:** only to deliver alerts, and only when `notify.method` is `telegram`.
- **v2fly and DB-IP:** only in CI, when a release is built. DB-IP's file is per month; CI falls back to last month's.
- **Nothing else leaves the router.** Sniffing and name discovery stay on the LAN. Keep any new feature within rule 6.

## Current state (2026-12-14)

- **The repo:** `main` equals `origin/main`. The release commit is `b272533` ("Packaging: keep the history across a firmware upgrade").
- **Releases:** `v0.1.0-r1`, `v0.2.0-r1` and `v0.2.1-r1` are from 2026-11-21. **`v0.2.2-r1`** (2026-12-14) is the latest.
  - `v0.2.2-r1` has 74 assets. Its CI run lost one package job: the OpenWrt 25.12 x86-64 SDK snapshot failed its own checksum while downloading, before anything of ours was built. So `wanscope-0.2.2-r1_x86_64.apk` is missing.
  - `gh run rerun 49341879022 --failed -R Almo7aya/wanscope` would build it and re-run the release job, which uploads to the same release. That needs the owner's OK (rule 7).
  - A re-run on 2026-12-14 (attempt 2) failed the same way: OpenWrt's `25.12-SNAPSHOT` x86-64 SDK file didn't match their own `sha256sums`. That points to a sync problem in their snapshot.
    - The release job re-uploaded the same 74 files, and the digests the router installed are unchanged.
    - The router (aarch64) isn't affected.
  - Earlier: the very first CI run failed because the LuCI job's SDK build needed a daemon binary. It was fixed in `fa2ca86`.
- **The owner's router** runs the packaged 0.2.2-r1: `wanscope`, `luci-app-wanscope` and `wanscope-data` through opkg.
  - It was updated on 2026-12-14 with Settings' updater (`update` + `update_start`), with SHA-256 checks against the release.
  - The history came through intact.
  - Both relay tunnels now show their own transport.
  - The service is enabled and running. Automatic install is off.
  - No limits, schedules, quotas or blocks are set, so wanscope is passive there.
  - Details are in `AGENTS.local.md`.
- **Work, newest first:**
  - 0.2.2 (2026-12-14): a relay is matched to its tunnel by process, not by program name; the sysupgrade keep list.
  - Up to 0.2.1 (2026-11-21):
    - updates from GitHub releases, with SHA-256 checks;
    - CI packaging and releases;
    - the Activity and Blocked pages, service blocking by IP, "Name it";
    - the data package;
    - the pace and run-out date for data plans.

### Open items

1. **The owner's plan counts look high against the carrier's.** One plan carries a correction of about −70 GB, and at each top-up the counted use was above the bundle. Investigated read-only on 2026-12-14; the numbers are in `AGENTS.local.md`.
   - **Ruled out on wanscope's side:**
     - double counting: on every uplink and every day, the link counters equal the sum of the connections placed on that uplink (devices plus tunnel transport) to within 0.5 %;
     - tunnel plus transport: plans count only their uplinks' link counters (`i:`), never a tunnel interface. The relay mix-up fixed in 0.2.2 only changed which tunnel the transport was labelled with;
     - link overhead: the Ethernet header is subtracted, and GRO makes the count read slightly low, not high.
   - **Seen:** the history shows a carrier cut-off on one plan, where the link went one-way: transmit went on and nothing came back until "I bought more". The carrier stopped the bundle when wanscope had counted about an eighth more than its size. The ratio isn't the same from bundle to bundle. So the carrier leaves some traffic out (free hours, zero-rated apps or a bonus) or the bundle is bigger than stated. It isn't a constant overhead or a GB/GiB mix-up.
   - **The other plan** shows no cut-off at all since its last top-up, at well past its size. That fits bundles stacking at the carrier: "I bought more" was pressed when wanscope said the bundle was used up, and what the carrier still had was carried over. "Correct it" then absorbed that into the −70 GB offset.
   - **Proposed, not built:**
     - record the count at the start of a cut-off when "I bought more" follows it, as the carrier's true end of that bundle;
     - learn a per-plan ratio from those cut-offs (and from "Correct it"), and use it for what is left, the pace and the run-out date. Today's fixed `adjust_mb` offset drifts as the bundle goes on;
     - let "I bought more" take the carrier's total left after buying, for carriers that stack bundles;
     - ask the owner about the bundle terms first. Anything that needs WAN-side tests needs the owner's OK (rule 4).
2. **Tests are thin.** Only `internal/names` has tests (owner table, pcap replay). The engine, store and policy have none. Add tests only if the owner wants them.
3. **The sysupgrade keep list (0.2.2) has limits.** It covers the history in the default `data_dir` only.
   - The backup is built in RAM, and a year of a busy home's history can run to a few hundred MB. The README says so.
   - A `data_dir` moved elsewhere needs `/etc/sysupgrade.conf`, unless it is on a USB disk.

## When unsure

Ask the owner. They prefer a short question to a wrong guess on anything destructive, outward-facing (a push, a release) or that touches the router. For everything else, act, then say plainly what was done and what wasn't.
