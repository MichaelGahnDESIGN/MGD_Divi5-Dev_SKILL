<!-- MGD-HEADER -->
<p align="center"><a href="https://Michael-Gahn.de"><img src="assets/mgd-logo.png" alt="Michael Gahn DESIGN" width="48"></a></p>

<p align="center"><img src="assets/banner.svg" alt="MGD Divi5 Dev" width="100%"></p>

<p align="center">
  <img alt="Lizenz" src="https://img.shields.io/github/license/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL?label=Lizenz">
  <a href="https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL?label=Release"></a>
  <a href="https://Michael-Gahn.de"><img alt="by Michael Gahn DESIGN" src="https://img.shields.io/badge/by-Michael%20Gahn%20DESIGN-cd1616"></a>
</p>
<!-- /MGD-HEADER -->

# MGD Divi 5 Dev Skill

Ein umfangreicher Skill für Claude Code und ChatGPT Codex, der KI-Agenten dazu befähigt,
professionell mit WordPress und Divi 5 zu entwickeln und zu designen. Animationen,
Scroll-Effekte, Three.js, eigene Plugins, Child-Themes — alles nach MGD-Standard: sauber,
sicher, DSGVO-konform und kommerziell nutzbar.

Dieser Skill ist kein Schnellschuss. Er entstand aus echter Arbeit mit WordPress, Divi und
KI-Agenten im Agentur-Alltag von Michael Gahn DESIGN — und soll genau das widerspiegeln.

## Wissensstand und Pflege

Der Skill, die GitHub-Wiki und die ausführliche interne Wissensbasis werden gemeinsam gepflegt.
Die GitHub-Wiki ist der lesbare Einstieg; der Skill enthält verbindliche Arbeitsregeln; die
interne Wissensbasis vertieft einzelne Themen. Vor einer produktiven Änderung haben die aktuelle
Herstellerdokumentation und die konkret geprüfte Installation immer Vorrang.

Die Einstiegsbereiche der Wiki sind **nutzbar und gepflegt**, nicht bloß Platzhalter. Offene Punkte
werden ausschließlich auf der jeweiligen Seite als konkrete Prüffrage markiert. Den vollständigen
Abgleich beschreibt [der Wissensstand](docs/WISSENSSTAND.md).

## Für Wen Ist Dieser Skill Gedacht?

- Entwickler und Designer, die mit Claude Code oder ChatGPT Codex an WordPress/Divi-Projekten arbeiten
- Agenturen, die ihren Agenten klare Regeln und Qualitätsstandards für WordPress-Arbeit mitgeben wollen
- Menschen, die Divi-Child-Themes, eigene WordPress-Plugins und Animationen professionell umsetzen möchten
- Projekte, bei denen DSGVO-Konformität, lokale Assets und kommerzielle Nutzbarkeit Pflicht sind

## Divi MCP in eigenen Worten nutzen

| Deine Bitte | So reagiert der Skill |
| --- | --- |
| „Verbinde dich mit Divi MCP“ | Er prüft die Verbindung zur gewünschten Website und führt bei Bedarf durch die Einrichtung. |
| „Nutze Divi MCP“ | Er prüft den Zugriff lesend. Du kannst direkt eine Aufgabe ergänzen, etwa „Liste die Module der Startseite auf“. |
| „Welche Presets verwendet meine Divi-Startseite?“ | Der Skill schlägt Divi MCP selbst vor, wenn er dafür Daten aus WordPress braucht. |

Bei mehreren Websites fragt der Skill nach dem Ziel. Für einen reinen Verbindungstest genügt Lesezugriff. Die [Anleitung für Codex und Shield Security](docs/DIVI5-MCP-SHIELD.md) erklärt die beiden REST-Ausnahmen und den Umgang mit einem Einmallink.

## Was dieser Skill macht

