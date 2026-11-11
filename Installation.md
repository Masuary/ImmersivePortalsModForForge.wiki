# Installation

## Requirements

| | |
|---|---|
| Minecraft | 1.18.2 |
| Forge | 40.2 or newer |
| Java | 17 |

Supported packs:

| Pack | Version |
|---|---|
| Vault Hunters 3rd Edition - Remastered | 3.0.1 |
| Vault Hunters 3rd Edition | 3.21.7 |
| Wold's Vaults | 0.34.2 |

## Server and clients

1. Download the jar from [CurseForge](https://www.curseforge.com/projects/1787636).
2. Remove any other Immersive Portals jar from `mods/`. This mod **replaces** Immersive Portals: it uses the same mod
   ids, so the two cannot be installed together.
3. Put the jar in `mods/` on the server **and on every client**. Players without it, or with stock Immersive Portals,
   cannot join a server that runs it.
4. Start the server once; the settings appear in `config/imm_ptl_core-common.toml`. See [Configuration](Configuration).

Singleplayer works the same way: put the jar in the client's `mods/`.

## Updating

Replace the old jar with the new one on the server and on every client. The
[changelog](https://github.com/Masuary/ImmersivePortalsModForForge/blob/1.18-vh3r/CHANGELOG.md) lists what each
version changes.

## Removing it

Remove the jar from the server and every client. Vaults then use Vault Hunters' own portals again.
