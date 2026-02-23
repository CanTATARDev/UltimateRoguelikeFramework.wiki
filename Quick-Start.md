# Ultimate Roguelike Framework - Quick Start Guide

**Version:** 1.5.0  
**Last Updated:** 2026-02-18  
**Estimated Time:** 5-15 minutes

---

## 🚀 5-MINUTE SETUP (Basic Playable Game)

Get a basic Vampire Survivors-style game running in just 5 minutes!

### Step 1: Create Game Instance (1 minute)

1. Right-click in Content Browser → **Blueprint Class** → Search "URFGameInstance"
2. Name it: `BP_URFGameInstance`
3. Open Blueprint → Add PowerUp Data Assets to **Available PowerUps** array:
   - `DA_Might` (damage boost)
   - `DA_MaxHealth` (health boost)
   - `DA_MoveSpeed` (speed boost)
4. **Project Settings** → Maps & Modes → **Game Instance Class** → Select `BP_URFGameInstance`

### Step 2: Setup Player Character (2 minutes)

1. Open your player Blueprint (or create one from Character class)
2. Add these components:
   - **URFHealthComponent** (health management)
   - **URFExperienceComponent** (leveling system)
   - **URFWeaponComponent** (weapon management)
   - **URFCurrencyComponent** (gold collection)
   - **URFPlayerStatsComponent** (stat bonuses)
   - **URFLevelUpSystem** (card selection)
   - **URFTargetingComponent** (weapon targeting)

3. In **URFPlayerStatsComponent**:
   - Set **Stats Data Asset** → `DA_DefaultPlayerStats`

4. In **URFWeaponComponent**:
   - Add starting weapon to **Starting Weapons** array → `DA_MagicWand`

5. In **URFLevelUpSystem**:
   - Add weapons to **Available Weapons Pool** array:
     - `DA_MagicWand`
     - `DA_Knife`
     - `DA_Garlic`

### Step 3: Setup Game Director (1 minute)

1. In your level, add actor: **URFGameDirector**
2. Configure:
   - **Wave Data Asset** → `DA_DefaultWaves`
   - **Endless Mode** → `true` (or set Time Limit to 1800 for 30 min)
   - **Auto Find And Follow Player** → `true`

### Step 4: Create Simple UI (1 minute)

1. Create Widget Blueprint: `WBP_PlayerHUD`
2. Add these elements:
   - **Progress Bar** for Health
   - **Progress Bar** for XP
   - **Text Block** for Level

3. In Event Graph:
```
Event Tick
  ↓
Get Player Health Percentage (Easy UI) → Set Health Bar Percent
  ↓
Get Player XP Percentage (Easy UI) → Set XP Bar Percent
  ↓
Get Player Level (Easy UI) → Format Text ("Level {0}") → Set Level Text
```

4. Add to viewport in Player Blueprint **Event Begin Play**

### Step 5: Test! (30 seconds)

Press **Play**! You now have:
- ✅ Player with health and XP
- ✅ Magic Wand weapon auto-firing
- ✅ Enemies spawning in waves
- ✅ Level up system with card selection
- ✅ Basic UI showing stats

---

## ⚡ 10-MINUTE ADVANCED SETUP

Build a complete roguelike with all features in 10 minutes!

### Step 1: Enhanced Player Setup (2 minutes)

**Add More Components:**
1. **URFVacuumComponent** (pickup collection)
2. **URFSeparationComponent** (smooth movement)

**Configure Weapon Component:**
1. Add more starting weapons:
   - `DA_MagicWand`
   - `DA_Garlic`
2. Set **Max Weapon Slots** → `6`
3. Enable **Auto Fire** → `true`

**Configure Level Up System:**
1. Add all weapons to **Available Weapons Pool**:
   - `DA_MagicWand`, `DA_Knife`, `DA_Garlic`, `DA_HolyWand`, `DA_KingBible`, `DA_SantaWater`
