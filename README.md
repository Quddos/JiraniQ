# JiraniQ

**Talk. Translate. Connect.**

JiraniQ is an offline-first intelligent communication platform for nearby
people. Its product boundary is local communication without internet, mobile
data, airtime, phone numbers, or SIM-based identity. It is not a WhatsApp
clone.

## Foundation status

This repository currently contains architecture only. It deliberately has no
screens, navigation graph, persistence behavior, BLE operations, translation
pipeline, speech recognition, or messaging rules. `main.dart` is inert until
Sprint 1 is explicitly approved.

At foundation time, every official document in `docs/` existed but contained
no content: `PRD.MD`, `SRS.md`, `ARCHITECTURE.md`, `DATABASE.md`, `UIUX.md`, and
`ROADMAP.md`. The user-provided project brief and `PROJECT_SPEC.md` therefore
form the current requirements baseline. The empty documents must be populated
before implementation decisions can be considered product-approved.

## Architecture

The codebase uses feature-based Clean Architecture. Features own their
vertical slices; `core/` owns application-wide infrastructure, and `shared/`
contains only primitives with proven reuse across multiple features.

```text
lib/
├── app/                 # Composition root (Sprint 1)
├── core/                # Feature-agnostic infrastructure
│   ├── constants/
│   ├── errors/
│   ├── localization/
│   ├── routing/
│   ├── security/
│   ├── theme/
│   └── utils/
├── shared/              # Proven cross-feature primitives
│   ├── models/
│   ├── providers/
│   ├── services/
│   └── widgets/
└── features/
    ├── onboarding/
    ├── identity/
    ├── pulse/
    ├── nearby/
    ├── bluetooth/
    ├── messaging/
    ├── voice_notes/
    ├── translation/
    ├── settings/
    └── qr/
```

Every feature exposes the same boundaries:

- `domain/` contains entities, value objects, repository contracts, and use
  cases. It must remain independent of Flutter and platform plugins.
- `data/` contains DTOs, mappers, data sources, and repository
  implementations. It depends inward on domain contracts.
- `services/` adapts feature-specific native or runtime capabilities such as
  BLE, Vosk, ONNX Runtime, recording, or QR scanning.
- `providers/` is the Riverpod composition boundary. Providers wire objects
  together; they do not become a home for business rules.
- `presentation/` coordinates presentation state and future screens through
  domain APIs. It must not access data sources or plugins directly.
- `widgets/` contains small, reusable, presentation-only feature widgets.

Dependencies point inward: presentation and data depend on domain contracts,
while domain depends on no outer layer. Platform packages remain behind
interfaces so they can be replaced with fakes in unit tests.

## Product boundaries preserved by the scaffold

- The planned bottom destinations are **Pulse**, **Nearby**, **Identity**, and
  **Settings**. The product vocabulary does not use “Chats.”
- Onboarding is planned as Splash → UI language → username and must remain
  under five seconds.
- UI language is English or Kiswahili and is independent from message
  translation.
- Translation is local English ↔ Swahili.
- Identity is username-based (`username@jq`); phone number, email, password,
  OTP, and profile-photo collection are outside scope.
- Mesh networking is future scope and has no implementation placeholder beyond
  extensible feature boundaries.

## Dependency roles

The manifest pins current releases where compatible and records compatibility
ceilings imposed by the approved stack:

- Riverpod for state and dependency composition.
- GoRouter for future declarative routing.
- SQLCipher through `sqflite_sqlcipher` for encrypted local persistence.
- `flutter_blue_plus` for BLE transport.
- Vosk for local speech recognition and `record` for microphone capture.
- ONNX Runtime for the future local OPUS-MT inference pipeline.
- `qr_flutter` and `mobile_scanner` for identity exchange.
- Rive for approved motion assets.

The Vosk plugin currently constrains `permission_handler` to 11.x, so JiraniQ
uses the compatible line rather than forcing an unsafe major-version override.

No model or animation binary is registered yet. Before adding one, record its
license, version, checksum, size, memory budget, and supported platforms.
Vosk’s selected Flutter package currently advertises Android, Linux, and
Windows support—not iOS. iOS speech-runtime feasibility is therefore an open
architecture decision, not something hidden behind a placeholder.

## Testing strategy

Tests will mirror the production tree:

- Domain entities and use cases receive fast, framework-free unit tests.
- Data mappers and repositories run against deterministic fakes and temporary
  encrypted databases.
- Platform services are contract-tested behind adapters on supported devices.
- Providers receive Riverpod container tests with overridden dependencies.
- Presentation receives widget tests; cross-feature journeys belong in
  `integration_test/`.
- Architecture tests will enforce forbidden dependencies between layers.

## Native host projects

The installed Flutter 3.44.2 stable / Dart 3.12.2 toolchain was detected, but
its local Dart VM currently stalls or crashes during host CPU initialization.
Consequently, version-sensitive generated `android/` and `ios/` shells were not
hand-authored. After repairing or reinstalling that SDK, generate them without
overwriting this architecture:

```sh
flutter create --project-name jiraniq --org com.jiraniq \
  --platforms android,ios .
flutter pub get
flutter analyze
flutter test
```

Platform permission declarations for Bluetooth, microphone, and camera must be
added only with their implementing sprint and verified against current Android
and iOS policies.

## Pending decisions before Sprint 1

Populate and approve the official product documents, then resolve at least:

1. Initial target platforms and minimum OS versions.
2. BLE advertisement, discovery, pairing, framing, reliability, and threat
   model.
3. SQLCipher schema, key lifecycle, migrations, retention, and secure deletion.
4. Message identifiers, ordering, deduplication, delivery states, and limits.
5. Vosk and OPUS-MT model variants, licenses, packaging, and device budgets.
6. iOS-compatible offline speech approach if iOS remains a launch platform.
7. Approved routes, visual tokens, copy, accessibility, and localization ARB
   content.

Sprint 1 implementation must not begin until these foundations are reviewed
and explicit approval is given.
