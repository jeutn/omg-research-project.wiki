# Components

## Cards

The game and gameplay are made up entirely of cards. The cards can be divided into two groups, whether they produce goods or not. 

| **Production Cards** | **Non-Production Cards** |
|----------------------|--------------------------|
| Charburner           | Buildings - Market Office |
| Buildings            | Worker                   |
|                      | Assistant                |

The Building cards can also represent Resource cards.
The backs of all Building cards also represent Goods, produced from the buildings. They have a specific economic value depending on which building they were produced from. 

### Building Cards

**Properties**

| Everything else | Charburner | Market Office | GlassMaker |
|-----------------|------------|---------------|------------|
| Coins to build<br/>Victory Point value<br/>Resource type<br/>Production input<br/>Production output(goods)<br/>Production chain<br/>Goods value| Production input<br/>Production output(Goods)<br/>Production chain<br/>Goods value| Coins to build<br/>Victory Point value<br/>Resource type | Coins to build<br/>Victory Point value<br/>Resource type<br/>Production input<br/>Production output(goods)<br/>Goods value |

**Property conditions**
* Cost to build (min:2, max:20)
* Victory Point value (min:2, max:4)
* Resource type (list: wood, stone, clay, grain, wool)
* Production input (2 resource types, each min:1, max:4; glassmaker: any 12 resources)
* Production output (goods) (dependent on building type)
* Production chain (min:1, max:2 resources and/or goods)
* Goods value (min:1, max:8)

**Production output (goods)**
| Resource type | Building | Goods | Goods Value | 
|---------------|----------|-------|-------------|
|      | charburner | coal | 1 | 
| wood | tool maker | tools | 6 |
|      | cooperage | barrel | 5 |
|      | sawmill | planks | 2 | 
|      | iron smelter | iron | 3 |
|      | window manufacturer | windows | 5 | 
|      | glassmaker | glass | 4 |
| grain | mill | flour | 2 | 
|       | bakery | bread | 4 | 
|       | shoemaker | shoes | 8 | 
|       | food factory | foodstuff | 8 | 
| clay | cattle ranch | cattle | 3 |
|      | brick manufacturer | brick | 2 |
|      | tannery | leather | 6 | 
| wool | tailor's shop | clothes | 4 |
|      | weaving mill | fabric | 3 | 
|      | butcher | meat | 7 | 

### Resource Cards
The Building cards can be chosen to represent a Resource Type (wood, stone, clay, grain, wool). If played as a Resource Type, it has no other properties. 

### Market Office
- Considered a Building card, but adds extra benefits and/or possible gameplay
Properties
- Resource Type (Stone)
- Adds extra cards to hand OR adds extra resource to Market Display

Notes:
Still treated as a Building for construction and scoring
Effects trigger based on game rules (define in mechanics section)

### Worker
Properties
- Sloppy Worker OR Efficient Worker (player must choose during Phase 2)

### Assistant
- Assistants can be hired to work on extra buildings, and conditions for buildings must be satisfied in order to hire one
Properties
- Cost to hire
- Victory Point Value

## Player

### Properties
- Hand (cards available for building, or resources) (min: 1 (charburner), max: 8)
- Worker (sloppy or efficient)
- Assistants (if active)
- Buildings Site (active buildings)
- Inventory (goods by type and quantity)
- Economy (total coins and Victory Points)

### Actions
| **Action**     | **Description** |
|--------------  |-----------------|
| SelectWorker   | Select Sloppy Worker or Efficient Worker |
| AssignWorker   | Assign worker to Building |
| Build          | Select Building from hand to build after production of goods |
| SelectBuilding | Select Building to produce goods from |
| | |

**Action Notes (for digitisation)**
- Actions are declared during planning and resolved later
- Players act simultaneously, not turn-based in this phase

## Market Display
Shared area representing available resources each round.

Properties:
- Contains revealed cards from the deck
- Updated during Dawn Phase and Dusk Phase
Function:
- Provides available goods for production
- Introduces probabilistic outcomes (uncertain supply)

### Actions
| **Action**     | **Description** |
|--------------  |-----------------|
| Clear   | Reset Market Display |
| Sunrise   | Draw cards until 2 half suns appear |
| Sunset          | Draw cards until 2 half suns appear |
| | |
| | |

## Relationships Between Components
- Cards -> define all gameplay elements
- Buildings -> produce goods using Market + Inventory
- Workers / Assistants -> enable production
- Market Display -> defines available resources
- Player Actions -> determine what gets resolved





