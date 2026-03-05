JusBrowse uses a highly modular architecture designed to keep security enforcement separate from the UI layer.

## The 4-Layer Model

```mermaid
graph TD
    L4[Layer 4: Data Layer - Room/Pref] --> L3[Layer 3: UI - Compose/ViewModel]
    L3 --> L2[Layer 2: Security & Logic]
    L2 --> L1[Layer 1: Native - WebView/Cronet]

    subgraph "Layer 2 Components"
        NS[Network Surgeon]
        PB[Privacy Bus]
        FMM[Fake Mode Manager]
    end
```

### Layer 1: Native Interception
- **WebView**: Individual tab instances.
- **Cronet**: The Chromium network stack used for native request execution (enables HTTP/3).
- **Interception**: All web requests are intercepted at the native layer to strip tracking headers and enforce HTTPS.

### Layer 2: Security & Intelligence
The heart of JusBrowse.
- **Network Surgeon**: Disguises requests with persona-stable headers.
- **Privacy Bus**: Coordinates the injection of protection scripts into the web environment.
- **Fake Mode Manager**: Generates the "Glow" data based on the selected persona.
- **Ghost Cookie Jar**: Provides per-container cookie isolation.

### Layer 3: Presentation (UI)
- **Jetpack Compose**: 100% declarative UI.
- **Glassmorphism**: A design system utilizing transparency, blur, and vivid accents.
- **Morphing Pill**: A unified navigation and tracker-status bar.

### Layer 4: Persistence
- **Room Database**: Stores history and bookmarks, partitioned by persona.
- **Preferences**: Secure storage for browser settings and persona configurations.

---

## Data Isolation
JusBrowse utilizes `WebView.setDataDirectorySuffix(id)`. This forces the Android OS to create a hardware-isolated file system silo for each persona, preventing cross-persona cache and storage leaks.
