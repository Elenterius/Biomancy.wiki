<img src="https://github.com/Elenterius/Biomancy/wiki/media/digester_block.png" align="right" width="15%" title="Digester" alt="Digester Bio-Machine Block"/>

The Digester is a bio-machine that usually consumes Water to process [[Raw Biomass|Biomass#raw-biomass]] or
[[Crushed Biomass|Biomass#crushed-biomass]] into fluid [[Nutrient Slurry|Biofuel]] 
and an optional byproduct known as [[Digestate|Items]].

- consumes 1 mb of water per tick
- stores up to 32,000 mb of Water
- stores 32,000 mb of output fluid
- will pull biomass from the block it is attached to
- will actively insert the fluid output into the block it is attached to
- on successful crafting emits a redstone pulse (2 game ticks, strength 15)
- comparators will emit a signal strength of 15 while crafting

## Recipes
Input           |Ticks  |Output      |Output Amount |Byproduct  |Byproduct Amount |Byproduct Chance
----------------|-------|-------------------|-------|-----------|---|---
Crushed Biomass |100    |Nutrient Slurry    |400 mb |Digestate  |1|0.85
Poor Biomass    |189    |Nutrient Slurry    |200 mb |Digestate  |1|0.15
Average Biomass |351    |Nutrient Slurry    |400 mb |Digestate  |1|0.3
Raw Meat        |351    |Nutrient Slurry    |400 mb |Digestate  |1|0.3
Good Biomass    |490    |Nutrient Slurry    |600 mb |Digestate  |1|0.5
Cooked Meat     |490    |Nutrient Slurry    |600 mb |Digestate  |1|0.5
Superb Biomass  |540    |Nutrient Slurry    |800 mb |Digestate  |1|0.6
