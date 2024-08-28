The Catan API is based on HTTP REST conventions, accepts JSON request bodies and returns JSON response bodies.

# Base URL
`https://dev-opencatan-api.azurewebsites.net/api/catan/`

# Authentication
Currently none.

# Errors
```json
{
  "statusCode": 404
  "message": "Game not found with specified identifier.",
  "type": "Catan.GameNotFound"
}
```
* **statusCode** - integer
* **message** - string
* **type** - string

***

# Enums
## PlayerColour
Type: integer

Possible values:
* 0 (no colour/unowned)
* 1
* 2
* 3
* 4

## ResourceType
* 0 - Desert
* 1 - Lumber
* 2 - Brick
* 3 - Wool
* 4 - Grain
* 5 - Ore

## HexType
* 0 - Desert
* 1 - Forest
* 2 - Hill
* 3 - Pasture
* 4 - Field
* 5 - Mountain

## DevelopmentCardType
* 0 - Knight
* 1 - Road Building
* 2 - Year of Plenty
* 3 - Monopoly
* 4 - Victory Point

## PortType
* 0 - Three-to-one
* 1 - Lumber
* 2 - Brick
* 3 - Wool
* 4 - Grain
* 5 - Ore

## GameState
* 0 - A player is placing their first settlement
* 1 - A player is placing their first road
* 2 - A player has finished their first setup turn
* 3 - A player is placing their second settlement
* 4 - A player is placing their second road
* 5 - A player has finished their second setup turn
* 6 - Before the current player has rolled
* 7 - After the current player has rolled
* 8 - At least one player must finish discarding resources
* 9 - The robber must be moved
* 10 - The game is finished

## ActionType
* 0 - Build a settlement
* 1 - Build a road
* 2 - Build a city
* 3 - Roll the dice
* 4 - End turn
* 5 - Make a trade offer or trade with bank
* 6 - Play a development card
* 7 - Move the robber

***
# Objects
## Board
```json
{
  "hexes": [
    {
      "point": {
        "x": 0,
        "y": 2
      },
      "resource": 4,
      "rollNumber": 12
    }
  ],
  "roads": [
    {
      "playerColour": -1,
      "firstPoint": {
        "x": 0,
        "y": 3
      },
      "secondPoint": {
        "x": 0,
        "y": 2
      }
    }
  ],
  "settlements": [
    {
      "playerColour": 1,
      "point": {
        "x": 2,
        "y": 3
      }
    }
  ],
  "cities": [
    {
      "playerColour": 1,
      "point": {
        "x": 2,
        "y": 3
      }
    }
  ],
  "ports": [
    {
      "point": {
        "x": 2,
        "y": 0
      },
      "type": 1
    }
  ]
}
```
* **hexes** - array of Hex
* **roads** - array of Road
* **settlements** - array of Building
* **cities** - array of Building
* **ports** - array of Port

## Building
```json
{
  "playerColour": 2,
  "point": {
    "x": 4,
    "y": 2
  }
}
```
* **playerColour** - PlayerColour
  * Colour of player who owns the building
* **point** - Point
  * Coordinates of the building

## Player
```json
{
  "colour": 2,
  "knightsPlayed": 0,
  "visibleVictoryPoints": 2,
  "totalResourceCards": 3,
  "totalDevelopmentCards": 0,
  "hasLargestArmy": false,
  "hasLongestRoad": false,
  "remainingSettlements": 3,
  "remainingCities": 4,
  "remainingRoads": 13,
  "embargoedPlayerColours": [
    1,
    3
  ]
}
```
* **colour** - PlayerColour
* **knightsPlayed** - integer
* **visibleVictoryPoints** - integer
  * How many victory points the player has excluding victory point development cards
* **totalResourceCards** - integer
  * How many resource cards the player has
* **totalDevelopmentCards** - integer
  * How many development cards the player has
