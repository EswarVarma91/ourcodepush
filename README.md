# OurCodePush

Platform-aware over-the-air updates for mobile apps. One dashboard, one `ourcode` CLI, automatic framework detection, framework-specific pipelines, signed artifacts, deployment tracks and install analytics — with a single capability matrix deciding what each application is allowed to do.

Nothing is implemented yet. This file is the blueprint the build follows.

---

## Capabilities at a glance

- **One CLI** (`ourcode`): `init`, `release`, `patch`, `deploy`, `status`, `doctor`. The developer integrates once; the CLI detects the framework and matches it against the application registered in the dashboard.
- **Automatic framework detection** from project files (`pubspec.yaml`, `package.json` + React Native deps, Gradle project structure, `.xcodeproj`/`.xcworkspace`). A mismatch between the dashboard application and the detected project stops the run with an explicit error instead of publishing an incompatible artifact.
- **One orchestrator, four adapters**: Flutter, React Native, Native Android, Native iOS. The pipeline is shared; adapters differ only in `ArtifactUnit + DiffStrategy + Loader`.
- **Framework-specific artifacts**: Dart snapshot patches, Hermes bytecode + asset deltas, signed JSON configuration/content packages.
- **Signed and verifiable delivery**: Ed25519 signatures per application; the client verifies the artifact hash and signature before applying, and reverts automatically after repeated launch failures.
- **Tracks and rollout**: development, staging, beta and production; deterministic percentage rollout, halt/kill without rebuilding, quarantine on failure rate.
- **Job history**: every operation is a pipeline job with step-level status, timings, logs and final outcome.
- **Install analytics**: checks, downloads, installs, adoption by track/platform/release, and failure categories.

## Hard limits

These are enforced by the operating systems and the stores, not by this project. They are stated up front because they define the product.

| Framework | Whole app code + UI over the air | iOS |
| --- | --- | --- |
| React Native | Yes — JS bundle and assets, silent, applied on next launch | Yes |
| Flutter | Yes on Android, via a patched Flutter engine (Dart is AOT-compiled) | No |
| Native Android / iOS | No — configuration, feature flags and content only | No |

- **No complete-binary OTA for Play/App Store apps.** Neither store permits an application to install a new binary of itself, and consumer devices cannot be provisioned to allow it. This applies to every vendor in this space.
- **iOS always needs a store release for code outside the interpreted path.** Apple's rules allow downloaded code only when it is interpreted; native code, engine changes and Flutter's AOT output require the App Store, TestFlight or an MDM-managed device.
- **Flutter on iOS cannot be code-pushed here.** Making it possible requires a Dart interpreter and a patch-aware toolchain; that work lives in a private SDK fork and is out of scope.
- **Assets**: React Native asset deltas are supported; in Flutter, asset changes require a new store release.
- **Native code, new SDKs, permissions and engine/Flutter-version changes** always require a store release, for every framework.

## Architecture

```
apps/dashboard        Next.js — create-app wizard, capability-driven navigation, jobs, analytics
apps/api              NestJS — REST, SSE, auth, signed upload URLs, /v1/check and /v1/events
apps/workers          BullMQ consumers (linux-build, macos-build, config, distribution)

packages/contracts              schemas, FrameworkPipeline contract, capability matrix, job steps, errors
packages/framework-detector     four detectors, confidence, monorepo handling
packages/framework-router       (framework, platform, capability) → adapter
packages/pipeline-orchestrator  step machine, idempotency, resume, logs, heartbeats
packages/release-manager        releases, fingerprints, diff base
packages/patch-manager          patch generation, compatibility gates
packages/deployment-manager     tracks, rollout, approvals
packages/signing                Ed25519 keys and verification
packages/storage                artifacts, signed URLs, retention
packages/analytics              check/install telemetry

pipelines/flutter      dart detector, validator, release, patch, manifest
pipelines/react-native detector, validator, bundle, patch, manifest
pipelines/android      detector, validator, config, manifest
pipelines/ios          detector, validator, config, manifest

cli/                   the `ourcode` executable
sdks/{flutter,react-native,android,ios}
infrastructure/{docker,terraform,aws,engine}
```

**The capability matrix is the single source of truth.** It is compiled into the API, the dashboard, the CLI and the SDKs, so the dashboard only offers operations an application can actually perform and the API rejects anything else even if the UI is bypassed.

**Device protocol.** `POST /v1/check` returns either no update or a patch descriptor (number, hash, signature, download URL, size, mandatory flag). `POST /v1/events` reports download, install, install failure and update failure, with a failure category. Hashes detect corruption; signatures provide authenticity. Devices blacklist a patch that fails to launch, and the server quarantines a patch whose failure rate crosses a threshold.

**Orchestration.** Each `release`, `patch`, `config` and `deploy` is a job executed by a step machine, with a per-release lock so two patches cannot interleave numbers, and a pinned toolchain image per runner. Builds run on Linux workers; iOS artifacts run on macOS workers.

## Status

Nothing is built yet.

- **Phase 1 — platform and vertical slice**: monorepo, contracts and capability matrix, four detectors, router, orchestrator with job/step persistence, API with Postgres and BullMQ, dashboard create-app wizard with capability-filtered navigation and live job view, `ourcode` CLI, Ed25519 signing, a React Native patch and native configuration artifacts round-tripping through `/v1/check`.
- **Phase 2 — React Native code OTA**: Hermes bytecode gate, native-diff gate, asset deltas, Android and iOS loaders with crash-loop revert, rollout, rollback, analytics. This is the flagship capability.
- **Phase 3 — configuration, content and flags** for all four frameworks, with offline defaults and targeting.
- **Phase 4 — Flutter Dart code OTA on Android**: patched engine, updater, snapshot diff service.
- **Phase 5 — store-release automation** for the native remainder: fingerprints, staged rollout, in-app update prompts, artifact archive as the diff base.
- **Phase 6 — production infrastructure**: containers, managed database and queue, object storage and CDN, signing keys in a KMS, retention and audit.

## Non-goals

- Complete-binary over-the-air updates for applications distributed through Google Play or the App Store.
- Dart code push on iOS, and native Android code push.
- Silent package installation on consumer devices.
- Distributing applications to stores on the developer's behalf.
