# API Reference

## Base URL
`https://dev-opencatan-api.azurewebsites.net/api/catan/`

## Authentication

## Errors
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

## PlayerColour
Type: integer
Possible values:
* 0
* 1
* 2
* 3

## ResourceType

## DevelopmentCardType

## Board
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

## Hex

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

## Road

## TradeOffer

***

## Create Game
### Body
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

### Response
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
