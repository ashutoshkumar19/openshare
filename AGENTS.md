# OpenShare — Agent Handbook

> Source of truth: the code in this repository. Documentation (`README.md`, `docs/*.md`) is advisory and sometimes stale; where they conflict with code, this document follows the code and records the discrepancy.
>
> Verified environment (2026-12-31): macOS arm64, Swift 6.3.3, JDK 21, Android SDK 35/37, Gradle 8.7 wrapper. macOS release build and Android debug/release build both succeed. `swift test` does **not** run tests (see §12).

---

## 1. Project Overview

OpenShare is an offline, one-to-one local file/folder transfer app for macOS and Android. It discovers peers on the same Wi‑Fi (Bonjour/NSD) or uses an Android-hosted Local Only Hotspot with a JSON QR bootstrap. The receiver must explicitly accept and choose a destination before files are written. Transfers stream in 256 KiB chunks with per-chunk acknowledgements, per-file SHA‑256 verification, and per-file finalize by rename.

- Platforms: macOS 13+ (Swift/SwiftUI, Network.framework, Vision QR scanning) and Android 8.0+ (minSdk 26, Kotlin/Jetpack Compose, NSD, Local Only Hotspot, ZXing camera).
- Transport in the shipped code: **plain TCP, no TLS**. See §11 and the discrepancy notes in §12. Do not describe the app as TLS-protected.
- Scope: one sender → one receiver per session. No resume, no multi-peer, no relay, no cloud/accounts.
- Version: `0.1.0-mvp`; protocol version `1`; default TCP port `8765`.
- Build products: macOS `.app`/`.dmg` (ad-hoc, not notarized) and Android debug/unsigned-release APKs. Prebuilt artifacts are in `build/`.

Key entry points:

- macOS app: `macos/OpenShareMac/Sources/App/OpenShareMacApp.swift` → `macos/OpenShareMac/Sources/UI/ContentView.swift` → `macos/OpenShareMac/Sources/App/AppState.swift`.
- Android app: `android/app/src/main/java/com/openshare/MainActivity.kt` → `android/app/src/main/java/com/openshare/ui/MainScreen.kt` → `android/app/src/main/java/com/openshare/ui/MainViewModel.kt`.
- Shared protocol contracts: `macos/OpenShareMac/Sources/Core/Protocol.swift`, `android/app/src/main/java/com/openshare/core/Protocol.kt`, `docs/protocol.md` (but the code is authoritative).

---

## 2. Repository Structure

| Path | Responsibility |
|---|---|
| `macos/OpenShareMac/Package.swift` | SwiftPM manifest: tools 5.9, macOS 13, executable `OpenShareMac`, library `OpenShareCore`, targets `Sources/Core` and `Sources` (Core excluded). **No test target declared.** |
| `macos/OpenShareMac/Sources/App/OpenShareMacApp.swift` | SwiftUI `@main`, owns `AppState`, window 760×520 min. |
| `macos/OpenShareMac/Sources/App/AppState.swift` | UI/session orchestration: mode/role, start/stop, discovery, connect, QR ingest, accept/decline/cancel, progress/timing, binds session callbacks. |
| `macos/OpenShareMac/Sources/Core/Protocol.swift` | Protocol constants, frame types, Codable models, `PathSafety`, `FrameCodec`, `ChunkHeader` codec, CRC-32. |
| `macos/OpenShareMac/Sources/Network/TLSService.swift` | Misleading name: plain-TCP `NWListener`/`NWConnection` wrapper (`NWParameters(tls: nil)`), framing receive loop, keepalive TCP options. |
| `macos/OpenShareMac/Sources/Discovery/DiscoveryService.swift` | NetService publish/browse/resolve for `_openshare._tcp.local.`; TXT advertised but not parsed; peer list. |
| `macos/OpenShareMac/Sources/Session/SessionController.swift` | Per-connection state machine, HELLO/OFFER/ACCEPT/DECLINE/CHUNK/FILE_DONE/FILE_VERIFIED/COMPLETE/CANCEL/ERROR handling, staging, hash verify, finalize, cleanup. |
| `macos/OpenShareMac/Sources/Transfer/TransferEngine.swift` | Manifest building (recursive folders), SHA-256 streaming, staging URL/path safety, free-space query, transfer errors. |
| `macos/OpenShareMac/Sources/UI/ContentView.swift` | SwiftUI sidebar/panels: setup, send items, incoming offer, peers, hotspot QR/advanced payload, progress, activity. |
| `macos/OpenShareMac/Sources/UI/QRCodeViews.swift` | Core Image QR generation, Vision barcode scanner, camera preview sheet. |
| `macos/OpenShareMac/Sources/UI/Theme.swift` | SwiftUI colors, badges, cards, byte formatting. |
| `macos/OpenShareMac/Tests/OpenShareCoreTests/ProtocolTests.swift` | 3 XCTest cases (path safety, chunk round-trip, frame JSON). **Not wired into Package.swift.** |
| `android/app/src/main/AndroidManifest.xml` | Permissions, activity, foreground service (`dataSync`), application id `com.openshare`. |
| `android/app/src/main/java/com/openshare/MainActivity.kt` | ComponentActivity, edge-to-edge, Compose host. |
| `android/app/src/main/java/com/openshare/core/Protocol.kt` | Protocol constants, frame types, data classes, `PathSafety`. No CRC object here (see Framing). |
| `android/app/src/main/java/com/openshare/network/Framing.kt` | `FramedSocket` (big-endian length + type + payload), `ChunkCodec`, CRC-32 (IEEE). |
| `android/app/src/main/java/com/openshare/network/Tls.kt` | Misleading name: plain `Socket`/`ServerSocket` helpers, TCP options, 15 s client connect timeout, infinite read timeout. |
| `android/app/src/main/java/com/openshare/discovery/NsdDiscovery.kt` | NSD register/discover/resolve; no TXT records; peer map. |
| `android/app/src/main/java/com/openshare/hotspot/HotspotHost.kt` | `WifiManager.startLocalOnlyHotspot` (API 26+), SSID/passphrase from reservation, IPv4 heuristic, QR payload creation, stop. |
| `android/app/src/main/java/com/openshare/qr/QrPayloadCodec.kt` | JSON encode/decode of `HotspotQrPayload` (camelCase JSON). |
| `android/app/src/main/java/com/openshare/session/SessionController.kt` | Per-connection state machine, transfer orchestration, staging, hash verify/finalize, cancel/cleanup. |
| `android/app/src/main/java/com/openshare/transfer/ManifestBuilder.kt` | SAF/ContentResolver manifest walk for trees/loose files, SHA-256 helper, name sanitization. |
| `android/app/src/main/java/com/openshare/transfer/TransferForegroundService.kt` | Notification-only foreground service; does not own sockets. |
| `android/app/src/main/java/com/openshare/ui/MainViewModel.kt` | UI/session orchestration, receiver listener, hotspot host, connect-from-QR, cache-to-SAF copy, progress/timing. |
| `android/app/src/main/java/com/openshare/ui/MainScreen.kt` | Compose UI: permissions, start/stop, send/incoming cards, peers, hotspot/QR, progress, footer stating plain TCP. |
| `android/app/src/main/java/com/openshare/ui/QrScan.kt` | QR bitmap generation (ZXing) and camera scanner (ZXing Android Embedded). |
| `android/app/src/main/java/com/openshare/ui/Theme.kt` | Material 3 theme, light/dark palettes, byte/state formatting. |
| `docs/protocol.md` | Protocol v1 spec. **Contains stale claims**: TLS required, snake_case JSON, TXT `id`, CRC-32C, 0x0D PONG. |
| `docs/architecture.md` | Architecture notes. **Stale on TLS** (says TLS for both platforms). |
| `docs/IMPLEMENTATION_STATUS.md` | Status/limitations. Mostly accurate; says SAF receive writes to "app external storage" (actually app cache) and has a wrong DMG filename. |
| `docs/BUILD_AND_DELIVERABLES.md` | Build/artifact notes and runtime validation requirements. Accurate on commands. |
| `README.md` | User-facing overview. Claims TLS/token gating more strongly than implemented. |
| `macos/README.md`, `android/README.md` | **Stale**: describe skeletons/TODOs that no longer match the implementation. |
| `scripts/build-all.sh` | Runs macOS packaging then Android APK script; copies nothing itself. |
| `scripts/build-android-apk.sh` | `./gradlew assembleRelease assembleDebug`, then copies `app-release-unsigned.apk` and `app-debug.apk` to `build/android/`. Assumes unsigned release filename. |
| `scripts/package-macos-dmg.sh` | `swift build -c release`, assembles `.app`/Info.plist, ad-hoc codesign, creates DMG. Uses `rm -rf` on the build app dir. |
| `shared/fixtures/sample-manifest.json` | Snake_case sample manifest. **Not referenced by code/tests**; decodes only with snake_case key mapping. |
| `build/` | Tracked prebuilt artifacts (DMG, APKs, `.app`, signature resources). Ad-hoc macOS signature verified; debug APK debug-signed; release APK unsigned. |
| `.gitignore` | Ignores `.build`, `build/` inside packages, `*.apk` except root `build/android/*.apk`, keystores, local.properties, etc. Root `build/` is intentionally re-included. |