2. Add fallback cards to **Fallback Cards Pool**:
   - `DA_FallbackHealthRestore`
   - `DA_FallbackCurrencyBonus`
   - `DA_FallbackXPBonus`
3. Enable **Use Fallback Cards** → `true`

### Step 2: Create Level Up UI (3 minutes)

1. Create Widget: `WBP_LevelUpMenu`
2. Add 3 buttons for card selection
3. In Event Graph:

```
Event On Level Up Card Selection (Card Options)
  ↓
Pause Game
  ↓
For Each (Card Options) with Index
    ↓
    Get Card Name (Easy UI) → Set Button Text
    Get Card Description (Easy UI) → Set Button Tooltip
    Get Card Icon (Easy UI) → Set Button Icon

Event On Button Clicked (Button Index)
  ↓
Select Card (Easy UI) with Button Index
  ↓
Resume Game
  ↓
Remove from Parent
```

4. Bind to Level Up System in Player Blueprint:
```
Event Begin Play
  ↓
Get Component (URFLevelUpSystem)
  ↓
Bind Event to On Level Up Card Selection
    ↓
    Create Widget (WBP_LevelUpMenu)
    Add to Viewport
```

### Step 3: Setup PowerUp Shop (2 minutes)

1. Create Widget: `WBP_PowerUpShop`
2. Add scroll box with buttons for PowerUps
3. In Event Graph:

```
Event Construct
  ↓
Get Shop Items (Easy UI) → Shop Items
  ↓
For Each (Shop Items)
    ↓
    Create Button Widget
    Set Text (Display Name)
    Set Cost Text (Current Cost)
    Set Enabled (Can Afford AND NOT Is Max Level)

Event On Buy Button Clicked (PowerUp ID)
  ↓
Purchase PowerUp (Easy UI) with PowerUp ID
  ↓
Refresh Shop (Easy UI)
```

4. Open shop with a key press in Player Blueprint:
```
Event Input Action (Shop Key)
  ↓
Open Shop (Easy UI)
```

### Step 4: Enhanced Enemy Setup (1 minute)

1. Open your enemy Blueprint
2. Add components:
   - **URFHealthComponent**
   - **URFSeparationComponent** (prevents overlapping)

3. Configure Health Component:
   - **Max Health** → `50`
   - **Destroy On Death** → `true`

4. In Event Graph:
```
Event On Death (Killer)
  ↓
Get Subsystem (URFPickupPoolSubsystem)
  ↓
Acquire Pickup (BP_XPPickup, Self Location, Random Int 5-15)
```

### Step 5: Create Complete HUD (2 minutes)

1. Enhance `WBP_PlayerHUD` with:
   - **Timer Display** (current time / time limit)
   - **Wave Number**
   - **Enemy Count**
   - **Currency Display**
   - **Weapon Slots Display**

2. Update Event Tick:
```
Event Tick
  ↓
// Health & XP (from 5-min setup)
Get Player Health Percentage (Easy UI) → Set Health Bar
Get Player XP Percentage (Easy UI) → Set XP Bar
Get Player Level (Easy UI) → Set Level Text
  ↓
// Timer
Get Timer Display String (Easy UI) → Set Timer Text
  ↓
// Wave Info
Get Current Wave Number (Easy UI) → Format Text ("Wave {0}") → Set Wave Text
Get Alive Enemy Count (Easy UI) → Format Text ("Enemies: {0}") → Set Enemy Text
  ↓
// Currency
Get Player Run Currency (Easy UI, "Gold") → Format Text ("Gold: {0}") → Set Gold Text
  ↓
// Weapon Slots
Get Formatted Weapon Slots Display (Easy UI) → Set Weapon Slots Text
```

### Step 6: Test Advanced Features!

Press **Play**! You now have:
- ✅ Complete level up system with fallback cards
- ✅ PowerUp shop for meta progression
- ✅ Enhanced UI with all stats
- ✅ Enemy drops and XP collection
- ✅ Timer and wave system
- ✅ Smooth enemy separation

---

## 🎯 NEXT STEPS

### Add More Weapons

