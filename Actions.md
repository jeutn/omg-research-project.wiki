## Core Actions 
These are the fundamental operations in the game. WIP

| Action | Description |
|--------|-------------|
| DealCards(type, num) | Deal out _num_ number of _type_ cards into hand |
| ShuffleDeck | Randomise deck of cards |
| ClearDisplay | Clear market display of all cards; reset temporary state |
| DrawCards | Draw one card at a time from the shuffled deck |
| DiscardCard | Move card back into the deck |
| SelectWorker | Select between Sloppy Worker or Efficient Worker |
| AssignWorker | Select a building from building site to assign worker for production |
| SelectBuilding | Select a building from building site for production |
| SelectBuildingToBuild | Select a building from hand to build after production, building is initially hidden to other players |
| BuildBuilding | Add building onto buildings site making it available for future production |
| HireAssistant | Pay 2 coins worth of goods to hire an assistant, only allowed if player has required pre-requisite buildings (random) |
| ProduceGoods | Use resources and buildings to produce goods with a corresponding coins value |
| UpdateGoodsInventory | Update player's amount of each resource and corresponding coins value |
| PayCoins | Pay for items using goods with its corresponding coins value |
| UpdateCoins | Update player's coins inventory | 
| ReplaceHand | Refresh player hand with new cards of the same amount |
| | |
| | |
