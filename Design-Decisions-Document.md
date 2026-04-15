# Overview
A description of all decisions pertaining to design and development of the board game Oh My Goods! to a digital implementation. This will be done in Unity game engine. The scope of this project is limited to the base game only, with a focus on how core mechanics are translated into a digital format and how design choices support strategy visibility and player decision-making. 

# Design Decisions

## A: Set-up

### A01. Number of players
For simplicity sake, the number of players for this game will be limited to 2. BoardGameGeek also recommends that Oh My Goods! be played with 2 players. This will make analysis and development simpler, as the number of players is not the primary focus of this research. Each turn will be referred to under Player 1, Player 2 etc. 

### A02. Multiplayer without networking
For ease of development, the multiplayer aspect will be implemented using a 'pass-and-play' method rather than with networking. 
This removes the need to synchronise game states across devices and simplifies implementation by focusing on core gameplay systems.
<br>
Each player takes turns on the same device, with a transition screen displayed at the end of each turn to prevent other players from seeing hidden information such as cards in hand. The card draws for market display will be always visible. Turn management is handled through a central Unity system that tracks the active player and controls which UI elements and actions are available.
<br>
Necessary player information is still hidden for other players, keeping the original essence of the game. 

### A03. Hidden vs shared information design
The implementation separates shared game information (such as the market row and buildings) from private player information (such as hand cards). This distinction ensures that strategic planning is based on visible information only, while maintaining hidden decision-making elements between players. With the 'pass-and-play' method, here is what should be visible/hidden to other players at each turn:
<br>
* Game start
* * empty shared tableau (visible to all) 
* * side-by-side tabs at bottom of screen representing building sites for Player 1 and 2 (hidden at the start)
* Player 1 turn
* * player should swipe up from their tab to show their buildings site and inventory (visible to only Player 1)
* * player gets starting materials 
* * when complete with actions, press button that indicates to move to Player 2 
* * tab swipes down and passes to Player 2
* Player 2 turn
* * player swipes up on tab to start their turn
* * gameplay actions
* * press button to end turn 
* market display (visible to all) 
* * player tabs are hidden
* * cards are drawn 

### A04. Turn readiness / game flow clarity
A clear turn indicator is displayed to show which player is currently active. This reduces confusion during pass-and-play and ensures players are aware of when they can perform actions. For example, a banner at the top of the screen with 'Player 1's turn'. Buttons appear for game flow including 'end turn' and 'start turn'. 
* will list once developed and programmed 

### A05. Rule enforcement
Game rules such as valid actions and phase restrictions are enforced through the central game manager in Unity, ensuring that players can only perform actions appropriate to the current game state. Visual messages will also pop up to aid players in gameplay. 
* will list once developed and programmed 

### A06. Active player omittance
In the physical board game, the turn structure and 'active' player describes the player who will 'host' or narrate for that round. All other actions are performed simultaneously. This action his may be automated to reduce load on the player, as these activities are considered 'housekeeping'. This hosting has little impact on a player's decision-making or strategising during gameplay. Therefore, when digitising, this mechanic will be omitted.

## B: Game start

### B01. Start screen, game round customisation
The game begins with a start screen that reflects the visual theme of the game. After pressing start, players can select the total number of rounds using a slider.
<br>
This allows for flexible game length, supporting both short and longer sessions. The minimum is set to 4 rounds, ensuring enough time for meaningful strategic progression, while the maximum is 10 rounds to prevent overly long or repetitive gameplay.

### B02. Game initialisation
At the start of each game, the system automatically initialises the deck, shuffles cards, and assigns starting hands and resources to each player. This ensures a consistent setup and removes manual preparation steps required in the physical version. Automated gameplay here includes:
* shuffling cards - adding a shuffling animation gives players visual confirmation that randomness is in play
* charburners are assigned to each player
* 7 goods are assigned to each player's charburner
* 5 cards drawn into player hand 
* worker card assigned to each player 
* player economy initialised to 0 coins (visible), 0 VPs (not visible) 
* tableau initialised as empty, perhaps with visual symbol to mark the market display
* 4 assistants are generated with random pre-requisite buildings and are visible on the side of tableau ready for hire 

