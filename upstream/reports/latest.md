# Upstream sync report

- Generated: `2026-12-26T10:46:21Z`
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

- `b3df0943` fix(ios): auto-initialize bridge on demand when installing sources (2026-12-26T06:03:59Z)
- `619343ce` fix(kv): use async writeTxn in setVal and avoid sync busy log spam (2026-12-25T05:32:09Z)
- `cc55b042` chore: url update of managers (2026-12-23T13:11:19Z)
- `78e3e316` fix(episode): map preview_url, fillermark, and summary aliases (2026-12-23T12:47:23Z)
- `318567df` chore(release): update metadata.json for v2.8.1 (beta) (2026-12-21T20:40:01Z)
- `358d6880` fix: fixed an gradle error (2026-12-21T20:36:24Z)
- `287d43af` feat(aniyomi): add seasons support for aniyomi sources (2026-12-21T19:16:29Z)
- `5861bcd0` fix(http): update default Chrome User-Agent to 145.0.0.0 (2026-12-20T20:42:21Z)
- `17adde45` fix(mangayomi): skip non-JSON repo indexes to avoid UTF-8 FormatException (2026-12-20T20:42:20Z)
- `5a2129f9` Update metadata.json (2026-12-20T18:08:11Z)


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

