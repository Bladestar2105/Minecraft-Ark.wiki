# Minecraft ARK

[Deutsch](Home-DE) · [Repository](https://github.com/Bladestar2105/Minecraft-Ark)

A prepared survival adventure world with a separate creative world, Java/Bedrock crossplay and a local webinterface. The webinterface offers English and German; existing adventure content is mainly German. No client mod is required.

1. Choose the [All-in-One package](All-in-One) or [source installation](Installation).
2. Setup downloads the fixed [world snapshot](World-Download), verifies it and generates your own local secrets.
3. Review `.env` and the EULA, then start the services yourself.
4. Read [Playing](Playing), [Administration](Administration) and [Security](Security).

The updated dinosaur, mission and ranking behavior describes the [reviewed source revision](https://github.com/Bladestar2105/Minecraft-Ark/tree/89aa7eac826a5c0faccd30d33de55e4fe3d2a3a8). [All-in-One](All-in-One) distinguishes the published binary release from this source revision. Dinosaur features require accepting the server resource packs.

## Accounts and optional features

[Modules](Modules) explains the independent plugins. **ArkAccounts** provides accounts, shared server passwords, recovery, profiles and a shared login with current OP administration rights. Optional **ArkWardrobe** adds skins/signing; optional **ArkSupport** adds persistent support tickets. Account support resets remain available without either optional module.

- [Player portal](Player-Portal) · [Account security and recovery](Account-Security)
- [Skin editor](Skin-Editor) · [Wardrobe](Wardrobe) · [Signing setup](Skin-Signing)
- [Support requests](Support)
- [Dinosaurs, eggs and riding](Dino-Riding) · [Missions and rankings](Missions)
- [Troubleshooting](Troubleshooting) · [Development](Development)

This is the official manual linked from the webinterface. Application/plugin updates and the world snapshot are separate: the world archive alone does not install new features. An application ZIP is available only when attached to its selected [application release](https://github.com/Bladestar2105/Minecraft-Ark/releases); these instructions do not imply a deployment.

Template versions: Minecraft/Paper 26.3, Java 25. Original code is MIT; original world content is CC BY 4.0. Third-party components retain their own licenses.

The exact Paper build and plugin versions are pinned in the selected build's Compose and dependency files.
