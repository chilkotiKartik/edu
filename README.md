<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Overview"/>

<a href="https://github.com/chilkotikartik/edu"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=800&color=00FF9C&center=true&vCenter=true&width=780&height=42&lines=Overview%20%E2%80%94%20Expo%20%C2%B7%20TypeScript%3BCoaching%20Guru%20is%20a%20cross-platform%20Android%2C%20iOS%2C%20and%20Web%20education%20app%20built%20on%20Expo%20Router%27s...%3BClean%20Architecture%20%C2%B7%20Automated%20Setup%20%C2%B7%20Production%20Ready" alt="Overview animated summary"/></a>

<img src="https://img.shields.io/badge/Expo-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Expo"/> <img src="https://img.shields.io/badge/TypeScript-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="TypeScript"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Overview

**Coaching Guru** is a cross-platform Android, iOS, and Web education app built on Expo Router's file-based navigation with Firebase integration and shared user context.

## Key Capabilities

- **File-Based Routing (`app/`):** Tabbed navigation (`app/(tabs)`) alongside dedicated authentication flows (`app/auth`).
- **Firebase Integration (`config/firebaseConfig.jsx`):** Authentication and backend data persistence.
- **Global User Context (`context/UserDetailContext.jsx`):** Shared learner state across screens.
- **Modular UI (`components/`):** Separated `Home` and `Shared` component libraries with custom theme constants (`constant/Colors.jsx`).

## Getting Started

```bash
npm install
npx expo start
```

Run directly on a target platform:

```bash
npm run android     # Android emulator / device
npm run ios         # iOS simulator
npm run web         # Metro web target
```

## Project Structure

```text
.
├── app/            # Expo Router screens ((tabs), auth, _layout.tsx, index.jsx)
├── components/     # Home and Shared UI components
├── config/         # Firebase configuration (firebaseConfig.jsx)
├── constant/       # Theme & color tokens (Colors.jsx)
├── context/        # UserDetailContext state provider
├── assets/         # Fonts and app icons
└── app.json        # Expo configuration (coaching-guru)
```

<div align="center">

<img src="./assets/divider.svg" width="100%" alt=""/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A0E14,50:00B4FF,100:00FF9C&height=115&section=footer&text=OVERVIEW%20%C2%B7%20KARTIK%20CHILKOTI&fontSize=16&fontColor=E2E8F0&fontAlignY=70&animation=fadeIn" width="100%" alt="Footer"/>

</div>
