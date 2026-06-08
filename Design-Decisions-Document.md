# 6.1 Overview
This section documents the major design decisions made when translating the board game Oh My Goods! into a digital implementation using the Unity game engine. The scope of the project is limited to the base game, with a focus on how core mechanics are represented digitally and how interface design influences strategy visibility and player decision-making. Each decision records the problem context, chosen solution, rationale, and alternatives considered.

# 6.2 Constraints and assumptions  
| ID | Constraint/Assumption | Affected components |
|----|-----------------------|---------------------|
|6.2.1 | Implementation limited to the base game only | Gameplay systems, card database |
|6.2.2 | No networking, players co-located | Turn system, UI, player data |
|6.2.3 | System developed in Unity using object-oriented components | Architecture design |
|6.2.4 | Project focuses on strategy and decision-making visibility | UI, UX design | 

# 6.3 Pass-and-play model 
With the constraint of no networking, the game will be implemented using a pass-and-play gameplay style, where play is done on one screen and shared between players. The challenge will come from making sure necessary information is hidden from other plays. The implementation separates shared game information (such as the market row and buildings) from private player information (such as hand cards). This distinction ensures that strategic planning is based on visible information only, while maintaining hidden decision-making elements between players. The multiplayer gameplay will need to be handled using a carefully designed interface.

# 6.4 Design Decisions
## A: Set-up

### A01. Number of players

| | |
|-|-|
| **Context** | The physical game supports up to 4 players, which would require dynamic player management |
| **Decision** | The digital implementation will support two players only |
| **Rationale** | BoardGameGeek recommends two players as an optimal configuration for Oh My Goods!. Restricting the player count simplifies implementation and allows the project to focus on analysing decision visibility rather than multiplayer scalability |
| **Development Impact** | Turn management only needs to track Player 1 and Player 2; UI layout can assume a two-player structure |
| **Alternatives Considered** | Support a range of 2–4 players (closer to the physical game); implement an NPC/bot opponent - these were not pursued because they increase complexity without contributing directly to the research focus |

### A02. Multiplayer without networking

| | |
|-|-|
| **Context** | Digital multiplayer typically requires networking infrastructure to synchronise game states across devices |
| **Decision** | Multiplayer will be implemented using a pass-and-play model on a single device - each player takes turns on the same device and a transition screen hides private information between turns |
| **Rationale** | Avoids implementing networking infrastructure; keeps development focused on core gameplay mechanics |
| **Development Impact** | Turn management must control which UI elements are visible, private information must be temporarily hidden between turns |
| **Alternatives Considered** | Online multiplayer using networking - these approaches require additional complexity such as state synchronisation and connection management |

**Use case**
<br>  Players are able to take turns on a single screen to complete actions and progress in gameplay. Components of the game that are visible at all time should be the same digitally. 

### A03. Hidden vs shared information design

| | |
|-|-|
| **Context** | The board game contains both shared information (buildings, market cards) and hidden information (player hands). In a digital interface, this must be enforced through UI and system logic |
| **Decision** | The implementation separates shared game state and private player state; shared information (market display, constructed buildings), hidden information (player hand, inventory and resources) |
| **Rationale** | Maintaining hidden information preserves the strategic uncertainty of the original game |
| **Development Impact** | Player interfaces must be carefully constructed, turn transitions must hide private player information; strategic decisions must be made using only publicly visible information, requiring players to infer opponent intentions rather than directly observing their resources |
| **Alternatives Considered** | |

**Use case**
<br> During a player's turn, the player should be able to see their own hand cards, their active buildings, the market display and the opponent's active buildings. Only the opponent's hand cards are hidden. When transitioning to the other player's turn, everything should be hidden.  

