Attempt Sync 1.5.0 targets Geometry Dash 2.2091. The same `local.attempt_sync.geode` download includes Windows x64, macOS Intel and Apple Silicon, and iOS/iPadOS arm64.

- Install Geode 6.1.0 or later in the 6.x series and [Attempt Playback 1.6.0-beta.11](https://github.com/manshoety/AttemptPlaybackMod/releases/tag/v1.6.0-beta.11). Attempt Sync also accepts Attempt Playback 1.6.0-beta.1 through beta.10 and stable 1.6.0.
- Recordings over 64 MiB now upload in parts, up to 256 MiB per level. Update every device that needs to download these recordings.
- On Windows and Mac, place the package in `geode/mods` and restart the game.
- On iPhone and iPad, close GD and import the package from Files through the Geode Launcher. For SideStore/JIT-less, keep the exact filename and tap **Settings → Force Resign** in the launcher before starting the game.

GitHub Actions builds all three platforms, runs the APX tests, and verifies the packaged iOS code signature. In-game sync still needs device testing.
