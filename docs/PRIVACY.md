# Privacy notes

StudyDock's current prototype is local-first.

- The app stores notes, flashcards, and tasks in browser `localStorage`.
- It does not currently create user accounts or send study content to a server.
- It does not currently include analytics or advertising code.
- Google Fonts are loaded from Google's font hosting service when internet access is available; the interface falls back to system fonts if unavailable.

Because browser storage is not a secure vault, avoid storing passwords, financial details, health records, or other sensitive information. Clearing browser site data can delete your StudyDock data. There is no cross-device sync or automatic backup yet.

This document must be updated if the app adds network services, analytics, accounts, or synchronization.
