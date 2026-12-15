# RuneBox

Download **[RuneBox 2.1.2 for Windows x64](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.1.2/RuneBox-2.1.2-Windows-x64.zip)**.

1. Click the **Windows download** above. You do not need GitHub's **Code** button or the **Source code** ZIP.
2. Right-click the downloaded ZIP and choose **Extract All**. Open the extracted **RuneBox** folder.
3. Double-click **Play RuneBox.exe** to start **Creative**. Select **Ironman** in the **Mod Menu** to switch characters.

First launch handles setup. Approve the Windows administrator prompt for the offline network lock. A **RuneBox** desktop shortcut is added for next time. No account, Java installation, or command-line steps are needed.

**Log out** or click **X** to save and close RuneBox. It also saves and closes after 10 minutes without mouse or keyboard activity in the window, even while paused. Save clips you want to keep before leaving the game.

Keep the extracted folder to preserve your progress. Always play from the extracted folder.

## Sharing clips

In Creative, turn on **Toggles → Record clips** before a fight. After a kill or death, choose **Share clip** to review the recording. RuneBox captures its window and game audio when available. It never requests the microphone.

Use **Save MP4** for a local copy. To share, choose **Share on RuneForge**, review any visible chat and audio, then select **Create link** in the [RuneForge viewer](https://runeforge.tools/replay/). Only that last step uploads the video. Anyone with the link can watch for 30 days. You can delete it earlier from the original browser.

## Updating an existing installation

Run **Update RuneBox.cmd** in your existing game folder. The updater saves and closes the game, downloads changed files, verifies checksums and keeps your Creative and Ironman saves and plugin settings. Backups remain under `.offline/update-backups`. If a copy is interrupted, run the updater again before playing.

If your copy came from the old download page, has no updater, or reports `Unexpected patch download location`, download **[the RuneBox updater](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.1.2/RuneBox-Updater.zip)** and extract it into your existing game folder, beside `Play Offline Game.cmd`. Allow the updater files to be replaced, then run **Update RuneBox.cmd**. You only need to replace the old updater once.

Only the manually launched updater contacts GitHub. Gameplay remains network-blocked. Updates do not require a GitHub login, Python, Git, or another runtime download.

Java, Node, game cache and dependencies are included. No RuneScape account is required. Gameplay uses localhost only; the dedicated runtimes are blocked from external networks. Both modes start with fresh local saves and plugin settings. Your regular RuneLite is separate.

Creative includes maxed skills, gear/catalogue controls, boss/raid/wave practice, phase checkpoints and optional testing aids. Ironman is a separate progression save. This is a community emulator; content and mechanics can differ from the live game.

The release ZIP includes corresponding application sources at its root and RSProx sources under `SOURCE/rsprox`, plus their licenses. Retain the license notices. This project is not affiliated with Jagex or RuneLite.

Checksums are attached to the release. The private development repository and personal saves/settings are not published here.
