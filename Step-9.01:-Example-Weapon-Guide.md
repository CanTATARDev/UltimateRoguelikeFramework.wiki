# URF Example Weapons Guide

## Overview

URF includes pre-configured example Data Asset classes for each weapon type. These are useful for quick testing because most weapon values are already configured. In many cases, you only need to assign the correct weapon actor class.

This guide also covers the new per-weapon targeting settings, which allow each weapon to define its own target rules.

---

## Available Example Data Asset Classes

### URFExampleProjectileDataAsset - Magic Wand Style

```text
Content Browser
-> Create
-> Data Asset
-> URFExampleProjectileDataAsset
```

Pre-configured values:

```text
Weapon Type -> Projectile
Targeting Type -> Nearest Enemy
Damage -> 15
Cooldown -> 1.5
Speed -> 800
Pierce -> 0
Duration -> 3
```

Recommended use:

```text
Set ActorClass to your projectile actor Blueprint.
```

---

### URFExampleMeleeDataAsset - Garlic Style

```text
Content Browser
-> Create
-> Data Asset
-> URFExampleMeleeDataAsset
```

Pre-configured values:

```text
Weapon Type -> Melee
Targeting Type -> Area
Damage -> 10
Cooldown -> 999
Area -> 200
Duration -> 0
```

This style usually spawns once and stays active.

Recommended use:

```text
Set ActorClass to your melee/aura actor Blueprint.
```

---

### URFExampleAreaDataAsset - Santa Water Style

```text
Content Browser
-> Create
-> Data Asset
-> URFExampleAreaDataAsset
```

Pre-configured values:

```text
Weapon Type -> Area
Targeting Type -> Area
Damage -> 25
Cooldown -> 3
Area -> 150
Duration -> 5
Amount -> 2
```

Recommended use:

```text
Set ActorClass to your area damage actor Blueprint.
```

---

### URFExampleOrbitDataAsset - King Bible Style

```text
Content Browser
-> Create
-> Data Asset
-> URFExampleOrbitDataAsset
```

Pre-configured values:

```text
Weapon Type -> Orbit
Targeting Type -> None
Damage -> 20
Cooldown -> 999
Area -> 180
Amount -> 3
```

This style usually spawns orbiting actors once and keeps them around the player.

Recommended use:

```text
Set ActorClass to your orbit actor Blueprint.
```

---

### URFExampleBeamDataAsset - Death Spiral Style

```text
Content Browser
-> Create
-> Data Asset
-> URFExampleBeamDataAsset
```

Pre-configured values:

```text
Weapon Type -> Beam
Targeting Type -> None
Damage -> 18
Cooldown -> 999
Area -> 800
Speed -> 45
```

Recommended use:

```text
Set ActorClass to your beam actor Blueprint.
```

---

### URFExampleSummonDataAsset - Bone Style

```text
Content Browser
-> Create
-> Data Asset
-> URFExampleSummonDataAsset
```

Pre-configured values:

```text
Weapon Type -> Summon
Targeting Type -> Nearest Enemy
Damage -> 30
Cooldown -> 8
Duration -> 15
Amount -> 2
Speed -> 400
```

Recommended use:

```text
Set ActorClass to your summon actor Blueprint.
```

---

### URFExamplePassiveDataAsset - Laurel Style

```text
Content Browser
-> Create
-> Data Asset
-> URFExamplePassiveDataAsset
```

Pre-configured values:

```text
Weapon Type -> Passive
Targeting Type -> None
Damage -> 0
Cooldown -> 999
Area -> 100
Duration -> 0
```

Recommended use:

```text
Use this for passive effects or stat-style behavior.
```

---

## Quick Test Steps

### Step 1: Create Example Data Asset

1. Right-click in Content Browser
2. Select **Data Asset**
3. Choose the desired example data asset class
4. Example: `URFExampleMeleeDataAsset`
5. Name it, for example `DA_MyGarlic`

### Step 2: Assign Actor Class

1. Open the Data Asset
2. Find the Actor Class section
3. Set `ActorClass` to your weapon actor Blueprint
4. Save

