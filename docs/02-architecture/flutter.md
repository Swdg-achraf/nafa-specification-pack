# Flutter Architecture

Technology:
- Flutter
- Dart
- Riverpod

Suggested structure:

```text
lib/
├── core/
│   ├── network/
│   ├── storage/
│   ├── security/
│   ├── routing/
│   ├── theme/
│   └── errors/
├── features/
│   ├── auth/
│   ├── home/
│   ├── search/
│   ├── provider/
│   ├── booking/
│   ├── payment/
│   ├── trust/
│   ├── reviews/
│   ├── disputes/
│   ├── messaging/
│   └── profile/
└── main.dart
```

Do not put core business decisions only in Flutter.
