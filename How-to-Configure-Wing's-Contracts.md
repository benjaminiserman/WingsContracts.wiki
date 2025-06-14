Wing's Contracts is configured using a server config and a series of datapacks. Many options are available so that server owners and modpack developers can configure Wing's Contracts to match the design vision they have in mind.

# The Server Config

Server configs work a little differently from the usual client or common configs you might be used to. Server configs are attached to a particular world. For example, on a Forge installation on Windows with no mod loader, you can find the server config file in `%appdata%/.minecraft/saves/world_name_here/serverconfig/wingscontracts-server.toml`, instead of the usual `%appdata%/.minecraft/config`. Additionally, any server config in your `%appdata%/.minecraft/defaultconfigs/` will be copied into new worlds you create.

The server config has detailed descriptions for each setting, but I'll highlight a few key settings here:
- `abyssalContractGrowthFunction`, `defaultQuantityGrowthFactor`, and `defaultMaxLevel` — These three values are used together to determine how Abyssal Contracts change as they level up.
  - When a contract levels up, only the number of units demanded changes. 
  - You can use these settings to change the rate Abyssal Contracts grow at as they level up, whether they grow exponentially (default) or linearly, and whether they can level up at all.
- `defaultRewardMultiplier` and `defaultCountPerUnitMultiplier` — These two values can be tweaked to change the unit prices of Abyssal Contracts.
- `defaultUnitsDemandedMultiplier` — This value determines the overall size of an Abyssal Contract—the total number of units that can be fulfilled into this contract during one cycle.
- `replaceRewardWithRandomRate` and `replaceRewardWithRandomFactor` — `replaceRewardWithRandomRate` is the percentage of Abyssal Contracts that will have their usual reward replaced with the *input of another contract*.
  - `replaceRewardWithRandomFactor` is used to set how equal this exchange should be. You can set it as high as `1.0` to make it an equivalent exchange, but I don't recommend going higher than that.
  - This feature is primarily intended for singleplayer to give players new ways to automate items. On multiplayer you may want to set this to `0` so that contracts only give rewards from the default reward bag.
  - Either way, Abyssal Contracts with a specific configured reward item will never have their reward replaced.
- `boundContractLossRate` and `boundContractRequiresTwoPlayers` — These two values can be used to balance Bound Contracts. By default, the loss rate is set to `0.1` so that 10% of items entered into Bound Contracts are lost.
  - This is done to disincentivize players from making Bound Contracts with themselves in order to transport items over long distances.
  - You may wish to disable this nerf by setting `boundContractLossRate` to `0`.
- `abyssalContractsPoolOptions` and `allowBlankAbyssalContractUse` — Abyssal Contracts can be acquired from the Abyssal Contracts Pool by right-clicking a Contract Portal, or by crafting a Blank Abyssal Contract and right-clicking with it in hand.
  - If you want to use a custom way of obtaining Abyssal Contracts (e.g.: [[Commands]]) or you want to disable Abyssal Contracts entirely, disable both of these.
  - On servers, I recommend disabling `allowBlankAbyssalContractUse` to slow things down a bit.
