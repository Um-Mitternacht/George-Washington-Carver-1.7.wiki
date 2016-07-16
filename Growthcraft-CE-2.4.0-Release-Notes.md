#Growthcraft CE 2.4.0 Release Notes
December 31, 2015

Commits: 392
Changed Files: 773

With this release there has been a complete overhaul of the Booze system and Growthcraft Cellar has been given some much needed attention. We have also moved to the latest recommended version of Forge (1.7.10-10.13.4.1566). Below you will find a summary of the recent changes and fixes.

##New Features
- Growthcraft
 - Exposed ALL fermenting, brewing and pressing recipes to user api
 - Locked Growthcraft dependencies
 - Updated localization files
 - New ThaumcraftBoozeHelper 
 - Added debug option to all configs
 - New Booze system
 - Refactored Config classes

- Growthcraft Core
 - Rope has been added to the oreDict as materialRope

- Growthcraft Bamboo
 - Bamboo walls will now attempt to connect with other blocks

- Growthcraft Bees
 - Bee boxes are now flammable
 - An axe can now be used to more easily remove a bee box
 - Bee boxes were renamed (note: may break existing worlds)

- Growthcraft Cellar
 - Yeast has been added
 - Ferment barrels can now form yeast in certain biomes
 - Added an interface for defining heat sources
 - Booze fluids should now act more like fluids
 - New water bag has been added.
 - Bottle volume is now configurable
 - Added ferment jar and it has a GUI
 - Added tooltip helpers
 - Added player sneaking behaviour to cellar blocks 
 - Users may now define their own pressing recipes

- Growthcraft Grapes
 - Grapes may randomly produce bayanus yeast

- Growthcraft Rice
 - Added Divine Sake

- Growthcraft API
 - API Version is now set to 2.4

##Bug Fixes
- Growthcraft Core
 - Fixed HashKey expecting an ItemKey instead of a HashKey 
 - Fixed bonemeal usage on beebox

- Growthcraft Apples
 - Fixed structure generation
 
- Growthcraft Bees
 - Fixed API isBlockFlower not handling null blocks
 - Fixed bug where beebox would provide infinite honey with a jar

- Growthcraft Cellar
 - Fixed INVALID FLUID with empty water bags
 - Fixed NETWORK_READ and NETWORK_WRITE issues
 - Fixed time progress for Fruit Press and Ferment Jar

- Growthcraft Grapes
 - Corrected some of the config descriptions

- Growthcraft Hops
 - Corrected some of the config descriptions

- Growthcraft Rice
 - Corrected some of the config descriptions
 - Fixed structure generation

##Deprecated
- Growthcraft Cellar
 - Deprecated buckets are no longer valid containers