| Befehl | Was passiert |
|--------|-------------|
| `/fast-dev` | Eigenständiger Begleit-Skill: kurzes Playbook, gezielte Prüfungen und freigegebene Veröffentlichung |
| `/divi-install` | WordPress + Divi lokal installieren und konfigurieren |
| `/divi-install-docker` | Docker-Entwicklungsumgebung für WordPress + Divi aufsetzen |
| `/divi-childtheme` | Divi Child-Theme mit korrekter Struktur, lokalen Fonts und Enqueue erstellen |
| `/divi-backup` | Lokales Backup von Datenbank und Dateien erstellen |
| `/divi-mcp` | Divi MCP prüfen, mit `verbinden` einrichten oder eine konkrete Aufgabe übergeben |
| `/divi-dev` | Entwicklungs-Checkliste, Datei-Watcher, Workflow-Übersicht starten |
| `/divi-project-filesystem` | Projektordner mit MGD-AI-Basic-Projektordner anlegen |
| `/divi-plugin` | Neues WordPress-Plugin für Divi erstellen (sicher, strukturiert) |
| `/divi-animations` | Animations-Bibliotheken lokal einbinden und konfigurieren |
| `/divi-deploy` | Deployment auf Live-Server durchführen |
| `/divi-debug` | Systematisches Debugging von Divi-Problemen |
| `/divi-release` | Versions-Bump, CHANGELOG, Release-Workflow |
| `/divi-module` | Natives Divi 5 Custom Module erstellen (React/TSX + PHP Traits) |
| `/divi-optimize` | Performance optimieren — Core Web Vitals, Caching, Bilder |
| `/divi-theme-builder` | Header, Footer, Single Post, Archive, CPT-Templates im Theme Builder |
| `/divi-design-system` | Design Variables, Fluid Typography mit clamp(), Presets, Colorscheme |
| `/divi-ai` | Divi AI sinnvoll einsetzen — Workflow, Grenzen, DSGVO |
| `/divi-canvas` | Popups, Off-Canvas Menüs, Scroll-Trigger, Exit-Intent mit Divi Canvases |
| `/divi-builder` | Sichere direkte Arbeit im Divi-5-Visual-Builder: Kommandozentrale, Drahtgitter, Medien, Responsive- und SEO-Abnahme |
| `/divi-validate` | Nachweisorientierte Qualitätsprüfung: Struktur, Barrierefreiheit, Links, Medien, Performance-Risiken und Cache |
| `/divi-responsive` | Responsive-Abnahme an neun Viewport-Größen einschließlich Breakpoint-Übergängen |

## Grundregeln — Was Dieser Skill Immer Tut

Diese Regeln sind nicht verhandelbar und gelten für jeden Output:

- **Umlaute korrekt** — ä, ö, ü, ß statt ae/oe/ue/ss
- **Deutsch** — alle Erklärungen, Kommentare und Texte auf Deutsch
- **Lokal** — Fonts, Libraries, Icons, Scripts immer lokal hosten (kein CDN ohne explizite Erlaubnis)
- **DSGVO-konform** — keine Google Fonts direkt, kein externes IP-Logging, kein Tracking ohne Consent
- **Kommerziell nutzbar** — nur MIT-lizenzierte oder anderweitig frei kommerziell nutzbare Libraries
- **Sicherheit** — Nonces, Capability-Checks, Sanitization und Escaping bei jedem Plugin
- **Neues Projekt → Projektordner** — Hinweis auf MGD-AI-Basic-Projektordner
- **Fragen bei Unklarheit** — sofort fragen, bevor Code produziert wird

## Erlaubte Libraries (Lizenz-Übersicht)

| Library | Lizenz | Version | Zweck |
|---------|--------|---------|-------|
| Three.js | MIT | r175 | 3D-Grafik |
| GSAP + ScrollTrigger | No-Charge (Webflow) | 3.12.5+ | Hochwertige Animationen |
| AOS | MIT | 2.3.4 | Scroll-Entrance-Animationen |
| Lenis | MIT | 1.3.23 | Smooth Scroll |
| Vanilla Tilt.js | MIT | 1.8.1 | 3D-Tilt-Effekte |
| Alpine.js | MIT | 3.15.12 | UI-Interaktivität |
| Swiper.js | MIT | 12.2.0 | Slider/Karussell |
| Bunny Fonts | Gratis | — | Externer Font-Dienst; nur nach Datenschutzprüfung und ausdrücklicher Freigabe, lokale Fonts bleiben Standard |

GSAP ist seit 30. April 2025 vollständig kostenlos, auch kommerziell — inkl. ScrollTrigger,
SplitText und allen ehemaligen Club-Plugins. Nutzbar für alle normalen Websites und
Client-Projekte ohne Einschränkungen.

## Schnellstart

```bash
# Claude Code
git clone https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL.git ~/.claude/skills/MGD_Divi5-Dev_SKILL
```

```bash
# ChatGPT Codex
git clone https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL.git ~/.codex/skills/MGD_Divi5-Dev_SKILL
```

Der Skill selbst (`SKILL.md`) wird durch den Klon nach `~/.claude/skills/` automatisch
erkannt. Die Slash-Commands (`/divi-install`, `/divi-childtheme`, …) liegen dagegen unter
`.claude/commands/` **innerhalb** des geklonten Ordners — Claude Code durchsucht diesen
Pfad nicht automatisch. Damit die Commands wirklich verfügbar sind, zusätzlich verlinken:

