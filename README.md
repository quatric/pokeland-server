# Pokéland revival server

by quatric & BlizZar

Available at [DokiHan](http://dokihan.dev/)

Server reimplementation for **Pokémon Scramble SP / Pokéland**
(`jp.pokemon.pokemonscrambleSP`, JP, service ended 2020), reconstructed from the
1.6.0 Android build and the Wayback Machine's copy of the retail CDN.

## What was recovered

The client is Unity 2018.4.11f1 / IL2CPP with an **unencrypted
`global-metadata.dat`**, so a full type dump was possible — no Cpp2IL guesswork,
no obfuscation to unwind. The networking layer is a Nintendo-internal library
codenamed **Uskumru**, and the protocol is plain Newtonsoft JSON over HTTPS.

| | |
|---|---|
| API | `https://prd.app.pokeland.jp/1.600/game` — one POST endpoint for everything |
| Bootstrap | `https://prd.app.pokeland.jp/pre/AppManifest?market=GOOGLE&magic=798d799c0ec24e1f0d7ff1f5a1a74cd9` |
| Asset CDN | `https://dl.app.pokeland.jp/pokeland/<AssetVer>/<Platform>/<bundle>` |
| Auth | Nintendo BaaS (`89feb806a5d5eb69fc3ef4a83b921c45.baas.nintendo.com`), client id `943a6bf00ff9f3e5`, `Authorization: Bearer <idToken>` |
| Endpoints | **61**, selected by an `Endpoint` field *inside the body*, not by URL path |
| Payload crypto | none beyond TLS |

`docs/PROTOCOL.md` documents every endpoint's request and response fields;
`docs/protocol.json` is the same thing machine-readable.

### The envelope

```jsonc
// request  - Uskumru.Proto.Base.Req
{ "Endpoint": "StartStage", "Rev": 0, "SessionID": "...", "DCI": [ ... ] }

// response - Uskumru.Proto.Base.BaseRes
{ "Rev": 0, "UTCStr": "2020-07-21T22:12:11Z", "A": [ /* AutoRes deltas */ ] }
```

`A` is the interesting part: **every** response can piggyback state deltas —
currency, chest timers, mission progress, pokédex, event schedules — so the game
has almost no dedicated sync calls. A revival server gets most of its behaviour
from populating `AutoRes` correctly.

## What runs today

```
server/
  Pokeland.Protocol/   299 generated C# types - the whole wire protocol
  Pokeland.Server/     ASP.NET Core host: bootstrap + dispatcher + CDN
tools/
  genspec.py           dump.cs  -> PROTOCOL.md / protocol.json
  gen_csharp.py        protocol.json -> C# DTOs
  fetch_cdn.sh         Wayback -> local CDN mirror (size-verified)
docs/                  protocol spec, archived retail manifests
cdn/                   mirrored asset bundles
```

Run it:

```bash
cd server/Pokeland.Server && ASPNETCORE_URLS=http://127.0.0.1:5199 dotnet run
```

Verified working end to end against the real protocol shapes:

| flow | result |
|---|---|
| `GET /pre/AppManifest` | matches the archived retail response structure exactly |
| `POST /1.600/game` `Login` | issues a SessionID, returns a valid envelope |
| authenticated call, no handler yet | well-formed empty envelope, HTTP 200 |
| bad SessionID | HTTP 401 + `Unauthorized.Res {Reason: 4 /* InvalidSession */}` |
| wrong protocol version | HTTP 401 + `{Reason: 5 /* ExpiredClient */}` |
| unknown endpoint | HTTP 400 |
| CDN asset | serves the 8.4 MB `bgm/01` UnityFS bundle byte-exact |

`GET /_status` lists which of the 61 endpoints have handlers.

The dispatcher discovers endpoints by reflection over the generated namespaces, so
implementing one is just adding an `IEndpointHandler` — see
`Handlers/LoginHandler.cs`. Everything without a handler already answers with a
valid empty envelope rather than an error, which is what keeps the client moving
while the surface is filled in.

## Two things that constrain the plan

**1. The archived CDN is iOS-only.** (Solved - see "Android" below.)


This is worth being blunt about because it changes the approach. The Wayback copy
covers `.../1.6.0/740e9608db30b5f19e739442a779e2e2/iOS/...` only; there is no
`Android/` tree in the archive, and the client picks its platform directory at
runtime via `GetPlatformName()` (both `"iOS"` and `"Android"` are in the binary).

Reading the bundle headers directly: the archived bundles report
`target_platform = 9`, which is Unity's `BuildTarget.iOS`. Unity refuses to load
an AssetBundle whose target platform does not match the running player, and the
textures inside are PVRTC rather than ETC2/ASTC. So these files cannot be served
to the Android APK as-is, and pointing the Android client at them will fail at
bundle-load time rather than at the network layer.

This was solved by repacking rather than by finding Android assets; see below.

**2. Archive coverage is 122 of 155 assets (~79%).** (All 122 are now mirrored and
converted; the 33 that follow were never captured at all.)

Cross-checking the retail `size_manifest.json` against the CDX index, 33 bundles
were never captured — mostly past event definitions (`z-evedef/002`–`020`),
localized illustration sets, and the CJK font packs. The core game (stages,
pokémon, UI, scenes, tables, text) is fully archived. The gaps mean those
specific events cannot be restored from the archive and would have to be
reconstructed or dropped.

Also note the mirror script size-verifies every download: Wayback silently
truncates large binaries (`bgm/02` came back 3.8 MB instead of 5.68 MB on the
first attempt), so anything fetched without checking against `size_manifest.json`
is not trustworthy.

## Suggested next steps

1. **Finish the mirror** (`tools/fetch_cdn.sh 1.6.0` — resumable, size-verified).
2. ~~Crack open `iOS/tables`.~~ **Done** — see "Game data" below.
3. **Implement the boot path** in order: `Login` → `EnterHome` → `CommitHome` →
   `GetMyUserProfile` → `ChstgGetStage` → `StartStage` → `EndStage`. That chain is
   what gets a client from the title screen into a battle.
4. **Decide the client story** (iOS vs. repack) before investing in gameplay
   endpoints, since it determines what you can actually test against.
5. **Stub the BaaS dependency.** The client talks to `baas.nintendo.com` for its
   bearer token; a revival needs that redirected to a local stand-in or the login
   path patched out.

## Android

The Android client boots against this server with no DNS interception,
device-side certificate work, or runtime instrumentation. The build applies the
network patches and makes the player shaders match the converted asset bundles.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

# Put an unmodified 1.6.0 APK and the compatible GLES2 donor at these paths:
#   apk/pokemonscrambleSP-1.6.0.apk
#   apk/pokeland-gles2-donor.apk
tools/build_apk.sh https://prd.pokewii.net build/pokeland-1.6.0-android-public.apk
adb install -r build/pokeland-1.6.0-android-public.apk

# Emulator, server, and game in one command (normal current date):
tools/bringup.sh
```

For isolating native-patch regressions, a minimal builder changes only
`assets/npf.json` (apart from the required replacement APK signature):

```bash
POKELAND_APK=/path/to/unmodified-1.6.0.apk \
  tools/build_apk_npf_only.sh https://prd.pokewii.net \
  build/pokeland-1.6.0-android-npf-only.apk
```

This diagnostic build deliberately retains the retail metadata URLs, shutdown
gates, timer behavior, renderer, manifest, and native libraries.

To retain the retail renderer and manifest while restoring the complete revival
network, shutdown, support-date, and open-ended-timer patches:

```bash
POKELAND_APK=/path/to/unmodified-1.6.0.apk \
POKELAND_SKIP_GLES2=1 POKELAND_SKIP_MANIFEST=1 \
  tools/build_apk.sh https://prd.pokewii.net \
  build/pokeland-1.6.0-android-core-patched.apk
```

For local emulator development, `tools/bringup.sh` still uses the emulator's
host route. Release builds should use the public HTTPS origin shown above.
`POKELAND_APK` and `POKELAND_GLES2_APK` override the two input paths.
The validated input SHA-256 values are:

| input | SHA-256 |
|---|---|
| unmodified Android 1.6.0 APK | `235786258e02809e1f5b946c80db21dd31a7ba7e95a2ee86c1f1d196d0ffdfcb` |
| compatible GLES2 donor APK | `5e4d87797b7d8d6febc36673c54ea2487a247df61f2d5630bc26d3a7881587ca` |

An xdelta release applies only to that exact unmodified APK. Decode one with:

```bash
xdelta3 -D -d -s pokemonscrambleSP-1.6.0.apk \
  pokeland-1.6.0-gles2.xdelta pokeland-1.6.0-gles2.apk
```

Create a release delta with:

```bash
xdelta3 -D -e -9 -S lzma -s pokemonscrambleSP-1.6.0.apk \
  pokeland-1.6.0-gles2.apk pokeland-1.6.0-gles2.xdelta
```

The builder preserves unchanged compressed APK entries. For the two native
libraries it first proves that the original raw DEFLATE streams are reproducible,
then replaces only those streams and runs `zipalign` when available. It prefers
Android's `apksigner`; the `jarsigner` fallback remains valid but produces a much
less delta-friendly APK.

### APK patches

| file | change | why |
|---|---|---|
| `global-metadata.dat` | `https://prd.app.pokeland.jp` and `https://dl.app.pokeland.jp` rewritten to the server base | the hosts are IL2CPP string literals; rewriting them in place avoids DNS interception entirely |
| `assets/npf.json` | `baasHost` -> server, `useHttp` -> `true` | the NPF SDK hard-codes `https` for the Nintendo account backend *unless* this flag is set, which would otherwise force a TLS stand-in and a device-installed CA |
| `AndroidManifest.xml` | `targetSdkVersion` 28 -> 27 | restores the permissive cleartext-HTTP default. Adding `usesCleartextTraffic` would mean inserting an AXML attribute and resizing every enclosing chunk; the SDK level is a single in-place 4-byte edit |
| `lib/*/libil2cpp.so` | `BootUpStat.get_IsEndOfService` and `ConstBeforeAB.get_IsEndOfSupport` always return `false` | ignores both retired gates for ARM64 and ARMv7: the persisted July service-shutdown flag and the October real-clock support cutoff |
| `lib/*/libil2cpp.so` | Camp's journey deadline badge is kept inactive | the revival event is open-ended, so the client no longer shows a fabricated ten-year countdown or an empty timer pill |
| Unity player data | complete GLES2 shader set plus `m_GraphicsAPIs = [8]` | makes the player use the same shader compiler platform as the converted CDN bundles instead of rendering unsupported materials magenta |

String literals live as (length, dataIndex) pairs over a flat blob, so a shorter
replacement only needs its length field updated - nothing else in the file moves
and every other metadata offset stays valid. The APK is re-signed with a local
debug key (v1, which Android accepts below targetSdk 30).

Two `https://…pokeland.jp` strings survive in `fieldAndParameterDefaultValueData`.
Those are `const string` default-value blobs kept for reflection; the compiler
already inlined those consts into the literals that were patched, so no traffic
uses them.

The shader problem only becomes obvious after the mostly-correct hot-air-balloon
loading screen. The archived bundles contain GLES2 and Metal programs, but the
retail Android player requests GLES3 or Vulkan; its embedded and built-in shaders
also lack GLES2. Replacing only `unity_builtin_extra` therefore cannot fix the
main game. `tools/patch_gles2.py` transplants all 14 matching embedded shaders,
replaces the 34 built-in shaders, and selects OpenGLES2. Two Nintendo-account Mii
preview shaders have no donor variant; they are dormant in the tested
device-account flow.

### Asset conversion

`tools/repack_android.py` turns the archived iOS bundles into Android ones:

- `target_platform` iOS (9) -> Android (13). Note `SerializedFile.save()` writes
  the raw `_m_target_platform` int, not the `BuildTarget` property - setting only
  the latter looks like it worked and silently changes nothing.
- PVRTC textures re-encoded to ETC2_RGBA8. PVRTC is PowerVR-only; Adreno and Mali
  cannot sample it. Most textures are already RGB24/RGBA32 and are left alone.

Repacking with `packer='original'` keeps the source's LZMA, so the tree grows
about 1.9x (ETC2 costs 1 byte/px against PVRTC's 0.5) rather than the ~5x that
writing LZ4 would cost.

### The BaaS stand-in

The client will not call `Login` until the NPF SDK has authenticated a device
account against Nintendo's BaaS. `Baas.cs` implements that gateway; the shapes
came from decompiling `com.nintendo.npf.sdk` out of `classes.dex` (BaaSAuth,
CoreHttpClient, BaasUserMapper):

- `POST /core/v1/gateway/sdk/login` — mints a device account on first run and
  returns it as `createdDeviceAccount`; later logins replay it and get a stable
  user id back
- `POST /core/v1/gateway/sdk/federation` — same, for a linked Nintendo Account
- `/core/v1/users/{id}`, `/core/v1/analytics/*` — the SDK calls these and treats
  a 404 as an `NPFError`

### Verified boot chain

Every step exercised against the running server with the real request shapes:

| step | result |
|---|---|
| `GET /pre/AppManifest?market=GOOGLE&magic=…` | AppVer -> AssetVer mapping |
| `POST /core/v1/gateway/sdk/login` | device account + `idToken` |
| `GET /pokeland/<AssetVer>/Android/size_manifest.json` | regenerated for the converted tree |
| `POST /1.600/game` `Login` + `Authorization: Bearer` | SessionID + valid envelope |
| `GET /pokeland/<AssetVer>/Android/equnit-icons` | UnityFS bundle, Android-targeted |

The asset tree is complete: all 123 archived files SHA1-verified against the CDX
digests, all 122 bundles converted (202.8 MB), every serialized file reporting
`target_platform` 13, no PVRTC left anywhere, and all 122 served over HTTP at the
exact sizes the regenerated manifest advertises.

This is also verified past the loading screen on an Android 11 emulator: Daily
Stamp, Globe, Camp, and a live forest battle render without magenta. Logcat stays
clear of `Desired shader compiler platform ... is not available` errors through
that flow. The APK runs this way on its own; no Frida hook is needed.

The client has two independent shutdown checks before its first server request:
a persisted 2020-07-22 end-of-service result and a hard-coded 2020-10-22
customer-support cutoff. `tools/patch_eos.py` makes both IL2CPP accessors return
`false` in both shipped Android ABIs. Android automatic time remains enabled,
and the server returns matching real UTC timestamps; users do not need root
access, a date rollback, cleared app data, or a runtime hook.

## iOS client

`jp.pokemon.pokemonscrambleSP` **1.6.1** (build 1060101, arm64, `MinimumOSVersion`
9.0) — the global "Pokémon Rumble Rush" build, which kept the JP bundle id.

Its `global-metadata.dat` is not encrypted, so the protocol could be verified
against it directly, and it is **identical to Android 1.6.0**:

- same API version — the client still posts to `/1.600/game`
- same hosts — `prd.app.pokeland.jp`, `dl.app.pokeland.jp`
- all 63 `Uskumru.Proto` namespace names present, and 491 of 498 protocol field and
  enum names (the 7 misses are 1–2 character names that the ≥3-char scan could not
  test, not real differences)
- the only iOS-exclusive identifiers are Unity GameCenter / local-notification APIs

So the server speaks to both clients unmodified. The one client-visible difference
is the AppManifest gate, which is per-store:

| market | magic |
|---|---|
| `GOOGLE` | `798d799c0ec24e1f0d7ff1f5a1a74cd9` |
| `APPLE` | `f388d2d02c48702efacde9ca0d977b45` |

Both are configured, and AppVer `1.6.1` is mapped onto the archived 1.6.0 asset set.

The available Clutch dump is decrypted (`LC_ENCRYPTION_INFO_64`, `cryptid = 0`),
so the native client can now be patched and re-signed. The production Caddy route
is public HTTPS and proxies to the dedicated Pokeland container:

```bash
POKELAND_IPA=/path/to/decrypted-1.6.1.ipa \
  tools/build_ipa.sh https://prd.pokewii.net \
  build/pokeland-1.6.1-ios-patched-unsigned.ipa
```

The matching xdelta can be applied only to that exact decrypted IPA:

```bash
xdelta3 -D -d -s decrypted-1.6.1.ipa \
  pokeland-1.6.1-ios-public.xdelta \
  pokeland-1.6.1-ios-public-unsigned.ipa
```

Create the delta with:

```bash
xdelta3 -D -e -9 -S lzma -s decrypted-1.6.1.ipa \
  pokeland-1.6.1-ios-public-unsigned.ipa \
  pokeland-1.6.1-ios-public.xdelta
```

The validated decrypted input SHA-256 is
`3fe56397695856f97b53f5b0cb49628b0cffb74d3de941ba4ed487cd677e4a24`.

`tools/patch_ipa.py` is the standalone patcher behind that script (`--server` takes the
origin; the game API goes to `<server>/api`, the CDN to `<server>/cdn`, pokemon-webapi to
`<server>` and Nintendo BaaS/account to `<server>/baas`, like the Android patcher).
The builder redirects the game API, CDN, pokemon-webapi, and both copies of the
embedded Nintendo BaaS configuration (the Unity `npf` TextAsset and native
`Info.plist` `NPFSettings`); selects HTTP or HTTPS to match the supplied URL;
disables both retired shutdown gates; and hides the open-ended journey
countdown. Synchronizing both BaaS copies prevents the native iOS SDK from
falling back to Nintendo's retired host and reporting the generic `N-000000`
network/clock error. The output deliberately has its obsolete
App Store signatures removed. Sign it with the target device's development
profile (AltStore, SideStore, Sideloadly, or equivalent) before installation.

This IPA cannot run in Apple's Simulator. Its executable and bundled framework
contain only an ARM64 `iphoneos` slice; Simulator requires an `iphonesimulator`
build even on an Apple Silicon Mac. A physical iPhone or iPad is therefore needed
for final launch, network, and rendering verification, though not for building
the patched IPA.

## Game data

`iOS/tables` (244 KB) turned out to hold the entire master database: 103
ScriptableObjects, one per table. The iOS build kept its serialized **type trees**,
so the rows deserialize directly — no need to reconstruct type info from the IL2CPP
dump. `tools/extract_tables.py` dumps all of them to `docs/tables/*.json` (26 MB),
with `docs/tables/_index.json` listing row counts and field names.

| table | rows | |
|---|---|---|
| `PresetDesc` | 7041 | |
| `StageDesc` | 6396 | 1311 populated - stage layout, target CP, weather, weak type |
| `IslandDesc` | 6220 | |
| `MissionDesc` | 2264 | |
| `PiiDesc` | 1108 | pokémon: types, HP/AP/DP, size/weight, evolution, moves |
| `WazaDesc` | 1028 | moves |
| `ChestTypeDesc` | 559 | |
| `TypeChartDesc` | 19 | full 19x19 type-effectiveness matrix |
| `ConstDesc` | 87 | global tuning constants |

Spot-checked against real Pokémon data and correct: `m_Monsno` 1 = フシギダネ
(Grass/Poison), 4 = ヒトカゲ, 25 = ピカチュウ, 150 = ミュウツー. Type ids are the
game's own ordering (12 = Grass, 10 = Fire, 11 = Water, 13 = Electric,
14 = Psychic); `TypeChartDesc` is authoritative, with `m_matchupType` 1..4 for
immune / resisted / neutral / super-effective.

This is what `StartStage`, `EndStage` and `ChstgGetStage` need to answer with real
content instead of stubs.

## Notes on the Dragalia Lost comparison

The structural similarity is real and useful: same Nintendo NPF SDK, same
BaaS-token-in-`Authorization` pattern, same "one POST endpoint, big JSON DTOs"
shape that DragaliaAPI reimplements. What does *not* carry over is the payload
format — Dragalia uses MessagePack, Pokéland uses plain Newtonsoft JSON, which is
considerably easier to work with. The dispatcher-plus-generated-DTOs layout here
mirrors DragaliaAPI's approach deliberately.

## Provenance

- APK: `jp.pokemon.pokemonscrambleSP` 1.6.0 (1060009), arm64-v8a + armeabi-v7a
- Dump: Il2CppDumper v6.7.46, metadata v24.1
- CDN + `/pre/AppManifest` captures: Wayback Machine / ArchiveTeam ArchiveBot
- Internal codenames seen in the binary: `Uskumru` (netcode), `Libamb`
  (Ambrella engine library), `caviar` (Firebase project)

This is a preservation project for a game whose servers were shut down in 2020.


---

## Contact

- Email: quatricsoftware@gmail.com
- Discord: https://discord.gg/GDsUqK498S

---

More open-source projects from [quatric software](https://quatricsoftware.com/).
