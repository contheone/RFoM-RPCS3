# RFoM-RPCS3

Unofficial community builds of [RPCS3](https://github.com/RPCS3/rpcs3) for Resistance: Fall of Man (RFoM). This is not an official RPCS3 project or release. This build is based on v0.0.42-19734 with an updated network protocol to allow users to connect to RPCN.

Builds post v0.0.42-19734 introduced regressions which caused significant graphics and performance issues. A custom build was necessary as official older builds (such as v0.0.42-19734) contained outdated network protocols which meant users could no longer connect to RPCN any longer on those builds.

## Downloads

Open **Releases** on this repository and choose the asset for your operating system. The initial release uses RPCN protocol 34 (upstream base commit `26e37d8c8ca758fc81dda57521ed8f9a68d042fd`). The release tag identifies the community build, not a new upstream RPCS3 version.

| Platform | Asset |
|---|---|
| Windows x64 | `RFoM-RPCS3-RPCN34-Windows-x64.zip` |
| Linux x64 | `RPCS3-RFoM-RPCN34-Linux64.AppImage` |

Corresponding source snapshots for each platform are available as separate release assets. GitHub's automatically generated source downloads are not substitutes for those snapshots.

## Installation

**Windows:** Extract the ZIP into a new folder (not over your existing RPCS3 installation). Launch `rpcs3.exe`. Keep your existing emulator folder and data backed up. Configure the custom emulator separately; do not overwrite or move the original games, firmware, saves or configuration.

**Linux:** Save the AppImage under a new filename/location. Make it executable (`chmod +x RPCS3-RFoM-RPCN34-Linux64.AppImage`) and launch it. A separate AppImage alone does not guarantee separate configuration or save directories. Back up your existing RPCS3 XDG config/cache/data folders first. To isolate the custom build, use dedicated XDG paths:

```sh
mkdir -p "$HOME/rfom-rpcs3-profile"/{config,cache,data}
XDG_CONFIG_HOME="$HOME/rfom-rpcs3-profile/config" \
XDG_CACHE_HOME="$HOME/rfom-rpcs3-profile/cache" \
XDG_DATA_HOME="$HOME/rfom-rpcs3-profile/data" \
./RPCS3-RFoM-RPCN34-Linux64.AppImage
```

Confirm the profile paths in the emulator before importing any data. Steam Deck users can run this from Desktop Mode. Compatibility with a particular Linux distribution is not guaranteed.

## Source and development

`main` is the initial Windows-oriented source branch; `linux` preserves Linux-specific changes. Both are based on the same upstream revision. See `BUILDING-COMMUNITY.md`, `docs/LINUX-BUILD.md` and the upstream build guide (`BUILDING.md`). Dependency submodule revisions from the upstream baseline are retained; the original corresponding source archives remain the reference for the distributed binaries.

## Licensing and attribution

RPCS3 is developed by the RPCS3 contributors; see the upstream project, retained `LICENSE` and individual dependency notices. RFoM-RPCS3 is an independent community modification. This project does not distribute PS3 firmware or game content. Use your own legally obtained games and firmware.
