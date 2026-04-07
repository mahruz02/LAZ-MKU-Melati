# Mobile App - LAZ MKU Melati

React Native + Expo mobile app for LAZ MKU Melati platform.

## Features

- Admin Mobile App
  - Dashboard overview
  - Quick approval interface
  - Statistics & monitoring

- Donor Mobile App
  - Campaign browsing
  - Donation submission
  - Payment integration
  - Donation history
  - Push notifications

## Tech Stack

- React Native
- Expo
- TypeScript
- Expo Router (Navigation)
- Zustand (State Management)
- Axios (HTTP Client)

## Getting Started

```bash
# Install dependencies
npm install

# Start Expo development server
npx expo start

# Run on iOS simulator
npx expo run:ios

# Run on Android emulator
npx expo run:android

# Build for production
npx eas build
```

## Project Structure

```
app/
├── admin/           # Admin app screens
├── donor/           # Donor app screens
├── shared/          # Shared components
├── utils/           # Utility functions
├── hooks/           # Custom hooks
├── types/           # TypeScript types
└── app.json         # Expo configuration
```

## Screens

### Admin App
- Dashboard
- Pending Approvals
- Statistics
- Settings

### Donor App
- Home / Campaign List
- Campaign Detail
- Donation Form
- Payment
- History
- Profile

## Environment Variables

Create `.env` file with:
```
EXPO_PUBLIC_API_BASE_URL=http://localhost:3000/api
EXPO_PUBLIC_APP_NAME=LAZ MKU Melati
```

## Testing

```bash
npm run test
```

## License

MIT
