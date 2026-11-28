# Setup: build Madeira with the Path of Exile 2 changes and install it

Run these steps on a Mac, in order. Each step says what to check before going on. Steps marked **not run yet**
have not been run from these instructions on a clean Mac; the commands come from Madeira's own build scripts.

Pinned commits (28 Nov 2026):

- Madeira `duo-all` tip `68d7f7b8`
- its submodules: wine `8a404df8193`, dxmt `b6fa5344`, FEX `e948dd11a` (the tips of the forks' `duo-all` branches),
  madeira-dock `67780ba9` (Madeira's own)

A newer `duo-all` tip is fine; the pins then move with it.

## 1. Check the Mac

```sh
sw_vers -productVersion        # macOS
xcodebuild -version            # Xcode 27 is what Madeira's own builds use
xcode-select -p                # must point at that Xcode, not only the command-line tools
brew --version                 # Homebrew; tools/build-ipa.sh installs the rest with it
rustup --version               # Rust, for the in-app pairing library
python3 --version
df -h .                        # tens of GB free; 10 GB was too little in one build
```

Then add the iOS target for Rust:

```sh
rustup target add aarch64-apple-ios
```

If Xcode is missing or `xcode-select` points elsewhere, stop and ask the person. Installing Xcode needs their
Apple ID.

## 2. Get the sources

Clone the Madeira fork, then point three submodules at the forks before the first update. Madeira's `.gitmodules`
names its own repositories, which do not have these commits.

```sh
git clone --depth 1 --branch duo-all https://github.com/Dragooon/Madeira.git
cd Madeira
git submodule init
git config submodule.wine.url https://github.com/Dragooon/wine.git
git config submodule.dxmt.url https://github.com/Dragooon/dxmt.git
git config submodule.FEX.url  https://github.com/Dragooon/FEX.git
git submodule update --recursive --depth 1
```

On 28 Nov 2026 this took 48 s and 1.1 GB (checked on Linux; the commands are the same on a Mac). Without the
`--depth 1` options you get the full histories, which are much larger. If a later build step fails because it wants
git history, run `git fetch --unshallow` in that repository.

Check:

```sh
git submodule status        # wine 8a404df8193..., dxmt b6fa5344..., FEX e948dd11a..., no leading "-" or "+"
```

`git submodule update --init` (which `tools/build-ipa.sh` runs again) keeps these URLs. `git submodule sync` would
put Madeira's URLs back; don't run it.

## 3. Optional: the native shader compiler (ARM64EC dxcompiler.dll) (not run yet)

Path of Exile 2 compiles shaders at run time with Microsoft's x64 dxcompiler.dll, which then runs under emulation.
This step builds the same compiler release (1.8.2407) as ARM64EC so it runs natively. Without it everything else
works, and the Path of Exile 2 list leaves out its two DXC lines.

Do it before step 4, so the build packages the DLL. The script needs ninja, the pinned llvm-mingw toolchain and
CMake 3.x (DXC's CMake files are rejected by CMake 4, which is what Homebrew installs):

```sh
brew install ninja
./tools/build/setup-llvm-mingw.sh          # downloads and checks the toolchain step 4 uses too
python3 -m venv ../cmake3 && ../cmake3/bin/pip install 'cmake<4'
CMAKE="$PWD/../cmake3/bin/cmake" bash build/dxc-arm64ec/build.sh
cp build/dxc-arm64ec/out/dxcompiler.dll app/Madeira/arm64ec-windows/dxcompiler.dll
```

The script clones DXC v1.8.2407 with its submodules into `build/dxc-arm64ec/work` and prints the DLL's size and
hash at the end.

## 4. Build the app (not run yet from these instructions)

```sh
./tools/build-ipa.sh
```

This installs Homebrew packages, downloads and checks the pinned llvm-mingw, builds Wine, FEX, DXMT, the D3D12
runtime and the rest, and packages `dist/Madeira.ipa`. Madeira's `BUILDING.md` says the first run takes several
hours; later runs take minutes. `JOBS=<n>` sets the parallelism.

Check:

```sh
ls -l dist/Madeira.ipa
python3 tools/build/runtime-components.py ipa dist/Madeira.ipa
```

If a step fails, stop and report the failing command and the last 50 lines of its output. Don't edit Madeira's
build scripts to get past it.

## 5. Install on the iPhone

The IPA is ad-hoc signed so a sideloading tool can sign it with the person's Apple ID. Madeira's README lists
SideStore, AltStore, Sideloadly and Plume. Signing in with an Apple ID is the person's step, not the agent's.

- A free Apple ID works; the app then needs re-signing every 7 days.
- Madeira asks for the increased memory limit and extended virtual addressing entitlements. Keep them when signing.
  Madeira's [docs/JIT.md](https://github.com/willfaust/Madeira/blob/main/docs/JIT.md) covers signing and refreshing.
- Reinstalling keeps the app's Documents folder: games, settings and madeira.cfg stay.

## 6. First start

1. Open Madeira and set up JIT (StikDebug, or the built-in setup), as in docs/JIT.md.
2. In Settings, check that JIT and Memory+ both show a green check.
3. Sign in to Steam from the library and install Path of Exile 2.
4. Start the game once. The first time Madeira sees Path of Exile 2 from Steam with no config of its own, it applies
   the recommended list: frame generation (30 shown as 60 on a 120 Hz panel), 1152x720, MetalFX 2x, the D3D12, FEX
   and memory settings.
5. Quit and start it again. At this second start Madeira writes the list's display settings into the game's own
   poe2_production_Config.ini (FSR Balanced, the 30 fps limit, low shadows and the rest), because the game creates
   that file the first time it runs.

Game details ▸ Reset to Recommended brings the list back after changes, game settings included.

## 7. When the pull requests merge

Switch to Madeira's own release once it has these changes. The pull requests are linked in [README.md](README.md).
