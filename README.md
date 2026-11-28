# Path of Exile 2 on an iPhone with Madeira

Instructions for building [Madeira](https://github.com/willfaust/Madeira) with a set of performance changes made
while tuning Path of Exile 2 on an iPhone Duo, and installing it on your own iPhone. They are written so a coding
agent on your Mac can follow them step by step ([SETUP.md](SETUP.md); agents start at [AGENTS.md](AGENTS.md)).

## Status: forks, with the changes offered upstream

The changes live on `duo-all` branches of four forks. Each one is open as a pull request against Madeira's own
repositories:

- Madeira: [Dragooon/Madeira `duo-all`](https://github.com/Dragooon/Madeira/tree/duo-all), pull request
  [willfaust/Madeira#632](https://github.com/willfaust/Madeira/pull/632)
- Wine: [Dragooon/wine `duo-all`](https://github.com/Dragooon/wine/tree/duo-all), pull request
  [willfaust/wine#79](https://github.com/willfaust/wine/pull/79)
- DXMT: [Dragooon/dxmt `duo-all`](https://github.com/Dragooon/dxmt/tree/duo-all), pull request
  [willfaust/dxmt#58](https://github.com/willfaust/dxmt/pull/58)
- FEX: [Dragooon/FEX `duo-all`](https://github.com/Dragooon/FEX/tree/duo-all), pull request
  [willfaust/FEX#40](https://github.com/willfaust/FEX/pull/40) (Madeira's FEX fork only, not FEX-Emu)

None of them has been merged yet. Once they are, use Madeira's own releases instead of this build. Until then, this
is an unofficial build: problems with it are not Madeira's to answer.

## What the changes do

The pull requests describe each change and its measured effect. In short:

- Direct3D 12: more pipeline building in the background and at the game's create call, a shader cache that survives
  app updates, faster command recording and submission.
- Frame generation: MetalFX frame interpolation between game frames, fed by the motion vectors and depth the game
  already makes for FSR 3.1. Path of Exile 2 runs capped at 30 and is shown at 60.
- FEX: inline copies for MSVC's memcpy/memmove and small leaf functions, cheaper code lookups, a TSO fix.
- Wine: a futex wake fast path, a shell folder cache, a borderless-window snap, loading an ARM64EC dxcompiler.dll in
  place of the game's x64 one.
- Recommended settings for Path of Exile 2, applied the first time Madeira sees the game from Steam, including some of
  the game's own display settings.

Specific to the iPhone Duo: the Blend display mode (made for the Duo's inner screen) and some values in the Path of
Exile 2 list (1152x720, memory sizes for a 12 GB phone, the panel at 120 Hz). On other iPhones the list is a starting
point.

## What to expect

On the iPhone Duo (28 Nov 2026), maps ran at about 21 to 27 game frames a second, each shown twice by frame
generation, and the hideout near the 30 cap. Other devices and maps will differ.

## What you need

- A Mac with Xcode 27 (Madeira's own builds use an Xcode 27 runner), Homebrew, Rust from rustup (Homebrew's `rust`
  package can't build for iOS), and 25 GB or more of free disk. The first build took about an hour in our test.
- An iPhone and an Apple ID to sign the app with; a free one works with weekly re-signing (Madeira's
  [docs/JIT.md](https://github.com/willfaust/Madeira/blob/main/docs/JIT.md)).
- JIT: StikDebug or Madeira's built-in setup (same document).
- A Steam account with Path of Exile 2.

## What has been tested

On 29 Nov 2026 an agent followed [SETUP.md](SETUP.md) steps 1 to 4 in a fresh folder on a Mac (macOS 26.7.3,
Xcode 27.1): the clone landed on the pinned commits, the ARM64EC shader compiler built in 5 minutes, and the app
build produced a 228 MB `Madeira.ipa` in 52 minutes that Madeira's own check validated. One problem turned up
(Homebrew's Rust shadowing rustup's), and SETUP.md now covers it.

Not run from these instructions: signing, installing and the first start (steps 5 and 6). The changes themselves
run on the iPhone Duo from builds made the same way.

## Licence

These instructions are released under CC0. Madeira, Wine, DXMT and FEX keep their own licences.
