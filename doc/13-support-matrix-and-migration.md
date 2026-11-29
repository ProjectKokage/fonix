# 13. Support Matrix and Migration

This document separates implemented source paths from evidence-backed support.
It is deliberately conservative: compilation, archive inspection, and a
synthetic package do not establish that a final application loads and runs on
the target.

## 13.1 Status vocabulary

| Status | Meaning |
| --- | --- |
| Implemented | The closed Dart/shim/build path exists and has source-level tests. |
| Cross-built | Target bytes were produced and statically audited on another host. |
| Target-tested | The named runtime/model path executed on the target host or device. |
| Final-app tested | The packaged application bytes were audited, loaded, and exercised. |
| Provider-qualified | Assignment, parity, fallback, cache, and relevant measurements exist for an exact provider/model/device tuple. |
| Scoped pre-1.0 candidate | Every exact advertised target/provider gate and its licensing, signing, security, and packaging requirements passed; excluded rows remain explicitly unsupported. |
| Release-ready / 1.0 | Every Tier-1 target and advertised provider gate, licensing, signing, security, and packaging requirement passed, including the Windows target-host lane. |

Fonix is not currently a scoped pre-1.0 candidate or release-ready. No row may
be promoted by inference from a lower status. Windows x64 remains a Tier-1
target while its target-host lane is deferred; changing that tier requires a
separate product decision.

## 13.2 Baseline platform matrix

