# RuneBox

Download **[RuneBox 1.38.7 for Windows x64](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v1.38.7/RuneBox-1.38.7-Windows-x64.zip)**.

1. Click the **Windows download** above. You do not need GitHub's **Code** button or the **Source code** ZIP.
2. Right-click the downloaded ZIP and choose **Extract All**. Open the extracted **RuneBox** folder.
3. Double-click **RuneBox.cmd** (Windows may show it as **RuneBox**), then choose **Creative** or **Ironman**.

First launch handles setup. Approve the Windows administrator prompt for the offline network lock. A **RuneBox** desktop shortcut is added for next time. No account, Java installation, or command-line steps are needed.

Close the game with **X** to save and stop the local server. **Log out** to return to the character chooser. Keep the extracted folder to preserve your progress; do not play from inside the ZIP.

## Updating an existing installation

**For version 1.38.7 and earlier**, replace the updater once before your next update. This includes fresh installs of 1.38.7. The original updater checks the old repository name and may report `Unexpected patch download location`.

1. Download the **[updated RuneBox updater](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v1.38.7/RuneBox-Updater-Refresh.zip)**.
2. Extract the ZIP into your existing RuneBox folder, beside `Play Offline Game.cmd`. Allow the updater files to be replaced.
3. Run **Update RuneBox.cmd**. Use that same command for future updates.

The updater saves and closes the game, downloads changed files, verifies checksums and keeps both characters and plugin settings. Backups remain under `.offline/update-backups`. If a copy is interrupted, run the updater again before playing.

Only the manually launched updater contacts GitHub. Gameplay remains network-blocked. Updates do not require a GitHub login, Python, Git, or another runtime download.

Java, Node, game cache and dependencies are included. No RuneScape account is required. Gameplay uses localhost only; the dedicated runtimes are blocked from external networks. Both modes start with fresh local saves and plugin settings. Your regular RuneLite is separate.

Creative includes maxed skills, gear/catalogue controls, boss/raid/wave practice, phase checkpoints and optional testing aids. Ironman is a separate progression save. This is a community emulator; content and mechanics can differ from the live game.

The release ZIP includes corresponding application sources at its root and RSProx sources under `SOURCE/rsprox`, plus their licenses. Retain the license notices. This project is not affiliated with Jagex or RuneLite.

Checksums are attached to the release. The private development repository and personal saves/settings are not published here.