```bash
# Einmalig: Slash-Commands aus dem Skill in die globalen Commands verlinken
mkdir -p ~/.claude/commands
for f in ~/.claude/skills/MGD_Divi5-Dev_SKILL/.claude/commands/*.md; do
  ln -sf "$f" ~/.claude/commands/"$(basename "$f")"
done
```

Ohne diesen Schritt funktioniert der Skill trotzdem — Claude erkennt ihn über die
Beschreibung in `SKILL.md` und kann ihn bei passenden Anfragen selbst laden — nur die
festen `/divi-*`-Kürzel sind dann nicht als eigene Slash-Commands eingerichtet.

Dann im Projekt-Kontext:

```text
/divi-builder
Bearbeite die Startseite ausschließlich mit nativen Divi-5-Modulen.
Header, eigenes Menü und Footer dürfen nicht verändert werden.
Nutze UpdraftPlus als Rückfallpunkt und prüfe Rank Math vor dem Speichern.
```

```text
/divi-childtheme
Erstelle mir ein Divi Child-Theme für ein lokales Projekt.
Theme-Name: "Mein Shop Child"
Primärfarbe: #ce1517
Schrift: Open Sans (lokal)
```

```text
/divi-plugin
Erstelle ein WordPress-Plugin das nach dem Absenden eines Kontaktformulars
eine E-Mail sendet und den Eintrag in einer Custom-Tabelle speichert.
```

```text
/divi-animations
Binde GSAP mit ScrollTrigger lokal ein und erstelle Scroll-Animationen
für alle Divi-Sektionen auf der Startseite.
```

## Schnell umsetzen mit `/fast-dev` · ab v1.6.0

Der [Fast-dev-Skill](fast-dev/SKILL.md) ist im Repository und im Release-ZIP
enthalten. Er ergänzt die Divi-Fachregeln um kurze Playbooks und kleine nutzbare
Schritte. Native Divi-Module und Theme Builder bleiben die erste Wahl;
Wartungsmodus, Zugriffsschutz und erforderliche Rückfallpunkte gelten weiter.

Den Begleit-Skill zusätzlich als eigenen Ordner installieren (leeres Ziel;
bestehende Anpassungen vor Updates sichern):

```bash
# Codex, nach dem obigen Klon
cp -R ~/.codex/skills/MGD_Divi5-Dev_SKILL/fast-dev ~/.codex/skills/fast-dev
```

```bash
# Claude Code, nach dem obigen Klon
cp -R ~/.claude/skills/MGD_Divi5-Dev_SKILL/fast-dev ~/.claude/skills/fast-dev
```

Claude-Code-Commands mit dem oben beschriebenen Schritt verlinken; dabei wird
auch `fast-dev.md` berücksichtigt. In Codex den installierten Skill mit
`$fast-dev` aufrufen. `.codex/commands/fast-dev.md` ist eine Vorlage für
Umgebungen mit Unterstützung eigener Commands. Gleichnamige Fast-dev-Kopien
aus mehreren MGD-Repositories nur einmal installieren.

- [Fast-dev im Wiki](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL/wiki/Fast-Dev-und-Releases)
- [Release v1.6.0](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL/releases/tag/v1.6.0)

`/divi-release` und der ergänzte `/dev`-Workflow schließen eine beauftragte
Veröffentlichung mit Version, Changelog, geprüftem Paket, Tag und tatsächlichem
GitHub-Release ab. Ein Website-Deployment bleibt ein eigener Auftrag.

## Divi-5-Funktionsreferenz

Mit **v1.14.0** kannst du Divi MCP in Alltagssprache aufrufen. OpenDesign ist optional für Designbriefs und klickbare Entwürfe. Der [lokale Funktionsnachweis](docs/DIVI5-LOKALER-FUNKTIONSTEST-2026-12.md) ergänzt die Herstellerdokumentation um Browserprüfungen für Divi 5.20.1. [Release und geprüftes ZIP](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL/releases/tag/v1.14.0)

Der [Funktionsatlas und die Release-Chronik](docs/DIVI5-FUNKTIONSATLAS-2026-12.md) verlinken offizielle Anleitungen für den Visual Builder, native Module, Theme Builder, Designsystem und Automatisierung. Stand 17.12.2026.

## Repository-Struktur

