# Shield Security (WordPress) – Wissen für Projekte

> Stand der Recherche: 12.12.2026, Shield 22.5.2. Aus Webseiten gelesen, nicht an einer echten Installation getestet. Nicht Belegtes ist im Text als „nicht belegt“ markiert.
> Marker: ❓ Frage, ⚠️ wichtiger Hinweis, ✅ erledigt, ☑️ offen, 🔎 geprüft.


## Divi MCP mit Shield einrichten

[REST-API-Ausschlüsse für Divi MCP](DIVI5-MCP-SHIELD.md) – Menüpfad, Einträge, Verbindungstest und Rücknahme der Freigabe.

---

## 01 – Was Shield kann und wie es funktioniert

Quellen: siehe 05 - Quellen. Abruf: 12.12.2026.
Version beim Lesen: 22.5.2.

## Kurz erklärt

Shield ist wie ein Türsteher, ein Alarmsystem und ein Tagebuch für die WordPress-Seite:

- Türsteher: lässt Bots und bekannte Angreifer nicht rein (Firewall, IP-Sperre, silentCAPTCHA).
- Alarmsystem: sucht nach Schadcode, kaputten oder veralteten Plugins (Scans).
- Tagebuch: schreibt auf, wer sich wann eingeloggt und was geändert hat (Aktivitätsprotokoll).

Nach der Aktivierung schützt es laut WordPress.org sofort, auch ohne Einstellungen. Es braucht kein Konto, keine API-Schlüssel und keinen externen Dienst (Free-Version).

## Die vier Bereiche in der Oberfläche (ab Version 22.x)

Laut WordPress.org-Seite gibt es vier Arbeitsbereiche:

| Bereich (EN) | Bedeutung für Laien |
|---|---|
| Actions Queue (Aktionswarteschlange) | To-do-Liste. „Fix now“ = dringend (Malware, unsichere Plugins). „Review next“ = bald ansehen (Updates, Einstellungen). |
| Investigate (Untersuchen) | Suche nach Nutzern, IP-Adressen, Plugins, Themes. Hier liegt auch das Aktivitätsprotokoll. |
| Configure (Konfigurieren) | Alle Einstellungen, nach Zielen gruppiert, mit Wichtigkeitsstufen. |
| Reports (Berichte) | E-Mail-Berichte, Warnungen und Diagramme (Blockierungen, Funde). |

🔎 Hinweis: Ab 22.4 wurde „Configure“ nach Zielen neu geordnet und eine Suche mit Strg+K eingeführt (Changelog). Ab 22.5 gibt es im Configure einen Reiter „Protection level“. Ältere Hilfeartikel (Menüs wie „Configure > Attacks“) können deshalb andere Namen haben als die jetzige Oberfläche. ⚠️ Menünamen am eigenen Bildschirm prüfen.

## Die Funktionsgruppen (laut Hersteller-Seite „Features“)

Der Hersteller ordnet die Funktionen in vier Gruppen. „Free“ = kostenlos, „Pro“ = bezahlt (siehe 02 - Free und Pro im Vergleich).

### 1. Protect (Schützen)

- **silentCAPTCHA**: Bot-Erkennung ohne Rätsel für Besucher. Prüft im Browser und schaut, wie die Anfrage ankommt. Kein externer Dienst nötig. Schützt Login, Registrierung, „Passwort vergessen“ und Kommentare (Free).
- **Automatische IP-Sperre**: Wer sich schlecht benimmt, sammelt „Offences“ (Verstöße). Zu viele = gesperrt (Free).
- **Firewall (Anfragen blockieren)**: Regeln gegen typische Angriffe wie SQL-Injection und Directory Traversal (Free).
- **CrowdSec**: Sperrt IPs, die schon bei anderen Seiten auffällig waren (Basis in Free, „Advanced“ nur Pro).
- **Rate Limiting (Anfragen-Begrenzung) / DoS-Schutz**: Pro.
- **2FA (Zwei-Faktor-Login)**: E-Mail-Code, Authenticator-App, YubiKey, Backup-Codes (Free). Passkeys und weitere „Advanced 2FA“: Pro.
- **Hide Login (Login-Adresse verstecken)**: Free.
- **Kommentar-Spam**: Free. **Spam in Formularen** (Contact Form 7, WooCommerce usw.): Pro.
- **Security-Header und CSP**: Pro.
- **Spam-Registrierungen blocken**: Pro.
- **XML-RPC und REST sperren („Lockdown“)**: Free laut Feature-Seite.
- **Site Lockdown** (Seite im Angriffsfall auf Admin beschränken): Pro (laut WordPress.org-Seite).
- **Leaked-Passwort-Prüfung**: Verweigert Passwörter, die in Datenlecks auftauchen (Have I Been Pwned) (Free).
- **Bekannte Dienste werden nie geblockt**: Suchmaschinen, ManageWP, Pingdom, Stripe (laut WordPress.org).

### 2. Detect (Erkennen)

- **Malware-Scanner MAL{ai}**: Pro laut Feature-Seite. ⚠️ Die WordPress.org-Beschreibung nennt MAL{ai} ohne Pro-Hinweis; die Pricing-Seite sagt „AI-powered malware detection“ nur Plus. Widerspruch, siehe Notiz in 02.
- **WordPress-Core-Dateien prüfen** gegen Originale, mit Ein-Klick-Reparatur (Free).
- **Plugin- und Theme-Dateien prüfen** (Pro).
- **Unbekannte Dateien erkennen** (Free).
- **Verlassene (abandoned) Plugins erkennen** (Free).
- **Schwachstellen-Scanner**: sucht bekannt unsichere Plugins/Themes; kann bei Fix automatisch updaten. Auf der Feature-Seite „Pro“, auf der Pricing-Seite in beiden Plänen.
- **Aktivitätsprotokoll (Audit-Trail)**: Logins, Nutzeränderungen, Plugin-, Theme- und Beitragsaktivität (Free).
- **Traffic- und Anfragen-Monitor (Live Traffic)**: Free laut Feature-Seite; WordPress.org nennt „Live traffic“ unter Pro.

### 3. Repair / Recover (Reparieren)

- Core-Dateien automatisch säubern (Free).
- Plugin-/Theme-Dateien aus bekanntem guten Zustand reparieren (Pro).
- **ShieldBACKUPS**: verschlüsselte Backups außerhalb der Seite (Pro, seit 21.0 / 15.05.2025).

