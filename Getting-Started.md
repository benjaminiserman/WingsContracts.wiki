Welcome to Wing's Contracts! This mod allows you to make and obtain bulk-order contracts as a way to incentivize automation and trade.

# The Contract Portal

![image](https://github.com/user-attachments/assets/96123dea-fe50-411e-85a6-44509b1066ed)

All of the features of this mod are gated behind the Contract Portal. The Contract Portal is a block that allows you to fulfill contracts.

![image](https://github.com/user-attachments/assets/344ff337-6c7c-4dac-b4fe-4a5121db4e74)

Some notes on the Contract Portal:
- If you have Create installed, you can hold [W] while hovering over the Contract Portal item to view its ponders.
- On most servers, you can right-click an empty Contract Portal to view the Abyssal Contract Pool
  - The Abyssal Contract Pool is shared between all players, and by default refreshes every 24 hours.
  - By default you can choose only one contract during every 24 hour period, but on some servers you can save up picks over multiple refreshes.
- Right-click an empty Contract Portal with any contract to turn it on. Right-click again with an empty hand to retrieve your contract and any stored rewards.
- While the portal is active, you can throw items that match the contract into the top of the portal. The portal will automatically exchange these according to the contained contract.
- Contract Portals output a comparator signal according to how many cached rewards they contain.
- When powered by a redstone signal, Contract Portals pause all exchanging.
- Placing a wool block next to the portal mutes it.
- Contract Portals support hopper input from the top, and you can take out the rewards with a hopper on the bottom.
- Contract Portals support Create mod's Engineer's Goggles, Factory Gauges, and Display Links.

# Obtaining Abyssal Contracts

![contracts](https://github.com/user-attachments/assets/6138e7f2-5e81-4c7c-b3f1-5444c488e37c)

Depending on the server you're playing on, some or all of the following methods of obtaining Abyssal Contracts may be available:
- Right-click an empty Contract Portal and pick a contract from the pool.
- Craft a Blank Abyssal Contract (recipe shown in next section) and right-click with it in your hand.
- Use either the `/contract load` or `/contract random` commands (see: [Commands](https://github.com/benjaminiserman/WingsContracts/wiki/Commands))

# B2B Sales... in Minecraft

![image](https://github.com/user-attachments/assets/a2880ccf-c2b3-49f6-b9b7-69fa4aa0981c)

Bound Contracts allow you to link two portals with a custom contract between two players. Linked Contract Portals can exchange items across any distance and across dimensions, as long as the chunks on both sides are loaded. To balance this, 5% of items exchanged through a Bound Contract are lost by default.

![image](https://github.com/user-attachments/assets/e0df979c-438f-452e-8c18-5d3f89104e35)

The Bound Contract pictured above creates a pair with each half called "Wing's Bound Contract" that allows two players to use their Contract Portals to endlessly exchange Oak Logs or Spruce Logs for Iron Ingots at a rate of 8 logs per ingot. To finish creating the Bound Contract pair, press the golden quill button on the bottom right.

Note: at some times you may see an exclamation appoint above a Contract Portal containing a Bound Contract, rather than the usual floating item. A yellow exclamation mark means the linked Bound Contract is either not placed in a portal, or is placed in a portal inside an unloaded chunk. A red exclamation mark means that the same player placed both sides of the Bound Contract, which is not allowed on some servers. Either way, you can still drop items into the Contract Portal; they will resume exchanging inputs as soon as the problem is resolved.