Where to look by change type:

- Protocol/frame/codec change: `macos/OpenShareMac/Sources/Core/Protocol.swift` + `android/app/src/main/java/com/openshare/network/Framing.kt` + `docs/protocol.md`; update both platforms together.
- UI flow: macOS `macos/OpenShareMac/Sources/App/AppState.swift`/`macos/OpenShareMac/Sources/UI/ContentView.swift`; Android `android/app/src/main/java/com/openshare/ui/MainViewModel.kt`/`android/app/src/main/java/com/openshare/ui/MainScreen.kt`.
- Sender/receiver transfer logic: macOS `macos/OpenShareMac/Sources/Session/SessionController.swift`/`macos/OpenShareMac/Sources/Transfer/TransferEngine.swift`; Android `android/app/src/main/java/com/openshare/session/SessionController.kt`/`android/app/src/main/java/com/openshare/transfer/ManifestBuilder.kt`.
- Discovery: `macos/OpenShareMac/Sources/Discovery/DiscoveryService.swift`; `android/app/src/main/java/com/openshare/discovery/NsdDiscovery.kt`.
- Hotspot: `macos/OpenShareMac/Sources/App/AppState.swift` (join-only) + `macos/OpenShareMac/Sources/UI/QRCodeViews.swift`; Android `android/app/src/main/java/com/openshare/hotspot/HotspotHost.kt` + `android/app/src/main/java/com/openshare/ui/MainViewModel.kt` + `android/app/src/main/java/com/openshare/ui/QrScan.kt`.
- Build/packaging: `scripts/*`, `macos/OpenShareMac/Package.swift`, `android/app/build.gradle.kts`, root `android/build.gradle.kts`.

---

## 3. Architecture

### 3.1 Layering

Both platforms share the same conceptual layers, implemented separately:

1. **UI/state** — mode/role selection, file/folder picking, peer list, incoming offer review, progress, status.
2. **Session/orchestration** — start/stop, listener or client socket, manifest hand-off, callbacks.
3. **Transport** — TCP socket + length-prefixed frames + chunk codec + CRC.
4. **Discovery/bootstrap** — Bonjour/NSD or Local Only Hotspot + QR JSON.
5. **Storage** — manifest from files/SAF, staging writes, SHA-256, finalize/rename, cleanup.

Dependency direction is inward: UI → session → transport/storage; protocol/core has no UI or networking dependencies on either side (macOS `OpenShareCore` is a pure library; Android `core` is plain Kotlin). Platform-specific code supplies sockets, file/ContentResolver access, discovery, and permissions.

### 3.2 macOS

- SwiftPM executable target `OpenShareMac` depends on library `OpenShareCore` (`Sources/Core`). The executable target path is `Sources`, excluding `Core`.
- SwiftUI app: `OpenShareMacApp` → `ContentView` with a `NavigationSplitView` sidebar (Transfer / Hotspot & QR / Activity) and `AppState` as `@EnvironmentObject`.
- `AppState` is `@MainActor` and owns `DiscoveryService`, `TransferEngine`, `TLSService`, and a `SessionController`. Session callbacks hop to `@MainActor` via `Task`.
- Networking is `Network.framework`: `NWListener` for receive, `NWConnection` for send, plain TCP (`tls: nil`). Bonjour is `NetService`/`NetServiceBrowser` (deprecated but used), not `NWBrowser`.
- Transfer engine builds manifests with `FileManager.enumerator`, streams with `FileHandle`, hashes with CryptoKit `SHA256`, and uses a hidden `.openshare-staging-<transferId>` directory inside the chosen destination.
- QR: Core Image `CIFilter.qrCodeGenerator` for display; Vision `VNDetectBarcodesRequest` + `AVCaptureSession` for scanning.
- No security sandbox/entitlements in the built app; no security-scoped bookmarks. URLs from open panels are used in-memory; nothing persists selection across launches.

### 3.3 Android

- Single Gradle module `:app`, application id `com.openshare`, namespace `com.openshare`, Kotlin 2.0.20, AGP 8.5.2, Compose BOM 2024.09.02, compileSdk/targetSdk 35, minSdk 26, Java/Kotlin target 17.
- `MainActivity` → `OpenShareApp` (Compose) → `MainViewModel` (`AndroidViewModel`, `viewModelScope`). UI state is Compose mutable state; session callbacks post to `Dispatchers.Main`.
- `MainViewModel` owns `NsdDiscovery`, `HotspotHost`, `ManifestBuilder`, a `ServerSocket` for receive, and a `SessionController`. It also handles SAF copy-to-tree after receipt.
- Networking is `java.net.Socket`/`ServerSocket` with `FramedSocket`; no TLS, no SSLEngine/Conscrypt. `Tls.configure` sets TCP no-delay/keepalive/large buffers and `soTimeout = 0` (infinite read).
- Receiver: `ServerSocket(8765)` + NSD registration; accepts **one** connection per Start, then creates a receiver `SessionController`. Sender: NSD discovery, manifest from URIs, `Tls.clientSocket` (15 s connect), sender `SessionController`.
- Receive destination is always the app's **internal cache** (`cacheDir/openshare-recv-<timestamp>`); the SAF folder chosen at accept time is used only to copy the verified cache tree after COMPLETE. There is no "save directly to SAF while streaming" path.
- Hotspot: `HotspotHost.start` uses `startLocalOnlyHotspot`; on ready it starts `ServerSocket(8765)`, builds a QR payload with system SSID/passphrase, a UUID token, and a heuristically chosen IPv4, then accepts one connection. The host is a receiver.
- Foreground service is notification-only (`startForeground` with `dataSync`); it does not hold sockets or perform transfers. The UI tells users to keep the app open.

### 3.4 Shared protocol responsibilities

- The wire contract is defined by `docs/protocol.md` but implemented independently in Swift and Kotlin. They agree on the frame layout, JSON field names (camelCase), chunk layout, and CRC-32, but docs contain several stale details (see §12).
- There is no shared code/build artifact between Apple and Kotlin. Interoperability depends on matching constants and encodings; keep changes synchronized.
- `shared/fixtures/sample-manifest.json` is not used by either implementation or tests. It is stale snake_case.

---

## 4. macOS Engineering Guide

### 4.1 Entry points and lifecycle

- `OpenShareMacApp` creates one `AppState` and injects it. `ContentView` owns UI-only scanner state and sidebar selection.
- `AppState.start()` resets the token/progress/timers, then:
  - Same Wi‑Fi + Receive → `startReceiver()`: `TLSService.listen(8765)` + `DiscoveryService.startAdvertising`; state `.discovering`.
  - Same Wi‑Fi + Send → `startSenderBrowse()`: Bonjour browse; state `.discovering`.
  - Hotspot + Receive → **refused**: sets state `.idle` and a status explaining macOS cannot host; use Android host/receiver or Same Wi‑Fi.
  - Hotspot + Send → state `.pairing`; if a scanned QR exists, waits for "Connect & Start Transfer"; otherwise prompts to select files, scan, join Wi‑Fi, connect.
- `stop()` cancels the session, stops discovery/TLS, resets state/progress. `cancelTransfer()` delegates to the session.
- `attachIncoming` only accepts when role is Receive, stops discovery, creates a receiver `SessionController` with the app token, and attaches the `NWConnection`.
- `connect(to:)` only acts when role is Send, stops discovery, builds the manifest from `selectedURLs` (fail fast if manifest build throws), creates a sender `SessionController`, and attaches. If no URLs are selected, it still connects and the sender has no manifest; the UI disables Connect when no files are selected, but programmatic calls can connect empty.
- `connectManual`/`connectScannedHotspot` use the QR's host/port/token, set the token, and build the manifest for Send. `ingestScannedPayload` handles JSON OpenShare payloads and system `WIFI:` QR strings (the latter only instructs the user to join Wi‑Fi).
- macOS hotspot **hosting is not implemented**; `start()` explicitly refuses it. The Mac can join an Android hotspot manually and scan/connect to its QR.

