# Upstream sync report

- Generated: `2027-01-02T11:00:11Z`
- Repository: https://github.com/RyanYuuki/AnymeXExtensionRuntimeBridge
- Pinned version before this run: `v2.7.8`
- Upstream release: `v2.8.0` (2026-12-19T19:30:41Z)
- Decision: **adopted v2.8.0**

## Artifact

| Field | Value |
|---|---|
| Asset | `anymex_runtime_host.apk` |
| Size | 15981927 bytes |
| SHA-256 | `5b674d7b02bc23f6e5cb353ab14f1aaa3b328b314654b51eefd3468c9d68d46f` |
| Upstream digest (GitHub) | `sha256:5b674d7b02bc23f6e5cb353ab14f1aaa3b328b314654b51eefd3468c9d68d46f` |
| DEX files / classes | 3 / 19566 |
| Host public methods | 61 |
| Logger methods | 2 |

## Compatibility

- Severity: **COMPATIBLE**
- Summary: Compatible API change (12 added)

### Added upstream methods
- `aniyomiGetNovelPageText(Landroid/content/Context;Ljava/lang/String;Ljava/util/Map;)Ljava/lang/String;`
- `aniyomiGetNovelPageText(Landroid/content/Context;Ljava/lang/String;Ljava/util/Map;Ljava/util/Map;)Ljava/lang/String;`
- `aniyomiResolveUrl(Landroid/content/Context;Ljava/lang/String;ZLjava/lang/String;)Ljava/util/Map;`
- `getInstalledNovelExtensions(Landroid/content/Context;)Ljava/util/List;`
- `getInstalledNovelExtensions(Landroid/content/Context;Ljava/lang/String;)Ljava/util/List;`
- `shosetsuGetDetail(Ljava/lang/String;Ljava/lang/String;)Ljava/util/Map;`
- `shosetsuGetListing(Ljava/lang/String;II)Ljava/util/Map;`
- `shosetsuGetPassage(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;`
- `shosetsuLoadExtension(Ljava/lang/String;Ljava/lang/String;)Ljava/util/Map;`
- `shosetsuLoadExtension(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)Ljava/util/Map;`
- `shosetsuSearch(Ljava/lang/String;Ljava/lang/String;I)Ljava/util/Map;`
- `shosetsuUnloadExtension(Ljava/lang/String;)V`

## Recent upstream commits

- `49f1842b` chore(release): update metadata.json for v2.8.3 (beta) (2027-01-01T19:55:29Z)
- `eeb01468` Update release.yml (2027-01-01T19:51:52Z)
- `4989ff62` Merge branch 'main' of https://github.com/RyanYuuki/AnymeXExtensionRuntimeBridge (2027-01-01T19:03:16Z)
- `fde5e1fc` docs: streamline README, add USAGE guide, and add Streamlah NOTICE (2027-01-01T19:00:54Z)
- `662195f8` chore(icons): update Yorin, Vega, and iReader manager icons (2027-01-01T19:00:53Z)
- `964b2fac` feat(cloudstream-desktop): embed isolated cs3_engine with Compose settings and rename SharedJsWorker (2027-01-01T19:00:53Z)
- `628d3065` fix(desktop): unify Runtime path, add system Java fallback, and fix bytecode refs (2027-01-01T19:00:45Z)
- `4a64eb48` chore(release): update metadata.json for v2.8.2 (beta) (2027-01-01T16:15:38Z)
- `e0c0c1ec` feat(ireader): add IReader novel support and register new extension managers (2027-01-01T15:39:14Z)
- `afd72827` feat(vega): add Vega provider support with tidy rewriter and HLS audio fix (2027-01-01T15:39:13Z)


## What was changed

- `upstream/upstream.lock.json` updated to `v2.8.0`
- `upstream/contract.json` regenerated from the new APK
- `upstream-adapter/.../generated/UpstreamPin.kt` regenerated
- Previous lock/contract/pin copied to `upstream/rollback/v2.7.8/`

## Required follow-up

None. Run `./gradlew :upstream-sync:fetchArtifact` if the bundled APK should be refreshed, and rebuild.

## Rollback

Restore the previous `upstream.lock.json`, `upstream/contract.json` and generated pin from `upstream/rollback/`, then run `./gradlew :upstream-sync:fetchArtifact`.
On device, `UniversalExtensionRuntime.rollback()` reloads the previous verified artifact still cached in app storage.