```text
MGD-Divi5-Dev/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── bug_report.md
├── fast-dev/                 ← Eigenständiger Skill + MIT-Lizenz
├── .claude/
│   └── commands/             ← Claude Code Slash-Commands
│       ├── fast-dev.md
│       ├── divi-install.md
│       ├── divi-install-docker.md
│       ├── divi-childtheme.md
│       ├── divi-backup.md
│       ├── divi-dev.md
│       ├── divi-project-filesystem.md
│       ├── divi-plugin.md
│       ├── divi-animations.md
│       ├── divi-deploy.md
│       ├── divi-debug.md
│       ├── divi-release.md
│       ├── divi-module.md
│       ├── divi-optimize.md
│       ├── divi-theme-builder.md
│       ├── divi-design-system.md
│       ├── divi-ai.md
│       └── divi-canvas.md
├── .codex/
│   └── commands/             ← ChatGPT Codex Commands (gleiche Dateien)
└── SKILL.md                  ← Vollständige Skill-Dokumentation (muss im Repo-Root
                                 liegen, sonst erkennt Claude Code den Skill nicht)
```

## Was Der Skill Enthält

### Sicherer Divi-5-Visual-Builder-Workflow

Der neue `/divi-builder`-Befehl schließt eine typische Lücke zwischen „Layout gestalten“ und „sicher auf einer echten Website arbeiten“:

1. Rückfallpunkt, Zielseite und Wartungsmodus prüfen.
2. Geschützte globale Vorlagen wie Header, eigenes Menü und Footer klar aus dem Arbeitsbereich ausschließen.
3. In der Drahtgitteransicht die bestehende Struktur verstehen, statt versehentlich in die falsche Sektion zu schreiben.
4. Die Kommandozentrale mit `⌘ K` beziehungsweise `Strg K` verwenden. Sie ergänzt Elemente abhängig von der aktuellen Auswahl – deshalb wird die Auswahl immer vor dem Einfügen geprüft.
5. Neue Elemente eindeutig beschriften, lokale Medien mit passenden Alternativtexten einfügen und alle Breakpoints prüfen.
6. Erst dann speichern und über Rank Math die SEO-Grundlagen kontrollieren.

Der Workflow ist besonders sinnvoll für Agentur-Websites, auf denen bereits globale Vorlagen, reale Referenzen und geschäftskritische Kontaktstrecken vorhanden sind.

### WordPress Plugin-Entwicklung
Vollständige Plugin-Struktur mit korrektem Header, Lifecycle-Hooks, Sicherheits-Template
(Nonces, Capability-Checks, Sanitization, Escaping), AJAX-Handler, REST-API-Endpunkte,
Datenbank-Interaktionen via `$wpdb`, Custom Post Types und Taxonomien, Settings API.

### Divi Child-Themes
Komplette Child-Theme-Struktur mit lokalem Font-Hosting (@font-face, kein Google Fonts CDN),
korrektem Enqueue via `functions.php`, SCSS-Vorbereitung, Divi-Builder-Kompatibilität.

### Animations-Stack
Vollständige lokale Integration von Three.js, GSAP + ScrollTrigger, AOS, Lenis,
Vanilla Tilt, Alpine.js und Swiper — alle mit Divi-spezifischen Quirks und Fixes:
- `window.load` statt `DOMContentLoaded` wegen Divi Lazy-Loading
- `wp-admin`-Check um Builder-Konflikte zu vermeiden
- `jQuery`-noConflict-Pattern
- `ScrollTrigger.refresh()` nach AJAX-Content
- Lenis + Divi Anchor-Scroll Konflikt-Fix
- Alpine.js + `wp_kses_post()` Workaround

### DSGVO / EU-Datenschutz
Vollständige Checkliste: Google Fonts deaktivieren, lokale Fonts, Consent-Management,
SSL, keine externen Tracker ohne Zustimmung.

### Docker-Entwicklungsumgebung
`docker-compose.yml` für lokale WordPress + Divi Entwicklung mit PHP 8.3,
`.env`-Template, WordPress-Debug-Einstellungen.

### Deployment-Workflow
Schrittweises Deployment mit Backup, `wp search-replace`, Cache-Clearing und Tests.

## 🔄 Skills und ECC aktuell halten

`/skill-update` aus [MGD Todo](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) prüft globale Skill-Ordner und ausdrücklich ausgewählte Projekte. Er erkennt identische oder abweichende Kopien und schützt lokale Anpassungen sowie festgelegte Projektversionen. Unveränderte registrierte Kopien lassen sich mit Sicherung aktualisieren. Git-Checkouts und native Plugins wie ECC bleiben bei ihrem eigenen Updateverfahren.

