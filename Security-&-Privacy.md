JusBrowse is built on the principle of **Total Defense**. We assume every website is trying to track you.

## 1. Fingerprinting Protection (v4)
Our defense logic is implemented in the `security/` package, specifically in `FingerprintingProtection.kt` and `BoringEngine.kt`.

### API "Glow"
We don't just block APIs; we provide "glow" data—real-looking but spoofed values.
- **Canvas Noise**: We intercept `toDataURL` and `getImageData` to add stable, deterministic noise.
- **Hardware Concurrency**: Reported CPU core count is spoofed.
- **Device Memory**: Reported RAM is spoofed.
- **Screen Properties**: `availWidth`, `availHeight`, and `pixelDepth` are adjusted to match the persona.

## 2. Content Blocking
JusBrowse uses a dual-list system for blocking ads and trackers:
- **`adblock_list.txt`**: A curated high-speed domain blocklist.
- **`easyprivacy.txt`**: The full EasyPrivacy list, supporting subpath and ABP-style anchor rules.

The `ContentBlocker.kt` handles the parsing and matching of these rules at the network interception layer.

## 3. Network Hygiene
- **HTTPS Enforcement**: Automatic redirection of all `http` traffic to `https`.
- **Header Stripping**: Removal of `x-goog-visitor-id`, `fb-event-id`, and other tracking headers.
- **DNS-over-HTTPS (DoH)**: All DNS lookups bypass the system resolver and use secure providers.

## 4. Isolation Strategy
- **Ghost Cookie Jar**: Unlike the standard WebView cookie manager, our `GhostCookieJar` keeps cookies strictly separated by container ID.
- **Data Partitioning**: Web cache and local storage are partitioned at the OS level using directory suffixes.

---

> [!IMPORTANT]
> JusBrowse never communicates with a central server. All protection logic and blocklists are stored and executed locally on your device.
