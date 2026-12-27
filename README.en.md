# Galaxy on Fire: Alliances for Android

[Русский](README.md) · **English**

[Download 0.1.1](https://github.com/joewebkid/GOF-Alliances-Releases/releases/tag/v0.1.1) · [Release notes](releases/0.1.1.en.md) · [Report a problem](https://github.com/joewebkid/GOF-Alliances-Releases/issues)

Unofficial offline build for Android 12 or later on arm64-v8a devices. The 1.15.0 client runs inside [Armbat](https://github.com/dima-xd/armbat). Dynarmic translates the ARMv7 engine to ARM64 at runtime. The server runs locally on your phone. This release has no shared online world.

## Choose a build

| APK | When to use it |
| --- | --- |
| [Compat](https://github.com/joewebkid/GOF-Alliances-Releases/releases/download/v0.1.1/Alliances-0.1.1-ARM64-Compat.apk) | Start here. Includes changes for foldable screens. |
| [Diagnostic](https://github.com/joewebkid/GOF-Alliances-Releases/releases/download/v0.1.1/Alliances-0.1.1-ARM64-Diagnostic.apk) | Same changes plus automatic startup reporting. Try this if Compat fails. |

The APK includes the game data. No manual OBB extraction is needed. Leave room for a second copy of the resources and allow time for first launch.

**Keep the installed ARM64 app when switching builds.** Both variants share the same package and signing key. Install over the previous version. Uninstalling or clearing app data may erase your local save. The separate ARMv7 app has its own progress.

## Troubleshooting

1. On a foldable, try launching separately on the cover and inner displays. Note which one fails.
2. Install Diagnostic and open the game. If it crashes, open it again so Android can report the previous exit reason when available.
3. In Files → Downloads, find the latest `GOFA-011-*.txt` files. Review them before sharing. Reports stay on your device unless you send them.
4. Include your device model, Android version, build and last visible screen. If there is no report, tell us whether installation succeeded and whether the splash screen appeared.

Reports may include the model, Android version, processor, ABI, memory page size, free storage, window dimensions, launch stages, Java method names and process exit codes. Failures during installation or early startup may prevent report creation.

## Credits

This is a fan project. The game belongs to its respective rights holders. [Armbat notices](Armbat-NOTICE.txt) · [Armbat license](Armbat-LICENSE.txt) · [Related GoFA Revival project](https://github.com/Eight8100/GoF-Alliances-Web)
