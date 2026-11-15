# Missionen

[English](Missions) · [Spieleranleitung](Playing-DE) · [Dinos und Eier](Dino-Riding-DE)

Diese Seite beschreibt das [geprüfte Quellcode-Update](https://github.com/Bladestar2105/Minecraft-Ark/tree/89aa7eac826a5c0faccd30d33de55e4fe3d2a3a8). Für die geordnete Verfügbarkeitsanzeige wird der festgelegte Quests-Build dieses Projekts benötigt.

Öffne `/quests list`; `/quests list 2` zeigt die zweite Seite. Nimm eine Mission mit ihrem **angezeigten Namen** an, zum Beispiel `/quests take Werkzeugmacher`. Im deutschen Questsystem funktioniert auch `/quests nehmen Werkzeugmacher`. Antworte auf die Bestätigung im normalen Chat mit `Ja` oder `Nein`.

Die Listennummer ist eine Position und kein Missionsname oder eine Quest-ID. Seiten und Filter können die sichtbaren Positionen ändern. In deiner Liste bedeutet Gelb verfügbar, Grau derzeit nicht verfügbar. Eine gesperrte Mission nennt die benötigte Vorgängermission, bevor eine Bestätigung geöffnet wird. Auch bereits angenommene/abgeschlossene Missionen und das Limit gleichzeitig aktiver Missionen können eine Auswahl sperren.

## Reihenfolge und Voraussetzungen

Werkzeugmacher und Material fürs Lager sind unabhängige Startmissionen. Für Nether-Vorstoß müssen **beide** Zweige abgeschlossen sein.

| Listenplatz | Angezeigter Name | Vorher abschließen |
| --- | --- | --- |
| 1 | Werkzeugmacher | Keine – Startmission |
| 2 | Eisenzeit | Werkzeugmacher |
| 3 | Ein treuer Begleiter | Werkzeugmacher |
| 4 | Kundschafter | Eisenzeit |
| 5 | Material fürs Lager | Keine – Startmission |
| 6 | Nachtwache | Material fürs Lager |
| 7 | Nether-Vorstoß | Kundschafter + Nachtwache |
| 8 | Gefährliche Expedition | Nether-Vorstoß |
| 9 | Bossauftrag | Gefährliche Expedition |
| 10 | Das letzte Artefakt | Bossauftrag |

## Gruppen und Welten

Für gemeinsame Missionsfortschritte können Spieler `/party create Name`, `/party invite Name` und `/party accept` verwenden. Jeder Beteiligte muss die passende Mission vorher selbst annehmen. Persönliche Missionen werden dadurch nicht zu Gruppenmissionen.

Die vorhandene Weltbedingung pausiert Fortschritt außerhalb der eingerichteten Survival-Welten, einschließlich `ark_creative`. Quest-IDs, Ziele, Fortschritt und Belohnungen bleiben unverändert; die geordnete Anzeige überspringt keine Voraussetzung. Das Spielerkonto braucht die normalen Missionsrechte. Ein OP-Test ersetzt keinen Versuch mit einem normalen Spieler.

## Rangliste

`/trigger rang` zeigt Abenteuerpunkte. `/rangliste` und die Anzeige am Spawn listen die aktuelle Whitelist. Aufnahme oder Entfernung wirkt ohne Serverneustart; die Anzeige am Spawn wird regelmäßig aktualisiert. Das Entfernen aus der Ansicht löscht keine gespeicherten Punkte oder Spielerprofile.
