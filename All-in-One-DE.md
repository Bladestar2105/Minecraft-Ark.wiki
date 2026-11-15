# All-in-One-Paket

[English](All-in-One) · [Installation aus Quellcode](Installation-DE) · [Module](Modules-DE)

Der stabile Anwendungsrelease [`app-2026-11-14-2`](https://github.com/Bladestar2105/Minecraft-Ark/releases/tag/app-2026-11-14-2) stellt `Minecraft-Ark-app-2026-11-14-2-all-in-one.zip` mit Docker-Stack, Webanwendungen, Setup-/Konfigurationsquellen und allen sieben geprüften Projekt-JARs bereit. Die große Welt, die Serverlaufzeit, die übrigen Fremdplugins, persönliche Konten und Geheimnisse sind nicht eingebettet. Die geprüfte abgeleitete GeyserModelEngine-Bridge ist als mitgelieferte Abhängigkeit getrennt gekennzeichnet. Lade das ZIP und `SHA256SUMS` aus demselben Anwendungsrelease.

Voraussetzungen auf dem Host: Docker mit Compose v2, Python 3.10+, ein Programm zum Entpacken und Internetzugang. **Das Binärpaket benötigt kein Host-JDK.** Java 25 läuft im Spielcontainer. Plane Platz für Weltarchiv, entpackte Welt, Kartenberechnung und private Backups ein; mindestens 8 GiB Host-RAM sind eine erste Empfehlung, keine Kapazitätszusage.

Aus dem aktuellen Quellstand erzeugte Binärpakete enthalten die geprüften, abgeleiteten GeyserModelEngine- und Quests-Builds unter `runtime-dependencies/`, getrennt von den sieben Projektplugins. Setup prüft ihre festgelegten Hashes und benötigt dafür kein Host-JDK. Original-URLs, Prüfsummen, Lizenzen und Neubauprogramme bleiben enthalten. Bereits veröffentlichte Archive werden dadurch nicht verändert.

Die neuen Korrekturen für Wasserflug, Kreativinventar-Eier, Entfernungsanimationen, Missionsanzeige und Whitelist-Rangliste gehören zum [geprüften Quellcode-Update](https://github.com/Bladestar2105/Minecraft-Ark/tree/89aa7eac826a5c0faccd30d33de55e4fe3d2a3a8). Das datierte Binärarchiv oben enthält diese späteren Änderungen nicht. Baue dafür diesen Quellstand nach [Installation](Installation-DE) oder verwende einen späteren Release, der die Korrekturen ausdrücklich enthält.

## Neues Setup

1. Lade das Anwendungs-ZIP und dessen `SHA256SUMS`. Prüfe vor dem Entpacken die SHA-256-Prüfsumme.
2. Entpacke in ein neues leeres Verzeichnis. Kopiere keine alte `.env`, Welt oder Zugangsdaten hinein.
3. Führe im entpackten Verzeichnis aus:

```sh
python3 scripts/setup.py
```

Das Setup prüft die mitgelieferten Projekt-JARs, lädt und prüft den **festen Weltstand `world-2026-11-06`**, installiert festgelegte Abhängigkeiten und erzeugt `.env` sowie lokale Geheimnisse. Standardmäßig werden sechs Projektplugins installiert; ArkAccessBridge bleibt optional und uninstalliert. Eine Teilmenge lässt sich mit `--modules` auswählen; siehe [Module](Modules-DE).

Das Setup **akzeptiert keine EULA und startet keine Container**. Anschließend:

1. Lies die [Minecraft-EULA](https://www.minecraft.net/en-us/eula). Setze danach nur bei Zustimmung `EULA=TRUE` in der erzeugten `.env`.
2. Prüfe Ports, erlaubte Hosts, Linux-Dateirechte und Docker-Socket-Gruppe nach [Verwaltung](Administration-DE).
3. Starte ausdrücklich:

```sh
docker compose config --quiet
docker compose build
docker compose up -d
docker compose logs -f minecraft
```

Die mitgelieferte `.env.example` aktiviert das Compose-Profil `admin` mit Verwaltung und getrennter Spieleranwendung. Mit leerem `COMPOSE_PROFILES` startet nur der Spielserver. Lies den ersten lokalen Adminzugang privat aus `secrets/panel-login.txt`; veröffentliche ihn nicht. Alle melden sich unter `http://localhost:8090/` an; Spielerfunktionen und aktuelle OP-Verwaltung verwenden dieselbe Oberfläche. Alte `/play/`-Links leiten zur Hauptadresse weiter.

## Nach dem Start

Prüfe Plugins, Inventartrennung und Schutz, bevor Spieler eingeladen werden. [Installation](Installation-DE) beschreibt Spielports und Abnahmeprüfungen. Richte einen eigenen [Signierungsschlüssel oder ein eigenes Konto](Skin-Signing-DE) ein; gemeinsame Betreiberzugänge sind nicht enthalten. Echte Microsoft-/Minecraft-Anmeldung und Bedrock-/Konsolenverhalten benötigen eine Prüfung mit eigenen Zugängen und Geräten.

Anwendungs- und Weltrelease sind getrennt. Der Weltbezug bleibt auf [world-2026-11-06](https://github.com/Bladestar2105/Minecraft-Ark/releases/tag/world-2026-11-06) festgelegt, unabhängig vom neuesten Anwendungsrelease. Sichere Updates privat nach [Verwaltung](Administration-DE); führe das neue Setup nicht über einem bespielten Server aus.