Example:

```text
ActorClass -> BP_MyGarlicActor
```

### Step 3: Add Weapon to Player

Add the Data Asset to your player's `URFWeaponComponent`.

For quick testing:

```text
Player Blueprint
-> URFWeaponComponent
-> Starting Weapons
-> Add DA_MyGarlic
```

For level-up selection:

```text
Player Blueprint
-> URFLevelUpSystem
-> Available Weapons Pool
-> Add DA_MyGarlic
```

### Step 4: Test

Press Play.

Expected result:

```text
Weapon auto-fires or activates
Enemy actors are targeted
Damage is applied
Weapon cooldown and behavior match the Data Asset
```

---

## Per-Weapon Targeting

Weapons can now override targeting settings individually.

This is useful when different weapons should target different actor types.

Examples:

- A boss-only weapon
- A door-only weapon
- A weapon that only damages enemies with a specific tag
- A weapon that only fires when a valid target exists

---

## Per-Weapon Targeting Settings

In a weapon Data Asset, use the Targeting section.

### Override Targeting Settings

```text
Override Targeting Settings -> true
```

When enabled, this weapon uses its own targeting filters instead of only relying on the global weapon component targeting settings.

### Targetable Classes

```text
Targetable Classes
+-- BP_BossEnemy
```

Use this when the weapon should only target specific actor classes.

### Targetable Tags

```text
Targetable Tags
+-- Boss
```

Use this when the weapon should only target actors with specific tags.

### Target Unspecified Actors

```text
Target Unspecified Actors -> false
```

When false, actors that do not match the configured class/tag filters are ignored.

For strict filters such as boss-only or door-only weapons, keep this false.

### Only Fire When Target Available

```text
Only Fire When Target Available -> true
```

When true, the weapon will not fire unless a valid target exists.

This is useful for weapons that should stay idle until their specific target type is present.

### Targeting Range Override

```text
Targeting Range Override -> 0
```

When set to 0, the weapon uses the global targeting range.

Set a positive value if this weapon should have its own targeting range.

---

## Example: BossKiller Weapon

Goal:

```text
Only target Boss actors.
Only damage Boss actors.
Do nothing when no Boss exists.
Ignore normal enemies.
```

Weapon Data Asset settings:

```text
Override Targeting Settings -> true
Targetable Tags
+-- Boss

Target Unspecified Actors -> false
Only Fire When Target Available -> true
Targeting Range Override -> 0
```

Boss actor setup:

```text
Actor Tags
+-- Boss
```

If your boss inherits from `AURFTestEnemy`, make sure it does not also automatically add the regular `Enemy` tag unless you want it to be targetable by normal enemy-targeting weapons.

For production enemies using `URFEnemyLogicComponent`:

```text
Auto Add Enemy Tag -> false
```

or:

```text
Auto Enemy Tag -> Boss
```

depending on your desired targeting setup.

---

## Example: DoorOnly Weapon

Goal:

```text
Only attack doors.
Ignore enemies.
Do not fire unless a door exists.
```

Weapon Data Asset settings:

```text
Override Targeting Settings -> true
Targetable Tags
+-- Door

Target Unspecified Actors -> false
Only Fire When Target Available -> true
```

Door actor setup:

```text
Actor Tags
+-- Door
```

---

## Example: Normal Enemy Weapon

Goal:

```text
Attack regular enemies.
Ignore bosses or special targets unless they also use the Enemy tag.
```

Weapon Data Asset settings:

```text
Override Targeting Settings -> true
Targetable Tags
+-- Enemy

Target Unspecified Actors -> false
Only Fire When Target Available -> true
```

Enemy actor setup:

```text
Actor Tags
+-- Enemy
```

For production enemies using `URFEnemyLogicComponent`, this is the default behavior:

```text
Auto Add Enemy Tag -> true
Auto Enemy Tag -> Enemy
```

---

## Example: Mixed Boss and Minion Setup

Scenario:

