Not all SBC tags are declared in vanilla files, this list has the ones I found/remembered.

NOTE: All numbers are float (can have decimal points) unless otherwise specified in the comment next to it.

NOTE: Boolean values should always be lower case, a `False` or `True` will throw XML errors.

### Multiple Icons (stacked)
You can stack multiple icons for the same block, item, etc.
This should work on anything that has the `<Icon>` tag (which is all definitions, but not all of them actually use it).
To do it, simply declare `<Icon>` multiple times, no wrapping tag or anything, example:
```xml
<Icon>Textures\Icons\SomeIcon.dds</Icon>
<Icon>Textures\Icons\SomeOverlayedIcon.dds</Icon>
```

---

### Remove definition
Mind that this might not always work or it can cause crashes because other things refer to the definition you've removed.
It can work in some cases, like respawn ships.

Using it is simply adding `Enabled="false"` inside the opening tag of the definition.

Here's an example:
```xml
    <Ship Enabled="false">
      <Id>
        <TypeId>RespawnShipDefinition</TypeId>
        <SubtypeId>RespawnSpacePod</SubtypeId>
      </Id>
...
```

NOTE: do not strip the definition of other tags, they still have to be validly processed and loaded before they're getting removed =) I know, it's weird.

---

### Random model for a droppable item
Only works for items.  
The game itself uses it for ores too (in combination with DebrisModels.sbc), although declaring these manually should override their behavior.  

Usage example:
```xml
<Models>
    <Model>Models\SomeModel1.mwm</Model>
    <Model>Models\SomeModel2.mwm</Model>
    <Model>Models\SomeModelWhatever.mwm</Model>
</Models>
```

If this list is declared, `<Model>` tag gets ignored.

---

### Undeclared tags on Radio Antenna

and their defaults:
```xml
<MaxBroadcastRadius>50000</MaxBroadcastRadius>
<LightningRodRadiusLarge>10</LightningRodRadiusLarge>
<LightningRodRadiusSmall>2</LightningRodRadiusSmall>
```
The way LightningRod ones work is it simply chooses the one that matches the grid size, there's nothing fancy about it.

---

### Undeclared tags on Decoy

```xml
<LightningRodRadiusLarge>50</LightningRodRadiusLarge>
<LightningRodRadiusSmall>10</LightningRodRadiusSmall>
```
The way LightningRod ones work is it simply chooses the one that matches the grid size, there's nothing fancy about it.

---

### Undeclared tags on ship welder & grinder

```xml
<SensorOffset>0</SensorOffset> <!-- shifts center of welding/grinding sphere forwards/backwards; if model's detector_shiptool is scaled this will get affected by it (making it no longer in meters) -->
```

---

### Undeclared tags on Ammo (Ammos.sbc)
Straightforward, here's all the tags available to ammo.

**Projectile ammo:**
```xml
<ProjectileCount>1</ProjectileCount> <!-- integer value. amount of projectiles to spawn, each will be subject to gun's DeviateShotAngle allowing for shotguns -->
<ProjectileHealthDamage>0</ProjectileHealthDamage> <!-- damage to characters -->
<HeadShot>false</HeadShot>
<ProjectileHeadShotDamage>120</ProjectileHeadShotDamage> <!-- replaced damage if it hits a character's head, only used if HeadShot is true -->
<ProjectileMassDamage>0</ProjectileMassDamage> <!-- damage to everything else -->
<ProjectileExplosionDamage>0</ProjectileExplosionDamage>
<ProjectileExplosionRadius>0</ProjectileExplosionRadius> <!-- meters -->
<ProjectileHitImpulse>0</ProjectileHitImpulse> <!-- in newton-seconds; half to everythong except characters which get x50. just keen things -->
<ProjectileOnHitEffectName>Hit_BasicAmmoSmall</ProjectileOnHitEffectName> <!-- particle subtypeId -->
<ProjectileTrailColor x="1" y="1" z="1" /> <!-- X/Y/Z == R/G/B, can go past 1 to create glow/bloom -->
<ProjectileTrailMaterial></ProjectileTrailMaterial> <!-- transparent material subtypeId -->
<ProjectileTrailProbability>1.0</ProjectileTrailProbability> <!-- 0.0 to 1.0 as chance percentage -->
<ProjectileTrailScale>0.1</ProjectileTrailScale> <!-- has a small random and scales with FOV a bit too, it does not have a unit, eyeball it -->
```
**Missile ammo:**
```xml
<MissileSkipAcceleration>false</MissileSkipAcceleration> <!-- if true, uses ammo's DesiredSpeed as the constant speed -->
<MissileAcceleration>0</MissileAcceleration> <!-- m/s/s, only works if MissileSkipAcceleration is false; max speed is DesiredSpeed, capped spherically -->
<MissileExplosionDamage>0</MissileExplosionDamage>
<MissileExplosionRadius>0</MissileExplosionRadius> <!-- meters -->
<MissileGravityEnabled>false</MissileGravityEnabled> <!-- whether missile is affected by natural gravity. artificial is always ignored. NOTE: gravity is retrieved only once on missile spawn. -->
<MissileHealthPool>0</MissileHealthPool> <!-- block health it can penetrate -->
<MissileInitialSpeed>0</MissileInitialSpeed> <!-- m/s -->
<MissileMass>0</MissileMass> <!-- in kg like everywhere else -->
<MissileModelName></MissileModelName> <!-- path to model .mwm, defaults null but should probably not be left as such -->
<MissileTrailEffect>Smoke_Missile</MissileTrailEffect> <!-- particle subtypeId -->
```

