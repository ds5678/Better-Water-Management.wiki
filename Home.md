# Water Distribution

Water must always be stored in bottles or it will be lost.
Any water that cannot be stored in a bottle will be lost.

Water from one bottle is never automatically transferred to another bottle.

## Receiving Water
When the player receives an amount of water, e.g. from a toilet or melting snow, that water is automatically distributed among the bottles in the player's inventory. Which bottles are used is decided automatically by the following rules:

1. Prefer bottles already containing the same type of water over empty bottles ("keep as many bottles empty as possible")
2. Prefer bottles containing more water over bottles containing less water ("top off fuller bottles first")
3. Prefer larger bottles over smaller bottles

## Drinking Water
Drinking water is always initiated on a specific bottle and the player's character will drink only from that bottle, until either it is empty or the player's character is no longer thirsty.

## Using Water
When water is used, e.g. for cooking, the water is automatically taken from the bottles in the player's inventory. Which bottles are used is decided automatically by the following rule.

1. Prefer bottles containing less water over bottles containing more water ("make as many bottles empty as possible")


These rules are designed to keep the water in as few bottles as possible, thus maximizing the players flexibility when managing his water supplies.