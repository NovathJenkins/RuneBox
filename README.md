# RuneBox

**[Download RuneBox for Windows x64](https://github.com/NovathJenkins/RuneBox/releases/latest/download/RuneBox-Setup.exe)**

The 88 KB installer downloads and verifies RuneBox 2.1.2 (1.32 GB). Allow 4 GB of free space. The installer is unsigned, so Windows may show a warning.

**Already playing?** Setup looks for your existing copy. If needed, choose **Browse** and select the folder containing **Play RuneBox.exe**. Choose **Open folder** and run **Update RuneBox.cmd** there to keep your saves, presets and settings. Setup leaves existing folders untouched. Installing in a separate folder starts fresh saves.

**First time?** Run **RuneBox-Setup.exe**, choose **Install RuneBox**, then **Play RuneBox**. Creative opens automatically. You can switch to Ironman in the Mod Menu.

**[Download the portable ZIP instead](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.1.2/RuneBox-2.1.2-Windows-x64.zip)** · Right-click the ZIP, choose **Extract All**, open the RuneBox folder and run **Play RuneBox.exe**.

First launch handles setup. Approve the Windows administrator prompt for the offline network lock. A **RuneBox** desktop shortcut is added for next time. No account, Java installation, or command-line steps are needed.

**Log out** or click **X** to save and close RuneBox. It also saves and closes after 10 minutes without mouse or keyboard activity in the window, even while paused. Save clips you want to keep before leaving the game.

Keep your RuneBox folder. It contains your saves and settings.

## Sharing clips

In Creative, turn on **Toggles → Record clips** before a fight. After a kill or death, choose **Share clip** to review the recording. RuneBox captures its window and game audio when available. It never requests the microphone.

Use **Save MP4** for a local copy. To share, choose **Share on RuneForge**, review any visible chat and audio, then select **Create link** in the [RuneForge viewer](https://runeforge.tools/replay/). Only that last step uploads the video. Anyone with the link can watch for 30 days. You can delete it earlier from the original browser.

## Updating an existing installation

Run **Update RuneBox.cmd** in your existing game folder. The updater saves and closes the game, downloads changed files, verifies checksums and keeps your Creative and Ironman saves and plugin settings. Backups remain under `.offline/update-backups`. If a copy is interrupted, run the updater again before playing.

If your copy came from the old download page, has no updater, or reports `Unexpected patch download location`, download **[the RuneBox updater](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.1.2/RuneBox-Updater.zip)** and extract it into your existing game folder, beside `Play Offline Game.cmd`. Allow the updater files to be replaced, then run **Update RuneBox.cmd**. You only need to replace the old updater once.

The installer and updater contact GitHub for downloads. Gameplay remains network-blocked. Updates do not require a GitHub login, Python, Git, or another runtime download.

Java, Node, game cache and dependencies are included. No RuneScape account is required. Gameplay uses localhost only. The dedicated runtimes are blocked from external networks. Both modes start with fresh local saves and plugin settings. Your regular RuneLite is separate.

Creative includes maxed skills, gear/catalogue controls, boss/raid/wave practice, phase checkpoints and optional testing aids. Ironman is a separate progression save. This is a community emulator. Content and mechanics can differ from the live game.

The release ZIP includes corresponding application sources at its root and RSProx sources under `SOURCE/rsprox`, plus their licenses. Retain the license notices. This project is not affiliated with Jagex or RuneLite.

## Downloads and checksums

[Installer source code](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.1.2/RuneBox-Setup-source.zip) · [All release files](https://github.com/NovathJenkins/RuneBox/releases/tag/runeforge-v2.1.2)

| File | SHA-256 |
| --- | --- |
| Windows installer | `590eb190f392815d42ea379fc2dcd28a9166600f985e29f00fe682d58047b0dd` |
| Installer source | `36c085f725e30eb2d28621bf3dada153e76390bcddbeae83f9c1008f91190d14` |
| Game ZIP | `914efbef2d2dce0a9768e64cf241a455b9fdaabb9a94700ce300934a5ac973ac` |

The private development repository and personal saves/settings are not published here.
