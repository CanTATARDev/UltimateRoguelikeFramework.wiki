# Blueprint Nodes Reference

This document lists all Blueprint nodes in the Ultimate Roguelike Framework.

## Table of Contents
- [Health System](#health-system)
- [Experience & Level Up](#experience--level-up)
- [Weapon System](#weapon-system)
- [Currency System](#currency-system)
- [Character Selection](#character-selection)
- [Player Stats](#player-stats)
- [PowerUp System](#powerup-system)
- [Weapon Actors](#weapon-actors)
- [Pickup System](#pickup-system)
- [Game Director](#game-director)
- [Player Library (Easy UI)](#player-library-easy-ui)
- [Separation System](#separation-system)
- [Vacuum System](#vacuum-system)

---

## Health System
**Component:** URFHealthComponent

### BlueprintCallable Functions
- `TakeSimpleDamage(float DamageAmount, AActor* DamageSource)` - Apply damage
- `Heal(float HealAmount, AActor* HealSource)` - Restore health
- `SetCurrentHealth(float NewHealth)` - Set current health
- `SetMaxHealth(float NewMaxHealth, bool bAdjustCurrentHealth)` - Set maximum health
- `Kill(AActor* Killer)` - Instantly kill

### BlueprintPure Functions
- `GetHealthPercentage()` - Get health percentage (0-1)
- `IsAlive()` - Check if alive
- `IsAtFullHealth()` - Check if health is full

### Events (Delegates)
- `OnDamageTakenDelegate` - When damage is taken
- `OnHealedDelegate` - When healed
- `OnDeathDelegate` - When dead
- `OnRegenStartedDelegate` - When health regeneration starts
- `OnRegenStoppedDelegate` - When health regeneration stops

---

## Experience & Level Up
**Component:** URFExperienceComponent

### BlueprintCallable Functions
- `AddXP(int32 XPAmount, EURFXPSource Source)` - Add XP
- `RemoveXP(int32 XPAmount)` - Remove XP
- `SetXP(int32 NewXP)` - Set XP directly
- `SetLevel(int32 NewLevel)` - Set level directly
- `SpendSkillPoints(int32 Amount)` - Spend skill points
- `AddSkillPoints(int32 Amount)` - Add skill points

### BlueprintPure Functions
- `GetXPProgressToNextLevel()` - Progress to next level (0-1)
- `GetXPRequiredForLevel(int32 Level)` - XP required for specific level
- `GetTotalXPEarned()` - Total XP earned
- `IsAtMaxLevel()` - Is at maximum level

---

## Weapon System
**Component:** URFWeaponComponent

### Inventory Management
- `AddWeapon(UURFWeaponDataAsset* WeaponData, int32 Level)` - Add weapon or level up
- `RemoveWeapon(int32 SlotIndex)` - Remove weapon
- `LevelUpWeapon(int32 SlotIndex)` - Level up weapon
- `GetWeaponSlot(int32 SlotIndex)` - Get slot information
- `GetAllWeaponSlots()` - Get all slots
- `GetWeaponCount()` - Get weapon count
- `IsInventoryFull()` - Is inventory full
- `FindWeaponSlot(UURFWeaponDataAsset* WeaponData)` - Find weapon slot
- `HasWeapon(UURFWeaponDataAsset* WeaponData)` - Has weapon

### Firing System
- `FireWeapon(int32 SlotIndex)` - Fire specific weapon
- `FireAllWeapons()` - Fire all weapons
- `SetAutoFireEnabled(bool bEnabled)` - Enable/disable auto fire
- `SetWeaponSlotActive(int32 SlotIndex, bool bActive)` - Activate/deactivate slot
- `GetWeaponCooldownRemaining(int32 SlotIndex)` - Get remaining cooldown time
- `CanWeaponFire(int32 SlotIndex)` - Can weapon fire

### Stats System
- `GetWeaponStats(int32 SlotIndex)` - Get weapon stats
- `ApplyGlobalStatModifier(EURFWeaponStatType, float Multiplier, float FlatBonus)` - Apply stat modifier to all weapons
- `ApplyWeaponStatModifier(int32 SlotIndex, EURFWeaponStatType, float Multiplier, float FlatBonus)` - Apply stat modifier to specific weapon
- `ResetAllStatModifiers()` - Reset all stat modifiers

### Evolution System
- `AddPassiveItem(TSoftClassPtr<AActor> PassiveClass)` - Add passive item
- `RemovePassiveItem(TSoftClassPtr<AActor> PassiveClass)` - Remove passive item
- `HasPassiveItem(TSoftClassPtr<AActor> PassiveClass)` - Has passive item
- `GetOwnedPassiveItems()` - Get owned passive items
- `CanWeaponEvolve(int32 SlotIndex)` - Can weapon evolve
- `GetEvolvableWeapons()` - Get evolvable weapons
- `EvolveWeapon(int32 SlotIndex)` - Evolve weapon
- `GetWeaponEvolutionConfig(int32 SlotIndex)` - Get evolution configuration
- `IsWeaponBanned(UURFWeaponDataAsset* WeaponData)` - Is weapon banned

### Events (Blueprint Implementable)
- `OnWeaponAdded(int32 SlotIndex, UURFWeaponDataAsset* WeaponData)` - When weapon is added
- `OnWeaponRemoved(int32 SlotIndex, UURFWeaponDataAsset* WeaponData)` - When weapon is removed
- `OnWeaponLevelUp(int32 SlotIndex, int32 OldLevel, int32 NewLevel)` - When weapon levels up
- `OnWeaponFired(const FURFWeaponFireResult& FireResult)` - When weapon is fired
- `OnInventoryFull()` - When inventory is full
- `OnWeaponMaxLevel(int32 SlotIndex, UURFWeaponDataAsset* WeaponData)` - When weapon reaches max level
- `OnEvolutionAvailable(int32 SlotIndex, UURFWeaponDataAsset* WeaponData)` - When evolution is available
- `OnWeaponEvolved(int32 SlotIndex, UURFWeaponDataAsset* OldWeapon, UURFWeaponDataAsset* NewWeapon)` - When weapon evolves

---

## Currency System

### URFCurrencyComponent
- `AddCurrency(FName CurrencyType, int32 Amount)` - Add currency
- `RemoveCurrency(FName CurrencyType, int32 Amount)` - Remove currency
- `SetCurrency(FName CurrencyType, int32 Amount)` - Set currency
- `GetCurrency(FName CurrencyType)` - Get currency amount
- `HasEnoughCurrency(FName CurrencyType, int32 Amount)` - Has enough currency
- `GetAllCurrency()` - Get all currencies
- `ResetCurrency()` - Reset currency
- `TransferToSubsystem()` - Transfer to subsystem
- `StartRun()` - Start run
- `EndRun(bool bTransferCurrency)` - End run

### URFCurrencySubsystem
- `AddPersistentCurrency(FName CurrencyType, int32 Amount)` - Add persistent currency
- `SpendPersistentCurrency(FName CurrencyType, int32 Amount)` - Spend persistent currency
- `SetPersistentCurrency(FName CurrencyType, int32 Amount)` - Set persistent currency
- `GetPersistentCurrency(FName CurrencyType)` - Get persistent currency
- `HasEnoughPersistentCurrency(FName CurrencyType, int32 Amount)` - Has enough persistent currency
- `GetAllPersistentCurrency()` - Get all persistent currencies
- `GetLifetimeEarned(FName CurrencyType)` - Total currency earned
- `GetLifetimeSpent(FName CurrencyType)` - Total currency spent
- `GetLastRunEarned(FName CurrencyType)` - Currency earned in last run
- `SaveCurrency()` - Save currency
- `LoadCurrency()` - Load currency
- `ResetAllCurrency()` - Reset all currency
- `DoesSaveFileExist()` - Does save file exist

---

## Character Selection

### URFCharacterSelectionSubsystem
- `SetSelectedPawnClass(TSubclassOf<APawn> PawnClass)` - Set selected character
- `GetSelectedPawnClass()` - Get selected character
- `HasSelectedPawnClass()` - Is character selected
- `ClearSelectedPawnClass()` - Clear selection
- `SaveSelection()` - Save selection
- `LoadSelection()` - Load selection

### URFCharacterSelectionLibrary (Easy UI)
- `GetCharacterName(UURFPlayerStatsDataAsset* CharacterData)` - Get character name
- `GetCharacterDescription(UURFPlayerStatsDataAsset* CharacterData)` - Get character description
- `GetCharacterIcon(UURFPlayerStatsDataAsset* CharacterData)` - Get character icon
- `GetCharacterStats(UURFPlayerStatsDataAsset* CharacterData)` - Get character stats
- `GetCharacterMaxHealth(UURFPlayerStatsDataAsset* CharacterData)` - Get character max HP
- `GetCharacterArmor(UURFPlayerStatsDataAsset* CharacterData)` - Get character armor
- `GetCharacterRecovery(UURFPlayerStatsDataAsset* CharacterData)` - Get character recovery
- `GetCharacterMoveSpeed(UURFPlayerStatsDataAsset* CharacterData)` - Get character speed
- `GetCharacterMight(UURFPlayerStatsDataAsset* CharacterData)` - Get character might
- `GetCharacterArea(UURFPlayerStatsDataAsset* CharacterData)` - Get character area
- `GetCharacterSpeed(UURFPlayerStatsDataAsset* CharacterData)` - Get character speed
- `GetCharacterDuration(UURFPlayerStatsDataAsset* CharacterData)` - Get character duration
- `GetCharacterCooldown(UURFPlayerStatsDataAsset* CharacterData)` - Get character cooldown
- `GetCharacterAmount(UURFPlayerStatsDataAsset* CharacterData)` - Get character amount
- `GetCharacterGrowth(UURFPlayerStatsDataAsset* CharacterData)` - Get character growth
- `GetCharacterGreed(UURFPlayerStatsDataAsset* CharacterData)` - Get character greed
- `GetCharacterMagnet(UURFPlayerStatsDataAsset* CharacterData)` - Get character magnet
- `GetCharacterLuck(UURFPlayerStatsDataAsset* CharacterData)` - Get character luck
- `GetCharacterStatsFormatted(UURFPlayerStatsDataAsset* CharacterData)` - Get formatted stats
- `GetCharacterCombatStats(UURFPlayerStatsDataAsset* CharacterData)` - Get combat stats
- `GetCharacterWeaponStats(UURFPlayerStatsDataAsset* CharacterData)` - Get weapon stats
- `GetCharacterProgressionStats(UURFPlayerStatsDataAsset* CharacterData)` - Get progression stats

---

## Player Stats
**Component:** URFPlayerStatsComponent

- `RecalculateStats()` - Recalculate stats
- `ApplyStatsToComponents()` - Apply stats to components
- `GetCurrentStats()` - Get current stats
- `GetStatMultiplier(EURFPowerUpStatType StatType)` - Get stat multiplier
- `GetGrowthMultiplier()` - Get growth multiplier
- `GetGreedMultiplier()` - Get greed multiplier
- `GetMagnetRadius()` - Get magnet radius
- `GetLuckBonus()` - Get luck bonus
- `GetRevivalCount()` - Get revival count
- `GetRerollCharges()` - Get reroll count
- `GetSkipCharges()` - Get skip count
- `GetBanishCharges()` - Get banish count
- `GetCurseLevel()` - Get curse level

---

## PowerUp System
**Subsystem:** URFPowerUpSubsystem

- `PurchasePowerUp(FName PowerUpID)` - Purchase PowerUp
- `GetPowerUpLevel(FName PowerUpID)` - Get PowerUp level
- `GetAllPowerUpLevels()` - Get all PowerUp levels

---

## Level Up System
**Component:** URFLevelUpSystem

- `TriggerLevelUpCardSelection()` - Trigger card selection
- `SelectCard(int32 CardIndex)` - Select card
- `GetCurrentCardOptions()` - Get current card options
- `IsCardSelectionActive()` - Is card selection active
- `CancelCardSelection()` - Cancel card selection
- `GetPendingLevelUpsCount()` - Pending level up count
- `GetProcessedLevelUpsCount()` - Processed level up count

### Easy UI Functions
- `SelectCardGlobal(int32 CardIndex)` - Global select card
- `GetCardOptionsGlobal()` - Global get card options
- `CancelCardSelectionGlobal()` - Global cancel card selection
- `GetCardName(const FURFCardOption& CardOption)` - Get card name
- `GetCardDescription(const FURFCardOption& CardOption)` - Get card description
- `GetCardIcon(const FURFCardOption& CardOption)` - Get card icon

---

## Weapon Actors

### URFProjectileActor
- `InitializeProjectile(AActor* Owner, UActorComponent* Weapon, const FVector& Direction, float Speed)` - Initialize projectile
- `SetHomingTarget(AActor* Target)` - Set homing target
- `ConfigureProjectile(float Damage, int32 Pierce, float Lifetime, ...)` - Configure projectile
- `GetCurrentDamage()` - Get current damage
- `CanDamageActor(AActor* Actor)` - Can damage actor
- `DestroyProjectile()` - Destroy projectile
- `ResetProjectile()` - Reset projectile
- `ReturnToPool()` - Return to pool
- `GetRemainingPierceCount()` - Remaining pierce count
- `GetRemainingLifetime()` - Remaining lifetime

**Events:**
- `OnProjectileHit(const FURFProjectileHitResult& HitResult)` - When hit
- `OnProjectileBounce(const FVector& ImpactPoint, const FVector& ImpactNormal)` - When bounced
- `OnProjectileDestroyed()` - When destroyed
- `OnLifetimeExpired()` - When lifetime expires
- `OnPierceCountExhausted()` - When pierce exhausted

### URFMeleeActor
- `InitializeMelee(AActor* Owner, UActorComponent* Weapon, float Damage, float Radius, float Interval)` - Initialize melee
- `ConfigureMelee(float Damage, float Radius, float Interval, ...)` - Configure melee
- `GetCurrentDamage()` - Get current damage
- `CanDamageActor(AActor* Actor)` - Can damage actor
- `DestroyMelee()` - Destroy melee

**Events:**
- `OnMeleeDamageDealt(AActor* DamagedActor, float DamageAmount, bool bWasCritical)` - When damage dealt
- `OnLifetimeExpired()` - When lifetime expires
- `OnMeleeDestroyed()` - When destroyed

### URFAreaActor
- `InitializeArea(AActor* Owner, UActorComponent* Weapon, float Damage, float Radius, float Interval, float Lifetime)` - Initialize area
- `ConfigureArea(float Damage, float Radius, float Interval, float Lifetime, ...)` - Configure area
- `GetCurrentDamage()` - Get current damage
- `CanDamageActor(AActor* Actor)` - Can damage actor
- `GetRemainingLifetime()` - Remaining lifetime
- `DestroyArea()` - Destroy area

**Events:**
- `OnBottleImpact(FVector ImpactLocation)` - When bottle impacts
- `OnAreaDamageDealt(AActor* DamagedActor, float DamageAmount, bool bWasCritical)` - When damage dealt
- `OnLifetimeExpired()` - When lifetime expires
- `OnAreaDestroyed()` - When destroyed

### URFOrbitActor
- `InitializeOrbit(AActor* Owner, UActorComponent* Weapon, float Damage, float Radius, float Speed, float Angle)` - Initialize orbit
- `ConfigureOrbit(float Damage, float Radius, float Speed, ...)` - Configure orbit
- `GetCurrentDamage()` - Get current damage
- `CanDamageActor(AActor* Actor)` - Can damage actor
- `GetCurrentAngle()` - Get current angle
- `DestroyOrbit()` - Destroy orbit

**Events:**
- `OnOrbitDamageDealt(AActor* DamagedActor, float DamageAmount, bool bWasCritical)` - When damage dealt
- `OnLifetimeExpired()` - When lifetime expires
- `OnOrbitDestroyed()` - When destroyed

### URFBeamActor
- `InitializeBeam(AActor* Owner, UActorComponent* Weapon, float Damage, float Length, float Width, float RotSpeed)` - Initialize beam
- `ConfigureBeam(float Damage, float Length, float Width, float RotSpeed, ...)` - Configure beam
- `GetCurrentDamage()` - Get current damage
- `CanDamageActor(AActor* Actor)` - Can damage actor
- `GetCurrentRotation()` - Get current rotation
- `DestroyBeam()` - Destroy beam

**Events:**
- `OnBeamDamageDealt(AActor* DamagedActor, float DamageAmount, bool bWasCritical)` - When damage dealt
- `OnLifetimeExpired()` - When lifetime expires
- `OnBeamDestroyed()` - When destroyed

### URFBounceProjectileActor
- `InitializeBounceProjectile(AActor* Owner, UActorComponent* Weapon, const FVector& Direction, float Speed)` - Initialize bounce projectile
- `ConfigureBounceProjectile(float Damage, float Lifetime, int32 MaxEnemyHitCount, ...)` - Configure bounce projectile
- `GetCurrentDamage()` - Get current damage
- `CanDamageActor(AActor* Actor)` - Can damage actor
- `GetRemainingLifetime()` - Remaining lifetime
- `DestroyProjectile()` - Destroy projectile

**Events:**
- `OnBounceProjectileHit(const FURFBounceProjectileHitResult& HitResult)` - When hit
- `OnWallBounce(const FVector& ImpactPoint, const FVector& ImpactNormal)` - When bounced off wall
- `OnEnemyBounce(AActor* Enemy, const FVector& BounceDirection)` - When bounced off enemy
- `OnBounceProjectileDestroyed()` - When destroyed
- `OnLifetimeExpired()` - When lifetime expires
- `OnMaxEnemyHitsReached()` - When max enemy hits reached

### URFPassiveActor
- `InitializePassive(AActor* Owner, UActorComponent* Weapon, float EffectValue, float Duration)` - Initialize passive
- `ConfigurePassive(float EffectValue, float Duration, ...)` - Configure passive
- `GetCurrentEffectValue()` - Get current effect value
- `GetRemainingDuration()` - Remaining duration
- `DestroyPassive()` - Destroy passive

**Events:**
- `OnEffectApplied(float EffectValue)` - When effect applied
- `OnShieldDamageAbsorbed(float DamageAbsorbed, float RemainingShield)` - When shield absorbs damage
- `OnShieldDepleted()` - When shield depleted
- `OnShieldRegenerated(float RegenAmount, float ShieldAmount)` - When shield regenerated
- `OnDurationExpired()` - When duration expires
- `OnPassiveDestroyed()` - When destroyed

---

## Pickup System
**Actor:** URFPickupActor

- `SetLifecycleState(EPickupLifecycleState NewState)` - Set lifecycle state
- `GetCurrentLayer()` - Get current layer
- `GetLifecycleState()` - Get lifecycle state

**Events:**
- `OnXPCollected(AActor* Collector, int32 XPGained)` - When XP collected
- `OnCurrencyCollected(AActor* Collector, int32 CurrencyGained, FName CurrencyTypeName)` - When currency collected
- `OnHealthCollected(AActor* Collector, float HealthRestored)` - When health collected
- `OnCustomCollected(AActor* Collector, FName CustomTag, int32 IntValue, float FloatValue)` - When custom pickup collected
- `OnVacuumCollected(AActor* Collector, bool bOnlyXPMode, const TArray<EURFPickupType>& VacuumTypes)` - When collected by vacuum
- `OnLayerChanged(EPickupLayer OldLayer, EPickupLayer NewLayer)` - When layer changed
- `OnLifecycleStateChanged(EPickupLifecycleState OldState, EPickupLifecycleState NewState)` - When lifecycle state changed

---

## Game Director
**Library:** URFGameDirectorLibrary (Easy UI)

- `GetCurrentGameTime(const UObject* WorldContextObject)` - Get current game time
- `GetTimeRemaining(const UObject* WorldContextObject)` - Get time remaining
- `IsTimeLimitReached(const UObject* WorldContextObject)` - Is time limit reached
- `IsEndlessMode(const UObject* WorldContextObject)` - Is endless mode
- `FormatGameTime(float TimeInSeconds)` - Format time
- `GetFormattedCurrentTime(const UObject* WorldContextObject)` - Get formatted current time
- `GetFormattedTimeRemaining(const UObject* WorldContextObject)` - Get formatted time remaining
- `GetTimerDisplayString(const UObject* WorldContextObject)` - Get timer display string
- `GetCurrentWaveNumber(const UObject* WorldContextObject)` - Get current wave number
- `GetAliveEnemyCount(const UObject* WorldContextObject)` - Get alive enemy count
- `GetCurrentDifficulty(const UObject* WorldContextObject)` - Get current difficulty
- `SetEndlessMode(const UObject* WorldContextObject, bool bEnabled)` - Set endless mode
- `SetTimeLimit(const UObject* WorldContextObject, float NewTimeLimit)` - Set time limit

---

## Player Library (Easy UI)
**Library:** URFPlayerLibrary

### Health
- `GetPlayerHealth(const UObject* WorldContextObject)` - Get player health
- `GetPlayerMaxHealth(const UObject* WorldContextObject)` - Get player max health
- `GetPlayerHealthPercentage(const UObject* WorldContextObject)` - Get player health percentage
- `IsPlayerAlive(const UObject* WorldContextObject)` - Is player alive
- `GetFormattedHealthDisplay(const UObject* WorldContextObject)` - Get formatted health display

### Experience
- `GetPlayerLevel(const UObject* WorldContextObject)` - Get player level
- `GetPlayerCurrentXP(const UObject* WorldContextObject)` - Get player current XP
- `GetPlayerXPForNextLevel(const UObject* WorldContextObject)` - Get XP required for next level
- `GetPlayerXPPercentage(const UObject* WorldContextObject)` - Get XP percentage
- `GetFormattedXPDisplay(const UObject* WorldContextObject)` - Get formatted XP display

### Weapons
- `GetPlayerWeaponCount(const UObject* WorldContextObject)` - Get player weapon count
- `GetPlayerMaxWeaponSlots(const UObject* WorldContextObject)` - Get player max weapon slots
- `GetFormattedWeaponSlotsDisplay(const UObject* WorldContextObject)` - Get formatted weapon slots display

### Stats
- `GetPlayerMoveSpeed(const UObject* WorldContextObject)` - Get player speed
- `GetPlayerArmor(const UObject* WorldContextObject)` - Get player armor
- `GetPlayerRecovery(const UObject* WorldContextObject)` - Get player recovery
- `GetPlayerMight(const UObject* WorldContextObject)` - Get player might

### Currency
- `GetPlayerRunCurrency(const UObject* WorldContextObject, FName CurrencyType)` - Get player run currency

---

## Separation System
**Component:** URFSeparationComponent

- `SetSeparationEnabled(bool bEnabled)` - Enable/disable separation
- `SetSeparationRadius(float NewRadius)` - Set separation radius
- `SetSeparationStrength(float NewStrength)` - Set separation strength
- `GetCurrentSeparationForce()` - Get current separation force
- `GetNearbyActorCount()` - Get nearby actor count
- `IsSeparationActive()` - Is separation active
- `ResetSeparationState()` - Reset separation state

**Events:**
- `OnSeparationStarted(int32 NearbyActors)` - When separation starts
- `OnSeparationStopped()` - When separation stops
- `OnSeparationUpdate(FVector SeparationForceVector, int32 NearbyActors)` - When separation updates

---

## Vacuum System
**Component:** URFVacuumComponent

- `TriggerVacuum()` - Trigger vacuum
- `GetVacuumedPickupCount()` - Get vacuumed pickup count

**Events:**
- `OnVacuumCompleted()` - When vacuum completed

---

## Test Enemy
**Actor:** URFTestEnemy

- `GetHealthComponent()` - Get health component
- `GetSeparationComponent()` - Get separation component

**Events:**
- `OnDamageTaken(float DamageAmount, float NewHealth, AActor* DamageSource)` - When damage taken
- `OnDeath(AActor* Killer)` - When dead
- `OnPlayerContact(AActor* Player, float DamageDealt)` - When player contacted
- `OnTargetChanged(AActor* OldTarget, AActor* NewTarget)` - When target changed

---

## Total Statistics

**Total Blueprint Node Count: 250+**

### Distribution by Category:
- Health System: 8 functions + 5 events
- Experience System: 10 functions
- Weapon System: 45+ functions + 8 events
- Currency System: 25 functions
- Character Selection: 25 functions
- Player Stats: 13 functions
- PowerUp System: 3 functions
- Level Up System: 12 functions
- Weapon Actors: 50+ functions + 30+ events
- Pickup System: 3 functions + 8 events
- Game Director: 14 functions
- Player Library: 18 functions
- Separation System: 7 functions + 3 events
- Vacuum System: 2 functions + 1 event
- Test Enemy: 2 functions + 4 events
