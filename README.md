<div align="center">

# Habitat (Life OS) — Personal Lifestyle & Productivity Track App

**An All-in-One Android Life Management App Built with Kotlin, Jetpack Compose, Material 3 & Firebase**

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](#)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](#)
[![Material 3](https://img.shields.io/badge/Material_3-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)](#)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](#)
[![Room DB](https://img.shields.io/badge/Room_SQLite-3DDC84?style=for-the-badge&logo=android&logoColor=black)](#)
[![Android](https://img.shields.io/badge/Min_SDK_24_·_Target_SDK_36-34A853?style=for-the-badge&logo=android&logoColor=white)](#)

</div>

---

## ✨ Core Features

- **Customizable Dashboard Widgets**: Personalize your daily command center for habits, tasks, and metrics.
- **Habit Tracker & Routines**: Build lasting daily streaks, manage routines, and take on personal challenges.
- **Water Drinking Reminders & Step Counter**: Integrated hydration reminders (`WorkManager`) and activity/step tracking (`Android Health Connect`).
- **Goals, Tasks & Focus Studio**: Stay organized with goal milestones, to-dos, and dedicated focus sessions.
- **Journal & Daily Memories**: Capture daily reflections, notes, and personal progress insights.
- **AI-Powered Insights**: Integrated with Firebase AI / Gemini API capabilities for smart productivity assistance.

---

## 🛠 Tech Stack & Architecture

| Layer | Technologies |
|-------|-------------|
| **Language & UI** | `Kotlin`, `Jetpack Compose`, `Material 3`, `Navigation Compose`, `Coil` |
| **Local Storage & Background** | `Room Database (KSP)`, `DataStore Preferences`, `WorkManager`, `Kotlin Coroutines` |
| **Cloud & Auth** | `Firebase Auth`, `Cloud Firestore`, `Credential Manager`, `Firebase App Check` |
| **Health & AI** | `Android Health Connect`, `Firebase AI (Gemini)` |

---

## 📂 Repository Structure

```text
├── app/src/main/java/       # Kotlin source files, Compose UI, ViewModels & Room entities
├── app/src/main/res/        # Drawables, themes, strings & XML resources
├── app/build.gradle.kts     # Android app config (com.lifeos.productivity) & dependencies
├── gradle/libs.versions.toml# Version catalog for Compose, Firebase, Room & Health Connect
├── firestore.rules          # Cloud Firestore security rules
├── firebase.json            # Firebase project configuration
└── .env.example             # Environment variables template
```

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/nithish7007/Habitat.git
   ```
2. Copy `.env.example` to `.env` and add your API/Firebase configuration values (and place `google-services.json` inside `app/` if running Firebase services).
3. Open the project in **Android Studio** and sync Gradle (`compileSdk 36`, `minSdk 24`).
4. Run on an Android emulator or physical device.

---

> Built by **Nithish S** · [Portfolio](https://github.com/nithish7007/Nithish-portfolio_2) · [LinkedIn](https://www.linkedin.com/in/nithish079887/)