* **hasLargestArmy** - bool
* **hasLongestRoad** - bool
* **remainingSettlements** - integer
  * Number of settlements the player has left to use
* **remainingRoads** - integer
  * Number of roads the player has left to use
* **embargoedPlayerColours** - array of PlayerColour
  * Colours of other players that this player has embargoed

## DetailedPlayer
```json
{
  "victoryPoints": 3,
  "resourceCards": {
    "1": 2,
    "2": 1,
    "3": 0,
    "4": 1,
    "5": 0
  },
  "playableDevelopmentCards": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  "onHoldDevelopmentCards": {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 0
  },
  "colour": 1,
  "knightsPlayed": 0,
  "visibleVictoryPoints": 2,
  "totalResourceCards": 4,
  "totalDevelopmentCards": 2,
  "hasLargestArmy": false,
  "hasLongestRoad": false,
  "remainingSettlements": 3,
  "remainingCities": 4,
  "remainingRoads": 13,
  "embargoedPlayerColours": [
    2,
    3
  ]
}
```
* **colour** - PlayerColour
* **knightsPlayed** - integer
* **visibleVictoryPoints** - integer
  * How many victory points the player has _excluding_ victory point development cards
* **totalResourceCards** - integer
  * How many resource cards the player has
* **totalDevelopmentCards** - integer
  * How many development cards the player has
* **hasLargestArmy** - bool
* **hasLongestRoad** - bool
* **remainingSettlements** - integer
  * Number of settlements the player has left to use
* **remainingRoads** - integer
  * Number of roads the player has left to use
* **embargoedPlayerColours** - array of PlayerColour
  * Colours of other players that this player has embargoed
* **victoryPoints** - integer
  * How many victory points the player has _including_ victory point development cards
* **resourceCards** - dictionary<ResourceType, integer>
  * The number of each type of resource card the player has
* **playableDevelopmentCards** - dictionary<DevelopmentCardType, integer>
  * The number of each type of development card the player has that _can_ be played this turn
* **onHoldDevelopmentCards** - dictionary<DevelopmentCardType, integer>
  * The number of each type of development card the player has that _cannot_ be played this turn

## Game
```
{
  "id": "a87a4fac-c0f9-49c3-81bf-f2cce49c9c82",
  "playerCount": 4,
  "currentPlayerColour": 2,
  "gameState": 0,
  "actions": [
    0
  ],
  "player": {
    "victoryPoints": 0,
    "resourceCards": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 0
    },
    "playableDevelopmentCards": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 0
    },
    "onHoldDevelopmentCards": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 0
    },
    "colour": 2,
    "knightsPlayed": 0,
    "visibleVictoryPoints": 0,
    "totalResourceCards": 0,
    "totalDevelopmentCards": 0,
    "hasLargestArmy": false,
    "hasLongestRoad": false,
    "remainingSettlements": 5,
    "remainingCities": 4,
    "remainingRoads": 15,
    "embargoedPlayerColours": []
  },
  "players": [
    {
      "colour": 2,
      "knightsPlayed": 0,
      "visibleVictoryPoints": 0,
      "totalResourceCards": 0,
      "totalDevelopmentCards": 0,
      "hasLargestArmy": false,
      "hasLongestRoad": false,
      "remainingSettlements": 5,
      "remainingCities": 4,
      "remainingRoads": 15,
      "embargoedPlayerColours": []
    },
    {
      "colour": 1,
      "knightsPlayed": 0,
      "visibleVictoryPoints": 0,
      "totalResourceCards": 0,
      "totalDevelopmentCards": 0,
      "hasLargestArmy": false,
      "hasLongestRoad": false,
      "remainingSettlements": 5,
      "remainingCities": 4,
      "remainingRoads": 15,
      "embargoedPlayerColours": []
    },
    ...
  ],
  "board": {
    "hexes": [
      {
        "point": {
          "x": 0,
          "y": 2
        },
        "resource": 5,
        "rollNumber": 9
      },
      {
        "point": {
          "x": 0,
          "y": 3
        },
        "resource": 6,
        "rollNumber": 0
      },
      ...
    ],
    "roads": [
      {
        "playerColour": -1,
        "firstPoint": {
          "x": 0,
          "y": 3
        },
        "secondPoint": {
          "x": 0,
          "y": 2
        }
      },
      {
        "playerColour": -1,
        "firstPoint": {
          "x": 1,
          "y": 2
        },
        "secondPoint": {
          "x": 1,
          "y": 1
        }
      },
      ...
    ],
    "settlements": [],
    "cities": [],
    "ports": [
      {
        "point": {
          "x": 2,
          "y": 0
        },
        "type": 1
      },
      {
        "point": {
          "x": 3,
          "y": 0
        },
        "type": 1
      },
      ...
    ]
  },
  "winner": null,
  "lastRoll": [
    5,
    1
  ],
  "largestArmyPlayer": null,
  "longestRoadPlayer": null,
  "remainingResourceCards": {
    "1": 19,
    "2": 19,
    "3": 19,
    "4": 19,
    "5": 19
  },
  "remainingDevelopmentCards": 25,
  "tradeOffer": {
    "isActive": false,
    "offer": {},
    "request": {},
    "rejectedBy": []
  }
}
```
* **id** - string
* **playerCount** - integer
* **currentPlayerColour** - PlayerColour
  * Colour of the player who's turn it is
