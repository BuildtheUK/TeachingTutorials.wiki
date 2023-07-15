## Overview and Introduction
All tutorials in the tutorials system are made up of a combination of 5 basic, fundamental 'Tasks'. They include:

- Place - user to place a block
- Selection - a WorldEdit selection
- Command - any command
- /tpll - a tpll command
- Chat - chat message

These are the building blocks of all tutorials

### Place
A place task has a 'Material' and a 'Location'. A player must place the correct block in the correct location in order to complete the task.

Any blocks placed in a place task are virtually displayed to the player. This means that they are fake blocks and are only visible to the player during the tutorial. They can interact with these blocks such as with the world edit wand as if they were real.

### Selection
The selection task is currently limited to just Cuboid selections. It has two points, specified by latitude and longitude coordinates.
A player must make a WorldEdit selection with the wand (a wooden axe) in either order to complete the task.

### Command
A command task has a 'Command' (the root command, such as //line), 'Command Args' (such as 'orange_concrete 1') and an 'Action type'. 
A user must enter the command with the correct command args in order to complete the task.

There are 3 different action types: - They are tutorial specific so are the same regardless of which 'location' the player is running through. It is specified against the task when creating the tutorial rather than inputed with the answers when creating a location for the tutorial.

- 'none' - No action is taken, the command event is cancelled and blocked, the user just enters the command and nothing else happens and the task is completed.
- 'virtualBlocks' - Used for displaying virtual blocks after completing a WorldEdit command. You must be careful when using this, currently this will only work if the command is //line. More options will be added in the future because unfortunately it essentially involves recoding WorldEdit.
- 'full' - This will not cancel the command event and will perform the command fully. This is useful for a //wand command as you want the wand to actually be given to the player.

### /tpll
A tpll command has some latitude and longitude coordinates and that's it.
A user must perform the tpll command and get within 1 metre (not 1 block, the distance is calculated via the geographical coordinates) to complete the task.

### Chat
A chat command has a specific case sensitive message which must be entered.
A user must simply enter the correct message to complete the task. It may be useful for if you want them to enter how tall a building is.

## Arranging the Tasks to Form a Tutorial