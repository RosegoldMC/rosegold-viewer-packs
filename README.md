# Rosegold Viewer packs

Texture packs for [Rosegold Viewer](https://github.com/RosegoldMC/rosegold-viewer). The viewer loads them from jsDelivr by tag, so the browser caches them and bots need no setup:

```
https://cdn.jsdelivr.net/gh/RosegoldMC/rosegold-viewer-packs@v6/<protocol>/<pack>/atlas.png
```

| Protocol | Minecraft | Packs |
|---|---|---|
| 775 | 26.1 – 26.1.2 | `vanilla`, `ocd` |
| 776 | 26.2 | `vanilla`, `ocd` |
| 777 | 26.3 | `vanilla`, `ocd` |
| 778 | 26.4 | `vanilla`, `ocd` |
| 779 | 26.4.1 | `vanilla`, `ocd` |

Each pack holds `atlas.json`, `atlas.png`, `entities.json`, `entities.png` and `gui/*.png`. `manifest.json` lists the SHA-256 of every file and of the inputs used to build them. The viewer checks those hashes before using a file.

Tags are immutable. A changed pack gets a new tag, and the viewer pins the tag it was tested with.

## Rebuilding

The packs come from the viewer's own builder, run from a viewer checkout:

```sh
crystal run tools/build-pack.cr -- 26.3.jar ./777/vanilla
crystal run tools/build-pack.cr -- 26.3.jar ./777/ocd --resource-pack rE-oCd-1217.zip
```

Use `26.1.2.jar` for protocol 775, `26.2.jar` for protocol 776, `26.4.jar` for protocol 778 and `26.4.1.jar` for protocol 779. Compare the input hashes in `manifest.json` before rebuilding.

## Credits

Minecraft textures © Mojang. The `ocd` packs overlay "re-OCD pack v1.21.7" by disco and Sanhoshi on the vanilla textures.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
