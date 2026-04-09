# Overview
For a summary of the gameplay loop, see [[Gameplay]]. This page details the mechanics featured in the game which will be translated in a digital implementation. 

See [[Actions]] for a list of possible game actions.

# Analysis using MDA Framework

## Summary
The Mechanics-Dynamics-Aesthetics (MDA) Framework describes a methodology to analyse game design and development, presented by Hunicke et. al. (2001). It helps with understanding the relationship between Mechanics (the components/actions of the game), Dynamics (the run-time behaviour of the mechanics acting on player inputs) and Aesthetics (the emotional responses from the player). 

### Phase 0: Set-up

01. Initial hand/game set-up (each player receives 1 Charburner, 1 Worker, shared tableau remains empty for now)

| | |
|---------------|-|
| **Mechanic**  | Deal predefined starting cards to each player (1 Charburner, 1 Worker) from the deck; initialise shared tableau as empty |
| **Dynamic**   | Creates equal starting conditions; players begin with identical capabilities* |
| **Aesthetic** | Creates a sense of clarity and readiness, as players recognise a fair starting point and begin thinking about possible strategies |

*While starter cards are the same, the Charburner may require different types of resources (but same amount per player) to start production

Actions invoked:
* DealCards(type, num)
* ClearTable

02. Shuffle cards and deal 5 random Building cards into each player hand, deal 7 Goods into each player's Charburner

| | |
|---------------|-|
| **Mechanic**  | Shuffle the deck and deal 5 random Building cards to each player’s hand; DEAL 7 Goods cards into each player's Charburner |
| **Dynamic**   | Adds randomness with starting resources (Buildings and Goods) to start planning and strategising; creates diversity in early game options |
| **Aesthetic** | Evokes curiosity and anticipation as players discover their starting options and consider potential directions for individual gameplay |

Actions invoked:
* ShuffleDeck
* DealCards(type, num)

03. Choose a player to go first and act as 'active player'*

| | |
|---------------|-|
| **Mechanic**  | Select a player to act as 'host' or 'active player' for this round; establish clockwise turn order for action resolution |
| **Dynamic**   | Introduces structured turn-taking and pacing; decision-making temporarily in the active player's power; creates anticipation and downtime for others while they observe and plan |
| **Aesthetic** | Creates anticipation and attentiveness, as players prepare to act or observe others before their turn |

Actions invoked:
* SelectPlayer(players[])

*NB: In the physical board game, the turn structure and 'active' player describes the player who will 'host' or narrate for that round. All other actions are performed simultaneously. In a digital version, this may be automated to reduce load on the player, as these activities are considered 'housekeeping'. Therefore, when digitising, this mechanic may be chosen to be omitted. 

### Phase 1 - Preparation (Draw Cards #1 - Market Display opens for sunrise)

04. Players can choose to replace their hand with new cards of the same amount (optional)

| | |
|---------------|-|
| **Mechanic**  | Allow players to discard their entire hand and draw the same number of replacement cards (optional action) |
| **Dynamic**   | Enables chance and risk management; players can mitigate poor draws but sacrifice current options; introduces a trade-off between certainty and potential improvement |
| **Aesthetic** | Creates tension and a sense of control, as players decide whether to risk their current hand for a potentially better one |

Actions invoked:
* ReplaceHand

05. (Market Display opens) Draw cards onto tableau until 2 half-suns appear

| | |
|---------------|-|
| **Mechanic**  | Reveal cards from the deck onto the shared tableau until 2 half-sun symbols appear (partial market reveal; remaining cards stay hidden for later phase) |
| **Dynamic**   | Creates incomplete information about total resource inventory; forces players to make production/build decisions under uncertainty; encourages risk assessment and probabilistic thinking about what may appear later |
| **Aesthetic** | Evokes uncertainty and anticipation, as players react to partial information and speculate about what might appear next |

Actions invoked:
* DrawCard(deck)
* RevealCard
* CheckSun(half-sun symbols == 2)

06. Players choose a building for production

| | |
|---------------|-|
| **Mechanic**  | Allow each player to select one building card to activate for production this round |
| **Dynamic**   | Forces commitment under incomplete information; players must evaluate between available resources vs potential future supply; differentiation in player strategies based on risk taken |
| **Aesthetic** | Creates tension and commitment, as players lock in a choice without knowing the full outcome, anticipation for the final market reveal |

Actions invoked:
* SelectBuildingForProduction(hand)

07. Players choose worker type 

| | |
|---------------|-|
| **Mechanic**  | Allow each player to choose a worker type (Sloppy Worker or Efficient Worker) to assign to the selected building for production |
| **Dynamic**   | Introduces a risk–reward trade-off, Efficient Worker increases reliability but require more resources, while Sloppy Worker allows flexibility at reduced efficiency; players adjust choices based on expected resource availability |
| **Aesthetic** | Produces a feeling of caution decision-making, balancing safety against flexibility and risk |

