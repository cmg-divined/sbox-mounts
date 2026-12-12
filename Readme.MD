# s&box Mounts

A community-maintained list of known s&box mounts and related projects, along with what each one currently supports.

## Usage Note

For a mount to work in sandbox mode, the mount must be compiled and dropped into the `mount/` folder, along with any shaders that come with it in their corresponding folders.

## Support Matrix

| Mount | Models | Textures | Materials | Skeleton | Sounds | Animations | Repository |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| Garry's Mod | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | [GitHub](https://github.com/cmg-divined/gmod-mount) |
| Half-Life 2 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | [GitHub](https://github.com/Asphaltian/sbox-public/tree/source-mount) |
| Skyrim | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | [GitHub](https://github.com/cmg-divined/skyrim-sbox-mount) |
| The Sims 4 | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | [Github](https://github.com/IdentityGames/sbox-ts4m) |
| Carmageddon 2 | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | [GitHub](https://github.com/LiamDobbelaere/c2mount-sb-releases) |

## Mount Notes
- You are allowed to make pull requests on the main sbox repo to have your mount added into the game officially so keep that in mind.
- s&box already includes native mounts for GoldSrc games, NS2, and Quake.
- Half-Life 2 credits to Asphaltian. This mount is actually located in the native s&box folder since this is a fork.
- The Sims 4: Extra's in json .txt files: OBJK (Object Catalog)
- Carmageddon 2: also a playable game (races, AI, damage, multiplayer) on top of the content mount. Peds animate in the mount's own code rather than as model sequences. Install from the releases zip; needs Carmageddon 2 on Steam.

## Supported Types

- Models
- Textures
- Materials
- Skeleton
- Sounds
- Animations

## Emulators

| Project | Platform | Repository | Notes |
| --- | --- | --- | --- |
| sGBA | Game Boy Advance | [Asphaltian/sgba](https://github.com/Asphaltian/sgba) | Game Boy Advance emulator for s&box. |

## Contributing

Please create a pull request if you would like a mount added. When adding a mount, include the repository link and mark support for each currently tracked type:

- Models
- Textures
- Materials
- Skeleton
- Sounds
- Animations
