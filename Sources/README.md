# Minecraft iOS Restorations · Restoration source

Choose a version to see the existing IPA or use the ZIP link to download the restoration code. Each ZIP includes build notes, a license, attribution and checksums. Some projects require a matching original IPA or an earlier installer.

| Release | Restoration source | Build notes |
| --- | --- | --- |
| [Minecraft PE 1.0.0](https://github.com/beton69420/Minecraft-iOS-Restorations/releases/tag/mcpe-1.0.0) | [Download ZIP](https://github.com/beton69420/Minecraft-iOS-Restorations/raw/refs/heads/main/Sources/Source-MCPE-1.0.0.zip) | Compatibility scripts for 1.0.0.18. |
| [Minecraft Ultra 1.16.221](https://github.com/beton69420/Minecraft-iOS-Restorations/releases/tag/mcpe-1.16.221) | [Download ZIP](https://github.com/beton69420/Minecraft-iOS-Restorations/raw/refs/heads/main/Sources/Source-Minecraft-Ultra-1.16.221-Partial.zip) | Partial recovery of the public SignIn Diagnostics build. Includes reconstructed patches and tests. Cannot rebuild the full IPA. |
| [Minecraft PE Lite 0.2.1 alpha](https://github.com/beton69420/Minecraft-iOS-Restorations/releases/tag/mcpe-lite-v0.2.1) | [Download ZIP](https://github.com/beton69420/Minecraft-iOS-Restorations/raw/refs/heads/main/Sources/Source-MCPE-Lite-0.2.1-Controls.zip) | Build 3 controls code before the final name and bundle ID change. |

## Verifying a download

Run `shasum -a 256 filename.zip` and compare the result with its line in [SHA256SUMS](SHA256SUMS). After extracting the ZIP, run `shasum -a 256 -c SHA256SUMS` inside the extracted folder.

## Credit

The author’s original restoration code is licensed under [Apache 2.0](../LICENSE). Include a copy of that license, retain the applicable credit in [NOTICE](../NOTICE) and each package, and mark changed files when you distribute modifications. Third-party components keep their own licenses. The original games and their content are excluded.
