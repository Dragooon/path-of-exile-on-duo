# For coding agents

You are building Madeira with the Path of Exile 2 changes on the person's Mac and helping them install it on their
iPhone. Follow [SETUP.md](SETUP.md) in order.

- Run each step's check before the next step. If a check fails or a command exits with an error, stop and report the
  command, its exit code and the last 50 lines of output. Don't patch Madeira, Wine, DXMT or FEX to get past a
  failure, and don't switch to other branches or forks.
- The person does anything that needs their Apple ID or Steam account: installing Xcode, signing the IPA with a
  sideloading tool, the JIT pairing, signing in to Steam. Don't ask for their passwords.
- Use the sources in SETUP.md only. The changes are not in Madeira's own releases yet.
- Never change what a game can see about the system it runs on (hiding Wine, spoofing hardware or the OS) and never
  modify the game's files. Madeira's settings and the game's own settings file are fine to change.
- Report what you did at the end: the commit each repository is at (`git submodule status` and
  `git rev-parse HEAD`), whether step 3 ran, the IPA's path and size, and anything you skipped.