The lock-selected baseline is ONNX Runtime 1.28.0 with C API 27 and shim ABI 1.
Every dated result in this table and in 13.3 was obtained with the ONNX
Runtime 1.27.1 artifacts; [the 1.28.0 evidence](#evidence-with-onnx-runtime-1280)
below lists what has and has not been repeated.

| Target | Locked baseline | Highest current evidence | Missing before a support claim |
| --- | --- | --- | --- |
| macOS arm64, minimum 14.0 | bundled CPU | Final-app tested with both a freshly generated gate app and the committed public-API reference `.app`, exact packaged bytes, and numeric CPU inference | Consistent distribution signing, removal/review of the local ad-hoc library-validation exception, notarization, and distribution packaging |
| iOS arm64 device, minimum 15.1 | linked CPU | Complete reference gate `PASS (2026-08-07)`: unsigned arm64 Release app with a closed static audit; root app/executable unsigned, no provisioning profile, and three exact teamless ad-hoc nested frameworks; no separately packaged raw ORT Mach-O or audited load-command dependency; packaged shim bound to prepackage hook output | No physical-device execution. Signing/provisioning, device load/inference/lifecycle, IPA/App Store distribution, build-time exactly-one-archive proof, and provider qualification remain open |
| iOS arm64 simulator, minimum 15.1 | linked CPU | Complete reference gate `PASS (2026-08-07)`: two consecutive Debug builds and exact install-transport identity on an arm64-capable iPhone 17 Pro/iOS 26.5 simulator; every path/byte and the Runner executable bit remain bound while only the three exact framework executable bits are normalized; ORT 1.27.1 CPU output `[1,4,9,16,25,36]`, full assignment, double close, process settlement, and uninstall | Exact-simulator functional evidence only. Simulator Release, another tuple, physical device, approved signing/distribution, iOS CoreML/XNNPACK/GPU/Neural Engine qualification, and performance remain open |
| iOS x86_64 simulator, minimum 15.1 | linked CPU | Provisioned build-hook test `PASS (2026-08-09)` on a macOS arm64 host: the exact pinned universal simulator member produced an x86_64 shim with minimum iOS 15.1, the x86_64 artifact identity, the closed exports, and no unresolved `OrtGetApiBase` | Final-app audit, installation, lifecycle, inference, provider qualification, performance, and signing/distribution remain open; x86_64 device and Mac Catalyst are not locked |
| Android arm64-v8a, API 24 | application-owned locked `cpu` artifact with compiled XNNPACK or sherpa-owned process shim | Final-app tested for the application-owned path: independent development-signed R8 Release APK/AAB audits and installed APK inference for the CPU and closed XNNPACK functional profiles on an API 35 arm64/4096-byte emulator. The sherpa-owned path has an exact commit-bound static audit and a passing four-record schema-2 matrix for both load orders on API 35 arm64 4 KiB/16 KiB emulators against one release-minified APK | API 24 execution, physical device, installed AAB-derived splits, x86_64, physical-device/performance/thermal XNNPACK qualification, and distribution signing; QNN is deferred |
| Android x86_64, API 24 | application-owned CPU or sherpa-owned process shim | NDK cross-build, ELF/16 KiB static audit, and synthetic final native inventory | Flutter APK/AAB, emulator runtime/inference, sherpa coexistence, and release/R8 |
| Linux x86_64, glibc 2.27 | bundled CPU | GNU-versioned shim cross-built and statically audited; committed Flutter reference scaffold plus final-tree/ELF/hook-provenance gate implemented and synthetically tested on macOS arm64 | Exact Ubuntu 18.04.6/glibc 2.27 Release build, auditor PASS, clean target-host executable/package load, and real inference |
| Linux arm64, glibc 2.27 | bundled CPU | Cross-built and statically audited | Clean target-host executable/package load and real inference |
| Windows x64, Windows 10 (Tier-1) | bundled CPU | Cross-built PE/DLL layout and Windows shim-contract CI path | Deferred until a Windows environment exists: all target-host CPU/provider qualification, clean final-application/package load, real inference, installer/DLL-search evidence, and clean-machine validation |

macOS x86_64, Windows arm64, Android armeabi-v7a, and every unlisted tuple
have no locked baseline artifact and are not supported by this snapshot.

### Evidence with ONNX Runtime 1.28.0

The lock moved from 1.27.1 to 1.28.0 on 2026-11-23, and all nine tuples now
take their library from the one NuGet package. On that date, on a macOS 27.0.1
arm64 host, these ran against the 1.28.0 artifacts and passed:

- `tool/ci/check_macos_runtime.py` on the macOS library: bytes, Mach-O layout,
  dependencies, exports, provider inventory, and embedded signature;
- the 30 native POSIX CTests and both standalone Phase-3 fixture CTests
  against the real macOS runtime;
- the Dart suite with the real runtime, the built shim, the strict fake
  runtimes, and the offline cache: 290 passed, 2 skipped (the Linux-host
  `readelf` test and, in that run, the Zig cross-build). It covers CPU
  inference, CoreML `CPUOnly` assignment and parity, worker isolates, the
  bundled macOS and Android hooks, and the linked iOS hook for all three
  tuples;
- the Zig cross-build and static audit of the Linux x86_64/arm64 and Windows
  x64 bundles, run separately;
- the example application's 78 Flutter tests.

The reference-application gates pin Flutter 3.47.0-0.1.pre (the iOS gate also
Xcode 26.6). That host had Flutter 3.50.0 and Xcode 27.2, so the gates refused
to run. The example was instead built from an external copy with that
toolchain and exercised by hand. These are functional checks, not
reference-gate results:

- macOS: a Release build passed `tool/ci/audit_apple_application.py` with its
  CPU probe (`signature-verified-package-audit`, `cpuInference: passed`).
- iOS Simulator: a Debug build on an iPhone 17 Pro / iOS 26.5 arm64 simulator
  returned the passing receipt for a fresh challenge and its process ID:
  ORT 1.28.0, linked, wrapper-owned, CPU, output `[1,4,9,16,25,36]`, full
  assignment, double close.
- Android emulator: a Debug APK on an API 35 arm64 emulator with 16384-byte
  pages returned the passing CPU receipt: ORT 1.28.0, application-owned
  bundled, output `[1,4,9,16,25,36]`, full assignment, double close. A
  one-off byte comparison of the APK's `libonnxruntime.so` with the locked
  library found every `PT_LOAD` segment identical; the Android auditor, which
  owns that check, was not run.

The Android XNNPACK profile failed in that same Debug/16 KiB/Flutter 3.50
setup with `OrtProviderEvidenceException`. A control build from the 1.27.1
lock failed identically, so the failure does not come from the runtime move.
Its cause is in the example: the strict-fallback step caught the exception
type a rejected fallback had before worker protocol version 5, so the
rejection it requires ended the run. That fix is a separate change, and the
profile has not been re-run on 1.28.0 with it.

Not repeated with 1.28.0: the macOS, iOS, and Android reference-application
gates under their pinned toolchains (Release and R8 builds, AAB, the exact
install-identity and signature audits), the iOS device static audit, the
Android XNNPACK functional profile, and the Linux gate. The sherpa-owned
Android evidence does not depend on the packaged runtime, because that mode
uses sherpa's library. Until the gates run again, the rows above describe
1.27.1, and no reference-gate or provider result may be claimed for 1.28.0.

The iOS gate also pins two digests of the linked shim's section bytes
(`_IOS_NORMALIZED_RUNTIME_FIELDS_SHA256` in
`tool/ci/run_ios_reference_app_gate.py`). They were measured with 1.27.1 and
change with the linked runtime, so the gate fails closed until both are
re-pinned from a gate build under its pinned toolchain. The Apple auditor's
dependency and load-command digests were not re-measured either.

The [September 28 SDK 27.0 consumer qualification](evidence/2026-09-28-ios27-consumer.md)
adds a strict arm64 iOS 27.0 Simulator CPU receipt and an unsigned Kokage
arm64 device package audit through the explicit `consumer-ios27` profile.
For Xcode 27.2 / iOS SDK 27.2 / Flutter 3.50 consumers, `consumer-ios27.2`
separately checks the exact SDK 27.2 / `LD 27106.1` shim metadata and iOS 15
hook contract, and consumer profiles accept unlinked zero-code zero-symbol
static-framework privacy stubs (`minos 100.0` with `PrivacyInfo.xcprivacy`).
The device result remains static-only; the historical reference profile and
physical-device, provider, performance, and distribution gaps remain unchanged.

## 13.3 Execution-provider matrix

| Provider | Configuration path | Highest current evidence | Qualification boundary |
| --- | --- | --- | --- |
| CPU | implicit or explicit last provider | Exact ORT 1.27.1 CPU inference and full-assignment receipts through the packaged public-API app on macOS arm64 and the application-owned Android arm64 APK on the named API 35/4 KiB emulator; linked iOS arm64 Debug simulator gate result: `PASS (2026-08-07)` | Other target tuples, the unexecuted iOS device output, and Android API 24/physical-device/AAB-split cases retain their platform gates; the application-owned Android path still lacks a 16 KiB run, and these tiny fixtures are not benchmark qualification |
| XNNPACK | typed options plus one canonical generic thread option and oversubscription checks | Exact ORT 1.27.1 final-app functional checkpoint on an API 35 arm64/4 KiB emulator: one-node static-weight MatMul full assignment for six runs across two sessions, exact CPU parity, fallback report/rejection, recovery, and cleanup | Not provider-qualified: the tiny fixture is not representative; physical-device assignment, API 24/16 KiB/x86_64 execution, sustained performance, thermal behavior, and measurements remain open |
| CoreML | typed format/compute/cache options | Exact macOS arm64 `CPUOnly` full assignment, CPU parity, and scoped-cache behavior | No inference about GPU/ANE. The iOS baseline is CPU-only and adds no CoreML, XNNPACK, GPU, or Neural Engine evidence; physical-device qualification remains open |
| NNAPI | typed legacy flags; Android-only native symbol | Cross-built for locked Android ABIs | Deprecated/opt-in; requires real-device assignment, parity, and fallback evidence |
| QNN | generic options plus aligned-build/receipt tooling | Contracts exercised with synthetic local artifacts only | Deferred: exact SDK/license, aligned ORT+sherpa bytes, selected device/firmware, HTP assignment, parity, and cache receipts; existing contract/tamper checks remain required |
| CUDA | provider-specific adapter | Implemented source path only | Exact flavor/dependencies, clean GPU host, assignment, parity, lifecycle, and benchmark |
| TensorRT | provider-specific adapter and ordered policy | Implemented source path only | Exact CUDA/TensorRT flavor; TensorRT to CUDA to CPU order; engine-cache and hardware receipts |
| DirectML | Windows provider-specific adapter and session constraints | Implemented source path only | Deferred until a Windows environment exists: exact flavor/device with assignment, parity, lifecycle, and benchmark |
| OpenVINO | typed normalized options | Implemented source path only | Exact CPU/GPU/NPU flavor and target receipts |
| oneDNN | provider-specific adapter | Implemented source path only | Exact provider build, target-host assignment, parity, and benchmark |
| MIGraphX | provider-specific adapter | Implemented source path only | Exact ROCm/MIGraphX flavor and AMD target receipts |

“Implemented source path” does not mean the default CPU artifact contains the
provider. Heavy provider libraries require future separate, application-local,
lock-selected flavors. Generic or specialized provider IDs not listed here are
unqualified and must not appear in a product support claim.

The desktop reference app includes an ordinary synchronous CPU benchmark. It reports raw samples and simple summary statistics but does not change any support or provider-qualification row.

## 13.4 Android ownership compatibility

Every Android shim build declares exactly one owner:

- `sherpa`: external profile, process source only, no Fonix ORT artifact;
- `application`: bundled profile, exact locked Android ORT artifact, bundled
  source only.

The embedded schema-3 build information carries `androidRuntimeOwner` and the
ordered `allowedRuntimeSources` array. Runtime open checks that structure
directly. For current target evidence, a raw schema-2 receipt binds one exact
APK/ABI/build/load-order/page-size/process/workload/lifecycle run. The
repository validator rehashes its APK and all external evidence and emits a
schema-1 validation record. The schema-2 compatibility generator accepts only
those records, binds every selected source shim/ORT/sherpa library to final
loaded segments, and requires the four load-order/page-size records for every
declared ABI. The separate static package-pair generator binds one exact APK
and base-only AAB to the same selected source graph; current `sherpa-audit`
inventory remains insufficient. APK runtime evidence requires exact
audited-APK target runs; AAB runtime evidence separately requires an installed
delivered split. These offline tools establish internal contract and byte
consistency, not target/log origin; trusted runner capture is required before
promotion. Application-owned standalone CPU and XNNPACK functional emulator
receipts now exist, but neither contains sherpa. The corrected exact
sherpa-owned release-minified APK has trusted captures for both load orders on
4 KiB and 16 KiB API 35 emulators, and all four validation records pass
schema-2 aggregation. This exact matrix does not promote the API 24 row or
another device/ABI/build. The XNNPACK receipt also remains below
`Provider-qualified` because it has no physical-device or benchmark evidence.

The static compatibility tooling now has separate closed `jni` and
`flutter-ffi` profiles. The exact selected 1.13.4 arm64-v8a/x86_64 Flutter FFI
native inputs pass their C API/C++ API dependency and 16 KiB ELF checks, and
schema-2 records can bind repeatable raw `jniLibs`/Native Assets inventories to
every final loaded segment. The static package-pair path has deterministic
synthetic and tamper coverage. The corrected build is bound to commit
`8a9b6812c17237aeab7ec6d933f23932668c4b33` and source-manifest SHA-256
`3728b31a38c246328cbeda7af14a7ba502489f6e89046371d2c22d29f264efd2`.
The runtime-provisioned arm64-v8a release-minified gate statically audited all
eight assets and the single-ORT graph. The resulting 45,070,602-byte APK has
SHA-256
`35cca3502504b07d2d21fd27cb46fd5833fab9c6337115adfd5a309818a28ac3`;
the 26,045,592-byte base-only AAB has SHA-256
`ce4cda9022a27c731522cfa75a8cb5bfb90d8a42d671ef0e608b5b1567b3396c`.
The static package manifest/report hashes are
`99ccfb2f88eb16b9a7fdd3e03edf39c1529f771dedf210f5e481d85b3afd60e9`
and
`6ad082a3cdf3a498f88504e24a47eb6e239a0d62f13ea02e11b7fbe202e4764e`.

That exact APK and harness contract
(`5460d723423515d519819e6e369646e6f6cd70edb89760c02da133da40cb7f23`)
passed both load orders under distinct challenges on API 35 arm64 emulators
with page sizes 4096 and 16384. All four two-cycle trusted-`adb` captures passed
cancellation, stale suppression, recovery, both disposal orders, double
disposal, and zero pending work. Their capture/receipt/validation hashes are:

- 4 KiB `dart-first`:
  `d5cf010cb70782bb9d542b0d3b68e8272b676d127f3c72679ad24c21ebb40821`,
  `bfc81d2e02e88c0223687cde15bb0b1df91bb2feea37c912bd729092ffc29bce`,
  `8c9da03a622cd6e97883396d6a9a8ff9ca5ee01c0ec477aaff12f6caf319c4ff`;
- 4 KiB `sherpa-first`:
  `6ab621e2f11ed7e3ce3b08b1bb60c1b228dc5f6385f6cabdf1685474fdb06abe`,
  `224cded3e1070074b98e3ee8b9c3b1296699e7e3606b0bdc70bc290cfbadf2ef`,
  `fc0f89c630b4ace1517e59db70fce6771b57a65a5040e151624666a01c4d501a`;
- 16 KiB `dart-first`:
  `56f13fa49e079c60a3deec3da4ed2068a3abe7a9409fe23d099dd87fa0b14e9c`,
  `0ecd917d2d0fe2b1e93e570dd5c802878d4f638c7f64e61f09b5eb0345d91067`,
  `82b811ba6f7f51e3793a76b4816e1d41e909478c3c41e21a33c8f6088f2b855f`;
- 16 KiB `sherpa-first`:
  `2c3371ce831eaae566c8abda5a6da9fe46ee857a23b919a5c69a4304ed646764`,
  `145f1d98440b896adfda283e5a4dde8a943ac2fda3de5b5210ba9268e943147d`,
  `e7255259522aec2c1fd8342ea68e1796d9a961f339127fdfc394d371cb91aa63`.

The four validation records pass the schema-2 compatibility aggregate with
SHA-256
`0eb7fece2610b0225060696aa8599a960d01955cc1a7bc6f2ba8d7596964f504`.
Capture provenance remains separate `trusted-adb-capture` evidence; validators
and aggregate remain `offline-consistency-only`. The result is not API 24,
physical-device, AAB-derived-install, another ABI/build, performance, signing,
distribution, or general Android support evidence.

The runtime receipt validator currently accepts only the sherpa-owned process
mode with the Flutter FFI C API/C++ API topology in an APK. Although the
compatibility generator retains contract-tested aligned/JNI parsing, the
current validator cannot emit target records for those modes. Synthetic
records, an AAB audit, or aligned/QNN build output cannot fill that gap.

## 13.5 Compatibility policy

- Dart package: `0.1.0-dev.1`; public API stability is not promised before
  1.0.
- Shim ABI: 1. An incompatible C boundary must increment the ABI and retain an
  explicit mismatch error.
- Required ORT API: 27. Raising it requires a new sherpa compatibility window
  and migration record. Moving the packaged runtime to a newer ONNX Runtime
  release does not raise it; see
  [ADR-009](11-decisions-and-open-questions.md#adr-009-c-api-27-compatibility-floor-in-this-snapshot).
- Native artifact lock and staged artifact manifest: schema 2.
- Embedded shim build manifest: schema 3. It is an internal protocol and can
  evolve independently of the C ABI, but stale generated native assets are
  rejected.
- Android raw load-order receipt: schema 2. Android load-order validation
  record emitted by the current validator: schema 1. Android compatibility
  manifest: schema 2. These are separate protocols; the manifest generator
  rejects a raw receipt and records that do not carry the current schema,
  verifier, and validator identities or satisfy the closed contract. Public
  tool hashes identify bytes; they do not authenticate the emitter. Current
  outputs are fixed to `claimStatus: offline-consistency-only` and unverified
  target provenance; changing that meaning requires a new closed protocol.
- Runtime-information and public-diagnostics envelopes: their independent
  closed schema 1 payloads. Provider discovery/evidence also use their own
  schema 1 payloads, while the worker-isolate wire protocol is version 4. Its
  startup contract resumes only after parent ownership and timeout setup,
  publishes an authoritative command port before fallible native setup, and
  correlates readiness to that same port.
- Artifact/runtime: exact lock identity. Substituting a same-named library is
  not an upgrade path.

## 13.6 Migrating an earlier preview checkout

1. Delete only generated build outputs and rebuild the Fonix native asset;
   never reuse an embedded build manifest older than schema 3. Do not confuse
   it with the current schema-2 native lock/staged artifact manifest.
2. Keep the committed dependency graph and exact artifact cache; do not run a
   broad dependency or ONNX Runtime upgrade as migration setup.
3. Select the runtime source permitted by the rebuilt schema-3 manifest. iOS
   arm64 defaults to linked, macOS arm64 defaults to bundled, and Linux and
   Windows default to external builds that accept process or trusted file
   sources. Bundled builds require an explicit cache/mirror. On Android,
   `android_runtime_owner` derives the only
   permitted mode, so remove any contradictory override. One shared pubspec may
   retain `android_runtime_owner` together with generic `artifact_cache`,
   `artifact_mirror`, and `application_minimum_os` fields: the owner is applied
   only on Android, artifact paths are read only by profiles that stage a
   runtime, and the Apple floor is parsed only for linked iOS or bundled macOS.
   Sherpa-owned Android remains shim-only.
4. Replace raw CoreML `ModelCacheDirectory` options with
   `OrtCoreMlCacheConfiguration`. Supply the caller-known lowercase model
   SHA-256 and an existing private absolute artifact root.
5. Supply `artifactRoot` whenever non-CPU provider reporting, assignment proof,
   explicit profiling, optimized-model output, or CoreML caching requires
   native output artifacts. On POSIX, profiling additionally requires an
   existing absolute non-`/`, non-symlink root owned by the effective user,
   with owner read/write/search permission and no group/world write permission.
   Repair that owned root and retry finish if checked retirement fails; no
   evidence is published before cleanup completes.
6. Treat `registered` and `discoverable` provider diagnostics as creation facts.
   Read `OrtRunResult.providerEvidence` for active/full-assignment claims.
7. Replace preview `OrtProviderPolicy` values with the ordered
   `OrtSessionOptions.providers` list, each `OrtProviderRequirement`, and one
   `OrtFallbackPolicy`.
8. Remove obsolete generic type arguments from `OrtTensor` and
   `OrtNativeBuffer`. Replace preview `OrtNativeBuffer.float32` with
   `OrtNativeBuffer.allocate`, `withTypedData` with bounded `write` or
   `viewBytes`, and `withFloat32View` with retained `viewFloat32Data`. Tensor
   copy constructors now require named `runtime`, data, and shape arguments.
9. Recreate worker-isolate sessions instead of transferring native handles.
   Use idempotent `dispose()` for synchronous native owners and await
   idempotent `close()` for isolate sessions and pools.
10. Re-run the exact final-package and target/device gates for every tuple the
   application intends to advertise.

### Worker errors keep their type

Before worker protocol version 5, an error raised inside a worker isolate was
rebuilt from its domain only. A model-load failure arrived as
`OrtRunException`, and `OrtInvalidArgumentException` or
`OrtWorkerMessageTooLargeException` arrived as a plain `OrtException`. They
now arrive as the type the worker raised. Code that catches `OrtException`, or
that branches on `code` and `domain`, is unaffected. Code that catches
`OrtRunException` to cover every `ortStatus` failure from an isolate session
should also handle `OrtModelLoadException`. A strict assignment or fallback
policy that a run did not meet arrived as `OrtProviderUnavailableException`
and now arrives as `OrtProviderEvidenceException`; catch that type to handle a
rejected fallback.

## 13.7 Release gaps in this snapshot

Fonix is not currently published. A future release advertises only the exact target and provider tuples that pass their owning build, final-package, and target-execution gates. Git owns tracked source identity; export source with ordinary `git archive`. Downloaded, provisioned, and distributed binary artifacts retain exact size and SHA-256 verification.

The main open work is:

- Linux x86_64 execution on the required glibc 2.27 target host;
- physical-device and distribution-signing work for the advertised Apple and Android targets;
- representative provider performance and thermal measurements where acceleration is advertised;
- the selected distribution channel, required notices, and normal security and signing review; and
- Windows target-host qualification before any five-platform or 1.0 claim.

Android QNN remains deferred until the exact SDK, license, aligned build, hardware, and firmware exist. Existing static, tamper, cross-build, and loader-security tests continue to prove only their named layers. Product scope and publication timing remain owner decisions; the repository does not need a synthetic approval bundle to represent them.
