*This page is a recreation of the [Strawberry](http://dwarffortresswiki.org/index.php/DF2014:Strawberry) page from the vanilla version's wiki, and a template page for making our own crops's wiki pages. Below this line is roughly how everything should look on your page. Note that most of the text from the original wiki page is cut here, as it is not the main point of this page.*

***

# Strawberry

|  | Strawberry plant |  |
|-------------|--------------------------------------------------------|-------------|
|  | Urist likes strawberry plants for their vivid red colour. |  |
| SEAONS: | Spring, Summer, Fall, Winter | |
| BIOME: | Not freezing | |
| | Dry | |
| PRODUCTS: | Fruit: | Strawberry |
| | Alcohol: | Strawberry wine |
| PLANT PROPERTIES: | Edible: | YES |
| | Cookable: | YES |
| FRUIT PROPERTIES: | Edible: | YES |
| | Cookable: | YES |
| SEED PROPERTIES: | Edible: | NO |
| | Cookable: | YES |
| USES: | Food, alcohol | |

**Strawberries** are an above-ground crop. They can be gathered nearly anywhere, and are common items when trading with non-dwarven caravans. They can be eaten raw, cooked, or brewed into strawberry wine. They are much like an above-ground version of plump helmets, having the same value and uses.

Strawberries are one of the only plants with multiple usable products. Due to Bug 6940, dwarves tend to harvest one of the products and discard the other. This can result in all your strawberry seeds being turned into strawberry plants, which, while edible, do not produce seeds for further planting. 

## RAWs
	[PLANT:BERRIES_STRAW]
		[NAME:strawberry plant][NAME_PLURAL:strawberry plants][ADJ:strawberry plant]
		[USE_MATERIAL_TEMPLATE:STRUCTURAL:STRUCTURAL_PLANT_TEMPLATE]
			[MATERIAL_VALUE:2]
			[EDIBLE_VERMIN]
			[EDIBLE_RAW]
			[EDIBLE_COOKED]
		[BASIC_MAT:LOCAL_PLANT_MAT:STRUCTURAL]
		[USE_MATERIAL_TEMPLATE:FRUIT:FRUIT_TEMPLATE]
			[EDIBLE_VERMIN]
			[EDIBLE_RAW]
			[EDIBLE_COOKED]
			[MATERIAL_REACTION_PRODUCT:DRINK_MAT:LOCAL_PLANT_MAT:DRINK]
			[MATERIAL_REACTION_PRODUCT:SEED_MAT:LOCAL_PLANT_MAT:SEED]
			[STOCKPILE_PLANT_GROWTH]
		[PICKED_TILE:58][PICKED_COLOR:4:0:0]
		[DRY][BIOME:NOT_FREEZING]
		[VALUE:2]
		[USE_MATERIAL_TEMPLATE:DRINK:PLANT_ALCOHOL_TEMPLATE]
			[STATE_NAME_ADJ:ALL_SOLID:frozen strawberry wine]
			[STATE_NAME_ADJ:LIQUID:strawberry wine]
			[STATE_NAME_ADJ:GAS:boiling strawberry wine]
			[MATERIAL_VALUE:2]
			[DISPLAY_COLOR:5:0:1]
			[EDIBLE_RAW]
			[EDIBLE_COOKED]
			[PREFIX:NONE]
		[DRINK:LOCAL_PLANT_MAT:DRINK]
		[SPRING][SUMMER][AUTUMN][WINTER]
		[USE_MATERIAL_TEMPLATE:SEED:SEED_TEMPLATE]
			[MATERIAL_VALUE:1]
			[EDIBLE_VERMIN]
			[EDIBLE_COOKED]
		[SEED:strawberry seed:strawberry seeds:0:0:1:LOCAL_PLANT_MAT:SEED]
		[FREQUENCY:50]
		[CLUSTERSIZE:5]
		[PREFSTRING:vivid red color]
		[GROWTH:FRUIT]
			[GROWTH_NAME:strawberry:strawberries]
			[GROWTH_ITEM:PLANT_GROWTH:NONE:LOCAL_PLANT_MAT:FRUIT]
			[GROWTH_DENSITY:1000]
			[GROWTH_HOST_TILE:BRANCHES_AND_TWIGS]
			[GROWTH_TIMING:120000:200000]
			[GROWTH_DROPS_OFF_NO_CLOUD]
			[GROWTH_PRINT:'%':7:4:0:1:120000:200000:3]