Coins will be displayed as a visible icon for each player, as they are a primary resource used for building and production decisions. Keeping coin values clearly accessible supports strategic planning by allowing players to immediately evaluate what actions are available and what future moves are economically feasible.
<br> 
Victory Points (VPs) will remain hidden throughout the game and only be revealed at the end. This design choice is intended to preserve suspense and prevent players from being influenced by score tracking during gameplay. By hiding VPs, players are encouraged to focus on optimising their decisions based on resource efficiency and long-term strategy rather than short-term score comparisons. As VPs are the deciding factor for the winner, a 'big reveal' at the end comparing VPs adds excitement following gameplay. 

## C: Round start 

### C01. Visual banner 'Start turn - Player X' 
Indicates which player to have the screen and swipe up on their tab to play within their building site. This provides clear visual indication of which player is to be making decisions currently. 

### C02. Phase indicator 
Small banner will display the current game phase (out of: Game Start, Phase 1 - Preparation, Phase 2 - Planning, Phase 3 - Resource Finalisation, Phase 4 - Production Resolution,  Phase 5 - Clean-up, Final Round, Game End). This helps players understand which actions are currently available. 

### C03. Automatic phase transitions 
Transitions will be handled by the game manager, once requirements from current phase are completed. This will prevent players from accidentally skipping steps or making premature actions. 

## D: Phase 1 - Preparation 
 
### D01. Player drawing cards 
At the start of preparation phase, each player automatically draws 2 cards from the deck into the card. This will be automated, as it falls under 'housekeeping' actions. Cards are visually animated from deck into the player's hand area. The cards will be drawn face down into each player tab, for the idea of simultaneous play. Players will not be able to see their cards until it is time to make decisions about production after the first market display reveal. 
<br/>
In the physical game, players are able to see their hands before the first market display is revealed. Due to the limitations of the pass-and-play, for ease and flow of the game, players can swipe up their tabs to see their cards to make decisions after the first market reveal, rather than passing the screen back and forth to see their 2 drawn cards and then putting it back for the first market reveal. In essence, there is not much difference if players see their cards before or after the first market reveal, since the decisions are made after both are revealed. The order of actions are slightly adjusted. 

### D02. Deck visualisation
The deck will be represented as a card stack on the tableau, to replicate the visual experience of the board game. 

### D03. Deck composition 
The deck will be programmed to have a similar distribution of resource-type cards and production buildings. Each building card is randomised by its resource type, which will randomise a building type. 

### D04. Market display area
A dedicated market display area will exist in the centre of the screen where shared cards are revealed and will remain visible throughout the round. 

### D05. Card reveal animation
Each card placed into the market display will briefly flip face-up when revealed. This animation provides visual clarity and reinforces the random nature of the draw.

## E: Phase 2 - Planning 
### E01. Planning phase activation
Banner showing 'Phase 2 - Planning'. Players will take turns to swipe up their player tab to access their building site, inventory and hand cards. This ensures that planning decisions remain hidden from the other player in the pass-and-play. Visual cues and instructions will be made clear when players can swipe up on their tab for their turn to play. 

### E02. Building and worker mode selection
After the first market reveal, player swipes up on their tab and reveals their drawn cards. They must make a decision about which building to produce in. Players tap a card on their building site to assign a worker (sloppy or efficient). Players also have the option to forfeit their production opportunity via a button. 

(Maybe) Visuals might accompany that describe exactly what each worker can produce with the available resources so far, for example, selecting (but not confirming) efficient worker might show how many/which resources are needed to complete production. This might aid players in performing the best actions for their production. Once selected, a worker icon will appear on the chosen building which is marked as active for that round. 

### E03. Queuing building for construction 
Players may optionally queue a building for construction during this phase. This will be implemented through player's dragging a building card from their hand into a construction slot on the tableau, with markers indicating which player's building it is. When placed in this slot, the card will automatically flip face-down to indicate that it has been committed to construction. Once it is in the slot, it is not removable. These actions mimic the board game play where players can see if other players have chosen to construct a new building, urging other players to think about their strategy and focus on more buildings or producing more goods etc. 

### E05. Assistant hiring
Assistants provide bonuses to specific buildings and may be hired if prerequisite conditions are met.
Assistants will be displayed in a side panel next to the main tableau. Each assistant card will display the required building prerequisite. When a player meets the requirement and has enough coins, the assistant can be selected and hired.
Once hired, the assistant card moves to the corresponding building and remains attached to it for the rest of the game.

