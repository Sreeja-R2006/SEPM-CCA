# Student Connect – Flutter frontend starter

This starter is intended to live in the repository's `frontend/` directory.

## Run locally
```bash
cd frontend
flutter pub get
flutter analyze
flutter test
flutter run
```

## Structure
- `lib/app/`: app configuration, routes and theme
- `lib/screens/`: screen-level UI, grouped by feature
- `lib/widgets/`: reusable UI components
- `lib/services/`: API/service layer
- `lib/models/`: data models
- `lib/utils/`: constants and validators
- `assets/`: images and icons

## Team workflow
Each developer should work on their assigned branch. Pull the latest `feature/frontend` changes into that branch before starting. Raise a Pull Request targeting `feature/frontend` when the work is ready for review.

The login, signup, home and profile screens are placeholders. Confirm the final screen list, design system, state management approach and backend API contract with the team before implementing production features.
