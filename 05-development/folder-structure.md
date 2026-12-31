# Flutter Folder Structure

Choose a structure that matches the approved architecture. The example below is a feature-first GetX/MVC option, not a mandatory universal layout.

```text
lib/
├── app/
│   ├── bindings/
│   ├── routes/
│   └── app.dart
├── core/
│   ├── config/
│   ├── constants/
│   ├── errors/
│   ├── network/
│   ├── storage/
│   ├── theme/
│   ├── utils/
│   └── widgets/
├── features/
│   ├── auth/
│   │   ├── bindings/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── services/
│   │   ├── views/
│   │   └── widgets/
│   └── home/
│       ├── bindings/
│       ├── controllers/
│       ├── models/
│       ├── services/
│       ├── views/
│       └── widgets/
├── l10n/
└── main.dart

test/
├── unit/
├── widget/
└── integration/
```

## Folder responsibilities
- `app/`: app bootstrap, navigation and global bindings.
- `core/`: genuinely shared infrastructure and UI.
- `features/`: business capabilities grouped by feature.
- `l10n/`: localization resources and generated localization output.
- `test/`: mirrors important application behavior and layers.

## Rules
- Do not create empty folders for hypothetical future features.
- Do not place feature-specific code in `core/`.
- Avoid circular dependencies between features.
- Keep generated files clearly identified.
- Follow the existing structure if joining an established codebase; do not restructure without a reason.
