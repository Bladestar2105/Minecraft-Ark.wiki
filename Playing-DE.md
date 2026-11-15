# Spieleranleitung

[English](Playing) · [Spielerportal](Player-Portal-DE) · [Dinos reiten](Dino-Riding-DE)

Verbinde Java 26.3 mit deiner Serveradresse auf Port 25565 oder Bedrock auf Port 19132. PS5/Switch benötigen gegebenenfalls einen geeigneten zusätzlichen Verbindungsweg; öffentlicher DNS wird nicht mitgeliefert. Echte Konsolenwege sind getrennt zu prüfen.

Das Webinterface bietet Deutsch und Englisch; vorhandene Abenteuertexte, Missionsnamen und Rangbezeichnungen sind überwiegend deutsch. Neue Portal-/Modulbefehle bleiben in beiden Sprachen Englisch. Neue Spieler beginnen am geschützten Hafen bei **−479,5 / 114 / −346,5**. Survival umfasst 20.480 × 20.480 Blöcke. Gegenstände fallen beim Tod herunter; Client-Mods sind nicht nötig.

## Atlas und Abenteuer

Beim ersten Survivalbesuch erhältst du einen Atlas. `/atlas` gibt bei freiem Inventarplatz Ersatz. Benutzen/Rechtsklick wechselt Welt-, Regions- und Nahansicht. 55 Orte sind eingetragen; Bedrock zeigt keine Ortsnamen an Markierungen.

Die Welt enthält 16 Dörfer mit 64 Häusern: neun mit normalen Plündererüberfällen und sieben geschützte Dörfer. Dorfbewohner können in Überfalldörfern sterben. Überfälle laufen nicht endlos automatisch. Es gibt acht Händlerlager sowie je sechs Hexenlager, Piratenlager und Bossarenen. Das Anfängergebiet schützt vor feindlichen Kreaturen.

## Dinos

Das aktuelle Dino-Modul bietet acht Arten über die Server-Ressourcenpakete, vorhandene Habitate und begrenzte natürliche Begegnungen in geladenem Gelände. In eingerichteten Dino-Welten gelten artspezifisches Futter und Wartezeiten; siehe [Dinos, Eier und Reiten](Dino-Riding-DE). Ziele beim Interagieren auf den Rumpf.

**Schleichen + Benutzen** mit leerer Haupthand öffnet bei deinem erwachsenen Tier Folgen, Bleiben, Freilauf und die Reitfreigabe. **Leere Haupthand + Benutzen** steigt auf ein berechtigtes freies erwachsenes Tier; der Besitzer kann öffentliches Reiten erlauben. Normale Bewegung lenkt, Schleichen steigt ab. Pteranodon hebt auch aus Wasser ab und folgt einem berechtigten fliegenden Besitzer; Mosasaurus bleibt wild und unreitbar. Tiere bleiben in ihrer Welt und laden keine entfernten Chunks.

Das normale Kreativinventar bietet acht Dino-Eier über ersetzte Vanilla-Spawn-Einträge, ohne Befehl oder Client-Mod. Sieben Arten besitzen ausbrütbare Eier; der Mosasaurus-Eintrag ist ein Spawn-Werkzeug für tiefes Wasser. [Futter, Ei-Zuordnung, Schalen und Steuerung](Dino-Riding-DE).

## Grundstücke, Missionen und Kreativ

Wähle mit einer Goldschaufel gegenüberliegende Grundstücksecken; ein Stock zeigt vorhandene Grundstücke. Befehle: `/claimslist`, `/trust Name`, `/untrust Name`, `/trustlist`, `/abandonclaim`. Anfangs gibt es 1.000 Anspruchsblöcke, weitere 100 je aktiver Stunde bis 10.000. Öffentliche Bauten haben getrennten Schutz.

`/quests list` zeigt zehn Missionen in einer Reihenfolge, in der Voraussetzungen zuerst stehen; `/quests list 2` zeigt die nächste Seite. Nutze den angezeigten Namen, etwa `/quests take Werkzeugmacher`, und antworte danach im normalen Chat mit `Ja` oder `Nein`. Gelb bedeutet verfügbar, Grau derzeit nicht verfügbar. Eine gesperrte Auswahl nennt ihre Voraussetzung vor der Bestätigung. Werkzeugmacher und Material fürs Lager sind die beiden Startmissionen. [Vollständige Reihenfolge und Voraussetzungen](Missions-DE).

Gruppen: `/party create Name`, `/party invite Name`, `/party accept`. Jeder muss eine gemeinsame Mission vorher selbst annehmen. Missionsfortschritt pausiert außerhalb der eingerichteten Survival-Welten, auch in der Kreativwelt. Für Gruppenbefehle muss Parties installiert sein.

`/trigger rang` zeigt Abenteuerpunkte; Ränge verleihen keine Kampfboni. `/rangliste` und die Anzeige am Spawn verwenden die aktuelle Whitelist. Änderungen erscheinen ohne Neustart. Das Ausblenden eines entfernten Whitelist-Eintrags löscht seine gespeicherten Abenteuerpunkte oder sein Spielerprofil nicht.

Das Spawnportal führt zur getrennten flachen Kreativwelt und zurück. Inventar, Rüstung, Nebenhand, Endertruhe und Erfahrung bleiben in ihrer Weltgruppe. Fahrzeuge, Kreaturen und gedroppte Gegenstände nutzen die Portale nicht. Der Ankunftspavillon ist geschützt; außerhalb darf gebaut werden.

## Portal, Konto und optionale Module

- `/web`: Einmalcode für die gemeinsame Anmeldung unter `/`; bestehende AuthMe-Benutzer verwenden auch direkt ihr Serverpasswort.
- `/account`: private gemeinsame Passwortfelder ohne Passwortargumente.
- `/web admin`: alter Alias für einen gewöhnlichen `/web`-Code; aktuelle Server-OP-Rechte bestimmen den Verwaltungszugriff.
- `/wardrobe list` und `/wardrobe wear <name>`: eigene Skins mit ArkWardrobe.
- `/support [low|normal|high] Message`: private Support-Anfrage mit ArkSupport.

[Kontosicherheit](Account-Security-DE), [Garderobe](Wardrobe-DE), [Support](Support-DE) und [Verwaltung](Administration-DE) erklären Berechtigungen und Grenzen. Fehlende optionale Module ändern nicht dein Kontopasswort oder Profil.
