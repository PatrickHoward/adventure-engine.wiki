## Introduction
adventure-engine uses a text file (called a structure file) for the actual design of the game. Upon startup, the program reads the text file and builds up the adventure from there. This page goes through the structure of how a game is designed using the engine. Each section is 

## Structure
adventure-engine follows the following structure:
* [Information](#information)
  * Details such as game name, creator, short description.
* [Rooms](#rooms)
  * Section details the room name and description. Rooms are alternatively known as node.
* [Connections](#connections) (roomlinks)
  * Details the connections between two rooms and the directions available.
  * Called roomlinks in the structure file.

[Back to top](#introduction)

### Information
Simply enough, this section assigns variables based on information such as name, creator, description, etc. This section starts with a `--information` tag and ends with a `--end` tag. Each variable is separated with a newline, as the program interprets the structure file line by line.

### Rooms
Rooms (or nodes) are defined based on the order they are defined (for example, the room defined at the top has a location number of "1", the next room defined has a location number of "2", and so on. The room declarations start with the `--rooms` tag and ends with the `--end` tag.

Rooms are defined with the following structure:

`["Room Name","Room Description"]`

### Connections (roomlinks)
Once all the rooms are defined, the program will check to see what connections between two nodes should be made.

[Back to top](#introduction)

## Sample file
Below is a sample of a structure file I used to define the structure I envisioned for this project.
```
--information
name:Dungeon of the Damned
author:Patirck M. Howard
--end

--roomdirectory
["Room 1","Room 1 Desc."]
["Room 2","Room 2 Desc."]
["Room 3","Room 3 Desc."]
["Room 4","Room 4 Desc."]
--end

--roomlinks
[2]
[3]
[4]
[3, 2]
--end
```
[Back to top](#introduction)