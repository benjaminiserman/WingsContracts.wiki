# About
Warning: Wing's Contracts requires [Architectury API](https://www.curseforge.com/minecraft/mc-mods/architectury-api) and [Kotlin for Forge](https://www.curseforge.com/minecraft/mc-mods/kotlin-for-forge) or [Fabric Language Kotlin](https://www.curseforge.com/minecraft/mc-mods/fabric-language-kotlin)

**Wing's Contracts** is a mod that provides rewards for players to incentivize them to automate bulk-item production. Wing's Contracts is designed to work in Vanilla without any other content mods, but it's also designed to integrate well with tech and automation mods like [Create](https://www.curseforge.com/minecraft/mc-mods/create). Wing's Contracts is highly configurable so that server owners and modpack creators can tweak it to match their overall design.

**Features**
- Contracts can be used to easily exchange items between players ([Bound Contracts](https://github.com/benjaminiserman/WingsContracts/wiki/Getting-Started#b2b-sales-in-minecraft)) or with the server itself ([Abyssal Contracts](https://github.com/benjaminiserman/WingsContracts/wiki/Getting-Started#abyssal-contracts))
- Rich default integrations with [Create](https://www.curseforge.com/minecraft/mc-mods/create) (Forge only: including support for factory gauges, display links, engineer's goggles, and ponders), [Computercraft](https://www.curseforge.com/minecraft/mc-mods/computercraft), [Create: Numismatics](https://www.curseforge.com/minecraft/mc-mods/numismatics), and [Vegan Delight](https://www.curseforge.com/minecraft/mc-mods/vegan-delight), plus built-in contract compatibility for 20+ other mods.
- Currency denomination support so Wing's Contracts can serve as the backbone of your server's economy.
- Optional scoreboard support so players can compete in their automation skills.
- Rich [datapack and config support](https://github.com/benjaminiserman/WingsContracts/wiki/How-to-Configure-Wing%27s-Contracts) so you can tweak the mod to fit your server or modpack's design.
- A [cosmetic spigot block](https://github.com/benjaminiserman/WingsContracts/wiki/Contract-Spigots) so you can show what happens to contracted items after the contract is fulfilled. (lava blocks, anyone?)
- An [example datapack](https://github.com/benjaminiserman/WingsContracts/tree/main/example_datapack) is provided to assist you in learning how to configure the mod as you wish.

**What can I configure?**

You can change any of the following:
- The possible ways contracts can be obtained
- What items Abyssal Contracts can accept (including via item/block tags or programmatic conditions)
- Whether or not contracts expire
- How fast Abyssal Contracts grow in size when they're leveled up (plus, whether they can be leveled up at all)
- Whether contracts reward currency, basic items, special enchanted gear, or anything in-between
- The supported currency item denominations
- The rate at which Bound Contracts lose items (or turn off this feature entirely)
- How much Abyssal Contracts are allowed to vary from their default values
- How long the default contract cycle period is
- How Abyssal Contract rarities are assigned
- The general scale of the bulk-item demand from Abyssal Contracts

You can find examples of all of the above on our wiki's [Suggested Configurations](https://github.com/benjaminiserman/WingsContracts/wiki/Suggested-Configurations) page.

Note: Create support is not yet available on Fabric, but will be added when Create Fabric is updated to v6.

Contracts for animal products are not included by default in recognition of the horrific abuse we inflict on real-world factory-farmed animals. (see: male chick maceration, bobby calf slaughter, etc.)