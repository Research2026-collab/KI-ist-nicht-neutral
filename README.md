# KI ist nicht neutral

Interaktive Konzeptlandkarte mit ausfüllbarem Reflexionsbogen zum Modul 6 der Berufseinführung 2026 der KEB Deutschland. Die Seite begleitet den Input "KI an unserer Haltung und Menschenbild ausrichten" und gibt Teilnehmenden die Inhalte der Präsentation zum Nachlesen und Weiterarbeiten an die Hand.

## Inhalt

Die Konzeptlandkarte ordnet die Folieninhalte in sechs Felder, die jeweils eine Reihe von Kästen enthalten. Ein Klick auf einen Kasten öffnet den zugehörigen Text samt Quellenangabe direkt im Feld. Der Reflexionsbogen besteht aus zwei Teilen. Teil 1 legt das Selbstverständnis der KEB Deutschland an das eigene Angebot oder Projekt an. Teil 2 hält Entscheidungen zu Alignment, Delegation, Unterstützung, Transparenz und Human in the Loop fest. Die Literaturliste folgt dem APA-Stil.

## Nutzung

Die Seite besteht aus einer einzigen Datei, `index.html`. Sie lässt sich lokal per Doppelklick im Browser öffnen und braucht weder Server noch Installation. Für die Veröffentlichung auf GitHub Pages genügt es, die Datei im Wurzelverzeichnis des Repositorys abzulegen und unter Settings, Pages den Branch `main` mit dem Ordner `/ (root)` auszuwählen.

Der Reflexionsbogen speichert Eintragungen im `localStorage` des jeweiligen Browsers. Die Daten bleiben auf dem Gerät der Nutzerin oder des Nutzers und werden nicht übertragen. Über "Als Word-Datei speichern" entsteht eine `.doc`-Datei, die sich in Word öffnen lässt, "Text kopieren" legt den Inhalt in die Zwischenablage.

## Aufbau und Anpassung

Alle Inhalte stehen am Anfang des Skripts in `index.html` als einfache Datenobjekte.

| Objekt | Inhalt |
|---|---|
| `FIELDS` | Felder mit Titel, Kästen (Überschrift und Text), Quellenzeile und optionalem Link |
| `TEIL1`, `TEIL2` | Fragen und Aufträge des Reflexionsbogens |
| `LIT` | Literaturliste |

Die Farben sind im `:root`-Block am Anfang des Stylesheets als Variablen definiert. Das KEB-Blau (`#4A79BC`) steht in `--brand`. Die Seite passt sich der Hell- oder Dunkelansicht des Geräts an.

## Schrift und Datenschutz

Die Seite lädt keine Schriften und keine anderen Inhalte von fremden Servern. Als Schrift ist Avenir Next beziehungsweise Avenir eingetragen, die auf macOS und iOS bereits installiert sind. Auf Geräten ohne Avenir, etwa unter Windows oder Android, erscheint Helvetica oder Arial. Avenir ist eine lizenzpflichtige Schrift und deshalb nicht in das Repository eingebunden. Wer die Schrift auf allen Geräten einheitlich ausliefern möchte, benötigt eine Webfont-Lizenz und bindet die Dateien per `@font-face` ein. Der Eintrag `--text` im `:root`-Block legt die Schrift fest.

## Lizenz und Rechte

Die Inhalte stehen unter der Lizenz Creative Commons Namensnennung, nicht kommerziell 4.0 International (CC BY-NC 4.0). Der Lizenztext liegt unter https://creativecommons.org/licenses/by-nc/4.0/deed.de.

Das Logo der KEB Deutschland ist von dieser Lizenz ausgenommen. Es liegt bei der KEB Deutschland, und eine Weitergabe oder Veränderung bedarf deren Zustimmung.

## Autorin

Elisabeth Vanderheiden, 2026

## Quellen

Die Texte stammen aus der Präsentation "KI ist nicht neutral" (Modul 6, Berufseinführung 2026). Die vollständigen Literaturangaben stehen im Abschnitt Literatur der Seite.
