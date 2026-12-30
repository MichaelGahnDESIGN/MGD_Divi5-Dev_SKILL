# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier dokumentiert.

## [Unveröffentlicht]

- `/divi-mcp` gleicht die Werkzeugnamen und ihre Sichtbarkeit ab. Die Anleitung erklärt, welche Schritte bei Freigaben und Rückfragen der Divi-Oberfläche vorbehalten sind.

## [1.14.0] — 2026-12-25

- „Verbinde dich mit Divi MCP“ startet die Verbindungsprüfung und bei Bedarf die Einrichtung. „Nutze Divi MCP“ verwendet den passenden Zugang. Beide Clients erhalten die Befehlsvorlage `/divi-mcp`.
- Bei Aufgaben an bestehenden Divi-Seiten schlägt der Skill einen passenden Lesezugriff selbst vor. Vor dem Zugriff prüft er die Zuordnung zur Website und zur Umgebung.
- Divi MCP mit Codex bei jeder Einrichtung auf Shield-Sperren prüfen. [Anleitung mit beiden Namensräumen und Rücknahme](docs/DIVI5-MCP-SHIELD.md) ergänzt.

## [1.13.0] — 2026-12-18

- OpenDesign als optionale Empfehlung für Designbrief und klickbare Prototypen vor der nativen Divi-Umsetzung ergänzt.
- Neun lokale Funktionsprüfungen für Divi 5.20.1 dokumentiert, darunter Variablenmodi, Interaktionen, Components, Bulk Editing, Grid, SVG-Icons, Notes, Post Filter und Frontend-Vorschau.

- Divi-5-Funktionsatlas mit Herstellerquellen, Release-Chronik Juni bis Dezember 2026 und Praxisrezepten ergänzt. Skill und README verweisen auf den Quellenstand 5.20.1.

- Schraffurstandard für pluginverwaltete Inhalte im Divi Visual Builder ergänzt. Der Hinweis führt zur zuständigen Plugin-Verwaltung und erhält die nativen Designoptionen.
- ECC Core für Planung, Tests, Fehlersuche und Security-Review ausdrücklich in den Skill-Ablauf eingebunden. Agent, Scope und vorhandenen Installationsweg berücksichtigen; keine doppelte native/manuelle Vollinstallation.
- Gemeinsamen Skill-Updater für globale und projektbezogene Installationen dokumentiert. Lokale Anpassungen, Projekt-Pins und bestehende Manager erhalten; Dubletten nach Herkunft und Scope prüfen. Keine Produktversion oder Registry-Pins geändert.

## [1.12.0] — 2026-12-12

- Neues Doc `docs/WP-SHIELD-SECURITY.md`: Shield Security (Funktionsweise, Free gegen Pro, empfohlene Konfiguration, Notausgang, Fehlersuche, Quellen). Aus Hersteller-Doku gelesen, nicht an einer Installation getestet; Nicht-Belegtes ist markiert.
- `SKILL.md`: Link und Kurzregeln für Shield-Änderungen auf Live-Seiten.

## [1.11.0] — 2026-11-24

- Neues Doc `docs/DIVI5-KOMMANDOZENTRALE-UND-DESIGNSYSTEM.md`: sicherer Kommandozentrale-Ablauf, Variablen, Presets, Bibliothek, Theme Builder, Designsystem-Reihenfolge und Prüfliste.
- `SKILL.md`: Link auf das neue Doc.

## [1.10.0] — 2026-11-17

- `/divi-validate` ergänzt: nachweisorientierte Qualitätsprüfung für Divi-Seiten mit Struktur-, Zugänglichkeits-, Link-, Medien-, Performance- und Cache-Check.
- `/divi-responsive` ergänzt: sichtbare Prüfung an neun praxisnahen Viewport-Größen sowie an den Übergängen der Divi-Breakpoints.
- Neue Referenz `docs/DIVI5-QUALITÄTSSICHERUNG.md`: trennt belegte Browser-Ergebnisse, statische Risikoanalyse und offene Prüfungen. Keine automatische Änderung produktiver Seiten oder Caches aus Prüfabläufen.

## [1.9.0] — 2026-10-28

- Vier neue Docs: echte Blockdaten und REST-Fallen (an Dev-Installation Divi 5.18 geprüft), Werkzeuge (Kommandozentrale, Canvas, Schichten, Inspektor), Variablen/Presets/Komponenten, Katalog aller Modul-Einstellungen (113 Module aus dem Schema).
- `SKILL.md`: Kernregeln 9 bis 12 (kein Vorab-Escapen per REST, `_et_pb_use_builder`, Modul-Einstellungen, Builder-Werkzeuge).
- Offen und gekennzeichnet: Datenformat von Variablen/Presets nur aus Drittquellen, Wertformen für Spacing/Border/Animation sind Annahmen.

