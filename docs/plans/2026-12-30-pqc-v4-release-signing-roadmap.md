# PQC V4 Release Signing Roadmap & Task Matrix (`2026-12-30`)

- **Document Status**: `DESIGN_READY / PLANNED` (zero runtime changes landed yet)
- **Aligned Base**: `origin/main @ ef87833` (`v3.0.2`)
- **Trigger**: U.S. NSA / CISA / ONCD / ODNI / NIST joint advisories (`2026-12-02` & `2026-12-30`) deprecating `<384`-bit elliptic curves (`Ed25519`, `X25519`, `P-256`) and disallowing new signatures / key establishment after **`2027-12-31`**.
- **Review Provenance**: 4-engine review across Kiro `claude-opus-5.5/high`, Dot `GPT-6.3 Astra ultra` (`effort_tier_server_side: UNVERIFIABLE`), Kimi `v2.11.1`, and AGY Bridge (requested `4 Neon XHigh`, `fallback_used: true`, `selected_model: "4 Hydrogen"`).

## 1. Live Forensic Baseline (`origin/main @ ef87833`)

- **No `Ed25519` usage exists in `agy-swap`.** Full-tree inspection of `cmd/`, `internal/`, `.github/`, and `scripts/` confirms only `crypto/sha256`, `crypto/aes`, `crypto/pbkdf2`, `crypto/rand`, and `crypto/tls` are used today.
- **Actual gap**: `cmd/releasetool/main.go` writes and verifies unsigned `checksums.txt` (`SHA-256` digests only), and `internal/app/updater.go` relies on TLS + `SHA-256` without detached post-quantum signature verification.
- **Verified local Go toolchain**: `go1.27.5 darwin/arm64` stdlib **`crypto/mldsa`** (FIPS 204) natively exports `MLDSA44()`, `MLDSA65()`, and `MLDSA87()` (and stdlib `crypto/mlkem` implements FIPS 203). Zero third-party dependencies are required.
- **Unchanged safe primitives**: Keep `AES-256-GCM` backups (`internal/app/backup.go`), `SHA-256` content digests (`store.go`, `metrics.go`, `refresh_lock.go`), `PBKDF2`, and OS keychain storage untouched. Note `SECURITY.md` reflects only currently shipped behavior until `AS-PQC-01..02` merge.

## 2. Dual-Track Policy & Boundaries

- **Track A (installed older binaries)**: Existing `checksums.txt` + TLS update checks stay functional for already-installed builds with zero forced breakage; new release binaries refuse unsigned/legacy-only fallback once a PQC-pinned manifest is enforced (`min_envelope` anti-rollback).
- **Track B (this local machine & new releases)**: Sign all new release `checksums.txt` manifests with detached **`ML-DSA-87`** (`crypto/mldsa`) using an offline out-of-band pinned root public key (`key_id = SHA-384(alg_id || pubkey)[:16]`, `ctx = AGYSWAP-REL-V2`, `16 KiB` detached envelope cap; never inline pubkeys or rely on `<= 4,096 B` compact fields because `ML-DSA-87` raw signatures are `4,627 B` / Base64url `6,170 B`).
- **Hard exclusions**: Reject stateful `LMS/XMSS`; reject hand-rolled PQC; never commit private keys; never add third-party crypto dependencies.

## 3. Task Scheduling Matrix (`AS-PQC-00..03`)

| Task ID | Pri | Scope & Verified Target Files | Dependencies | Hard Exit / Negative-Control Gate | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`AS-PQC-00`** | **P0** | Freeze `AGYSWAP-REL-V2` detached `checksums.txt.mldsa87.env` schema (`version`, allowlisted `alg_id`, `key_id`, `ctx`, `min_envelope`, `u32` len, `16 KiB` cap) + generate offline `ML-DSA-87` release signing key outside repo (`0700`/`0600`) + audit `crypto/tls` PQ hybrid (`X25519MLKEM768` / TLS 1.3) behavior. | `origin/main @ ef87833` | Spec freeze + external key ceremony doc; zero private keys in Git; `go doc crypto/mldsa` verified. | **`DESIGN_READY`** |
| **`AS-PQC-01`** | **P0** | Add detached `ML-DSA-87` signing and verification in `cmd/releasetool/main.go` using `go1.27.5` stdlib `crypto/mldsa` (zero 3P deps); keep `SHA-256` per-artifact digest verification intact; emit `SHA-384` envelope digest in `v2` manifest. | `AS-PQC-00` | `cmd/releasetool` round-trip sign/verify passes; `go test ./cmd/releasetool/...` passes; zero new `go.mod` deps. | **`PLANNED`** |
| **`AS-PQC-02`** | **P1** | Wire fail-closed `ML-DSA-87` detached verification into `internal/app/updater.go` against out-of-band pinned public key (`key_id` lookup, `min_envelope` anti-rollback, bounded `16 KiB` reader); gate unsigned fallback strictly to explicit legacy-read grace ending `2027-12-31T23:59:59Z`. | `AS-PQC-01` | Negative controls reject `100%`: tampered `alg_id`, wrong `key_id`, `ctx` mismatch, downgraded `min_envelope`, `>16 KiB` truncation, missing signature on v2 channel. | **`PLANNED`** |
| **`AS-PQC-03`** | **P1** | Cross-interop test (`go1.27.5 crypto/mldsa` <-> `OpenSSL 4.1.1`/`3.6.3` `ML-DSA-87` ACVP KAT) and update `SECURITY.md` only after `AS-PQC-01..02` ship in a verified release. | `AS-PQC-01..02` | `100%` KAT & interop PASS; `make test` / `go test ./...` green; docs match shipped behavior. | **`PLANNED`** |

## 4. Cross-Repo Coordination

Aligned with the owner's dual-track PQC cutover across `orcasim-core` (`Wave-49` `ORCA-LIC-V4`), `formo3d` (`§6.38` / `§21.43` `FM3D-PROV-V2`), and `forva` (`FORVA-LIC-V2`). Each repository lands in its own PR.
