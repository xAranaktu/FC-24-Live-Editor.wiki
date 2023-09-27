Nowadays quite often the game updates can break the live editor and mods, so it's important to know how to stop the game from updating or rollback when needed in case you don't want to wait for the LE update.

I'll show how to do it only on EA APP. I don't have the game on Steam or Epic, I don't know how to do it on these platforms, so you need to figure it out by yourself. 

In general I don't recommend to buy EA games on other platforms than EA App if you want to mod the game. It just adds unnecessary complexity.

# Video

[![video](https://i.imgur.com/LixG9na.png)](https://www.youtube.com/watch?v=sViTMYFo2p8)

# Disabling Game Updates

To disable the game updates click on the three lines in top left corner of the EA App, then go to settings, download and disable update games automatically option.

![](https://i.imgur.com/hwyTsyH.png)

# Creating backup of the game files

If you want to rollback you need to have copy of the game files from the game version you need. If you don't have the files then it's not possible to rollback as the EA doesn't offer anything to download these files from their servers.

You need to create the backup **BEFORE** you download latest game update.

To copy the game files go to your game install location, then one directory up
(in my case it's `I:\Gry\Origin2`)

![](https://i.imgur.com/KiHBp4F.png)

copy the `FC 24` folder (right click -> copy, right click -> paste)

![](https://i.imgur.com/wySi8pO.png)
![](https://i.imgur.com/Dt3zQTE.png)

then you can rename `FC 24 - Copy` to whatever you want. I usually name the folder after title update.

![](https://i.imgur.com/rJ7VCEN.png)

# How to rollback

1. Run the latest game version without any mods, LE, CT and go to main menu and connect with EA servers and close the game. I do this to make sure the game is activated, so denuvo will allow me to play offline.
2. Go Offline on EA App
3. Rename `FC 24` to `FC 24_LATEST`.
4. Rename `FC 24_TU7` to `FC 24`.
5. Run the game.

# How to restore latest version

*you should still be in offline mode on EA App at this point*

1. Rename `FC 24` to `FC 24_TU7`.
2. Rename `FC 24_LATEST` to `FC 24`.
3. Go Online on EA App
4. Run the game.