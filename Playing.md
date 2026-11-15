# Player guide

[Deutsch](Playing-DE) · [Player portal](Player-Portal) · [Dino riding](Dino-Riding)

Connect Java 26.3 to your own server address on port 25565, or Bedrock on port
19132. PS5/Switch may require a separate supported connection solution when direct
server entry is unavailable. The template does not include public DNS. Not every
console connection path has been independently tested.

**The webinterface offers English and German; existing adventure text and quest names remain mainly German.** Portal/module command names remain English in both interface languages. Existing world/datapack identifiers below are kept as implemented. New players start at the protected harbor at
**−479.5 / 114 / −346.5**. Survival covers 20,480 × 20,480 blocks. Items drop on
death. No client mod is required. The dinosaur module needs its server resource packs.

## Atlas, villages and adventures

An ARK atlas is issued on the first survival visit. Use `/atlas` with a free
inventory slot for a replacement. Use/right-click cycles world, region and local
views. It contains 55 locations; Bedrock does not show location names at markers.

There are 16 villages with 64 houses: nine support normal pillager raids and seven
remain safe. Villagers can die in raid villages. Raids do not run automatically or
endlessly. There are also eight trader camps and six each of witch camps, pirate
camps and boss arenas. The beginner area around spawn protects against hostile
creatures; combat locations are farther away.

## Dinosaurs

The current Dino module provides eight species through the server resource packs, with existing habitats and bounded natural encounters in loaded terrain. In configured dinosaur worlds, taming uses species-specific food and waiting periods; see [Dinosaurs, eggs and riding](Dino-Riding). Aim at the torso when interacting.

With an empty main hand, **sneak + use** opens your adult pet's Follow, Stay, Free wander and riding-access menu. **Empty hand + use** mounts an eligible unoccupied adult; its owner can enable public riding. Use normal movement controls and sneak to dismount. Pteranodon can take off from water and follow an eligible flying owner; Mosasaurus remains wild and unrideable. Animals stay in their world and do not load distant chunks.

The normal Creative inventory exposes eight dinosaur egg choices through replacement vanilla spawn-egg entries, without a command or client mod. Seven species have hatchable eggs; the Mosasaurus entry is a deep-water spawn tool. [Food, egg aliases, shell appearance and controls](Dino-Riding).

## Claims, quests and groups

Use a golden shovel to select opposite corners of a claim. A stick shows existing
claims. Manage your land with `/claimslist`, `/trust Name`, `/untrust Name`,
`/trustlist` and `/abandonclaim`. Starting budget: 1,000 blocks, increasing by 100
per active hour up to 10,000. Public structures have separate protection.

`/quests list` shows ten missions in prerequisite-compatible order; `/quests list 2` shows the next page. Use a mission's displayed name, for example `/quests take Werkzeugmacher`, then answer `Ja` or `Nein` in normal chat. Yellow means available and gray means currently unavailable. Selecting a locked mission explains its prerequisite before confirmation. Werkzeugmacher and Material fürs Lager are the two starting missions. [Full mission order and requirements](Missions).

Parties use `/party create Name`, `/party invite Name` and `/party accept`. Each member must accept a shared mission individually. Mission progress pauses outside the configured Survival worlds, including the Creative world. Parties must be installed for group commands.

`/trigger rang` shows adventure points. Quests, discoveries and first boss wins
count once. German rank names are Neuankömmling, Kundschafter, Abenteurer, Veteran
and ARK-Legende. Ranks do not grant combat-stat bonuses. `/rangliste` and the spawn leaderboard show the current whitelist; whitelist changes appear without a restart. Hiding a removed whitelist entry does not erase its saved adventure points or player profile data.

## Creative world

The spawn portal leads to the separate flat creative world with a return portal.
Inventory, armor, offhand, ender chest and experience stay in their world group.
Vehicles, creatures and dropped items cannot use these portals. The arrival
pavilion is protected; building is allowed outside it.

## Portal, account and optional modules

- `/web`: a one-time code for the shared root login; existing AuthMe users can also sign in directly with their server password.
- `/account`: private shared-password controls, without password arguments.
- `/web admin`: legacy alias for an ordinary `/web` code; current server OP rights control administration.
- `/wardrobe list` and `/wardrobe wear <name>`: your skins, with ArkWardrobe.
- `/support [low|normal|high] Message`: a private request, with ArkSupport.

Read [Account security](Account-Security), [Wardrobe](Wardrobe), [Support](Support) and [Administration](Administration) for permissions and limits. Optional modules do not own your core account/password/profile.