### A04. Player screen interaction system
| | |
|-|-|
| **Context** | Players need access to private information while preventing other players from seeing it during pass-and-play |
| **Decision** | Separate screens for each player, permanent side panels - these options either interrupt gameplay flow or make hidden information harder to manage, especially due to the real estate of the screen |
| **Rationale** | This provides a clear separation between private and shared game information while maintaining a compact interface within the pass-and-play |
| **Development Impact** | Need to program player 'zones' and ensure only necessary components are able to be manipulated within these zones |
| **Alternatives Considered** | Each player’s inventory and buildings are contained in a collapsible player tab at the bottom of the screen, the tab: The tab: expands when the active player swipes upward, collapses when the player ends their turn. The tab interface allows players to access their strategic resources while ensuring opponents cannot view them, maintaining hidden decision-making elements - this is difficult to implement because it risks hiding other information |

**Updated notes**
The tab system was too complicated in the end to preserve the same hidden and shared information visibility, and an interface with separate zones was implemented instead. These zones do not change or move, the game is played on one continuous screen without any expandable tabs or transition screens. 

### A05. Turn readiness / game flow clarity
 
| | |
|-|-|
| **Context** | In pass-and-play, players must clearly understand when their turn begins and ends |
| **Decision** | The interface displays a turn indicator showing the active player, along with Start Turn and End Turn controls |
| **Rationale** | Explicit turn signalling prevents confusion and ensures that players only perform actions during their valid turn window |
| **Development Impact** | Clear turn indicators must ensure players can focus on planning actions and evaluating available options rather than determining whose turn it is |
| **Alternatives Considered** | Automatic turn transitions; visual indicators without Start/End controls i.e full automation |

**Use case**
<br> 
When it is a player's turn, a 'Start Turn' banner will show along with a continue button. Clicking this button reveals the player's respective zones. When a player's turn has ended, an 'End Turn' banner will show. The system should record any required state changes and disables further actions for that player. 

### A06. Rule enforcement
| | |
|-|-|
| **Context** | Players in the physical game enforce rules themselves, in a digital implementation, rules must be handled automatically |
| **Decision** | A central game manager enforces rules and validates actions based on the current game state |
| **Rationale** | Centralising rule enforcement ensures consistent gameplay and prevents invalid actions |
| **Development Impact** | All player actions must be validated against the current game state and phase, UI feedback and visuals will inform players when actions are invalid; automated rule enforcement ensures players make decisions within valid strategic constraints, preventing accidental or invalid actions that could disrupt gameplay balance |
| **Alternatives Considered** | |

**Use case** 
<br> 
When a player does an action that is not specified in the rule book, the system will disallow it. 

### A07. Active player omittance
In the physical board game, the turn structure and 'active' player describes the player who will 'host' or narrate for that round. All other actions are performed simultaneously. This action his may be automated to reduce load on the player, as these activities are considered 'housekeeping'. This hosting has little impact on a player's decision-making or strategising during gameplay. Therefore, when digitising, this mechanic will be omitted.

| | |
|-|-|
| **Context** | In the physical game, the active player manages certain 'housekeeping' tasks during each round, such as narrating or shuffling the deck |
| **Decision** | This hosting role will be automated in the digital implementation |
| **Rationale** | Out of scope: the hosting mechanic does not significantly influence player strategy and mainly involves administrative actions, automating these tasks: reduces cognitive load on players, streamlines gameplay flow |
| **Development Impact** | The system handles card draws and phase transitions automatically, players interact only with decision-relevant mechanics |
| **Alternatives Considered** | Allowing for an active player cue, although what happens when a player isn't as familiar with the game? |

## B: Game start

### B01. Game round customisation

| | |
|-|-|
| **Context** | Players may want different game lengths depending on the session, in the physical game this is fixed, but a digital implementation can support flexible play durations |
| **Decision** | The game begins with a themed start screen where players can select the total number of rounds using a counter between 4 and 12 rounds |
| **Rationale** | A counter offers flexibility while remaining simple to implement within the UI system. Minimum of 4 rounds for substantial play experience, upper limit of 12 to ensure no infinite play (also 12 is at the cusp of 'too long' for a game - after initial user testing). Allowing players to adjust game length affects how long-term strategies are planned. Shorter games encourage faster economic development, while longer games allow more complex production chains and strategic investment |
| **Development Impact** | Game state must store the selected round count and trigger the end-game condition when the limit is reached |
| **Alternatives Considered** | Fixed round count matching the physical game; predefined short/medium/long presets rather than a counter |

