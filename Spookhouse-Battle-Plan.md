This page will serve as the overview for the Spookhouse project during its creation.

# Introduction - Aug 12, 2015
I've set up a private Trello board for the project, and defined a set of initial milestones for the game. These are:

1. **Grid, Characters, Levels, Rooms** - Establish a core in-game environment, and get the core Tower Defense-style motion up and running. Get the abstraction of drop-in rooms started. Goal is to have something to show off, and to establish the perspective of the game world and its core abstractions.
2. **Save and Load** - Step back and ensure that the environment is serializable. Goal is to be able to create and recreate game environment from a file, and set a standard for serialization of game objects.
3. **Light & Shadow** - Go back again and get simplified distance-based lighting working. Might need to integrate shader model of some sort, hence early placement. Goal is to get something to look okay before the codebase gets too big.
4. **Nerve & Fear** - Start implementing the models for the nerve and fear system, and the visibility/audibility system. Since stimuli for nerve and fear can come from numerous places (visible, audible, contact), having something in place for this relatively early gives us time to analyze how fun it is. Goal is to be able to test core gameplay functionality.
5. **Actors** - Work on implementing the start of the haunted house actors. These have a more complicated AI system than the customers (which are just path-followers), based on maximizing fear by creating scary situations. Goal is to complete a simple prototype of the meat of the game.
6. **Income System/Market** - Work on implementing the income system and market. Have actions cost money, and have a system for purchasing materials, props, etc. from the money made by admissions. Build a system to tune how many customers come in based on random input, previous performance, etc. Goal is to establish a challenge for the core gameplay feature; haunted house MUST be scary, or it will fail!
7. **Menus** - Work on menu system for controlling the game (room/wall/prop placement tool, actor manipulation, etc.) Goal is to replace simple buttons/click targets/keyboard shortcuts with decent UI.
8. **Props/Theming** - Build placeable props and decorations for rooms, which apply room theme and influence nerve and fear. Interactive props and fixed set pieces are included. Will require more modification to actor AI to take advantage of them. Goal is to add color and new gameplay elements to the barebones
9. **Cleanup** - Finish gameplay elements, gather art and sound assets, incorporate into game system. Improve upon original designs. Goal is to polish the game and clean up various assets produced in earlier milestones.
10. **Testing & Production** - Hunt bugs, show off product, clean up inconsistencies or errors. Goal is to push the game to production quality.

Obviously, this is just an initial list, and is subject to change. I'm new to making games, and there's a lot I don't know, but this will get me started.

# Starting out - Aug 13, 2015
Last night, I worked on getting the basics of the windowing system up and running. For some reason, the files did not commit correctly to Github; I'll have to take another look at that tonight. I was able to load a background and object image, and implemented simple drag-and-drop of the object image around the screen. I've gotten rid of some code that isn't useful yet, and added a Resources class for simplifying asset loading. My goal for tomorrow is to get some simple animation working, and start putting together the start of the Customer class.