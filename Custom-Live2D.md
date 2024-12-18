## Introduction
In this mod, you can add your own Custom Live2Ds (Recollection Lobbies) besides [Live2D Repository](https://github.com/WilloIzCitron/ArchiveDustryLive2DRepo/releases).

This guide also related/similar with Farhan's NekoUI and [BetSoi2411's BetMC UI](https://github.com/BetMC2411/BetMC_UI/) which It could be applicable on this mod.

This feature was in development, it will be released in version 1.5.

## Package Structure
Structure of `live2d.zip` is look like this:
```
live2d.zip
├── l2d
│   └── *number ordered frames.png*
├── soundtrack.ogg / soundtrack.mp3
└── live2d.hjson / live2d.json
```
- `l2d`: folder that contains of frames
- `soundtrack.ogg / soundtrack.mp3`: custom soundtrack/music. if "isSoundTrackLocal" is false, It will loads. Support `.ogg` and `.mp3` file.
- `live2d.hjson / live2d.json`: Live2D(Recollection Lobby) metadata. You can use `hjson`, that act like as `json` did.

Put these .zip file on:
- Linux: ~/.local/share/Mindustry/live2d/
- Steam: steam/steamapps/common/Mindustry/live2d/
- Windows: %appdata%/Mindustry/live2d/
- MacOS: ~/Library/Application Support/Mindustry/live2d/

For naming of the .zip file, Recommended to use camelCase style naming:

- Yes: `takanashiHoshino.zip`
- No: `Takanashi Hoshino.zip`

The name must match in the metadata, especially on `name` value

## Metadata
```
name: characterName
displayName: Character Name
author: Author
description: Lorem ipsum dolor sit amet
frameSpeed: 1f
isSoundTrackLocal: true
localSoundTrack: fightForJustice
```
- `name`: it will refers on .zip filename, be careful of naming these.
- `displayName`: the name thats displayed on User Interface.
- `author`: the person who made this frame, not the zip file.
- `description`: description of Recollection Lobby (Animated Background)
- `frameSpeed`: Play speed of Recollection Lobby (Animated Background), how fast could it run.
- `isSoundTrackLocal`: boolean that Live2D package use internal mod soundtrack as main menu music.
- `localSoundTrack`:  music name of local mod soundtrack.