**Use case**
<br> 
Players are able to customise the number of rounds that are played with a slider that appears before game start. 

### B02. Automated game initialisation

| | |
|-|-|
| **Context** | In the physical game, players must manually shuffle decks, distribute cards, and prepare starting resources. These setup actions provide players with immediate information about the starting state of the game (cards, assistants, and resources). This information must be generated and communicated through the system while ensuring the game begins in a valid and fair state  |
| **Decision** | Game will initialise automatically at the start of each session through a central game initialisation routine. This routine shuffles the deck, distributes starting resources, generates assistants, and prepares each player’s initial game state before the first round begins |
| **Rationale** | Automated setup reduces player workload, ensures rule consistency, and guarantees that the system begins in a valid game state. Consistent automated setup ensures all players begin from the same baseline conditions, allowing strategy to develop from gameplay decisions rather than differences in manual setup. The visibility of certain generated elements (such as assistants and market cards) provides players with early strategic information |
| **Development Impact** | Game Manager coordinates setup, including deck shuffling, resource allocation, and player state initialisation before gameplay begins |
| **Alternatives Considered** | A manual setup interface allowing players to draw cards and assign resources themselves |

**Update** While setup was seen to be 'housekeeping' or procedural actions, the acts of setting up the game board were integral to the physical game. Therefore this decision was improved to allow for partial automation and allow players to setup the game via buttons which foster interaction and engagement. 

### B03. Visible economic resources

| | |
|-|-|
| **Context** | Players must track economic resources such as coins and goods in order to plan production and building strategies |
| **Decision** | Economic resources (coins and goods) will be displayed publicly in the shared interface |
| **Rationale** | Visible resources allow players to anticipate opponent actions and evaluate economic strategies during gameplay |
| **Development Impact** | Resource values must be stored in the player state model and synchronised with shared UI elements so both players can view them at all times |
| **Alternatives Considered** | Keeping resources hidden within player tabs; displaying only partial information about opponent resources, as per the original game |

**Use case**
<br> 
Players are able to see how the number of goods they have per building. This will be represented as text above each building. 


### B04. Hidden victory point tracking

| | |
|-|-|
| **Context** | Victory Points determine the winner but revealing them during gameplay may influence player behaviour and reduce uncertainty |
| **Decision** | Victory Points will be tracked internally and only revealed at the end of the game |
| **Rationale** | Hiding Victory Points preserves suspense and encourages players to infer their standing based on visible economic development rather than exact scores |
| **Development Impact** | The scoring system must maintain an internal tally of Victory Points without displaying them in the main interface until the end results screen |
| **Alternatives Considered** | Displaying Victory Points throughout gameplay; displaying approximate score indicators |

**Use case** 
<br> 
Players only see how many victory points they have at the end of the game. 

## C: Round start 

### C01. Active player identification
Indicates which player to have the screen and swipe up on their tab to play within their building site. This provides clear visual indication of which player is to be making decisions currently. 

| | |
|-|-|
| **Context** | In pass-and-play gameplay, players must clearly know when it is their turn to interact with the game |
| **Decision** | A visual banner will display the active player at the start of each turn |
| **Rationale** | Clear turn indication prevents confusion and ensures the correct player performs actions |
| **Development Impact** | The Turn Manager must update the banner when control passes between players and restrict input to the active player |
| **Alternatives Considered** | Relying on implicit turn order or player memory without explicit indicators |

**Use case** 
<br> 
Players are able to see a banner at the top of the screen detailing the current player. 

### C02. Phase indicator 
Small banner will display the current game phase (out of: Game Start, Phase 1 - Preparation, Phase 2 - Planning, Phase 3 - Resource Finalisation, Phase 4 - Production Resolution,  Phase 5 - Clean-up, Final Round, Game End). This helps players understand which actions are currently available. 

| | |
|-|-|
| **Context** | The game contains multiple phases where different actions are permitted. Players must understand the current phase to make valid decisions |
| **Decision** | The interface will display a persistent indicator showing the current game phase |
| **Rationale** | Visible phase information helps players understand which actions are currently available |
| **Development Impact** | Game Manager must update the phase indicator whenever the game state transitions between phases |
| **Alternatives Considered** | No phase indicator; displaying phase information only in rule documentation, or letting players pace themselves |

