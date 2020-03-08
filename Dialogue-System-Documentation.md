# The Dialogue System! [WIP]
The dialogue system is split into three "sections". There is the managing `DialogueSystem`, the dialogue node structure and the `DialogueWindow` which represents a speechbubble.
Each dialogue has two actors. The player and the other person. The player doesn't talk on its own though.

***
## The Node System
A dialogue is split into nodes. Each node has a "head" and optional options. The head is what the other person says. The options are possible answers from the player.

### The Nodes
There are (currently) 3 types of nodes.
* `DialogueNode` -  The base node. Its the only node with dialogue options, or followup nodes.
* `DialogueNodeReturning` - This node serves as an endpoint. The dialogue will return to the prev. node after it's finished with this node.
* `DialogueNodeExit` - This node is also an endpoint for the dialogue, but it will stop the whole dialogue instead of returning to the prev. node.

All node types can have events attached to them, which are C# `Actions` that will be called once the node finishes.
If you want to chain multiple nodes, you can use the `AddFollowup` method of a node. Followups support "returning" nodes, so that it will return to the correct node in the chain.

## The Options
TBC