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

1. Initial hand/game set-up (each player receives 1 Charburner, 1 Worker, shared tableau remains empty for now)

| | |
|---------------|-|
| **Mechanic**  | DEAL predefined starting cards to each player (1 Charburner, 1 Worker) from the deck; initialise shared tableau as empty |
| **Dynamic**   | Creates equal starting conditions; players begin with identical capabilities* |
| **Aesthetic** | Signals beginning of the game |

*While starter cards are the same, the Charburner may require different types of resources but still the same amount all around


