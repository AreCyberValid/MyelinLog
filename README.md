# MyelinLog-MS

Android-App (Kotlin, Jetpack Compose, DE/IT/EN) zur persönlichen MS-Dokumentation mit lokaler Datenhaltung.

## Warum die App entstanden ist
Für den Alltag mit Multiple Sklerose fehlte eine kompakte, werbefreie App, die Termine, Arzttermine, Medikamente, Rezepte, Fotos und Sprachnotizen an einem Ort bündelt – ohne Cloud-Zwang und mit voller Kontrolle über die eigenen Daten.

## Versionshistorie (Auszug)
- **0.75 (versionCode 11):** Strenge Trennung von „Termine“ (Gesamtliste) und „Arzttermine“ (Kalender, Kamera, neuer Termin), „+ Medikament“/„+ Rezept“ bereinigt, deckendes Symptome-Overlay, Link unter „Mehr“ auf „ANMIC“ umbenannt, Release-APK `MyelinLog-debug-0.75.apk`.
- **0.71-beta (versionCode 10):** ANMIC-Link unter „Mehr“ ergänzt, i18n-Parität bereinigt, Audio-Rückspulen & Sicherheits-Check.
- **0.61-beta (versionCode 8):** Basis-Workflows für Fotos, Memos, Termine, Backups und App-Sperre stabilisiert.

## Startschutz & Datenschutz
- **AppLock:** Lokaler Schutz per PIN/Passwort (Salt + SHA-256-Hash, kein Klartext).
- **Direktsprünge:** App-Shortcuts greifen erst nach Entsperrung.
- **Speicher:** App-eigene Verzeichnisse auf dem Gerät; kein Quellcode-Push auf `main` (Releases nur als APK).

## Entwickler
- Armin Steinmair

## Rechtliches & Lizenz
- **Urheberrecht:** © 2026 Armin Steinmair. Alle Rechte vorbehalten (Quellcode nicht öffentlich).
- **Technik & Drittanbieter:** Gebaut mit Kotlin und Jetpack Compose; verwendete Open-Source-Bibliotheken unterliegen ihren jeweiligen Lizenzen (u. a. Apache 2.0).
- **Hinweis:** Die App dient ausschließlich der persönlichen Dokumentation. Sie ist kein Medizinprodukt und ersetzt keine ärztliche Diagnose oder Behandlung.