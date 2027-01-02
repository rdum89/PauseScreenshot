# PauseScreenshot

A small Windows 10/11 app that saves a screenshot into a folder for each game when you press **Pause/Break**.

![Pressing Pause, the preview that appears, and the folders the pictures are sorted into](assets/demo.gif)

**[Download the latest version](https://github.com/rdum89/PauseScreenshot/releases/latest)**

## What it does

- **One key:** press **Pause** and the picture is saved.
- **Sorted by game:** each game gets its own folder.
- **Quick to open:** a small preview appears at the bottom right. Click it to open the picture. It works for Windows snips (**Print Screen**) too, unless Windows already shows its own. If a game is full screen on your main screen, the preview waits until you leave the game.
- **HDR-aware:** pictures from HDR screens are converted to look right on normal screens.
- **Private:** no account and no network features. Your pictures stay on your PC unless you share them.

## Compared with Windows

Xbox Game Bar saves its screenshots in one Captures folder. PauseScreenshot gives each game its own folder. Snipping Tool is better if you want to select part of the screen or draw on a picture, and it has an HDR option too. The NVIDIA App also groups captures by game.

**Light on your PC:** in a test on one Windows 11 PC, it used about 9 seconds of processor time in 11 hours.

## How to install

1. Under **Assets** on the download page, click the `PauseScreenshot-...-win-x64.zip` file to download it.
2. Right-click the downloaded zip and choose **Extract All**.
3. Open the extracted folder and double-click `PauseScreenshot.exe`.
4. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. This appears because the app isn't code-signed.
5. Press **Pause/Break** to take a screenshot. It saves to `Pictures\Screenshots`.

**No window opens.** The app runs in the background with a camera icon near the clock. The icon may be behind the **^** arrow.

A screenshot includes everything on that screen, so close private chats first.

## Good to know

- **No Pause key?** Right-click the camera icon and choose **Open config.ini**. Change `Hotkey=Pause` to `Hotkey=F12`, save, then exit the app and start it again.
- **Don't want the preview?** Set `ShowNotification=Off` in the same file. `Snips` or `Pause` shows it for just one kind.
- **To quit:** right-click the camera icon and choose **Exit**. If you can't see the icon, end **PauseScreenshot** in Task Manager.
- **To update:** quit the app, then download and extract the new version.
- **To uninstall:** quit the app and delete its folder. Your pictures are kept.
- **Games run as administrator** may not respond to the Pause key.

There is more help in `START HERE.txt` and `README.md` inside the download.

## Support

Enjoying the app? You can [support me on Ko-fi](https://ko-fi.com/rdum89). Totally optional!
