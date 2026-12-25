# Divi MCP mit Codex und Shield Security verbinden

## Bestehenden Zugang zuerst prüfen

Bei „Verbinde dich mit Divi MCP“ und „Nutze Divi MCP“ zuerst die Ziel-URL mit den vorhandenen Verbindungen abgleichen. Nur auf der bestätigten Website die angebotenen Werkzeuge und eine lesende Abfrage der Website-Informationen prüfen. Wenn diese erfolgreich ist, mit dem passenden Zugang weiterarbeiten. Bei fehlender Zuordnung nach der Zielseite fragen. Einen neuen Link nur für eine beauftragte Einrichtung erzeugen lassen.

## Bei jeder Einrichtung zuerst Shield prüfen

Du übernimmst diese Prüfung bei jeder neuen Divi-MCP-Verbindung, beim Umzug auf eine andere Domain und bei Verbindungsfehlern. Prüfe zuerst die Zielseite und die vorhandenen Ausnahmen. Ist Shield Security aktiv und sperrt anonyme REST-Aufrufe, ergänze nach Freigabe die fehlenden Einträge selbst. Die Person mit Administratorrechten übernimmt die Erzeugung eines neuen Zugangs.

## Wo müssen die beiden Einträge hin?

In WordPress unter **Shield Security → Konfigurieren → Attacks → XML-RPC and REST API → REST-API-Ausschlüsse**. In Shield 22.6.0 heißt der Bereich auch **Block hackers and bad bots**. Je nach Sprache steht dort **Anonyme REST-API-Ausschlüsse** oder **REST API Exclusions**. Über die Einstellungssuche gelangst du mit „REST“ direkt zum Feld.

Diese beiden Zeilen im Feld ergänzen, jeweils ohne Aufzählungszeichen oder führenden Schrägstrich.

```text
divi
divi/v1
```

1. Vor der Änderung den bisherigen Feldinhalt und den Schalter „Anonyme REST-API“ prüfen. Rückweg und Sicherung für die Live-Seite klären. Der Schalter „Das Anonyme REST-API-System deaktivieren“ bleibt bei aktiver Sperre eingeschaltet.
2. Bestehende Einträge wie `shield` behalten, jede fehlende Zeile einmal hinzufügen und speichern. Die Einstellung neu öffnen und beide Zeilen kontrollieren. Wartungsmodus und übrige Firewall-Regeln beibehalten.
3. Die Ausnahme gilt für die zugehörigen Divi-Routen. Gäste erreichen damit die Berechtigungsprüfung des Plugins. Die Freigabe für diese Änderung direkt vor dem Speichern einholen. Wenn die Einträge schon vorhanden sind, direkt prüfen.

Shield erwartet Namensräume. Für unsere Divi-Einrichtung verwenden wir beide Zeilen. Eine vollständige URL oder ein einzelner Pfad mit `/wp-json/` gehört hier nicht ins Feld. [Shield-Hilfe zu REST-Ausnahmen](https://help.getshieldsecurity.com/article/413-support-redirect)

## Erst prüfen, dann den Einmallink verwenden

| Zweck | Pfad auf der bestätigten Zielseite |
| --- | --- |
| Einmalige Einrichtung | `/wp-json/divi/v1/mcp/setup` |
| Laufende MCP-Verbindung | `/wp-json/divi/mcp/` |

Beide Pfade mit HTTPS und `OPTIONS` ohne Zugangsdaten prüfen. Bei HTTP 401 mit Shield-Hinweis auf blockierten anonymen REST-Zugriff zuerst die Ausnahmen und den gespeicherten Stand prüfen. Bei einem anderen 401 die Quelle der Ablehnung prüfen. Bei HTTP 200 ist die Vorabprüfung bestanden. Der eigentliche Verbindungstest folgt separat.

**Fehler eingrenzen.** Wenn beide Vorabfragen mit einem Shield-Hinweis und HTTP 401 scheitern, prüfe die Ausnahmen vor der nächsten Einlösung. Kontrolliere nach dem Speichern beide Pfade erneut. Auch bei HTTP 200 kann die anschließende Anmeldung noch scheitern.

## Codex einrichten und testen

1. In WordPress **Divi → Divi MCP → Set Up An AI Connection → Codex** öffnen. Erst wenn die Vorprüfung erfolgreich ist, die Person mit Administratorrechten **Generate → Copy Text Prompt** ausführen lassen. Den Dialog offen lassen. Den neuen Text lokal geschützt übernehmen. Einmalcode, Sitzung, Anmeldedaten und Antworttexte aus Chat, Logs, Arbeitsdateien und Dokumentation heraushalten.
2. Vor dem Einlösen die lokale `~/.codex/config.toml` einlesen, Schreibzugriff und geschützten atomaren Austausch prüfen. Für dieselbe exakte Server-URL den bestehenden Namen verwenden. Sonst den vorgeschlagenen freien Namen wählen. Fremde Einstellungen bewahren.
3. Den aktuellen Divi-Anweisungen für den gewählten Client folgen. Beim hier geprüften Format gilt der Link einmalig für höchstens 30 Minuten. Die 64 Zeichen nach dem `#` genau einmal als rohen `text/plain`-Inhalt per HTTPS-POST an die bestätigte Setup-Adresse senden. URL-Fragment entfernen, Query beibehalten. Zertifikat prüfen, Weiterleitungen und Wiederholungen ausschließen. Bei Fehler oder unklarem Versandstatus einen frischen Link verwenden, sobald die Ursache geklärt ist.
4. Den vollständigen Autorisierungswert einschließlich `Basic` geschützt im Arbeitsspeicher übernehmen. Am MCP-Endpunkt mit `Authorization` und `Accept: application/json, text/event-stream` zuerst `initialize` mit `2025-11-25` senden. Anschließend `notifications/initialized` und `tools/list` ausführen. Beide Folgeaufrufe brauchen die zurückgegebene `Mcp-Session-Id` und die ausgehandelte `MCP-Protocol-Version`.
5. Erst nach gültiger Werkzeugliste den Eintrag unter `mcp_servers` mit `url` und `http_headers.Authorization` im beauftragten lokalen Client speichern. Die Datei nur für den Besitzer les- und schreibbar halten (`0600`). Konfiguration nachlesen, übrige Einstellungen vergleichen und die tatsächlich gelieferten Werkzeuge zählen. Falls nötig Codex neu laden oder neu starten und den Server im Client prüfen.

## Nach dem Test

Bei einer befristeten Freigabe auch im Fehlerfall nur die für diesen Test hinzugefügten Zeilen entfernen. Vorher auf parallele Änderungen achten. Den gespeicherten Zustand prüfen und den angemeldeten Verbindungstest ohne erneute Einlösung wiederholen, sofern Zugangsdaten vorliegen. Falls der Betrieb eine dauerhafte Ausnahme braucht, Umfang und Freigabe mit der verantwortlichen Person klären.

Im Abschlussbericht den fehlgeschlagenen Schritt, HTTP-Status und nächsten Schritt oder bei Erfolg die Werkzeugzahl, den Client-Status und den Zustand der Shield-Ausnahmen nennen. Bei fehlenden Rechten die konkrete offene Aktion benennen.

## Quellen

- [Divi MCP einrichten und Werkzeugrechte verwalten](https://help.elegantthemes.com/en/articles/18629880-how-to-connect-your-ai-tool-to-divi-5-with-divi-mcp)
- [Shield Security zu REST-Ausnahmen](https://help.getshieldsecurity.com/article/413-support-redirect)
