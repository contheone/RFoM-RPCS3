# RFoM RPCS3 Community Build — RPCN 34

## Overview

This is an unofficial RPCS3 community build intended
for Resistance: Fall of Man.

Base RPCS3 revision:
26e37d8c8ca758fc81dda57521ed8f9a68d042fd

Modification:
rpcs3/Emu/NP/rpcn_client.cpp

RPCN_PROTOCOL_VERSION changed from 32 to 34.

## Windows build environment

- Visual Studio Community 2026
- MSVC 14.51.36231
- CMake 4.3.1
- Qt 6.10.3 (msvc2022_64)
- Vulkan SDK 1.4.341.1
- Python 3.14.6

## FFmpeg dependency

FFmpeg submodule revision:
649d9d9353184a17ae78d9df4a6fbbe7456f0428

Matching prebuilt release:
https://github.com/RPCS3/ffmpeg-core/releases/tag/649d9d9

The corresponding FFmpeg source and applicable
licence requirements must be preserved.

## Building

Set the Qt and Vulkan environment variables:

$env:Qt6_ROOT = "D:\Qt\6.10.3\msvc2022_64"
$env:QTDIR = $env:Qt6_ROOT
$env:VULKAN_SDK = "D:\VulkanSDK\1.4.341.1"

Ensure CMake, Git and Visual Studio 2026
build tools are available.

Configure:

cmake --preset msvc -DUSE_SYSTEM_SDL=OFF

Build:

cmake --build --preset msvc-release --parallel 8

## Notes

The original CMake preset has been adjusted to use
the Visual Studio 18 2026 generator.

The build uses bundled SDL3 instead of system SDL3.

The FFmpeg archive may need to be supplied manually
when building from a source archive without Git metadata.

The resulting executable is located at:

build-msvc/bin/rpcs3.exe

## Disclaimer

This is not an official RPCS3 release.
No PS3 firmware or copyrighted game files are included.
