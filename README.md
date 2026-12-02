# GemWallet

Offline-first personal finance tracker for Android. Log income and expenses, set savings goals, and review spending charts, with the ledger stored locally in a Room database and no telemetry.

## Features

- **Local ledger**: income/expense logging grouped reverse-chronologically, with search and category filtering (`transactions`, `categories` tables).
- **Passcode gate**: biometric unlock (fingerprint/face) or a 6-digit PIN via `PasscodeGateScreen`.
- **Charts**: donut, bar, and line charts drawn on Compose Canvas in `CustomCharts.kt`; no chart library.
- **Planning**: savings goals with progress (`goals` table) and toggleable weekly/monthly recurring entries (`recurring_events`).
- **Chat entry**: type plain-English entries (for example, "Spent 12 dollars on lunch"). Parsed offline by `NlpService`, or optionally streamed to the Gemini API via `GeminiService` when you provide a key and network access.
- **CSV export**: full ledger export through the Android share sheet (`CsvUtils`).

Screens: Home, Analytics, Chat, Planning, Settings, behind Onboarding and the passcode gate. Material 3 with system dark mode and an OLED true-black option.

## Architecture

```mermaid
flowchart LR
    subgraph UI["UI — Jetpack Compose / Material 3"]
        Home["HomeScreen — ledger"]
        Analytics["AnalyticsScreen — CustomCharts"]
        Chat["ChatScreen"]
        Planning["PlanningScreen — goals, recurring"]
        Settings["SettingsScreen"]
        Gate["PasscodeGateScreen<br/>biometric / PIN"]
    end
    subgraph Data["Data — local only by default"]
        DB[("AppDatabase — Room<br/>transactions, categories,<br/>goals, recurring_events")]
        Prefs["SettingsManager<br/>SharedPreferences"]
        CSV["CsvUtils — CSV export"]
    end
    subgraph AI["AI — optional"]
        NLP["NlpService — offline parsing"]
        Gemini["GeminiService — OkHttp<br/>cloud stream, needs INTERNET"]
    end
    Gate --> Home
    Home --> DB
    Analytics --> DB
    Planning --> DB
    Settings --> Prefs
    Home --> CSV
    Chat --> NLP
    Chat -.->|optional, key required| Gemini
    NLP --> DB
    Gemini --> DB
```

MVVM with Kotlin Flows: screens observe Room query flows and update in real time. The only network path is the optional Gemini chat; the ledger, goals, and charts work fully offline.

Demo status: no screenshots yet; a capture needs an Android emulator or device (`skipped (needs-android-emulator)`). The diagram above maps the shipping screens and data flow.

## Build

Needs JDK 17 or newer (JDK 21 works) and the Android SDK (compileSdk 34, minSdk 26).

```bash
git clone https://github.com/walsoup/gemwallet.git
cd gemwallet
./gradlew assembleDebug
```

The debug APK lands at `app/build/outputs/apk/debug/app-debug.apk`. On Windows, use `gradlew.bat` with `JAVA_HOME` pointed at your JDK.

## License

MIT. See [LICENSE](LICENSE).
