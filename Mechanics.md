# Overview
This page defines the core systems that drive gameplay, including round flow, production logic, resource usage, and player decision-making.
The game operates as a phase-based system, where players:
<br>
Draw cards #1 (Market Display Opens - Sunrise) → Plan actions → Draw cards #2 (Market Display Closes - Sunset) → Resolve actions (production begins) 

## Setup 
- Player is dealt 1 Charburner + 1 Main Worker
- Assistants are placed on the side of tableau
- Player is dealt 5 cards into their hand
- Player is dealt 7 cards to be put on Charburner (represents Goods)

## Round Structure
Each round consists of 4 phases executed in order.

### Phase 1 — Draw Phase #1 (Market Display opens - Sunrise)
Step 1: Set-up
- Each player is dealt 2 cards from the deck into their hand
Step 2: Market Display opens (Sunrise)
- Cards are drawn from the deck and placed onto the tableau
- Stop when 2 Half Sun symbols are revealed

Notes:
- This is the primary way players gain new resources and options

Cards drawn to player hands may be used as:
- Buildings
- Resources
- Economic resource

### Phase 2 — Planning Phase
Step 1: Player Decisions

Each player simultaneously performs:
1. Select Worker Mode
Choose one of either Efficient Worker or Sloppy Worker
2. Assign Worker
Select a building to activate for production
3. Optional Action 
Place a building card face down (queued for construction)
OR
Hire an Assistant (pay a cost and assign assistant to an existing building)

Notes:
- All decisions are locked in before Phase 3
- No changes after this phase

### Phase 3 — Draw Cards #2 (Market Display Closes - Sunset)
- Continue drawing cards onto the tableau
- Stop when 2 additional Half Sun symbols appear

Result:
- All revealed cards form the Market Display, or inventory of available resources for players

### Phase 4 — Resolution Phase / Production 
- This is where all game logic / player actions are executed

**Resource Aggregation**
Available resources are pooled from:
- Player hand
- Market Display

**Production Resolution Order**
Production is resolved in a strict order:

Step 1: Initial Production
- Condition: Required resources are available
- Effect: Consume required resources
- Produce: Goods Produced, Produced Goods Value (Coins)

Step 2: Linked Production Chain
- Condition: Base Production Chain succeeded, additional resources are available
- Effect: Produce additional Goods

Step 3: Assistant Bonus
- Condition: Assistant assigned to building
- Effect: Produce additional Goods

**Apply Production Output**
Add produced goods to:
- Player inventory

**Building Construction**
Condition: Player queued a building in Phase 2
Effect: Pay Cost to Build (in Coins), move building to player’s Building Site (face up)

### Worker Mode Effect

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

## Game End
- Trigger: Any player reaches 8 Buildings
- Final Round: Complete the current round
- Play one additional round
- Tally VPs, player with the highest wins

## Core Actions 
These are the fundamental operations in the game.

Action List (not exhaustive)
* SHUFFLE — randomise deck
* DEAL — distribute cards
* DRAW — take card from deck
* DISCARD — move card to back into deck
* BUILD — construct building
* PRODUCE GOODS — execute production
* HIRE ASSISTANT — recruit assistant
* SELECT BUILDING - select production building
* SELECT WORKER MODE — choose Efficient/Sloppy Worker
* CLEAR — reset temporary state
* REPLACE HAND (if used) — refresh player hand

# Analysis using MDA Framework

## Summary
The Mechanics-Dynamics-Aesthetics (MDA) Framework describes a methodology to analyse game design and development, presented by Hunicke et. al. (2001). It helps with understanding the relationship between Mechanics (the components/actions of the game), Dynamics (the run-time behaviour of the mechanics acting on player inputs) and Aesthetics (the emotional responses from the player). 

### Phase 0: Set-up

01. Initial hand/game set-up (each player receives 1 Charburner, 1 Worker, shared tableau remains empty for now)

