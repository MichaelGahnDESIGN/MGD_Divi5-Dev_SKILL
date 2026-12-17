---
tags: [wordpress, divi5, funktionstest]
status: abgeschlossen
date: 2026-12-18
---

# Divi 5.20.1 – lokaler Funktionsnachweis

Getestet am 17./18. Dezember 2026 in einer frischen WordPress-Installation mit **WordPress 7.1.5, PHP 8.5.13, MariaDB 11.4 und Divi 5.20.1**. Docker veröffentlichte WordPress ausschließlich am lokalen Loopback. Die Seiten, Beiträge und Konten enthielten fiktive Daten. Die Ausgangstests für Komponenten und verschachtelte Variablen begannen mit 5.19.1. Anschließend wurde ein lokal bereitgestelltes ZIP mit Theme-Version 5.20.1 in derselben Testinstanz installiert. Der Builder lief in Chromium über Playwright. Für Frontend-Prüfungen wurde ein eigener Browserkontext ohne WordPress-Anmeldung verwendet.

## Ergebnisse

| Funktion | Ergebnis und Nachweis |
|---|---|
| **Design-Variablen, verschachtelte Texte und Modi** | **Bestanden.** Im Variable Manager öffnete `{{` die Auswahl. Eine Textvariable als Teil einer anderen Textvariable löste sich im gespeicherten Frontend als `Divi: Nativ verbunden` auf. In 5.20.1 ließen sich eine Textvariablengruppe und der Modus `Abend QA` anlegen. Eine Überschrift mit diesem Modus zeigte im Builder und ausgeloggt `Divi: Abendvariante`. Der Modus griff über die verschachtelte Variable. Geprüft wurde die Zuweisung am Modul. |
| **Farbmodus per Interaktion** | **Bestanden mit Mobilbefund.** Auf einer Überschrift lag eine Farbvariable mit hellem Standard und dunkelblauem Modus. Am Button wurde **Click → Toggle Mode → Zielüberschrift → Farbmodus** gewählt. Zwei Klicks ergaben im ausgeloggten Frontend die berechneten Farben `#fde68a → #312e81 → #fde68a`. Bei 390 px Browserbreite bestätigte ein Touch-Test dieselbe Folge am Ziel. Eine zweite Überschrift mit derselben Variable blieb hell. Am schmalen Grid-Testlayout verdeckte die Nachbarspalte einen Teil der überstehenden Buttonfläche. Die Buttonmitte war dort nicht zuverlässig antippbar. |
| **Components und lokale Felder** | **Bestanden.** Im Builder eine Überschrift als Component gespeichert, im Components Manager wiedergefunden, das Überschriftenfeld pro Instanz freigegeben und eine zweite Instanz erstellt. Die gespeicherte Seite zeigte gleichzeitig `Testüberschrift Alpha` und `QA lokale Instanz`. Beide lokalen Texte blieben getrennt. |
| **Auswahl aller Module eines Typs und Bulk Editing** | **Bestanden mit Einschränkung im getesteten Aufbau.** **Rechtsklick → Select → All Headings** wählte zunächst alle drei Überschriften und öffnete die gemeinsame Ansicht **Elements**. Der untere Rand von 37 px griff nur beim normalen Modul. Die zwei Component-Instanzen blieben bei 0 px. Nach Duplizieren des normalen Moduls und erneutem gemeinsamen Bearbeiten lagen beide normalen Überschriften bei 41 px, die zwei Component-Instanzen weiterhin bei 0 px. Das Überschriftenfeld war lokal freigegeben. Spacing war im Test nicht lokal freigegeben. |
| **CSS Grid Editor** | **Bestanden.** An einer Spalte **Design → Layout → Grid → Open Grid Editor** gewählt und zwei Spalten mit 24 px horizontalem Abstand gespeichert. Der Browser berechnete `display: grid` und 24 px Abstand bei 1280 und 390 px. Die gemessenen Tracks waren im Ausgangsaufbau 500 + 500 px bzw. 144 + 144 px. Der spätere Buttonüberstand gehört zum Testlayout mit zusätzlicher Seitenspalte. |
| **Icon Manager und SVG-Ausgabe** | **Bestanden.** Eine selbst erzeugte SVG-Raute in die Sammlung `QA Formen` importiert, im Icon Picker gewählt und im Icon-Modul gespeichert. Die ausgeloggte Seite verwendete die lokal ausgelieferte SVG-Datei als CSS-Maske. Die Datei antwortete mit HTTP 200. |
| **Divi Notes** | **Bestanden auf bereits gespeicherten Modulen.** Die Notiz über das Kontextmenü einer Überschrift erstellt, nach Neuladen mit Bezug `Heading` wiedergefunden und in **Resolved** verschoben. Der Text erschien nicht im ausgeloggten Frontend. Bei einem früheren Versuch in 5.19.1 auf per Testdaten angelegten, im Builder noch nicht gespeicherten Elementen blieb die Notiz bestehen, ihr Bezug wurde nach dem Neuladen jedoch als `removed item` angezeigt. Testablauf für neu erzeugte Layouts daher mit einem ersten Builder-Speichern beginnen. |
| **Loop Builder und Post Filter** | **Bestanden.** Eine Loop-Überschrift mit `Loop Post Title` zeigte drei Beiträge. Post Filter mit dieser Überschrift als Zielloop verbunden. Suche nach `Rote` und **Apply** reduzierten die Liste auf `Rote Eiche` und setzten einen URL-Parameter. Neuladen derselben URL zeigte weiterhin nur den Treffer. **Reset** stellte die drei Beiträge wieder her. |
| **Command Center → Preview On Front End** | **Bestanden.** Der Befehl wurde als `Preview On Front End Page` gefunden und öffnete einen separaten Tab mit der WordPress-Frontend-Vorschau. Der Builder blieb im ursprünglichen Tab geöffnet. |

