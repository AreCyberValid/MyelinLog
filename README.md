# MyelinLog

Version: 0.61-beta

Android-App (Kotlin, Jetpack Compose) zur persönlichen Dokumentation im Alltag bei Multipler Sklerose:
täglicher Status mit körperlicher und geistiger Erschöpfung, Symptome, Notizen, schnelle Sprachmemos (Rec),
Arzttermine mit Erinnerung, Medikamente und Rezept-Ablaufdaten sowie Backup, Druck- und Teilfunktionen
für Berichte.

Die Oberfläche ist dreisprachig (DE / IT / EN) und kann oben rechts in der App umgeschaltet werden.
Alle Einträge werden standardmäßig lokal auf dem Gerät gespeichert.

## Neu in 0.61-beta

**Foto per Kamera.** In Medikamenten, Rezepten, Notizen und Arztterminen gibt es jetzt einen Kamera-Knopf. Ein Foto wird
**nicht** sofort gespeichert: zuerst erscheint ein Prüf-Dialog mit Vorschau, editierbarem Titelvorschlag und
optionalem Text. Gespeichert wird erst nach „Bestätigen & Speichern"; beim Abbrechen wird die temporäre
Bilddatei gelöscht. In den Listen ist ein Mini-Bild sichtbar, Antippen öffnet die Großansicht mit Zoom,
Bearbeiten und Löschen – beim Löschen eines Eintrags wird auch das Foto entfernt.

**Texterkennung auf dem Gerät.** Für Arzttermine liest Google ML Kit (Bündel „text-recognition", läuft
vollständig offline, kein Internet) Datum und Uhrzeit aus dem Foto und trägt sie im Dialog vor; alle Werte
lassen sich dort prüfen und korrigieren.

**Kalender nur nach ausdrücklicher Zustimmung.** Nach dem Speichern des Termins in MyelinLog fragt die App
explizit „Ja/Nein", ob der Termin zusätzlich in den Systemkalender eingetragen werden soll. Ohne „Ja" wird
kein Kalender-Intent gestartet.

**Vollständige Sprachumschaltung (DE / IT / EN).** Kacheln, Knöpfe, Bildschirm-Titel, Dialoge, Foto-Dialoge und
Statusmeldungen folgen jetzt konsequent der gewählten Sprache; die Texte liegen zentral in `UiTexte.kt`
(`de` / `it` / `en`). Bereits gespeicherte Einträge bleiben unverändert erhalten.

**Neu in 0.61-beta – Übersetzungen fertiggestellt.** Sämtliche bisher noch deutsch hardkcodierten Bildschirme
und Dialoge sind jetzt dreisprachig: „Mehr“, „Sonstiges“ (inkl. „Über dieses Projekt“, „Hinweis zur Nutzung“,
„Rechtliches & Lizenzen“, PayPal- und GitHub-Dialog), „Daten & Berichte“ (Backup, Drucken, Teilen),
„Rec“ (Sprachmemos inkl. Löschdialog), „Schub-Wächter“ (inkl. Legende), „Check-in“, die gespeicherten
Statusberichte, die Schnellanleitung (Start-Overlay und 4-Seiten-Dialog) sowie die Details auf der
Symptom-Seite. Der einzige verbleibende feste Text ist der Produktname „MyelinLog-MS“.

Nicht übersetzt (und bewusst so gelassen): die in den Daten gespeicherten Auswahl-Beschriftungen wie
Symptome/Gründe, Tageszeiten („Morgens“, „Mittags“, …) und Alarm-Vorlauf („Pünktlich“, „10 Min. vorher“, …).
Sie sind Teil der gespeicherten Einträge und Wecker; eine Übersetzung oder Migration würde bestehende
Daten und Erinnerungen zerstören.

Für die Kamera wird beim ersten Foto die Systemberechtigung `CAMERA` angefragt; Bilder liegen im privaten
App-Speicher (`filesDir/fotos`), Aufnahmen vor der Bestätigung im App-Cache. Freigegebene Dateien werden über
einen `FileProvider` übergeben.

## Wichtige Hinweise

**Kein Medizinprodukt.** MyelinLog dient ausschließlich der persönlichen Dokumentation im Alltag und
ersetzt keine ärztliche Beratung, Diagnose oder Behandlung. Bei neuen, zunehmenden oder akuten Beschwerden
wende dich bitte an deine behandelnde Ärztin oder deinen behandelnden Arzt; im medizinischen Notfall
wähle den Notruf 112 (bzw. 118 in Südtirol).

**Datenschutz & Datenspeicherung.** MyelinLog selbst sendet keine Daten an eigene Server und nutzt kein
Tracking; Einträge werden standardmäßig lokal auf dem Gerät abgelegt. Eine Weitergabe erfolgt nur, wenn
du selbst Funktionen wie Backup, Drucken, Teilen oder Kalender-Export nutzt. Für Geräteschutz sowie
automatische System- oder Cloud-Backups (z. B. Google- oder Hersteller-Cloud) ist der Nutzer selbst
verantwortlich. Für regelmäßige eigene Backups ist ebenfalls der Nutzer selbst verantwortlich.

## Start-Schutz

Beim allerersten Start zeigt die App die Nutzungsbedingungen mit Pflicht-Checkbox und verlangt ein
eigenes Passwort (mit Wiederholung). Fingerabdruck / Gesichtserkennung lassen sich optional aktivieren,
standardmäßig sind sie aus. Bei jedem weiteren Start entsperrt die App – wenn aktiviert – direkt über den
System-Biometrie-Dialog, sonst über die Passworteingabe. Es gibt unbegrenzt viele Versuche, keine Sperre
und keine automatische Löschung; das Passwort wird lokal als Salt + SHA-256-Hash gespeichert. Da die App
keinen Server hat, gibt es keine Passwort-Wiederherstellung. In „Mehr“ kann das Passwort geändert oder
entfernt und die Biometrie wieder ausgeschaltet werden.

## Bau

Voraussetzungen: JDK 17+, Android SDK (Plattform Android 36, Build-Tools 36.0.0) und Gradle.

```
gradle assembleDebug
```

Die fertige Debug-APK liegt danach unter `app/build/outputs/apk/debug/`.

Alternativ: das Projekt in Android Studio öffnen (Projektordner wählen, Sync abwarten,
danach „Run" bzw. „Build > Build APK(s)"). Der SDK-Pfad wird – wie von Android Studio üblich –
über `local.properties` mit `sdk.dir` gesetzt; diese Datei ist nicht im Repository enthalten.

Mindest-API: 26 · Ziel-API: 35 · Kompiliert gegen API 36.

Hinweis: Die Texterkennung (Google ML Kit, gebündeltes Modell) ist als Abhängigkeit eingebaut und macht die
Debug-APK deutlich größer. Der erste `gradle assembleDebug` lädt diese Bibliotheken einmalig aus dem Netz;
danach kann offline gebaut werden.

## Entwickler

Armin Steinmair – Privatprojekt, in der Freizeit entwickelt.
