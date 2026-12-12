# Kuroshio `v1.0.0-beta.1`

First public beta release of **Kuroshio** (`com.kuroshio.app`) — a local-first, zero-ad traffic camera & road awareness companion for Android and Android Auto.

## Highlights
- **Verified Bay Area Camera Coverage:** Curated speed & red-light camera dataset across San Francisco, San José, Oakland, Fremont, Daly City, Newark, and Millbrae, plus an optional toggleable decommissioned camera layer.
- **Direction- & Corridor-Aligned Alerts:** Evaluates approach angle, cross-track lateral offset, and travel direction to eliminate opposite-lane and parallel-road false alerts.
- **Music-Safe Android Auto Companion:** Sideload-ready (`Unknown sources`) companion that coexists cleanly with Metrolist, YouTube Music, Spotify, and Google Maps.
- **Audio-First Controls:** 12 voice languages, independent alert volume slider, and configurable **Lower Music / Pause Music / Keep Same** audio focus modes.
- **Floating Mini-Gauge:** Draggable `Small / Medium / Large` speed overlay over Google Maps or Waze.
- **My Spots & Opt-In Anonymous Community Pool:** Private by default, proximity-verified community confirmations, instant owner retraction, and 1-tap *Delete My Community Data*.

## Installation & Verification
1. Download `kuroshio-v1.0.0-beta.1.apk` below.
2. Verify SHA-256 checksum against `SHA256SUMS.txt`:
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```
3. For Android Auto, enable **Android Auto → Developer settings → Unknown sources** and enable **Kuroshio** in **Customize launcher**.
