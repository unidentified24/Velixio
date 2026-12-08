# Velixio

<img src="app/src/main/res/drawable-nodpi/velixio_logo.webp" width="96" alt="Velixio logo" />

An Android streaming app with artwork-led discovery, a fullscreen player and a library you can take with you.

## Version 2.0.0

Pair a desktop or TV browser from the player. The receiver includes picture sizing, fullscreen controls, HLS quality selection and reconnection at the last playback position. See [casting compatibility](docs/CASTING.md) for receiver requirements.

## Downloads
[Download APKs from GitHub Releases](https://github.com/unidentified24/Velixio/releases).

GitHub Releases retains available Android APKs.

## Features
- Browse films, series, animation and shorts, with search across configured catalogs.
- Discover rotating featured picks and rating- and release-year-based collections.
- Save titles to My list and resume from Continue watching.
- Watch with quality, source, caption and picture-size controls, episode autoplay and picture-in-picture.
- Choose from ten themes, including Amethyst, Forest, Rosewood and Glacier, with comfortable or compact poster layouts.
- Use Viewing Overview to review profile watch time and jump back to recent episodes.
- Export and restore saved titles, viewing history and preferences using `.velixiodata` backups.
- Manage appearance, playback and data through dedicated Settings pages.
- Download eligible streams and play completed copies offline; see [offline downloads and compatibility](docs/OFFLINE.md).

- Check for updates automatically and download verified packages inside the app. Android confirms installation.
- Schedule daily backups to a folder you choose, retaining seven copies.

## Build
Use JDK 17, Android SDK 35 and Gradle 8.9:

```sh
./gradlew :app:assembleDebug
```

On Windows, run `.\gradlew.bat :app:assembleDebug` from PowerShell in the repository root. For the verification commands below, use `.\gradlew.bat` in place of `./gradlew`.

The source builds without service credentials. Live streaming requires local connection profiles in `private/assets/` and runtime libraries in `private/engines/jniLibs/`. These directories are ignored by Git. See the [connection contract](docs/BACKEND.md) for configuration and packaging requirements.

## Verification
```sh
./gradlew :app:lintDebug :app:testDebugUnitTest
./gradlew :app:connectedDebugAndroidTest
node tests/browser-receiver.test.cjs
```

See [verification](docs/VERIFICATION.md) for current results and device checks. The Android workflow can be run manually from GitHub Actions.

## Documentation
- [Interface behavior](docs/UX-REVIEW.md)
- [Updates and automatic backups](docs/UPDATES-AND-BACKUPS.md)
- [Data backups](docs/VELIXIO-DATA.md)
- [Security](docs/SECURITY.md)
- [Release checklist](docs/ROADMAP.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## License and Attribution

Velixio is an open-source Android application developed by [unidentified24](https://github.com/unidentified24).

Copyright © 2026 unidentified24.

Licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.

You may fork, modify, and redistribute Velixio under the terms of GPL v3.

When redistributing Velixio, you must preserve applicable copyright and license notices. Modified versions must also identify their changes as required by GPL v3.

Do not falsely claim authorship of the original Velixio source code.

Original project: https://github.com/unidentified24/Velixio
