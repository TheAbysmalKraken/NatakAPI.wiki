# Getting Game Status
The client should sent a GET request to the [Get Game](https://github.com/TheAbysmalKraken/NatakAPI/wiki/API-Reference#get-game) endpoint every few seconds.

# Coordinates

# Game State
The **gameState** property of a [Game](https://github.com/TheAbysmalKraken/NatakAPI/wiki/API-Reference#game) response contains an integer representing the current state of the game (see [GameState](https://github.com/TheAbysmalKraken/NatakAPI/wiki/API-Reference/#gamestate)). This influences which [actions](https://github.com/TheAbysmalKraken/NatakAPI/wiki/API-Reference/#actiontype) can potentially be taken by the current player in the current game state. The **actions** property is only influenced by the **gameState** property, so it is possible for an action to be returned as possible but not allowed.

For example, the 'Play a Growth Card' action may be returned despite the player not having any growth cards to play. This specific action can instead be validated by checking the **playableGrowthCards** property.