## [1.8.0] — 2026-10-28

- Vier quellenbelegte Recherche-Dokumente zu Divi 5 ergänzt: Blockformat, Funktionen und Releases (5.0 bis 5.17), Automatisierung (REST, WordPress-MCP, Abilities) sowie Module und Developer-Doku. Belegtes, Vermutetes und Offenes ist jeweils gekennzeichnet.
- Neuer Abschnitt "Seiten programmatisch erzeugen" in `SKILL.md` mit acht Kernregeln (Referenzseite zuerst, Entwurf statt Live, JSON-Escapes, Quellen trennen, Cache, Divi-KI-Datenschutz, Migrator, neue Funktionen).
- `/divi-module`: Hinweis auf Abweichungen zur offiziellen Developer-Doku (Registrierung, `module.json`-Schlüssel, `render_callback`).
- `docs/WISSENSSTAND.md` aktualisiert.

## [1.7.0] — 2026-10-23

- Zentralen MGD-Plugin-Katalog für WordPress- und Divi-Aufgaben ergänzt: passende eigene Plugins werden vor Neubau oder Drittanbieterempfehlung geprüft und nachvollziehbar vorgeschlagen.
- Versionierten JSON-Vertrag, Kompatibilitäts- und Datenschutzkriterien sowie den sicheren Adminbereich „Weitere MGD-Plugins“ dokumentiert.
- Katalogabruf an gültiges HTTPS, Schema-Prüfung, Datenminimierung und eine bewusste Installation mit Prüfsumme gebunden.

## [1.6.1] — 2026-10-23

- `/divi-debug` um eine dokumentierte Divi-5-Schutzregel für per WP-CLI/PHP geschriebene Blockinhalte ergänzt. Sie verhindert, dass `wp_update_post()` JSON-Unicode-Sequenzen wie `\u003c` entwertet und HTML-Tags als sichtbaren Text ausgibt.
- Eng begrenztes Reparaturbeispiel mit `$wpdb->update()`, Cache-Leerung und anschließender Frontend-/Visual-Builder-Prüfung ergänzt.

## [1.6.0] — 2026-10-23

- Eigenständigen `/fast-dev`-Begleit-Skill einschließlich MIT-Lizenz und Befehlsvorlagen für Claude Code und Codex ergänzt.
- README und Wiki um Installation, kurze Divi-Playbooks und Release-Abschluss erweitert.
- `/divi-release` erstellt bei beauftragter Veröffentlichung einen tatsächlichen GitHub-Release mit geprüftem Paket, Tag und Download-Prüfsumme; ein Website-Deployment bleibt getrennt.
- Versionsquelle nach Projekttyp wählen und veralteten Skill-Pfad in beiden Release-Befehlsvorlagen korrigiert.
- Release-Paket enthält auch die seit v1.3.0 auf `main` hinzugekommenen Divi-Workflows und Wissensstand-Ergänzungen.

## [1.5.0] — 2026-10-17

- Aktuelle offizielle Divi-5-Funktionen mit Quellen und Versionsabweichung dokumentiert.
- Native Module vor Code-Modul; Helper-Plugins nur für tatsächliche Funktionslücken.
- Gleichwertige vollständige Sicherungen, sichere Live-Diagnose und Builder-Rundlauf präzisiert.
- Inhaltsseiten, Complianz und Grenzen rechtlicher beziehungsweise barrierefreier Freigaben ergänzt.

## [1.4.1] — 2026-08-03

### Dokumentation und Pflege

- Wiki-Einstieg ohne pauschale „in Arbeit“-Markierungen vervollständigt.
- Einstiegseiten zu WordPress 7, sicherer Plugin-Entwicklung, Divi-Visual-Builder,
  Divi-Modulen und KI-Agenten ergänzt.
- Gemeinsamen Wissensstand für GitHub, Gitea und die interne Wissensbasis dokumentiert.
- Sicherheitsregel für die Veröffentlichung bestätigt: keine Backups, Zugangsdaten,
  Tokens, privaten Schlüssel, Kundendaten oder produktiven Konfigurationsdateien.

## [1.4.0] — 2026-08-02

### Hinzugefügt

- `/divi-builder` für sichere direkte Arbeit im Divi-5-Visual-Builder.
- Verbindlicher Ablauf für UpdraftPlus-Rückfallpunkte, geschützte globale Vorlagen, Drahtgitteransicht, Kommandozentrale und responsive Abnahme.
- Leitlinien für lokale Medien, konkrete Alternativtexte, native Divi-Icons und einen zurückhaltenden Glass-Eindruck ohne eigenes CSS.
- Wiki-Seiten zu Kommandozentrale, Visual-Builder-Workflow, Medien/Barrierefreiheit sowie Rank Math.