**Use case** 
<br> 
Players are able to see a banner at the top of the screen detailing the current phase. 

### C03. Automatic phase transitions 
Transitions will be handled by the game manager, once requirements from current phase are completed. This will prevent players from accidentally skipping steps or making premature actions. 

| | |
|-|-|
| **Context** | In the physical game, players manually progress through phases, which can lead to skipped steps or incorrect sequencing |
| **Decision** | Phase transitions will be handled automatically by the Game Manager once phase requirements are met |
| **Rationale** | Automating transitions ensures the correct sequence of gameplay and prevents invalid actions |
| **Development Impact** | Game Manager must track phase completion conditions and trigger transitions while enabling or disabling actions accordingly |
| **Alternatives Considered** | Manual phase advancement controlled by players; allowing phases to be skipped |

## D: Deck & Cards Systems 
 
### D01. Player drawing cards 
At the start of preparation phase, each player automatically draws 2 cards from the deck into the card. This will be automated, as it falls under 'housekeeping' actions. Cards are visually animated from deck into the player's hand area. The cards will be drawn face down into each player tab, for the idea of simultaneous play. Players will not be able to see their cards until it is time to make decisions about production after the first market display reveal. 
<br/>

| | |
|-|-|
| **Context** | Players draw cards at the start of each round. In pass-and-play gameplay, repeatedly passing the device would disrupt flow |
| **Decision** | Card drawing is automated and cards are revealed to players only when they access their tab during the planning phase |
| **Rationale** | This maintains hidden information while avoiding unnecessary screen passing |
| **Development Impact** | Deck system must automatically draw cards and store them in each player’s hidden hand state until revealed |
| **Alternatives Considered** | Immediate card viewing by each player before the market reveal |

**Update** Card drawing is an integral part of physical play. Some of this interactivity should be preserved. Therefore the design choice was updated to include 'Draw Card' buttons that players are able to click to draw cards. 

**Use case**
<br> 
When players click the 'Draw Card' button, a card is drawn onto the board. 

### D02. Deck Structure: Deck composition 
The deck will be programmed to have a similar distribution of resource-type cards and production buildings. Each building card is randomised by its resource type, which will randomise a building type. 

| | |
|-|-|
| **Context** | The deck must maintain a balanced distribution of resources and buildings to preserve gameplay balance |
| **Decision** | The deck is generated programmatically using predefined resource and building distributions |
| **Rationale** | This preserves the statistical structure of the physical game while allowing simplified implementation |
| **Development Impact** | Deck Manager must generate cards based on resource categories and randomise their order at game start |
| **Alternatives Considered** | Hard-coding every card individually in the deck |

### D03. Deck Behaviour: Deck shuffling 
| | |
|-|-|
| **Context** | The deck must be randomised at the start of the game and whenever the discard pile is reshuffled to ensure unpredictable card order |
| **Decision** | The deck will be shuffled using the Fisher–Yates shuffle algorithm |
| **Rationale** | Fisher–Yates produces a uniform random permutation and is computationally efficient, making it well suited for card shuffling in digital games |
| **Development Impact** | The system must implement a shuffling feature. Since this is computational, the player is unable to see the physical act of shuffling, unless aided by some animation or visual cue |
| **Alternatives Considered** | Using built-in list randomisation functions or simpler shuffle methods that may introduce bias in card order to mimic human behaviour, these were not chosen for simplicity |

### D04. Deck representations 
| | |
|-|-|
| **Context** | The deck is implemented as code but has no visual representations unless specifically designed |
| **Decision** | The deck and discard piles should include counters or indicators detailing #cards left or remaining, or probability cues etc |
| **Rationale** | Players observing the deck changing in the physical game are able to reason from that about the current game state |
| **Development Impact** | UI visuals or text indicators relating to the deck |
| **Alternatives Considered** | No visuals |

**Update** Not yet implemented, must weigh up the different representations as to which one will be most effective