### 4.2 Discovery

`DiscoveryService` (`Sources/Discovery/DiscoveryService.swift`):

- Advertises `_openshare._tcp.local.` with `NetService`, TXT `v=1`, `name=<device>`, `port=<port>`, `caps=files,folders,sha256`; **no `id` TXT**.
- Browses the same type/domain, resolves each service, and builds `PeerDevice(id:name, name:name, host:resolvedNumericHost, port)`.
- `resolveHost` prefers an IPv4 numeric address (first without `:`), falls back to any numeric address; it does not parse TXT, so caps/version/id are ignored. Peer identity is the service name; duplicate names overwrite in `found`.
- `stop()` unregisters/stops browsing and clears lists. It does not retry failed resolutions.

### 4.3 Networking/framing

`TLSService` and `FramedConnection` (`Sources/Network/TLSService.swift`):

- `NWParameters(tls: nil, tcp: ...)`; keepalive 10 s idle/5 s/3, `noDelay`, peer-to-peer enabled, local endpoint reuse allowed. Listener stores the port; connect builds an `NWConnection`.
- `FramedConnection` reads a 4-byte big-endian length, validates `1 ..< 1 MiB + 1`, reads the payload, splits type byte + JSON/binary payload, and recurses. Unknown frame type is ignored and the loop continues (unlike Android, which maps unknown to ERROR and fails). Invalid length closes the socket without a clean onClose notification.
- Sends use `connection.send` with `.contentProcessed`; no application-level backpressure beyond the stop-and-wait ACK protocol.
- Despite the class name, there is **no TLS, certificate, or trust code** (`NWParameters(tls: nil)`).

### 4.4 Session/transfer flow (macOS)

`SessionController` (per connection, role sender/receiver):

1. Sender `attach` sends HELLO (`v=1`, UUID deviceId, device name, platform `"macos"`, token, caps) and schedules the offer after 150 ms; receiver `attach` waits.
2. Receiver handles HELLO: checks `v == 1`, **overwrites its token with the peer token**, sends HELLO_OK. Sender handles HELLO_OK: if not ok, fail; otherwise send the offer (guarded by `offerSent`).
3. Sender sends TRANSFER_OFFER (built manifest) and state `.awaitingAccept`. Receiver stores `pendingOffer`, emits `onIncomingOffer`, and waits for user Accept/Decline.
4. Accept: `acceptOffer(to:)` creates `.openshare-staging-<id>` under the destination, creates safe directory entries, preflights free space (`volumeAvailableCapacityForImportantUsageKey`) vs `totalBytes`, sends ACCEPT, state `.transferring`. If space is insufficient it sends ERROR(DISK_FULL) and fails.
5. Sender on ACCEPT runs `sendTransfer` on a background queue: for each file entry, computes SHA-256 (full read), opens the file, streams 256 KiB chunks; each chunk is sent and the sender waits for the matching CHUNK_ACK (60 s timeout, stop-and-wait). Zero-byte files send one empty EOF chunk. After each file it sends FILE_DONE with the SHA-256 hex. Then state `.verifying`.
6. Receiver on CHUNK: decodes the header, looks up the entry by id, re-checks `PathSafety`, verifies CRC-32 (skipped when the stored CRC is 0), appends to `<entry.path>.part` under staging, ACKs, and updates progress. On FILE_DONE it hashes the `.part`, compares (case-insensitive) to the supplied hash, creates parent directories, **deletes any existing final file**, moves the `.part` into place, sends FILE_VERIFIED, and increments `filesVerified`. When all file entries are verified it sends COMPLETE, cleans staging, stops keepalive, and emits complete.
7. Sender on COMPLETE emits complete. Decline sends DECLINE; local/remote CANCEL sends CANCEL, closes, cleans staging, emits cancelled. ERROR fails; unexpected close fails.
8. There is no overall session/idle timeout and no retry/resume. A 60 s per-chunk ACK timeout fails the transfer. Keepalive pings every 5 s but no PONG timeout is tracked.

Important implementation details/gaps:

- Directory entries are created at accept; file finalize relies on chunks having validated the path. `verifyAndFinalize` itself does not re-run `PathSafety` (the chunk handler did; a FILE_DONE for an entry with no validated chunk cannot find its `.part` and fails with IO).
- Existing final files are silently replaced (`removeItem` then `moveItem` on macOS; Android deletes then renames/copies). There is no prompt, auto-rename, or no-clobber policy.
- Staging is cleaned on complete/cancel, but **not** on ERROR or unexpected connection close; partial `.part` files and pre-created directories can remain under the hidden staging directory.
- No fsync before rename; no multi-file atomic transaction. Rename is per file.
- Hash is computed before streaming in a separate pass; if the source changes between hash and send, the receiver rejects with HASH_MISMATCH. There is no snapshot/stable-file guarantee.
- Sender does not wait for FILE_VERIFIED before sending the next file; ordering is preserved by the stream, and the receiver finalizes each file as its FILE_DONE arrives.
- `sendChunkAndWaitAck` wakes on ACK/cancel and uses a 60 s deadline; timeouts surface as a generic NSError (not a protocol ERROR code) and fail the session.

### 4.5 File operations/security

- Manifest paths are relative, `/`-separated; `PathSafety` rejects empty, absolute, NUL, and `..` segments, and normalizes `\` to `/` for validation. macOS does not reject `.` segments, and does not Unicode-normalize (NFC) paths. Backslashes in macOS filenames are treated as separators on the receiving side, so a macOS source filename containing `\` can be written under a different path by an Android receiver (Android's own manifest builder replaces `\` with `_`).
- Receiver writes only under the chosen destination's hidden staging directory; final writes are per-file renames into the destination. Lexical traversal is blocked; symlink-based escapes in pre-existing destination directories are not explicitly resolved/rejected.
- No TLS/authentication hardening (see §11/§12). The token is a UUID, not a verified pre-shared secret; the receiver adopts the sender's token and the sender's peer-token check is effectively vacuous.
- No logging of file contents; UI shows names/paths and QR payloads (including tokens) in the advanced panel. QR/payload text is sensitive local data.

### 4.6 Build/test (macOS)

Prereqs: macOS 13+, Xcode/CLT or Swift toolchain (package tools 5.9; tested with Swift 6.3.3). Run from `macos/OpenShareMac`:

```bash
swift build -c release          # verified success (Swift 6.3.3, temp scratch)
swift build                     # debug
swift test                      # CURRENTLY FAILS: "no tests found; create a target in the 'Tests' directory"
```

`Package.swift` declares no test target, so the existing `Tests/OpenShareCoreTests/ProtocolTests.swift` is not run by SwiftPM 6.x. The three assertions (path safety incl. `a//b.txt` rejection, chunk round-trip, frame JSON round-trip) are coherent; run them only after adding a test target (do not add one as part of a task unless asked).

Package/script:

```bash
cd macos/OpenShareMac && swift build -c release
./scripts/package-macos-dmg.sh     # builds, assembles .app, ad-hoc signs, creates build/macos/OpenShare-macOS-mvp-unsigned.dmg
```

The script `rm -rf`s `build/macos/OpenShare.app` before rebuilding. It writes a minimal Info.plist (id `com.openshare.mac`, version 1, 0.1.0-mvp, min 13.0, Bonjour `_openshare._tcp`, local-network/camera usage descriptions), copies the release binary and `AppIcon.icns`, ad-hoc signs (`codesign --sign -`), and creates a UDZO DMG. It does not Developer ID sign, notarize, staple, or add entitlements/hardened runtime. The checked-in `build/macos/OpenShare.app` is ad-hoc signed (verified), not notarized.

---

## 5. Android Engineering Guide

### 5.1 Entry points and lifecycle

