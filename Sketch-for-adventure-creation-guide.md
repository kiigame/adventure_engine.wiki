This page is a collection of ideas and notes for a guide for creating adventures with KiiGame Adventure Engine.

KGAE is designed around small amount of game world object types and user interface interactions with them. What happens from these interface interactions with the objects is definable by the adventure designer. The designer can define what happens in each such _interaction_ with a number of _interaction commands_. Each interaction can include several commands.

The game world includes:
* **rooms** - each "room" is one view of the game world
* **furniture** - things in a room that the user can interact with
* **items** - things that the player character carries in inventory from room to room , that the user can interact with
* **player character** - there's an animatable picture of the player character in the lower right corner, next to the inventory. It's not interactable (yet), but the monologue command can display text in a speech bubble next to it.

The interface interactions are:
* **clicking** on furniture or items
* **dragging an item** on furniture or items

The interaction commands are:
* **monologue** - makes the player character say things.
* **inventory_add** - add an item to the inventory
* **inventory_remove** - remove an item from the inventory
* **remove_object** - remove a furniture from a room
* **add_object** - add a furniture to a room
* **play_ending** - play an ending
* **do_transition** - move to a different room
* **play_character_animation** - play a character animation
* **play_sequence** - play a cutscene (timed slides)
* **set_idle_animation** - change the default animation for character idling
* **set_speak_animation** - change the default animation for monologues
* **npc_monologue** - make a furniture say something (text in a speech bubble)

Examples of things you can do with combinations of interaction commands: