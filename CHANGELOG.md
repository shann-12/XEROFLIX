# XEROFLIX Changelog

All notable releases, UI overhauls, streaming engine upgrades, and platform improvements for **XEROFLIX** (Web, iOS & Android `XeroFlix.apk`).

---

## [v2.0.0] — 2026-12-21

### Obsidian Cinema Design & Transparent App Icon
- **Obsidian Surface System**: Upgraded Web, iOS, and Android surfaces to deep obsidian `#04060A` with Neon Cyan (`#00D4FF`) accents, sharper borders, and mobile-first navigation.
- **Transparent Tab & Header Icon**: Switched browser tabs, app manifests, and header brand lockups to the clean no-background Neon Blue X icon.

### Holidays Movies & Top Picks
- **Dedicated Holidays Hub**: Curated seasonal catalog with **Holiday Top Picks** (`01`–`06` ranked spotlight), **Classics**, **Family & Kids**, **Rom-Com & Cozy**, **Animated**, and **TV Specials**.
- **Holiday Mini Crew**: Toggleable `Decor On` / `Decor Off` cartoon vinyl-style festive crew anchored cleanly inside the alpine cabin hero banner.

### Sports, Music & Classic 2:3 Cinema
- **Redesigned Music Hub**: Square album covers, real artist portraits, chrome-free playback, and cross-platform audio controls.
- **Sports Hub & Schedules**: Combined leagues including NBA and ONE Sports with separated date and time schedule rows.
- **Classic 2:3 Posters & Cross-Platform Parity**: Restored vertical movie/series posters alongside unified Web, iOS, and Android v2 experience.

---

## [v1.1.0] — 2026-12-17

### Regional Country Detection & New Releases
- **Auto Country Detection**: Automatically detects visitor region via edge geo headers, device timezone, and locale, with one-tap persistence across reloads.
- **New Releases in Your Country Shelf**: Dedicated Home shelf showcasing newly released films verified in your detected region with exact release dates on cards and detail modals.
- **Dedicated New Releases View & Country Switcher**: Instant top-nav **New Releases** view and inline country picker supporting **18+ countries** (`PH`, `US`, `KR`, `JP`, `GB`, `SG`, `ID`, `MY`, `TH`, `VN`, `IN`, `CA`, `AU`, `DE`, `FR`, `ES`, `BR`, `MX`).

### Smooth Zero-Stall Playback Engine
- **Streaming Pass-Through Segment Proxy**: Replaced full-segment memory buffering with chunked live stream pass-through (`Content-Length` + byte `Range` forwarding) so segments start rendering immediately.
- **Expanded Forward Buffer & Segment Prefetch**: Added `startFragPrefetch`, balanced `14s–28s` forward buffers, and higher buffer-hole tolerance to prevent stop-then-play micro-stalls on fast connections.
- **Calm ABR Adaptation & Recovery**: Replaced disruptive buffer-flushing quality drops and forced seek jumps with smooth next-segment adaptation and retry logic across Short Drama, Live TV, and Expo player.

### Adaptive Data Saver & Platform Polish
- **Data Saver Mode (On by Default)**: Caps initial HLS bitrate, prioritizes compact artwork thumbnails, disables unnecessary boot preloads, and supports one-tap toggle between **Saver** and **HD**.
- **Web & Expo App Improvements**: Non-blocking font loading, regional release date pills in Browse & Details, and unified cross-platform parity.

---

## [v1.0.0] — 2026-12-15

### Official Launch (`XeroFlix.apk`)
- **Signed Android Installer**: Official compiled APK distributed directly as `XeroFlix.apk` (69 MB, Android 7.0+ / API 24+).
- **Cinema & Series Catalog**: Released movies and TV series streaming with episode navigation, smart search, and tailored recommendations.
- **Popular Networks & Studios**: Official hub banners and logos for Netflix, HBO, Disney+, Apple TV+, Prime Video, A24, Marvel Studios, Warner Bros., Pixar, and Studio Ghibli (up to 100 curated titles per hub).
- **Vertical Short Drama & Offline Vault**: Portrait micro-drama theater with swipe navigation, comments, instant synchronous sound, and offline episode downloads.
- **Live Television & Karaoke Stage**: Multi-category live channels with automatic stream recovery plus searchable karaoke stage.
- **Android Integrity Shield**: Native signature verification and runtime anti-tamper protection compiled into `XeroFlix.apk`.
