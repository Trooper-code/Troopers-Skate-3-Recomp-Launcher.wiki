## Done

- [x] **Mod loader:** install, enable, disable and order mods from inside the launcher (v3.1.0).
- [x] **Known-issue warnings** that update without a launcher release (v3.1.1).
- [x] **`mod.json` format 1, Recompiled+ detection and the Modding tools page** (merged, coming in the next release).
- [x] **Mod checker, Package as .zip and drag-and-drop installs** (merged, coming in the next release).
- [x] **Create a mod from changed files** (merged, coming in the next release).

## In progress: modding tools

Built one milestone at a time, all on the **Modding tools** page (hidden unless you turn it on):

1. ~~`mod.json` format 1 and the Modding tools page~~ (done)
2. ~~Mod checker and packager, plus drag-and-drop installs~~ (done)
3. ~~Create mod from changes~~ (done)
4. ~~Test this mod~~ (done)
5. **File access log** (in progress): see which game files the game actually reads, to find what to mod. Also shows whether the game can read loose files instead of archives.
6. **Archive browser** (next): look inside the game's `.big` (EB3) archives. The format is fully mapped (see [[Research]]).
7. **Texture packs:** mods that change individual files inside the game's archives. Rebuilding an archive works; in-game tests on how changed files must be stored are under way.

## Planned

- **Support for the 5C8 build** of the recomp: recognise it, handle its versions and updates, and show its extra features.

## Being researched

- **Multiplayer lobby and self-hosted servers.** The game goes online through a Blaze server, so peer-to-peer isn't possible from the launcher. Hosting your own server and a lobby that picks a server for you are being looked into. See [[Research]].

Ideas and requests are welcome in [Issues](https://github.com/Trooper-code/Troopers-Skate-3-Recomp-Launcher/issues).