Actions invoked:
* SelectWorker([efficient, sloppy])
* AssignWorkerToBuilding(worker, building)

08. (OPT) Choose a building from player hand to build this round after production

| | |
|---------------|-|
| **Mechanic**  | Allow players to optionally select and construct one building from their hand by paying its cost after production; place the chosen building face-down on the player’s tableau |
| **Dynamic**   | Introduces hidden information to all players; players invest resources for future benefit while obscuring their strategy from others|
| **Aesthetic** | Sense of secrecy and anticipation (fantasy); strategic planning under uncertainty (challenge) |

Actions invoked:
* SelectBuildingToBuild(building, cost)
* AddBuildingToTableau(player, building)

09. (OPT) Move an assistant (if in use) to another building by paying 2 coins

**template**
| | |
|---------------|-|
| **Mechanic**  | Allow players to optionally move an assistant from one building to another by paying 2 coins. Assistant must be active for this to be allowed. |
| **Dynamic**   | Enables reallocation of production support; allows players to adapt their production based on changing needs |
| **Aesthetic** | Sense of control and flexibility (expression); strategic optimisation (challenge); satisfaction from improving efficiency (fantasy) |

Actions invoked:
* SelectAssistant
* MoveToBuilding(building)
* PayCoins(num)

### Phase 3 - Resource Finalisation (Draw Cards #2 - Market Display closes for sunset)

10. (Sunset - Market Display closes) Draw cards onto tableau until 2 half-suns appear

| | |
|---------------|-|
| **Mechanic**  | Reveal additional cards from the deck into the shared tableau until 2 half-sun symbols appear (completing the market display) |
| **Dynamic**   | Completes previously hidden information; resolves uncertainty from earlier decisions; determines resource availability for production outcomes |
| **Aesthetic** | Resolution of tension (sensation); excitement or disappointment based on outcomes (challenge); surprise from final reveal |

Actions invoked:
* DrawCard(deck)
* RevealCard
* CheckSun(half-sun symbols == 2)

### Phase 4 - Production

11. Successfully produce goods 

| | |
|---------------|-|
| **Mechanic**  | If player has enough required goods, resolve production to generate output goods depending on worker type (efficient vs sloppy); receive 1 or 2 goods depending on worker type. Resource inventory will come from player hand + market display + any market offices in play per player. Discard cards if resources played from player hand. Receive goods into player inventory, update total coins value|
| **Dynamic**   | Rewards accurate prediction and resource management |
| **Aesthetic** | Satisfaction from successful planning (challenge); sense of progression (fantasy); reward and payoff after uncertainty (sensation) |

Actions invoked:
* ConsumeResources(tableau, optional hand)
* ProduceGoods(worker type, building)
* UpdateGoodsInventory
* UpdateCoins

12. Fail to produce goods

| | |
|---------------|-|
| **Mechanic**  | If required goods are not available in the shared tableau or player hand, production fails and no output is generated, player turn is passed |
| **Dynamic**   | Punishes poor prediction or risk-taking; reinforces importance of planning under uncertainty |
| **Aesthetic** | Frustration or disappointment (challenge); tension from risk not paying off; learning through failure |

Actions invoked:

13. Produce goods with building production chain

| | |
|---------------|-|
| **Mechanic**  | Invoked after initial production has commenced. Use extra resources from hand or market display to produce additional goods. Output goods from other buildings can also be used. Receive goods, update goods inventory and total coins value |
| **Dynamic**   | Rewards efficient building order and planning |
| **Aesthetic** | Satisfaction from creating efficient combos (challenge); sense of progression and engine-building (fantasy); reward from optimisation and synergy (expression) |

Actions invoked:
* ProductionChain
* UpdateGoodsInventory
* UpdateCoins

14. (OPT) If assistant has been hired, produce goods with assistant after main worker has finished

| | |
|---------------|-|
| **Mechanic**  | Allow players to optionally trigger an additional production using a hired assistant after the main worker resolves production. Update goods inventory and total coins value |
| **Dynamic**   | Enables chained production and increased efficiency; rewards prior investment in assistants |
| **Aesthetic** | Satisfaction from optimisation and combos (challenge); sense of efficiency and growth (fantasy); reward from strategic investment (expression) |

Actions invoked:
* ConsumeResources(tableau, optional hand)
* ProduceGoods(worker type, building)
* UpdateGoodsInventory
* UpdateCoins

15. (OPT) Build building (if chosen previously to build one) by paying >= cost required. Forfeit card if choosing to not build