- `MainActivity.onCreate` enables edge-to-edge and sets `OpenShareApp`.
- `OpenShareApp` wires permission launcher, pickers, scanner dialog, and `MainViewModel`; renders header, quick start, status, send cards, incoming offer, peers/hotspot, progress.
- `MainViewModel.start(preflightError:)` stops any previous server/session/discovery/hotspot, starts the foreground service, regenerates the token, resets progress, then dispatches Same Wi‑Fi or Hotspot.
- Same Wi‑Fi Receive: `ServerSocket(8765)` + NSD register; `accept()` on `Dispatchers.IO`; on accept, create a receiver `SessionController` and attach. One connection per Start; no accept loop.
- Same Wi‑Fi Send: NSD discover; `connectToPeer` builds the manifest from selected URIs, opens a client socket (15 s connect), creates a sender `SessionController`, attaches.
- Hotspot Receive: `HotspotHost.start` → on ready, start `ServerSocket(8765)`, show SSID/password/QR, accept one connection as receiver.
- Hotspot Send: only status guidance; the user joins the hotspot in system settings, selects files, scans the host QR (or pastes JSON), then `connectFromHotspotQr` builds the manifest and connects as sender.
- Accepting an incoming transfer: the only UI action is "Accept & Choose Save Folder", which opens an SAF tree picker and calls `acceptIncomingToChosenFolder(treeUri)`. That method accepts into `cacheDir/openshare-recv-<timestamp>` and stores the SAF tree in `pendingSaveTreeUri`; on COMPLETE, `copyCacheToTree` copies the verified cache tree to the SAF folder and deletes the cache root on success. If the copy fails, the session is already COMPLETE and staging was cleaned; the cache tree remains but there is no automatic retry/UI to copy it again (see §12).
- `stop()` cancels the session, closes the server, stops discovery/hotspot/foreground service, resets state. `onCleared` calls stop.

### 5.2 Discovery/hotspot

`NsdDiscovery`:

- Registers `_openshare._tcp.` with the service name and port; **no TXT records**. Discovers/resolves; builds `Peer(id/name = serviceName, host = info.host?.hostAddress, port)`. Resolution failures are silently ignored; no TXT/cap parsing; duplicate names overwrite in a `linkedMapOf`.

`HotspotHost`:

- Requires API 26+, calls `WifiManager.startLocalOnlyHotspot` with a main-looper Handler. On success reads `wifiConfiguration.SSID`/`preSharedKey`, resolves an IPv4 with heuristics (prefers `192.168.49.x` on ap/wlan/swlan, then `192.168.43.x`, then any private IPv4/first interface), creates `HotspotQrPayload(mode="hotspot", v=1, ssid, passphrase, host, port, token=UUID, name=Build.MODEL)`, and posts it to the main thread.
- Failure reasons map to explanatory messages (incompatible mode, tethering disallowed, generic, no channel). `SecurityException` advises granting nearby-device/Wi‑Fi/location permissions.
- The IP heuristic can select a non-hotspot interface (e.g., VPN/other private network) and has no verification that the chosen IP is the hotspot interface; the server binds all interfaces, so the QR host must be reachable from the joiner.
- There is no in-app Wi‑Fi join. The user must join the hotspot in system settings; Android's scanner treats a `WIFI:` QR as instructions only. macOS likewise requires manual Wi‑Fi joining.

### 5.3 Networking/framing/session

`FramedSocket` (`network/Framing.kt`):

- `DataOutputStream.writeInt(payload.size + 1)` (big-endian, includes type), write type byte, payload, flush. Reads an int, validates `1 ..< 1 MiB + 1`, reads one type byte, reads `len-1` payload. Unknown type maps to `ERROR` (causing failure) and invalid length returns null (read loop fails). `send` is synchronized.
- `ChunkCodec` uses a big-endian `ByteBuffer`: u16 UTF-8 file-id length, file-id, u64 chunk index, u8 flags (bit0 EOF), i32 CRC, data. `Crc32` is CRC-32/IEEE (polynomial 0xEDB88320), verified `0xcbf43926` for `"123456789"`.
- `Tls` is plain sockets: `clientSocket` 15 s connect, `serverSocket` with `reuseAddress`, TCP no-delay/keepalive/1 MiB buffers, `soTimeout = 0`.

`SessionController` (Kotlin) mirrors macOS:

1. Sender sends HELLO, then (150 ms or HELLO_OK) the offer; receiver adopts the sender token, ACKs, and waits. Receiver on HELLO checks version and, for SENDER, rejects a mismatched token with TOKEN_INVALID; for RECEIVER it overwrites the token with the peer token. As with macOS, the sender's check compares against its own token after the receiver adopts it, so it is not a real pre-shared authentication.
2. Offer → receiver `pendingOffer`/UI; sender waits. Accept creates the cache/staging dirs, preflights `destination.usableSpace` (cache volume), sends ACCEPT, state TRANSFERRING; on space failure sends DISK_FULL and fails. (The check is `usable in 1 until total`, so 0 free bytes is allowed, and it checks the cache, not the eventual SAF destination.)
3. Sender on ACCEPT launches `sendTransfer` on a daemon thread: for each file, SHA-256 via ContentResolver, open stream, 256 KiB chunks, per-chunk ACK wait (60 s, synchronized), FILE_DONE with SHA-256, progress; then VERIFYING. Zero-byte files send one empty EOF chunk.
4. Receiver on CHUNK writes `<entry.path>.part` in staging (append), checks CRC-32 (skip if 0), ACKs, progress; on FILE_DONE hashes the `.part`, compares, deletes any existing final file, renames/copies into the destination, sends FILE_VERIFIED, and when all files are verified sends COMPLETE, cleans staging, and emits complete. `onFileDone` does not re-run `PathSafety` (the chunk handler did; a missing `.part` causes IO failure).
5. Cancel sends CANCEL, closes, cleans staging, emits cancelled; CANCEL from peer cleans and fails; ERROR fails; connection close fails. Staging is not cleaned on ERROR/unexpected close (partial files can remain under `.openshare-staging-<id>`).
6. `sendTransfer` computes the hash before streaming (two passes for ContentResolver URIs) and stops at the manifest size/EOF. If the URI/content changes, hash mismatch fails the transfer. No resume/retry; per-chunk 60 s ACK timeout fails the session.
7. `onFileDone`/finalize replaces existing destination files silently (delete then rename/copy). No collision prompt/auto-rename. No fsync; per-file rename/copy, not a multi-file transaction.

Android-specific gaps:

- The receiver copies the verified tree to SAF only after COMPLETE and staging cleanup; the SAF volume free space is not preflighted. If the copy fails, the transfer is reported complete but the files are only in app cache (and the cache root is retained on failure), with no retry UI.
- `copyCacheToTree` walks the cache root, recreates directories/files via `DocumentsContract`, and deletes the cache root only on full success. It skips `.openshare-staging-*` directories (already cleaned). MIME is guessed from the extension (default `application/octet-stream`), not from ContentResolver metadata.
- `ManifestBuilder.fromUris` uses sanitized display names for loose files (slashes/backslashes → `_`) and a recursive SAF tree walk for folders; it skips unsafe paths. The root name defaults to "Transfer" unless passed (the app does not pass it). Duplicate loose-file basenames produce duplicate manifest paths, which can collide/overwrite on the receiver.
- `ManifestBuilder.sha256Hex` silently treats an unopenable URI as an empty file (digest of empty input) rather than failing; the subsequent transfer would fail hash verification, but the error is less clear.
- The foreground service is notification-only; `START_STICKY` may restart it without a session. Background/process-death reliability is not guaranteed; the UI says keep the app open.

### 5.4 Permissions/manifest

- Manifest permissions: INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE, CHANGE_WIFI_STATE, ACCESS_FINE_LOCATION, NEARBY_WIFI_DEVICES (`neverForLocation`), CAMERA, FOREGROUND_SERVICE, FOREGROUND_SERVICE_DATA_SYNC, POST_NOTIFICATIONS. `allowBackup=false`; exported MainActivity launcher; non-exported `dataSync` foreground service.
- `MainScreen` requests, before Start: Android 13+ `NEARBY_WIFI_DEVICES` + `POST_NOTIFICATIONS`; older `ACCESS_FINE_LOCATION`. Camera is requested only when the scanner opens. The Android 13+ list does **not** include `ACCESS_FINE_LOCATION` even though the manifest declares it and hotspot may require location; `contextPreflightMessage` only checks that location is enabled, not granted. Hotspot failures surface a message advising permissions; if the OS still denies, the user must grant it in app settings.
- Hotspot receive preflight requires Wi‑Fi ON and Location services ON (not necessarily permission granted). No runtime location permission request is made on 13+.

### 5.5 Build/test (Android)

Prereqs: JDK 17 (project target; JDK 21 works in this environment), Android SDK platform 35 (build-tools 36 present), `ANDROID_HOME` or `android/local.properties` (`sdk.dir`), Gradle 8.7 wrapper. From `android/`:

```bash
./gradlew assembleDebug
./gradlew assembleRelease
./gradlew assembleDebug assembleRelease   # what scripts/build-android-apk.sh runs
```

Verified: **BUILD SUCCESSFUL** (JDK 21, SDK 35, Gradle 8.7) with warnings: NSD `resolveService`/`host` deprecations, `WifiConfiguration.SSID/preSharedKey` deprecations, two Kotlin type-inference warnings in `SessionController.kt` (`optString(..., null)` branches), and a deprecated material icon. Outputs: `app/build/outputs/apk/debug/app-debug.apk` and `app/build/outputs/apk/release/app-release-unsigned.apk`.

