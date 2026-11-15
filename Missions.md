# Missions

[Deutsch](Missions-DE) · [Player guide](Playing) · [Dinosaurs and eggs](Dino-Riding)

This page describes the [reviewed source update](https://github.com/Bladestar2105/Minecraft-Ark/tree/89aa7eac826a5c0faccd30d33de55e4fe3d2a3a8). The ordered availability display requires this project's pinned Quests build.

Open `/quests list`; `/quests list 2` shows the second page. Take a mission using its **displayed name**, for example `/quests take Werkzeugmacher`. The configured German quest system also accepts `/quests nehmen Werkzeugmacher`. Answer the confirmation with `Ja` or `Nein` in normal chat.

A list number is a position, not a mission name or quest ID. Pages and filters can change the visible positions. In your list, yellow means available and gray means currently unavailable. A locked mission explains the required preceding mission before opening confirmation. Already active/completed missions and the simultaneous-active-mission limit can also make a choice unavailable.

## Order and prerequisites

Werkzeugmacher and Material fürs Lager are independent starting missions. Nether-Vorstoß requires **both** branches to be completed.

| List position | Displayed name | Complete first |
| --- | --- | --- |
| 1 | Werkzeugmacher | None — starting mission |
| 2 | Eisenzeit | Werkzeugmacher |
| 3 | Ein treuer Begleiter | Werkzeugmacher |
| 4 | Kundschafter | Eisenzeit |
| 5 | Material fürs Lager | None — starting mission |
| 6 | Nachtwache | Material fürs Lager |
| 7 | Nether-Vorstoß | Kundschafter + Nachtwache |
| 8 | Gefährliche Expedition | Nether-Vorstoß |
| 9 | Bossauftrag | Gefährliche Expedition |
| 10 | Das letzte Artefakt | Bossauftrag |

## Groups and worlds

For shared mission progress, players can use `/party create Name`, `/party invite Name` and `/party accept`. Each participant must accept the relevant mission beforehand. Personal missions do not become shared missions through party membership.

The existing world condition pauses progress outside the configured Survival worlds, including `ark_creative`. Quest IDs, objectives, progress and rewards are retained; the ordered display does not skip prerequisites. The player needs the normal mission permissions. An OP-only test does not establish ordinary player access.

## Rankings

`/trigger rang` shows adventure points. `/rangliste` and the spawn display list the current whitelist. Additions/removals take effect without a server restart; the spawn display refreshes periodically. Removing an entry from the view does not delete its saved points or player profile data.
