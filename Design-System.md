JusBrowse employs a modern, "Expressive" design system based on Material 3 with a custom **Glassmorphism** overlay.

## Aesthetics
- **Transparency & Blur**: We use `Modifier.background(MaterialTheme.colorScheme.surface.copy(alpha = 0.7f))` combined with custom render effects for background blurring.
- **Vibrant Gradients**: Accent colors use smooth, curated HSL gradients to create a premium feel.
- **Micro-Animations**: Transitions between screens and component states are fluid, avoiding jarring jumps.

## Core Components
- **The Morphing Pill**: A navigation bar that expands into a full menu. It uses Jetpack Compose animations to transition between a compact state (showing URL and trackers) and an expanded feature menu.
- **Airlock Viewer**: A media immersive view that uses high-fidelity blur and glass panels to put focus on the content.
- **Stickers**: Interactive home screen widgets with custom elevations and hover effects.

## Typography
We use a primary font stack that emphasizes readability and a high-tech feel:
- **Display**: For headers and large titles.
- **Body**: Optimized for long-form reading in the browser.

## Custom Indicators
- **LinearWavyProgressIndicator**: A custom loading bar that uses a sine-wave animation instead of a static line.
- **Tracker Shield**: A dynamic icon in the pill bar that pulses when new trackers are blocked.

---

> [!NOTE]
> All UI components are located in the `ui/components` package and are designed to be reusable across the application.
