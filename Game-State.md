# Global State
Deck (ordered list)
Discard pile
Market row (visible cards)
Current round
Phase (Dawn / Noon / Dusk)
First player (if relevant)

### Deck
- Ordered list of remaining cards
- Source of all draws
Rules:
- Cards are drawn from the top
- Shuffled before each round
- Cards discarded from player hands are reintegrated into deck

### Market Display
- Visible pool of cards for the current round

Properties:
- Updated during Dawn Phase and Dusk Phase

Function:
- Determines which goods are available for production

### Round Number
- Tracks game progression

### Phase
- one of: Dawn, Planning, Dusk, Cleanup 

### First Player
- Determines resolution order if needed
- May rotate each round

# Player State

### Hand
- Cards available to the player
- Inventory of # of resources and # of buildings available 
Rules:
- Cards are multi-purpose (Building, Resource, Economy)

### Available Resources
- Aggregation of Market Display and player hand 

### Buildings (Building Site)
- List of constructed buildings
Notes:
- Used during production

### Assistants
- Number of assistants owned
- Only satisfied under certain conditions (e.g. certain number of buildings) 
Function:
- Allows activation of additional buildings

### Worker Mode
Worker Mode = Efficient OR Sloppy
Rules:
- Selected during Planning Phase
- Affects production success

### Planned Actions
- Stores player decisions before resolution
- e.g. Worker mode, selected building to produce

Notes:
This is temporary state
Cleared after each round

## Permanent Player State Properties

### Total Victory Points
- Record of total VPs
- Accumulated from buildings and coins 
- Updated each round

### Inventory (Goods Storage)
- Record of goods produced so far and their corresponding economical value (coins)
Rules:
- Buildings produce goods and have different values 


# Phase State 

### Phase Flow
Dawn (Market Display opens) -> Planning -> Dusk (Market Display Closes) -> Cleanup -> Next Round

### Phase Responsibilities
Dawn
- Reveal cards on tableau to open the market 

Planning
- Players set worker mode, building assignments, additional optional building to build  

Dusk
- Reveal cards on tableau to close the market 
Production
- Production of goods
- Construction of buildings (OPT.)

Cleanup
- Reset temporary state