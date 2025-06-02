Here are some ways to re-configure the mod to fit some common scenarios. The default configuration is a relatively soft and versatile system designed primarily for singleplayer or casual low-economy SMP servers. If you're reading this that's probably not what you're looking for, but I set it to be default because I figure most players *are* casual survival players. I'll only be going into the high level details here, but every config value has detailed comments to explain how to use it.

# A Tech-Modpack Economy Server

In this scenario, we have a server where many players are going to be automating many different resources, and we want the players to exchange resources using a currency. We'd like to ensure that Wing's Contracts encourages this automation behavior without stepping on the toes of the various factories players build.

First, make the following changes to your world's `wingscontracts-server.toml`:
- If we have a custom reward currency with denominations in mind, add those denominations to the `denominations` option.
- Set `abyssalContractsPoolRefreshPeriodMs` to `604800000` to change the Abyssal Contract Pool cycle from daily to weekly.
- Set `abyssalContractsPoolPicks` to `2` so that players get two picks every week instead of just one.
- Set `abyssalContractsPoolPicksCap` to `3` so that players can save some picks for next week if they'd like.
- Set `allowBlankAbyssalContractUse` to `false` so that players can't mass-produce contracts for themselves.
- Set `replaceRewardWithRandomRate` to `0` so that contracts only award our currency, never another contract's input.
  - This helps a avoid players stepping on one another's toes by acquiring contracts with rewards that make another player's factory obsolete.
- Set `announceCycleLeaderboard` to `5` so players can see each others' weekly scores and compete amongst themselves.
- Consider increasing `defaultUnitsDemandedMultiplier` or `defaultMaxLevel` so that contracts are more lucrative.
  - Remember to also adjust `rarityThresholds` to match.
- Consider also increasing `defaultCycleDurationMs` to match `abyssalContractsPoolRefreshPeriodMs`.

Second, create a datapack (see the example datapack for help). Create a file `your_datapack/data/wingscontracts/wingscontracts/vanilla_rewards_default.json` and set it to the following:
```json
{
  "rewards": [
    {
      "item": {
        "id": "wingscontracts:abyssal_coin",
        "Count": 1
      },
      "value": 1,
      "weight": 1
    }
  ]
}
```
You can replace `"wingscontracts:abyssal_coin"` with the item ID for your most basic currency item. `minecraft:lapis_lazuli`, `minecraft:emerald`, `numismatics:spur`, `createdeco:gold_coin`, etc. This change swaps the default rewards of gold ingots and lapis lazuli and emeralds for just our chosen currency. 

# A Hardcore Vanilla Technical Server
Vanilla technical players tend to be less interested in economy systems due to how easy it is to obtain everything in Vanilla. These players want to automate things for the simple joy of obtuse engineering. Thus for this configuration we'll instead make contracts serve as limited-time tasks that require a massive single unit of input.

First, let's make some changes to your world's `wingscontracts-server.toml`:
- Set `allowBlankAbyssalContractUse` to `false` so that players can't mass-produce contracts for themselves.
- Set `replaceRewardWithRandomRate` to `0` so that contracts only award our currency, never another contract's input.
  - In this case we want to do this to make sure Wing's Contracts doesn't add any new options to Vanilla's more constrained automation possibilities.
- Set `rarityThresholdsString` to `2,4,8` to match some changes we'll make later.
- Set `contractPortalInputSlots` to `108` so that Contract Portals to match the much-larger `countPerUnit` that we'll set next.
- Set `defaultUnitsDemandedMultiplier` to `0` so that all Abyssal Contracts will have the minimum possible units demanded of just 1.
- Set `defaultCountPerUnitMultiplier` to `96` so that the one unit each Abyssal Contract does have will be 96x larger.
- Set `defaultCycleDurationMs` to `604800000` so that the Abyssal Contracts will have a cycle length of one week.
  - Consider setting this to a higher value if you'd like more time to set up your automation projects, or a lower value if you want a more intense challenge.
- Set `defaultMaxLevel` to `1`—this is really just a cosmetic change thanks to what we do next.
- Set `defaultExpiresIn` to `1` so that Abyssal Contracts only last one cycle—in this case one week.

Second, create a new datapack for your world. Copy the file [fancy_rewards.json](https://github.com/benjaminiserman/WingsContracts/blob/main/example_datapack/data/wingscontracts/wingscontracts/fancy_rewards.json) from the example datapack into `your_datapack/data/wingscontracts/wingscontracts/` and rename it to `vanilla_rewards_default.json`. This datapack file replaces all of the default rewards with a bag of vanilla rewards that are rare or impossible to acquire in survival, such as totems of undying, hearts of the sea, and even level 6 enchanting books.