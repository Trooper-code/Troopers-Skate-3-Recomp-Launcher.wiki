What we've found out about the game's files, other Skate 3 recomp projects and online play while building the modding tools. This page is the short version; the full notes, with every number and source, are in [`research.md`](https://github.com/Trooper-code/Troopers-Skate-3-Recomp-Launcher/blob/main/research.md) in the repository.

*Last updated: 12 November 2026.*

## The game's archives

Most of Skate 3's files live inside `.big` archives in `game\data`. They're EA's **EB3** format (one older **BIG4** archive holds some music overlays).

- **Fully mapped.** Every archive in a retail install was checked: 51 archives, 45,198 files, every compressed file unpacked to its exact size, with no errors.
- **Two kinds of compression:** RefPack (EA's standard), and "chunkref", which splits big files into 128 KB pieces that are each RefPack-compressed.
- **Which files are compressed depends on the archive.** World, mission and audio archives store everything uncompressed. Archives such as menu textures and character parts compress all their textures and models.
- **Two details in our own M6 brief were wrong** (how chunkref pieces are laid out, and the per-file storage bytes). Both are corrected in the repository.

## Rebuilding an archive

For texture packs, the launcher has to put changed files back into an archive.

- **It can be done exactly.** Rebuilding an archive with nothing changed gives a file identical to the original, byte for byte, as long as the files stay in the original's order.
- **A rebuilt archive works in game:** launching through the mod loader with a rebuilt, identical `fetexture.big` plays normally.
- **Rebuilt archives that get much bigger crash.** Versions of `fetexture.big` about six times bigger (files stored uncompressed, or with "compression" that doesn't shrink anything) crash as the main menu opens.
- **Still to test:** whether it's the size itself, and whether properly recompressing changed files fixes it. Two test mods for this are ready.

## How other projects change game files

| Project | What it adds | How |
|---|---|---|
| [SkateGM](https://github.com/the-schwilliam/SkateGM) | Skate 3's skating in Garry's Mod | Only reads the archives |
| [Skate 3 Recompiled+](https://github.com/dougieprishpreed/skate3recomp-plus) | Skate 2's city, New San Vanelona | Prepared files in `mods\skate2\`, many of them loose, served to the game by changes inside the recomp |
| [Jared Therriault's fork](https://github.com/JaredTherriault/skate3recomp) (also in [BadVibrati0ns' Recompiled+](https://github.com/BadVibrati0ns/skate3recomp-plus)) | Custom challenges, achievements, character replacement | Small patch files laid over the original archives by changes inside the recomp |

Both recomp approaches need changes to the recomp's own code. The launcher can only change files on disk, so it rebuilds archives instead.

**Loose files:** the game does look for loose files before its archives in a few folders. Whether that works for textures is unknown; the file access log on the [[Roadmap]] would tell us.

## The 5C8 build

[5C8's build](https://github.com/5C8/skate3recomp) of the recomp uses the same folders and settings as the official one, so the launcher's settings pages already work with it. To support it properly, the launcher needs to:

- recognise it as its own kind of install,
- handle its version numbers (1.0.x) and update download,
- know it ignores the intro-movie skip that **Test mod** and the [[Benchmark]] use.

5C8 also has features the launcher doesn't show yet: profiles, split screen, VR, the server address, a skater proportions mod and custom songs.

## Online play

- **How it works:** the game signs in and finds matches through an EA "Blaze" server. The recomp points the game at a community server you choose in **Settings → Online → Server Address**. 5C8's server is `comebacktonewsanvan.com`.
- **Peer-to-peer isn't possible from the launcher.** The game won't go online without a Blaze server.
- **Hosting your own server is the realistic route.** An archived open-source server, [Skateboard3Server](https://github.com/hallofmeat/Skateboard3Server), exists; we haven't checked yet whether it works with the recomp.
- A lobby in the launcher would then be a list of servers that sets the server address for you.

## Licences

The launcher is MIT-licensed. Most recomp projects have no licence, so we only use what we learn from them, never their code, and credit them. Every fact above was confirmed on retail files before it went into these notes.
