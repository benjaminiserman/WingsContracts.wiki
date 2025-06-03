Wing's Contracts includes a number of commands under `/contract` in order to help with server administration. They can also potentially be used by command blocks or server plugins to build out contract mechanics unique to your server.

# Spawning Contracts
```
/contract load <abyssal|bound> '<json-string|debug-id>' <player?>
```
This command allows you to load in a contract from a JSON string or debug ID. You can get a debug ID from the [debug command](#Listing-Abyssal-Contracts) shown below. Any settings not specified in the JSON will be randomized according to the server's default Abyssal Contract configuration.

Examples:
```
/contract load abyssal '{"targetItems":"minecraft:diamond","countPerUnit":8,"reward":20,"baseUnitsDemanded":4}'
```
Gives the player an Abyssal Contract with a random reward from the default rewards bag with a value of 20. You can exchange 8 diamonds for this reward up to 4 times.
```
/contract load abyssal '{"targetItems":"minecraft:diamond","countPerUnit":8,"reward":{"id":"minecraft:emerald","Count": 100},"baseUnitsDemanded":4,"maxLevel":1}' @p
```
Gives the nearest player an Abyssal Contract like the one above, except that it rewards exactly 100 emeralds per 8 diamonds and cannot be leveled up.
```
/contract load abyssal '{"targetTags":"#minecraft:piglin_loved","countPerUnit":12}'
```
Gives the player an Abyssal Contract with a randomly chosen reward of value 1.0 that exchanges 12 items with the tag `#minecraft:piglin_loved` for one unit of that reward.
```
/contract load abyssal '{"targetConditions":"path!<-z;path!<-q","countPerUnit":64,"name":"Out of Quarantine","description":"accepts items that have no q or z in their ID"}'
```
Gives the player an Abyssal Contract with a randomly chosen reward of value 1.0 that exchanges 64 items that do not contain the letters "q" or "z" in their IDs for one unit of that reward. (check out [Item Condition Matching](https://github.com/benjaminiserman/WingsContracts/wiki/How-to-Configure-Wing's-Contracts#item-condition-matching) to learn more)
```
/contract load abyssal 10
```
Gives the player contract \#10 from the contract debug list (see below).

# Listing Abyssal Contracts
```
/contract debug list <page-number?>
```
Lists a page of contracts from those that are available to be added to the Abyssal Contracts Pool. Each page has 20 contracts. If no page number is provided, the first page of contracts is shown.

# Getting a random Abyssal Contract
```
/contract random <player?>
```
This command gives the player a random Abyssal Contract.

# Copying a Contract
```
/contract copy
```
Safely copies the contract in the player's hand.

Note: trying to copy contracts by middle-clicking in Creative may have unintended side-effects.

# Refreshing the Contract Pool
```
/contract pool refresh
```
This command re-randomizes contracts available in the Abyssal Contracts Pool, but does not reset the time until the next refresh.

# Clearing the Contract Pool
```
/contract pool clear
```
This command removes all contracts in the Abyssal Contracts Pool. No contracts will appear until the pool is refreshed.

# Changing a Player's Contract Pool Picks
```
/contract pool picks <add|set> <player> <number>
```
Sets or changes a player's remaining picks in the Abyssal Contracts Pool to/by the provided number