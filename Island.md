<!-- vscode-markdown-toc -->
* [Creating an Island](#CreatinganIsland)
* [Island Level](#IslandLevel)
* [Greenhouses](#Greenhouses)
	* [How to make one](#Howtomakeone)
* [Island Team](#IslandTeam)
	* [Island Ranks](#IslandRanks)
* [Island Moderation](#IslandModeration)
	* [List of Actions](#ListofActions)
* [Island Likes](#IslandLikes)
* [Island Bank](#IslandBank)
* [Island Limits](#IslandLimits)
* [Island Warps](#IslandWarps)
* [Generators](#Generators)

<!-- vscode-markdown-toc-config
	numbering=false
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->In SkyBlock, your island is your private base. Nobody without your permissions will be able to build, destroy or access any block there.

## <a name='CreatinganIsland'></a>Creating an Island
To create an island you need to use the command ``/is create`` (You can also use ``/is create <name>`` to create an island with a custom name.). This will open a menu where you will be able to choose the start island you wish, each island has or not some resources, so choose whisely, although you can restart your island later (Up to 5 resets).

<span style="color:red">**When joining a new island, this including reseting or joining a friends island, your inventory and enderchest will be cleared.**</span>

## <a name='IslandLevel'></a>Island Level
The island level is based on the amount and type of blocks placed inside the limits of your island. You can see your island level in the scoreboard, as prefix in the chat, and in some menus. The island level is used to unlock new generator tiers as well as reaching the top 1 island (see ``/is top``). The island level is automatically updated each few minutes, although you can also manually refresh it by doing ``/is level``. To check how valuable a block is you can do ``/is value <block>``, if you want to check the value of all blocks do ``/is value`` and if you want to check the value of the block in your hand you can do ``/is value hand``. 

**100 points = 1 Level**

## <a name='Greenhouses'></a>Greenhouses
Greenhouses allow you to change the biome of your island in a selected area. Allowing you to get mobs and plants than usually don't spawn in the island. 
If you include a hopper with water in it, snow will form inside the greenhouse when it rains. If you put bonemeal in the hopper, biome-specific plants will grow. Some blocks can also transform over time due to "erosion". Mobs will also spawn in the greenhouse, only if the natural mob spawning is enabled.


### <a name='Howtomakeone'></a>How to make one

  1. Make glass blocks and build a rectangular set of walls with a flat roof. (You can also use glowstone or stained glass)
  2. Put a hopper in the wall or roof. (This is optional)
  3. Put a door or a trapdoor in the wall so you can get in and out. (This door can be a metal one too)
  4. Type /island greenhouses and read the rules for the greenhouse you want.
  5  Exit the GUI and place blocks, water, lava, or ice so that you make your desired biome.
  6. Type /island greenhouses again and click on the biome to make it.
  7. Type /island greenhouses help to see other options.


![imagen](https://github.com/iamkingclutch3/Guildcraft-SkyBlock/blob/main/assets/greenhouse.png?raw=true)

## <a name='IslandTeam'></a>Island Team
Playing alone is funny, but playing with your friends is much better. To start playing with someone first you have to create an island, then do ``/is team invite <name>`` to invite someone to your island. This will give the rank ``Member`` to that player, if you want to grant a temporary permission instead of a permanent one, you can do ``/is team coop <name>`` and to give a permanent permission but without the other player losing its island you can do ``/is team trust <name>``. Finally inside the island there is a hierarchy system, where the Owner has full power to config the island and its permissions (``/is settings``), including promoting other team member, banning other players from visiting your island or kicking them from your team. For more information do ``/is team help``.


### <a name='IslandRanks'></a>Island Ranks
  1. **Owner:** Is the creator of the island, has full permissions over the island.
  2. **Sub-Owner:** The owner can config its perms in ``/is settings``, has more power than member.
  3. **Member:** Has access to the island and most of the permissions, these can be changed in ``/is settings``.
  4. **Trusted:** People with this rank will be able to build, destroy, and access the island, without being part of the island team.
  5. **Coop:** Similar to trusted but its temporary, only while at least one island member is online.
  6. **Visitor:** This rank is automatically asigned to people who visits the island, by default doesn't have access to island chests, building, destroying, etc. This can be changed in as well as preventing visitors from visiting your island in ``/is settings``.

## <a name='IslandModeration'></a>Island Moderation
If a player is being annoying, or you don't want it in your island anymore, you can kick or ban him.
To moderate a member use ``/is team <action> <name>``.

### <a name='ListofActions'></a>List of Actions
  1. **Kick:** Kicks the player from the island team.
  2. **Expel:** Kick a visitor from your island.
  3. **Unstrust/Uncoop:** Removes the trust or coop rank from a player.
  4. **Ban:** Bans the player from the island team.

## <a name='IslandLikes'></a>Island Likes
When you visit an island, you can like or dislike it by doing ``/is likes``. If you execute the command in your own island, you will see your island votes.

## <a name='IslandBank'></a>Island Bank
The island bank is a way of storing money along with your team mates. Members can deposit (``/is bank deposit <amount>``) and withdraw (``/is bank withdraw <amount>``) money from it, although the island Owner can always set which rank has access to it. Moreover, you can check the bank activity by doing (``/is bank statement``).

## <a name='IslandLimits'></a>Island Limits
Limits are a way of improving the performance of the server as well as nerfing some mechanics. You can see the limits by doing ``/is limits``.

Here is a table that includes the default limits per island:
| Block/Entity    | Limit       | Upgradeable  |
| --------------- | ----------- | ------------ |
| Boat            | 10          | No           |
| Cow             | 20          | No           |
| Hopper          | 225         | No           |
| Minecart Star   | 10          | No           |
| Minecart Hopper | 25          | No           |
| Mushroom Cow    | 20          | No           |
| Villager        | 30          | No           |

## <a name='IslandWarps'></a>Island Warps
These are player type warps, in other words, players can create a public tp by placing a sign and writing ``[WELCOME]`` in the first line, the rest of the lines can be left empty or add a small description. 
With that done, players will be able to tp to your warp by doing ``/is warp <name>``, if you want to see a list of all the warps available in the server you can do ``/is warps``.

![Warp Example](https://github.com/iamkingclutch3/Guildcraft-SkyBlock/blob/main/assets/warp.png?raw=true)

## <a name='Generators'></a>Generators
In SkyBlock, cobblestone generators are essential to get stone, ores or other resources. Depending on the tier the generator can generate different blocks and ores. You can upgrade it in ``/is generator``, once bought you can choose and activate deactivate the other tiers if you are not interested on them, or keep them to get the resources of all of them.

![Simple Generator](https://github.com/iamkingclutch3/Guildcraft-SkyBlock/blob/main/assets/cobble-generator.png?raw=true)