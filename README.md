[![CI Build](https://github.com/vmangos/core/actions/workflows/ci-build.yaml/badge.svg)](https://github.com/vmangos/core/actions/workflows/ci-build.yaml)


# Progressive Vanilla
Progressive Vanilla focuses on preserving the distinct gameplay and content of each supported patch.

This project is an independent continuation of the Elysium / LightsHope codebases, focused on delivering the most complete and accurate content progression system possible, including support for the patch appropriate game clients.

### Currently supported builds
- 1.12.1.5875+
- 1.11.2.5464
- 1.10.2.5302
- 1.9.4.5086
- 1.8.4.4878
- 1.7.1.4695
- 1.6.1.4544
- 1.5.1.4449
<!--- 1.4.2.4375
- 1.3.1.4297
- 1.2.4.4222-->

### Project guidelines
- Accuracy: The point of an emulator is to recreate the functionality of that which it is emulating as closely as possible. Therefore any custom behaviour should be behind a config option and off by default.
- DB Scripting: Content should be separate from the core itself, so hardcoding scripts should be avoided where possible. When database scripting functionality is insufficient, we simply expand it.
- Full progression: The ultimate goal of this project is to have complete progression starting from patch 1.2 through 1.12. This means every piece of data must be marked with the patch in which it was added or changed to it's current state.
- Tools are great: Content creation should not require programming knowledge. We hope to eventually provide tools that allow for user-friendly editing of database scripts and content, with all data presented in human-readable form.

### Downloads
- [![Development Release](https://github.com/vmangos/core/actions/workflows/development-release.yaml/badge.svg)](https://github.com/vmangos/core/releases/tag/latest) Latest development build (Linux AMD64 and ARM64/AArch64, including Raspberry Pi 4/5 with a 64-bit OS, macOS, and Windows)
- [![Development Database Dump](https://github.com/vmangos/core/actions/workflows/development-db-dump.yaml/badge.svg)](https://github.com/vmangos/core/releases/tag/db_latest) Latest MySQL 5.6 development database snapshot; no updates required

### Build from source (Linux)

The server can be built natively on Ubuntu for Linux AMD64 or ARM64/AArch64. Raspberry Pi 4/5 builds require a 64-bit operating system; a 32-bit OS cannot run the ARM64 binaries. On other Debian-based distributions, use the equivalent MySQL client development package if `libmysqlclient-dev` is unavailable.

Install the build dependencies:

```sh
sudo apt update
sudo apt install -y build-essential cmake libmysqlclient-dev libssl-dev zlib1g-dev
```

From the repository root, configure, compile, and install the server:

```sh
INSTALL_DIR="${INSTALL_DIR:-$PWD/_install}"

cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$INSTALL_DIR" \
  -DBUILD_FOR_HOST_CPU=OFF
cmake --build build --parallel "$(nproc)"
cmake --install build
```

The build tree stays in `build/`; the installed binaries and supporting files go to `INSTALL_DIR`. To choose another target folder, set it before running the commands, for example `export INSTALL_DIR="$HOME/vmangos-target"`.

`BUILD_FOR_HOST_CPU=OFF` avoids `-march=native`, keeping the ARM64 build suitable for both Raspberry Pi 4 and 5 instead of tying it to the CPU used to compile it. The installed executables are `$INSTALL_DIR/bin/mangosd` and `$INSTALL_DIR/bin/realmd`. Building the binaries does not set up the game database or server configuration.

### Useful Links
- [Wiki](https://github.com/vmangos/wiki)
- [Discord](https://discord.gg/x9a2jt7)
- [Script Editor](https://github.com/brotalnia/scripteditor)
- [Script Converter](https://github.com/vmangos/ScriptConverter)