1. Create weapon data assets:
```
Right-click → Data Asset → URFExampleProjectileDataAsset
  ↓
Configure: Name, Damage, Cooldown, Projectile Speed
  ↓
Add to Player's Available Weapons Pool
```

### Add Weapon Evolution

1. In weapon data asset:
```
Evolution Config:
  - Required Level: 8
  - Required Passive: BP_EmptyTome
  - Evolved Weapon: DA_HolyWand
```

### Add Character Selection

1. Create character stats data assets:
```
Right-click → Data Asset → URFPlayerStatsDataAsset
  ↓
Configure: Max Health, Move Speed, Might, etc.
```

2. Create character selection UI:
```
For Each (Character Data Assets)
  ↓
  Get Character Name → Set Button Text
  Get Character Icon → Set Button Icon
  Get Character Combat Stats → Set Stats Text
  ↓
On Button Click:
  Get Subsystem (URFCharacterSelectionSubsystem)
  Set Selected Pawn Class
```

### Add Boss Spawns

1. In Game Director Blueprint:
```
Event On Time Limit Reached (Total Game Time)
  ↓
Spawn Actor (BP_BossEnemy) at Player Location
  ↓
Play Sound (Boss Music)

// OR spawn at specific time:
Event On Game Time Updated (Current Time, Time Remaining)
  ↓
Branch (Current Time >= 600.0) // 10 minutes
  ↓ True
  Spawn Actor (BP_MiniBoss)
```

### Optimize Performance

1. Enable pooling for projectiles:
```
Get Subsystem (URFProjectilePoolSubsystem)
  ↓
Pre Warm Pool (BP_MagicWandProjectile, 50)
```

2. Enable pooling for pickups:
```
Get Subsystem (URFPickupPoolSubsystem)
  ↓
Pre Warm Pool (BP_XPPickup, 100)
```

3. Configure Game Director layers:
```
Spawn Settings Override:
  - Layer 1 Radius: 800 (full active)
  - Layer 2 Radius: 2000 (partial active)
  - Layer 3 Radius: 3500 (dormant)
  - Layer 4 Radius: 4500 (recycling)
```

---

## 📚 COMMON PATTERNS

### Pattern 1: Custom Pickup Type

```
Create BP_CustomPickup (based on URFPickupActor)
  ↓
Set Pickup Type: Custom
Set Custom Data Tag: "PowerUp"
Set Custom Int Value: 1
  ↓
Event On Custom Collected (Collector, Tag, Int, Float)
  ↓
Branch (Tag == "PowerUp")
  ↓ True
  Apply PowerUp Effect
```

### Pattern 2: Custom Weapon Behavior

```
Create BP_CustomWeapon (based on URFProjectileActor)
  ↓
Event On Projectile Hit (Hit Result)
  ↓
Apply Custom Effect (Slow, Burn, Freeze, etc.)
  ↓
Spawn VFX at Hit Location
```

### Pattern 3: Dynamic Difficulty

```
Event On Wave Started (Wave Number, Wave Template)
  ↓
Calculate Difficulty (Wave Number * 0.1)
  ↓
For Each (Enemy in Wave)
  ↓
  Multiply Enemy Health by Difficulty
  Multiply Enemy Damage by Difficulty
```

### Pattern 4: Save/Load System

```
// Save on run end
Event On Run End
  ↓
Get Subsystem (URFCurrencySubsystem)
  ↓
Save Currency
  ↓
Get Subsystem (URFPowerUpSubsystem)
  ↓
Save PowerUps

// Load on game start
Event Begin Play
  ↓
Get Subsystem (URFCurrencySubsystem)
  ↓
Load Currency
  ↓
Get Subsystem (URFPowerUpSubsystem)
  ↓
Load PowerUps
```

---

## 🔧 TROUBLESHOOTING

### Issue: Weapons Not Firing

**Solution:**
1. Check **URFWeaponComponent** → **Auto Fire Enabled** is `true`
2. Check weapon has valid **Targeting Component**
3. Check weapon **Cooldown** is not too high
4. Check **Available Weapons Pool** is not empty