### 4. Control (Steuern)

- Einrichtungs-Assistent, Aktionswarteschlange, Berichte (Free).
- Sitzungsverwaltung, Passwortregeln (Free laut Feature-Seite).
- **Security Admin** (siehe unten, Free).
- Nutzer sperren, Multi-Site/MainWP, White Label, erweitertes WP-CLI, Import/Export/Sync, Updates verzögern, WooCommerce-Support (Pro).

## Security Admin (Sicherheits-Admin) mit PIN

Zweck: Andere Administratoren sollen Shield nicht ändern oder abschalten können, auch nicht aus Versehen.

- Ort: Configure > Security Admins.
- Man legt eine PIN fest. Ohne PIN-Eingabe sind Shield-Einstellungen nicht sichtbar oder änderbar, und das Plugin lässt sich nicht deaktivieren oder deinstallieren.
- **Timeout**: Nach PIN-Eingabe läuft ein Zähler. Standard 30 Minuten. Danach muss man die PIN neu eingeben.
- **Einschränkungs-Zonen** (einzeln schaltbar), jeweils für Nutzer ohne PIN:
  - WordPress Options (Kern-Einstellungen wie Website-URL, Permalinks, Standardrolle)
  - Administrator Accounts Protection (Admins anlegen, löschen, herabstufen)
  - Plugins (aktualisieren, aktivieren, löschen)
  - Themes (bearbeiten, installieren, aktualisieren, aktivieren, löschen)
  - Posts and Pages (anlegen, bearbeiten, löschen)
- **Persistent Security Admins**: bestimmte Admins brauchen die PIN nicht. Laut Hilfeartikel „ShieldPRO only“.
- **Allow Email Override**: Wenn aktiv, kann man per Bestätigungs-E-Mail die Sperre aufheben. ⚠️ Muss vorher eingeschaltet sein.

## Offences (Verstöße) und Sperre – so funktioniert der Zähler

1. Jede IP-Adresse hat einen Zähler.
2. Löst jemand eine Schutzfunktion aus, gibt es einen Offence. Laut Hilfeartikel zählt z. B.:
   - falscher Login (Name oder Passwort)
   - Login-Versuch während der Login-Abkühlzeit (Cooldown)
   - Login-Versuch, der den Bot-Schutz auslöst
   - Login mit nicht vorhandenem Benutzernamen
   - Aufruf von wp-admin/Login, während „Hide Login“ aktiv ist
   - Kommentar, der als Spam erkannt wird
   - Fehlgeschlagene Security-Admin-Anmeldung
   - Auslösen einer Firewall-Regel
3. Ist die Zahl über dem **Offense Limit**, wird die IP gesperrt („blocked“).
4. Die Sperre endet nach **Auto Block Expiration** (Zeit seit dem letzten gesperrten Zugriff).
5. Offense Limit auf 0 = automatische IP-Sperre aus.
6. Standardwert des Limits: nicht belegt (Hilfeartikel nennt keinen).
7. Rate Limiting sperrt nicht sofort, sondern gibt zuerst einen Offence.
8. **IP-Bypass-Liste**: Einträge (auch Bereiche in CIDR-Schreibweise) haben immer Vorrang vor Sperrregeln.
9. Was ein „Transgression“ im Unterschied zu „Offence“ ist: nicht belegt. Ältere Shield-Seiten sprechen von einem „points-based“ (Punkte-)System. In der aktuellen Doku heißt es durchgehend „Offence“.

## Weitere Begriffe

- **Bot Signals**: Verhaltensmerkmale, die für Bots typisch sind. Seit 22.5 laut Changelog auch in der Free-Version. Wie die Signale genau zählen: nicht belegt.
- **Request Path Whitelist**: Pfade, die nie einen Offence auslösen sollen.
- **User Auto Unblock**: Gesperrte Besucher können sich selbst per Link freischalten. Auto-Unblock-Link per E-Mail: laut Hilfeartikel „ShieldPRO only“.
- **Investigate IP**: Fenster mit Infos zu einer IP (Übersicht, Protokoll).
- **Reports**: E-Mail-Berichte; Empfänger-Adresse unter Reports > Reports-Reiter („Report Email“). Berichte seit 21.2 auch zweiwöchentlich.
- **Launchpad / Dashboard**: Begriff „Launchpad“ in den gelesenen Quellen nicht belegt. Das Dashboard ist die Startseite des Plugins mit Diagrammen und der Aktionswarteschlange.
- **Kommentarsperre, HTTP-Header, Dateiänderung**: siehe Funktionsliste oben („Security headers & CSP“ = Pro). Eine eigene „Komplettsperre Kommentare“ ist als Funktion nicht belegt.

## Wo liegen die Einstellungen?

- Menü: Shield im WordPress-Admin-Menü. Ab 22.4 kann Shield auch unter „Werkzeuge“ (Tools) liegen, wenn man das so wählt.
- Configure > (Ziele/Bereiche) und die Suche mit Strg+K.
- Security Admin: Configure > Security Admins.
- IP-Quelle: Configure > General (Pfad laut Hilfeartikel: „Configure > Shield > General“).
- Alle Einstellungen werden in der WordPress-Datenbank gespeichert. Genauere Tabellen/Optionsnamen: nicht belegt.

⚠️ Alte Hilfeartikel nennen „Configure > Attacks“, „Configure > Bots and IPs“, „Configure > Login“. In 22.x ist vieles nach Zielen neu sortiert. Im Zweifel Strg+K nutzen.


---

## 02 – Free und Pro im Vergleich

Quellen: getshieldsecurity.com/pricing/ und /features/, wordpress.org/plugins/wp-simple-firewall/. Abruf: 12.12.2026.

## Wichtig vorab

- ⚠️ Der Hersteller nennt die Bezahlversion nicht einheitlich: Auf der Pricing-Seite heißt sie „Plus“, auf der Features-Seite „Pro“, auf WordPress.org „ShieldPRO“, in Hilfeartikeln „ShieldPRO“. Gemeint ist offenbar dieselbe Bezahlstufe. Ob das offiziell so bestätigt ist: nicht belegt.
- ⚠️ Die Quellen widersprechen sich teilweise (z. B. Schwachstellen-Scanner, Live Traffic, Backup-Codes). Die Tabelle zeigt deshalb Anmerkungen.
- „Enterprise/Agencies“ ist auf der Pricing-Seite als „Coming soon“ (noch nicht kaufbar) markiert.

