Not all SBC tags are declared in vanilla files, this list has the ones I found/remembered.


### Multiple Icons (stacked)
You can stack multiple icons for the same block, item, etc.
This should work on anything that has the `<Icon>` tag (which is all definitions, but not all of them actually use it).
To do it, simply declare `<Icon>` multiple times, no wrapping tag or anything, example:
```xml
<Icon>Textures\Icons\SomeIcon.dds</Icon>
<Icon>Textures\Icons\SomeOverlayedIcon.dds</Icon>
```

---

### Random model for a droppable item
Only works for non-ore item types because ores hardcodedly this feature for their model diversity too.
Usage example:
```xml
<Models>
    <Model>Models\SomeModel1.mwm</Model>
    <Model>Models\SomeModel2.mwm</Model>
    <Model>Models\SomeModelWhatever.mwm</Model>
</Models>
```

---

### Undeclared tags on Radio Antenna

```xml
<MaxBroadcastRadius> float = 50000
<LightningRodRadiusLarge> float = 10
<LightningRodRadiusSmall> float = 2
```
The way LightningRod ones work is it simply chooses the one that matches the grid size, there's nothing fancy about it.

---

### Undeclared tags on Decoy

```xml
<LightningRodRadiusLarge> float = 50
<LightningRodRadiusSmall> float = 10
```
The way LightningRod ones work is it simply chooses the one that matches the grid size, there's nothing fancy about it.

---

### Undeclared tags on Ammo (Ammos.sbc)
Straightforward, here's all the tags available to ammo.

**Projectile ammo:**
```xml
<ProjectileCount> integer = 1
<ProjectileHealthDamage> float   - damage to characters
<HeadShot> bool
<ProjectileHeadShotDamage> float = 120
<ProjectileMassDamage> float   - damage to grids
<ProjectileExplosionDamage> float
<ProjectileExplosionRadius> float
<ProjectileHitImpulse> float
<ProjectileOnHitEffectName> string = "Hit_BasicAmmoSmall"  - particle subtypeId
<ProjectileTrailColor x="1" y="1" z="1" />   - can go past 1 to create glow/bloom
<ProjectileTrailMaterial> string
<ProjectileTrailProbability> float = 1
<ProjectileTrailScale> float = 0.1
```
**Missile ammo:**
```xml
<MissileAcceleration> float
<MissileExplosionDamage> float
<MissileExplosionRadius> float
<MissileGravityEnabled> bool
<MissileHealthPool> float   - block health it can penetrate
<MissileInitialSpeed> float
<MissileMass> float
<MissileModelName> string
<MissileSkipAcceleration> bool
<MissileTrailEffect> string   - particle subtypeId
```

---

### Undeclared tags on TargetLockingComponent (EntityComponents.sbc)
This for some unknown reason has no tags declared in the SBC, but the definition actually has 4 tags that one can edit:
```xml
<LockingModifierSmallGrid> float = 2
<LockingModifierLargeGrid> float = 1
<LockingTimeMin> float = 1
<LockingTimeMax> float = 10
<LockingModifierDistance> float = 10
```
The other component, TargetFocusComponent, does have both its tags mentioned in that file.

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
  <Name>SomeCharacterName</Name>
  <Name>AndMore...</Name>
</CustomWardRobeNames>
```
NOTE: This uses the character's `<Name>` tag which it *should not* differ from the subtype but mentioning in case it does so you know which one to input.

---

### Hidden SBC tags for Respawn Ships

I'm just gonna post all of them, with their types and default values:
```xml
<Prefab> string = null
<CooldownSeconds> integer = 0
<SpawnWithDefaultItems> bool = true
<UseForSpace> bool = false
<MinimalAirDensity> float = 0.7
<UseForPlanetsWithAtmosphere> bool = false
<UseForPlanetsWithoutAtmosphere> bool = false
<PlanetDeployAltitude> nullable float = 500

<InitialLinearVelocity x="0" y="0" z="0" />
<InitialAngularVelocity x="0" y="0" z="0" />

<HelpTextLocalizationId> string = null
<SpawnNearProceduralAsteroids> bool = true

<PlanetTypes> list of <PlanetType> string, example:
<PlanetTypes>
  <PlanetType>SomePlanetSubtype</PlanetType>
  <PlanetType>SomeOtherSubtype</PlanetType>
  <PlanetType>Etc</PlanetType>
</PlanetTypes>

<SpawnPosition> nullable Vector3 = null; examples:
<SpawnPosition xsi:nil="true" /> (same as undeclared)
<SpawnPosition x="0" y="0" z="0">

<SpawnPositionDispersionMin> float = 0
<SpawnPositionDispersionMax> float = 10000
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