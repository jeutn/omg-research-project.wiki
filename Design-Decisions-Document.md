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
* player economy initialised to 0 coins (visible), 0 VPs (not visible) 

Coins will be displayed as a visible icon for each player, as they are a primary resource used for building and production decisions. Keeping coin values clearly accessible supports strategic planning by allowing players to immediately evaluate what actions are available and what future moves are economically feasible.
<br> 
Victory Points (VPs) will remain hidden throughout the game and only be revealed at the end. This design choice is intended to preserve suspense and prevent players from being influenced by score tracking during gameplay. By hiding VPs, players are encouraged to focus on optimising their decisions based on resource efficiency and long-term strategy rather than short-term score comparisons. As VPs are the deciding factor for the winner, a 'big reveal' at the end comparing VPs adds excitement following gameplay. 



