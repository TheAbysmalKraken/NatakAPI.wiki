# Base URL
`https://dev-opencatan-api.azurewebsites.net/api/catan/`

# Authentication

# Errors
```json
{
  "statusCode": 404
  "message": "Game not found with specified identifier.",
  "type": "Catan.GameNoFound"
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
* -1 (no colour/unowned)
* 0
* 1
* 2
* 3

## ResourceType
* 0 - None
* 1 - Lumber
* 2 - Brick
* 3 - Wool
* 4 - Grain
* 5 - Ore

## HexType
* 1 - Forest
* 2 - Hill
* 3 - Pasture
* 4 - Field
* 5 - Mountain
* 6 - Desert

## DevelopmentCardType
* 1 - Knight
* 2 - Road Building
* 3 - Year of Plenty
* 4 - Monopoly
* 5 - Victory Point

## PortType
* 1 - Lumber
* 2 - Brick
* 3 - Wool
* 4 - Grain
* 5 - Ore
* 6 - Three-to-one

## GamePhase
* 0 - First round of setup
* 1 - Second round of setup
* 2 - Main game

## GameSubPhase
* 0 - Build settlement
* 1 - Build road
* 2 - Roll dice OR play development card
* 3 - Roll dice
* 4 - Trade OR build
* 5 - Play turn
* 6 - Move robber after rolling a 7
* 7 - Move robber after playing a knight card before rolling
* 8 - Move robber after playing a knight card after rolling
* 9 - Steal a resource after rolling a 7
* 10 - Steal a resource after playing a knight card before rolling
* 11 - Steal a resource after playing a knight card after rolling
* 12 - Discard resources
* 13 - Build first road from a road building card
* 14 - Build second road from a road building card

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
```json
```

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
### Request Body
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

### Success Response
```json
{
  "gameId": "1bb8991d-a358-4d9d-b806-a2a8b8301287"
}
```
* **gameId** - string

## Get Game

## Get Available Settlement Locations

## Get Available Road Locations

## Get Available City Locations

## Build Settlement

## Build Road

## Build City

## Roll Dice

## End Turn

## Buy Development Card

## Discard Resources

## Move Robber

## Steal Resource

## Make Trade Offer

## Trade With Bank

## Embargo Player

## Respond to Trade Offer

## Play Knight Card

## Play Monopoly Card

## Play Road Building Card

## Play Year of Plenty Card