## E: Planning Actions, Hidden Information

### E01. Building and worker mode selection
After the first market reveal, player swipes up on their tab and reveals their drawn cards. They must make a decision about which building to produce in. Players tap a card on their building site to assign a worker (sloppy or efficient). Players also have the option to forfeit their production opportunity via a button. 

(Maybe) Visuals might accompany that describe exactly what each worker can produce with the available resources so far, for example, selecting (but not confirming) efficient worker might show how many/which resources are needed to complete production. This might aid players in performing the best actions for their production. Once selected, a worker icon will appear on the chosen building which is marked as active for that round. 
<br/>
Worker assignment will be implemented through selecting a building card within the player’s tableau. When a building is selected, a worker assignment flag is stored within that building object. The system ensures that only one building may hold the worker assignment at a time by clearing any previous assignment before assigning a new one. This flag is later referenced during the production resolution phase to determine which building’s production logic should be executed.

| | |
|-|-|
| **Context** | Players must choose a building and worker type to determine production output |
| **Decision** | Worker assignment is stored as a flag within the selected building object |
| **Rationale** | Storing the assignment in the building simplifies production resolution later in the round |
| **Development Impact** | The system must ensure only one building can hold the worker assignment at a time |
| **Alternatives Considered** | |

**Use case**
<br> 
During a player's turn within the planning phase, players are able to select a building from their active building site for production. Player's also are able to select worker mode from a popup. These decisions are listed in the player building zone. 

### E03. Building construction queue
Players may optionally queue a building for construction during this phase. This will be implemented through player's dragging a building card from their hand into a construction slot on the tableau, with markers indicating which player's building it is. When placed in this slot, the card will automatically flip face-down to indicate that it has been committed to construction. Once it is in the slot, it is not removable. These actions mimic the board game play where players can see if other players have chosen to construct a new building, urging other players to think about their strategy and focus on more buildings or producing more goods etc. 

| | |
|-|-|
| **Context** | Players may choose to commit to constructing a building during the planning phase, which must be visible but not immediately active |
| **Decision** | Buildings are queued via drag-and-drop into a construction slot and become locked (face-down) until resolved in a later phase |
| **Rationale** | This preserves strategic signalling between players while preventing premature activation of buildings |
| **Development Impact** | Game Manager must store queued building states per player and enforce immutability once placed in the construction slot |
| **Alternatives Considered** | |

**Use case**
<br> 
After players choose production building and worker type, players are also optionally given the choice to choose a building to build, by dragging and dropping the building into a pre-defined zone. 

### E04. Finalising planning
Once the player has completed their planning decisions, they must confirm their choices by pressing an 'Finalise plan' button. This button locks in all decisions made during the planning phase, including worker mode selection, worker assignment, and any queued building construction or assistant hiring.
Locking decisions at this stage ensures that no changes can be made once the next phase begins, preserving the simultaneous decision-making structure of the original board game, also allowing for no accidental actions occurring during the next phases. 

| | |
|-|-|
| **Context** | Players may otherwise modify decisions after seeing additional game state changes |
| **Decision** | A lock-in system finalises all planning decisions before phase transition |
| **Rationale** | This preserves simultaneous decision-making and prevents post-hoc strategy changes |
| **Development Impact** | Game Manager must freeze player input states and persist all planning actions before transitioning phases |
| **Alternatives Considered** | |

**Use case**
<br> 
Players are able to select a 'Finalise plan' button to lock in all decisions, moving onto the next player or phase when selected. 

## F: Market Mechanics

### F01. Market display completion
This phase completes the market display by revealing additional cards from the shuffled deck. Cards are drawn sequentially into the market display until two additional half-sun icons appear.
| | |
|-|-|
| **Context** | The market display is determined by card draws until a termination condition is met (two half-sun symbols) |
| **Decision** | Market generation continues until two probabilistically assigned half-sun markers are triggered during card draws |
| **Rationale** | This replicates the uncertainty of the physical system while simplifying deck design |
| **Development Impact** | The draw system must evaluate each card and terminate generation when conditions are satisfied |
| **Alternatives Considered** |  |

