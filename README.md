# FridgeFriend (Flutter)

FridgeFriend helps households reduce food waste by tracking groceries and expiry dates.

## Problem
Food gets forgotten in the fridge/pantry and expires. UNEP's Food Waste Index 2021 highlights household food waste as a major global issue.

## Solution
- Add pantry/fridge items with quantity, category, and expiry date
- "Expiring soon" / expired indicators
- Mark items as used, edit, delete
- Local persistence with SharedPreferences
- Simple dashboard for fresh vs expiring vs expired

## Run
```bash
flutter pub get
flutter run
```

## Build for stores
```bash
flutter build apk --release      # Android / Play Store (AAB: flutter build appbundle)
flutter build ios --release      # iOS (requires macOS + Xcode)
```

## Test
```bash
flutter test
```

## Notes
This source is ready for a standard Flutter project. On a machine with Flutter installed, run `flutter create .` in this folder to generate platform scaffolding if needed, then replace `lib/main.dart` and `pubspec.yaml` with these files.

## Review
See [REVIEW.md](REVIEW.md) for the systematic review and next-step roadmap.

## Refined in this version
- Expiry-first dashboard (fresh/expiring/expired)
- Add/edit/delete/mark-used flows
- Category filter and local persistence
- Clear empty-state and tips
