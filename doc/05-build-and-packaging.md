# 5. Build and Packaging

## 5.1 Build-system strategy

Use Dart build hooks as the primary mechanism for compiling and bundling the project-owned C shim. Build hooks became stable in Dart 3.10. A link hook may be added when the project raises its SDK floor to a Dart release that supports it and when native tree-shaking is proven not to remove dynamically resolved entry points.

The build hook must be deterministic from:

- target operating system and architecture;
- selected runtime ownership mode;
- selected native flavor/EP set;
- deployment target;
- lockfile content;
- explicit user-defined build configuration.

It must not query a moving release endpoint or select “latest.”

## 5.2 Package split

Recommended publication model:

- `fonix`: Dart API, shim sources, generated bindings, diagnostics, and the
  lock-selected CPU baseline.
- Optional provider/binary packages only where build-hook dependency composition is reliable and the publication burden is justified.
- Application-owned aligned-build tooling for sherpa/QNN and other custom combinations.

Avoid publishing one enormous artifact containing CUDA, TensorRT, OpenVINO, QNN, DirectML, CoreML, XNNPACK, and every transitive dependency. Heavy EPs require different SDKs, licenses, drivers, architectures, and update cadences.

A practical future flavor taxonomy follows. The current schema-2 lock selects
only exact `cpu` artifacts; `external` is a shim/runtime ownership profile, not
a native artifact flavor.

| Flavor | Intended targets | Contents |
|---|---|---|
| `cpu` | all | ORT CPU/MLAS + shim |
| `mobile` | iOS/Android | CPU + XNNPACK + platform EPs supported by official/mobile build |
| `apple` | iOS/macOS | CPU + XNNPACK + CoreML |
| `cuda` | Windows/Linux | CPU + CUDA provider/dependencies expected from selected distribution |
| `tensorrt` | Windows/Linux | CPU + CUDA + TensorRT provider stack |
| `directml` | Windows | CPU + DirectML |
| `openvino` | Windows/Linux | CPU + OpenVINO provider stack |
| `migraphx` | qualified Linux/AMD GPU | CPU + pinned MIGraphX/ROCm dependency stack |
| `webgpu-native` | qualified Windows/Linux/macOS | CPU + native WebGPU EP + pinned Dawn/backend dependencies |
| `nv-tensorrt-rtx-plugin` | qualified NVIDIA RTX desktop targets | standard compatible ORT + trusted standalone TensorRT RTX EP plugin |
| `vitisai` | qualified Windows/Linux vendor targets | CPU + exact Vitis AI runtime/compiler dependency set |
| `qnn-android-aligned` | Android | one source-built ORT with integrated QNN, shared by the wrapper and sherpa-onnx |
| `qnn-windows` | Windows ARM64 | qualified built-in or plugin QNN distribution and exact SDK/runtime dependencies |
| `plugin-*` | qualified desktop targets | ORT plus one pinned, trusted plugin EP and its companion libraries |

Published names can differ, but every implemented artifact flavor must appear
in diagnostics and the lock manifest.

## 5.3 Native version lockfile

[`../native/versions.lock.yaml`](../native/versions.lock.yaml) is the exact
schema-2 source of truth. It records the snapshot/release state, shim ABI and
source revision, compatibility-floor headers and licenses, the closed release
target matrix, and every exact artifact. Do not duplicate an abridged lock
template: it will either be invalid or drift from the authoritative schema and
artifact inventory.

The actual project lockfile must also include, per artifact:

- canonical URL or source repository/tag/commit;
- SHA-256 digest;
- archive format and expected files;
- license identifiers/notice paths;
- target OS/architecture/deployment target;
- ORT build flags and reduced-operator configuration;
- stable wrapper provider IDs and the provider names expected from ORT discovery/logging, kept as separate fields;
- selected EPs and their dependent-library versions;
- compiler, toolchain, CMake, NDK/Xcode/MSVC versions where reproducibility requires them;
- patches and their digests;
- whether the shim is linked, bundled-dynamic, or runtime-resolved.

The committed lock contains exact source, payload, and notice digests for every
baseline tuple. Its current release blockers are the explicit
`unreleased-preview` state and null shim source revision, not missing artifact
hashes. Release validation refuses either blocker, an empty digest, or a
placeholder value.

## 5.4 Build-hook behavior

The hook should:

1. Parse target OS/architecture and project configuration.
2. Read and validate the lockfile schema.
3. Select exactly one supported artifact/flavor tuple.
4. Compile the shim with the matching loader mode.
5. Resolve artifacts only from an explicitly provisioned cache or mirror,
   verify digest before extraction, and reject path traversal; the hook does
   not perform an implicit network download.