## Preise (Stand Abruf 12.12.2026, Euro, ohne Steuer)

Free: 0 Euro, dauerhaft.

Plus (Bezahlstufe), Preis pro Paket mit X Seiten:

| Seiten | monatlich | jährlich |
|---|---|---|
| 1 | 27 Euro/Monat | 139 Euro/Jahr |
| 3 | 45 Euro/Monat | 229 Euro/Jahr |
| 5 | 54 Euro/Monat | 279 Euro/Jahr |
| 10 | 69 Euro/Monat | 379 Euro/Jahr |
| 25 | 139 Euro/Monat | 649 Euro/Jahr |
| 50 | 179 Euro/Monat | 899 Euro/Jahr |
| 100 | 269 Euro/Monat | 1.099 Euro/Jahr |

Enterprise/Agencies (noch „Coming soon“): 1 Seite 35 Euro/Monat bzw. 179 Euro/Jahr; 3 Seiten 55/299; 5 Seiten 72/369; 10 Seiten 89/499; 25 Seiten 179/849; 50 Seiten 229/1.169; 100 Seiten 359/1.449.

Lizenzmodell (laut Pricing-Seite):
- Lizenz pro Seite, verkauft in Paketen (1, 3, 5, 10, 25, 50, 100).
- Seiten können später dazugekauft werden, der Preis wird anteilig auf die Restlaufzeit verrechnet.
- Preise ohne Mehrwertsteuer, Steuer kommt an der Kasse dazu.
- Geld-zurück-Garantie auf bezahlte Pläne, Verlängerung jederzeit kündbar. Frist und Bedingungen: nicht belegt.
- „Jährlich spart 57 %“ (Aussage des Herstellers).
- Ob bei Ablauf der Lizenz die Pro-Funktionen sofort abgeschaltet werden oder die Einstellungen erhalten bleiben: nicht belegt.

## Funktionsvergleich

| Funktion | Free | Pro/Plus | Anmerkung |
|---|---|---|---|
| silentCAPTCHA (Login, Registrierung, Passwort vergessen, Kommentare) | ja | ja | Ohne Rätsel, ohne externen Dienst |
| Automatische IP-Sperre (Offences) | ja | ja | |
| Firewall (Anfragen blockieren) | ja | ja | |
| CrowdSec-Basis (Blocklisten) | ja | ja | „Advanced CrowdSec intelligence“ nur Plus |
| Rate Limiting / DoS-Schutz | nein | ja | |
| Kontaktformular-/Form-Plugin-Spamschutz (CF7, Elementor, WooCommerce) | nein | ja | |
| WooCommerce-Schutz (Checkout, Login, Registrierung) | nein | ja | Hilfeartikel „WooCommerce Protection with ShieldPRO“ |
| Spam-Registrierungen blocken | nein | ja | |
| 2FA per E-Mail und Authenticator-App | ja | ja | |
| YubiKey, Backup-Codes | ja (WordPress.org) | ja | Feature-Seite für Backup-Codes nennt „paid“ – widersprüchlich |
| Passkeys / erweiterte 2FA | nein | ja | |
| Passwortregeln, Leaked-Passwort-Prüfung | ja | ja | Pro: Stärke-Regeln, Session-Sperre laut WordPress.org |
| Nutzer sperren / inaktive Konten | nein | ja | |
| Hide Login (Login-URL ändern) | ja | ja | |
| XML-RPC und REST sperren | ja | ja | |
| Security-Header und CSP | nein | ja | |
| Site Lockdown | nein | ja | |
| Security Admin mit PIN | ja | ja | „Persistent Security Admins“ und Auto-Unblock per E-Mail nur Pro |
| Aktivitätsprotokoll | ja | ja | Drittanbieter-Plugin-Logging: Enterprise |
| Live Traffic / Traffic-Monitor | unklar | ja | Features: Free; WordPress.org: Pro. Nicht eindeutig |
| Core-Dateien prüfen und reparieren | ja | ja | |
| Plugin-/Theme-Dateien prüfen und reparieren | nein | ja | |
| Abandoned-Plugin-Erkennung | ja | ja | |
| Schwachstellen-Scanner | unklar | ja | WordPress.org: in Free-Liste; Features: Pro; Pricing: beide. Widerspruch |
| Malware-Scanner MAL{ai} | unklar | ja | Features: Pro; WordPress.org erwähnt ihn ohne Pro; Pricing: nur Plus |
| ShieldBACKUPS | nein | ja | Aufbewahrung 7 Tage plus 12 Wochen; mehr in Enterprise |
| Berichte (E-Mail) | ja | ja | |
| Aktionswarteschlange, Einrichtungs-Assistent | ja | ja | |
| MainWP, Multi-Site, White Label, WP-CLI, Import/Export | nein | ja | |
| Updates verzögern („Delay automatic updates“) | nein | ja | |
| Bot Signals | ja (seit 22.5) | ja | laut Changelog 22.5 |

## Fazit für eine Shop-/Ticketseite

- ✅ Free reicht für Grundschutz: Firewall, silentCAPTCHA auf Login, 2FA, IP-Sperre, Protokoll, Security Admin.
- ⚠️ Für WooCommerce-Checkout-Bot-Schutz, Rate Limiting und ShieldBACKUPS braucht man laut Quellen die Bezahlstufe.
- ❓ Ob sich der Preis lohnt, hängt vom Risiko der Seite ab. Das ist eine Entscheidung für den Betreiber, keine Aussage dieser Notiz.
- ⚠️ Bewertungen auf WordPress.org erwähnen, dass Shield in der Free-Version recht offensiv auf Pro hinweist.


---

## 03 – Einstellungen und empfohlene Konfiguration

Quellen: siehe 05 - Quellen. Abruf: 12.12.2026. Version 22.5.2.

⚠️ Die Empfehlungen unten sind meine Ableitung aus den Herstellerquellen, nicht vom Hersteller für Shops getestet. „Nicht belegt“ heißt: In den gelesenen Quellen steht dazu nichts. Erst auf einer Testseite probieren, nicht direkt auf der Live-Seite. Menünamen können abweichen (22.4/22.5 haben die Oberfläche umgebaut). Strg+K sucht Einstellungen.