## Für die Projektpraxis

- Vor Sammeländerungen in **Layers** prüfen, welche Module zu Komponenten gehören. Gemeinsame Stile bei synchronisierten Instanzen im Komponenten-Editor ändern oder das benötigte Feld gezielt für die Instanz freigeben. Änderungen nach dem Speichern an repräsentativen Modulen im Frontend messen.
- Bei Modus-Schaltern reicht der Farbwechsel allein für die mobile Abnahme nicht. Trefferfläche des vollständigen Buttons, Textumbruch, Grid-Spaltenbreite und Kontrast in beiden Zuständen separat prüfen.
- Vor redaktionellen Notizen auf frisch erzeugten Layouts im Visual Builder speichern und den Elementbezug nach Neuladen kontrollieren.
- Gefilterte Seiten zusätzlich als gespeicherten Direktlink prüfen. Im getesteten Ablauf war der URL-Zustand auch nach Neuladen wiederherstellbar.

## Umfang

Geprüft sind die beschriebenen Bedienwege und Messwerte. Eigene Slot-Inhalte in Komponenten, die Einzelaktionen **Add Mode** und **Remove Mode**, dynamische Besucher-Umschaltung von Textvariablen, WooCommerce-Produktfilter, echte E-Mail-Benachrichtigungen, Divi AI, MCP, Rollen und eine umfassende Barrierefreiheitsprüfung wurden in diesem Lauf nicht ausgeführt. Die Testseiten dienten als technische Funktionsproben und wurden ausschließlich lokal veröffentlicht.

[Zur Funktionsübersicht und Release-Chronik](DIVI5-FUNKTIONSATLAS-2026-12.md)

Herstellerreferenzen: [Versionsverlauf](https://help.elegantthemes.com/en/articles/9973580-divi-5-update-status) · [Variablenmodi](https://help.elegantthemes.com/en/articles/18629609-variable-modes-and-groups-in-divi-5) · [Mehrfachbearbeitung](https://help.elegantthemes.com/en/articles/17633664-multi-select-and-bulk-editing-in-divi-5) · [Components](https://help.elegantthemes.com/en/articles/17438180-components-in-divi-5) · [Grid Editor](https://help.elegantthemes.com/en/articles/15847488-the-grid-editor-in-divi-5) · [Icon Manager](https://help.elegantthemes.com/en/articles/17693045-the-icon-manager-in-divi-5) · [Post Filter Items](https://help.elegantthemes.com/en/articles/16187393-the-post-filter-items-in-divi-5)
