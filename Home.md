Welcome to the omg-research-project wiki!


# Oh My Goods! System Documentation

This wiki breaks down the game into components, mechanics, and system relationships to support digital implementation.

1. [[Gameplay]] for gameplay summary
2. [[Components]] for a detailed summary of the game's components
3. [[Mechanics]] for core systems
4. [[Actions]] for a list of available game actions
5. [[Game State Model]] for data modelling
6. [[Design Decisions Document]] for a list of design choices made during implementation

# Overview

Players are medieval artisans producing goods using buildings.

Core loop:
Reveal Market Display cards (resource supply) ->  Plan and Build -> Resolve goods and economy -> Cleanup

Key design idea:
Cards are multi-purpose (resource / building / economy)

Goal:
Be the player with the most Victory Points at the end of the game.

### Deck Information
| Starting Buildings | Workers                             |
|--------------------|-------------------------------------|
| Charburner (4)     | Main Worker (4) <br/> Assistant (8) |

| Resource Based Buildings |                             |
|--------------------------|-------------------------------------|
| Wood (26)           | Tool Maker (4) <br/> Cooperage (4) <br/> Sawmill (5) <br/> Iron Smelter (6) <br/> Window Manufacture (3) <br/> Glassmaker (4) |
| Grain (17)           | Mill (6) <br/> Bakery (5) <br/> Shoemaker (3) <br/> Food Factory (3) |
| Clay (17)           | Cattle Ranch (6) <br/> Brick Manufacture (8) <br/> Tannery (3)|
| Wool (17)           | Tailor's Shop (6) <br/> Weaving Mill (8) <br/> Butcher (3) |
| Stone (17)           | Market Office (17) |