# Upstream sync report

- Generated: `2026-12-19T09:46:39Z`
- Repository: https://github.com/RyanYuuki/AnymeXExtensionRuntimeBridge
- Pinned version before this run: `v2.7.8`
- Upstream release: `v2.7.9` (2026-12-12T13:05:41Z)
- Decision: **adopted v2.7.9**

## Artifact

| Field | Value |
|---|---|
| Asset | `anymex_runtime_host.apk` |
| Size | 15637037 bytes |
| SHA-256 | `b581c44b13d08ac41bed7996937caeda29b7627d804a2447ef7eb24fddc2a51d` |
| Upstream digest (GitHub) | `sha256:b581c44b13d08ac41bed7996937caeda29b7627d804a2447ef7eb24fddc2a51d` |
| DEX files / classes | 3 / 18867 |
| Host public methods | 49 |
| Logger methods | 2 |

## Compatibility

- Severity: **COMPATIBLE**
- Summary: No API change

## Recent upstream commits

- `f6bc2cd2` fix(bridge): apply PR #32 JS params, fix cache decode, and add manager toggles (2026-12-14T08:54:16Z)
- `502f3499` feat(seanime): add partial Seanime JS extension support and use MClient in FetchBridge (2026-12-14T08:54:15Z)
- `c793d4fc` feat(aidoku): add Aidoku Wasm manga extension support via wasd (2026-12-14T08:54:14Z)
- `e0649302` feat(shosetsu): add Shosetsu Lua novel extension support and runtime hooks (2026-12-14T08:54:13Z)
- `8e875524` feat(tsundoku): add Tsundoku novel support and remove copied IReader scaffolding (2026-12-14T08:54:12Z)
- `745c3199` feat(runtime-bridges): add DNS, HttpServer rewrite, CloudStream shims, and ABI/JAR fixes (2026-12-14T06:33:28Z)
- `af0ccae9` perf(bridge): offload cache JSON to isolate, add repo cooldown, cache installed sources, and centralize schemes (2026-12-14T06:23:32Z)
- `c97e0cc5` fix: fixed ios related errors and hold off on the novel sources (2026-12-05T20:14:50Z)
- `42d58225` . (2026-11-30T19:33:48Z)
- `4194ada2` version update (2026-11-29T19:11:25Z)


## What was changed

- `upstream/upstream.lock.json` updated to `v2.7.9`
- `upstream/contract.json` regenerated from the new APK
- `upstream-adapter/.../generated/UpstreamPin.kt` regenerated
- Previous lock/contract/pin copied to `upstream/rollback/v2.7.8/`

## Required follow-up

None. Run `./gradlew :upstream-sync:fetchArtifact` if the bundled APK should be refreshed, and rebuild.

## Rollback

Restore the previous `upstream.lock.json`, `upstream/contract.json` and generated pin from `upstream/rollback/`, then run `./gradlew :upstream-sync:fetchArtifact`.
On device, `UniversalExtensionRuntime.rollback()` reloads the previous verified artifact still cached in app storage.

