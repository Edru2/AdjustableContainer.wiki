Welcome to the AdjustableContainer wiki!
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
testLabel = Geyser.Label:new({x=0,y=0,height="100%",width="100%",color="green"},testCon)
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

**testCon:padding(10)** -- changes how far the the container is positioned from the border of the container (standard value is 10) also depends on your lockStyle

**testCon:setTitle("Title")** -- changes the containers title
```lua
testCon:setTitle("Test") -- title "Test" is standard green
testCon:setTitle("Test","red") -- tilte "Test" is red
testCon:setTitle() --resets standard title
```
# Additional Functions
**Adjustable.Container.saveAll()** Saves all your Adjustable Containers at once

**Adjustable.Container.loadAll()** Loads all the settings from your Adjustable Containers at once

# Right-Click Menu
Your Adjustable Container also has integrated a right-click Menu with the main key functions for easier usability.

![rightclickmenu](https://user-images.githubusercontent.com/60551052/75559899-93131a00-5a44-11ea-814a-61fef3bf1ee3.png)

The right-click menu also automatically shows you the possible attach position (by clicking on Attach to:) and possible lockStyles (by clicking on Lockstyle, 5 are possible, integrated are 4)