Schreibweise: Deutsch (Englisch).

## Reihenfolge, die ich vorschlage

1. Sicherung der Seite machen (Hoster-Backup).
2. Report-E-Mail prüfen.
3. IP Source richtig setzen (besonders hinter Cloudflare).
4. Eigene IP in die Bypass-Liste.
5. Security Admin PIN setzen und im Passwortmanager ablegen.
6. 2FA für Admins/Mitarbeiter.
7. IP-Sperre zunächst großzügig.
8. Alles testen: Login, Warenkorb, Zahlung, Webhooks.
9. Erst danach Schutz verschärfen.

## Einstellungsbereiche

### 1. IP-Quelle (IP Source)
- Ort: Configure > General (laut Hilfeartikel).
- Wirkung: Woher Shield die echte Besucher-IP nimmt.
- Risiko: Falsch gesetzt = alle Besucher wirken wie eine IP. Ein einziger Fehler kann dann alle Kunden sperren (Aussperren, Checkout blockiert).
- Empfehlung: Auf der Shield-Seite „my-ip“ die eigene IP nachsehen und die Quelle wählen, die dieselbe IP zeigt. Hinter Cloudflare: HTTP_CF_CONNECTING_IP. Ohne Proxy: REMOTE_ADDR. Nach dem Ändern Klammer-Anzeige mit der eigenen IP vergleichen.
- Hinweis: Die Liste zeigt nur Quellen, die Shield wirklich erkennt. Es kann zurückspringen („revertet“), wenn die gespeicherte Quelle ungültige IPs liefert.

### 2. Bypass-Liste / IP-Regeln (IP Rules, Bypass)
- Wirkung: IPs, die nie blockiert werden. Bereiche mit CIDR möglich. Bypass hat immer Vorrang.
- Risiko: Zu großzügig = Lücke. Zu knapp = Aussperren, wenn sich die eigene IP ändert (Heimnetz mit wechselnder IP).
- Empfehlung: Feste Büro-/Event-IP eintragen, aber nie als einzigen Schutz verlassen. Mitarbeiter mit wechselnden IPs besser über 2FA schützen.

### 3. Automatische IP-Sperre (Automatic IP Blocking): Offense Limit und Auto Block Expiration
- Ort (laut Hilfeartikel): Configure > Attacks > Automatic IP Blocking (alt). In 22.x anders einsortiert.
- Wirkung: Nach X Verstößen IP sperren, nach Y Zeit entsperren. Limit 0 = aus.
- Risiko: Fehlalarme bei Kunden, die sich mehrfach vertippen oder bei Zahlungsanbieter-Rückmeldungen, die die Firewall auslösen. Mehrere Kunden hinter einer Firmen- oder Mobilfunk-IP werden mit gesperrt.
- Empfehlung: Limit eher nicht zu klein (Standardwert: nicht belegt, daher den vorhandenen Wert nur schrittweise ändern). Sperrdauer eher kurz (Stunden statt dauerhaft), damit Kunden nicht dauerhaft draußen sind.

### 4. silentCAPTCHA / Bot Signals
- Wirkung: Unsichtbare Bot-Prüfung auf Login, Registrierung, Passwort vergessen, Kommentare. Es gibt eine Option „cookie-frei“ (seit 22.3) und einen Mindest-Score (Einstellungsname laut Linktitel, Details nicht belegt).
- Risiko: Echte Kunden werden als Bot erkannt (Fehlalarm). Hinweis des Herstellers: Im Protokoll steht „silentCAPTCHA Pass/Fail“. Ein Fail ist meist ein Bot.
- Empfehlung: Anlassen. Bei Kundenbeschwerden das Protokoll mit „Investigate IP“ prüfen. Mit Page-Cache testen (siehe unten).

### 5. Firewall – Anfragen blockieren (Block Requests)
- Wirkung: Prüft Anfragen auf Angriffsmuster.
- Risiko: Kann legitime Anfragen blocken, z. B. PayPal IPN, Plugin-Editor (Hilfeartikel nennt diese Beispiele). Folge: Zahlung kommt an, aber die Bestellung wird nicht bestätigt (nicht für Shield belegt, nur vermutlich so).
- Empfehlung: Anlassen. Nach dem Aktivieren Testzahlungen machen (Stripe/PayPal Sandbox). Wird etwas geblockt: Aktivitätsprotokoll öffnen, dort stehen Parameter und Regel. Dann entweder genau diese Regel abschalten oder den Parameter freigeben (Zeile im Format `*, name_des_parameters` im Firewall-Whitelist-Feld laut Hilfeartikel).

### 6. Request Path Whitelist
- Wirkung: Pfade, die nie einen Offence auslösen.
- Risiko: Zu weit gefasst = Angreifer nutzen den Pfad.
- Empfehlung: Nur die Webhook-Pfade des Shops freigeben, wenn sie nachweislich im Protokoll auftauchen. Welche Pfade WooCommerce/Stripe/PayPal nutzen, ist in dieser Recherche nicht belegt. Sie müssen aus dem eigenen Protokoll abgelesen werden.

### 7. Zwei-Faktor-Login (2FA, Login)
- Ort: Configure > Login (laut Hilfeartikel).
- Wirkung: Zusätzliche Bestätigung beim Login. Möglich: E-Mail-Code, Authenticator, YubiKey, Backup-Codes (laut WordPress.org), Passkeys (Pro).
- Risiko: Aussperren bei verlorenem Handy oder wenn E-Mail-Codes nicht ankommen. Standard-Timeout für Codes 5 Minuten (laut Hilfeartikel).
- Empfehlung: Pflicht für Admins und Mitarbeiter mit Backend-Zugang (Rollen wählbar). Für Kunden-Konten **nicht** erzwingen. Optional anbieten. Zuverlässigen E-Mail-Versand (Transaktions-Mail-Dienst) sicherstellen. Backup-Codes anlegen, bevor man sie braucht („Allow Backup Codes“ muss aktiv sein).

