# Kit T. Hunter Head – Ear Physics and Headgear Selector

[Monster Hunter Rise mod on Nexus Mods](https://www.nexusmods.com/monsterhunterrise/mods/4171)

## Code review

The download contains a Python/Tkinter selector, a Guild Cross example ZIP and an optional Blender source file. No compiled selector executable is included. The included mod metadata uses version 0.5.0. This repository contains the review source without the model files.

- KitT-Selector.pyw.in contains the Python logic for 232 headgear model IDs. Two placeholders mark the asset dictionary and the Lua byte string. The downloaded .pyw includes the six preset files as base64-encoded zlib data and the Lua text, so it runs independently of the preset.
- KitT_Ears.lua is the readable Lua template. The selector replaces @ID@ with the chosen three-digit model number. REFramework runs this script to rotate the two ear joints and save the UI toggle in KitT_Ears.json.
- assets.json maps each embedded asset to its Guild Cross preset path and SHA-256. SHA256SUMS.txt identifies this build.

The selector checks Steam's local registry entry and libraryfolders.vdf or accepts a manually selected game folder. Apply writes loose headgear files in natives/STM/player/mod and the ear script in reframework/autorun. It checks for occupied paths, detects known older assets, and tries to roll back failed writes. Remove deletes recognized matching files. Export ZIP writes a user-selected package. The selector does not change the game executable or save files and contains no network requests.

## Verify the download

Run from the repository folder using Python 3.12 with the standard library. Supply the matching unmodified archive. No game, Blender, REFramework or third-party modules are required for verification.

    py -3.12 verify.py "C:/Downloads/KitT-Hunter-Head-Selector-v0.5-Nexus.zip"

The verifier checks file hashes, recreates the embedded data from the preset, compares the Lua code and reconstructs the selector byte for byte in memory. It never executes the downloaded code or installs files. Keep original line endings. Repacking the ZIP changes its hash. A matching hash establishes file identity only.

For gameplay, the optional selector uses Python 3.10+ with Tkinter. The preset works without Python. Ear motion requires REFramework. The Blender file is for editing only.
