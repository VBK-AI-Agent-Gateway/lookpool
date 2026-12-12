# Changelog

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