ECC Core ergänzt Planung, Tests, Fehlersuche und Security-Review. Vor Einrichtung und Updates Agent, Scope und vorhandenen Manager prüfen; keine native Plugin-Installation mit einer vollständigen manuellen Kopie überlagern. Laufende Sitzungen können alte Anweisungen behalten. Ein normaler Webchat ohne lokalen Zugriff kann Deinen Rechner nicht durchsuchen.

[Anleitung, Konfiguration, Dublettenprüfung und ECC-Updates](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL/blob/main/docs/skill-update.md)

<!-- MGD-RELATED:START -->
## Skill-Empfehlungen

Passt gut dazu:

| Skill | Befehl | Wofür |
|---|---|---|
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [Hallmark](https://github.com/nutlope/hallmark) | `/hallmark` | Designrichtung und Browser-Linter für neue, ausdrücklich beauftragte Seiten; kein automatisches Redesign bestehender Divi-Layouts |
| [ECC](https://github.com/affaan-m/ECC) | ECC Core | Planungs-, Test- und Verifikationswerkzeuge für anspruchsvollere Umsetzungen |
| [Superpowers](https://github.com/obra/superpowers) | Superpowers | Ergänzende Skills für Planung, Debugging, Tests und Review |

## Verwandte MGD Projekte

<details><summary>Alle MGD-Skills und Werkzeuge anzeigen</summary>

| Projekt | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Living-Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) | `/doku` | Lebendige Dokumentation: keine Entscheidung geht verloren |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |
| [MGD_AI-PlayTest_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | `/playtest` | Test aus Nutzerperspektive für KI-gebaute Funktionen |
| [MGD_AI-Testaccount_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-Testaccount_SKILL) | `/testaccount` | Testkonten per Plus-Adresse mit klaren Sicherheitsregeln |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | `/software-updater` | Update-Systeme planen und umsetzen |
| [MGD_JTL-OPC_SKILL](https://github.com/MichaelGahnDESIGN/MGD_JTL-OPC_SKILL) | `/jtl-opc` | JTL-Shop-5-Seiten im OnPage Composer automatisch befüllen |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD-Motion-Graphics-Video-Skill](https://github.com/MichaelGahnDESIGN/MGD-Motion-Graphics-Video-Skill) | `/mgd-video` | Reels, YouTube, Werbefilme und Animationen |
| [MGD-Foundry-VTT_Skill](https://github.com/MichaelGahnDESIGN/MGD-Foundry-VTT_Skill) | `/vttl-notizbuch` | Foundry VTT und D&D-Notizbücher |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | `Vorlage` | Projektordner für ChatGPT Codex, Cowork und Claude Code |
| [MGD_Docker_Projektbuilder](https://github.com/MichaelGahnDESIGN/MGD_Docker_Projektbuilder) | `Generator` | Docker-Plattform-Gerüste aus sechs Fragen |
| [MGD_Claude-Codex_MCP](https://github.com/MichaelGahnDESIGN/MGD_Claude-Codex_MCP) | `MCP` | Lokales MCP für Aufgaben, Chat und Übergaben zwischen KI-Agenten |

</details>

Mit `/skill-update` (im Todo-Skill) prüfst du globale und projektbezogene Installationen und aktualisierst unveränderte registrierte Kopien mit Sicherung. Git-Checkouts und Plugins behalten ihren eigenen Updateweg.
<!-- MGD-RELATED:END -->

## Lizenz

MIT — frei verwendbar, anpassbar, weitergeben mit Namensnennung.

## 🔒 Lokal-only — Playtests, Backups & sensible Daten

Diese Daten dürfen **niemals** die lokale Maschine verlassen — weder nach GitHub noch nach Live/Deploy:

- **Backups:** DB-Dumps, `*.sql`, `*.sql.gz`, `backups/` bleiben lokal — nie nach GitHub, nie in den Webroot/Live.
- **Sensible Daten:** `.env*` (außer `.env.example`), Tokens, API-Keys, Passwörter, `wp-config.php` — niemals committen/pushen.
- **Push-Disziplin:** Nur den Hauptbranch (`main`) pushen, **niemals** `git push --all`/`--mirror`.

---

## Impressum

Angaben gemäß § 5 DDG — Siehe [`IMPRESSUM.md`](IMPRESSUM.md).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Die Nutzung dieses Projekts erfolgt auf eigene Verantwortung. Prüfe Funktionen, Anleitungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Tests und Beispiele können nicht alle Systemumgebungen und Anwendungsfälle abdecken.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](https://opensource.org/license/mit). Den vollständigen Text enthält die Datei [LICENSE](LICENSE).

## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de

Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:  
Ust-ID: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de
<!-- /MGD-LEGAL -->