- There are **no Android unit/instrumented tests** and no lint/format/test tasks configured. `assembleRelease` has no signing config, so the release APK is unsigned (verified: `apksigner verify` fails with missing manifest). Debug is debug-signed (verified CN=Android Debug).
- `scripts/build-android-apk.sh` copies `app/build/outputs/apk/release/app-release-unsigned.apk`; if you add a `signingConfigs` block, Gradle will emit `app-release.apk` and the script copy will fail. Update the script/name at the same time.
- The checked-in `build/android/*.apk` are prebuilt; the debug one is debug-signed, the release one is unsigned (verified with `apksigner`).
- No keystore.properties/signing config is tracked; `.gitignore` excludes keystores and `keystore.properties`.

## 6. Shared Transfer Protocol (v1) — actual wire behavior

Constants (`macos/OpenShareMac/Sources/Core/Protocol.swift`, `android/app/src/main/java/com/openshare/core/Protocol.kt`): version 1; service `_openshare._tcp.`; port 8765; max frame payload 1,048,576; chunk size 262,144.

### 6.1 Framing

```
uint32 big-endian length (includes the 1-byte type)
uint8 type
payload (length - 1)
```

- Length includes the type byte; max 1,048,577. Both sides enforce it. JSON controls are UTF‑8 JSON; chunks are binary.
- Frame types: HELLO 0x01, HELLO_ACK 0x02, TRANSFER_OFFER 0x03, ACCEPT 0x04, DECLINE 0x05, CHUNK 0x06, CHUNK_ACK 0x07, FILE_DONE 0x08, FILE_VERIFIED 0x09, COMPLETE 0x0A, CANCEL 0x0B, ERROR 0x0C, PING 0x0D, **PONG 0x0E**. (docs/protocol.md says 0x0D PING/PONG; code uses 0x0E for PONG.)

### 6.2 JSON messages (actual camelCase; docs use snake_case)