```text
Boss and minions are around the player.
Normal weapons should target minions.
BossKiller should target only the boss.
BossKiller should not fire if no boss exists.
```

Minion setup:

```text
Auto Add Enemy Tag -> true
Auto Enemy Tag -> Enemy
```

Boss setup:

```text
Auto Add Enemy Tag -> false
Actor Tags
+-- Boss
```

Normal weapon:

```text
Override Targeting Settings -> true
Targetable Tags
+-- Enemy
Target Unspecified Actors -> false
Only Fire When Target Available -> true
```

BossKiller weapon:

```text
Override Targeting Settings -> true
Targetable Tags
+-- Boss
Target Unspecified Actors -> false
Only Fire When Target Available -> true
```

Result:

```text
Normal weapons attack minions.
BossKiller attacks the boss.
BossKiller stays idle when no boss exists.
```

---

## Targeting Type vs Weapon Type

`Weapon Type` controls what kind of weapon actor or behavior is created.

Examples:

```text
Projectile
Melee
Area
Orbit
Beam
Summon
Passive
```

`Targeting Type` controls how the weapon chooses or uses a target.

Examples:

```text
None
Nearest Enemy
Area
```

Some weapon types do not need an aimed target.

Examples:

```text
Orbit weapons often use Targeting Type -> None
Beam weapons may use Targeting Type -> None
Melee aura weapons may use Targeting Type -> Area
```

For strict target filtering, use the per-weapon targeting override settings described above.

---

## Common Example Setups

### Garlic Test

```text
1. Create URFExampleMeleeDataAsset -> DA_GarlicTest
2. ActorClass -> BP_MyGarlicActor
3. Add DA_GarlicTest to Starting Weapons
4. Press Play
```

Expected result:

```text
Spawns once and deals continuous area damage.
```

---

### Magic Wand Test

```text
1. Create URFExampleProjectileDataAsset -> DA_WandTest
2. ActorClass -> BP_MyProjectileActor
3. Add DA_WandTest to Starting Weapons
4. Press Play
```

Expected result:

```text
Fires projectiles at the nearest valid target.
```

---

### Santa Water Test

```text
1. Create URFExampleAreaDataAsset -> DA_WaterTest
2. ActorClass -> BP_MyAreaActor
3. Add DA_WaterTest to Starting Weapons
4. Press Play
```

Expected result:

```text
Creates area damage zones every few seconds.
```

---

## Troubleshooting

### Weapon Does Not Fire

Check:

1. `URFWeaponComponent -> Auto Fire Enabled` is true
2. The weapon Data Asset is added to Starting Weapons or acquired through level-up
3. Cooldown is not extremely high unless the weapon is intended to spawn once
4. The weapon has a valid `ActorClass` if required
5. A valid target exists in range
6. If `Only Fire When Target Available` is true, the weapon will stay idle until a valid target exists
7. If per-weapon targeting is enabled, the target actor must match the weapon's class/tag filters

### BossKiller Does Not Fire

Check:

1. Boss actor has the `Boss` tag
2. Weapon has `Override Targeting Settings -> true`
3. Weapon has `Targetable Tags -> Boss`
4. `Target Unspecified Actors -> false`
5. Boss is within targeting range
6. `Only Fire When Target Available` is enabled only if you want the weapon to wait for bosses

### Weapon Still Hits Normal Enemies

Check:

1. `Override Targeting Settings` is enabled
2. `Targetable Tags` only contains the intended tag
3. `Target Unspecified Actors` is false
4. The normal enemy does not also have the special tag
5. The weapon actor is receiving the correct damage filter from the weapon component

### ActorClass Is Missing

Check:

1. Open the weapon Data Asset
2. Find the Actor Class section
3. Assign the correct Blueprint actor class
4. Save the Data Asset

---

## Notes

- Example Data Assets are intended for fast setup and testing.
- For production weapons, duplicate an example Data Asset and tune the values.
- Use per-weapon targeting when different weapons should prefer different target types.
- Use tags such as `Enemy`, `Boss`, `Door`, or `Breakable` to create clear targeting rules.