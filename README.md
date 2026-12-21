# MyelinLog-MS

Android-App (Kotlin, Jetpack Compose, DE/IT/EN) zur persönlichen MS-Dokumentation mit lokaler Datenhaltung.

## Warum die App entstanden ist
Für den Alltag mit Multiple Sklerose fehlte eine kompakte, werbefreie App, die Termine, Arzttermine, Medikamente, Rezepte, Fotos und Sprachnotizen an einem Ort bündelt – ohne Cloud-Zwang und mit voller Kontrolle über die eigenen Daten.

## Neu in v0.77
- **Löschen jetzt überall:** Notizen und gespeicherte Status-Berichte lassen sich direkt in der App entfernen (Papierkorb-Symbol mit Rückfrage). Das Foto einer Notiz und die Sprachmemos eines Berichts werden dabei mit gelöscht.
- **Berichte ohne „0 / 0“:** In Druck und Text-Export steht bei der Erschöpfung „–“, wenn kein Wert erfasst wurde.
- **Startbild ohne Versionsnummer:** Die Version steht nur noch unter „Mehr → Über dieses Projekt“.
- **Drei Schriftstufen:** Standard / Groß / Sehr groß, inklusive Anpassung der Abstände; Screens und Dialoge scrollen bei „Sehr groß“ vertikal.
- **Dreisprachig:** Alle Texte in DE / IT / EN, oben rechts umschaltbar.

## Für Tester (Umstieg von einer Debug-APK)
1. In der App ein Backup anlegen (`Mehr → Backup`) und die Datei sicher ablegen.
2. Die alte Debug-App auf dem Gerät deinstallieren.
3. `MyelinLog-release-0.77.apk` installieren (Signatur unterscheidet sich von der Debug-Version, ein Update darüber ist nicht möglich).
4. In der neuen App das Backup einspielen.

## Versionshistorie (Auszug)
- **0.77 (versionCode 13):** Löschen für Notizen und Status-Berichte, Bericht-Fix „0/0“ → „–“, Startbild ohne Versionsanzeige, Release-APK `MyelinLog-release-0.77.apk`.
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