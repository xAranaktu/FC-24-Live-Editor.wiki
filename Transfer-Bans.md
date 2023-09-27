This is simply "Disable transfer window" feature that was very ofter requested on steroids. :)

![](https://i.imgur.com/sgEKFOM.png)

Most important things you need to know:
- Works only in career mode.
- Works only when you are playing with the Live Editor.
- Banned team won't be able to buy/loan-in players, but will be able to sell and do loans out.


# How to ban team

- Open Team Editor as mentioned in [Editing Team](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Editing-Team#open-team-editor)

- From menu bar click on `Team` -> `Transfer Ban`.

![](https://i.imgur.com/B50yTkQ.png)

- Fill the inputs as you wish

![](https://i.imgur.com/FW1pROm.png)


- Click "Apply Ban(s)" button

If you want to ban all teams in given league or just simply all teams in the game then tick corresponding checkbox.

# How to unban team

If the given team is already banned then the tool should show you different window after you click on the "Transfer Ban" button

![](https://i.imgur.com/q5s91hT.png)

So, to unban team/league/everyone click on corresponding button.

# LUA Functions

- You can programatically control transfer bans system with following functions:
    - [AddTransferBan](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/LUA-API#AddTransferBan)
    - [RemoveTransferBan](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/LUA-API#RemoveTransferBan)
    - [IsTeamTransferBanned](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/LUA-API#IsTeamTransferBanned)

# FAQ

* __How can I ban the team forever?__
    - Ban the team until year 2100 or something like that.

* __Where the info about transfer bans is stored?__
    - The file is called `transfer_bans.json` and it's stored in YOUR_GAME_INSTALATION_DIR -> `LiveEditorMods\CareerData\YOUR_SAVE_UID`
    (In Live Editor v24.1.2.4  the `transfer_bans.json` is stored in `C:\FC 24 Live Editor\mods\CareerData\YOUR_SAVE_UID`)
