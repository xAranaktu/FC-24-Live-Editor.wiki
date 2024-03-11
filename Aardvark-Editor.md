# Aardvark Editor

Aardvark database contains key-value pairs from all kind of `.ini` files used by the game.
With Aardvark Editor you can edit the values without editing the `.ini` files itself.

Probably it doesn't have as big impact as I though when I started working on it, but still I decided to release this feature. Maybe some of you will find it useful.

![](https://i.imgur.com/DMQFcoz.png)

# How to access Aardvark Editor

You can find Gameplay Attribulator Editor in `Features` window, between `GP Attribulator` & `Misc Features`

![](https://i.imgur.com/nCjOgpr.png)

# How to edit value

To edit the value:

1. Find key you want to edit
2. Click on button with `Edit` icon

![](https://i.imgur.com/8Ruw8El.png)

3. In `Edit Entry` window change the value
4. Click `Confirm`

![](https://i.imgur.com/LX2oMqA.png)

Your value will stay until you restart the game, or until the game will reload the `.ini` file. Like for example some `.ini` files are loaded when you enter career mode and if your key is in that file being reloaded it will reset your changes.

# LUA

Aardvark Database can be edited with lua scripts with [AardvarkManager](https://github.com/xAranaktu/FC-24-Live-Editor/blob/main/lua/libs/v2/imports/aardvark/aardvark_manager.lua)

Examples:
Set `ENABLE_HAND` to `0`

```
LE.aardvark_manager:SetInt("ENABLE_HAND", 0)
```
