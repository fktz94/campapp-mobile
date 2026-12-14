# campoapp 🌾

**campoapp** is a high-performance mobile application built with **React Native (Expo)** and **TypeScript** designed for agricultural management. It allows users to seamlessly track crop rotations, field operations, establishments, and real-time operational logs.

> ⚠️ **Status: Prototype / Internal Testing**  
> This project is currently an active prototype published under **Internal Testing exclusively on the Google Play Store**. It is developed as part of a specialized solution for my family's business (in collaboration with my brother), working in tandem with a custom-built backend API designed to handle our operational workflows.

---

## ✨ Key Features

- **Dynamic Visualizer Module:** Context-aware filtering and inspection of fields (_lotes_), establishments (_establecimientos_), and crop cycles (_campañas_).
- **Smart Filtering System:** Interactive dropdown options tailored dynamically to specific operational views.
- **AI-Powered Chatbot Assistant:** Virtual assistant interface for natural language queries against agricultural records.
- **SageGreen Design System:** Custom Material 3-inspired component architecture with precise touch responses and theme tokens (`src/constants/theme.ts`).
- **Offline & Persisted Data:** Powered by `@tanstack/react-query` with persistent async storage mechanisms.
- **Custom Backend Integration:** Connected directly to a custom API and Google Sheets data synchronization services.

---

## 🛠️ Tech Stack & Main Libraries

- **Framework:** React Native `0.85.3` / Expo `~56.0.19` (Expo Router `~56.2.18`)
- **Package Manager:** `pnpm` (`pnpm@11.7.0`)
- **Language:** TypeScript `~6.0.3`
- **State & Queries:** Zustand `^5.0.14`, TanStack React Query `^5.101.0` with Async Storage Persister
- **Validation & Auth:** Zod `^4.4.3`, `@react-native-google-signin/google-signin` `^16.1.4`
- **UI Utilities:** Custom Theme, `react-native-reanimated` `4.3.1`, `react-native-keyboard-controller`

---

## 🚀 Getting Started

### Prerequisites

1. Node.js (LTS version)
2. pnpm 11.7.0 (enable via corepack)
3. An Android Emulator or physical Android device

Enable pnpm:

```bash
corepack enable
corepack prepare pnpm@11.7.0 --activate
```

### Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/fktz94/campapp-mobile.git
cd campaapp-mobile
```

2. Install dependencies:

```bash
pnpm install
```

3. Configure Environment Variables:

Create a `.env` file in the root directory:

```env
EXPO_PUBLIC_API_URL=your_api_url_here
```

4. Start the development server:

```bash
pnpm start
```

5. Run on native platforms:

```bash
# Run on Android emulator/device
pnpm android

# Run on iOS simulator (macOS required)
pnpm ios
```

---

## 📦 Deployment & Internal Releases

To trigger an automated production build and submit it directly to **Google Play Store Internal Testing** via EAS:

```bash
pnpm release:android
```

---

## 📂 Project Structure

```text
campoapp/
├── src/
│   ├── app/                    # Expo Router file-based routing ((app), (auth), _layout.tsx)
│   ├── components/             # App components (ui, visualizador, Providers.tsx)
│   ├── constants/              # System constants (authErrors, commonStyles, theme, views)
│   ├── contexts/               # React contexts (VisualizadorContext.tsx)
│   ├── hooks/                  # Custom hooks (chat, sheets, visualizador, useAuth, useAuthSync)
│   ├── lib/                    # Core logic & API layer
│   │   ├── api/                # API client configuration
│   │   ├── auth/               # Authentication helpers
│   │   ├── errors/             # Error handling definitions
│   │   ├── helpers/            # Shared utility functions
│   │   ├── services/           # Data services (Google Sheets / API parsers)
│   │   └── types/              # TypeScript definitions & Zod schemas
│   └── store/                  # Zustand stores (app.ts)
├── .env                        # Local environment variables
└── package.json
```

---

## 📄 Distribution & Confidentiality

This app is distributed privately via **Google Play Console (Internal Testing)** for authorized testers and internal family business operations. All rights reserved.
