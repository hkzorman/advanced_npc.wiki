# Advanced NPC mod
Advanced NPC is a mod for Minetest that aims to add slightly smart NPCs to the game. The ultimate goal of this mod is to use it together with the [mg_villages](https://forum.minetest.net/viewtopic.php?t=13589) to create live villages.

This wiki will be used to hold the documentation of the mod for both users and developers.

### Current roadmap
__Version 1.0__

NPCs has the following abilities:
- [x] Inventory: a 16 slot custom inventory, with methods to add, check and remove items.
- [x] Flags: a simple table that can hold different variables. They can be used to drive events.
- [x] Actions: a queue that can contain a set of specific actions that execute at fixed timer interval.

__Phase 1__: Gifts and relationships: In progress
- [x] NPCs should be able to receive items
- [x] NPCs will have favorite and disliked items
- [x] Giving an NPC their favorite or disliked item will affect positively/negatively their
  relationship with that player.
- [x] Eventually, an NPC can fall in love with that player and marry him/her
- [ ] Relationships among NPCs should be possible too. This will be for another phase.

__Phase 2__: Dialogues: Complete
- [x] NPCs should be able to perform complex dialogues:
  - [x] Use yes/no or multiple option dialogue boxes to interact with player
  - [x] Answers and responses by player
- [x] Specific dialogues on certain flags (so that events can change what an NPC says)

__Phase 3__: Trading: Complete
- [x] NPCs should be able to trade, either buy or sell items to/from player and other NPCs
  - There are two types of traders: casual and dedicated.
    - [x] Casual traders are normal NPC which occasionaly make buy or sell offers to the player
    - [x] Dedicated traders are traders that, when talked to, always make buy and sell offers. They have a greater variety too.
- [x] NPCs will also be able to have custom trade offers, useful for example, for repairing tools. For this version, only sell custom trades are supported (NPC selling to player) with up to 4 payment items accepted.

__Phase 4__: Actions: Complete
- [x] NPCs should be able to use chests, furnaces, doors, beds and sit on "sittable" nodes
- [x] NPCs should be able to walk to specific places. Should also be able to open doors, fence gates and any other type of openable node while going to a place.
- [x] NPCs should have the ability to identify nodes that belong to him/her, and recall them
  
__Phase 5__: Schedules and fundamental jobs: In progress
  - [x] NPCs should be able to perform different activities depending on the time of the day. For instance, a NPC could be farming during the morning, selling its product on the afternoon, and comfortable sitting at home during the night.
    - [x] A schedule will consist of a table of hours and an activity that the NPC will perform once it is that time of the day
    - [x] Hours will be consistent with the `/time` command, therefore hours should be close to 1 min in real life 
    - [x] Activities will be and array of actions/tasks
    - [x] An NPC can have more than one schedule. but for the first version, only the first one will be executed.
  - [ ] Add the fundamental jobs, which are:
  	- [ ] Mining
  	- [ ] Wood cutting
  	- [ ] Farming
  	- [ ] Cooking
        - __NOTE__: Jobs may be left for another version
  
__Phase 6__: Advanced spawners for villages
  - [ ] Support for mg_villages mod by Sokomine
    - [ ] Identify, on medieval villages, houses that NPC can live on.
    - [ ] Identify the amount of NPC that the house can support
    - [ ] Spawn NPCs and assign them a bed. Detect sharable objects (chest, furnace, benches)
    - [ ] Assign them random schedules based on the type of building they spawn.


__Version 2.0__

Phase 7: Make NPCs scriptable

Phase 8: Improve NPCs pathfinding, allow them to go upstairs.

Phase 9: Improve NPCs so that they can tame and own farm animals

Phase 10: Improve NPCs so that they can run on carts, boats and (maybe) horses

__Version 3.0__

Phase 11: Integrate with commerce mod

Phase 12: Improve relationships for obtaining more benefits from a married NPC

Phase 13: Improve AI to include support for house families

Phase 14: Improve AI to create village communities