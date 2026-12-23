# RuneBox

Practice Old School RuneScape bosses, raid rooms and waves offline. Start with maxed skills in **Creative**, or build a character on a separate **Ironman** save.

**[Download the RuneBox installer for Windows x64](https://github.com/NovathJenkins/RuneBox/releases/latest/download/RuneBox-Setup.exe)**

[Installation](#installation) · [Update an existing copy](#updating-an-existing-installation) · [Sharing clips](#sharing-clips)

## Features and showcase

Jump straight to a boss phase, bring your own gear and try the same mechanic again. In Yama’s **Donofly** trainer, the lesson pauses to show you where to stand and when to click the boss.

![Yama outlined in gold beside numbered movement tiles, with the Donofly lesson paused and Fight phases open](showcase/yama-tutorial.png)

Pause the fight to step forward one tick at a time. Missed the timing? Rewind **10 ticks** in a supported phase and try that click again.

![RuneBox toolbar while paused, showing Record, +1 tick, Rewind, Play, Home, Reset and Tutorial](showcase/toolbar.png)

**[Full showcase →](SHOWCASE.md)** · [Bosses and waves](SHOWCASE.md#bosses-and-waves) · [Gear setups](SHOWCASE.md#gear-setups) · [Tutorials](SHOWCASE.md#guided-tutorials) · [Controls](SHOWCASE.md#practice-controls) · [Fight results](SHOWCASE.md#fight-results)

## Installation

Run **RuneBox-Setup.exe**, choose an empty local folder and click **Install RuneBox**. The installer downloads and verifies the full game (1.32 GB). Allow 4 GB of free space. This installer is unsigned, so Windows may show a warning. When setup finishes, click **Play RuneBox**. No GitHub account, separate Java installation or command-line steps are needed.

If you already play RuneBox, use **Mod Menu → Check for updates** in Creative or run **Update RuneBox.cmd** in your existing folder. [See update instructions](#updating-an-existing-installation).

For a portable copy, download the **[RuneBox 2.6.9 Windows x64 ZIP](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.6.9/RuneBox-2.6.9-Windows-x64.zip)**. Right-click the ZIP, choose **Extract All**, open the extracted **RuneBox** folder and double-click **Play RuneBox.exe**.

On first launch, approve the Windows administrator prompt for the offline network lock. RuneBox adds a desktop shortcut and starts in **Creative**. Select **Ironman** in the **Mod Menu** to switch characters.

**Log out** or click **X** to save and close RuneBox. It also saves and closes after 10 minutes without mouse or keyboard activity in the window, even while paused. Save clips you want to keep before leaving the game.

Keep your game folder to preserve your progress.

## Sharing clips

Every win shows the victory screen. Recording and **Show Defeat** both start off. Before a fight, click the first icon on the top toolbar to enable recording. A red dot means recording is on. A crossed-out circle means it is off. Turn on **Show Defeat** on page 2 of **Toggles** to review deaths and share recorded losses. **Create clip** uploads the attempt and opens the RuneForge viewer, where you can choose **Copy link**. For long fights, the recorder keeps the most recent footage that fits in 256 MiB, including the end of the fight. A retry discards any unshared video.

The recorder captures the game window, including visible chat, and game audio when available. It never requests your microphone. If your browser asks for local access, allow the [RuneForge viewer](https://runeforge.tools/replay/) to retrieve your selected clip. Pasting the link in Discord can show a video player with a frame from the clip. Anyone with the link can watch for 30 days. You can delete it earlier from the original browser.

## Updating an existing installation

In Creative, open **Mod Menu → Check for updates**. If you already see **Update available**, click it to review the version. **Save and update** ends your current fight and discards any unshared clip. RuneBox saves, closes, verifies the update, installs it and reopens Creative. Choose **Cancel** to keep playing.

On earlier versions, or to retry an interrupted installation, run **Update RuneBox.cmd** in your existing game folder before playing. Both methods keep your Creative and Ironman saves and plugin settings. Backups remain under `.offline/update-backups`.

If your copy came from the old download page, has no updater, or reports `Unexpected patch download location`, download **[the RuneBox updater](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.6.9/RuneBox-Updater.zip)** and extract it into your existing game folder, beside `Play Offline Game.cmd`. Allow the updater files to be replaced, then run **Update RuneBox.cmd**. You only need to replace the old updater once.

The launcher checks GitHub once per Creative session and shows a chat message if a newer version is available. The installer and updater contact GitHub for downloads. Gameplay remains network-blocked. Updates do not require a GitHub login, Python, Git, or another runtime download.

Java, Node, game cache and dependencies are included. No RuneScape account is required. Gameplay uses localhost only. The dedicated runtimes are blocked from external networks. Both modes start with fresh local saves and plugin settings. Your regular RuneLite is separate.

Creative includes maxed skills, gear/catalogue controls, boss/raid/wave practice, phase checkpoints and optional testing aids. Ironman is a separate progression save. This is a community emulator. Content and mechanics can differ from the live game.

The release ZIP includes corresponding application sources at its root and RSProx sources under `SOURCE/rsprox`, plus their licenses. [Installer source code](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.6.9/RuneBox-Setup-source.zip) is available separately. Retain the license notices. This project is not affiliated with Jagex or RuneLite.

[SHA-256 checksums](https://github.com/NovathJenkins/RuneBox/releases/download/runeforge-v2.6.9/SHA256SUMS.txt) cover all downloads. The private development repository and personal saves/settings are not published here.