6. Fail closed when the selected locked bytes are unavailable. Explicit source
   builds use their owning reproducible tool and must produce a reviewed lock
   entry before the normal hook can consume them.
7. Emit code assets with consistent names across architecture slices.
8. Emit/retain a native build manifest for diagnostics.
9. Avoid mutating the source checkout.
10. Fail with actionable diagnostics when the target/flavor is unsupported.

Tests must invoke the hook through normal Dart/Flutter build and test commands, not only by calling helper functions.

### Flutter application contract for shared settings, Apple floors, and notices

Flutter's native-assets protocol currently forwards a tool-owned integer Apple
`targetVersion`; it is not authoritative evidence of the consuming
application's deployment target. A Fonix iOS linked build or macOS bundled
build therefore requires the application to declare its floor explicitly:

```yaml
hooks:
  user_defines:
    fonix:
      runtime_mode: bundled # omit on iOS, whose default is linked
      artifact_cache: /absolute/offline/cache
      application_minimum_os: '14.0' # use '15.1' for the locked iOS tuples
```

The hook parses `application_minimum_os` as strict
`major.minor[.patch]`, rejects a missing or lower declaration, and compiles the
shim at the exact minimum recorded by the selected lock tuple. The application
project's Xcode deployment target remains independently authoritative and must
be at least the declaration. The final application audit checks both its
`Info.plist` and the load commands of every closed native image, including the
app executable and Fonix shim. On a bundled-runtime target it also audits the
packaged ORT binary; on linked iOS it instead enforces the linked-runtime
identity contract described below.

One multi-platform workspace may also retain target-specific fields in the
same package-scoped map. For example, an application using sherpa-owned
Android and linked iOS can declare:

```yaml
hooks:
  user_defines:
    fonix:
      android_runtime_owner: sherpa
      artifact_cache: /absolute/offline/cache
      application_minimum_os: '15.1'
```

The hook interprets `android_runtime_owner` only for Android. It resolves
`artifact_cache` and `artifact_mirror` only for a target/profile that stages a
pinned runtime, and parses `application_minimum_os` only for linked iOS or
bundled macOS. A sherpa-owned Android build therefore neither validates nor
opens the Apple artifact paths and emits only the process-resolving shim. An
external macOS/Linux/Windows build likewise ignores those inactive values.
Unknown Fonix fields remain errors. Do not set a global `runtime_mode` when
the targets intentionally use different defaults.

An application that packages the sole desktop process-owned ORT can compile an
exact target-keyed basename contract into Fonix's external shim:

```yaml
hooks:
  user_defines:
    fonix:
      process_runtime_basenames:
        macos: libonnxruntime.1.27.0.dylib
        linux: libonnxruntime.so
        windows: onnxruntime.dll
      # Populate only from a literally frozen runtime-fork identity:
      # process_runtime_build_info:
      #   macos: <complete exact OrtApi GetBuildInfoString value>
```

The map is closed to `macos`, `linux`, and `windows`; each value must be one
safe basename with the platform's dynamic-library shape. Fonix validates every
supplied entry, selects only the active desktop target, requires the `external`
profile, and binds `process-<target>-<basename>` into the native build manifest.
The configured loader resolves only the exact regular file adjacent to the
application-owned shim, canonicalizes its application root and runtime path,
verifies containment and basename, and verifies the loaded `OrtGetApiBase`
image against that exact path. A process-visible image is reused only when it
is the same canonical file; wrong basenames, nonconfigured aliases, symlinks,
and search-path candidates fail closed. Omit the field to preserve the ordinary
Fonix loader. Android ignores this desktop map and retains the separate, fixed
`android_runtime_owner: sherpa` / `libonnxruntime.so` contract.

`process_runtime_build_info` is an optional, target-keyed defense-in-depth
contract paired with `process_runtime_basenames`. Its value is the complete
expected `OrtApi::GetBuildInfoString()` string, closed to 1–1024 printable
ASCII bytes. The hook generates a private native header rather than placing the
full marker on the compiler command line, hashes the expected marker into the
shim build ID, and compares the returned bytes exactly after API negotiation
and before creating an environment. Null, oversized, non-ASCII, stale,
near-prefix, and suffix values fail without logging the received text.

Neither canonical path nor self-reported build information proves exact fork
bytes by itself, and macOS path loading cannot make a truthful runtime-hash
TOCTOU guarantee. Distribution authority remains the consuming application's
signed and sealed package, its exact contained runtime path and install ID, and
the package manifest's exact hashes. Unsigned Simulator/local evidence proves
only the loader behavior and must not be reported as release evidence.