* **gameState** - GameState
  * Used to give an indication of what actions can be performed
* **actions** - array of ActionType
  * An array of the actions the current player is allowed to perform
  * Only based on the current GameState. Does not check, for example, that the player _has_ a development card to play even if they are _allowed_ to play one
* **player** - DetailedPlayer
  * Detailed information for the player the request was sent by
* **players** - array of Player
  * Contains all players, including the player the request was sent by
* **board** - Board
  * Current state of the board
* **winner** - nullable PlayerColour
  * If someone has won the game, this will be not-null and the colour of the winning player
* **lastRoll** - array of integer
  * The two integers most recently rolled by the dice
* **largestArmyPlayer** - nullable PlayerColour
  * Colour of the player with the largest army
* **longestRoadPlayer** - nullable PlayerColour
  * Colour of the player with the longest road
* **remainingResourceCards** - Dictionary<ResourceType, integer>
  * Number of remaining resource cards for players to draw from
* **remainingDevelopmentCards** - integer
  * Total number of remaining development cards
* **tradeOffer** - TradeOffer
  * The trade offer, either active or inactive

## Hex
```json
{
  "point": {
    "x": 0,
    "y": 2
  },
  "resource": 4,
  "rollNumber": 12
}
```
* **point** - Point
  * Location of this hex on the board
* **resource** - ResourceType
  * The resource this hex produces when rolled
* **rollNumber** - integer
  * The roll number required for this hex to produce a resource

## Point
```json
{
  "x": 4,
  "y": 2
}
```
* **x** - integer
* **y** - integer

## Port
```json
{
  "point": {
    "x": 2,
    "y": 0
  },
  "type": 1
}
```
* **point** - Point
  * The building location that allows access to this port
* **type** - PortType
  * The type of trade this port allows when a player settles on it

## Road
```json
{
  "playerColour": -1,
  "firstPoint": {
    "x": 0,
    "y": 3
  },
  "secondPoint": {
    "x": 0,
    "y": 2
  }
}
```
* **playerColour** - PlayerColour
  * The colour of the player this road belongs to
* **firstPoint** - Point
  * One of the two building locations this road goes between
* **secondPoint** - Point
  * The other of the two building locations this road goes between

**NOTE**: The two points of the road are not in a particular order

## TradeOffer
```json
{
  "isActive": true,
  "offer": {
    "1": 0,
    "2": 0,
    "3": 2,
    "4": 0,
    "5": 0
  },
  "request": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  "rejectedBy": [
    1,
    3
  ]
}
```
* **isActive** - boolean
  * True if the trade offer is open to be accepted/rejected
