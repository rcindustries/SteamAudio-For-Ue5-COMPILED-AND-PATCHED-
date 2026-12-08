# Steam Audio for Unreal Engine 5.6 (Unofficial Community Build)

This repository provides an unofficial, community-compiled build of **Valve's Steam Audio** plugin for **Unreal Engine 5.6 (Windows 64-bit)**.

## Disclaimer & Trademarks
- **Not affiliated with Valve:** This is an unofficial community build and is not affiliated with, endorsed, sponsored, or supported by Valve Corporation or Epic Games.
- **Trademarks:** "Steam" and "Steam Audio" are trademarks or registered trademarks of Valve Corporation in the United States and/or other countries. "Unreal" and "Unreal Engine" are trademarks or registered trademarks of Epic Games, Inc.

## Modifications Made (Apache 2.0 Compliance)
In accordance with Section 4(b) of the Apache License 2.0, the following source files were modified solely to restore header compatibility with Unreal Engine 5.6:
- `Source/SteamAudio/Private/SteamAudioSerializedObject.cpp`: Added `#include "Misc/PackageName.h"`
- `Source/SteamAudio/Private/SteamAudioManager.cpp`: Added `#include "Engine/Engine.h"`
- `Source/SteamAudio/Private/SteamAudioReverb.cpp`: Added `#include "Engine/Engine.h"`
- `Source/SteamAudio/Private/SteamAudioStaticMeshActor.cpp`: Added `#include "Engine/Engine.h"`

## License
Steam Audio is Copyright © Valve Corporation.
Licensed under the **Apache License, Version 2.0**. See the included `LICENSE` file for full details.
