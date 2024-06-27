# API Reference

## Base URL
`https://dev-opencatan-api.azurewebsites.net/api/catan/`

## Authentication

## Errors

***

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
* **playerColour** - int
  * Colour of player who owns the building
* **point** - Point
  * Coordinates of the building

## Player

## DetailedPlayer

## Game

## Hex

## Point
```json
{
  "x": 4,
  "y": 2
}
```
* **x** - int
* **y** - int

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
* **playerCount** - int
  * Sets the number of players in the game
  * Must be either 3 or 4
* **seed** (optional) - nullable int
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
