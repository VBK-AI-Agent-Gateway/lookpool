# Changelog

## v0.1.7 (draft, not released)

- Pack shards: new writes are pack-format; older binaries cannot read them (and may falsely report all synced). `lookpool rollback-check` guards rollback; new binary dual-reads pack + legacy. See release notes draft.
- sync now verifies provider-side shard existence unconditionally (pack by name+length, legacy by .sXX+length); unreachable legs report "not verified" instead of false completion. Background sync-worker re-verifies every 10 min.
- Bundle-cleanup guardrail: interim bundles are deleted only after a clean provider-side verification (zero missing, no unverified leg holding shards) within the last 2 hours; a dirty verification invalidates the stamp, so cleanup can never destroy the last copy on DB state alone.
- Provider-level shard dispersion (same provider/host accounts count as one; default cap 55% of a block, floor 3 shards elsewhere); dead legs receive no new shards; status warns on concentrated legacy shards (no auto-rebalance).
- Speed-test anti-fake: cache hits excluded, samples clamped (default 64MiB/s).
- status/get redundancy warnings; `lookpool version`; atomic get/export writes.
- Speed figures re-labeled per node: Europe/Koofr free ~4.3MiB/s shard bytes (~3.2 logical), cold read 1.9-4.1MiB/s, put foreground seconds; China Mobile slow from Europe; JD-node figures separate. Koofr via WebDav driver documented.
- Platform coverage labeled experimental except Linux amd64 (measured main).
- Honest limits: Windows/macOS/arm real-hardware, other drivers individually, license grace long-cycle not yet covered; binaries unsigned.

## v0.1.6 (2026-12-12)

- LAN drive paired-ends client (`lookpool-lan`): run it at home/NAS/spare PC to offer disk space (capacity cap), it dials out to the relay so no port mapping is needed; LookPool on the VPS joins with the same pair code. This is a supplement/extension of the original design: a LAN leg is just one more leg type in the same mechanism - the three expansions (capacity / bandwidth / fault tolerance) and the core mechanism (manifest-first, transfer window, planner, unified erasure blocks) are unchanged.
- External-verification red-team fixes: LAN-leg shard-deletion self-healing false success fixed (sidecar cache expiry 0, put deletes before upload, recursive list, sync final re-verification - missing shards now error instead of reporting complete); offline leg sync no longer reports false completion; wrong pair code fails fast (20s) instead of hanging; `-capacity 0` rejected at startup; package/docs reconciliation (checksums regenerated, README LAN paired-ends usage, stale wording removed). Verified: delete all 6 LAN shards, sync heals them back on disk, hash match.
- Verified connectable: China Mobile / Aliyun / Baidu (real accounts), local / WebDav / S3 / FTP / SFTP / SMB (simulated), LAN paired-ends (simulated/relay). Other drivers connect with on-the-spot self-test.
- Honest limits: Windows/macOS/arm real-hardware runs, LAN relay public-network long-term stability, other drivers individually, and license grace long-cycle not yet covered; binaries unsigned.

## v0.1.5 (2026-12-12)

- Red-team verification rounds (new external-verification mechanism): WebDav/S3/FTP/SFTP/SMB leg driver parameters fixed (previously could not connect); WebDav and S3 verified with local simulated services (add leg, store, delete shards, sync self-heal, hash match).
- `sync` now re-verifies shards actually landed (up to 3 rounds); "sync complete" means truly on disk. Sidecar crash auto-recovery; offline leg does not crash reads.
- License hardening: invalid signature now forces read-only (writes blocked, reads/export still work) instead of trusting tampered quota/expiry.
- Fixes: concurrent put false "sync incomplete" report; `rm` of nonexistent file now errors; help text includes `leg rm`; Chinese error messages.
- Honest limits: Windows/macOS/arm real-hardware, FTP/SFTP/SMB simulated runs, other drivers individually, and license grace long-cycle not yet covered; binaries unsigned.

## v0.1.4 (2026-12-12)

- External-feedback fixes: local-leg shard-deletion self-healing in `sync` (detects missing shards and re-uploads; verification failures now warn explicitly instead of silently skipping).
- WebDav URL passed to `--local-path` now errors with the correct setup instead of trying to mkdir the URL; driver names are case-insensitive.
- New `leg rm` command (re-encodes onto surviving legs).
- Quota semantics aligned between product and docs: capacity over-limit stops writes; account-count limit stops adding legs only.
- Windows zip completed: QUICKSTART.txt, sidecar/LICENSE, sidecar/source-notice.txt.
- agent.log records shard fetches; fixed garbled Chinese log text and contradictory license/status display.
- Honest limits: Windows/macOS/arm real-hardware runs and WebDav/S3 leg measurements not yet covered - treat those paths as experimental.


## v0.1.3 (2026-12-11)

- Fix: sync now detects shards deleted provider-side while the leg config still exists, and re-uploads them to restore redundancy (previously reported "all synced").
- Website/README: three expansions hero, feature list, supported-drives list (dozens via sidecar drivers; measured speeds cover Mobile/Aliyun/Baidu only).

## v0.1.2 (2026-12-11)
- Leg-loss self-healing: `sync` detects orphaned shards and re-encodes affected blocks onto surviving legs, restoring redundancy (verified: delete one leg, sync, delete another, still reconstructs with matching SHA-256).
- Fast-fail cold reads: unreachable shards are abandoned immediately and reconstruction proceeds from other shards instead of waiting out retry backoff.
- Linux full package added (`lookpool-linux-amd64-full.tar.gz`, client + sidecar); Windows full package rebuilt with the fixed client.
- Docs: three expansions (capacity / bandwidth / fault tolerance) as the headline, feature list, and full supported-drives list via OpenList sidecar drivers (dozens of drives; measured speeds cover China Mobile / Aliyun / Baidu; free-tier "3 legs" is an account-count limit, not a drive-type limit).
- Docs: erasure overhead figures, WebDAV no-auth exposure warning, license renewal/grace behavior.

## v0.1.1 (2026-12-11)
- Official site and license service moved to https://lookpool.us.ci (HTTPS); client default license endpoint updated.
- Free license term extended from 3 days to 30 days with automatic background renewal.
- Fixed pre-license default quota display (100GiB, matching the free tier).
- Windows package (client + sidecar + quick start) added to release assets.
- README/manuals: GitHub Releases + checksum as the recommended install path; security & safe-trial section.

## v0.1.0 (2026-12-11)
- Mechanism release: AIM manifest API (POST /_aim), open-declares-intent pipeline reads, window planner with pinned eviction, download-weighted shard placement, global fetch concurrency cap with backoff retry.
- Imperceptible actions: store returns from local window, bundle to main leg + shard distribution in background, sync status visible, --wait for important files.
- Legs: China Mobile Cloud (139Yun), Aliyun Drive, Baidu Netdisk; leg-add write/read acceptance gate.
- Free tier 3 accounts / 100GB / 1 node; Pro and Team tiers via activation code.
- Dark bilingual website and manuals (ZH/EN).