Code assets cannot carry the generated staging manifest and exact upstream
notice as ordinary Flutter data on the current supported Flutter toolchain.
Before Flutter collects assets, the application must prepare its app-owned
copies with the same resolver used by the hook:

```bash
dart run fonix:fonix_prepare_flutter_assets \
  --target-os macos \
  --architecture arm64 \
  --variant default \
  --cache /absolute/offline/cache \
  --output /absolute/application/assets/fonix
```

The application declares both exact output files:

```yaml
flutter:
  assets:
    - assets/fonix/fonix-native-artifact-manifest.json
    - assets/fonix/ThirdPartyNotices.txt
```

The resolver publishes only lock-verified bytes. The shim independently embeds
a closed identity containing the artifact ID, lock/source hashes, target,
flavor, runtime mode, minimum OS, and exact `ThirdPartyNotices.txt` hash. The
final audit fails if the app omits, duplicates, substitutes, or misplaces either
Flutter asset, or if the embedded identity and staged manifest differ.
Every explicit `--package-root`, `--cache`, `--mirror`, and `--output` path must
be absolute. If `--package-root` is omitted, the executable resolves the
installed `package:fonix` location through the active package configuration.
Each file is promoted through its own temporary file; the two-file publication
is not one filesystem transaction. Consequently, the final application audit
remains mandatory and rejects a mixed or partially updated pair.

### Offline and mirrored builds

Support an explicit artifact cache/mirror configuration. A cache hit is accepted only after digest verification. Do not silently fall back from a configured offline mode to the network.

### Credentials

Build hooks must not embed tokens in generated files, logs, command lines, or release metadata. Proprietary SDK artifacts such as QNN may require application-owned provisioning outside public package publication.

## 5.5 Building the shim

Use a small CMake project or `native_toolchain_c` integration with equivalent controls:

- C11/C99-compatible source;
- hidden visibility;
- warnings as errors for project code;
- platform export map/list;
- linked/runtime-resolved loader definition;
- embedded build manifest (version, ABI, flavor, exact lock-declared compiled
  provider inventory, and git revision if reproducible);
- no link to ORT in external/process mode;
- exact ORT headers at the compatibility floor for the base shim;
- provider-specific compile definitions only when needed.

The implemented standalone/native-test build is
[`../src/CMakeLists.txt`](../src/CMakeLists.txt). It defaults the shim to
`STATIC` for iOS and `SHARED` elsewhere; callers may override
`FONIX_SHIM_LIBRARY_TYPE` only when the platform packaging plan and exact
symbol-export checks cover the selected type. All runtime profiles require the
exact pinned compatibility-floor ORT headers at compile time.

## 5.6 ONNX Runtime artifact strategy

Prefer official release artifacts where they exactly match the target and EP requirements. Build from an official release tag when:

- the required architecture is absent;
- a minimal/reduced-operator build is required;
- QNN or another EP requires source integration;
- deployment target or page alignment differs;
- sherpa-onnx must be aligned to the same runtime;
- symbols/build metadata needed for qualification are absent.