**Use case**
<br> 
During the market phase, players are able to select 'Draw card' to begin the market display. The half-sun condition checks are handled by the system, and the 'Draw card' button disappears when this condition is met. 

### F02. Market resource visibility
Resource icons on the cards are displayed clearly to allow players to quickly evaluate which production chains may succeed. This visibility supports strategic decision-making by allowing players to compare their planned production with the available shared resources.

| | |
|-|-|
| **Context** | Players must evaluate shared resources to plan production strategies |
| **Decision** | Resource icons are always visible on market cards during the phase |
| **Rationale** | Visible resources support informed decision-making and planning efficiency |
| **Development Impact** | UI must render resource metadata consistently for all market cards during active phases |
| **Alternatives Considered** | |

**Use case**
<br> 
If a player has an active market office card, when players are able to select resources for production, the cards have some visual element for explicit clarity on which cards are available for production. One idea includes having all cards with highlighted grey border, and a highlighted yellow when selected. 

### F03. Half-sun generation 
| | |
|-|-|
| **Context** | In the physical game, half-sun markers are fixed to specific cards in the deck, controlling when the market display ends. This creates deterministic stopping points embedded in card identity |
| **Decision** | Half-sun markers are decoupled from card identity and instead generated dynamically during gameplay using a random assignment process during card draws |
| **Rationale** | Separating half-sun logic from card data simplifies deck construction and increases flexibility in balancing market length. It also preserves uncertainty by removing predictable card-based stopping conditions |
| **Development Impact** | The Market/Deck system must assign half-sun flags at runtime independent of card objects and track their occurrence count to determine when to terminate market generation. This introduces a separate state variable for market-ending conditions outside the deck structure. There must also be an empty property of cards that allow for suns to appear |
| **Alternatives Considered** | Preserving the physical design by embedding half-sun markers into specific predefined cards; using fixed trigger cards instead of probabilistic assignment |

**Update** This decision was reviewed upon further analysis of the cards. When looking at the distribution of half-suns, many were tied to specific buildings, and decoupling them from card identity would not preserve this feature of the game, even for randomness sake. The half-suns are dependent on the distribution of the cards, therefore the decision was revised to be fixed according to certain cards. 

## G: Production System

### G01. Automated production execution
The production phase is executed automatically by the Game Manager once all players have completed planning. Player interaction is temporarily disabled during this phase to ensure that the system can process production calculations without interruption. Automating this phase ensures rule consistency and prevents calculation errors that may occur in the physical version of the game.
<br/>
Goods production occurs side by side for each player. The system will announce how much goods/value each player received. This explicit comparison between the players production output might foster healthy competition, urging players to think about their future play. 

| | |
|-|-|
| **Context** | Production involves multiple conditional checks across buildings and resources |
| **Decision** | Production is fully automated and resolved by the Game Manager after planning lock-in, and explicit to players |
| **Rationale** | Automation ensures rule consistency and prevents player error during calculation-heavy resolution; explicit production fosters competition |
| **Development Impact** | The system must iterate through player states, evaluate production chains and store these results|
| **Alternatives Considered** | Manual step-by-step player-driven production resolution |

**Update** 
<br>
During implementation, a full automated production execution actually meant that players had less engagement and interaction, which was not reminiscent of the original play. Partial automation was implemented instead. 

**Use Cases** 
<br>
When a player is in the production phase, the player is able to select and commit resources to production, which the system then validates against the production requirements and resolves the outcome based on the rules. If resources are sufficient then the system produces the corresponding goods and updates the player's economic states. If resources are insufficient, no goods are generated and player production fails. The system will show a 'failed production' banner. 

### G02. Production transparency 
To improve clarity during automated calculations, the system visually displays resource flows during production. Animated sequences will show resources moving through the production process:
resource → building → produced output
These animations allow players to observe how resources are consumed and transformed during production.This design improves the legibility of the economic system, helping players understand why production succeeded or failed.