---

### Undeclared tags on TargetLockingComponent (EntityComponents.sbc)
This for some unknown reason has no tags declared in the SBC, but the definition actually has 4 tags that one can edit:
```xml
<LockingModifierSmallGrid>2</LockingModifierSmallGrid>
<LockingModifierLargeGrid>1</LockingModifierLargeGrid>
<LockingTimeMin>1</LockingTimeMin> <!-- seconds -->
<LockingTimeMax>10</LockingTimeMax>
<LockingModifierDistance>10</LockingModifierDistance>
```
The other component, TargetFocusComponent, does have both its tags mentioned in that file.

The way these are used, pseudocode:
```
DistanceRatio = DistanceBetweenShips / TargetFocusComponent.FocusSearchMaxDistance
SizeModifier = LockingModifierSmallGrid or LockingModifierSmallGrid depending on target grid size

TimeToLock = (DistanceRatio * LockingModifierDistance * SizeModifier) and limited between LockingTimeMin and LockingTimeMax, inclusive
```

---

### Undeclared Ratio for reactor
In reactors' `<FuelInfo>` tag you can also have a `<Ratio>` tag:
```xml
<FuelInfos>
    <FuelInfo>
        <Id>
            <TypeId>Ingot</TypeId>
            <SubtypeId>Uranium</SubtypeId>
        </Id>
        <Ratio>1</Ratio>
    </FuelInfo>
</FuelInfos>
```
There's also `<FuelProductionToCapacityMultiplier>` that is default 3600 if undeclared (which is not declared for reactor).

And while we're here...
Reactor fuel formula:
```cs
MaxFuelPerSecond = ((MaxPowerOutput / FuelProductionToCapacityMultiplier * Fuel_Ratio) / Fuel_Mass)
```

Hydrogen engine fuel formula:
```cs
MaxFuelPerSecond = MaxPowerOutput / FuelProductionToCapacityMultiplier
```

Both of these scale with current power output percentage.

---

### Thrusters can only use one resource
For example, hydrogen thrusters *only* consume hydrogen, they do not (and cannot) consume electricity.

Here's the formula used by thrusters:
```cs
FuelPerSec = Thruster_MaxPowerConsumption / (Fuel_EnergyDensity * Thruster_Efficiency)
```
The EnergyDensity is in GasProperties.sbc for the chosen fuel.

For electric thrusters, it will just be the Min/MaxPowerConsumption tags in MW.

---

### Inventory size? Railgun charge? EntityComponents.sbc!

EntityComponents.sbc is just a declaration of components, the EntityContainers.sbc is what links entities (blocks, characters, etc) to entity components.

Some vanilla cargo containers have their inventory volume declared there aswell as railguns' charge and capacity.

For inventories the `<Size x="0.4" y="1" z="1" />` tag is simply 3D volume, it will get the final volume from `X * Y * Z` which in this case is 0.4 m3.

---

### Conveyor network support

Only specific block types can connect to conveyor network, as of SE v201 those are:
<details><summary>Click to see list</summary>
<p>

