# Table of Contents
- [Getting Started](#getting-started)
- [Disclaimer](#disclaimer)
- [Safety Measures](#safety-measures)
- [Running the game without EAAC](#running-the-game-without-eaac)
- [Installing FC 24 Live Editor](#installing-FC-24-live-editor)
- [Launching FC 24 Live Editor](#launching-FC-24-live-editor)
- [Launching FC 24 Live Editor with FIFA Mod Manager Mods](#launching-FC-24-live-editor-with-fifa-mod-manager-mods)

# Getting Started
This is a brief walk-through tutorial that illustrates how to run and use FC 24 Live Editor. 

[Video](https://youtu.be/y6Hx526Tnfs) that you can follow if you need to

In case of any problems check [Troubleshooting](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Troubleshooting)

# Disclaimer
This year the game is protected with brand new EA Anticheat. Using the tool may flag your account and EA may ban it later on.
You are using the tool at your own risk.

# Safety Measures

- Turn off game updates, so if EA will update the game you still will be able to use the tool.
- Go offline mode on Steam/EA App/Origin, or turn off your internet if you can

# Running the game without EAAC

Live Editor is using fake `EAAntiCheat.GameServiceLauncher.exe` to run the game without starting the real anticheat. The fake `EAAntiCheat.GameServiceLauncher.exe` will be automatically copied to your game installation dir by the live editor launcher. When you will close Live Editor launcher then it will automatically restore original `EAAntiCheat.GameServiceLauncher.exe`.

# Installing FC 24 Live Editor
To "install" FC 24 Live Editor you need to download [latest version of it](https://www.patreon.com/collection/96422)
Simply click on the link to .zip at the bottom of the post

![](https://i.imgur.com/icbaFkA.png)

__IF YOU RUN IT WITHOUT UNZIPPING IT WILL NOT WORK__

Make sure your antivirus isn't blocking the Live Editor.

Then uznip the file using [Winrar](https://www.rarlab.com/download.htm) or [7zip](https://www.7-zip.org/) or anything other you have on your PC.
**After unziping**/installing your folder with the tool should look like this:

![](https://i.imgur.com/KGFGvzv.png)

# Launching FC 24 Live Editor
1. Run `Launcher.exe`
2. Press `Run Game` or manually run game from Steam/Origin/EA App
3. After the game initialise it will try to connect to EA servers. You need to cancel the connection as the game never will be able to reach the servers with the Live Editor.

![](https://i.imgur.com/vVMi9ye.png)

4. The Live Editor menu should appear withing a few seconds after you enter main menu. To be able to interact with the game press F9 to hide live editor, or go to View -> Hide Live Editor)

![](https://i.imgur.com/dNvLNyP.png)


# Launching FC 24 Live Editor with FIFA Mod Manager Mods

You can use Live Editor with the [FIFA Mod Manager](https://www.fifaeditortool.com/) Mods.
First of all run the game at least once without live editor, but with your mods applied. Do this to make sure that your mods are working fine and are not causing any crashes or other troubles. 
If you are sure that the mods you are using are fine you can try to run the game with live editor and mods.

To run the game with Live Editor and mods:

1. Clear Advanced Launch Option in EA App/Steam

![](https://i.imgur.com/LuOzgcs.png)

2. Run Live Editor Launcher, go to settings and in "Advanced Launch Options" put this: `-dataPath FIFAModData`

![](https://i.imgur.com/YekYZ6m.png)

3. Run the game
4. If you see in Fake EAAC Lanucher that the game starts with `-dataPath FIFAModData` argument then your mods are applied correctly.

![](https://i.imgur.com/miGbSAp.png)

Makre sure there is **only one** `-dataPath FIFAModData`, if the same argument is duplicated then the mods won't work

![](https://i.imgur.com/fRBNKLK.png)
