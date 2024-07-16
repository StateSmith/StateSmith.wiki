There are two main ways to run the StateSmith CLI:

1. Download the pre-built binary for your computer.
    * No need to install anything
    * Doesn't require dotnet SDK
    * Keep reading
2. Install the StateSmith CLI using the dotnet SDK.
    * Recommended if you already have a dotnet SDK (6,7,8) installed.
    * Smallest (28 MB), fastest, and simplest.
    * Instructions [here](https://github.com/StateSmith/StateSmith/blob/main/src/StateSmith.Cli/README.md).

# Standalone Binary Files
If you don't want to install anything, you can download standalone binary files for various platforms: https://github.com/StateSmith/StateSmith/releases

## Platform Testing
NOTE! Only a few of the architectures have been tested as of July 2024.

Please report any tests (success/failure) [here](https://github.com/StateSmith/StateSmith/issues/260).

| arch             | compressed       | uncompressed | notes                     |
| ---------------- | ---------------- | ------------ | ------------------------- |
| win-x64          | ✅               | ✅           | Tested on WIN10/11        |
| linux-x64        | ✅               | ✅           | Tested using WSL2         |
| osx-x64          | ?                | ✅           | Works even for arm64 mac  |
| osx-arm64        | ? (probably not) | ❌           | Try using osx-x64 instead |
| win-x86          | ?                | ✅           | Tested on WIN10/11        |
| win-arm64        | ?                | ?            | Needs testing             |
| linux-musl-x64   | ?                | ?            | Needs testing             |
| linux-musl-arm64 | ?                | ?            | Needs testing             |
| linux-arm        | ?                | ?            | Needs testing             |
| linux-arm64      | ?                | ?            | Needs testing             |


