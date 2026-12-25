# ExoGrid Industry server for AMP

Template for running an [ExoGrid Industry](https://exogridindustry.com/) dedicated server with [AMP by CubeCoders](https://cubecoders.com/AMP). It uses AMP's Generic module and works on Windows and Linux (x86-64). The server files are downloaded from exogridindustry.com, no account needed.

![Six players at a small outpost with a house, machines and a field](docs/multiplayer.jpg)

## Adding the template to AMP

1. In AMP, open **Configuration → Instance Deployment**.
2. Under **Instance Management → Configuration Repositories**, add `Epiklal/ExoGrid-AMP:main`.
3. Click **Fetch Latest**, or restart AMP.
4. Create a new instance and pick **ExoGrid Industry** from the list.

AMP then downloads the server and starts it. The server is ready when the instance shows "Running".

## Ports

| Port  | Protocol | Use |
|-------|----------|-----|
| 25600 | TCP      | Game. Forward this one if players join from the internet. |
| 25601 | UDP      | LAN discovery (fixed, only in the local network) |
| 25602 | TCP      | Server cluster, only if several servers run one world together (`verbund.txt`). AMP passes this port to the server, it overrides `port:` in `verbund.txt`. |

Players join with your IP address, or `address:port` if you changed the port.

## Settings

In the instance under **Configuration → ExoGrid Industry**: server name, max players, team size, and for a new world the seed, game mode, difficulty, death rule, world type and start location. Settings for a new world only apply before the world is created. To start over, stop the server and delete the world folder (`server-welt` by default) in the file manager.

Console commands work in AMP's console, for example `list`, `save` or `help`. `stop` saves the world and exits.

## Updates

**Update** in AMP downloads the latest server. The world stays.

## Tested with

AMP 2.8.0.12 on Debian 13 and on Windows 11 Pro.

---

# Deutsch: ExoGrid-Server mit AMP

Vorlage für einen ExoGrid-Industry-Server in AMP (Windows und Linux).

1. In AMP **Configuration → Instance Deployment** öffnen.
2. Unter **Instance Management → Configuration Repositories** `Epiklal/ExoGrid-AMP:main` eintragen.
3. **Fetch Latest** klicken oder AMP neu starten.
4. Neue Instanz anlegen und **ExoGrid Industry** auswählen.

Für Spieler aus dem Internet Port 25600/TCP im Router freigeben. Name, Spielerzahl und die Einstellungen für eine neue Welt stehen in der Instanz unter **Configuration → ExoGrid Industry**.