- `denominations` — If you'd like to use a custom currency, add its various currency items and their values here. Then, add at least one of those items to the `defaultRewards` in a datapack. 
  - See below for more details on how to do this.
  - Apologies for the poor formatting here: issue [#8](https://github.com/benjaminiserman/WingsContracts/issues/8) is open to fix this.

Note: if you make any major changes to `defaultRewardMultiplier`, `defaultUnitsDemandedMultiplier`, `contractGrowthFunction`, `defaultGrowthFactor`, or `defaultMaxLevel`, be sure to change `rarityThresholds` to match. 

# Datapacks

Wing's Contracts uses datapacks to:
1. Define the possible contracts that can appear in the Abyssal Contracts pool or be acquired when a player right-clicks with a Blank Abyssal Contract (`contracts`).
2. Create the weighted bag for Abyssal Contract random rewards (`rewards`).
3. Block certain items from ever appearing as an Abyssal Contract reward via the `replaceRewardWithRandomRate` config setting (`blockedReplacementRewards`).

## Setting Up Your Datapack

Every world save has a `datapacks` folder, just like it has the `serverconfig` folder described above. To add a datapack to an existing world, drop it in that folder. Then, load into your world and run `/datapack list available`. Once you find your datapack there, run `/datapack enable "your_datapack_name_here"`. Finally, run `/reload`. You can use the `/contract debug list` command to see what contracts have been loaded. For more information, check out the [Datapacks article from the Minecraft Wiki](https://minecraft.wiki/w/Data_pack).

A datapack has been included in this repo to serve as an example of how to configure the mod's various systems. You can download this folder and place it directly into your `.minecraft` directory or into your world's `datapacks` folder to serve as an example for building your own datapack. This example datapack can be found [here](https://github.com/benjaminiserman/WingsContracts/tree/main/example_datapack). Check out the example datapack's `pack.mcmeta` file to learn more.

Additionally, you can find the entirety of the mod's default datapack [here](https://github.com/benjaminiserman/WingsContracts/tree/main/common/src/main/resources/data/wingscontracts/wingscontracts). 

## Configuring Datapacks

The best way to learn how to configure the mod's datapacks is to try making a datapack yourself. The examples listed above should be enough information to get most everything figured out, but here are a few more details and tips:
- The `item` property of entries within the `rewards` property is serialized directly from JSON into NBT. Thus, you can include NBT tags in it, as shown in the example datapack.
- The `name`, `description`, `shortTargetList`, and `author` properties for contract entries all accept either a lang key or a regular string. I recommend using a lang key and lang file as shown in the examples, but you can enter text directly into the property if all users of your server speak the same language.
- The `shortTargetList` property of contract entries is the simplified target name used when the contract is hovered but the shift key is not pressed.
- The `displayItem` property of contract entries is serialized directly from JSON into NBT. It's used to make NBT items like potions appear as the correct potion, rather than as a water bottle.
- The `targetConditions` property of contract entries is specified using a custom built matching language described below. If provided, **all** target conditions must match **in addition** to (if provided) at least one of any of the contract's `targetItems`, `targetTags`, or `targetBlockTags`.

## Item Condition Matching

Contracts can optionally provide a semicolon-delimited list of `targetConditions`. All target conditions must match in order for an item to be accepted. Each target condition consists of a key, an operator, and a value. For example, the target condition `isEnchantable==true` only accepts items that it is possible to enchant. If you'd like further examples, check out the ones near the bottom of the [vanilla_default.json](https://github.com/benjaminiserman/WingsContracts/blob/main/common/src/main/resources/data/wingscontracts/wingscontracts/vanilla_default.json) datapack file.

### Condition Keys

| tag                | used for matching NBT tags—see more below                                                  |
|--------------------|--------------------------------------------------------------------------------------------|
| attribute          | used for matching item attributes—see more below                                           |
| mod                | the ID of the mod the item is from (or "minecraft" for vanilla items)                      |
| path               | the ID of the item (e.g. "diamond")                                                        |
| id                 | the full ID of the item, including the namespace (e.g. "minecraft:diamond")                |
| isBarVisible       | whether or not a bar is visible at the bottom of the item, for example the durability bar  |
| barWidth           | the width of the bar mentioned above                                                       |
| barColor           | the color of the bar mentioned above, as a hexadecimal number                              |
| hasFoil            | whether or not the item has foil, like with an enchanted item                              |
| rarity             | the rarity of the item. 0 -> Common, 1 -> Uncommon, 2 -> Rare, 3 -> Epic                   |
| isDamageable       | whether or not the item can take durability damage                                         |
| durabilityPercent  | the percentage of durability the item has left                                             |
| isEnchantable      | whether or not an item can be enchanted                                                    |
| isEnchanted        | whether or not an item is enchanted                                                        |
| isFireResistant    | whether or not an item burns in lava                                                       |
| isEdible           | whether or not an item can be eaten (does not include drinks unless they refill hunger)    |
| maxStackSize       | the maximum stack size of the item (64 for most items)                                     |
| maxDamage          | the maximum amount of durability damage an item can take                                   |
| nutrition          | how much hunger the item refills (e.g.: 4.0 for an apple)                                  |
| saturationModifier | how much saturation the item refills (e.g.: 2.4 for an apple)                              |
| isMeat             | whether or not an item can be fed to dogs                                                  |
| canAlwaysEat       | whether or not an item can be eaten at full hunger (e.g.: golden apples)                   |
| isFastFood         | (only before 1.21) whether or not an item can be eaten quickly (e.g.: dried kelp)          |
| eatSeconds         | (only 1.21 and above) the number of seconds it takes to eat an item (default: 1.61)        |
| isBlock            | whether or not an item is a placeable (e.g.: cobblestone, dandelion, seeds)                |
| class              | the Java class name of the item (e.g.: net.minecraft.world.item.BlockItem for cobblestone) |
| displayName        | the name of the item in the server's language (affected by anvil renames)                  |
| burnTicks          | the number of ticks an item fuels a furnace (e.g.: 1600 for coal)                          |

The `attribute` key allows you to read the [attribute modifiers](https://minecraft.wiki/w/Attribute) applied by the item. For example, the condition `attribute.minecraft:generic.armor_toughness.add>0.0` checks if a piece of equipment increases your toughness, like diamond or netherite armor. The final  component of an `attribute` key should always be one of the following:
- `add` — Checks for modifiers that flatly increase or decrease an attribute.
- `multBase` — Checks for modifiers that multiply the attribute's base value, before applying any `add` modifiers.
- `multTotal` — Checks for modifiers that multiply the attributes total value, after applying all `add` modifiers.

The `tag` key allows you to read arbitrary [NBT tags](https://minecraft.wiki/w/NBT_format) from the item. For example, you could use the condition `tag.Potion==night_vision` to check if an item has the Night Vision potion effect applied to it.

### Condition Operators

It generally shouldn't matter except when using a `tag` key, but all values are first converted into the Kotlin `string` type before being converted into the type read by the operator. This means you can use the regex-matching `$` even on values with a complex non-string type.

| Symbol | Name                     | Notes                                                                                         |
|--------|--------------------------|-----------------------------------------------------------------------------------------------|
| ==     | Equals                   |                                                                                               |
| !=     | Not Equals               |                                                                                               |
| <      | Less Than                | compares numerically for numbers and lexicographically otherwise                              |
| >      | Greater Than             | see above                                                                                     |
| <=     | Less Than or Equal To    | see above                                                                                     |
| >=     | Greater Than or Equal To | see above                                                                                     |
| <-     | Contains                 | checks if the key property contains the value as a string                                     |
| !<-    | Does not Contain         | see above                                                                                     |
| $      | Matches Regex            | checks if the Regex represented by the value matches the key property interpreted as a string |
| !$     | Does not Match Regex     | see above                                                                                     |

> [!NOTE]
> Regex is a powerful string-matching tool used by many text editors and search tools, as well as by this mod.
> 
> It's a very useful thing to know! You can learn it for free on [RegexLearn](https://regexlearn.com/) or [RegexOne](https://regexone.com/).