- HELLO: `{v, deviceId, deviceName, platform, token, caps}`.
- HELLO_ACK: `{ok, reason?}` (Android may include `"reason": null`; Swift omits nil).
- TRANSFER_OFFER: `{transferId, totalBytes, fileCount, rootName, entries:[...]}`.
- Entry: `{id, type:"file"|"dir", path, size?, sha256?, mtime?}`. The implementation sends `sha256:null`/`mtime:null` omitted for files (macOS JSONEncoder omits nil optionals; Android's manual JSON includes/nulls depending on org.json behavior, and both parsers accept missing/null).
- ACCEPT: `{transferId}`; DECLINE: `{transferId, reason?}`; CANCEL: `{reason?}`; ERROR: `{code, message}`.
- CHUNK_ACK: `{fileId, chunkIndex}`; FILE_DONE: `{fileId, sha256}`; FILE_VERIFIED: `{fileId}`; COMPLETE: `{transferId}`.
- Hotspot QR JSON: `{mode:"hotspot", v, ssid, passphrase?, host, port, token, name}` (Android `QrPayloadCodec` emits exactly these camelCase keys; macOS decodes the same).

**Important:** docs/protocol.md examples use snake_case (`transfer_id`, `total_bytes`, `file_count`, `root_name`). The actual wire uses camelCase. `shared/fixtures/sample-manifest.json` is snake_case, is not referenced by code/tests, and fails default decoding; it succeeds only with `keyDecodingStrategy = .convertFromSnakeCase`. Do not use the fixture as a compatibility test without mapping.

### 6.3 Chunk binary layout

```
uint16 big-endian file_id_len
uint8[file_id_len] file_id (UTF-8)
uint64 big-endian chunk_index
uint8 flags (bit0 = EOF)
uint32 big-endian CRC32 (IEEE, despite the field name crc32c)
data...
```

- Both implementations use big-endian; Swift reads/writes explicit big-endian scalars, Kotlin uses a big-endian `ByteBuffer`. Verified round-trip and CRC value.
- CRC covers `data` only. It is CRC-32/IEEE (0xEDB88320), not CRC-32C; verified `"123456789" → 0xcbf43926` (CRC-32C would be `0xe3069283`). Both platforms use the same algorithm, so they interoperate; an implementation following the docs' CRC-32C will reject their chunks.
- The receiver skips the CRC check when the stored CRC is 0 (treats it as absent). The final SHA-256 still protects the file; this is a theoretical per-chunk gap (~2^-32 per chunk).
- File IDs are UUID strings (36 bytes) and fit the u16 length. Keep IDs < 65535 UTF-8 bytes; Swift's `UInt16` cast would trap and Kotlin's `toShort()` would truncate otherwise.

### 6.4 Transfer semantics

- Sender sends HELLO then TRANSFER_OFFER; receiver ACKs HELLO, shows the offer, and on accept sends ACCEPT. Sender streams files sequentially, waiting for a per-chunk ACK (stop-and-wait; no window/batching). After each file it sends FILE_DONE with the SHA-256; receiver verifies the staged `.part`, moves/renames it into the final path, sends FILE_VERIFIED, and after the last file sends COMPLETE. Sender marks complete on COMPLETE.
- The sender does not wait for FILE_VERIFIED before the next file; stream ordering preserves correctness. The receiver does not use the manifest size for integrity (content hash + EOF); size is used for progress/EOF on the sender.
- Receiver preflight: macOS checks destination free space before accept; Android checks cache free space with an off-by-one (`usable in 1 until total`) and not the SAF destination. Both are best-effort.
- Collision policy is **silent replacement**, not the docs' "prompt or auto-rename": macOS removes the existing final file before moving; Android deletes/renames or copies over it. Directory entries are created before files (macOS at accept; Android in `acceptOffer`).
- Cancellation: local cancel sends CANCEL and cleans staging; peer CANCEL cleans and fails; ERROR/unexpected close fails but leaves staging (partial `.part`/dirs) in both. There is no resume or partial-file retry.

### 6.5 Cross-platform compatibility rules

Keep these identical or do not change one side alone:

1. Frame header: u32 big-endian length including type, u8 type, payload; max 1,048,577.
2. Frame type numeric values (including PONG 0x0E).
3. JSON keys and nullability: camelCase (`transferId`, `totalBytes`, `fileCount`, `rootName`, `sha256`, `mtime`, `fileId`, `chunkIndex`); optional nulls may be omitted or null on the wire, but parsers must accept both.
4. Chunk layout widths/order/endianness, u16 ID length, u64 index, flags bit0, u32 CRC.
5. CRC-32/IEEE polynomial and init/xor, not CRC-32C.
6. SHA-256 lowercase hex (both use `%02x`; sender/receiver compare case-insensitively on receive).
7. Manifest semantics: relative POSIX-style paths, files/dirs, IDs stable per transfer, fileCount = file entries (not all entries), totalBytes = file bytes.
8. Stop-and-wait ACK semantics and 60 s timeout (change together if altered).
9. Staging/finalization order: verify hash before replace/move; never expose unverified data at the final path.
10. Error codes are informational; both platforms send `ERROR` with `{code,message}` but the receiver often uses HASH_MISMATCH for CRC failures and does not consistently emit DISK_FULL/TIMEOUT/CANCELLED.

Known interoperability risks: JSON key naming/docs mismatch, CRC naming/algorithm mismatch, PONG 0x0E vs docs 0x0D, TXT/id/caps not used, path backslash semantics, silent overwrite, no TLS/auth, and no automated cross-platform conformance tests. Real-device Mac↔Android validation is required and has not been performed here.

---

## 7. End-to-End Execution Flows

### 7.1 Same Wi‑Fi, macOS receiver → macOS/Android sender

1. Mac Receive, Same Wi‑Fi, Start: `AppState.start` → `startReceiver` → `TLSService.listen(8765)` (plain TCP) + `DiscoveryService.startAdvertising` (Bonjour TXT v/name/port/caps, no id) → `.discovering`.
2. Sender (Mac or Android) starts in Send role. It browses/discovers, lists the peer, and the user selects files/folders and Connect. Mac `connect(to:)` builds the manifest and connects; Android `connectToPeer` builds the manifest and connects.
3. Sender sends HELLO; receiver adopts the token and sends HELLO_OK; sender sends TRANSFER_OFFER and enters `.awaitingAccept`.
4. Receiver shows the offer (file count, total bytes, root name, sender name). The user picks a destination (macOS NSOpenPanel; Android SAF tree picker). Receiver creates staging under the destination (macOS: hidden `.openshare-staging-<id>`; Android: `cacheDir/openshare-recv-<timestamp>/.openshare-staging-<id>`), creates directories, preflights space, sends ACCEPT.
5. Sender sends file chunks sequentially; per chunk it waits for CHUNK_ACK (60 s). Receiver appends to `.part`, verifies CRC-32, ACKs, updates progress.
6. After each file, sender sends FILE_DONE + SHA-256; receiver hashes the `.part`, compares, replaces any existing final file, renames it into the destination, sends FILE_VERIFIED. After the last file, receiver sends COMPLETE, cleans staging, and emits complete. Sender emits complete on COMPLETE.
7. Any decline sends DECLINE; cancel sends CANCEL/closes/cleans staging; ERROR/close fails. Errors leave staging in the ERROR/close path.

### 7.2 Android-hosted hotspot

1. Android Receive, Hotspot, Start: permission preflight (Wi‑Fi ON, location enabled), `HotspotHost.start` → `startLocalOnlyHotspot`; on ready it reads SSID/passphrase, picks an IPv4, creates a QR payload (UUID token, `Build.MODEL` name), starts `ServerSocket(8765)`, and shows SSID/password/QR. It then accepts one connection as a receiver.
2. Mac Send (or Android Send): the user selects files, scans the host's OpenShare QR (or pastes JSON), and taps Connect. Mac `ingestScannedPayload` decodes `HotspotQRPayload`, stores host/port/token, and `connectScannedHotspot` calls `connectManual` → sender session → manifest → plain TCP connect. Android `connectFromHotspotQr` does the same (for a JSON payload; a `WIFI:` QR only gives join instructions).
3. The user must have joined the hotspot Wi‑Fi in system settings (Mac has no in-app join; Android sender also relies on the system connection). The QR token is not independently validated by the host (it adopts the sender's HELLO token), so it is a bootstrap hint, not authentication.
4. The normal offer/accept/chunk/verify/finalize flow follows; the Android host is the receiver and ultimately copies the verified cache tree to the SAF folder chosen by the user (if the UI path is used) or keeps it in cache depending on the accept path. Mac receive in hotspot mode is refused; macOS hotspot hosting is not supported.

### 7.3 Cancellation/failure/cleanup

- Local cancel (both): send CANCEL, close, clean staging, emit cancelled. macOS `cancel` also stops keepalive; Android `cancel` closes/cleans and notifies the ACK lock.
- Peer cancel: receiver/sender cleans staging and fails/cancels; macOS sends no error code beyond the CANCEL handling; Android fails with "Cancelled by peer".
- ERROR: sender/receiver sends ERROR and fails; the peer fails on ERROR. Staging is **not** cleaned on ERROR in either implementation.
- Unexpected close: fail; staging remains (partial `.part` and pre-created directories) in both. macOS `onClose` fails unless locally cancelled; Android readLoop fails if still running.
- Disk full at accept: macOS sends DISK_FULL and fails before ACCEPT; Android sends DISK_FULL and fails. Space check after preflight is not exhaustive; finalize failures surface as IO_ERROR (or the platform's move error) and may leave staging.
- Chunk ACK timeout (60 s): sender fails; no retry/resume. The receiver may still have partial `.part` data; staging remains (unless the local side cancels).
- No overall idle/connect timeout on macOS; Android client connect is 15 s, server accept is blocking/infinite, and reads have `soTimeout = 0`. A silently dropped connection can hang until TCP keepalive/stack error or user Stop.
- On complete, staging is removed; final files remain. Android cache root remains for SAF copy and is deleted only after a successful copy; macOS final files are in the chosen destination.

## 8. Critical Engineering Invariants

1. **Protocol compatibility:** macOS and Android must keep frame type values, JSON key names/nullability, chunk layout/endianness, CRC algorithm (CRC-32/IEEE), SHA-256 hex, and manifest semantics identical. Changing one side alone breaks interop. Enforce with synchronized changes and a real Mac↔Android test.
2. **Receiver approval before delivery:** no file bytes are written to the final destination before the receiver explicitly accepts and (for Android) chooses a destination folder. macOS writes to hidden staging after ACCEPT; Android writes to cache after ACCEPT and copies to SAF only after COMPLETE. Do not bypass ACCEPT or auto-accept.
3. **Integrity before finalize:** per-file SHA-256 of the staged `.part` must match the sender's FILE_DONE hash before replacing/moving the final path. The CRC is per-chunk and not a substitute. Do not finalize on CRC alone.
4. **No unverified data at the final path:** writes go to staging/`.part`; rename/move happens only after verification. Do not stream directly to the final path. (Android's SAF copy after COMPLETE copies verified cache files, but the copy is not atomic per file and can fail; keep that in mind.)
5. **Path safety:** manifest paths and chunk paths must be relative, POSIX-separated, non-empty segments, no `..`, no absolute paths, no NUL. Validate on the sender when building the manifest and on the receiver when writing/accepting. Do not rely solely on the sender; the receiver re-checks chunks. Resolve/reject symlink escapes if hardening.
6. **Streaming/memory:** transfers must not load whole files into memory. Chunk size is 256 KiB; hashes stream in 1 MiB buffers. Do not replace streaming with whole-file reads; keep backpressure/ACK semantics (currently stop-and-wait) and large-file behavior.
7. **Frame limits:** keep chunk payloads such that frame length ≤ 1,048,577 including the type byte; keep file IDs < 65,535 UTF-8 bytes (u16). Do not increase chunk size without checking the frame limit and both decoders.
8. **Cancellation/cleanup:** local/peer cancel must close sockets, stop keepalives, and clean staging where implemented. Treat ERROR/unexpected close as leaving partial staging; document or improve cleanup. Do not leave final files unverified.
9. **Token/security truth:** do not document or implement claims of TLS/authentication unless actually added. The current token is a UUID, the receiver adopts the sender token, and there is no TLS. If adding TLS/authentication, implement server identity verification and real token validation on both sides and update docs/tests.
10. **UI/state consistency:** UI state must reflect the session state; disabling Start/Connect when no selection, showing the incoming offer before writing, and stopping the foreground service on terminal states. Android's SAF copy failure after COMPLETE is a known inconsistency; improve status/retry rather than claiming success.
11. **Build reproducibility:** Android release is unsigned and the script expects `app-release-unsigned.apk`; macOS is ad-hoc/not notarized. Do not claim distribution-grade signing/notarization. `swift test` currently runs no tests; adding a test target is a separate change.
12. **Platform APIs:** Android minSdk 26 (Local Only Hotspot), compile/target 35, Java 17; macOS 13+, Network.framework/NetService, SwiftUI, Vision/Core Image. Do not introduce APIs below these levels or assume TLS APIs exist.

---

## 9. Coding Conventions (observed)

### Swift/macOS

- Swift 5.9 tools, macOS 13; `Foundation`, `Combine`, `AppKit`, `Network`, `CryptoKit`, SwiftUI, Vision, AVFoundation.
- Naming: `UpperCamelCase` types, `lowerCamelCase` functions/properties, constants `static let` (`ProtocolInfo.defaultPort`, `maxFramePayload`, `chunkSize`), enums with raw/string cases (`TransferMode`, `Role`, `SessionState`, `FrameType`). `TransferMode`/`Role` use non-ASCII "Wi‑Fi" in raw values; match UI strings if changing.
- Error handling: `throws`/`LocalizedError` (`TransferError`, `ProtocolErrorCode`); callbacks are optional closures, often with `DispatchQueue.main.async` or `Task { @MainActor in }`; sessions use a dedicated `DispatchQueue` for sends and the Network receive queue for inbound frames.
- Concurrency: `@MainActor` on `AppState`; `SessionController` is not an actor and uses a `DispatchQueue` plus main-thread callbacks; do not assume thread-safe mutable state without synchronization. Android uses coroutines/`viewModelScope` + daemon threads for sockets.
- Logging: print/NSLog is not used for transfer data; UI status strings carry errors. No structured logging or log levels.
- Tests: XCTest in `Tests/OpenShareCoreTests`, but not declared in Package.swift. Prefer pure functions (`PathSafety`, codecs) for testability; there is no test target yet.
- Formatting: no swiftlint/swift-format config; keep lines reasonably short and consistent with surrounding code.

### Kotlin/Android

- Kotlin 2.0, Compose Material 3, AndroidX. Naming: `UpperCamelCase` types/data classes, `lowerCamelCase` functions/properties, constants `const val`/`VAL`, enums with `Role`/`State`/`FrameType`/`ProtocolErrorCode`. JSON field names are camelCase, matching Swift.
- Coroutines: `viewModelScope` for UI/start logic, `Dispatchers.IO` for sockets/files, daemon `thread`s for socket read/send/keepalive in `SessionController`; `AtomicBoolean`/`synchronized`/`@Volatile` for cancellation/ACK state. No Flow/StateFlow in the session layer (plain lambdas/mutable state).
- Error handling: try/catch around socket/file operations, `safeOn*` wrappers that swallow callback exceptions, `Result` not used; messages via strings. `ProtocolErrorCode` for wire codes.
- Concurrency: `FramedSocket.send` synchronized; ACK state under `synchronized(ackLock)` with `wait/notifyAll`; sender/receiver/keepalive on separate daemon threads. Shared `receiveState`/`pendingOffer` are not volatile; cross-thread visibility relies on socket ordering (latent race risk; see §12).
- Logging: `Log` is not used; status strings and UI. No sensitive logging, but QR/payload/token text can appear in UI.
- Tests: none. No ktlint/detekt/Compose compiler metrics config. Dependencies are pinned in `android/app/build.gradle.kts`; no version catalog.
- Formatting: no ktlint/spotless config; keep Kotlin style consistent (4 spaces, trailing commas in some places, `val`/`fun` etc.).

### Shared conventions

- Protocol model names must map to camelCase JSON; when adding fields, add to both `Protocol.swift` and `Protocol.kt` (or Android's manual JSON/parse functions) and to `docs/protocol.md`.
- Use `PathSafety` for all relative paths; never concatenate untrusted paths directly.
- Use SHA-256 for file integrity; keep hex lowercase (compare case-insensitively).
- Keep chunk size/frame limits/constants synchronized; document any change.

## 10. Build, Test and Validation Commands

### macOS

Prereqs: macOS 13+, Xcode/CLT or Swift 5.9+ (tested 6.3.3). Run from `macos/OpenShareMac`:

```bash
swift build -c release          # verified: succeeds with Swift 6.3.3 (temp scratch)
swift build                     # debug build (same code)
swift test                      # FAILS: no tests found (Package.swift has no test target)
```

Package app/DMG (run from repo root):

```bash
./scripts/package-macos-dmg.sh
# or: cd macos/OpenShareMac && swift build -c release
```

Outputs: `build/macos/OpenShare.app`, `build/macos/OpenShare-macOS-mvp-unsigned.dmg`. The script ad-hoc signs and does not notarize. `swift test` will remain "no tests found" unless `Package.swift` declares a test target (do not modify it for this task).

### Android

Prereqs: JDK 17 target (21 works here), Android SDK platform 35 (build-tools 36 present), `ANDROID_HOME` or `android/local.properties` with `sdk.dir`, Gradle 8.7 wrapper. Run from `android/`:

```bash
./gradlew assembleDebug
./gradlew assembleRelease
./gradlew assembleDebug assembleRelease   # script equivalent
```

Outputs: `app/build/outputs/apk/debug/app-debug.apk`, `app/build/outputs/apk/release/app-release-unsigned.apk`. The scripts copy them to `build/android/OpenShare-android-debug.apk` and `OpenShare-android-release-unsigned.apk`.

Verified: `./gradlew assembleDebug assembleRelease` → BUILD SUCCESSFUL (JDK 21, SDK 35, Gradle 8.7), with deprecation/type-inference warnings noted in §5.5. `apksigner verify`: debug OK (Android Debug cert); release does not verify (unsigned). No test/lint tasks exist.

### Repository-wide

```bash
./scripts/build-all.sh       # macOS package + Android debug/release, copies APKs (rebuilds; modifies build/)
./scripts/build-android-apk.sh
./scripts/package-macos-dmg.sh
```

`./scripts/build-all.sh` requires both toolchains; the macOS script `rm -rf`s its output app dir. The scripts are the documented build paths; manual Gradle/Swift commands above are equivalent. Environment: `ANDROID_HOME`/`local.properties` for Android; Xcode/CLT for macOS. No env vars are required for the macOS build. No CI workflows are present in the repo.

### Verification actually performed (2026-12-31)

- macOS `swift build -c release` (scratch `/tmp/openshare-build/release`): success.
- macOS `swift test`: fails with "no tests found; create a target in the 'Tests' directory"; `--enable-test-discovery` also reports no tests. The 3 assertions were not run by the repo.
- Android `./gradlew assembleDebug assembleRelease`: BUILD SUCCESSFUL (warnings as noted); APK outputs produced.
- `apksigner verify`: debug verifies (Android Debug), release does not (unsigned).
- `codesign -dv` on `build/macos/OpenShare.app`: ad-hoc, identifier `com.openshare.mac`, not notarized.
- CRC-32 empirical check in a temp Swift harness: `"123456789"` → `0xcbf43926` (CRC-32/IEEE, not CRC-32C).
- JSON encoding check: actual `TransferOffer` JSON uses camelCase and omits nil optionals; the snake_case fixture fails default decoding and succeeds with `.convertFromSnakeCase`.
- Real-device Mac↔Android transfer, hotspot hosting/joining, permissions, backgrounding, and large-file behavior were **not** executed.

---

## 11. Security and Reliability Requirements

Current guarantees (verified from code):

- Receiver explicit acceptance is required before staging/final writes; the sender waits for ACCEPT before sending.
- Per-chunk CRC-32 and per-file SHA-256 verification before finalize; SHA-256 is computed by the sender and re-computed by the receiver.
- Lexically safe relative paths (no `..`/absolute/NUL/empty segments) on manifest and chunk paths; staging is under the chosen destination (macOS) or app cache (Android).
- Plain TCP with no TLS/certificate/pinning; no real authentication (token is a UUID and the receiver adopts the sender token); no encryption of data/metadata; anyone who can observe the local traffic can read it, and an on-path peer can impersonate/modify unless the user accepts a malicious offer.
- No rate limits, maximum file count/size, or bandwidth limits; no resume; no background guarantees.
- Staging is cleaned on complete/cancel but not on ERROR/unexpected close; partial data may remain.
- macOS app is ad-hoc signed/not sandboxed in the built artifact; Android is debug/unsigned-release depending on the APK; neither is a distribution-grade secure build.

Required before claiming security/reliability improvements:

1. Add real TLS (server identity/trust strategy) or explicitly document plain TCP as the accepted risk; do not claim TLS without code.
2. Implement real authentication if needed: generate/verify tokens on the authoritative side, validate expiry/scope, and do not let the receiver silently adopt the sender token. Add tests for token mismatch/version mismatch.
3. Enforce per-file size/count and destination free-space checks, including the SAF destination on Android; handle copy failures with retry/status and preserve/clean data deliberately.
4. Add tests for path traversal, CRC/framing boundaries, zero-length files, hash mismatch, cancel/cleanup, and cross-platform fixture/vector compatibility; wire the Swift test target and add Android tests.
5. Decide collision policy (prompt/auto-rename/no-clobber) and implement consistently on both sides; do not silently overwrite if that is not intended.
6. Handle symlinks and staging permissions; do not follow symlinks out of the destination if that is not intended.

## 12. Known Limitations and Technical Debt

Verified limitations (code/docs):

- **No TLS** on either platform, despite `docs/protocol.md`/`docs/architecture.md` saying TLS is required. Plain TCP; tokens/file contents are cleartext. `MainScreen.kt` footer admits "Plain TCP (no TLS)"; `IMPLEMENTATION_STATUS.md` admits no TLS.
- **No effective authentication**: tokens are UUIDs (not base64url/≥128-bit formatted as documented), the receiver adopts the sender token, and the sender's peer-token check is against its own token after adoption. Hotspot QR token is not validated by the host. No expiry/scope.
- **TXT/id/caps not used**: macOS advertises v/name/port/caps but no id and does not parse TXT; Android registers no TXT and does not read TXT. Peer ID is the service name.
- **Fixture/docs JSON mismatch**: actual JSON is camelCase; docs/fixture are snake_case; the fixture is unused and fails default decoding. `PONG` is 0x0E, docs say 0x0D. CRC is CRC-32/IEEE, docs say CRC-32C.
- **Collision policy silent overwrite**, not prompt/auto-rename; no no-clobber option.
- **Staging cleanup gaps**: ERROR/unexpected close leaves partial staging; macOS `fail` doesn't clean; Android `fail` doesn't clean (cancel/CANCEL do). Android COMPLETE cleans staging before the SAF copy; if the copy fails, files are only in cache and there is no retry UI; the session is already COMPLETE. The SAF destination is not preflighted (Android checks cache space).
- **No resume/retry**, no overall idle timeout; per-chunk ACK timeout 60 s fails the session; keepalive has no PONG timeout; macOS has no connect/idle timeout; Android server accept blocks indefinitely and reads have infinite timeout.
- **Background/process-death**: Android foreground service is notification-only and does not hold sockets; the UI says keep the app open. macOS has no background/termination handling; abrupt quit leaves staging.
- **macOS hotspot hosting refused**; Android hotspot requires system Wi‑Fi join by the user (no in-app join), and the IPv4 heuristic may pick a non-hotspot interface. Android 13+ start permissions omit ACCESS_FINE_LOCATION although the manifest declares it and hotspot may require it; preflight checks location enabled, not granted.
- **Android receive path**: always accepts into app cache, then copies to SAF after COMPLETE; SAF copy uses extension-guessed MIME, deletes the cache root only on full success, and no retry. `ManifestBuilder` treats unopenable URIs as empty files; duplicate loose-file basenames can collide. Android receiver accepts one connection per Start.
- **macOS accept flow**: if the destination picker is cancelled, the offer remains; if `acceptOffer` fails (disk full), the incoming offer is cleared and the session fails, with no retry/decline UI. Existing final files are replaced silently. No fsync/multi-file atomicity. Backslashes in macOS filenames can be reinterpreted by an Android receiver; `.` segments are allowed by `PathSafety`; symlink escapes are not explicitly handled.
- **Testing**: no runnable test suite. The 3 Swift assertions exist but are not declared in Package.swift (`swift test` finds no tests); there are no Android tests, no integration/protocol conformance tests, and the fixture is unused. Real-device validation is outstanding (Mac↔Android, both modes, accept/decline/cancel, large files, permissions, background).
- **Docs staleness**: `macos/README.md` and `android/README.md` describe skeletons/TODOs that are no longer accurate; `docs/protocol.md`/`docs/architecture.md` say TLS; `IMPLEMENTATION_STATUS.md` says SAF writes to external storage (it is app cache) and names a nonexistent DMG (`OpenShare-MacOS-...` vs actual `OpenShare-macOS-...`).
- **Build/packaging**: macOS ad-hoc/not notarized, no entitlements/hardened runtime/Xcode target; Android release unsigned, script assumes the unsigned filename, no signing config; prebuilt `build/` artifacts are test-only. No CI.

Unverified/unknown:

- Real-device interoperability, large-file/folder transfers over real Wi‑Fi/hotspot, AP-isolation behavior, iOS/Windows (not supported), Bluetooth/resume (not implemented), exact background behavior on specific devices/OS versions, and whether any production signing/notarization setup exists outside this repo.
- The three Swift assertions were not executed by the repo build; a temporary harness confirmed the CRC and JSON facts, but not the XCTest suite itself in place.
- The tracked `build/` artifacts may be older than the current source; rebuilt APKs were produced in `android/app/build` during validation, but `build/android` copies were not refreshed by the script.

---

## 13. Change-Specific Guidance

| Change | Files to touch | Validate |
|---|---|---|
| macOS UI/flow | `macos/OpenShareMac/Sources/App/AppState.swift`, `macos/OpenShareMac/Sources/UI/ContentView.swift`, `macos/OpenShareMac/Sources/UI/Theme.swift` | Build; exercise start/stop/accept/decline/cancel; check state/progress/timers |
| Android UI/flow | `android/app/src/main/java/com/openshare/ui/MainViewModel.kt`, `android/app/src/main/java/com/openshare/ui/MainScreen.kt`, `android/app/src/main/java/com/openshare/ui/QrScan.kt`, `android/app/src/main/java/com/openshare/ui/Theme.kt` | `assembleDebug`; exercise permissions, pickers, accept folder, QR scan/paste, progress |
| Protocol/frame/codec | `macos/OpenShareMac/Sources/Core/Protocol.swift`, `android/app/src/main/java/com/openshare/core/Protocol.kt` + `android/app/src/main/java/com/openshare/network/Framing.kt`, `docs/protocol.md` | Build both; add/update vectors; test round-trip, lengths/endianness, CRC, optional/null JSON, PONG 0x0E, camelCase keys |
| Manifest/listing | `macos/OpenShareMac/Sources/Transfer/TransferEngine.swift`; `android/app/src/main/java/com/openshare/transfer/ManifestBuilder.kt` | Folders/empty dirs/loose files/duplicate names/unsafe names; fileCount/totalBytes; receiver path checks |
| Sending | `macos/OpenShareMac/Sources/Session/SessionController.swift`/`macos/OpenShareMac/Sources/Transfer/TransferEngine.swift`; `android/app/src/main/java/com/openshare/session/SessionController.kt` | Large files/zero-byte files; per-chunk ACK/timeout; hash mismatch; cancellation |
| Receiving/finalize | `macos/OpenShareMac/Sources/Session/SessionController.swift` (`handleChunk`/`verifyAndFinalize`/`acceptOffer`); `android/app/src/main/java/com/openshare/session/SessionController.kt` (`onChunk`/`onFileDone`/`acceptOffer`) | Hash mismatch, existing files, disk full, cancel/error cleanup, SAF copy failure (Android) |
| Discovery | `macos/OpenShareMac/Sources/Discovery/DiscoveryService.swift`; `android/app/src/main/java/com/openshare/discovery/NsdDiscovery.kt` | Peer appears/resolves/removes; TXT assumptions; AP isolation; duplicate names |
| Hotspot/QR | `android/app/src/main/java/com/openshare/hotspot/HotspotHost.kt`, `android/app/src/main/java/com/openshare/ui/MainViewModel.kt`, `android/app/src/main/java/com/openshare/qr/QrPayloadCodec.kt`; `macos/OpenShareMac/Sources/App/AppState.swift`, `macos/OpenShareMac/Sources/UI/QRCodeViews.swift` | API 26+ behavior, SSID/passphrase, IP choice, QR round-trip, system `WIFI:` QR, manual join, token behavior |
| Permissions | `android/app/src/main/AndroidManifest.xml`, `android/app/src/main/java/com/openshare/ui/MainScreen.kt`, `android/app/src/main/java/com/openshare/hotspot/HotspotHost.kt` | Runtime prompts on 13+/older, location/nearby/notification/camera, denial paths |
| Packaging | `scripts/*`, `macos/OpenShareMac/Package.swift`, `android/app/build.gradle.kts`, `android/build.gradle.kts` | Build both; verify outputs/signatures; update script filenames if signing is added; do not claim notarization |

Before any protocol change, trace both `HELLO`/offer/accept/chunk/done/verify/complete/cancel paths and both JSON encoders/parsers. Before any storage change, re-read path validation, staging cleanup, finalize order, and disk preflight on both sides.

---

## 14. Mandatory AI Agent Workflow

Every future AI coding agent working in this repository must follow this workflow.

**Before coding**

1. Read this `AGENTS.md` completely.
2. Inspect the relevant implementation; do not trust `README.md`/`docs/*.md` over code.
3. Trace dependencies and callers; identify cross-platform impact.
4. Check protocol and architectural invariants (§8), especially frame types, camelCase JSON, CRC-32, stop-and-wait ACK, staging/finalize order, and path safety.
5. Understand existing tests (none runnable) and the build commands (§10).
6. Formulate a concise implementation plan and identify the exact files to change.

**During coding**

1. Make the smallest appropriate change; preserve existing architectural conventions.
2. Avoid unnecessary dependencies and duplicated functionality.
3. Keep macOS and Android protocol compatibility; change both sides together if the wire contract changes.
4. Preserve streaming and integrity guarantees; do not buffer whole files or finalize before SHA-256 verification.
5. Handle errors and cancellation correctly; clean staging only where the current contract says to, and do not claim cleanup that does not exist.
6. Add or update relevant tests when a test target/suite is added; do not claim a test passed without running it.

**After coding**

1. Review the complete diff and check for unintended modifications.
2. Run relevant builds (`swift build -c release`, `./gradlew assembleDebug` or `assembleDebug assembleRelease`) and any available tests.
3. Validate protocol compatibility when applicable (both decoders/encoders, frame lengths/endianness, CRC, JSON keys/nullability).
4. Review security and reliability implications (plain TCP, token handling, collisions, cleanup, disk space, SAF copy).
5. Report exactly what was verified and what could not be verified; never claim successful validation without evidence.
6. Do not modify source/build/config/docs unless the task requires it; do not commit or reset unless explicitly asked.

**Final validation of this document** (already performed during creation): every referenced path exists; commands were checked against scripts/config; class/method names were checked against source; protocol descriptions were checked against both implementations; no design intention is described as implemented; no subsystem was omitted; there are no internal contradictions; and only `AGENTS.md` was added (no source/config changes).