### 8. Login-Schutz / Limit Attempts (Login, Registrierung, Passwort vergessen)
- Wirkung: Schützt Formulare (silentCAPTCHA). Es gibt die Liste „Protected Forms“.
- Risiko: Kunden-Login im Shop (WooCommerce „Mein Konto“) kann bei zu scharfer Einstellung blockiert werden. WooCommerce-Integration ist laut Hilfeartikel Pro.
- Empfehlung: Login, Registrierung und Passwort vergessen schützen (Hersteller-Empfehlung). Im Shop alle drei Formen mit einem Testkunden durchspielen.

### 9. Hide Login (Login-Adresse verstecken)
- Wirkung: Ändert die Adresse von wp-login.php auf eine eigene.
- Risiko: Mitarbeiter und Kunden kennen die neue Adresse nicht. Der Aufruf von wp-admin/wp-login.php zählt als Offence (siehe Hilfeartikel). WooCommerce-Konto-Login nutzt oft eine eigene Seite und ist nicht betroffen (nicht belegt). 404-Fehler beim Login als Folge sind laut Hilfeartikel möglich.
- Empfehlung: Bei Shop mit Kunden-Login eher **nicht** nötig. Wenn doch, Adresse im Passwortmanager notieren. Bei Problemen mit forceoff entfernen.

### 10. Security Admin (PIN, Timeout, Zonen)
- Ort: Configure > Security Admins.
- Wirkung: Sperrt Shield-Einstellungen und optional Plugins, Themes, Beiträge, Admin-Konten und WordPress-Kernoptionen für Nutzer ohne PIN.
- Risiko: ⚠️ Hoch beim Arbeiten am Shop. Ist „Plugins“ und „Posts and Pages“ gesperrt, kann ein Admin ohne PIN keine Plugins aktualisieren und keine Seiten ändern. Das kann wie eine Rechte-Meldung aussehen (siehe 04 - Fallstricke Notfall und Fehlersuche). WooCommerce-Produkte sind eine eigene Beitragsart; ob sie unter „Posts and Pages“ fallen: nicht belegt.
- Empfehlung: PIN setzen, Allow Email Override einschalten (vorher!), Report-E-Mail prüfen. Die Zonen „Plugins“ und „Posts and Pages“ nur aktivieren, wenn mehrere Admins existieren und kein Dritter schreibt. Timeout nach Bedarf (Standard 30 Min). PIN nur im Passwortmanager.

### 11. Aktivitätsprotokoll (Activity Log)
- Wirkung: Zeichnet Logins, Änderungen, Blockierungen auf.
- Risiko: Speicherplatz (Aufbewahrungsdauer: nicht belegt). Datenschutz: IPs werden gespeichert. Hinweis auf Datenschutzerklärung gehört dazu (rechtlich nicht geprüft).
- Empfehlung: Anlassen, hilft beim Finden von Fehlalarmen.

### 12. Scans (Malware, Core-Dateien, Plugin-/Theme-Dateien, Schwachstellen)
- Wirkung: Sucht Veränderungen und Schwachstellen. Funde landen in der Aktionswarteschlange („Fix now“).
- Risiko: Fehlalarme bei Dateien (22.3 hat „fewer false file scan alerts“ gebracht). Automatisches Reparieren kann bewusste Änderungen zurücksetzen (z. B. selbst angepasste Plugin-Dateien).
- Empfehlung: Scans anlassen. Automatische Reparatur erst bewusst einschalten. Ordner `plugin/` mit eigenem Code könnte als „unbekannte Datei“ gemeldet werden (nicht belegt, aber logisch).

### 13. Automatische Updates für unsichere Plugins
- Wirkung: Aktualisiert Plugins automatisch, wenn eine Fix-Version erscheint (Vulnerability-Scanner). Updates verzögern: Pro.
- Risiko: Update kann den Shop brechen (z. B. WooCommerce-Erweiterung).
- Empfehlung: Auf einer Shop-Seite Updates lieber manuell nach Backup. Wenn Auto-Update aktiv, nur für Plugins mit Sicherheitslücke.

### 14. XML-RPC- und REST-Sperre
- Wirkung: Sperrt diese Schnittstellen („Lockdown“).
- Risiko: ⚠️ WooCommerce, Zahlungsplugins und Apps nutzen oft die REST-API. Eine harte REST-Sperre kann Checkout oder Webhooks stören (Details zu konkreten Plugins: nicht belegt).
- Empfehlung: XML-RPC sperren ist meist unkritisch (nur testen). REST nicht pauschal sperren.

### 15. Rate Limiting (Pro)
- Wirkung: Begrenzt Anfragen pro Zeit. Wer zu viel schickt, bekommt erst einen Offence.
- Risiko: Ticket-Ansturm am Vorverkaufsstart. Viele echte Kunden hinter einer IP (Messe-WLAN). Falsch gesetzt = echter Ansturm wird gesperrt.
- Empfehlung: Vor einem Verkaufsstart nur mit großzügigen Werten oder kurz zuvor testen.

### 16. Berichte (Reports)
- Wirkung: E-Mails mit Zusammenfassung und Warnungen.
- Empfehlung: Eine Adresse eintragen, die sicher ankommt. Diese Adresse bekommt auch die „Security Admin entfernen“-Mail.

### 17. Plugin-Sichtbarkeit (Hide Plugins)
- Hilfeartikel „Is it possible to hide plugins from other users?“ existiert. Inhalt: nicht gelesen, nicht belegt.

## Empfehlung für eine WooCommerce-Event-/Ticketseite

| Punkt | Empfehlung |
|---|---|
| Kunden-Login | Kein 2FA-Zwang. silentCAPTCHA an. Hide Login nur wenn nötig. |
| Mitarbeiter-/Admin-Zugang | 2FA verpflichtend (Authenticator oder E-Mail), Backup-Codes einrichten, eigene Nutzer statt gemeinsamem Konto. |
| Checkout | Zahlung vor Livegang mit Testkarten/Sandbox testen. Aktivitätsprotokoll beobachten. |
| Webhooks | Wenn geblockt: Regel/Parameter gezielt freigeben, nicht Shield ausschalten. |
| Security Admin | PIN setzen, E-Mail-Override an, PIN außerhalb der Notizen sichern. |
| IP-Sperre | Moderate Werte, kurze Sperrzeit, eigene IPs in Bypass. |
| Updates | Manuell nach Backup, nicht blind automatisch. |

