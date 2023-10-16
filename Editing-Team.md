# Table of Contents
- [Make Backups](#make-backups)
- [Editing teams in Squad File](#editing-teams-in-squad-file)
- [Open Team Editor](#open-team-editor)
- [Changing Manager Head Model](#changing-manager-head-model)
- [Changing Formation](#changing-formation)
- [Transfer Bans](#transfer-bans)
- [Editing Standings](#editing-standings)
- [Editing Fixtures](#editing-fixtures)
- [Editing Kits](#editing-kits)
- [Editing Stadium](#editing-stadium)
- [Saving changes](#saving-changes)

The FC Live Editor tool is designed to work in **Manager Career Mode**. 
Some features may not work in player career mode or tournament mode

It **won't work in online game modes like Pro Clubs/Volta/FUT**

# Make Backups

Before you edit anything, you should make a backup of your save. Simply save your career on any other slot. If something will go wrong with your edits you will be able to restore your career at the point before you edited the player at any time.

# Editing teams in Squad File

Yes, you can use this to edit teams in squad file. Edit the team as the described below. 
After teams are edited, in-game go to Customize -> Profiles -> Save Squads

![](https://i.imgur.com/xUWoppP.png)

Now whenever you will want to use this squad in your career, go to Customize -> Profiles -> Load Squads and load your save squad. 

Then when starting new career pick "Use Current Squads"

![](https://i.imgur.com/mcJlsHj.png)

# Open Team Editor

To open team editor:

- Run the FC 24 Live Editor. ([Getting Started Guide](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Getting-Started))
- Press F9 on your keyboard to open the menu
- From `Window` click on `Features`

![](https://i.imgur.com/jInRWOc.png)

- Open `Teams`

![](https://i.imgur.com/iCcAksz.png)

- Wait a moment until the tool load the teams
- Find Team and Click on `Edit` icon to start editing the team

![](https://i.imgur.com/MfreDQX.png)

![](https://i.imgur.com/KsVAhZb.png)

# Changing Manager Head Model

If you want to change headmodel of one of your manager to Messi head model for example you will need his head model ID.
Head Model IDs are the same as the playerids. You can find the IDs in [this Google Spreadsheet](https://bit.ly/EAFC-24-IDS)
So, Messi headmodel is is `158023`.

- When in team editor, click on `Manager` tab

![](https://i.imgur.com/3mEf7zc.png)

- (Only for user team) ManagerID - I set this value to `99999`, but you  can use any id that is unique and ofc. it's not equal to **9999**. **This change will make manager un-editable in game** whenever you will enter "Edit Manager" in-game you will see some generic guy, but during matches everything should work fine as you changed.

- Change Has High Quality Head to `Yes`
- Change Head Class to `Specific`
- Change Head Asset ID to the ID you want. `158023` for Messi in this case
- [Apply Changes](#Saving-changes)

If you want to remove the head model then you need to do the opposite, so:

- (Only for user team) ManagerID - I set this value to `9999`
- Change Has High Quality Head to `No`
- Change Head Class to `Generic`
- Change Head Asset ID to `0` case
- [Apply Changes](#Saving-changes)

![](https://i.imgur.com/xRUzuNl.png)

# Changing Formation

Visit [this page](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Formation-Editor) 

# Transfer Bans

Visit [this page](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Transfer-Bans)

# Editing Standings

Visit [this page](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Editing-Standings)

# Editing Fixtures

Visit [this page](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Editing-Fixtures)

# Editing Kits

Visit [this page](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Editing-Kits)

# Editing Stadium

Visit [this page](https://github.com/xAranaktu/FC-24-Live-Editor/wiki/Editing-Stadium)


# Saving changes

After you edit team you need to save to let the game know that you edited something
This can be done by clicking on `Team` -> `Save` in top left corner of the team editor window

![](https://i.imgur.com/5msj4LV.png)

- Save your career to make the changes permanently.