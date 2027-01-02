# rdScreenshot

[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/rdworks)

Take screenshots, sorted into a folder for each game.

Part of [rd | works](https://rd-works.github.io). No ads, no accounts, no tracking. Built with AI, tested by me.

![Pressing Pause, the preview that appears, and the folders the pictures are sorted into](assets/demo.gif)

## Download

1. Download the `rdScreenshot-...-win-x64.zip` file from the [latest release](https://github.com/rdum89/rdScreenshot/releases/latest). It is under **Assets**.
2. Right-click the downloaded zip and choose **Extract All**.
3. Open the extracted folder and double-click `rdScreenshot.exe`.

It works on Windows 10 and 11.

**If Windows shows a warning:** Windows may say "Windows protected your PC" the first time you open it. That's because I don't have a paid signing certificate, which tells Windows who made an app. Signing costs money, so tips on [Ko-fi](https://ko-fi.com/rdworks) can go towards it. Choose **More info**, then **Run anyway**. If Smart App Control is on, Windows may block it without offering that choice.

**To check your download is the real file first,** open PowerShell in its folder and run `Get-FileHash .\rdScreenshot-*.zip`. The result should match the `sha256` code next to the file on the [release page](https://github.com/rdum89/rdScreenshot/releases/latest).

## What it does

- **One key:** press **Pause** and the picture is saved.
- **Sorted by game:** each game gets its own folder.
- **Quick to open:** a small preview appears at the bottom right. Click it to open the picture. It works for Windows snips (**Print Screen**) too, unless Windows already shows its own. If a game is full screen on your main screen, the preview waits until you leave the game.
- **HDR-aware:** pictures from HDR screens are converted to look right on normal screens.
- **Private:** no account and no network features. Your pictures stay on your PC unless you share them.

### Compared with Windows

Xbox Game Bar saves its screenshots in one Captures folder. rdScreenshot gives each game its own folder.

**Light on your PC:** in a test on one Windows 11 PC, it used about 9 seconds of processor time in 11 hours.

## Using it

Press **Pause/Break** to take a screenshot. It saves to `Pictures\Screenshots`.

**No window opens.** The app runs in the background with a camera icon near the clock. The icon may be behind the **^** arrow.

A screenshot includes everything on that screen, so close private chats first.

## Good to know

- **No Pause key?** Right-click the camera icon and choose **Open config.ini**. Change `Hotkey=Pause` to `Hotkey=F12`, save, then exit the app and start it again.
- **Don't want the preview?** Set `ShowNotification=Off` in the same file. `Snips` or `Pause` shows it for just one kind.
- **To quit:** right-click the camera icon and choose **Exit**. If you can't see the icon, end **rdScreenshot** in Task Manager.
- **To update:** quit the app, then download and extract the new version. To keep your settings, copy `config.ini` from your old folder into the new one.
- **Games run as administrator** may not respond to the Pause key.

rdScreenshot used to be called PauseScreenshot. It is the same app with a new name.

### Uninstall

Quit the app and delete its folder. Your pictures are kept.

## Support

rdScreenshot is free. If it's been useful, you can [support it on Ko-fi](https://ko-fi.com/rdworks). It's completely optional.

## Technical details

Settings are in `config.ini`, in the app's folder. There is more help in `START HERE.txt` and `README.md` inside the download.
