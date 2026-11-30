# BPB VPN Desktop 2 (experimental)

Experimental Kotlin/Dart rewrite of the BPB VPN desktop client. `metadata.json` describes an anti-censorship VPN client involving Xray, VLESS, VMess, WARP, TLS fragmentation, noise obfuscation and Cloudflare Worker routing. **Scope caveat:** `ROADMAP.md` presents native Xray/tun2socks binding, real Xray gRPC telemetry, free-backend rotation, reverse tunnels and on-device adaptive policy as future engineering phases; this repository is a partial/experimental implementation, not a finished client.

## What the sources show

- Android app (`app/src/main/java/com/example/`): `service/BpbVpnService.kt` runs an Android `VpnService` with a local protected SOCKS5/HTTP forwarder (`LocalProxyEngine`), IPv6 leak blocking, pinned DNS, per-app split tunnelling and no `allowBypass()`; `service/VpnController.kt` exposes connection state, bandwidth stats and logs; other services include `ConfigGenerator`, `UriParser`, `QrCodeDecoder`, `CleanIpScanner`, `MtuScanner`, `NetworkSpeedTester`, `SpeedTestApi` and `BatteryDrainMonitor`.
- Models include `ServerProfile`, `RoutingConfig`, `AntiCensorshipConfig` and `VpnState`. `data/AppDatabase.kt` / `ServerDao.kt` are Room-based; `data/AppPreferencesRepository.kt` uses preferences; `data/DefaultServers.kt` lists example Cloudflare Worker, VLESS Reality and WARP profiles with fictional credentials.
- Compose UI: `ui/screens/` contains Home, Servers, Routing, AntiCensorship, Logs and Settings screens; `ui/dialogs/` contains add-server, QR scanner, setup wizard, speed-test and VPN consent dialogs. Unit/Robolectric and functional tests are present under `app/src/test/` and `app/src/androidTest/`.
- Flutter/Dart side (`lib/`): `services/vpn_channel.dart` bridges Android method/event channels (`com.bpb.vpn/service`, logs, status, throughput) and a Windows `DesktopVpnController`; `services/desktop_vpn_controller.dart` launches `bpb-xray.exe` and configures the Windows proxy; `ui/` has home, servers and settings pages plus a `fl_chart` speed chart. `web/components/SpeedChart.tsx` is the only web file.

## Stack / build config

`app/build.gradle.kts`: Kotlin 2.2.10, AGP 9.1.1, Jetpack Compose, Room, KSP, OkHttp/Retrofit/Moshi, ZXing and ML Kit barcode scanning, Firebase AI/AppCheck. `applicationId` is `com.aistudio.bpbvpn.xrzqva`, `minSdk` 24, `targetSdk` 36. `gradle/wrapper/gradle-wrapper.properties` pins Gradle 9.3.1, but **no `gradle-wrapper.jar` is committed**, so `./gradlew` is not runnable as checked in. The Dart UI imports Flutter/`fl_chart`, but no `pubspec.yaml`, Flutter platform runner or `bpb-xray.exe` binary is in the tree, so the desktop part cannot be built from this repository as-is.

## Build and run

Use Android Studio or a local Gradle 9.3.1 installation for the Android module (generate wrapper files first if you want `./gradlew`). Release signing expects `KEYSTORE_PATH` (default `${rootDir}/my-upload-key.jks`), `STORE_PASSWORD` and `KEY_PASSWORD`, alias `upload`; debug builds reference `${rootDir}/debug.keystore`, which is not committed. The google-services plugin is applied with `MissingGoogleServicesStrategy.WARN`. No build for the Flutter/desktop side is defined in this repository.

## Environment / config

The Secrets Gradle plugin reads `.env` with `.env.example` as defaults. `.env.example` contains only a commented-out `GEMINI_API_KEY=MY_GEMINI_API_KEY` placeholder. No `.env` file is committed.

## Status

At documentation time: default branch `main`, not a fork, not archived, and no license detected by the GitHub API. This README and an MIT `LICENSE` (Copyright 2026 Iman Manati) were added via the GitHub API; no build or tests were run as part of this documentation pass. The roadmap items listed in `ROADMAP.md` are plans, not verified features.