| | |
|---------------|-|
| **Mechanic**  | Deal predefined starting cards to each player (1 Charburner, 1 Worker) from the deck; initialise shared tableau as empty |
| **Dynamic**   | Creates equal starting conditions; players begin with identical capabilities* |
| **Aesthetic** | Signals beginning of the game |

*While starter cards are the same, the Charburner may require different types of resources (but same amount per player) to start production

Actions invoked:
* DealCards(type, num)
* ClearTable

02. Shuffle cards and deal 5 random Building cards into each player hand, deal 7 Goods into each player's Charburner

| | |
|---------------|-|
| **Mechanic**  | Shuffle the deck and deal 5 random Building cards to each player’s hand; DEAL 7 Goods cards into each player's Charburner |
| **Dynamic**   | Adds randomness with starting resources (Buildings and Goods) to start planning and strategising; creates diversity in early game options |
| **Aesthetic** | Randomness adds an element of surprise and variety |

Actions invoked:
* ShuffleDeck
* DealCards(type, num)

03. Choose a player to go first and act as 'active player'

| | |
|---------------|-|
| **Mechanic**  | Select a player to act as 'host' or 'active player' for this round; establish clockwise turn order for action resolution |
| **Dynamic**   | Introduces structured turn-taking and pacing; decision-making temporarily in the active player's power; creates anticipation and downtime for others while they observe and plan |
| **Aesthetic** | Sense of order and clarity; anticipation while waiting for turns |

Actions invoked:
* SelectPlayer(players[])

### Phase 1 - Preparation (Draw Cards #1 - Market Display opens for sunrise)

04. Players can choose to replace their hand with new cards of the same amount

| | |
|---------------|-|
| **Mechanic**  | Allow players to discard their entire hand and draw the same number of replacement cards (optional action) |
| **Dynamic**   | Enables chance and risk management; players can mitigate poor draws but sacrifice current options; introduces a trade-off between certainty and potential improvement |
| **Aesthetic** | Control over randomness (expression); tension from risk–reward decision (challenge); hope/excitement by seeking better outcomes (sensation of 'luck') |

Actions invoked:
* ReplaceHand

05. (Market Display opens) Draw cards onto tableau until 2 half-suns appear

| | |
|---------------|-|
| **Mechanic**  | Reveal cards from the deck into the shared tableau until 2 half-sun symbols appear (partial market reveal; remaining cards stay hidden for later phase) |
| **Dynamic**   | Creates incomplete information about total resource inventory; forces players to make production/build decisions under uncertainty; encourages risk assessment and probabilistic thinking about what may appear later |
| **Aesthetic** | Tension from uncertainty (challenge); anticipation of future reveals; excitement/hope when committing to a plan without full information (sensation) |

Actions invoked:
* DrawCard(deck)
* RevealCard
* CheckSun(half-sun symbols == 2)

06. Players choose a building for production

| | |
|---------------|-|
| **Mechanic**  | Allow each player to select one building card to activate for production this round |
| **Dynamic**   | Forces commitment under incomplete information; players must evaluate between available resources vs potential future supply; differentiation in player strategies based on risk taken |
| **Aesthetic** | Tension from committing to a choice (challenge); sense of agency and planning (expression); anticipation of outcome for full market reveal |

Actions invoked:
* SelectBuildingForProduction(hand)

07. Players choose worker type 

| | |
|---------------|-|
| **Mechanic**  | Allow each player to choose a worker type (Sloppy Worker or Efficient Worker) to assign to the selected building for production |
| **Dynamic**   | Introduces a risk–reward trade-off, Efficient Worker increases reliability but require more resources, while Sloppy Worker allows flexibility at reduced efficiency; players adjust choices based on expected resource availability |
| **Aesthetic** | Tension from risk–reward trade-off (challenge); control in tailoring strategy (expression); anticipation of whether the chosen worker will succeed (sensation) |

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

**template**
| | |
|---------------|-|
| **Mechanic**  | |
| **Dynamic**   | |
| **Aesthetic** | |