Every runtime profile compiles the shim against the compatibility-floor headers and negotiates that API at runtime. The shim reaches ONNX Runtime only through `OrtGetApiBase` and the function table that `GetApi(floor)` returns; in linked mode `OrtGetApiBase` is its only link-time ORT symbol. A linked, bundled, or process-owned runtime may therefore be newer than the floor, and must never be older. Do not compile shim code against headers newer than the floor, and do not call any other ORT symbol directly: either would bind the shim to one runtime release. [ADR-009](11-decisions-and-open-questions.md#adr-009-c-api-27-compatibility-floor-in-this-snapshot) records why the floor is C API 27.

Provider shared libraries and their matching `onnxruntime_providers_shared` library must remain adjacent to the ORT binary. Do not install them globally or rely on `LD_LIBRARY_PATH`/`PATH` as the product configuration.

## 5.7 Reduced-operator/minimal builds

Reduced builds can materially reduce mobile size but create model-specific artifacts. Requirements:

- derive the operator configuration from the exact release models;
- version/hash the model set and generated config;
- use extended minimal build when required by EPs that create kernels dynamically;
- include a full CPU/mobile flavor for general users unless product scope is model-fixed;
- fail model load with diagnostics that identify the reduced-build flavor;
- re-run the complete model suite whenever models or ORT are updated.

Do not label a reduced build as a general ONNX Runtime package.

## 5.8 iOS packaging

Consumers built with Xcode 27.0 / SDK 27.0 can explicitly select
`--ios-application-profile consumer-ios27`. It retains all consumer checks and
requires the exact qualified shim SDK/linker and dependency metadata. The
[September 28 qualification](evidence/2026-09-28-ios27-consumer.md) records the
unsigned device audit and generated CPU Simulator result. Consumers built with
Xcode 27.2 / iOS SDK 27.2 and Flutter 3.50 (native-assets `target_version: 15`)
can explicitly select `--ios-application-profile consumer-ios27.2`, which checks
the exact SDK 27.2 / `LD 27106.1` shim build and dependency metadata, accepts
unlinked zero-code zero-symbol static-framework privacy stubs (such as
`Sentry.framework` from `Sentry-Static`), and keeps the historical
reference gate, `consumer`, and `consumer-ios27` profiles at their original
pins.

Preferred architecture:

- build/package ORT and the shim as a correctly signed static framework/XCFramework or equivalent build-hook code assets accepted by Flutter/iOS tooling;
- use linked runtime mode, not arbitrary `dlopen` paths;
- keep framework/library names consistent across device/simulator slices;
- include arm64 device plus arm64 and x86_64 simulator slices from the exact
  locked artifacts;
- reject x86_64 device and Mac Catalyst until separate locked tuples and
  qualification exist;
- set deployment target to the maximum required by Flutter/Dart, ORT, and selected EP mode;
- link required Apple frameworks for CoreML and other selected capabilities;
- verify no forbidden simulator slice enters the device archive;
- verify code signing, bitcode policy/toolchain expectations, and App Store archive with a sample app.

CoreML's NeuralNetwork format has lower OS requirements than MLProgram; flavor/options must not promise MLProgram on a lower deployment target.

Avoid duplicate static ORT linkage through multiple pods/frameworks. A final
link map and complete build-time inputs remain necessary to prove that the
selected static archive was linked exactly once. Final-bundle inspection alone
cannot prove archive multiplicity, runtime `dlopen` behavior, or that another
Mach-O does not contain a separate static ORT copy.

The committed [`../example/`](../example/) is the current linked iOS arm64 CPU
reference. Its external-copy gate consumes the device and simulator slices of
the exact 139,145,017-byte
`microsoft.ml.onnxruntime.1.28.0.nupkg` archive (SHA-256
`769d1d3ea8ab6cd69f737c9dd4d4462aa4ad0ccfa106eaf506efc40d7bead5db`)
from one offline cache. The same archive is the lock-selected macOS host
archive, so the gate copies it once:

```bash
python3 -B tool/ci/run_ios_reference_app_gate.py \
  --repository /absolute/path/to/fonix \
  --flutter /absolute/flutter/bin/flutter \
  --artifact-cache /absolute/verified/cache \
  --simulator-udid <canonical-ios-26.5-simulator-udid> \
  --work-dir /absolute/new/fonix-ios-reference-gate
```

The gate is pinned to macOS 26.5.2 (25F84), Xcode 26.6 (17F113), the iPhoneOS
and iPhoneSimulator 26.5 SDKs, and Flutter revision
`bd1e75d918605c91b411e8789fb911e6c9a84534` (Flutter
`3.47.0-0.1.pre`). It freezes one source epoch and derives both clean variants
from that tree. The application declares 15.1 and arm64 only. Exact final
load-command floors are 15.1 for Runner and the Fonix shim and 15.0 for the
pinned App and Flutter frameworks.

The frozen source checkpoint passed all 72 application tests and analysis;
`reference_smoke_test.dart` passed 25/25 and
`ios_project_contract_test.dart` passed 5/5. Two consecutive linked simulator
Debug builds passed. The complete gate result is `PASS (2026-08-07)`,
obtained with the ONNX Runtime 1.27.1 archive; the gate has not been run since
the lock moved to 1.28.0. That result is bound to source commit
`3716a4cc706f3186e1dafac4dc0ee6eeef1823cf`, manifest SHA-256
`9c790a572f9876262496ffc47f85e2cbc4c027a9e3846cdd43c5d5489a14f23a`,
and closed source-tree SHA-256
`2c275c655d3569ec767f36d9e99522b5e38ba937e6236666abe0795ea43a03a2`.

The device branch builds an unsigned arm64 Release app with no provisioning
profile. The root app and executable remain unsigned while the three nested
frameworks have exact teamless ad-hoc signatures; the auditor accepts that
closed policy only for this development gate. It is static-only evidence, and
the gate does not install or execute it without a physical device. The
simulator branch builds Debug twice and strictly audits the exact tree. On
installation, it requires every directory, file path, byte, and the `Runner`
executable bit to match the audited tree after applying the one closed
install-transport normalization observed on this tuple: `simctl` clears the
executable bit on the exact App, Flutter, and Fonix framework binaries. It then
uses the application delegate to validate the exact smoke/challenge process-
environment pair and expose only its cached null-or-closed activation over an
argument-free app-owned channel; Dart revalidates it within five seconds and
never receives the raw environment. It binds a resident CPU receipt on the
named iOS 26.5 arm64-capable iPhone 17 Pro simulator to a fresh 256-bit
challenge and PID. The receipt requires ORT 1.28.0, linked wrapper ownership,
exact output `[1,4,9,16,25,36]`, active CPU, full
assignment, and double close. Process settlement and uninstall are part of the
same bounded lifecycle.

The final audit records `linkedRuntimeIdentity`, including runtime mode,
packaged/reference shim identities, hook invocation metadata, normalized
runtime fields and their hash, comparison scope and accounted transformations,
embedded build identity, nlist/dyld exports, and the closed separately packaged
ORT/load-command findings. Those records prove that no separately packaged raw
Mach-O or audited load-command dependency is attributable to ORT and bind the
packaged shim to the prepackage hook output through the exact transformations.
They deliberately report runtime `dlopen` behavior and other-Mach-O static ORT
copies as `not-proved`, and static archive multiplicity as
`not-provable-from-final-bundle`.

This checkpoint is not physical-device, provisioning, approved signing, IPA,
App Store, or distribution evidence. It does not qualify iOS CoreML, XNNPACK,
GPU, Neural Engine, performance, memory, thermal, sustained behavior, simulator
Release, or another target tuple. A release archive that advertises iOS device
support still requires the preferred signing and physical-device paths above;
the scoped pre-1.0 plan may retain the current device output only as static-only
evidence and must not promote it into a device-support claim.

## 5.9 macOS packaging

Support application-local framework/dylib or static linkage according to flavor. Requirements:

- universal packaging only when both architectures are built/tested from the same ORT version/flavor;
- application-local install names (`@rpath`/`@loader_path`) for dynamic libraries;
- hardened runtime and code signing in the sample app;
- CoreML framework linkage for the Apple flavor;
- no global `/usr/local/lib` dependency in release tests;
- verify quarantine/notarization workflow if distributing a standalone application.

For a final Flutter macOS application, run the loader, deployment, identity,
notice, and CPU-inference gate against the `.app` bytes:

```bash
python3 -B tool/ci/audit_apple_application.py \
  --app build/macos/Build/Products/Release/example.app \
  --platform macos \
  --application-minimum-os 14.0 \
  --reference-runtime /absolute/verified/libonnxruntime.1.dylib \
  --run-cpu-probe test/fixtures/mul_1.onnx
```

This probe links to the shim framework inside the named application, opens the
fixed sibling ORT framework through bundled mode, and verifies numeric CPU
output. The reference runtime must be the exact lock-verified staged dylib; the
auditor compares its locked size/SHA, UUID, architecture, platform, deployment
floor, and every loaded Mach-O section with the transformed final framework.
It also calls the packaged shim for its full closed build identity. It does not
search a global ORT installation.

The complete reproducible sample path creates a fresh Flutter app, writes the
hook, app-floor, arm64-only, and asset configuration above, builds Release, and
runs the same final audit and CPU probe:

```bash
python3 -B tool/ci/run_macos_application_gate.py \
  --flutter /absolute/flutter/bin/flutter \
  --artifact-cache /absolute/offline/cache \
  --reference-runtime /absolute/verified/libonnxruntime.1.dylib \
  --work-dir /absolute/new/fonix-macos-application-gate
```

This gate is pinned to Flutter revision
`bd1e75d918605c91b411e8789fb911e6c9a84534` (Flutter
`3.47.0-0.1.pre`) so a toolchain change fails closed and requires new evidence.

The repository also commits [`../example/`](../example/) as the public-API
reference application. Because a native-asset consumer's staging directory
must remain outside the Fonix checkout, its gate copies only bounded regular
source files to a new absolute work directory, patches the local package path,
and rebuilds there:

```bash
python3 -B tool/ci/run_macos_reference_app_gate.py \
  --repository /absolute/path/to/fonix \
  --flutter /absolute/flutter/bin/flutter \
  --artifact-cache /absolute/offline/cache \
  --reference-runtime /absolute/verified/libonnxruntime.1.dylib \
  --work-dir /absolute/new/fonix-macos-reference-app-gate
```

The gate reproduces the committed manifest/notices byte-for-byte, analyzes and
tests the app, builds Release, verifies the final signatures and hardened
runtime, runs the independent application audit, then launches the named
`CFBundleExecutable` through a bounded one-shot public-API path. The exact
receipt binds the runtime/artifact/model identities, output values, active CPU
provider, full assignment, and double close.

The local Release build is ad-hoc signed. It keeps the sandbox and hardened
runtime but explicitly disables library validation so the separately ad-hoc
signed Flutter framework can load without a common Team ID. The gate verifies
that signed entitlement and reports it as a development exception. It is not
distribution-signing or notarization evidence; an approved distribution build
must establish one consistent signing policy and re-evaluate the entitlement.

## 5.10 Android packaging

### ABIs

Baseline:

- `arm64-v8a` for devices;
- `x86_64` for emulator/testing.

Optional `armeabi-v7a` requires complete dependency support. Do not include obsolete `x86` without a concrete requirement.

### Library layout

Native libraries appear under ABI-specific paths in AAR/APK/AAB archives and
in federated Flutter package `jniLibs` directories. Inspect the exact resolved
native inputs as well as the final package for:

- `libonnxruntime.so` ownership and hash;
- `libfonix_shim.so`;
- the exact closed sherpa consumer profile: either one source-built JNI
  library or the published Flutter FFI C API/C++ API pair;
- provider libraries such as QNN backends;
- `libc++_shared.so` collisions;
- correct SONAME, `DT_NEEDED`, exported symbols, and ELF alignment.

### Standalone mode

The wrapper may package its pinned `libonnxruntime.so` and shim. It must not also add a Java ONNX Runtime dependency that contributes another copy unless the build is intentionally unified and verified.

### Standalone reference gate

The committed arm64-v8a reference app is built and audited from a clean external
copy with a revision-pinned Flutter SDK, byte-pinned bundletool and ORT inputs,
and version-gated Android SDK, NDK, build-tools, command-line tools, and JDK:

```bash
python3 -B tool/ci/run_android_reference_app_gate.py \
  --repository /absolute/path/to/fonix \
  --flutter /absolute/flutter/bin/flutter \
  --artifact-cache /absolute/offline/cache \
  --work-dir /absolute/new/fonix-android-reference-gate \
  --android-sdk /absolute/Android/sdk \
  --java-home /absolute/openjdk-21.0.12 \
  --bundletool /absolute/bundletool-all-1.18.3.jar \
  --avd-name api35-arm64-avd
```

The default profile is `cpu`. Use `--smoke-profile xnnpack` with a distinct new
work directory for the closed XNNPACK functional checkpoint.

The gate pins Flutter revision
`bd1e75d918605c91b411e8789fb911e6c9a84534`, command-line tools 20.0,
build-tools 36.0.0, NDK 28.2.13676358, OpenJDK 21.0.12, and bundletool 1.18.3.
It reproduces the committed Android manifest/notices, analyzes and tests the
app, builds an R8-minified development-signed Release APK and AAB, and invokes
`tool/ci/audit_android_application.py` on both final artifacts before any
install.

### Gradle dependency-input integrity

The standalone project commits
[`verification-metadata.xml`](../example/android/gradle/verification-metadata.xml),
and the sherpa-owned project commits its independent
[`verification-metadata.xml`](../templates/android/sherpa_reference_app/android/gradle/verification-metadata.xml).
These are two distinct macOS-hosted Release graphs. Each file carries strict
SHA-256 verification for the Gradle/Maven metadata and artifacts selected by
that graph; neither file is substituted for the other.

Before either file reaches Gradle, the gate performs a bounded semantic parse
of the dependency-verification 1.3 shape. It requires
`verify-metadata=true`, `verify-signatures=false`, a non-empty closed
component/artifact inventory, and exactly one lowercase SHA-256 checksum per
artifact; broad trust, ignored-component, unknown-policy, nonregular, and
symlink inputs fail closed. The exact metadata identity is checked after the
external copy, after each Flutter package build even when that build fails,
and before reporting.

The controlled Android gates remove the named inherited JVM-option variables
and verification-specific Gradle project-property override before setting a
gate-owned strict system property. They assume a non-hostile local Gradle user
home and init-script environment. Separately, each exact Release graph has a
disposable staged-copy replay after its Gradle cache is provisioned:

```bash
./gradlew --offline --no-daemon --dependency-verification strict \
  assembleRelease bundleRelease
```

Gradle-wrapper/bootstrap resolution may contact the configured repositories
and was not offline; after bootstrap, a Gradle dependency-cache miss fails
rather than returning to the network. Do not describe the Flutter build
invocations themselves as offline.

The committed graphs currently contain the macOS AAPT2 artifacts selected by
the pinned Android Gradle Plugin. They do not authorize a Linux or Windows
host to substitute its platform AAPT2 executable; add separately reviewed
metadata and target-host evidence before moving either gate.

This is dependency-input integrity, not a bit-for-bit APK/AAB reproducibility
claim. It does not approve signing or distribution, authenticate Dart hosted
packages already present in the supplied pub cache, or add Android API 24,
physical-device, installed AAB-derived split, performance, or QNN evidence.
Final-package audits and target runs remain separate mandatory gates.

The auditor and gate require only the `base` AAB module, the exact manifest and
permission/component allowlist, the exact two models and their manifests plus
the notices, four arm64
libraries (`libapp.so`, `libflutter.so`, `libfonix_shim.so`, and
`libonnxruntime.so`), one ORT owner, closed SONAME/`DT_NEEDED` sets, 67 shim
exports plus `OrtGetApiBase`, complete matching APK/AAB development signatures,
APK `zipalign -P 16`, and static 16 KiB-compatible ELF load segments. Android
stripping changes the ORT whole-file SHA-256, so the auditor separately records
that packaged hash and requires every ordered `PT_LOAD` segment to match the
lock-selected source runtime.

With a named AVD, each profile's audited APK must emit the exact selected receipt.
The CPU profile reports ORT 1.28.0, application-owned bundled CPU, active
provider `cpu`, full assignment, output `[1,4,9,16,25,36]`, and idempotent
double close. The XNNPACK profile uses a deterministic static-weight MatMul and
requires one-node full assignment across six runs in two sessions, exact CPU
parity at `[7,10,15,22,23,34]`, explicit report and strict rejection of a
CPU-only fallback model, post-rejection recovery, five total sessions,
idempotent double close, and removal of every private profile root. Independent
2026-08-07 runs of both profiles passed on an API 35 arm64 emulator with a
queried 4096-byte page size, with ONNX Runtime 1.27.1; neither profile has been
run since the lock moved to 1.28.0. The XNNPACK receipt is a functional checkpoint,
not physical-device, performance, thermal, or provider-qualification evidence.
API 24 remains only the manifest/build floor: these receipts do not prove API
24 execution, an actual 16 KiB runtime, a physical device, x86_64, an installed
AAB split, QNN, or sherpa coexistence.

### sherpa-owned process mode

The wrapper packages only the shim. It must not contribute
`libonnxruntime.so`. The shim dynamically resolves the sherpa-owned runtime.
The currently selected Flutter publication contributes
`libsherpa-onnx-c-api.so`, `libsherpa-onnx-cxx-api.so`, and
`libonnxruntime.so`; it is not the source-build JNI layout. See document 7.

Target evidence uses a three-stage fail-closed path. The harness emits one raw
schema-2 load-order receipt for an exact APK/ABI/load-order/page-size run;
`tool/ci/validate_android_load_order_receipt.py` rehashes its APK, evidence,
fixtures, lockfile, and lifecycle contract and emits a schema-1 validation
record; `tool/ci/android_compatibility_manifest.py` consumes only those
validation records. The current runtime validator is limited to a
sherpa-owned, process-source, Flutter FFI APK. It does not accept an AAB or
aligned/JNI runtime receipt. This offline path validates the closed evidence
contract and exact bytes; it cannot authenticate the origin of supplied target
or logcat JSON. Preserve trusted runner capture provenance separately before
using a record as target-execution evidence.

### Aligned mode

The application/native build packages one ORT built with the selected EPs.
Both shim and sherpa link/resolve against it. Use this for QNN/custom builds.
Target-host aligned/QNN qualification is currently deferred; its reproducible
build, schema, static audit, and tamper checks remain required and must stay
green.

### STL and symbol policy

Minimize exported symbols. If the shim is pure C, avoid a C++ runtime dependency. sherpa/ORT may have their own C++ linkage requirements; inspect `libc++_shared.so` ownership and do not use Gradle collision rules to mask incompatible versions.

### 16 KB page sizes

Native dependencies must be built and packaged for Android 15+ 16 KB page-size devices. CI must inspect ELF load-segment alignment and run a sample app in an appropriate emulator/device configuration. The requirement applies transitively to ORT, shim, sherpa, and provider libraries.

### App bundles

Test the generated split APKs or installed bundle, not only the universal intermediate. Verify each delivered ABI has the complete and singular dependency set.

Until that installation path exists for the sherpa composition, implement and
run the closed AAB static coexistence gate described in the Android plan; the
current preliminary inventory is insufficient. Bind runtime/load-order claims
only to the exact installed APK.

## 5.11 Linux packaging

The committed reference source now includes the pinned Flutter Linux scaffold,
an `$ORIGIN/lib` bundle layout, a GNU-versioned 67-symbol shim export map, and
`tool/ci/run_linux_reference_app_gate.py`. The gate is closed to the required
Ubuntu 18.04.6 x86_64/glibc 2.27 profile and independently audits the final
installed tree, hook provenance, native assets, exact ELF dependency and
loader metadata, symbol-version floors, and hardening before one isolated
Xvfb CPU run. It has focused source-side tests but no target-host PASS in this
snapshot; do not promote Linux support from the gate implementation or the
portable Zig cross-build.

The target-host check reads `_CS_GNU_LIBC_VERSION` from the libc loaded by the
gate process and requires the exact `glibc 2.27` identity. Executable string
scanning is not accepted as host-libc evidence.

The target invocation and exact provisioned profile are owned by
`example/README.md`. In particular, use Python 3.11.9 with `-I -S -B`, supply
an offline pub cache explicitly, retain the enforced lockfile, bind both the
canonical and versioned LLVM archiver names to LLVM 10, and use the exact
Ubuntu Bionic Xvfb package through `/usr/bin/Xvfb`. Linux shim and runner links
must retain `-fuse-ld=lld`; recording a linker path without forcing the Clang
driver to use it is not linker provenance. A source-side synthetic
test or foreign-host refusal is not a substitute for this target run.

- Provide x86_64 and arm64 artifacts where advertised.
- Use `$ORIGIN`-relative RPATH/RUNPATH for application-local dependencies when appropriate.
- Do not require root installation.
- Build against a documented libc baseline or publish separate compatibility variants.
- Audit GLIBC/GLIBCXX symbol requirements.
- Keep provider shared libraries adjacent to ORT.
- Test in clean containers without development packages or global ORT installations.
- Publish detached debug symbols and build IDs.

A system-runtime mode may be offered for managed deployments but must require explicit application configuration and diagnostics. It is not the default consumer experience.

## 5.12 Windows packaging

These contracts remain authoritative, but target-host inference, provider,
final-application/package, installer, and clean-machine qualification is
deferred until a Windows development environment exists. Continue to enforce
the current PE cross-build, shim ABI, secure DLL-search, and source/security
checks; none is runtime support evidence.

- Package DLLs adjacent to the executable/application package in a flavor-specific directory supported by secure loader configuration.
- Use absolute paths and safe `LoadLibraryExW` flags.
- Do not depend on the current working directory or mutate global `PATH`.
- Keep `onnxruntime.dll`, provider DLLs, and exact redistributable dependencies aligned.
- Publish x64 as baseline; qualify arm64 separately.
- Test MSIX/unpackaged Flutter desktop as relevant.
- Audit imports and exports with `dumpbin`/equivalent.
- The shim links Windows `bcrypt` and `advapi32` for secure per-run profiling
  names and private-directory ACLs; it must retain no link-time ORT import.
- Include VC runtime requirements or use the project's chosen redistribution policy.
- Sign release DLLs where the product distribution requires it.

## 5.13 Debug symbols and crash diagnosis

For every release artifact:

- strip consumer binaries appropriately;
- retain matching symbols privately or publish them according to project policy;
- embed a build ID/flavor/version;
- generate symbol maps for Apple and PDBs for Windows;
- ensure crash reports can identify exact ORT/shim/provider builds;
- do not strip required provider registration/export symbols.

## 5.14 Artifact verification

Verification is a release gate, not a manual suggestion.

Required checks:

- archive digest and safe extraction;
- expected file allowlist;
- architecture and object format;
- deployment target/minimum OS;
- SONAME/install name/import table;
- `DT_NEEDED`/DLL dependencies;
- exported symbol allowlist;
- ORT/provider adjacency;
- duplicate native library paths;
- Android one-ORT rule;
- 16 KB alignment;
- license and notice presence;
- sample application load and inference.

Use the supplied Android inspection templates as a starting point and add analogous platform scripts.

Export release source from one clean revision with ordinary `git archive`.
Git owns tracked source identity; downloaded native dependency archives still
require size and SHA-256 verification plus safe staged extraction before their
format-specific binary audits.

## 5.15 Release reproducibility

A release record must contain:

- source repository revisions;
- lockfile;
- build commands/configuration;
- toolchain/container image digests where used;
- artifact checksums;
- licenses and notices;
- test/benchmark hardware and results;
- final application artifact inspection reports;
- known limitations and supported flavor matrix.

Bit-for-bit reproducibility may not be possible on every Apple/Windows signed artifact. At minimum, native inputs, unsigned build products, and semantic manifests must be reproducible and independently verifiable.
