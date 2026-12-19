# CampoApp Mobile

CampoApp is a React Native app for tracking crop rotations, field operations, and harvest results for a family farming business. It uses Expo Router and TypeScript, and connects to the [CampoApp API](https://github.com/fktz94/campapp-api) for Google Sheets data and AI chat.

The app is currently distributed to internal testers. Public code and screenshots should use sample data only.

## Features

- Browse fields, establishments, crops, operations, and harvest results.
- Filter agricultural records by campaign and location.
- Ask questions about farm records through a streamed chat assistant.
- Persist query results for use when the network is unavailable.

## Requirements

- Node.js LTS and pnpm 11.7.0 (Corepack is recommended).
- Android Studio for Android development or Xcode for iOS development.
- A configured CampoApp API; see its [setup guide](https://github.com/fktz94/campapp-api#setup).
- Google OAuth configuration for the native app.

## Setup

```bash
pnpm install
cp .env.example .env
```

Set `EXPO_PUBLIC_API_URL` to the API address reachable from the device and `EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID` to the Google OAuth web client ID. For Android emulators, the host computer is usually reachable at `10.0.2.2`; physical devices need the host's network address. These `EXPO_PUBLIC_` values are bundled into the app and must not contain secrets.

Start Expo:

```bash
pnpm start
```

Run a native development build:

```bash
pnpm android
pnpm ios
```

Google Sign-In uses native modules, so use a development build with the required native configuration rather than assuming Expo Go will work.

## Project layout

- `src/app/`: Expo Router screens and route layouts.
- `src/components/`: reusable UI and visualizer components.
- `src/hooks/`: authentication, chat, Sheets, and visualizer state.
- `src/lib/api/` and `src/lib/services/`: API client and data services.
- `src/lib/helpers/`: parsing and agricultural calculations.
- `src/store/`: persisted app state.

The package currently has no automated test or lint scripts. See `package.json` for available commands. Production Android builds use EAS; `pnpm release:android` builds and auto-submits, so it is intended for maintainers with release credentials.
