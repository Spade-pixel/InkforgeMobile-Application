# 🪶 INKFORGE Mobile

**INKFORGE** is an archival literary press and reading sanctuary for Android—designed for readers, poets, and authors to discover, read, discuss, and publish books and verse.

**Latest Release:** [`v1.6`](../../releases/latest) · **Platform:** Android · **Package:** `Inkforge-v1.6.apk`[cite: 13]

---

## 📲 Download & Install

👉 **[Download Latest APK](../../releases/latest)**

1. Open the link above and download **`Inkforge-v1.6.apk`** from the **Assets** section.[cite: 13]
2. Tap the downloaded `.apk` file on your Android device.
3. If prompted, open **Settings** and enable **Allow from this source** to finish installing.
4. *(Optional)* Existing users can check for future releases directly inside the app via **Settings → App Version & Updates**[cite: 13].

---

## ✨ Features

### 📚 Reading Sanctuary & Offline Library
- **Books & Prose / Poetry & Verse Shelves:** Curated editorial homepage featuring a matte hero banner, *Popular & Acclaimed* carousel, and deduplicated latest releases[cite: 13].
- **Page-Flip & Vertical Scroll Modes:** Switch freely between classic vertical scrolling and horizontal page-flip reading with swipe gestures, live folio counters (`Page X / Y`), and proportional position preservation when resizing text[cite: 13].
- **Customizable Typography:** Adjust font styles, text sizes, line spacing, and reading themes (**Dark Academic**, **Midnight**, and **Parchment**)[cite: 13].
- **Offline Reading Cache:** Opened volumes and chapters are cached locally so you can read smoothly without an internet connection[cite: 13].
- **Saved Library & Auto-Bookmark:** Save works to your personal reading list and automatically resume from your exact scroll position or page number[cite: 13].
- **Live Reading Progress & Smart Search:** Track progress with a sleek reading bar and search across books, authors, `@accounts`, genres, and titles[cite: 13].

### 🎧 Expressive Neural Audiobooks (*Listen to Chapter*)
- **4 Neural Narrator Voices:** Choose between **Guy (US)**, **Jenny (US)**, **Prabhat (IN)**, and **Neerja (IN)** with persistent voice memory across chapters[cite: 13].
- **Human-Sounding Playback:** Dynamic narration with natural pauses, variable speed control (`1.0x`, `1.25x`, `1.5x`), hands-free chapter auto-advance, and pre-fetched offline audio caching with automatic on-device voice fallback[cite: 13].
- **Lock-Screen & Media Controls:** Skip `-15s / +15s`, jump chapters, scrub playback, and view dynamic book-cover artwork right from your notification shade and lock screen[cite: 13].

### 🖊️ Highlights, Margin Notes & Community
- **Precision Marginalia & Reader Highlights:** Highlight any passage in Gold, Sage, Azure, or Crimson Ink and attach private margin notes[cite: 13].
- **Shareable Quote Cards:** Generate high-resolution archival quote cards (`1080×1350`) styled in Parchment, Midnight, or Dark Academic themes[cite: 13].
- **Chapter Discussions & Applause:** Leave reader notes and send applause directly on any chapter—even while in Page-Flip mode[cite: 13].
- **Direct Messaging (DMs):** Real-time typing indicators, online / last-seen presence, message replies, emoji reactions, and per-account DM privacy controls (`Everyone`, `Followers`, `No one`)[cite: 13].
- **Author Profiles & Push Notifications:** Follow authors, explore verified catalogs, and receive instant FCM alerts for new releases, applause, chapter comments, followers, and messages with one-tap deep linking[cite: 13].

### ✍️ Author Studio & Editorial Controls
- **Split Author Studio Workflow:** Cleanly separated **Book Details** (*Edit & Write*) and **Manuscript Writing Desk** (*+ Inscribe New Chapter* / chapter *Edit →*) views so you can focus purely on writing or metadata[cite: 13].
- **WordPad-Style WYSIWYG Editor:** Rich formatting toolbar with Bold, Italic, Drop-Cap (`[DROP_CAP]`), Quote, Em-Dash, and Scene Break tools plus live typesetting preview[cite: 13].
- **Local Draft Auto-Save & Crash Recovery:** Automatic debounced local saves with an inline status indicator (`Auto-saved locally`) and a recovery banner when reopening existing drafts[cite: 13].
- **3D Hardcover Binding Studio:** Customize cover finishes (Crimson Velvet, Midnight Gold, Emerald Classic, Royal Blue, Sapphire Felis, Amber Parchment) with live spine previews[cite: 13].
- **Scheduled Chapter Releases:** Schedule upcoming chapters to unlock automatically at a specific IST date and time[cite: 13].
- **Author Insights & Analytics:** Track Total Reads, Reader Applause, Follower Growth, Most Popular Volume, and per-book engagement right inside the Studio[cite: 13].
- **Role-Restricted Editorial Dashboard:** Dedicated dashboard for `EDITOR` and `ADMIN` accounts to review submission queues, approve or return manuscripts, manage author roles (`READER` / `AUTHOR` / `EDITOR`), and curate featured spotlights[cite: 13].

### ⚡ Performance & Adaptive Layout
- **Zero-Flash Cached Views & Spring Animations:** Instant volume opening with smooth spring-based transitions across navigation screens, shelves, dialogs, and drawers[cite: 13].
- **Landscape & Reader Support:** Two-pane Author Studio layout in landscape mode with full-screen reader support and rotation-safe audio playback[cite: 13].

---

## 🛠️ Built With
- **Android:** Kotlin & Jetpack Compose (Material 3)[cite: 13]
- **Core Bridge:** Rust (JNI)
- **Backend:** Django REST API[cite: 13]
- **Notifications & Sync:** Firebase Cloud Messaging (FCM)[cite: 13]