### Cloudflare und Caching
- IP Source: HTTP_CF_CONNECTING_IP, sonst sieht Shield die Cloudflare-Server. Cloudflare empfiehlt in seiner Doku allgemein, Cloudflare-IPs bei Sicherheits-Plugins nicht zu blocken. Ein Shield-spezifischer Cloudflare-Leitfaden: nicht belegt.
- Seiten mit Warenkorb, Kasse und Konto nicht cachen. Der Shield-Blog sagt, Checkout-Seiten würden nie gecacht (Aussage laut Suchergebnis, Artikel selbst nicht vollständig gelesen).
- Nach Änderungen an Shield: Cache leeren (der Hersteller empfiehlt bei Problemen Cache-Plugin, Server- und Browser-Cache zu leeren).
- silentCAPTCHA und Cache-Zusammenspiel: nicht belegt. Testen.

## Offene Fragen

❓ Genaue Namen der Schalter in 22.5.2 (Oberfläche wurde zuletzt umgebaut): am Bildschirm prüfen.
❓ Standardwerte (Offense Limit, Sperrdauer): nicht belegt.


---

## 04 – Fallstricke, Notfall und Fehlersuche

Quellen: siehe 05 - Quellen. Abruf: 12.12.2026. Version 22.5.2.

Nur Wege, die in den Herstellerquellen stehen, sind als „belegt“ markiert. Alles andere ist als Vermutung oder „nicht belegt“ gekennzeichnet.

## Notfall-Reihenfolge (Kurzfassung)

1. Cache leeren / anderen Browser probieren.
2. IP entsperren mit `unblock`-Datei (wenn nur die IP gesperrt ist).
3. Shield abschalten mit `forceoff`-Datei.
4. Ordner `wp-simple-firewall` umbenennen (letzter Weg).
5. Ursache beheben, dann `forceoff` löschen.

## 1. Notausgang „forceoff“ (belegt)

Wofür: Shield schaltet alle Schutzfunktionen und Sperren ab, die Einstellungen bleiben erhalten.

Schritte:
1. Per FTP oder Datei-Manager des Hosters in den Ordner `wp-content/plugins/wp-simple-firewall/` gehen.
2. Eine neue, leere Datei anlegen, die genau `forceoff` heißt.
3. Keine Endung! Nicht `forceoff.txt`. Ein Forumsbeitrag berichtet, dass die Datei als .txt gespeichert wurde und deshalb nicht wirkte. Dateinamen auf dem Server prüfen.
4. Die Seite einmal neu laden. Shield ist dann aus.
5. Einloggen, die Ursache beheben (siehe unten).
6. Die Datei wieder entfernen. Das geht in WordPress über den Link „Delete 'forceoff' File“ im Hinweis oben im Shield-Bereich, oder wieder per FTP.

⚠️ `forceoff` ist immer der letzte Schritt beim Entfernen. Wird die Datei zu früh gelöscht, kommt das Problem zurück (Hilfeartikel).
⚠️ Solange die Datei liegt, ist die Seite **ohne Shield-Schutz**. Nicht tagelang liegen lassen.
Der Dateiinhalt ist egal, nur der Name zählt (Hilfeartikel nennt keinen Inhalt).

## 2. IP entsperren mit „unblock“ (belegt)

Wenn nur die eigene IP gesperrt ist:
1. Per FTP zu `wp-content/plugins/wp-simple-firewall/flags/` gehen.
2. Datei `unblock` (oder `unblock.txt`) anlegen.
3. Die gesperrte IP hineinschreiben, eine IP pro Zeile.
4. Speichern. Shield entsperrt die IPs automatisch. Seite neu laden.

Wenn man immer wieder gesperrt wird: forceoff nutzen und die Ursache im Aktivitätsprotokoll suchen.

## 3. Plugin-Ordner umbenennen (belegt, letzte Option)

Ordner `wp-content/plugins/wp-simple-firewall` umbenennen, z. B. in `dis-wp-simple-firewall`. WordPress schaltet das Plugin dann ab. Die gespeicherten Einstellungen bleiben laut Hilfeartikel erhalten.
⚠️ Ein Forumsnutzer berichtete, dass trotzdem Sperren weiterliefen. Das kann am Cache oder an Cloudflare liegen (Vermutung, nicht belegt).
Löschen des Ordners ist nicht empfohlen.

## 4. Shield zurücksetzen (belegt, mit Verlust)

Ein Hilfeartikel (Nr. 298) beschreibt das Zurücksetzen auf Standard. ⚠️ Alle gespeicherten Einstellungen gehen verloren. Schritte: nicht gelesen, nicht belegt.

## 5. Datenbank-Weg

Ein Weg über die Datenbank (z. B. Optionen löschen) ist in den gelesenen Quellen **nicht belegt**. Nicht auf eigene Faust Shield-Tabellen oder -Optionen ändern.

## 6. Security-Admin-PIN verloren (belegt)

Option A – E-Mail-Override (muss vorher aktiv sein):
1. Prüfen, ob „Allow Email Override“ eingeschaltet ist (Configure > Security Admins). Vorher! Sonst geht es nicht.
2. Beim PIN-Fenster auf den Link klicken, der die Bestätigungs-Mail auslöst („Disable Security Admin via Email“).
3. Mail öffnen. Sie geht an die Report-E-Mail-Adresse (Reports-Einstellungen). Betreff endet mit „Please Confirm Security Admin Removal“.
4. Den Link im selben Browser öffnen, in dem man eingeloggt ist. Sonst meldet Shield, der Link sei abgelaufen.
5. Security Admin ist aus, die PIN ist entfernt. Neue PIN setzen.

Option B – forceoff:
1. `forceoff`-Datei anlegen (siehe oben).
2. In Configure > Security Admins eine neue PIN setzen.
3. `forceoff` wieder entfernen.

## 7. „Dafür fehlt dir das Recht“ auf Plugin-Seite / Updates gesperrt

Was wahrscheinlich dahinter steckt (aus der Doku abgeleitet): Die Security-Admin-Zone „Plugins“ (und „Themes“, „Posts and Pages“, „Administrator Accounts“) verbietet Nutzern ohne PIN das Aktualisieren, Aktivieren und Löschen. Dass die WordPress-Meldung genau „Dafür fehlt dir das Recht“ lautet, ist **nicht** in den Quellen belegt. Plausibel ist es, weil Shield die entsprechende Berechtigung verweigert.

