# webos openttd

## Project Setup

Download the webOS toolchain (`arm-webos-linux-gnueabi_sdk-buildroot-x86_64.tar.gz`) from the
[buildroot-nc4 releases](https://github.com/openlgtv/buildroot-nc4/releases), extract it and run `./relocate-sdk.sh` inside it.
The GitHub Actions workflow uses the `2026.08-webos` release.

```sh
# if you dump it into your opt folder...
export TOOLCHAIN_DIR=/opt/arm-webos-linux-gnueabi_sdk-buildroot

# if youre a masochist using Mac OS X and you dump it elsewhere...
export TOOLCHAIN_DIR=/Volumes/Programming/arm-webos-linux-gnueabi_sdk-buildroot
```

## Building FluidSynth

> Do these in a different folder, outside of the OpenTTD folder.

```sh
git clone --branch v2.6.1 --recurse-submodules https://github.com/FluidSynth/fluidsynth
cd fluidsynth
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=$TOOLCHAIN_DIR/share/buildroot/toolchainfile.cmake -DCMAKE_INSTALL_PREFIX=$TOOLCHAIN_DIR/arm-webos-linux-gnueabi/sysroot/usr
make
make install
```

## Building OpenTTD

```sh
# Build an AMD64 version for your local computer
mkdir build-native
cd build-native
cmake .. -DOPTION_TOOLS_ONLY=ON
make -j
```

```sh
# Build an ARM64 version for your television
# Tips!
#   Adjust CMAKE_TOOLCHAIN_FILE to wherever yours is stored
#   Adjust `-j9` to "around" the number of threads you have
#   Don't run in Visual Studio Code terminal if you have less than 64GB RAM
#   Adjust WSL swap space so you have 64GB of pagable memory space
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=$TOOLCHAIN_DIR/share/buildroot/toolchainfile.cmake -DHOST_BINARY_DIR=../build-native -DCMAKE_BUILD_TYPE=RelWithDebInfo -DWEBOS=ON -DOPTION_PACKAGE_DEPENDENCIES=ON
make -j9
```

## Packaging OpenTTD

Download either...
- `FluidR3_GM.sf2` from the ZIP file on this website: https://member.keymusician.com/Member/FluidR3_GM/index.html
- `TimGM6mb.sf2` from the Debian `timgm6mb-soundfont` repository: https://salsa.debian.org/multimedia-team/timgm6mb-soundfont

Put the file in the `public/` folder.

`package.sh` calls `ares-package` from LG's webOS TV CLI (`npm install -g @webos-tools/cli`).
Don't use the older `@webosose/ares-cli`: it dates every file in the package 1970-01-01,
which the Homebrew Channel's checks reject because TVs can refuse to install such a package.

```sh
./package.sh
# ares-package .
```

### Default settings

`public/openttd.default.cfg` holds the settings a fresh install starts with: fullscreen, GUI scale and volumes,
plus a few that suit a TV, such as opening the on-screen keyboard with a single click and autosaving every 5 minutes.
It doesn't name base sets (see below): OpenTTD shows an error at startup when a set named there isn't installed.
On startup OpenTTD copies it to `.config/openttd/openttd.cfg` in the app folder, but only when that file doesn't exist yet.
Don't ship an `openttd.cfg` in the package itself: installing an update overwrites every file in the package, so the player's settings would be reset.
Settings and saves (`.local/share/openttd/`) are not part of the package, so installing an update leaves them alone; uninstalling the app deletes them.

### When the TV closes the app

The TV can kill the app shortly after closing it or sending it to the background (for example with the Home button),
before OpenTTD shuts down normally. So when the window loses focus or the TV asks the app to quit, the port saves
the settings, and during a game also saves the game to `autosave/exit.sav` (the file OpenTTD's "autosave on exit" uses).
Players find it under Load Game, in the `autosave` folder. The game is saved at most once a minute this way.

### Base graphics, sounds and music

The package doesn't include OpenGFX, OpenSFX or OpenMSX, which keeps it about 19 MB smaller. Players get them in the game instead:

- **Graphics:** on first launch OpenTTD finds no graphics set and offers to download OpenGFX. This needs an internet connection;
  without one, or if the download fails, the game can't start.
- **Sound effects and music:** these aren't part of that offer. Players download OpenSFX and OpenMSX from **Online Content** in the main menu,
  then pick them under **Game Options** (Sound set, Music set). Until then the game has no sound effects or music.

Downloads go to `.local/share/openttd/content_download/` in the app folder, so they survive updates like saves do.

## Releasing

### Version numbers

The package version in `public/appinfo.json` is `<OpenTTD major>.<OpenTTD minor>.<port build>`, for example `15.3.3`:

- The first two numbers are the OpenTTD release the package is built from (`VERSION` in the top-level `CMakeLists.txt`).
  CI fails if they don't match, so a merge of a new OpenTTD release can't go out under the old version.
- The last number counts the port's own releases of that OpenTTD version. Bump it for every release (`15.3.3` → `15.3.4`),
  and start again at `0` for a new OpenTTD release (`16.0.0`).

webOS and the Homebrew Channel only offer an update when the version goes up, so it must never go down.
Never change the app `id` (`com.leondrolio.x.openttd`): a new id installs as a separate app, and the player's saves and settings stay behind in the old one.

### Publishing a release

1. Bump `version` in `public/appinfo.json` and get that change into the `webos` branch.
2. Tag that commit as `webos-<version>` and push the tag:

```sh
git tag webos-16.0.0
git push origin webos-16.0.0
```

The `CI (LG WebOS)` workflow then builds the package and publishes a GitHub release with the `.ipk` and `manifest.json` attached.
The release step fails if the tag doesn't match the version in `appinfo.json`.
`https://github.com/7coil/webos-openttd/releases/latest/download/manifest.json` always points at the newest release;
the Homebrew Channel listing reads it from there. `scripts/manifest.js` takes the repository for the manifest's
`sourceUrl` and `iconUri` from `GITHUB_REPOSITORY`, so a fork's releases link to the fork.

## Debugging OpenTTD

```sh
XDG_RUNTIME_DIR=/tmp/xdg /usr/bin/jailer -t native_devmode -i com.leondrolio.x.openttd -p /media/developer/apps/usr/palm/applications/com.leondrolio.x.openttd /media/developer/apps/usr/palm/applications/com.leondrolio.x.openttd/openttd '{"@system_native_app":true,"nid":"com.leondrolio.x.openttd"}'
```
