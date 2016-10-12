*This page is a recreation of the [Obsidian](http://dwarffortresswiki.org/index.php/DF2014:Obsidian) page from the vanilla version's wiki, and a template page for making our own stones' wiki pages. Below this line is roughly how everything should look on your page. Note that most of the text from the original wiki page is cut here, as it is not the main point of this page.*

***

# Obsidian

|  | Obsidian |  |
|-------------|--------------------------------------------------------|-------------|
| USES: | Masonry, Stone Crafting, Construction |  |
| PROPERTIES: | Ignious Extrusive Layer | |
| | Material value 3 | |
| | Fire-safe, magma-safe | |
| | Melting point 13600 °U | |
| | Boiling point 16000 °U | |
| | Ignition point none | |
| | Solid density 2650 | |
| | Specific heat 800 | |
| CONTAINS: | All minerals common to igneous extrusive layers | |

**Obsidian** is one of the types of "stone" (technically volcanic glass) that forms entire layers. Obsidian is also found surrounding magma pools and volcanoes, exactly 1 tile thick, and has the distinction of being the only stone that can be created during play. Obsidian is considered an economic stone by default; in order to allow general use at workshops and in architecture you must enable "obsidian" in the stocks "Stone" menu. It is also notable in that it has the highest material value among non-ore stones and is also higher in value than some low value ores like native copper.

"Obsidian" is also the twelfth month of the dwarven calendar, covering late Winter. 

## Rock short sword
...

## Obsidian formation
...

## Real life
...

## RAWs
	[INORGANIC:OBSIDIAN]
	[USE_MATERIAL_TEMPLATE:STONE_TEMPLATE]
		[MELTING_POINT:13600]
		[BOILING_POINT:16000]
		[IMPACT_YIELD:1000000] from glass
		[IMPACT_FRACTURE:1000000]
		[IMPACT_STRAIN_AT_YIELD:2222]
		[COMPRESSIVE_YIELD:1000000]
		[COMPRESSIVE_FRACTURE:1000000]
		[COMPRESSIVE_STRAIN_AT_YIELD:2222]
		[TENSILE_YIELD:35000]
		[TENSILE_FRACTURE:35000]
		[TENSILE_STRAIN_AT_YIELD:114]
		[TORSION_YIELD:35000]
		[TORSION_FRACTURE:35000]
		[TORSION_STRAIN_AT_YIELD:114]
		[SHEAR_YIELD:35000]
		[SHEAR_FRACTURE:35000]
		[SHEAR_STRAIN_AT_YIELD:114] shear modulus 30.7 GPa
		[BENDING_YIELD:35000]
		[BENDING_FRACTURE:35000]
		[BENDING_STRAIN_AT_YIELD:114]
	[STATE_NAME_ADJ:ALL_SOLID:obsidian][DISPLAY_COLOR:0:7:1][TILE:177][LAVA]
	[MAX_EDGE:20000]
	[IGNEOUS_EXTRUSIVE]
	[MATERIAL_VALUE:3]
	[IS_STONE]
	MELTING_POINT:11818 <-- I think this is from the data collected by the contributors above and is more accurate than the numbers we're using, but we're using a high melting point until environmental lava effects are further along.
	[SOLID_DENSITY:2650]