# Vector Desktop – Releases

**Vector Desktop** ist eine Windows-Begleit-App für Star Citizen. Sie liest die lokale Spiel-Telemetrie und das `Game.log` (nur lesend) und zeigt Schiff, Inventar, Baupläne, Handel, Flugbuch und einen Companion. Alles läuft lokal auf deinem PC.

> **Inoffizielles Fan-Projekt.** Nicht mit Cloud Imperium Games (CIG) oder Roberts Space Industries verbunden und nicht von ihnen geprüft. Star Citizen®, Roberts Space Industries® und Cloud Imperium® sind Marken von Cloud Imperium Rights LLC bzw. Cloud Imperium Rights Ltd. Nicht kommerziell.

Dieses Repository enthält **nur** die Installer (MSI), Inhalts-Pakete und `latest.json` für das Auto-Update. Der Quellcode ist nicht öffentlich.

## Installation
1. Unter [Releases](../../releases/latest) die Datei `VectorDesktop_<Version>_Test.msi` herunterladen.
2. Doppelklick. Windows zeigt eventuell „Der Computer wurde durch Windows geschützt“: auf **Weitere Informationen → Trotzdem ausführen** klicken. Grund: Das MSI ist (noch) nicht signiert.
3. Windows fragt nach Administratorrechten (Installation nach `C:\Program Files\Vector Desktop`).
4. Vector über das Startmenü oder die Desktop-Verknüpfung starten.

## Updates
Vector prüft beim Start auf neue Versionen. Eine neue App-Version wird nur nach deinem Klick installiert; Inhalte (News, Geschichten) kommen automatisch. **Umschalt+U** zeigt den Stand. Abschalten in `%LOCALAPPDATA%\VectorDesktop\einstellungen.json`: `"update_pruefen": false`.

## Prüfsumme
Jede Datei hat in `latest.json` eine SHA-256-Prüfsumme, die Vector vor der Installation prüft. Von Hand: `Get-FileHash .\VectorDesktop_<Version>_Test.msi` in PowerShell.

## Datenschutz
Vector sendet keine Spieldaten ins Internet. Abgerufen werden nur öffentliche Daten (z. B. diese Update-Beschreibung, UEX-Preise, RSI-News).

## Fehler melden
Bitte als [Issue](../../issues) mit Version und kurzer Beschreibung. **Keine** Logs mit privaten Daten öffentlich anhängen.