Vorgehen:
1. In Shield einloggen und die Security-Admin-PIN eingeben (Timeout Standard 30 Min).
2. Danach Plugin-Seite/Updates erneut öffnen.
3. Wenn die PIN fehlt: Abschnitt 6.
4. Dauerhaft: Zone „Plugins“ in Configure > Security Admins abschalten, wenn nicht gebraucht.
5. ShieldPRO: „Persistent Security Admins“ erlaubt bestimmten Admins Arbeiten ohne PIN-Eingabe (laut Hilfeartikel Pro).

Hinweis aus dem Changelog: 22.1 hat „stricter Security Admin boundaries“ gebracht. Nach Updates kann sich das Verhalten also verschärft haben.

## 8. 2FA verloren oder Code kommt nicht an

- Backup-Code: Im Profil (Benutzer > Profil) „Generate ONE-Time Backup 2FA Login Code“. Muss vorher möglich sein: Option „Allow Backup Codes“ unter Configure > Login (2FA-Einstellungen). Jeder Code gilt nur einmal. Feature-Seite sagt „paid“, Hilfeartikel nennt keine Stufe: Stufe nicht eindeutig belegt.
- Google Authenticator zurücksetzen: Hilfeartikel Nr. 321 – Schritte nicht gelesen.
- E-Mail-Code kommt nicht an: laut Hilfeartikel forceoff, einloggen, E-Mail-2FA kurz abschalten, Mail-Zustellung reparieren (z. B. Transaktions-Maildienst), wieder einschalten. Auch WordPress.org-FAQ sagt: Mail-Versand liegt am Server, nicht an Shield.
- Code-Gültigkeit standardmäßig 5 Minuten, per Filter verlängerbar (Artikel 329).
- Kein Backup-Code und kein Admin-Zugang mehr: Offizieller Weg über Shield allein: nicht belegt. Zugang über forceoff und Datenbank-/Hoster-Weg (WordPress-Passwort zurücksetzen) ist ein allgemeiner WordPress-Weg, nicht Shield-spezifisch.

## 9. Eigene IP gesperrt

1. `unblock`-Datei (Abschnitt 2).
2. Danach im Aktivitätsprotokoll sehen, welche Regel gegriffen hat (Hersteller: Audit-Trail einschalten, Fehler nachstellen, Einträge lesen).
3. Eigene IP in die Bypass-Liste.
4. Bei Wechsel-IP: 2FA statt IP-Whitelist.
5. ShieldPRO: Auto-Unblock-Link per E-Mail.

## 10. Falsche IP bei Cloudflare/Proxy

Symptom: Alle Besucher haben die gleiche IP, plötzlich sind viele gesperrt.
Lösung (belegt): Configure > General > IP Source auf `HTTP_CF_CONNECTING_IP` stellen (Cloudflare) und mit der Seite „my-ip“ vergleichen. Wenn der Dropdown die Cloudflare-Quelle nicht anbietet, kommt der Header nicht an: Hoster fragen. Wenn die Einstellung zurückspringt: Hilfeartikel „I can't change the IP source“ (Standard REMOTE_ADDR, Rücksprung bei ungültiger IP).

## 11. WooCommerce, Zahlungsanbieter, Webhooks

- Belegt: Shield-Hilfe sagt, die Firewall kann legitime Anfragen wie PayPal IPN blocken, weil sie Muster erkennt. Fix: Aktivitätsprotokoll öffnen, geblockten Parameter und Firewall-Regel ablesen, dann Regel abschalten oder Parameter freigeben (Zeile `*, parametername`).
- Belegt: Ein Forumsbeitrag berichtet, dass nach einem Shield-Update WooCommerce-API und Webhooks nicht mehr gingen. Eine Lösung ist dort nicht belegt.
- Nicht belegt: Konkrete Stripe- oder PayPal-Freigaben für Shield. Die WordPress.org-Seite sagt nur, Stripe gehöre zu den Diensten, die nie geblockt werden. Wie weit das für Webhook-Aufrufe gilt: nicht belegt.
- Ablauf zum Prüfen: Testzahlung im Sandbox-Modus. Danach im Shield-Protokoll nach Blockierungen suchen, auch im Zahlungsanbieter-Dashboard nach fehlgeschlagenen Webhook-Zustellungen schauen.
- Hersteller-Test: Shield kurz per forceoff aus. Besteht das Problem weiter, liegt es nicht an Shield.
- Hinweis: Ein Forumsfall zeigt, dass Kunden-IPs nach „In den Warenkorb legen“ gesperrt wurden (Thema „Customer IP blocked after adding to cart“). Ursache dort nicht gelesen, nicht belegt.

## 12. Caching

- Hersteller: Bei Sperrproblemen Cache-Plugin, System-Cache und Browser-Cache leeren oder abschalten.
- Warenkorb, Kasse, Konto nie cachen (Branchenstandard; Hersteller-Blog bestätigt es für Checkout laut Suchtext).
- Gecachte Seiten können silentCAPTCHA-Prüfungen beeinträchtigen: nicht belegt.

## 13. Cron und ausgehende Verbindungen

- Shield-Scans laufen über den WordPress-Cron (Planer). Offiziell belegt ist das in den gelesenen Seiten nicht, ist aber bei WordPress-Plugins üblich. ☑️ offen.
- Ausgehende Verbindungen: Die Free-Version braucht laut WordPress.org keinen externen Dienst. Leaked-Passwort-Prüfung nutzt Have I Been Pwned. Updates von Blocklisten (CrowdSec), Schwachstellen-Daten, Backups (ShieldBACKUPS) brauchen Internet: Details welche Domains: nicht belegt. Wenn der Server ausgehende Verbindungen sperrt, können diese Funktionen leise nicht arbeiten (Vermutung).
- Ein Changelog-Eintrag (22.5.2) behebt PHP-Fehler bei Updates im Zusammenhang mit iControlWP. Das betrifft nur Nutzer des alten Dienstes.

## 14. Update-Probleme