| | |
|---------------|-|
| **Mechanic**  | Allow players to resolve a previously selected building, either pay >= required cost to construct it or forfeit (discard) the card if choosing not to build. The discarded card goes back into the deck. |
| **Dynamic**   | Enforces consequences for earlier decisions; encourages careful planning before selecting builds |
| **Aesthetic** | Tension from commitment resolution (challenge); regret or loss when forfeiting (sensation); satisfaction when successfully completing a build (fantasy) |

Actions invoked:
* AddBuilding(building)
* PayCoins

16. Finalise and end production

| | |
|---------------|-|
| **Mechanic**  | Complete the production phase by adding produced goods to inventory, updating newly built buildings and inventories |
| **Dynamic**   | Consolidates all production outcomes; resets the game state for the next round |
| **Aesthetic** | Sense of closure and progression (fantasy); satisfaction from completed production cycles (expression); anticipation for the next round (sensation) |

Actions invoked:
* UpdateGoodsInventory
* UpdateBuildingSite
* UpdateCoins

17. Clear the market display

| | |
|---------------|-|
| **Mechanic**  | Remove all cards from the shared market display, return to deck |
| **Dynamic**   | Resets the market for the next round; ensures no carry-over of resources and allows for new cards to be dealt in next round |
| **Aesthetic** | Sense of transition and clean slate (fantasy); anticipation for the next round’s market (sensation) |

Actions invoked:
* ClearDisplay

### Game End

18. Signal to play one more round if any player has reached 8 buildings 

| | |
|---------------|-|
| **Mechanic**  | Check if any player has reached 8 buildings; if yes then trigger signal that one final round (after current one finishes) will be played before game end |
| **Dynamic**   | Triggers endgame condition; creates urgency for remaining players to maximise actions |
| **Aesthetic** | Tension and excitement from impending game end (challenge) |

Actions invoked:
* CheckEight
* FinalRoundSignal

19. Produce with all production chains

| | |
|---------------|-|
| **Mechanic**  | Resolve production across buildings for all players, including chained production for all buildings regardless of if there is a worker active. Receive goods and update goods inventory, total coins value |
| **Dynamic**   | Enables full building activation; rewards strategic planning from previous rounds |
| **Aesthetic** | Satisfaction from seeing production run at full capacity (fantasy); accomplishment from optimisation (expression) |

Actions invoked:
* ProductionChain
* ProduceGoods
* UpdateGoodsInventory
* UpdateCoins

20. At the end of final round, tally VPs across all players and convert using remaining coins 

| | |
|---------------|-|
| **Mechanic**  | At the end of the final round, calculate each player’s victory points from buildings and convert any remaining coins into additional points; update total VPs for each player |
| **Dynamic**   | Determines the winner; rewards careful resource management throughout the game |
| **Aesthetic** | Excitement and suspense as results are revealed (sensation); satisfaction or disappointment depending on outcome (expression) |

Actions invoked:
* CalculateVPFromBuildings
* ConvertCoinsToVP
* UpdateTotalVP

21. Notify winner by choosing player with the highest amount of VPs

| | |
|---------------|-|
| **Mechanic**  | Compare total victory points of all players and identify the player with the highest score as the winner |
| **Dynamic**   | Resolves the game outcome; provides closure to competition; finalises rankings among players |
| **Aesthetic** | Sense of achievement for the winner (fantasy); clarity and completion of the game (expression) |

Actions invoked:
* IdentifyWinner

# Gameplay systems 

### Player Decisions
1. Choosing a Worker Mode
<br> Players decide between:
- Efficient Worker (safer, more reliable production)
- Sloppy Worker (riskier, but potentially more flexible)

2. Selecting Buildings to Activate
Players choose which building to run this round.
This decision depends on:
- Available resources
- Market uncertainty

3. Build vs Hire Assistant
Players must choose between:
* Building a new building, allowing for expansion of production and goods OR
* Hiring an assistant, which can help improve short-term output

## Market Uncertainty
A key part of gameplay is unpredictability.
The market is revealed gradually and players must commit before full information is known

This creates:
* Risk management decisions
* Strategic guessing

## Worker Mode Effect

| Mode | Effect |
|------|--------|
| Efficient Worker | Higher reliability (more consistent production) |
| Sloppy Worker | Lower reliability (higher risk) |

## Economy System
Coins: Represent economic value
Used for: Building costs, measuring production output
- Each good produced has a corresponding monetary value (coins). When paying for buildings with a certain coins value, pay the corresponding amount with goods. 

Victory Point Conversion
- 5 Coins = 1 Victory Point
- Calculated at end of game

## Randomness System

Randomness is introduced from:
- Card draws from deck
Affects:
- Resource availability
- Market composition

| Area | Visibility |
|----|----|
| Hand | Private |
| Market Display | Public |
| Deck | Hidden |

**template**
| | |
|---------------|-|
| **Mechanic**  | |
| **Dynamic**   | |
| **Aesthetic** | |

