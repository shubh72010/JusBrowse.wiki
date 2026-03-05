Welcome to the JusBrowse development team. This guide will help you get started with the codebase.

## Project Structure

- `app/src/main/java/com/jusdots/jusbrowse/`
    - `ui/`: All Jetpack Compose screens, components, and themes.
    - `security/`: Core protection logic (NetworkSurgeon, PrivacyBus, engines).
    - `data/`: Room database, models, and repositories.
    - `utils/`: Common helper functions.
- `app/src/main/assets/`: Blocklists (`adblock_list.txt`, `easyprivacy.txt`) and other static resources.

## Getting Started

1.  **Clone the Repo**: `git clone [repo_url]`
2.  **Android Studio**: Use the latest stable version of Android Studio.
3.  **Build**: Run `./gradlew assembleDebug` to ensure all dependencies are resolved.
4.  **Run**: Deploy to a physical device or emulator. *Note: Some fingerprinting features may behave differently on emulators.*

## Core Development Principles

1.  **Compose-First**: All new UI should be built with Jetpack Compose.
2.  **Privacy-By-Design**: Before adding a feature, ask: "How does this impact user fingerprints?" and "Can this be done offline?".
3.  **Stealth Compliance**: Any network request must go through the `NetworkSurgeon`. Never use direct `URL.openConnection()` or raw `OkHttp` without the Surgeon's oversight.

## Testing

- **Unit Tests**: Located in `src/test/`. Focus on logic in `security/` and `data/`.
- **Instrumentation Tests**: Located in `src/androidTest/`. Used for UI and WebView behavior validation.

## Adding a New Persona

1.  Open `security/PersonaPresets.kt`.
2.  Define a new `FakePersona` object with the desired hardware and software metrics.
3.  Add the persona to the list in `PersonaRepository.kt`.

---
