## Format of a room
A room is a godot scene file in the scenes/rooms folder. Convention is to name the room "Room*" where * is the name of the room.

Node type hierarchy
`Node2D > Control > Your room data`

Node name hierarchy
`"Room'Name Of Room'" > "Base" > -`

## Node setup
The root of the scene is a Node2D with a Control node as its only child. This Control node centers the room at position 960x540 at a scale of 2.5x2.5.

You can then place the room sprite and any other needed nodes as the child of the "Base" node.

## Mouse Interaction
To let the user pick up an item, add an empty Node2D and add a MouseCollider Prefab as a child of that node. Resize the Node2D to the correct size.

To let the user leave the room, add an empty Node2D and add a MouseColliderRoom Prefab as a child of that node. Resize the Node2D to the correct size and set the `Is Exit To Airport` Flag on the Collider to true, then set the `Room Scene Name` to "RoomAirport" _(NOT NEEDED IN NEXT UPDATE WHEN `IsExitToAirport` FLAG IS SET)_ or any other desired room. 

## Connecting it to the Airport
Its the same procedure as in exiting the room. Go to "RoomAirport.tscn", add an empty Node2D and add a MouseColliderRoom Prefab as a child of that node. Resize the Node2D to the correct size and set the `Room Scene Name` to the name of your new room

