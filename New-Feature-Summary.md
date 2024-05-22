This page summarizes all new features added in this fork.

# Starter Pokemon

## "Any basic Pokemon"
Allows you to choose as starters any Pokemon which is not an evolved form, regardless of how many times it evolves (0-2).

## Starter Type Restrictions
A set of type restrictions for starter Pokemon, including:
* None : Any type may be chosen
* Fire, Water, Grass : One pokemon of each of the three classic starter types. The new starters are placed in their original corresponding slots, so any other game features that depend on your starter choice (e.g. the Trio gym) should follow the element of the starter you chose.
* Any type triangle : Chooses any three types that form a triangle such that each is super-effective to the next. (Does not allow "triangles" of all the same type, such as Ghost or Dragon.) Assigns the triangle in order, so if you have "Rival keeps starter" checked in Trainer Pokemon, your rival should correctly have a type that is super-effective against yours.
* Unique : Ensures no starter shares a type with any other starter. Also works if you custom-choose some starters and assign the others randomly (excepting that it does not prevent your custom chosen starters from sharing types.)
* All one type : Ensures every starter chosen shares a type. This type can be chosen randomly, or you may choose manually. Can be used with random pokemon in custom sets.
* No dual types : Can be selected along with any other type restriction, including "None". Ensures that all starters are single-type Pokemon. (This ensures that type triangles are not broken or confused by a second type.) Makes no guarantees about their evolutions.

# Trainer Pokemon

## Use Local Pokemon
Ensures that all Pokemon used by trainers are those that can be found in the wild during the main game (pre-Elite Four), or evolutionary relatives of those Pokemon.  
If "Pokemon League has Unique Pokemon" is checked, the unique Pokemon will be _non_-local Pokemon if possible.

## Preserve Type Themes
If a trainer had a type theme in the original game (a type that _all_ their Pokemon share), this setting ensures that they will have that same type theme after randomization.  
If the trainer did not have a type theme, they will have random Pokemon of any types.  
If the trainer has two type themes, they will follow only the theme established by their first Pokemon's primary type—unless it's Normal, in which case they will use the secondary type. (I call this the "Bird Override", since it mainly ensures that Bird Keepers use _Flying_ rather than Normal.)  
If the trainer is a Gym Leader, gym trainer, Elite Four, or themed Champion, they will be forced to their theme/their Gym's theme even if they did not strictly follow it in the original game.  

## Preserve Themes Or Primary
The same as Preserve Type Themes, except if the trainer does not have a type theme, each of their Pokemon will share the primary type of the Pokemon the trainer originally had.  
For example, if the trainer originally had an Oddish (Grass-Poison), after randomization it might be a Tangela (pure Grass), an Exeggcute (Grass-Psychic), or a Paras (Bug-Grass). However, it could not become a Zubat (Poison-Flying) or a Gastly (Ghost-Poison) as Poison is the _secondary_ type.  

# Wild Pokemon

* Type restrictions have been moved to a separate radio button from "other rules", meaning they can be used together with catch-em-all or similar strength.

## Preserve Type Themes

If an area had a type theme in the original game (a type that _all_ Pokemon found in the area share), this option ensures that type theme will be present after randomizing.  
For the purposes of this setting, an "Area" is a specific set of encounters that can all be found by performing the same action.  
For example, on Route 32 in Johto, the tall grass, Headbutt trees, fishing, and surfing are all _different_ areas. (Depending which game, fishing might also be separated into different areas by rod.)  
This option therefore generally keeps water areas full of Water Pokemon, and doesn't have any effect in most other areas, with rare exceptions.  

## Preserve Primary Types

This setting ensures that every wild Pokemon will be replaced by a Pokemon (or several Pokemon) that shares its primary type.
For example, if the encounter originally was an Oddish (Grass-Poison), after randomization it might be a Tangela (pure Grass), an Exeggcute (Grass-Psychic), or a Paras (Bug-Grass). However, it could not become a Zubat (Poison-Flying) or a Gastly (Ghost-Poison) as Poison is the _secondary_ type.
This setting usually keeps most type theming, including "soft" type theming like forests having both Bug and Grass types.  However, sometimes it has odd results, such as flying ambush encounters becoming Normal types.  
Because this setting restricts type on the Pokemon, rather than the area, it is the only type restriction setting that works with the Global 1-to-1 randomization.  