### Issue: Level Up Cards Not Showing

**Solution:**
1. Check **URFLevelUpSystem** → **Available Weapons Pool** has weapons
2. Check **URFExperienceComponent** is triggering level up
3. Check UI widget is bound to **On Level Up Card Selection** event
4. Enable **Use Fallback Cards** if weapon pool is empty

### Issue: Enemies Not Spawning

**Solution:**
1. Check **URFGameDirector** → **Wave Data Asset** is set
2. Check **Is Active** is `true`
3. Check **Spawn Target** is valid (or enable **Auto Find And Follow Player**)
4. Check wave data has valid enemy classes

### Issue: Pickups Not Collecting

**Solution:**
1. Check player has **URFHealthComponent** (for health pickups)
2. Check player has **URFExperienceComponent** (for XP pickups)
3. Check player has **URFCurrencyComponent** (for currency pickups)
4. Check pickup collision is enabled

### Issue: PowerUp Shop Not Working

**Solution:**
1. Check **URFGameInstance** → **Available PowerUps** array has PowerUp data assets
2. Check **URFPowerUpSubsystem** is initialized
3. Check **URFCurrencySubsystem** has currency
4. Check PowerUp is not at max level

---

## 📖 ADDITIONAL RESOURCES

- **Complete Blueprint Reference:** `FRAMEWORK_BLUEPRINT_REFERENCE.md`
- **Example Weapons Guide:** `EXAMPLE_WEAPONS_GUIDE.md`
- **PowerUp Shop Guide:** `POWERUP_SHOP_QUICKSTART.md`
- **Character Selection Guide:** `CHARACTER_SELECTION_QUICKSTART.md`
- **Weapon Configuration:** `WEAPON_CONFIGURATION_TROUBLESHOOTING.md`

---

## 🎮 EXAMPLE GAME STRUCTURE

```
Content/
├── Blueprints/
│   ├── BP_URFGameInstance (Game Instance)
│   ├── BP_Player (Player Character)
│   ├── BP_Enemy (Enemy Character)
│   └── BP_GameDirector (Wave Manager)
├── UI/
│   ├── WBP_PlayerHUD (Main HUD)
│   ├── WBP_LevelUpMenu (Card Selection)
│   └── WBP_PowerUpShop (Meta Progression)
├── DataAssets/
│   ├── Weapons/
│   │   ├── DA_MagicWand
│   │   ├── DA_Knife
│   │   └── DA_Garlic
│   ├── PowerUps/
│   │   ├── DA_Might
│   │   └── DA_MaxHealth
│   ├── Characters/
│   │   └── DA_DefaultPlayerStats
│   └── Waves/
│       └── DA_DefaultWaves
└── Pickups/
    ├── BP_XPPickup
    ├── BP_GoldPickup
    └── BP_HealthPickup
```

---

## ✨ TIPS & TRICKS

1. **Use Easy UI Functions:** All `(Easy UI)` functions automatically find player/director - no need to cache references!

2. **Start Simple:** Begin with 5-minute setup, then gradually add features.

3. **Test Frequently:** Test after each step to catch issues early.

4. **Use Pooling:** Enable projectile and pickup pooling for 60%+ performance boost.

5. **Leverage Data Assets:** Create multiple weapon/character variants by duplicating data assets.

6. **Debug Mode:** Enable debug logging in components to see what's happening.

7. **Follow Examples:** Check example data assets (`DA_Example*`) for reference configurations.

8. **Read Events:** Use Blueprint events (On Damage Taken, On Level Up, etc.) for custom behavior.

---

**Congratulations!** 🎉 You now have a fully functional Vampire Survivors-style roguelike game!

For detailed information on any system, refer to the **Complete Blueprint Reference Guide**.

Happy game making! 🚀

### Community
- Discord: https://discord.gg/QJxvpuyUv8
- GitHub: https://github.com/CanTATARDev/UltimateRoguelikeFramework