| | |
|-|-|
| **Context** | Automated resolution can obscure how outcomes are derived |
| **Decision** | Production is accompanied by visual and textual feedback showing resource transformation |
| **Rationale** | This ensures players can interpret and learn from system-driven outcomes |
| **Development Impact** | The UI must track and display intermediate production states during resolution |
| **Alternatives Considered** | Silent computation with only final results shown |

**Update** 
<br> 
Animations and visuals are a largely HCI and UX problem, which is not the focus of the study. Due to time constraints, this decision was scoped out. 

### G08. Before-and-after resource comparison

After production occurs, the system briefly displays a resource change summary.
For example: “2 coal consumed → 1 iron produced”
This comparison highlights how resources were transformed during production and helps players track economic outcomes. This feature reduces confusion that can occur when production calculations are automated.

| | |
|-|-|
| **Context** | Players need clarity on resource changes after production |
| **Decision** | The system displays a summary of resources consumed and produced |
| **Rationale** | This improves interpretability of economic outcomes |
| **Development Impact** | Resource state differences must be computed and stored for UI display after production |
| **Alternatives Considered** | No explicit comparison, only final state shown |

**Use case**
<br> 
After player production has finalised, a banner with the inventory changes will appear.

### G09. Turn history and action log
A scrollable game log will record key events during each round.

Entries may include:
* building activations
* previous goods produced
* coins gained
* buildings constructed

Example log entry: “Round 3: Player 1 produced 1 Iron using Charburner.”

The log allows players to review past actions and helps recover information that players would normally remember in the physical game.

| | |
|-|-|
| **Context** | Players may lose track of past actions in an automated system, also may want to refer to previous strategy to help inform of new one |
| **Decision** | A persistent action log records key game events per round |
| **Rationale** | This supports strategic reflection and compensates for reduced manual tracking |
| **Development Impact** | The system must append structured event logs at each state change |
| **Alternatives Considered** | No persistent history; relying on player memory |

**Use case**
<br> 
Players are able to access a shared history log of past actions that were undertaken by both players. Actions include: Player X chose Worker Type, Player X chose Production Building, Player X built Building, Player X produced Y goods, Player X triggered Production Chain, Player X passed turn 

### G10. Production transparency (consolidated)
The production phase is largely automated, therefore players may still want to understand how outcome are determined. In the physical version of the game, players manually perform production calculations and therefore naturally observe which resources are consumed and which goods are produced. In a digital system, this process occurs internally within the program. Without additional feedback, this could make the economic system difficult for players to interpret.
<br>
To address this, the implementation can include several production transparency mechanisms:
* resource flow visualisation to show how resources move through production chains
* before-and-after summaries that display resource consumption and production results
* highlighted state changes to indicate when buildings activate or goods are produced
* action log to allow players to review actions from previous rounds
<br>
By making the underlying production processes legible, players are better able to evaluate their strategies and understand how earlier planning decisions influenced the final outcome of the round.

| | |
|-|-|
| **Context** | Automated production risks reducing player understanding of economic systems |
| **Decision** | Multiple feedback systems (animations, summaries, logs) are used to expose production logic |
| **Rationale** | This improves system legibility and supports strategic learning |
| **Development Impact** | The production pipeline must emit events consumable by UI, animation, and logging systems |
| **Alternatives Considered** | |

**Use case**
<br> 
Players are able to easily trace previous actions, comprehend available actions and understand the process of production. 

## H: Clean-up & State Management
### H01. Worker removal from buildings
Workers assigned during the planning phase are automatically removed from buildings at the end of the round. The worker icon displayed on the building card will visually disappear to indicate that the building is no longer active. This mirrors the physical game where workers are returned after production has occurred. Removing the worker also signals to players that a new production decision must be made in the next round, reinforcing the cyclical structure of the game.

| | |
|-|-|
| **Context** | Workers are temporary assignments that reset each round |
| **Decision** | Workers are automatically removed at end-of-round state transition |
| **Rationale** | This enforces the cyclical structure of gameplay |
| **Development Impact** | Game Manager must reset worker state flags during cleanup phase |
| **Alternatives Considered** | Automated/silent reset of round |

**Use case**
<br> 
After production, the worker and production building will reset for each player, the visual cue for this will disappear. 

