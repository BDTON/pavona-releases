# PAVONA downloads

## Signed 1.6.2 previews

Choose a manual download or open TestFlight if you already have an invitation. These are test builds. Back up your work first and use a separate test device or account. Automatic update channels are unchanged.

| Platform | Get the preview | Before you install |
|---|---|---|
| Windows x64 | [Setup](https://github.com/BDTON/pavona-releases/releases/download/windows-preview-v1.6.2-297aca3ae135/PAVONA-1.6.2-Windows-Preview-Setup.exe) · [SHA-256](https://github.com/BDTON/pavona-releases/releases/download/windows-preview-v1.6.2-297aca3ae135/PAVONA-1.6.2-Windows-Preview-Setup.sha256) · [Windows notes](https://github.com/BDTON/pavona-releases/releases/tag/windows-preview-v1.6.2-297aca3ae135) | Use an isolated PC with an NTFS system drive. BEM signed the installer privately. Windows does not trust this certificate by default. If Windows blocks setup, stop and keep your current version. |
| Linux x86-64 | [Installation and recovery guide](https://github.com/BDTON/pavona-releases/releases/download/linux-preview-v1.6.2-536995dae9f1/Linux-1.6.2-install-and-repair.md) · [ZIP](https://github.com/BDTON/pavona-releases/releases/download/linux-preview-v1.6.2-536995dae9f1/PriestAI-1.6.2.zip) · [Signed metadata](https://github.com/BDTON/pavona-releases/releases/download/linux-preview-v1.6.2-536995dae9f1/linux-updates.json) · [Publisher key](https://github.com/BDTON/pavona-releases/releases/download/linux-preview-v1.6.2-536995dae9f1/release-root.json) | Requires GNU libc and CPython 3.12. Follow the guide to verify the ZIP with the [published fingerprints](https://github.com/BDTON/pavona-releases/releases/tag/linux-preview-v1.6.2-536995dae9f1). The ZIP retains the PriestAI filename. Metadata expires January 22, 2027 at 04:22 UTC. |
| Android 8 or later | [APK](https://github.com/BDTON/pavona-releases/releases/download/android-preview-v1.6.2-5b1bd5a0a106/PAVONA-1.6.2-android.apk) · [SHA-256](https://github.com/BDTON/pavona-releases/releases/download/android-preview-v1.6.2-5b1bd5a0a106/PAVONA-1.6.2-android.sha256) · [Android notes](https://github.com/BDTON/pavona-releases/releases/tag/android-preview-v1.6.2-5b1bd5a0a106) | Build 10652 uses the private preview signer. If Android reports a conflict, keep your existing app and data. Android blocks in-place downgrades. |
| Mac | Internal TestFlight | Invited testers on macOS 14 or later can select **PAVONA AI 1.6.2 (10653)**. |
| iPhone and iPad | Internal TestFlight | Invited testers on iOS or iPadOS 17 or later can select **PAVONA AI 1.6.2 (53)**. |

Compare the file’s SHA-256 with the published value before installing. Use the named files above. GitHub’s generated source archives contain this download directory. Leave device protections and certificate settings unchanged. If installation is blocked, [contact support](https://pavona.locker/support/).

**Local models on Windows and Linux.** If Ollama disconnects during a response, check that the answer is complete. Reconnect and retry before relying on it.

## Earlier builds and recovery

[Earlier previews and verification files](https://github.com/BDTON/pavona-releases/releases) remain available. Keep update settings unchanged on your regular installation. [Previous installation notes](https://github.com/BDTON/pavona-releases/blob/057e68d0b46be0aaa2bc285389a0695774dfd933/README.md) cover older builds and isolated updater tests.

[Product information and terms](https://pavona.locker/terms/)
