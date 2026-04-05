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

05. (Sunrise - Market Display opens) Draw cards onto tableau until 2 half-suns appear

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
| **Mechanic**  |  |
| **Dynamic**   |  |
| **Aesthetic** |  |

Actions invoked:
* SelectBuildingToBuild(building, cost)
* AddBuildingToTableau(player, building)

**template**
| | |
|---------------|-|
| **Mechanic**  |  |
| **Dynamic**   |  |
| **Aesthetic** |  |

Actions invoked:
*