### Korrigiert

- Der Skill unterscheidet jetzt klar zwischen einer belegten Projektreferenz und einer ungesicherten Leistungsbehauptung.

## [1.3.0] — 2026-06-20

### Hinzugefügt

- `/divi-theme-builder` — Divi 5 Theme Builder: Header, Footer, Single Post, Archive, CPT-Templates, WooCommerce, Sticky Header, Dynamic Content
- `/divi-design-system` — Design System: Divi Global Colors, CSS Custom Properties, Fluid Typography mit `clamp()`, Button-Presets, Spacing-System, Colorscheme Generator (Divi 5.5+)
- `/divi-ai` — Divi AI Workflow: Was AI kann, wann Claude Code besser ist, DSGVO-Einschränkungen, Phasen-Workflow
- `/divi-canvas` — Divi Canvases: Popups, Off-Canvas Menüs, Scroll-Trigger, Exit-Intent, Timer, iOS Fix, ARIA
- Wiki: Divi Theme Builder, Divi Design System, Divi AI Workflow, Divi Canvas (4 neue Seiten)
- Beide neue Commands-Sets in `.claude/commands/` und `.codex/commands/`

---

## [1.2.0] — 2026-06-20

### Hinzugefügt

- `/divi-module` — Natives Divi 5 Custom Module erstellen (React/TSX, PHP Traits, `module.json`, Webpack-Externals, D5/D4-Kompatibilitätserkennung)
- `/divi-optimize` — Performance-Optimierung: Core Web Vitals, kritisches CSS, Script-Defer-Strategie, Bild-Optimierung, Caching-Konfiguration, ungenutzte WP-Scripts deaktivieren
- Wiki: GSAP SplitText — vollständiges Beispiel für Textanimationen (Zeichen, Wörter, Zeilen) mit Divi-Kompatibilität
- Beide neuen Commands in `.claude/commands/` und `.codex/commands/`

---

## [1.1.0] — 2026-06-20

### Hinzugefügt

- GitHub Wiki mit 12 Seiten und umfangreichen Code-Beispielen
  - Schnellstart — Installation und alle Slash-Commands mit Beispielen
  - Divi Child-Theme erstellen — vollständige Anleitung mit allen Dateien
  - WordPress-Plugin entwickeln — Sicherheit, AJAX, REST API
  - Animations-Stack — GSAP, Three.js, AOS, Lenis, Alpine.js, Swiper mit Divi-Fixes
  - DSGVO und Fonts — lokales Font-Hosting, Bunny Fonts, Checkliste
  - Divi-Quirks und Fixes — CSS-Spezifität, Builder-Ausschluss, jQuery noConflict
  - Docker-Entwicklungsumgebung — docker-compose.yml, WP-CLI, PHPMyAdmin
  - Library-Referenz — Lizenzen, Versionen, Download-Quellen, DSGVO-konforme Icons
  - Praxisbeispiel Unternehmenswebsite — Hero-Animation, Zähler, AJAX-Kontaktformular
  - Praxisbeispiel App-Landingpage — Three.js Partikel, horizontaler Scroll, Swiper
  - Praxisbeispiel WooCommerce — Template-Overrides, Produkt-Animationen, Payments

---

## [1.0.0] — 2026-06-20

### Hinzugefügt

- Haupt-Skill-Datei `skill/DIVI5-SKILL.md` mit vollständiger Dokumentation
- 11 Slash-Commands für Claude Code und ChatGPT Codex
- `/divi-install` — WordPress + Divi lokal installieren
- `/divi-install-docker` — Docker-Entwicklungsumgebung aufsetzen
- `/divi-childtheme` — Divi Child-Theme mit lokalem Font-Hosting erstellen
- `/divi-backup` — Lokales Backup (DB + Dateien)
- `/divi-dev` — Entwicklungs-Checkliste und Workflow
- `/divi-project-filesystem` — Projektordner mit MGD-AI-Basic-Projektordner
- `/divi-plugin` — WordPress-Plugin mit Sicherheits-Template erstellen
- `/divi-animations` — Animations-Bibliotheken lokal einbinden (GSAP, Three.js, AOS, Lenis, Swiper, Alpine, Tilt)
- `/divi-deploy` — Schrittweises Deployment auf Live-Server
- `/divi-debug` — Systematisches Debugging
- `/divi-release` — Versions-Bump und Release-Workflow
- DSGVO/EU-Datenschutz-Checkliste
- Vollständige Library-Lizenz-Übersicht (MIT + GSAP No-Charge)
- Divi-spezifische Quirks und Fixes für alle Animations-Libraries
- WordPress 7.0 Kompatibilität (PHP 8.3, Block API v3)