* **offer** - Dictionary<ResourceType, integer>
  * The number of each type of resource the current player is offering to give
* **request** - Dictionary<ResourceType, integer>
  * The number of each type of resource the current player wants to receive
* **rejectedBy** - array of PlayerColour
  * Player colours who have rejected the offer, either manually or automatically via embargo

**NOTE**: Trade offers are automatically set to inactive if rejected by every player.

***

# Endpoints
## Create Game
**Route**

`POST`

**Request Body**
```json
{
  "playerCount": 3,
  "seed": 0
}
```
* **playerCount** - integer
  * Sets the number of players in the game
  * Must be either 3 or 4
* **seed** (optional) - nullable integer
  * Sets the board layout seed

**Success Response**

`200`

```json
{
  "gameId": "1bb8991d-a358-4d9d-b806-a2a8b8301287"
}
```
* **gameId** - string

## Get Game
**Route**

`GET {gameId}/{playerColour}`

**Success Response**

`200`

Returns a [Game](https://github.com/TheAbysmalKraken/CatanAPI/wiki/API-Reference/#game) object.

## Get Available Settlement Locations
**Route**

`GET {gameId}/{playerColour}/available-settlement-locations`

**Query Parameters**
* **isSetup** (optional) - boolean (default = true)
  * Set to true during the initial settlement placements (GamePhase 0 and 1)

**Success Response**

`200`

Returns an array of [Point](https://github.com/TheAbysmalKraken/CatanAPI/wiki/API-Reference/#point) objects.
```json
[
  {
    "x": 0,
    "y": 2
  },
  {
    "x": 0,
    "y": 3
  }
]
```

## Get Available Road Locations
**Route**

`GET {gameId}/{playerColour}/available-road-locations`

**Success Response**

`200`

Returns an array of [Road](https://github.com/TheAbysmalKraken/CatanAPI/wiki/API-Reference/#road) objects.
```json
[
  {
    "playerColour": -1,
    "firstPoint": {
      "x": 0,
      "y": 3
    },
    "secondPoint": {
      "x": 0,
      "y": 2
    }
  },
  {
    "playerColour": -1,
    "firstPoint": {
      "x": 1,
      "y": 2
    },
    "secondPoint": {
      "x": 0,
      "y": 2
    }
  }
]
```

## Get Available City Locations
**Route**

`GET {gameId}/{playerColour}/available-city-locations`

**Success Response**

`200`

Returns an array of [Point](https://github.com/TheAbysmalKraken/CatanAPI/wiki/API-Reference/#point) objects.
```json
[
  {
    "x": 0,
    "y": 2
  },
  {
    "x": 0,
    "y": 3
  }
]
```

## Build Settlement
**Route**

`POST {gameId}/build/settlement`

**Request Body**
```json
{
  "point": {
    "x": 2,
    "y": 3
  }
}
```
* **point** - Point

**Success Response**

`204`

## Build Road
**Route**

`POST {gameId}/build/road`

**Request Body**
```json
{
  "firstPoint": {
    "x": 2,
    "y": 3
  },
  "secondPoint": {
    "x": 3,
    "y": 3
  }
}
```
* **firstPoint** - Point
* **secondPoint** - Point

**Success Response**

`204`

## Build City
**Route**

`POST {gameId}/build/settlement`

**Request Body**
```json
{
  "point": {
    "x": 2,
    "y": 3
  }
}
```
* **point** - Point

**Success Response**

`204`

## Roll Dice
**Route**

`POST {gameId}/roll`

**Success Response**

`204`

## End Turn
**Route**

`POST {gameId}/end-turn`

**Success Response**

`204`

## Buy Development Card
**Route**

`POST {gameId}/buy/development-card`

**Success Response**

`204`

## Discard Resources
**Route**

`POST {gameId}/{playerColour}/discard-resources`

**Request Body**
```json
{
  "resources": {
    "0": 1,
    "1": 2,
    "2": 0,
    "3": 0,
    "4": 0
  }
}
```
* **resources** - Dictionary<ResourceType, integer>
  * A dictionary representing how many of each resource type the player wants to discard

**Success Response**

`204`

## Move Robber
**Route**

`POST {gameId}/move-robber`

**Request Body**
```json
{
  "moveRobberTo": {
    "x": 2,
    "y": 3
  }
}
```
* **moveRobberTo** - Point

**Success Response**

`204`

## Steal Resource
**Route**

`POST {gameId}/steal-resource`

**Request Body**
```json
{
  "victimColour": 2
}
```
* **victimColour** - PlayerColour
  * Colour of the player to steal from

**Success Response**

`204`

## Make Trade Offer
**Route**

`POST {gameId}/trade/player`

**Request Body**
```json
{
  "offer": {
    "0": 1,
    "1": 2,
    "2": 0,
    "3": 0,
    "4": 0
  },
  "request": {
    "0": 0,
    "1": 0,
    "2": 1,
    "3": 1,
    "4": 1
  }
}
```
* **offer** - Dictionary<ResourceType, integer>
  * A dictionary representing how many of each resource type the player wants to give away in the trade
* **request** - Dictionary<ResourceType, integer>
  * A dictionary representing how many of each resource type the player wants to receive from the trade

**Success Response**

`204`

## Trade With Bank
**Route**

`POST {gameId}/trade/bank`

**Request Body**
```json
{
  "resourceToGive": 3,
  "resourceToGet": 4
}
```
* **resourceToGive** - ResourceType
  * The type of resource the player is giving to the bank
  * Will trade at the best rate the player has available
* **resourceToGet** - ResourceType
  * The type of resource the player wants to receive

**Success Response**

`204`

## Embargo Player
**Route**

`POST {gameId}/{playerColour}/embargo-player`

**Request Body**
```json
{
  "playerColourToEmbargo": 2
}
```
* **playerColourToEmbargo** - PlayerColour

**Success Response**

`204`

## Remove Embargo
**Route**

`POST {gameId}/{playerColour}/remove-embargo`

**Request Body**
```json
{
  "playerColourToEmbargo": 2
}
```
* **playerColourToRemoveEmbargoOn** - PlayerColour

**Success Response**

`204`

## Respond to Trade Offer
**Route**

`POST {gameId}/trade/player/{accept}`

**Success Response**

`204`

## Cancel Trade Offer
**Route**

`POST {gameId}/trade/player/cancel`

**Success Response**

`204`

## Play Knight Card
**Route**

`POST {gameId}/play-development-card/knight`

**Success Response**

`204`

## Play Monopoly Card
**Route**

`POST {gameId}/play-development-card/monopoly`

**Request Body**
```json
{
  "resource": 3
}
```
* **resource** - ResourceType

**Success Response**

`204`

## Play Road Building Card
**Route**

`POST {gameId}/play-development-card/road-building`

**Request Body**
```json
{
  "firstRoadFirstPoint": {
    "x": 2,
    "y": 3
  },
  "firstRoadSecondPoint": {
    "x": 3,
    "y": 3
  },
  "secondRoadFirstPoint": {
    "x": 3,
    "y": 3
  },
  "secondRoadSecondPoint": {
    "x": 4,
    "y": 3
  }
}
```
* **firstRoadFirstPoint** - Point
* **firstRoadSecondPoint** - Point
* **secondRoadFirstPoint** - Point
* **secondRoadSecondPoint** - Point

**Success Response**

`204`

## Play Year of Plenty Card
**Route**

`POST {gameId}/play-development-card/year-of-plenty`

**Request Body**
```json
{
  "firstResource": 3,
  "secondResource": 4
}
```
* **firstResource** - ResourceType
* **secondResource** - ResourceType

**Success Response**

`204`
