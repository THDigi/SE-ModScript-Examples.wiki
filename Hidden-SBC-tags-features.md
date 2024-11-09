<a id="top"></a>
Not all SBC tags are declared in vanilla files, this list has the ones I found/remembered.

Feel free to ask me in the Keen discord about

NOTE: All numbers are float (can have decimal points) unless otherwise specified in the comment next to it.

NOTE: Boolean values should either be `true` or `false`, any capitalized letters will cause XML errors.

## Moved to SE wiki
- [Conveyor & LCD support by block TypeID](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/BlockTypeSupport)
- [Modifying mods by other creators - Referencing assets in other mods](https://spaceengineers.wiki.gg/wiki/Modding/Tutorials/Modifying_Mods_by_Other_Creators#Referencing_assets_in_other_mods)
- [Planet CloudLayers and fake errors](#planet-cloudlayers)
- [Common block tags explained](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/CubeBlocks/CubeBlock_Definition)
- Undeclared tags on Ammo (Ammos.sbc) to [ProjectileAmmo Definition](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/ProjectileAmmo_Definition) and [MissileAmmo Definition](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/MissileAmmo_Definition)
- [Audio.sbc tags explained](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/Audio_Definition)
- [PhysicalItem Definition](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/Items/PhysicalItem_Definition)
- "Multiple Icons (stacked)" is now mentioned at **&lt;Icons&gt;** in [DefinitionBase](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/DefinitionBase)
- "Remove definition" now mentioned at **Enabled** attribute in [DefinitionBase](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/DefinitionBase)
- "Random model for droppable item / change ore model" now mentioned at **&lt;Models&gt;** in [PhysicalItem Definition](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/Items/PhysicalItem_Definition)
- [HydrogenEngine Definition](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/CubeBlocks/HydrogenEngine_Definition) and [Reactor Definition](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/CubeBlocks/Reactor_Definition)
- Inventory size, railgun charge, etc all found at [EntityComponents](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/EntityComponents)
- [Undeclared tags for Radio Antenna](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/CubeBlocks/RadioAntenna_Definition)
- [Undeclared tags on Decoy](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/CubeBlocks/Decoy_Definition)
- [Undeclared tags on ship welder & grinder](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/CubeBlocks/ShipTool_Definition)
- [Remove Blueprint from BlueprintClass](https://spaceengineers.wiki.gg/wiki/Modding/Tutorials/SBC/BlueprintClasses#Remove_blueprints_from_existing_classes)
- [Undeclared tags for Respawn Ships](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/RespawnShip_Definition)
- [Animated panels / MaintenancePanel](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/EntityComponents/MaintenancePanelComponent_Definition)
- [Mountpoint features, Disabling all mountpoints, Different mountpoints on build stages](https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/MountPoints)

## Contents
- Generic block things:
  - [`<TieredUpdateTimes>` explained](#tieredupdatetimes-explained)
  - [Block `<VoxelPlacement>` explained](#voxelplacement)
  - [Make a block unbuildable](#make-block-unbuildable)
- [Tags for Blueprint (Blueprints.sbc)](#tags-blueprint)
- [`<WheelPlacementCollider>` explained](#WheelPlacementCollider)
- [TargetLockingComponent (EntityComponents.sbc)](#undeclared-targetlockingcomp)
- [Undeclared tags for Medical Room](#undeclared-medicalroom)
- [Thrusters can only use one resource + fuel formula](#thrusters)
- [Change render distance on multi-LCD blocks](#change-multilcd-renderdistance)
- [Contract custom icon/header](#contracts)

---

<a id="tags-blueprint"></a>
## Tags for Blueprint (Blueprints.sbc)
([Back to top](#top))

Most of them are shown in the game sbcs but some are not, here's all of them with their defaults and explanations:

```xml
<Blueprint>
    <Id>
        <TypeId>BlueprintDefinition</TypeId> <!-- not editable -->
        <SubtypeId></SubtypeId> <!-- unique subtype for the blueprint -->
    </Id>

    <DisplayName></DisplayName> <!-- name to be shown in production GUI when hovering, supports new lines and localization. -->
    <Icon></Icon> <!-- path to .dds or .png icon file to be shown in production GUI. tag can be repeated to overlay (untested if it actually works for the production GUI though). -->

    <!-- list of items required to produce. amounts might be modified by world settings and also refinery computation.
         defaults to empty but it should not be that, instead here's an example item: -->
    <Prerequisites>
        <Item Amount="1000" TypeId="Ore" SubtypeId="Stone" />
        <!-- can add more if needed... -->
    </Prerequisites>

    <!-- list of items that will be produced.
         defaults to empty but it should not be that, instead here's an example item: -->
    <Results>
        <Item Amount="15" TypeId="Ingot" SubtypeId="Stone" />
        <!-- can add more if needed... -->
    </Results>

    <!-- time it takes to build this, before any modifiers provided by production blocks -->
    <BaseProductionTimeInSeconds>1</BaseProductionTimeInSeconds>

    <!-- true will make this blueprint to be found when the game looks up blueprint by result, commonly used by assembler's disassembly mode.
         if none of the blueprints that make the same item have this true (or only one exists), it will just use the first.
     -->
    <IsPrimary>false</IsPrimary>

    <!-- affects ordering in the production GUI, higher numbers are sorted higher.
         for blueprints that have identical Priority, the second sorting criteria is SubtypeId. -->
    <Priority>0</Priority>

    <!-- older way of declaring a single result, still works but not recommended.
         also mind the difference with <Result vs <Item if you go around converting. -->
    <Result Amount="14" TypeId="Ingot" SubtypeId="Stone" />
</Blueprint>
```

---

<a id="make-block-unbuildable"></a>
## Make a block unbuildable
([Back to top](#top))

Blocks can be hidden from build menu by simply `<Public>false</Public>` in its definition.

Existing blocks in world can only be removed manually or by completely removing the block from existance as shown above in [Remove Definition](#remove-definition), but that can have problems with blocks depending on its references, try it though.

However, that does not fully prevent players from building it using projectors or if they have it in toolbar already (which they can also add to by using block picker mods).

To prevent those cases too you need to give it an unobtainable component as the first one and make it deconstruct to scrap (in block's definition).

For unobtainable component just make one up (see Components.sbc) and you also have to create a blueprint for it (Blueprints.sbc) otherwise it crashes, you don't need to add the blueprint to any blueprint class however, meaning it remains uncraftable (See zonechip component in both those files for reference).

For the deconstruction, from battery block definition as an example:
```xml
            <Components>
                <Component Subtype="SteelPlate" Count="20" />
                <Component Subtype="Construction" Count="10" />
                <Component Subtype="PowerCell" Count="80">   <!-- mind the ending with > not /> -->
                    <DeconstructId>
                        <TypeId>Ore</TypeId>
                        <SubtypeId>Scrap</SubtypeId>
                    </DeconstructId>
                </Component>
                <Component Subtype="Computer" Count="25" />
                <Component Subtype="Construction" Count="20" />
                <Component Subtype="SteelPlate" Count="60" />
            </Components>
```
The tag ending with `/>` means it self-closes, so a `<Tag />` == `<Tag></Tag>`, but in this case `<DeconstructId>` has to go *inside* the `<Component>` tag therefore it should not self-close, like shown above.

---

<a id="WheelPlacementCollider"></a>
## `<WheelPlacementCollider>` explained
([Back to top](#top))

Even though this is declared for all blocks, it's only used by blocks attached to MotorSuspension.  
This defines a fake collision cylinder for determining what other blocks can be placed nearby as well as if the wheel can spawn when surrounded by blocks.  
This is used instead of the actual wheel collider because that one has to be a sphere for performance and smoothness reasons.  

Defaults to blank, instead I'm showing the possible tags and their defaults.  

You can also see the fake collider by activating F11's Debug Draw (also turn on draw physics then off again to fix shenanigans) and try to place other blocks near suspension wheels.
```xml
<WheelPlacementCollider>
  <!-- fake wheel diameter, ratio of largest between X and Z from the metric boundingbox -->
  <ColliderDiameter>1.0</ColliderDiameter>
  <!-- fake wheel thickness, ratio of Y from the metric boundingbox -->
  <ColliderHeight>1.0</ColliderHeight>
  <!-- fake wheel offset on Y axis, ratio of Y from the metric boundingbox -->
  <ColliderOffset>0.0</ColliderOffset>
</WheelPlacementCollider>
```
Basically if Diameter and Height are both 1 and offset 0, then the fake wheel will perfectly fit inside the block boundingbox.

If the explanations don't make sense, here's an example of the math involved:  
Given a wheel block that is `LargeGrid 3x1x3`, its metric boundingbox would be `2.5*3 = 7.5m` X and Z, with `2.5*1 = 2.5m` Y.  
Which means:
- `ColliderDiameter` of `0.5` would be `7.5 * 0.5 = 3.75m` for the fake wheel diameter
- `ColliderHeight` of `0.25` would be `2.5 * 0.25 = 0.625m` for the fake wheel thickness


---

<a id="undeclared-targetlockingcomp"></a>
## TargetLockingComponent (EntityComponents.sbc)
([Back to top](#top))

**EDIT:** v203 added all the tags to the sbc alongside adding `Character`-suffixed ones.

This for some unknown reason has no tags declared in the SBC, but the definition actually has 4 tags that one can edit:
```xml
<LockingModifierSmallGrid>2</LockingModifierSmallGrid>
<LockingModifierLargeGrid>1</LockingModifierLargeGrid>
<LockingModifierCharacter>2</LockingModifierCharacter>

<LockingTimeMin>1</LockingTimeMin> <!-- seconds -->
<LockingTimeMax>10</LockingTimeMax>
<LockingTimeMinCharacter>1</LockingTimeMinCharacter>
<LockingTimeMaxCharacter>10</LockingTimeMaxCharacter>

<LockingModifierDistance>10</LockingModifierDistance>
<LockingModifierDistanceCharacter>10</LockingModifierDistanceCharacter>
```
The other component, TargetFocusComponent, does have both its tags mentioned in that file.

The way these are used, pseudocode:
```
DistanceRatio = DistanceBetweenShips / TargetFocusComponent.FocusSearchMaxDistance
SizeModifier = LockingModifierSmallGrid or LockingModifierSmallGrid depending on target grid size

TimeToLock = (DistanceRatio * LockingModifierDistance * SizeModifier) and limited between LockingTimeMin and LockingTimeMax, inclusive
```
Use the Character-suffixed ones if the target is not a grid (code does not specifically check for character here, but it probably limits it elsewhere).

---

<a id="undeclared-medicalroom"></a>
## Undeclared tags for Medical Room
([Back to top](#top))

The self-explanatory ones along with their defaults:
```xml
<RespawnAllowed>true</RespawnAllowed>
<HealingAllowed>true</HealingAllowed>
<RefuelAllowed>true</RefuelAllowed>
<SuitChangeAllowed>true</SuitChangeAllowed>
<SpawnWithoutOxygenEnabled>true</SpawnWithoutOxygenEnabled>
<ForceSuitChangeOnRespawn>false</ForceSuitChangeOnRespawn>
<RespawnSuitName></RespawnSuitName> <!-- character's <Name> not subtypeId -->
```

You can also define what "suits" (characters) can be equipped using this block:
```xml
<CustomWardrobesEnabled>true</CustomWardrobesEnabled> <!-- this is default false, true enables the below list filter -->
<CustomWardRobeNames>
  <Name>SomeCharacterName</Name> <!-- from character's <Name> tag, not SubTypeId -->
  <Name>AndMore...</Name>
</CustomWardRobeNames>
```

Now for the mess that is this offset... first this is the tag and defaults:
```xml
<WardrobeCharacterOffset>
  <X>-1.35</X>
  <Y>-0.9</Y>
  <Z>1.7</Z>
</WardrobeCharacterOffset>
```

If `detector_wardrobe` exists in the model it will be used for the player position, it however needs to be 0.98m above the floor where the character's feet would be.  
Otherwise without the dummy the `<WardrobeCharacterOffset>` is the position of the character but Z is flipped, it's right/up/forwards instead of right/up/back as everything else is in this engine.  

Then it will calculate this continuously:  
`dist = Distance(PlayerFeetPosition, BlockCenterPosition) - WardrobeCharacterOffset.Length`  
Length of WardrobeCharacterOffset is basically distance from 0,0,0 that the vector represents.  
If this `dist` gets higher than 0.5 for a second or so, it'll kick you off the wardrobe, pretty nasty.  

Then the camera is placed relative to `<WardrobeCharacterOffset>` aswell, again with Z flipped, and they're adding -1.15, 0.7, 1.5 to each axis, then the final Z is multiplied by `70 / ClientFieldOfView`.

Then the problem is with leaving the wardrobe, if `<RespawnAllowed>` is true it will use the same logic as respawning for placing the player, but if that is false it will do bad math and place you, from block center (character's feet are their position, so already we're starting head-first in the ceiling) it offsets towards block's forward by `<Size>` tag's highest number. So for a 1x1x1 largegrid, 1m, for a 5x2x3 smallgrid, 5m (the grid size does not matter, which is the issue with that math).  

TL;DR, the math is all weird and wrong in places, what I suggest is:  
- Have a `detector_wardrobe` where the player's feet are supposed to be placed, then move it 0.98m upwards.  
- Set `<WardrobeCharacterOffset>` to the same coordinates as the `detector_wardrobe`, flip Z then add 0.45 to Y, this is so that the camera isn't in the floor (you can freely tweak Z within the regular value and the flipped value, as long as you don't go over those to make the Length larger causing it to kick you off the wardrobe).  
- If respawn is turned off, unfortunately there's no solution for the bad exit position.

---

<a id="thrusters"></a>
## Thrusters can only use one resource
([Back to top](#top))

For example, hydrogen thrusters *only* consume hydrogen, they do not (and cannot) consume electricity.

Here's the formula used by thrusters:
```cs
FuelPerSec = Thruster_MaxPowerConsumption / (Fuel_EnergyDensity * Thruster_Efficiency)
```
The EnergyDensity for Hydrogen is `0.001556`, see GasProperties.sbc.

For electric thrusters, it will just be the Min/MaxPowerConsumption tags in MW.

---

<a id="change-multilcd-renderdistance"></a>
## Change render distance on multi-LCD blocks
([Back to top](#top))

For standalone LCD (`<TypeId>TextPanel</TypeId>`) it has the render distance right in the block definition:
```xml
<MaxScreenRenderDistance>180</MaxScreenRenderDistance>
```
(and that is the default if undeclared)

For blocks that have a different purpose and just so happen to support LCDs, they don't have a setting in the block definition, however using EntityComponents one can change it.

Here's an example of doing it to the big-screen cockpit:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">

    <EntityContainers>
        <Container>
            <Id>
                <TypeId>Cockpit</TypeId>
                <SubtypeId>LargeBlockCockpit</SubtypeId>
            </Id>
            <DefaultComponents>
                <Component BuilderType="MyObjectBuilder_LcdSurfaceComponent" ForceCreate="true"/>
                <Component BuilderType="MyObjectBuilder_MultiTextPanelComponent" SubtypeId="LCD_500m" ForceCreate="true"/>
            </DefaultComponents>
        </Container>
    </EntityContainers>

    <EntityComponents>
        <EntityComponent xsi:type="MyObjectBuilder_MultiTextPanelComponentDefinition">
            <Id>
                <TypeId>MultiTextPanelComponent</TypeId>
                <SubtypeId>LCD_500m</SubtypeId>
            </Id>
            <MaxRenderDistance>500</MaxRenderDistance>
        </EntityComponent>
    </EntityComponents>

</Definitions>
```

---

<a id="TieredUpdateTimes-explained"></a>
## `<TieredUpdateTimes>` explained
([Back to top](#top))

You might've seen these tags on some blocks:
```xml
<TieredUpdateTimes>
    <unsignedInt>60</unsignedInt>
    <unsignedInt>120</unsignedInt>
    <unsignedInt>240</unsignedInt>
</TieredUpdateTimes>
```
What it affects is how frequent the block updates depending if the grid is present for any player or in some cases if other grids are nearby.  
This of course impacts performance so if you're uncertain then don't change them.  

If the tag is missing, they have hardcoded defaults (which so far seems to match the ones from vanilla SBC).

The numbers are ticks between updates (game runs at 60 ticks per game second).  
Value 0 can be used to completely pause the block's update, only if it supports this system of course.

Then the game computes two things per grid:
* **Player Presence Tier**:
  * Normal - grid synchronized to at least one player. **NOTE:** Single-player or player hosted will always have this set to Normal.
  * Tier1 - grid is no longer synchronized to anyone.
  * Tier2 - grid has been Tier1 for ~10 minutes.
* **Grid Presence**: true when another grid is within ~3km (hardcoded distance; checked every ~16.6s), false otherwise. This includes ship's own attached grids like rotors, pistons, wheels

I will now refer to the `<unsignedInt>` in order as Value1, Value2 and Value3.

### Behavior on a block type basis (SE v204):  
"_Standard_" means it the values match 1:1 with Player Presence Tier (Value1 for normal, Value2 for tier1, Value3 for tier2), and it ignores Grid Presence.

* **Gatling/Missile/Interior Turrets**:
  * Value1 used if PlayerPresenceTier is Normal **or** GridPresence is true
  * Otherwise Value2 is used (Value3 is not used)
* **Thrusters**:
  * if PlayerPresenceTier is Normal, Value1 is used
  * Otherwise (Tier1 or Tier2), GridPresence decides if Value2 (true) is used or Value3 (false)
* **Connector**:
  * Value1 if PlayerPresenceTier is Normal **or** GridPresence is true
  * Value2 if PlayerPresenceTier is Tier2 **and** GridPresence is false
  * Value3 otherwise
* **Projector**: PlayerPresenceTier Normal is required for projection to be spawned.
* **Searchlight**: Always uses Value1
* **Reactors**: _Standard_
* **Refinery/Assembler/SurvivalKit**: _Standard_
* **GasGenerator**: _Standard_
* **Custom Turret Controller**: _Standard_

What the updates actually affect on these block types is way more work to dig through.  

And bringing it all together into an example:  
If the XML snippet above is from a Refinery then it will update once per second in singleplayer/player host or if any player is roughly within sync distance of its grid in DS.  
Otherwise, in DS if there's no players online or nobody within sync distance, then it will update once every 2 seconds for the first 10 minutes and then once every 4 seconds past that.

<details>
<summary>For digging through code to update this knowledge:</summary>

- `MyFunctionalBlock.TiersChanged()` for the amount of values used + check overrides for types using it
- `MyFunctionalBlock.GetTimerTime()` for extras that might be using it without Tiers (currently searchlight)
- `MySessionComponentSmartUpdater.UpdateBeforeSimulation()` for grid presence tier

</details>

---

<a id="planet-cloudlayers"></a>
## Planet CloudLayers and fake errors
([Back to top](#top))

Simplified and moved to SE wiki: https://spaceengineers.wiki.gg/wiki/How_to_create_your_own_planet#6.8.1_Modded_CloudLayer_issues

<details>
<summary>In more detail</summary>

CloudLayers section from planet definitions is such a nightmare, let me break it down:

- You're supposed to give it a `Path\TextureName.dds` and it automatically looks for `Path\TextureName_cm.dds` and `Path\TextureName_alphamask.dds`.
- It cares not for your suffixes, if you give it `Texture_cm.dds` it will look for `Texture_cm_cm.dds` and `Texture_cm_alphamask.dds`.
- It only reads the first `<Texture>` so don't bother listing more than one per CloudLayer.
- You get an error in F11 menu for the `Path\TextureName.dds` not existing, which you should ignore as long as the texture actually shows up in game.
- Depending on the definition style at the begining and end, can have different behaviors:
  - Using the old `<Definition xsi:type="PlanetGeneratorDefinition">`:
     - does not forcefully append mod folder to CloudLayers (see below for example).
     - can use textures from game folder.
     - can add a fake texture to get rid of the error (only if you have the real textures in your mod too).
     - can't read textures from mods unless you add the fake texture to get rid of the error.
  - Using the new `<PlanetGeneratorDefinitions>` + `<PlanetGeneratorDefinition>`:
     - forcefully adds mod folder to CloudLayers textures (regardless of them existing in mod folder or not).
        - (e.g. `Textures\Things\Texture.dds` becomes `C:\Steam\WorkshopOrWhatever\YourModId\Textures\Things\Texture.dds`)
     - because of the above, cannot use textures from game folder.
     - cannot add a fake texture to get rid of the error because then mod path is added twice, breaking it.
     - textures in mods are automatically found because of the first point, but previous point breaks it.

`PlanetGeneratorDefinitions.sbc` has the old definitions style.  
`Triton.sbc`, `Pertam.sbc` etc have the new definition style.  
Don't forget that the ending of the file also has to be changed to match.  

So TL;DR my recomandation for linking CloudLayer textures:
- Use old style definition (`<Definition xsi:type="PlanetGeneratorDefinition">`)
- Depending on where you want to use textures from:
  - Game folder: just have the texture name as normal (without the suffixes), you can't avoid the missing texture error though, just ignore it and test it visually.
  - Mod folder: you **must** add a fake texture (a renamed empty .txt file works) so that the game finds it and appends the mod folder path to its path internally, otherwise it remains relative and looks in game folder. Bonus that the missing texture error will be gone too.

</details>

---

<a id="contracts"></a>
## Contract custom icon/header
([Back to top](#top))

They expect exactly 2 textures:
```xml
<Icon>Textures\GUI\Icons\Contracts\RepairContract.dds</Icon> <!-- actual icon -->
<Icon>Textures\GUI\Icons\Contracts\RepairContractHeader.dds</Icon> <!-- banner when selected -->
```

However the game does not properly load icons from contracts. They need to be preloaded by something else and as Patrick found the ideal way is a fake item per icon (because it only preloads its first icon).

Example:  
```xml
<?xml version="1.0"?>
<Definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <PhysicalItems>
        <PhysicalItem xsi:type="MyObjectBuilder_PhysicalItemDefinition">
            <Id>
                <TypeId>PhysicalObject</TypeId>
                <SubtypeId>YourModName_ContractA_Icon</SubtypeId>
            </Id>
            <Icon>Textures\Icons\ContractA_Icon.dds</Icon>
            <DisplayName>Contract Icon Preloader</DisplayName>
            <Public>false</Public>
            <CanPlayerOrder>false</CanPlayerOrder>
            <CanSpawnFromScreen>false</CanSpawnFromScreen>
        </PhysicalItem>
        <PhysicalItem xsi:type="MyObjectBuilder_PhysicalItemDefinition">
            <Id>
                <TypeId>PhysicalObject</TypeId>
                <SubtypeId>YourModName_ContractA_Header</SubtypeId>
            </Id>
            <Icon>Textures\Icons\ContractA_Header.dds</Icon>
            <DisplayName>Contract Icon Preloader</DisplayName>
            <Public>false</Public>
            <CanPlayerOrder>false</CanPlayerOrder>
            <CanSpawnFromScreen>false</CanSpawnFromScreen>
        </PhysicalItem>
        <!-- etc... -->
    </PhysicalItems>
</Definitions>
```

---

<a id="voxelplacement"></a>
## Block `<VoxelPlacement>` explained
([Back to top](#top))

This part of a block definition:
```xml
<VoxelPlacement>
    <!--Possible settings Both,InVoxel,OutsideVoxel,Volumetric. If volumetric set than MaxAllowed and MinAllowed will be used.-->
    <StaticMode>
        <PlacementMode>Volumetric</PlacementMode>
        <MaxAllowed>0.2</MaxAllowed>
        <MinAllowed>0</MinAllowed>
    </StaticMode>
    <DynamicMode>
        <PlacementMode>Volumetric</PlacementMode>
        <MaxAllowed>0.2</MaxAllowed>
        <MinAllowed>0</MinAllowed>
    </DynamicMode>
</VoxelPlacement>
```
Is what determines how the block can be placed inside voxels or outside.  

If this tag is not defined on a block it will fall back to the settings from SessionComponents.sbc.  

Now to explain how it works.  

### For `<PlacementMode>` values:  
- `None` = can't be placed regardless of voxels.  
- `Both` = fully permissive, allowed both inside and outside of voxels.  
- `InVoxel` = can only be placed if any boundingbox corner is inside voxels.  
- `OutsideVoxel` = can only be placed if none of its boundingbox corners are inside voxels.  
  NOTE: it can still be placed inside with its middle if the block is large enough, if you wish for any part to not touch voxels use Volumetric with both min and max as 0 instead.  
- `Volumetric` = determines how much inside or outside voxels it can be, configured using `<MinAllowed>`/`<MaxAllowed>` tags, see blow for details.


### For the `<MinAllowed>`/`<MaxAllowed>` tags:
Only used if `<PlacementMode>Volumetric</PlacementMode>`.  
Range for these tags are 0.0 to 1.0 equivalent to 0% to 100% of block's volume intersecting voxels.  
**NOTE:** the code calculating volume ratio only gets to 0.5-0.75 tops (jitters between these) in best case scenario, but with cubebuilder raycasting to surface it realistically goes up to 0.5.  
- Min is how much is required be inside voxels meaning it can't be placed outside of voxels if this is above 0.  
- Max is how much to allow inside voxels.  
Both 0 will act similar to `OutsideVoxel` but with a volume check instead of checking corners.


### What the `<StaticMode>` vs `<DynamicMode>` mean:  
- It has nothing to do with a cubegrid's physical static-ness.
- Static is used when aiming at a cubegrid or at a voxel with "local grid mode", or basically if your block is restricted to a 3D grid then it's likely using Static mode in this.  
- Dynamic is opposite, if you can freely move the block without a 3D grid, even when aiming at a voxel, then it uses Dynamic mode.  

I recommend to not care about the distinction between Static or Dynamic and set both to the same exact settings. This is what Keen also does.