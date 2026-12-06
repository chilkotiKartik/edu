<div align="center">

# 🎓 Coaching Guru (`edu`)

**Cross-platform mobile & web learning app built with Expo, React Native, Expo Router, and Firebase.**

[![Expo](https://img.shields.io/badge/Expo-52-000020?style=flat-square&logo=expo&logoColor=white)](https://expo.dev/)
[![React Native](https://img.shields.io/badge/React_Native-Cross--Platform-61DAFB?style=flat-square&logo=react&logoColor=black)](https://reactnative.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Data-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

---

## 📌 Overview

**Coaching Guru** is a cross-platform Android, iOS, and Web education app built on Expo Router's file-based navigation with Firebase integration and shared user context.

## ✨ Key Capabilities

- **File-Based Routing (`app/`):** Tabbed navigation (`app/(tabs)`) alongside dedicated authentication flows (`app/auth`).
- **Firebase Integration (`config/firebaseConfig.jsx`):** Authentication and backend data persistence.
- **Global User Context (`context/UserDetailContext.jsx`):** Shared learner state across screens.
- **Modular UI (`components/`):** Separated `Home` and `Shared` component libraries with custom theme constants (`constant/Colors.jsx`).

## 🚀 Getting Started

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

## 📂 Project Structure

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
