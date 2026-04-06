## Core Actions 
These are the fundamental operations in the game. WIP

| Action | Description |
|--------|-------------|
| DealCards(type, num) | Deal out _num_ number of _type_ cards into hand |
| ShuffleDeck | Randomise deck of cards |
| ClearDisplay | Clear market display of all cards; reset temporary state |
| DrawCard | Draw one card at a time from the shuffled deck |
| RevealCard | Reveal card to tableau |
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
| SelectPlayer | Choose one player from a list of active players |
| CheckSun | Check the condition if 2 half-suns have appeared on the market display |
| MoveAssistant | Move assistant to work in another building after paying 2 coins |
| ConsumeResources | Activate and assist in production of goods by paying with resources from hand |
| ProductionChain | Produce extra goods by paying _num_ amount of required production chain resources |
| UpdateBuildingSite | Add buildings, add assistant, clear buildings site |
| CheckEight | Check if any player has reached 8 buildings, if so trigger FinalRoundSignal |
| FinalRoundSignal | Visual cue to players that the final round will start after the current one ends, where all production chains will be used |
| GameEnd | Trigger CoinsToVP, UpdateTotalVP, IdentifyWinner; visual cue to players describing winner and total economy |
| UpdateTotalVP | Update amount of VPs per player when buildings and workers become active |
| CoinsToVP | Calculate total VPs from player's coins (5 coins = 1 VP), then UpdateTotalVP |
| IdentifyWinner | Determine player with highest amount of VPs at the end of game |
