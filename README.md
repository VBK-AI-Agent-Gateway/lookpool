# LookPool 望池

**Three expansions for your VPS — capacity, bandwidth, and fault tolerance — by pooling the cloud drives you already have into one virtual disk.**

[中文说明](README.zh-CN.md) · [Manual](docs/manual-en.html) · [中文说明书](docs/manual-zh.html) · [Website](https://lookpool.us.ci/en.html)

| 40GB disk → **2TB pool (50×)** | Manifest-first read 64MB in **~3 s** | Delete any provider, **lose nothing** | Free tier: **3 accounts / 100GB** |
|---|---|---|---|

Measured on a JD Cloud node in China, main leg = China Mobile Cloud free tier (fast free leg) + Aliyun/Baidu free tiers as capacity legs: index lookup median 0.047 ms (100k mappings) · China Mobile Cloud free tier ~1.76 MB/s single connection, 3.48 MB/s at 8 streams · three providers speed-weighted fill a 64MiB work window in 128 s · no-window cold read of the same 64MB: 58 s · delete any whole leg, the other two rebuild completely, SHA-256 identical.

## Three expansions: capacity + bandwidth + fault tolerance

LookPool gives your VPS a **virtual disk** built by stacking your cloud-drive accounts three ways:

- **Capacity stacking** — every account's quota adds up into one virtual disk; the VPS itself only keeps the index and work window. 40GB disk + your drives = up to 2TB pool on Pro (50×), bounded by your own quotas.
- **Bandwidth stacking** — legs move blocks in parallel, weighted by measured speed; more legs, faster fills. Measured: three legs filled the window in 58 s where two legs took 197 s. What stacks is the sum of each leg's bandwidth — each leg's own tier still caps that leg (see Speed expectations).
- **Fault-tolerance stacking** — erasure shards are placed across providers; delete any whole provider and the file still rebuilds hash-identical; after a leg deletion, `lookpool sync` re-encodes and heals redundancy automatically. Measured: after deleting all Baidu-side shards, Aliyun + Mobile rebuilt 64MB hash-identical.


## Features

- **Manifest-first seamless reads** — blocks computed ahead, moved in parallel into a local work window; measured 64MB read ~3s vs 58s unannounced cold read.
- **Fastest leg auto-selected** — speed-tested on connect, slow legs backfill; measured three-leg fill 58s vs two-leg 197s.
- **Self-healing** — delete any provider, rebuild hash-identical; sync re-encodes and restores redundancy.
- **Data always exportable** — over-limit/expiry stops additions only.
- **Credentials stay local** — encrypted on your machine; license server cannot reach files/credentials.
- **Free tier 3 legs / 100GB**, Pro up to 2TB; erasure overhead ~1.83x at 3 legs.
- **Mainstream VPS systems (experimental coverage)** — Linux amd64 measured main; arm64/armv7, Windows, macOS built but not real-hardware verified, labeled experimental.
- **WebDAV / FUSE / CLI** access (WebDAV localhost only, no auth — do not expose).

## Supported drives

Dozens of drives connect via the OpenList sidecar drivers — not just three. The free tier's "3 legs" is an account-count limit, not a drive-type limit: pick any three accounts.

- **China mainstream**: China Mobile Cloud (139), Aliyun Drive, Baidu Netdisk, Tianyi Cloud (189), 123Pan, Quark, 115, Lanzou, Thunder, UC, WPS, Lenovo, and more
- **Global mainstream**: Koofr (via WebDav driver, see v0.1.7 notes), OneDrive, Google Drive, Dropbox, MEGA, Box, PikPak, TeraBox, Proton Drive, pCloud, Yandex, SharePoint, and more
- **Protocols & local**: S3 object storage, WebDAV, FTP/SFTP, SMB, local directories

Scope note: measured speed numbers cover the three verified drives (China Mobile Cloud / Aliyun Drive / Baidu Netdisk) only; the rest are driver-supported — run `leg test` after connecting to verify speed on your own account tier.

## Install (recommended: GitHub Releases + checksum)

Download the client for your platform from [GitHub Releases](https://github.com/VBK-AI-Agent-Gateway/lookpool/releases), verify it against `checksums.txt` in the same release (`sha256sum -c checksums.txt`), then:

```sh
lookpool init
lookpool license claim
```

Alternative one-line installer over HTTPS (still, piping any script into your shell deserves a read first; the GitHub route above is the recommended one):

```sh
curl -fsSL https://lookpool.us.ci/dl/install.sh | sh
```

## Security & safe trial

- **Credentials never leave your machine**: drive tokens are stored encrypted on your VPS only; our license server cannot see your files or credentials — it only issues licenses and pushes driver updates.
- **Your data stays yours**: files live in your own drive accounts; over-limit or expiry only stops new additions, stored data remains readable and fully exportable (`lookpool export`).
- **Fully removable**: export, then delete `~/.lookpool` and the binary; nothing else is installed system-wide by the client itself.
- **Try it safely first**: install on a spare machine or throwaway VM with a test drive account you do not care about, verify put/get/export, then move to your real machine and accounts.

## Compatibility

Statically compiled single binary, no libc dependency (glibc/musl both fine).

| Platform | Arch | Client | OpenList sidecar | Tested |
|---|---|---|---|---|
| Linux (Ubuntu/Debian/CentOS/Rocky/Alma/Alpine…) | amd64 | ✓ | ✓ official build | Container smoke: Ubuntu 22.04 ✓ Debian 12 ✓ Alpine 3.19 ✓ Rocky 9 ✓; production on JD Cloud Ubuntu |
| Linux | arm64 | ✓ | Official build, packaging to verify | Not yet tested |
| Linux | armv7 | ✓ (no FUSE; WebDAV+CLI) | Official build, to verify | Not yet tested |
| Windows Server / Windows | amd64 | ✓ (no FUSE; WebDAV+CLI) | Official build, to verify | Not yet tested |
| macOS | amd64/arm64 | ✓ | Official build, to verify | Not yet tested |

## Honest limits — read before you install

- **Dozens of drives supported** via the OpenList sidecar drivers (see "Supported drives" above) — China and global mainstream, S3/WebDAV and local directories included. Verified connectable: China Mobile/Aliyun/Baidu (real accounts), local/WebDav/S3/FTP/SFTP (simulated tests). LAN direct tunnel: home lookpool-lan -vps VPS_IP:18992 -dir <disk dir> -pass <password>, VPS lookpool-lan -mode server -pass <password> authorizes, no third-party relay/pair code; leg add WebDav http://127.0.0.1:18993. Other drives are driver-supported and self-verify at connect time with `leg test`.
- **Cold files wait**: a file never announced by manifest downloads on first open (64MB ≈ 48–58 s measured). Imperceptibility comes from submitting a manifest ahead of time, not magic.
- File-class loads only (images, attachments, downloads, backups). Databases with frequent random writes do not belong in the pool.

## Speed expectations — your drive tier sets the ceiling

Pool speed is capped by **your own drive accounts' tiers**, not by LookPool. Measured free-tier download magnitudes: China Mobile Cloud ~1.76 MB/s single connection (3.48 MB/s at 8 streams) — a fast free leg; Aliyun Drive free ~0.032 MB/s single connection; Baidu Netdisk free caps around 0.086 MB/s account-wide. A paid membership on any provider changes the picture completely (paid-tier speed unmeasured by us; no numbers claimed).

Manifest-first hides moving time inside your lead time; it cannot hide an account's own rate cap. **Recommended setup: at least one fast leg as main leg** (China Mobile Cloud free, or any provider with membership), remaining free accounts as capacity legs. With three slow free legs only, position the pool as **large cold storage / backup**, not a fast disk.

At connect time, `lookpool leg test` measures each leg and tells you plainly whether it is fast, medium, or a slow free leg, and what to do about it.

## How it works

![How LookPool works](docs/how-it-works-en.svg)

1. **Connect accounts** — drives you already have; start with a fast free leg such as China Mobile Cloud as the main leg. Credentials live only on your machine.
2. **Pool them** — files split into blocks, erasure shards spread across providers, the VPS keeps a lightweight index. One provider down, the others rebuild.
3. **Move ahead, work imperceptibly** — submit a manifest while work queues; blocks move in parallel into the local work window; during work you read local copies, zero back-source fetches.

Every action is imperceptible: storing returns from the local window while shards distribute in the background (sync state visible, `--wait` for important files); reads prefer window and main leg; directory queries hit the local index in milliseconds.

## Pricing

| Tier | Accounts | Pool capacity | VPS nodes | Price |
|---|---|---|---|---|
| Free | ≤3 | ≤100GB | 1 | ¥0 |
| Pro | ≤10 | ≤2TB | 3 | ¥15/month, ¥144/year |
| Team | Unlimited | Unlimited | 10 | ¥49/month, ¥470/year |

We sell software, not storage: files stay in your own accounts, our servers only issue licenses and push driver updates. Over the limit, only new additions stop — stored data stays readable and fully exportable forever (`lookpool export`).

## Sidecar

The client ships an OpenList sidecar (independent open-source project, AGPL) that talks to provider interfaces; license and source-access notes are bundled with the installer. This repository distributes the client executable and documentation only; source is not open (see [LICENSE](LICENSE)).

## Notes on overhead, WebDAV exposure, and license renewal

- **Erasure overhead**: shards total about 1.83x file size at 3 legs (6+5), 2.2x at 2 legs (5+6), 1.375x at 4+ legs (8+3). Pool capacity counts logical file size; your drive quotas hold the shards.
- **WebDAV/panel have no built-in auth** and bind 127.0.0.1 only. Do NOT expose port 18788 to the public internet; if you must reach it remotely, put your own authenticated reverse proxy or VPN in front.
- **License**: free credential lasts 30 days and auto-renews in the background (serve mode, when under 7 days remain); no action needed. If the license server is unreachable, a 14-day offline grace keeps full function; beyond that the pool is read-only (read + export still work, data never locked).
- **Self-healing**: after a leg is deleted, `lookpool sync` re-encodes affected chunks at the surviving-leg ratio and restores redundancy that again survives losing any one leg.

Baota plugin: Software Store -> Third-party apps -> import lookpool-baota-plugin.zip (download station /dl/).

LAN direct tunnel: home lookpool-lan -vps VPS_IP:18992, VPS lookpool-lan -mode server authorizes. No third-party relay.

No Baota needed: VPS runs lookpool-lan -mode server, home client dials in, leg add WebDav 127.0.0.1:18993. Baota plugin is optional.

## v0.1.7 notes (release draft)

- **Speed figures with real conditions (per-node, do not mix)**: Europe node, Koofr free tier direct-connect aggregate landing ~4.3 MiB/s in shard bytes (~3.2 MiB/s logical data), cold reads ~1.9-4.1 MiB/s, `put` returns in seconds in the foreground (shards complete in background). The China Mobile leg measured slow from the Europe node and is not the Europe main-leg figure; Mobile/Aliyun/Baidu figures above are JD Cloud (China) node measurements. Your ceiling depends on your account tier and node-to-provider path; run `lookpool leg test` after connecting.
- **Koofr**: connect via the WebDav driver - `lookpool leg add --provider WebDav --root <WebDAV URL from your Koofr account settings>`, with the account/app password from Koofr settings; then self-verify with `leg test` (Europe free-tier measured above; China-node Koofr not measured, no figure claimed).
- **Pack shards cannot be read by older binaries (important)**: this version writes pack-format shards; older binaries cannot read them and may falsely report "all synced". Do not simply swap back. Run `lookpool rollback-check` first; if pack shards exist, export the whole pool with the new binary (`lookpool export`), verify, then re-put with the old version. The new binary reads both pack and legacy shards; no migration needed.
- **Platform coverage**: Linux amd64 is the measured main platform; arm64/arm, Windows and macOS builds are provided but not yet real-hardware verified - treat as experimental.
