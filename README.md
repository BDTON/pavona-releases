# PAVONA downloads

## 1.6.1 previews

Choose the platform you want to test. Back up your work first. The [Linux preview channel](https://github.com/BDTON/pavona-releases/releases/tag/linux-preview-cp312-x86-64) now offers 1.6.1 to compatible installations. Windows and Android previews still use the manual downloads below.

| Platform | Get the preview | Before you install |
|---|---|---|
| Windows x64 | [Setup](https://github.com/BDTON/pavona-releases/releases/download/windows-preview-v1.6.1-2358eda8c713/PAVONA-1.6.1-Windows-Preview-Setup.exe) · [SHA-256](https://github.com/BDTON/pavona-releases/releases/download/windows-preview-v1.6.1-2358eda8c713/PAVONA-1.6.1-Windows-Preview-Setup.sha256) | [Read the Windows notes](https://github.com/BDTON/pavona-releases/releases/tag/windows-preview-v1.6.1-2358eda8c713). Use an isolated test PC with an NTFS system drive. BEM signed this build privately. Windows does not trust the publisher by default. If Setup is blocked, stop and [contact support](https://pavona.locker/support/). |
| Android 8 or later | [Signed APK](https://github.com/BDTON/pavona-releases/releases/download/android-preview-v1.6.1-2de0c75ffb65/PAVONA-1.6.1-android.apk) · [SHA-256](https://github.com/BDTON/pavona-releases/releases/download/android-preview-v1.6.1-2de0c75ffb65/PAVONA-1.6.1-android.sha256) | [Follow the Android instructions](https://github.com/BDTON/pavona-releases/releases/tag/android-preview-v1.6.1-2de0c75ffb65) for a direct installation. Keep your current app and data if Android refuses the update. |
| Linux x86-64 | [Installation and recovery guide](https://github.com/BDTON/pavona-releases/releases/download/linux-preview-v1.6.1-d7f6f03e9ad2/Linux-1.6.1-install-and-repair.md) · [All three files](https://github.com/BDTON/pavona-releases/releases/tag/linux-preview-v1.6.1-d7f6f03e9ad2) | Use GNU libc and CPython 3.12. Download the ZIP, update metadata and publisher key together. The ZIP retains the earlier PriestAI filename. |
| Mac | Internal TestFlight | On macOS 14 or later, open TestFlight and look for **PAVONA AI 1.6.1 (10651)**. |
| iPhone and iPad | Internal TestFlight | Invited internal testers on iOS or iPadOS 17 or later can open TestFlight and install **PAVONA AI 1.6.1 (50)**. This build is for device testing only. |

**Ollama on Windows and Linux.** If the local model disconnects while answering, this preview can show an incomplete reply as finished. Reconnect and retry before relying on the answer.

**Windows updater testing.** The [isolated update package](https://github.com/BDTON/pavona-releases/releases/tag/windows-preview-x86-64-v1.6.1-seq7) is for disposable profiles only. Leave the update URL on regular installations unchanged.

Use the named application files above. GitHub’s generated source archives contain the download directory itself. Compare the file’s SHA-256 with the published value before installing. A matching checksum confirms the file contents. Keep system security and certificate settings unchanged.

[Installation help](https://pavona.locker/releases/) · [All releases and verification files](https://github.com/BDTON/pavona-releases/releases) · [Product information and terms](https://pavona.locker/terms/)