### H02. Discard pile
Discarded cards are stored in a discard pile object managed by the Game Manager, which is not visible by the player. If the draw deck becomes empty during the game, the discard pile is automatically shuffled and reused as the new deck. This behaviour ensures continuous gameplay without requiring manual deck resets. A brief shuffle animation will indicate that the deck has been refreshed.

| | |
|-|-|
| **Context** | The deck must remain playable even when depleted |
| **Decision** | The discard pile is reshuffled into a new deck when required |
| **Rationale** | Ensures uninterrupted gameplay flow |
| **Development Impact** | Deck Manager must monitor deck size and trigger reshuffle events |
| **Alternatives Considered** | |

**Update** Animations and visuals are a largely HCI and UX problem, which is not the focus of the study. Due to time constraints, this decision has not been implemented. 

### H03. Round end panel
At the end of a round, a panel will appear asking if players are ready for the next round. The panel will feature the round counter as well. 

| | |
|-|-|
| **Context** | When a round ends, players move on to the next round |
| **Decision** | A pop-up with buttons to either end game or continue to the next round|
| **Rationale** | Signify a natural point of the game, allow players to finish game if they do not want to continue, allowing flexibility like the physical game |
| **Development Impact** | Game must continue or winner will be revealed if players choose to finish game |
| **Alternatives Considered** | Automatic transition to the next phase |

## I: Game end
### I01. Victory Point reveal
<br>
Once scoring has been calculated, the game reveals the Victory Point totals for each player.
<br>
A results screen will display: Player 1 – Total VP, Player 2 – Total VP. This reveal acts as the final resolution of the game, providing a clear comparison between player strategies. Keeping Victory Points hidden until this moment creates suspense and reinforces the outcome of long-term planning decisions.

| | |
|-|-|
| **Context** | Victory Points determine final outcome but should not influence mid-game decisions, also creates suspense |
| **Decision** | Victory Points are hidden during gameplay and revealed only at game end |
| **Rationale** | This preserves long-term strategic uncertainty and prevents score-based optimisation during play |
| **Development Impact** | Scoring system must maintain hidden state variables and only expose results in final UI state |
| **Alternatives Considered** | Continuous score tracking visible during gameplay |

**Use case**
<br> 
After the final round, players are able to see a panel detailing the VPs of each player, and the winner. 

### I02. Endgame scoring calculation

A final results screen summarises the outcome of the match. Displayed information may include:
* total Victory Points
* total coins earned
* buildings constructed
* assistants hired (Update - scoped out) 
Providing this overview allows players to reflect on their strategies and compare their economic development over the course of the game.

| | |
|-|-|
| **Context** | At the end of the game, the system must determine the winner by calculating each player’s Victory Points from buildings, assistants, and other scoring elements |
| **Decision** | Endgame scoring will be calculated automatically by the Game Manager based on the final game state |
| **Rationale** | Automating scoring prevents calculation errors and ensures all scoring rules are applied consistently |
| **Development Impact** | Game Manager must aggregate scoring data from multiple systems including buildings, assistants, coin and VP totals |
| **Alternatives Considered** | Manual scoring by players or partial scoring during gameplay, perhaps on a virtual notepad |

**Use case**
<br> 
Players are able to see a summary at the end of the game detailing certain stats, before ending the game and returning to the start screen. 

### I03. Game state reset after match completion

<br>
After the results screen is displayed, players are given the option to:
* start a new game
* return to the start screen
<br>
Restarting the game will trigger the full game initialisation process again, ensuring that all game states are reset before a new match begins.

| | |
|-|-|
| **Context** | After a match ends, the system must allow players to begin a new game without leftover state from the previous match |
| **Decision** | Restarting the game triggers the full game initialisation routine, resetting all player states, decks, and resources |
| **Rationale** | A full reset ensures that no residual data from the previous match affects the next game |
| **Development Impact** | Game Manager must reinitialise all gameplay systems before a new session begins |
| **Alternatives Considered** | Partial reset of only player resources; returning to the start screen without reinitialisation |

**Use case**
<br> 
After the final round, and the winner is identified, players are offered a button to return to the start screen to play another game. 
