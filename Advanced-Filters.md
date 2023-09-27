# Advanced Filters

Advanced filter allows you to specify more advanced criteria than basic name/id filter. 
You can use this to search for player with specific nationality, position, attributes, age etc.

Advanced filters are available for teams and players and you can find it next to the basic filter in players/teams list.

![](https://i.imgur.com/VrnhoUo.png)

# Creating New Advanced Filter

First of all you need to create new list.
To do this click on `Filter` in `Player Advanced Filter` manu bar -> `New List` -> Provide the name you want -> `Confirm`

![](https://i.imgur.com/3UAaygE.gif)

Now you can add new filer to the list by pressing `Add` Button

![](https://i.imgur.com/3qkuz8y.png)

Then search for the attribute you are interested. For example, if you want to find players from `Argentina`, then find `Nationality` filter and pick `Argentina`, then hit `Confirm` Button and close the window

![](https://i.imgur.com/wWdpNXA.gif)

Nationality filter for `Argentina` has been added to the list and also the list of players should be automatically filtered

![](https://i.imgur.com/HNq7TkT.png)

# Multiple Criteria

You can `Add` multiple criteria to single list to find players match all defined filters.
For example:
- From `Spain`
- Above `80 Acceleration`
- Above `85 Sprint Speed`

![](https://i.imgur.com/3JRr97N.png)

# Multiple Lists

Multiple lists allows you to find players matching `List 1` **OR** `List 2` **OR** `List 3` etc.

For example to find players not only from `Spain` but also from `Portugal` and from `Brazil` then you need to create new list for each nationality.

![](https://i.imgur.com/Csxkc4F.gif)

# Finding player regens and pregens

If you don't know what regens and pregens are then check out [this guide](https://www.fifa-infinity.com/fifa-23/regens-and-pregens-a-complete-guide/).

The quickes way to find player regen/pregen is to define filter for:
- Same `Birth Day`
- Same `Birth Month`
- Same `Nationality`
- `PlayerID` >= `280000` (to search only for generated players)

Birth Day & Month can be found on websites like sofifa or [FIFATracker](fifatracker.net)

![](https://i.imgur.com/YNkx8eE.png)

These criteria never change (assuming you didn't edited these).

Also, ofc. add filter:
- `Potential` around 5 or 6 points lower than the original player

to reduce number of results.

For example, if you want to find Messi regen, the filter list should look like this:

![](https://i.imgur.com/vGL7vlq.png)

My Messi regen looks like this:

![](https://i.imgur.com/KJOItFl.png)

# Saving filter list

Filter list can be saved to json file.
To save the list click on `Save` button

![](https://i.imgur.com/QMlNALE.png)

and then select location and file name when you want to save the file.

By default the filters are saved in `C:\FC 24 Live Editor\data\filters`

# Loading filter list

To load filter list click on `Filter` item in menu bar, then `Load` and open the filter list file

![](https://i.imgur.com/vJECosu.gif)