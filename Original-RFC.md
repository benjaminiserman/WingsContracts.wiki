> [!NOTE]
> This original planning document is included for archival purposes and does not represent the mod's current or planned features.

contracts mod 

Contracts:
- have an item, quantity, unit or stack price, description, and author
- whenever an item matching the contract is provided through the Contract Portal, the player is paid into their Vault
- when the max quantity of items for this time period is reached, the contract is locked and rejects items until the start of the next period.
- additionally, the contract levels up
- as a contract levels up, its max quantity increases (and thus, its max payout)
- contracts can optionally expire. configurable separately for random vs requested contracts

Blocks:

Contract Portal
- crafted
- bound to a player by right-clicking
- when bound, a portal shows
- items dropped in the portal contribute to the first applicable contract of the bound player
- inapplicable items are spit out in a random direction

Contract Money Faucet
- crafted
- bound to a player by right-clicking
- when a player earns contract money, it is spit downwards out of that player's next faucet in a round-robin manner

Contract Item Faucet // creative only
- uncraftable
- when items are supplied to a contract, they are spit out of the next Contract Item Faucet in a round-robin manner

Items:
- Contract Deed
- created in the contact UI
- right-click to transfer the contract from its owner to yourself

UIs:
across all UIs:
- see your current uncashed money and your contract claims

My Contracts:
- see your contracts, their levels, their pay, their max quantity, their descriptions, their author, and their current fulfillment
- create bound contracts

Claim Contracts:
- each player has one contract claim per week
- unused contract claims do not accrue
- random contracts 
- five random contracts are generated
- tries to maintain a balance of cheap and expensive contracts
- may have a random description
- refreshes at the start of the week
- synced across server
- each time a player takes a contract, a new random one is added to the pool. there are always five random ones open for selection
- requested contracts 
- players can request contracts, providing a unit price or stack price
- players can optionally provide a description. this can be turned off in configs
- price picker shows "≈ price of" with nearest pre-defined item price. can be hovered to show more prices
- optionally with minimum and maximum price
- optionally anonymous

friendly mode:
- players can upvote or downvote requested contracts
- contracts with at least 50% upvotes after 48 hours will be awarded to the requesting player
- bidding mode:
- players place their own price bids on requested contracts
- after 48 hours, the contract is awarded to the lowest bidder

The Vault:
- can withdraw money
- can purchase special items with unwithdrawn money, if enabled in config
- when an item is purchased or money is withdrawn, a portal opens beside the player. their items are spit out of the portal

Config: 
- aforementioned options
- all numbers mentioned previously are configurable
- currency config with denominations. defaults provided for vanilla, create deco, and create numismatics
- contract price config, used for generating random contacts. includes unit price and pick weight
- vault price config
- can choose requested contract mode
- can disable the vault, random contracts, requested contracts, or contract deeds
- the time period for contracts
- max level of contracts by type
- contract quantity leveling function (JS) by type
- contract unit price leveling function (JS) by type
- starting level of contracts by type

Other things to consider:
- support NBT tags in item definitions?
- support item tag contracts?
- events for everything. can optionally run a command?