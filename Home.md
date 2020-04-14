This wiki is only here for nostalgic reasons as Adjustable Containers are now a part of Mudlet :smile: 
To get to the newest informations to Adjustable Containers check this link here: https://wiki.mudlet.org/w/Manual:Geyser#Adjustable.Container
# What are Adjustable Containers?
Adjustable Containers are a new "GeyserClass" which can act as a container for Geyser elements with some more adjustable features.
Adjustable means that they can: minimize, load/save, move, adjust size with your mouse, attach to borders...
A short video introduction: https://youtu.be/GT2ScizuM48
# How do I start?
Adjustable containers are created like any other Geyser Object. You create a new one by using for example:
```lua
testCon = testCon or Adjustable.Container:new({name="testContainer"})
```
This will create a new Adjustable Container with the name testContainer (important for saving) put in the variable testCon (important for later use of functions)

Now it's possible to use this Adjustable.Container the same way as any other Geyser.Container could be used.
For example let's put a new Geyser.Label in this test container.
```lua
testLabel = Geyser.Label:new({x=0, y=0, height="100%", width="100%", color="green"},testCon)
```
This puts a new green colored Label in testCon.

![Label in Adjustable Container](https://user-images.githubusercontent.com/60551052/75558216-c607de80-5a41-11ea-953a-7109d6a8935d.png)

# Key Functions
Key Functions (if your container name is testCon) are:

**testCon:save()** --Saves position/size and other variables of your container in your Mudlet Profile Dir/ Adjcontainer

**testCon:load()** -- Restores/Loads the before saved settings

**testCon:attachToBorder("right")** -- attaches your container (adjusts the mudlet main window border) attach is only possible if the container is at the border. Possible borders are top,left,bottom,right

**testCon:detach()** -- resets the mudlet main window border which was changed by your container.

**testCon:lockContainer(lockStyle)** -- lock means that your container is no longer moveable/resizable by mouse. You can also choose different lockStyles which changes the border or container style. if no lockStyle is added "standard" style will be used

**testCon:unlockContainer()** -- unlocks the container what means that the container is moveable/resizable by mouse again

**testCon:minimize()** -- hides everything beside the title

**testCon:restore()** -- restores the full size of the container after minimizing it

**testCon:setAbsolute(boolean size_as_absolute, boolean position_as_absolute)** -- set your container to absolute values (standard settings are set to percentages)

**testCon:setPercent (boolean size_as_percent, boolean position_as_percent)** -- set your container to values as percentages (only needed if container was set to have absolute values)

**testCon:setPadding(10)** -- changes how far the the container is positioned from the border of the container (standard value is 10) also depends on your lockStyle

**testCon:setTitle("Title")** -- changes the containers title
```lua
testCon:setTitle("Test") -- title "Test" is standard green
testCon:setTitle("Test","red") -- tilte "Test" is red
testCon:setTitle() --resets standard title
```
# Additional Functions
**Adjustable.Container.saveAll()** Saves all your Adjustable Containers at once

**Adjustable.Container.loadAll()** Loads all the settings from your Adjustable Containers at once

**Adjustable.Container:showAll()** Shows all your adjustable containers at ones

**Adjustable.Container:doAll(myfunc)** Creates a function which will affect all your adjustable containers for example: 
```lua
Adjustable.Container:doAll(function(self) self:hide() end) -- hides all your adjustable containers
```

# Right-Click Menu
Your Adjustable Container also has integrated a right-click Menu with the main key functions for easier usability.

![rightclickmenu](https://user-images.githubusercontent.com/60551052/75559899-93131a00-5a44-11ea-814a-61fef3bf1ee3.png)

The right-click menu also automatically shows you the possible attach position (by clicking on Attach to:) and possible lockStyles (by clicking on Lockstyle, integrated are 4)
# Create a Custom Menu with Custom Items
To create a new menu element in your right click menu called "Custom" and add an item to it use:
```lua
testcontainer:newCustomItem(name, func)
-- for example
testcontainer:newCustomItem("Hello world", function(self) echo("Hello world\n") self:flash() end)
-- this will write "Hello world" to the main console and flashes your container.
```
The new Custom Item will be visible in your right click menu.

# Add new LockStyles
For more advanced user it's possible to add new Lockstyles by:
```lua
testcontainer:newLockStyle(name, func)
-- for example
testcontainer:newLockStyle("NewLockStyle", function(self) self.Inside:move(40, 40) self.Inside:resize(-40,-40) self:setTitle("") end)
```
The new Lockstyle will be visible in the right click menu.

# Summary of all functions
These functions are in addition to the standard Geyser.Container functions.
```lua
testCon = Adjustable.Container:new()

testCon:setTitle(text, color) -- give your adjustable container a new title

testCon:lockContainer(lockStyle) -- lock your adjustable container. integrated lockStyles are "standard", "border", "full" and "light"

testCon:unlockContainer() -- unlock your previous locked container

testCon:setPadding(padding) -- set the padding of your container

testCon:attachToBorder(border) -- attach to the given border: "top", "bottom", "right", "left"

testCon:detach()  -- detach your container

testCon:minimize() -- minimize your container

testCon:restore() -- restore your previous minimized container

testCon:save() -- save your container settings

testCon:load() -- load your container settings

testCon:setAbsolute(size_as_absolute, position_as_absolute) -- set your container to absolute values (standard settings are set to percentages)

testCon:setPercent (size_as_percent, position_as_percent) -- set your container to values as percentages only needed if the values were set to absolute values

testCon:newLockStyle(name, func) -- create a new Lockstyle (your new lockstyle will be choosable in the lockstyle menu)

testCon:newCustomItem(name, func) -- create a new custom item (it will be visible in your custom item menu)


Adjustable.Container:saveAll() -- saves all your adjustable containers at ones

Adjustable.Container:loadAll() -- loads all your adjustable containers at ones

Adjustable.Container:showAll() -- shows all your adjustable containers at ones

Adjustable.Container:doAll(myfunc) -- creates a function which will affect all your adjustable containers
```

# Valid Constraints
Adjustable Container constraints and their defaults.
These are in addition to the standard Geyser.Container constraints.
```lua
{
    ParentMenuWidth = "102"  -- menu width of the main right click menu

    ChildMenuWidth = "82" -- menu width of the children in the right click menu (for attached, lockstyles and custom items)

    MenuHeight = "22" -- height of a single menu item

    MenuFontSize = "8" -- font size of the menu items

    buttonsize = "15" -- size of the minimize and close buttons

    buttonFontSize = "8" -- font size of the minimize and close buttons

    padding = 10 -- how far is the inside element placed from the corner (depends also on the lockstyle setting)

    adjLabelstyle = [[ background-color: rgba(0,0,0,100%); border: 4px double green; border-radius: 4px;]] -- style of the main Label where all elements are in

    menustyle = [[QLabel::hover{ background-color: rgba(0,150,255,100%); color: white;} QLabel::!hover{color: black; background-color: rgba(240,240,240,100%);} 
    QLabel{ font-size:]]..MenuFontSize..[[pt;}]]  -- menu items style

    buttonstyle = [[ QLabel{ border-radius: 7px; background-color: rgba(255,30,30,100%);} QLabel::hover{ background-color: rgba(255,0,0,50%);}
    ]] -- close and minimize buttons style

    minimized = false -- minimized at creation?

    locked = false -- locked at creation?

    lockLabel.txt = [[<font size="5">🔒</font> Lock/Unlock]] -- text of the "lock" menu item

    minLabel.txt = [[<font size="5">🗕</font> Min/Restore]] -- text of the "min/restore" menu item

    saveLabel.txt = [[<font size="5">💾</font> Save]] -- text of the "save" menu item

    loadLabel.txt = [[<font size="5">📁</font> Load]] -- text of the "load" menu item

    attLabel.txt = [[<font size="5">⚓</font> Attach to:]] -- text of the "attached menu" item

    lockStylesLabel.txt = [[<font size="5">🖌</font> Lockstyle:]] -- text of the "lockstyle menu" item

    customItemsLabel.txt = [[<font size="5">🖇</font> Custom:]] -- text of the "custom menu" item

    titleTxtColor = "green" -- color of the title text

    titleText = name.." - Adjustable Container" -- title text

    lockStyle = "standard" -- choose lockstyle at creation. possible integrated lockstyle are: "standard", "border", "light" and "full"

    noLimit = false -- there is a minimum size limit if this constraint is set to false.

    raiseOnClick = true -- raise your container if you click on it with your left mouse button

}
```



