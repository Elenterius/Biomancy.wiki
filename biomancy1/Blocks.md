## Decoration
- Flesh Blocks, Slabs & Stairs

## Ownable
Only authorized Users can use ownable Blocks. Use an [[Oculus Key|Items]] to add users to the user list of the block.
> **Note:** While the user list of a block is empty, everyone can "use" the block.

## Redstone
### Fleshborn Door (Ownable)
- in a double door configuration both doors open

### Fleshborn Trapdoor (Ownable)
- auto opens on collision with entity and closes afterwards
- has 3 behavior modes
  - **neutral**: opens for everyone
  - **friend**: only opens for authorized users
  - **enemy**: only opens for unauthorized users
    - can be exploited as a pitfall trap since mobs can pathfind other them
  - sneak click to change mode
### Fleshborn Pressure Plate (Ownable)
- able to activate ownable blocks
- has 3 behavior modes
  - **neutral**: activates for everyone
  - **friend**: only activates for authorized users
  - **enemy**: only activates for unauthorized users
  - sneak click to change mode

<img src="https://github.com/Elenterius/Biomancy/wiki/media/voice_box_block.png" align="right" width="8%" title="Voice Box" alt="Voice Box Block"/>

### Voice Box
- plays the sound stored on a [[Larynx Flute|Items#Tools]]
- pitch is adjustable like a regular note block
- interacts with hoppers

## Storage

### Flesh Chest
Storage capacity of a large chest inside one block. Keeps it's inventory when mined.

<img src="https://github.com/Elenterius/Biomancy/wiki/media/gulge_block.png" align="right" width="8%" title="Deep Gulge" alt="Deep Gulge Block"/>

### Deep Gulge
A deep storage sac that stores up to 32k items of a single type and keeps it's inventory when mined.
<br>

## Bio-Machines
<img src="https://github.com/Elenterius/Biomancy/wiki/media/bio_machine_block.png" align="right" width="8%" title="Bio-Machine" alt="Bio-Machine Block"/>

Machine             |Fuel                           |Function
--------------------|-------------------------------|---------------
[[Chewer]]          |[[Nutrient Slurry\|Biofuel]]   |crushes things
[[Gland]]           |n/a                            |solidifies fluids
[[Decomposer]]      |[[Nutrients Slurry\|Biofuel]]  |deconstructs things into their base components
[[Digester]]        |Water                          |produces [[Nutrient Slurry\|Biofuel]]
[[Evolution Pool]]  |Mutagenic Bile                 |craft things
[[Scent Diffuser]]  |Hormone Rich Bile & Blood Sample    |bait or repel mobs