```
AirVent
Assembler
CargoContainer
Cockpit
Collector
ContractBlock
Conveyor
ConveyorConnector
ConveyorSorter
CryoChamber
Drill
ExtendedPistonBase
HydrogenEngine
LargeGatlingTurret
LargeMissileTurret
MedicalRoom
MotorAdvancedRotor
MotorAdvancedStator
MotorStator
OxygenFarm
OxygenGenerator
OxygenTank
Parachute
PistonTop
Reactor
Refinery
SafeZoneBlock
ShipConnector
ShipGrinder
ShipWelder
SmallMissileLauncher
SmallMissileLauncherReload
StoreBlock
SurvivalKit
TargetDummyBlock
Thrust
```

</p>
</details>

---

### Hidden tags for Medical Room

The self-explanatory ones along with their defaults:
```xml
<RespawnAllowed>true</RespawnAllowed>
<HealingAllowed>true</HealingAllowed>
<RefuelAllowed>true</RefuelAllowed>
<SuitChangeAllowed>true</SuitChangeAllowed>
<ForceSuitChangeOnRespawn>false</ForceSuitChangeOnRespawn>
<SpawnWithoutOxygenEnabled>true</SpawnWithoutOxygenEnabled>
<WardrobeCharacterOffset>
  <X>-1.35</X>
  <Y>-0.9</Y>
  <Z>1.7</Z>
</WardrobeCharacterOffset>
```

You can also define what "suits" (characters) can be equipped using this block:
```xml
<CustomWardrobesEnabled>true</CustomWardrobesEnabled> <!-- this is default false, true enables the below list filter -->
<CustomWardRobeNames>
  <Name>SomeCharacterName</Name> <!-- from character's <Name> tag, not SubTypeId -->
  <Name>AndMore...</Name>
</CustomWardRobeNames>
```

---

### Hidden SBC tags for Respawn Ships

I'm just gonna post all of them, with their types and default values:
```xml
<Prefab></Prefab> <!-- prefab SubTypeId (never file name), defaults to null -->
<CooldownSeconds>0</CooldownSeconds> <!-- integer value -->
<SpawnWithDefaultItems>true</SpawnWithDefaultItems>
<UseForSpace>false</UseForSpace>
<MinimalAirDensity>0.7</MinimalAirDensity>
<UseForPlanetsWithAtmosphere>false</UseForPlanetsWithAtmosphere>
<UseForPlanetsWithoutAtmosphere>false</UseForPlanetsWithoutAtmosphere>
<PlanetDeployAltitude>500</PlanetDeployAltitude> <!-- nullable float, can be set to null like: <PlanetDeployAltitude xsi:nil="true" />  -->

<InitialLinearVelocity x="0" y="0" z="0" />
<InitialAngularVelocity x="0" y="0" z="0" />

<HelpTextLocalizationId></HelpTextLocalizationId> <!-- string value, defaults null -->
<SpawnNearProceduralAsteroids>true</SpawnNearProceduralAsteroids>

<PlanetTypes> <!-- only spawns on these planets, defaults to all planets if undeclared -->
  <PlanetType>SomePlanetSubtype</PlanetType>
  <PlanetType>SomeOtherSubtype</PlanetType>
  <PlanetType>etc...</PlanetType>
</PlanetTypes>

<SpawnPosition x="0" y="0" z="0"> <!-- defaults to null, which you can achieve by removing the tag or using: <SpawnPosition xsi:nil="true" />  -->

<SpawnPositionDispersionMin>0</SpawnPositionDispersionMin>
<SpawnPositionDispersionMax>10000</SpawnPositionDispersionMax>
```

---

### Disabling mountpoints

You cannot disable mountpoints like keen does with an empty list, I've no idea why but they have a special check for it, if it's a modded one and empty tags, it will auto-generate it as if it's not declared at all.

To work around this you can declare a disabled mountpoint:
```xml
<MountPoints>
  <MountPoint Side="Back" StartX="0" StartY="0" EndX="0" EndY="0" Enabled="false" />
</MountPoints>
```

Which brings us to another tip, disabling mountpoints like above with `Enabled="False"` allows you to use that mountpoint as a purely airtight-contributing surface, so you can make an entire side that is airtight without it being mountable too.