- Changelog nennt Fehlerbehebungen bei Upgrades (22.4.3 „fatal error notice during upgrade“, 22.2.6 „fatal error on PHP 8.5+“).
- Vor Updates: Backup. Nach dem Update: Login, Warenkorb, Zahlung testen.
- Bei weißer Seite: Plugin-Ordner umbenennen (Abschnitt 3).

## 15. Ablauf bei „Shield ist schuld?“

1. Shield per forceoff kurz abschalten.
2. Problem weg? → Shield ist beteiligt. Aktivitätsprotokoll prüfen, Regel/IP/Parameter finden.
3. Problem bleibt? → Anderes Plugin, Theme oder Server.
4. Eigene Custom-Regeln? Erst abschalten und testen (Hilfeartikel).
5. `forceoff` entfernen, erst wenn behoben.

☑️ Noch offen: Exakte Menünamen und Schrittfolgen der Artikel 298, 316, 321, 329, 125 und 769 wurden nicht im Detail gelesen.


---

## 05 – Quellen

Alle Seiten abgerufen am 12.12.2026. Kurze Zitate waren nicht nötig; Inhalte sind umschrieben. Ein Teil wurde über eine Zusammenfassungs-Abfrage gelesen, nicht im Original-Wortlaut. Darum bei wichtigen Dingen (Preise, Notfallwege) noch einmal am Original prüfen.

| Quelle | URL | Abruf | Genutzt für |
|---|---|---|---|
| WordPress.org Plugin-Seite | https://wordpress.org/plugins/wp-simple-firewall/ | 12.12.2026 | Beschreibung, FAQ, Version 22.5.2, Anforderungen, forceoff-Kurzanleitung |
| Hersteller-Changelog | https://getshieldsecurity.com/changelog/ | 12.12.2026 | Versionen 21.x/22.x (nur bis ca. Zeichen 100.000 gelesen) |
| Preise | https://getshieldsecurity.com/pricing/ | 12.12.2026 | Preise, Lizenzmodell |
| Features | https://getshieldsecurity.com/features/ | 12.12.2026 | Funktionsgruppen, Free/Pro |
| Startseite | https://getshieldsecurity.com/ | 12.12.2026 | Überblick, Links |
| Blog-Übersicht | https://getshieldsecurity.com/blog/ | 12.12.2026 | Aktuelle Beiträge (nichts zu Cloudflare/WooCommerce gefunden) |
| Hilfe: Security-Admin-Sammlung | https://help.getshieldsecurity.com/collection/38-security-admin | 12.12.2026 | Artikelliste |
| Hilfe: Einführung Security Admin | https://help.getshieldsecurity.com/article/213-introduction-to-the-security-admin-system | 12.12.2026 | Security Admin |
| Hilfe: Restriction-Optionen | https://help.getshieldsecurity.com/article/214-security-admin-restriction-options | 12.12.2026 | Zonen |
| Hilfe: Security Admin an/aus | https://help.getshieldsecurity.com/article/215-how-to-turn-on-off-the-wordpress-security-admin | 12.12.2026 | PIN, Timeout |
| Hilfe: Security-Admin-Timeout | https://help.getshieldsecurity.com/article/387-what-is-the-security-admin-timeout-and-how-does-it-work | 12.12.2026 | Timeout 30 Min |
| Hilfe: PIN vergessen | https://help.getshieldsecurity.com/article/385-ive-forgotten-my-security-admin-pin | 12.12.2026 | E-Mail-Override, forceoff |
| Hilfe: Kein Zugriff? | https://help.getshieldsecurity.com/article/117-cant-access-your-own-site-read-this-guide | 12.12.2026 | Notfallwege |
| Hilfe: Ausgesperrt (forceoff) | https://help.getshieldsecurity.com/article/118-i-m-locked-out-of-my-own-site | 12.12.2026 | forceoff-Details |
| Hilfe: unblock-Datei | https://help.getshieldsecurity.com/article/120-how-to-remove-an-ip-address-from-blacklist-using-the-unblock-file-flag | 12.12.2026 | unblock |
| Hilfe: Offense Limit | https://help.getshieldsecurity.com/article/207-what-is-the-offense-limit-option | 12.12.2026 | Offences |
| Hilfe: Bots & IPs | https://help.getshieldsecurity.com/article/208-introduction-to-the-block-bad-ipsvisitors-module | 12.12.2026 | IP-Sperre, Komponenten |
| Hilfe: Firewall blockt wichtige Anfragen | https://help.getshieldsecurity.com/article/331-shield-is-blocking-important-requests-e-g-paypal-ipn-plugin-editor | 12.12.2026 | PayPal IPN, Parameter-Freigabe |
| Hilfe: WooCommerce-Schutz | https://help.getshieldsecurity.com/article/849-woocommerce-protection-with-shieldpro | 12.12.2026 | WooCommerce-Integration |
| Hilfe: Besucher-IP-Erkennung | https://help.getshieldsecurity.com/article/391-understanding-visitor-ip-address-detection | 12.12.2026 | IP Source, Cloudflare |
| Hilfe: IP-Quelle nicht änderbar | https://help.getshieldsecurity.com/article/349-cant-change-the-ip-source | 12.12.2026 | nur aus Suchergebnis |
| Hilfe: 2FA-Backup-Codes | https://help.getshieldsecurity.com/article/143-how-to-recover-your-login-with-2fa-backup-codes | 12.12.2026 | nur aus Suchergebnis |
| Suchergebnisse (WebSearch) | – | 12.12.2026 | Forum-Hinweise (WordPress.org-Support), WooCommerce-Hinweise |

## Nicht gelesen / nicht belegt

- Artikel 298 (Reset), 316 (Login-URL), 321 (Authenticator-Reset), 329 (OTP-Timeout), 125 (Auto-Unblock), 769 (Site Lockdown), 132 (Persistent Security Admins), 388 (Plugins verstecken).
- Hilfeartikel 118 und 119 nur über Zusammenfassung.
- Standardwerte für Offense Limit und Sperrdauer.
- Unterschied „Offence“ und „Transgression“, Begriff „Launchpad“.
- Konkrete Stripe-/PayPal-Webhook-Pfade und Freigaben für Shield.
- Datenbank-Notfallweg.
- Ob „Plus“ (Pricing) und „Pro/ShieldPRO“ offiziell identisch sind.
- Einzelheiten zu ausgehenden Verbindungen und zum Cron-Verhalten.
