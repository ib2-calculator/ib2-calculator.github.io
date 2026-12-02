# Infinity Blade II — Complete Gem Forge (Gem Cooker) Engine & Recipes

Reverse-engineered directly from the PC port `SwordGame.upk` script exports (`SwordPlayer`, `SwordInventoryConsumable`, `SwordInventoryItem`, and `SwordInventoryItemGem`) alongside `DefaultGems.ini`, `DefaultGame.ini`, `DefaultAbilities.ini`, and `SwordGame.int`.

## 1. Verified Constants (`DefaultGame.ini` & `Default__SwordPlayer`)

| Property | Value | Role in IB2 Gem Forge |
| :--- | :--- | :--- |
| `GemCookedMinValueScale` | `1.1` | Lower bound of `FInterpEaseInOut(1.1, 1.55, FRand(), 0.5)` |
| `GemCookedMaxValueScale` | `1.55` | Upper bound of `FInterpEaseInOut(1.1, 1.55, FRand(), 0.5)` |
| `ItemMinGoldToValueScale` | `1.0` | `TargetMin = int(ScaledValue * 1.0)` |
| `ItemMaxGoldToValueScale` | `3.333` | Scale divisor & `TargetMax = int(ScaledValue * 3.333)` |
| `ItemMinGoldValueRequiredScale` | `0.5` | Fallback minimum floor scale when `ForcedRandomMinValue == 0` |
| `GemCookerScaleMinOfTotal` | `0.65` | Floor check: $\max(\text{BestInput},\; \lfloor 0.65 \times \text{TotalValue} \rfloor)$ |
| `GemCookerScaleBetterThanBestGemValue` | `1.1` | Bump multiplier when $\text{ScaledValue} \le \text{MaxGemValue} \times \text{Scale}$ |
| `GemCookerTotalGemValuePerMonth` | `15000.0` | Cook duration divisor ($\text{MaxSingleCost} / 15{,}000$ Game Months) |
| `GemCookerMaxMonthCookTime` | `240.0` | Hard cap of `240` Game Months (20 Game Years) |
| `GemCookerRealSecondsPerMonth` | `1800.0` | `1,800` real-time seconds (`30` minutes) per Game Month (max `120h` / 5 days) |
| `GemCookerSpeedUpCostPerMonth` | `2500.0` | Instant speed-up cost: $\max(\lfloor \text{GameMonths} \times 2{,}500 \rfloor,\; 1{,}000)$ **Gold** |
| `GlobalGemCostScale` | `1.0` | Global gem cost multiplier |
| `CurrentPlayerSellGemScale` | `0.5` | Sell price = $50\%$ of clamped display cost |
| `CurrentPlayerRecoverGemScale` | `0.25` | Unsocket cost = $25\%$ of display cost (capped at `50,000` Gold; $\div 10$, min `100` in Negative Bloodline) |
| `GetMaxGemCost()` | `1000000` | Display/store cost cap **and** `GetCostCloseToValue()` tier-cost clamp |
| `RareItemChance` | `0.125` | Rolled in `GetValueBasedRandomItem`, but safely recurses down to `0` for gems |

## 2. Socket Shapes & Gem Pool (`DefaultGems.ini`)

There are **81** `SIT_Gem` definitions in `DefaultGems.ini` across **8** socket shapes (`ItemSubType = 1..8`). Unlike Infinity Blade III, there are **no Indoor/Outdoor variants** and all 17 weapon-class gems (Shapes 6–8) are gated behind `Bloodline=6`.

| `ItemSubType` | Socket Shape | Icon (`SwordGemIcons`) | Total Gems | Normal Pool (`ItemRare=0`) | Rare / Uber (`ItemRare=100`) | Rebirth Gate (`Bloodline`) |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **1** | Circle | `GemCircle` | 8 | 4 | 4 | Rebirth 1+ |
| **2** | Square | `GemSquare` | 20 | 8 | 12 | Rebirth 1+ |
| **3** | Diamond | `GemDiamond` | 13 | 12 | 1 | Rebirth 1+ |
| **4** | Upside-Down Triangle | `GemUpsideTriange` | 13 | 13 | 0 | Rebirth 1+ |
| **5** | Hexagon | `GemHex` | 10 | 8 | 2 | Rebirth 1+ |
| **6** | Light Weapon (Triangle Up) | `GemTriangle` | 6 | 6 | 0 | **Rebirth 6+** (`Bloodline=6`) |
| **7** | Heavy Weapon (Hourglass) | `GemHourglass` | 6 | 6 | 0 | **Rebirth 6+** (`Bloodline=6`) |
| **8** | Dual Weapon (Star) | `GemStar` | 5 | 5 | 0 | **Rebirth 6+** (`Bloodline=6`) |
| **Total** | | | **81** | **62** *(45 on RB 1–5)* | **19** | |

### Rebirth 6 Weapon-Gem Gate (`SwordInventoryItem.ShouldBeHidden`)

```unrealscript
function bool ShouldBeHidden(SwordPlayer P, optional bool bRandomDropHidden)
{
    if ((HiddenLevel < 0) && !bRandomDropHidden)
    {
        if (HiddenLevel == -2)
        {
            if (P.IsNegativeBloodline()) return false;
            else if (P.MinusWorldMaxGeneration >= (4 * P.NegativeWorldDifficultyLevelScale)) return false;
        }
        return true;
    }
    else if (HiddenLevel > P.NewPlusCount)
    {
        return true;
    }
    if ((Bloodline > 0) && Bloodline > P.PC.GetDisplayBloodlineCount())
    {
        return true;
    }
    return false;
}
```

* Because `GetValueBasedRandomItem()` calls `ItemList[I].ShouldBeHidden(self, true)`, all 17 Light, Heavy, and Dual weapon gems (`LightGem_1..6`, `HeavyGem_1..6`, `DualGem_1..5`) are completely excluded from the random forge pool whenever the player's display Rebirth count is $< 6$.
* Unlike IB3, `GetRandomGem()` does **not** restrict `PrefGemType` on early Rebirths—on unlocked (mixed-shape) cooks, it always picks `PrefGemType = 1 + Rand(8)`. On Rebirths 1–5, rolling `PrefGemType` $\in \{6, 7, 8\}$ leaves `PreferredItemIndexArray` empty and falls back to `ValidItemIndexArray` across Shapes 1–5.

## 3. Core Gem Math (`SwordInventoryConsumable`)

### Unclamped Cook Value vs. Display / Sell Cost (`GetCost`)

Every standard gem tier scales its base cost by $5^{\text{Tier}}$, while improvable Uber gems (`RecipeBoostAmount > 0`) add $+64$ per upgrade level:

$$\text{TierCost}(\text{Tier}) = \begin{cases} \text{Cost} + 64 \times \text{Tier} & \text{if } \text{RecipeBoostAmount} > 0 \\ \lfloor \text{Cost} \times 5^{\text{Tier}} \rfloor & \text{otherwise} \end{cases}$$

$$\text{GetCost}(\text{bUnclampedCost}=\text{true}) = \lfloor \text{TierCost}(\text{Tier}) \times (1 + 0.5 \times \text{RandomAddPct}) \rfloor$$

$$\text{GetCost}(\text{bUnclampedCost}=\text{false}) = \min\!\big(\text{GetCost}(\text{true}),\; 1{,}000{,}000\big)$$

$$\text{GetSellCost}() = \lfloor 0.5 \times \text{GetCost}(\text{false}) \rfloor$$

### Maximum Random Add & `GetMaxCost()` Phantom Multiplier

```unrealscript
function float GetMaxRandomAdd()
{
    return ((MaxRandomAddPct == 0.0) ? 0.25 : MaxRandomAddPct);
}

simulated function int GetMaxCost()
{
    local int Value;
    Value = GetCostForTier(UpgradeTier.Length);
    Value *= (1.0 + (GetMaxRandomAdd() * 0.5));
    return Value;
}
```

* When `MaxRandomAddPct` is omitted (`0.0`), `GetMaxRandomAdd()` defaults to `0.25`. (No IB2 gem defines a negative `MaxRandomAddPct`.)
* Even **`bUniqueItem = true`** gems—which always spawn with `RandomAddPct = 0.0`—receive the $1 + 0.25 \times 0.5 = 1.125\times$ multiplier inside `GetMaxCost()`.
* Consequently, the global ceiling across `ItemCaches[1]` is `UberGoldGem` at $20{,}000{,}000 \times 1.125 = 22{,}500{,}000$ Gold, and the $2{,}500{,}000$ Gold unique weapon gems (`LightGem_6`, `HeavyGem_6`, `DualGem_5`) report `GetMaxCost()` $= 2{,}812{,}500$ Gold.

### Stat Display, `IsMaxGem`, & `IsImprovableUberGem`

* **Displayed Stat (`GetScaledValue` / `GetScaledValueFloat` / `GetDescription`):**
  * Improvable Ubers (`RecipeBoostAmount > 0`): $\text{BaseVal} + \text{GemTier} \times \text{RecipeBoostAmount}$.
  * Standard gems: $\text{TierBase} \times (1 + \text{RandomAddPct})$, truncated toward zero for integer stats.
  * `BE_World_DropRatio` (`ItemDropGem_1..4`): displays $\lfloor 100 \times (\text{Scaled} - 1) \rfloor\%$.
  * Percentage effects (`BE_World_GoldPct`, `BE_World_XPPct`, `BE_World_RarePct`, `BE_Time_BossAttackSpeedMod`): displays $\lfloor 100 \times \text{Scaled} \rfloor\%$.
  * **`HeavyGem_6` (`BE_Time_ComboSlashCountMod = 1.0`):** Uses `%val%` rather than `%pct%`, displaying `Combo Slash +1`.
* **`IsMaxGem(optional bool bMaxTierOnlyNeeded)`:** Returns `true` for any `bUniqueItem`; otherwise requires `GemTier >= UpgradeTier.Length` and (unless `bMaxTierOnlyNeeded == true`) `RandomAddPct >= GetMaxRandomAdd()`.
* **`IsImprovableUberGem()`:** Returns `bUniqueItem && RecipeBoostAmount > 0 && GemTier < 255`.

## 4. Cook Time, Gold Speed-Up & Forge Acceleration (`CalculateGemCookCost`)

Infinity Blade II uses **Game Months**, **Real-Time Seconds**, and **Gold** speed-ups (no Battle Chips or character cook-time perks):

```unrealscript
function CalculateGemCookCost(
    array<SwordInventoryConsumable> Gems,
    out int GameMonths,
    out int RealSeconds,
    out int Gold,
    out int TotalValue)
{
    local SwordInventoryConsumable Gem;
    local float Months;
    local int MaxGemValue, TempValue;

    MaxGemValue = -1;
    foreach Gems(Gem)
    {
        if (Gem != none)
        {
            TempValue = Gem.GetCost(true);
            TotalValue += TempValue;
            if (TempValue > MaxGemValue)
                MaxGemValue = TempValue;
        }
    }

    Months = float(MaxGemValue) / 15000.0;       // Uses single highest gem, NOT TotalValue
    if (Months > 240.0) Months = 240.0;          // Cap: 240 Game Months (20 Game Years)
    GameMonths  = FCeil(Months);                 // Minimum 1 Game Month
    RealSeconds = int(float(GameMonths) * 1800.0); // 30 mins per month (30m .. 120h / 5 days)
    Gold        = Max(int(float(GameMonths) * 2500.0), 1000); // Max 600,000 Gold
}
```

### Progress & Speed-Up Rules (`GetGemCookerTimeLeft` & `ProcessPassedMonths`)

* **Dual Progress Bar:** Real-time elapsed (`RealSeconds / GemCookerRealTimeRequired`) and in-game elapsed months (`GemCookerGameMonthsElapsed / GemCookerGameMonthsRequired`) **add together** toward $100\%$.
* **Remaining Gold Speed-Up Rounding:** Remaining Gold cost scales linearly with $(1 - \text{Percentage})$ and rounds up to the nearest `500` Gold via `FCeil(Gold / 500.0) * 500`.
* **Rebirth Advancement (`OnFinishBloodline`):** Completing a Rebirth advances the forge by `6` Game Months by default, `24–36` months (`YearsLater = 2..3`) after defeating a Super Boss, or `60` months (`YearsLater = 5`) after defeating Raidriar.
* **Instant Completion via Gem Set (`SetPerk_MinusWorld` in `DefaultAbilities.ini`):** Equipping the full Gem Set (`Armor_50`, `Helmet_50`, `Shield_50`, `Magic_50`, plus `Sword_50`, `Sword_250`, or `Sword_350`) activates `BT_OnBattleChallengeSuccess` $\rightarrow$ `BE_PlayerGetForgeMonth = 10000`, calling `ProcessPassedMonths(10000)` to **instantly finish** any gem currently cooking.

## 5. Invalid Combination Rules (`InvalidCookCombo`)

```unrealscript
function bool InvalidCookCombo(array<SwordInventoryConsumable> Gems, out int InvalidIndex)
{
    local int I, MaxValue, GemValue, MaxGemCost;
    local bool bFurtherChecksNeeded, bAnyRare;
    local byte CookVar;
    local string UnusedStr;
    local name Unused;
    local array<SwordInventoryItem> GemList;

    MaxValue = 0;
    for (I = 0; I < Gems.Length; ++I)
    {
        bAnyRare = bAnyRare || Gems[I].IsRare();
        if (Gems[I].IsMaxGem())
        {
            bFurtherChecksNeeded = true;
            if (Gems[I].GetCost(true) > MaxValue)
            {
                InvalidIndex = I;
                MaxValue = Gems[I].GetCost(true);
            }
        }
    }

    if (bFurtherChecksNeeded)
    {
        if (CheckRecipeGems(Gems, UnusedStr, CookVar) && CookVar > 0)
            return false;
        if (bAnyRare)
            return true;
        if (SameNameRecipeGemCheck(Gems, Unused))
            return true;
        if (MaxValue > 10000000)
        {
            MaxGemCost = 0;
            GemList = PC.SwordEngine.ItemCaches[1].Items;
            for (I = 0; I < GemList.Length; ++I)
            {
                GemValue = GemList[I].GetMaxCost();
                if (GemValue > MaxGemCost) MaxGemCost = GemValue;
            }
            if (MaxValue >= MaxGemCost)
                return true;
        }
    }
    return false;
}
```

If **no** input gem is maxed (`IsMaxGem(false)`), the cook is always allowed. If **at least one** gem is maxed and the combination does **not** match a recipe with `CookVar > 0`, the forge blocks it if:

1. **Any Rare Gem (`ItemRare == 100`) is present** without matching a `CookVar > 0` recipe (e.g., wrong slot order on Rainbow/Darkfire/Rare Gold, or mixing a Rare gem into an RNG cook).
2. **`SameNameRecipeGemCheck()` returns `true`** (all 3 gems share the same template ID and at least one is maxed, without all 3 being maxed with an `MPParent`). *Note: `3x ItemDropGem_1` returns `false` and bypasses this check—see Section 6D.*
3. **Maxed Input Ceiling:** The highest maxed input has `GetCost(true) > 10,000,000` **and** $\ge$ `22,500,000` (`UberGoldGem.GetMaxCost()`). Because the highest non-rare gem in IB2 is maxed `ParryGem_2` at `21,093,750`, no non-rare gem can ever trigger this ceiling check.

## 6. All 36 Deterministic & Special Recipes (`CheckRecipeGems`)

`CheckRecipeGems()` executes before the RNG loop in strict priority order:

### A. 6 Strict Slot-Order Hardcoded Recipes (`Gems[0]`, `Gems[1]`, `Gems[2]`)

Unlike IB3, **exact slot placement is mandatory** for all 6 hardcoded recipes:

| Slot 1 (`Gems[0]`) | Slot 2 (`Gems[1]`) | Slot 3 (`Gems[2]`) | Output Gem | `CookVar` | Critical Requirement |
| :--- | :--- | :--- | :--- | :---: | :--- |
| Fire Defense (`Gem3_1`) | Ice Defense (`Gem3_2`) | Water Defense (`Gem3_7`) | **Light Defense** (`Gem3_5`) | `1` | Tags output with `CookedGemVar = 1` |
| Shock Defense (`Gem3_3`) | Poison Defense (`Gem3_4`) | Wind Defense (`Gem3_8`) | **Dark Defense** (`Gem3_6`) | `2` | Tags output with `CookedGemVar = 2` |
| **Forged** Light Def (`Gem3_5`) | **Forged** Dark Def (`Gem3_6`) | **Any Hexagon** (`ItemSubType=5`) | **Rare Rainbow Defense** (`UberElementalGem`) | `3` | Requires `Gems[0].CookedGemVar == 1` **and** `Gems[1].CookedGemVar == 2`! Store-bought Light/Dark Def (`CookedGemVar = 0`) will fail. |
| Rare Fire (`UberFireGem`) | Rare Ice (`UberIceGem`) | Rare Water (`UberWaterGem`) | **Rare Spectrum +500** (`RainbowElementalAttackGem`) | `75` | Exact slot order required |
| Rare Shock (`UberElecGem`) | Rare Poison (`UberPoisonGem`) | Rare Wind (`UberWindGem`) | **Rare Darkfire +500** (`UberElementalAttackGem`) | `55` | Exact slot order required |
| Rare Attack (`UberAttackGem`) | Rare Darkfire +500 (`UberElementalAttackGem`) | Rare Magic (`UberMagicGem`) | **Rare Gold Gem** (`UberGoldGem`, +1,000 Gold/Hit) | `8` | Exact slot order required |

### B. 15 Uber Creations — $3\times$ Identical Maxed Gems (`CheckForUberGemCreation`, `CookVar = 10`)

Requires 3 identical gems with `MPParent != 'None'` that all pass `IsMaxGem(false)` (max tier **and** full `RandomAddPct`, or `bUniqueItem = true`):

| Category | Required $3\times$ Maxed Inputs | Output Uber Gem (`MPParent`) | Base Stat |
| :--- | :--- | :--- | :--- |
| **Stat Ubers (4)** | $3\times$ `Gem1_1` (`+200` Attack) | `UberAttackGem` | `+250` Attack |
| | $3\times$ `Gem1_2` (`+50` Health) | `UberHealthGem` | `+60` Health |
| | $3\times$ `Gem1_3` (`+60` Shield) | `UberShieldGem` | `+75` Shield |
| | $3\times$ `Gem1_4` (`+200` Magic) | `UberMagicGem` | `+250` Magic |
| **Elemental Ubers (8)** | $3\times$ `Gem2_1`..`Gem2_8` (`+400` Fire/Ice/Shock/Poison/Light/Dark/Water/Wind) | `UberFireGem`..`UberWindGem` | `+500` Element |
| **Super Elemental Ubers (2)** | $3\times$ `UberElementalAttackGem` (`+500` Darkfire) | `UberElementalAttackGem_100` | `+1,000` Darkfire |
| | $3\times$ `RainbowElementalAttackGem` (`+500` Spectrum) | `RainbowElementalAttackGem_100` | `+1,000` Spectrum |
| **Rare XP Gem (1)** | $3\times$ `UberElementalGem` (100% Rainbow Defense) | `UberXPGem` | On Hit: `+1,000` XP |

### C. 14 Improvable Uber Upgrades (`CheckForImproveableUberGem`, `CookVar = 50`)

Upgrades an improvable Uber gem by `+1` tier (up to `GemTier = 255`), adding `RecipeBoostAmount` per cook. **Slot order does not matter** (checks `(UberGemIndex + 1) % 3` and `(UberGemIndex + 2) % 3`), and feeders only need **`IsMaxGem(true)`** (max tier only; full `RandomAddPct` is **not** required):

| Improvable Uber Gem (`1x`) | Required Max-Tier Feeders (`2x`, `MPParent` Match) | Boost per Cook (`RecipeBoostAmount`) |
| :--- | :--- | :--- |
| `UberAttackGem` | $2\times$ `Gem1_1` (Tier 5) | `+50` Attack |
| `UberHealthGem` | $2\times$ `Gem1_2` (Tier 5) | `+10` Health |
| `UberShieldGem` | $2\times$ `Gem1_3` (Tier 5) | `+25` Shield |
| `UberMagicGem` | $2\times$ `Gem1_4` (Tier 5) | `+25` Magic |
| `UberFireGem`..`UberWindGem` (8) | $2\times$ matching `Gem2_1`..`Gem2_8` (Tier 5) | `+100` Element |
| `UberElementalAttackGem_100` | $2\times$ `UberElementalAttackGem` (`+500` Darkfire) | `+250` Darkfire |
| `RainbowElementalAttackGem_100` | $2\times$ `RainbowElementalAttackGem` (`+500` Spectrum) | `+250` Spectrum |

### D. Secret `ItemDropGem_1` $\rightarrow$ `GlobalScaleRareGem_1` Transmutation

```unrealscript
function bool SameNameRecipeGemCheck(array<SwordInventoryConsumable> Gems, out name SameName)
{
    SameName = Gems[0].ObjectTemplateName;
    if (Gems[1].ObjectTemplateName != SameName)
        SameName = 'None';
    else if (Gems[2].ObjectTemplateName != SameName)
        SameName = 'None';
    else if (SameName == 'ItemDropGem_1')
    {
        SameName = 'GlobalScaleRareGem_1';
        return false; // Bypasses InvalidCookCombo maxed-same-gem check!
    }
    return SameName != 'None';
}
```

* `CheckRecipeGems()` ignores the `bool` return value of `SameNameRecipeGemCheck()` and checks `if (SameName != 'None')`, so fusing $3\times$ **Item Drop Gem** (`ItemDropGem_1`) runs the Same-Gem Upgrade math while forcing the output template to **`GlobalScaleRareGem_1` (Drop Rare Items $+\%$)**!
* Because `SameNameRecipeGemCheck()` explicitly returns `false`, `InvalidCookCombo()` allows fusing **even $3\times$ maxed `ItemDropGem_1`** (Tier 3, $+525\%$) straight into a maxed **`GlobalScaleRareGem_1`** (Tier 3, Drop Rare Items $+25\%$).

## 7. Same-Gem Upgrade RNG (`SameNameRecipeGemCheck`)

When all 3 gems share the same template ID without triggering an Uber Creation (`CookVar = 0`):

1. Finds `HighestTier`, `HighestIndex` (tie-broken strictly by `RandomAddPct > HighestRandomAdd`), and `TierTotal = Gems[0].GemTier + Gems[1].GemTier + Gems[2].GemTier`.
2. Computes the tier-up probability (note: no `NormalSameGemBoostChance` truncation bug exists in IB2, and no `CookBoost` perk exists):

$$\text{BoostTierPct} = \frac{(\text{TierTotal} + 3) - (\text{HighestTier} + 1)}{\text{HighestTier} + 1}$$

3. Calls `Gems[HighestIndex].GetFullGemGeneratedName(BoostTierPct, 0.5, SameName)`:
   * If `Anchor.RandomAddPct >= MaxRand`, forces `BoostTierPct = 1.0`.
   * Rolls `FRand() < BoostTierPct`:
     * **On tier-up** (if `Anchor.GemTier + 1 <= UpgradeTier.Length`): increments `UsedTier`, resets `UsedRandomAddPct = 0.0`, and scales `BoostRandomAddMaxPct *= 0.25 * (BoostTierPct + 1.0)`.
     * **If already at max tier:** scales `BoostRandomAddMaxPct *= FMax(BoostTierPct, 1.0)`.
   * Adds a uniform roll in $[0.1 \times \text{MaxAdd},\; 1.0 \times \text{MaxAdd}]$ where $\text{MaxAdd} = \text{BoostRandomAddMaxPct} \times \text{MaxRand}$, clamped to `MaxRand`.

## 8. Random Fusion RNG Loop (`CompleteCookingGems`)

When `CheckRecipeGems()` returns `false`, IB2 executes the value-based random generator:

### Step 1: Value Floor (`MaxGemValue`) & Initial `ScaledValue`

$$\text{TotalValue} = \sum_{i=0}^{2} \text{GetCost}(\text{Gem}_i,\; \text{true})$$

$$\text{MaxGemValue} = \max\!\big(\max_i \text{GetCost}(\text{Gem}_i,\; \text{true}),\; \lfloor 0.65 \times \text{TotalValue} \rfloor\big)$$

$$\text{Scale} = \frac{\text{FInterpEaseInOut}(1.1,\; 1.55,\; \text{FRand}(),\; 0.5)}{3.333}$$

$$\text{ScaledValue} = \lfloor \text{TotalValue} \times \text{Scale} \rfloor$$

If $\text{ScaledValue} \le \text{MaxGemValue} \times \text{Scale}$, bumps $\text{ScaledValue} = \lfloor \text{MaxGemValue} \times \text{Scale} \times 1.1 \rfloor$.

### Step 2: Socket Shape Lock (`PrefType`)

* If all 3 inputs share the same `ItemSubType` ($1..8$), `PrefType` locks to that shape.
* Otherwise `PrefType = 0`, and each attempt picks `PrefGemType = 1 + Rand(8)` uniformly across all 8 shapes.

### Step 3: 8-Attempt Generation Loop (`I = 0 .. 7`)

```unrealscript
for (I = 0; I < 8; ++I)
{
    NewGem = GetRandomGem(1, 10.0, ScaledValue, PrefType);
    if ((NewGem == none) || NewGem.GetCost(true) <= MaxGemValue)
        ScaledValue *= 1.15;
    else
        break;
}
```

Inside each attempt (`GetRandomGem` $\rightarrow$ `GetValueBasedRandomItem` $\rightarrow$ `RandomGenerateData`):

1. Sets $\text{TargetMin} = \lfloor \text{ScaledValue} \times 1.0 \rfloor$ and $\text{TargetMax} = \lfloor \text{ScaledValue} \times 3.333 \rfloor$.
2. Filters `ItemCaches[1]` (`ItemRare == 0`, not hidden by `Bloodline > DisplayBloodline`) to gems with `BaseCost <= TargetMax` and `GetMaxCost() >= MaxGemValue`:
   * **`PreferredItemIndexArray`:** Gems matching `PrefGemType` where `GetCostCloseToValue(TargetMin, TargetMax) >= 0`.
   * **`ValidItemIndexArray`:** All other eligible gems passing `BaseCost <= TargetMax` (regardless of socket shape).
   * Picks uniformly from `Preferred` if non-empty, else uniformly from `Valid`.
3. **Tier & `RandomAddPct` Roll (`RandomGenerateData`):**
   * Unique gems spawn at `GemTier = 0`, `RandomAddPct = 0.0`.
   * Non-unique gems pick `BestTier = GetCostCloseToValue(MaxGemValue, TargetMax)` (falling back to `GetCostCloseToValue(0, TargetMax)`, then `0`), compute $\text{MaxScale} = \text{FClamp}(\frac{\text{TargetMax}}{\text{TierCost}} - 1,\; 0.05,\; 1.0)$ and $\text{MinRandomAdd} = \min(\max(0, \frac{\text{MaxGemValue} - \text{TierCost}}{0.5 \times \text{TierCost}}), \text{MaxRand})$, and roll $\text{RandomAddPct} = \text{FInterpEaseOut}(\text{MinRandomAdd},\; \text{MaxRand},\; \text{FRand}(),\; \text{MaxScale})$.
4. **No Input-Gem Ban:** Unlike IB3, IB2 does **not** reject an RNG output whose template matches one of the 3 input gems. As long as `NewGem.GetCost(true) > MaxGemValue`, it is immediately accepted.

### Step 4: 8-Failure Fallback (`I == 8`)

```unrealscript
if (I == 8)
{
    BoostPct = float(MaxGemValue) / float(TotalValue);
    RecipeGemFullName = Gems[MaxGemIndex].GetFullGemGeneratedName(
        BoostPct,
        float(Max(int(BoostPct), int(0.2)))
    );
}
```

Because every gem has positive cost, $\text{MaxGemValue} < \text{TotalValue}$, so $\text{BoostPct} \in [0.65, 1.0)$ and `int(BoostPct) == 0`. Combined with the `int(0.2) == 0` truncation bug, `BoostRandomAddMaxPct` is **always `0.0`** on an 8-failure fallback:
* If the anchor gem rolls a tier-up (`FRand() < BoostPct`, or guaranteed `1.0` if `Anchor.RandomAddPct >= MaxRand`), it upgrades to `Tier + 1` with **`0%` random add**.
* If it misses the tier-up roll (or is already at max tier / `bUniqueItem`), it returns the exact anchor gem with `0%` additional random stat.

### Achievements Triggered on Forge Completion (`CompleteCookingGems`)

* **Achievement `36`:** Any gem forged.
* **Achievement `37`:** Forged gem has `GetCost(true) >= 1,000,000`.
* **Achievement `38`:** Forged gem is `UberElementalGem` (Rare Rainbow Defense).
* **Achievement `49`:** Forged gem passes `IsRare()` (`ItemRare == 100`) and is not `UberElementalGem`.

## 9. Verified Engine Quirks & `DefaultGems.ini` Bugs

1. **High-Value Shape-Lock Break (`ScaledValue > 1,000,000`):**
   `GetCostCloseToValue()` clamps every tier cost to `GetMaxGemCost() = 1,000,000`. Whenever `TargetMin = ScaledValue > 1,000,000`, zero gems match `GetCostCloseToValue()`, emptying `PreferredItemIndexArray` and falling back to `ValidItemIndexArray`—breaking same-shape locks across all unlocked socket shapes.
2. **Guaranteed 8-Fail Fallback via Maxed `ParryGem_2` (`21,093,750` Gold):**
   Because `UberGoldGem` raises the `InvalidCookCombo()` ceiling to `22,500,000`, fusing a maxed Tier 5 `ParryGem_2` (`21,093,750` unclamped) with two non-rare gems passes validation while exceeding every single `ItemRare == 0` gem's `GetMaxCost()`, forcing `100%` 8-failure fallback.
3. **`SetAndValidateSaveData` `CookedGemVar` Dependency on Upgraded Ubers:**
   When loading a saved game, `SetAndValidateSaveData()` only preserves `GemTier` on `bUniqueItem` gems with `RecipeBoostAmount > 0` if `CookedGemVar > 0` (which `CheckRecipeGems` sets to `50` on Uber Upgrades). Any upgraded Uber gem with `CookedGemVar == 0` resets to `GemTier = 0` on save reload.
4. **`ItemDropGem_4` Missing Section Header (`DefaultGems.ini`):**
   Just like in IB3, the Gold Drop properties (`TRA_Random_Gold`, `1.5..4.0`) were pasted directly inside `[ItemDropGem_4]` without a `[ItemDropGem_5]` header, overwriting Potion Drop (`TRA_Random_Potion`).
5. **`HighEndGemChance` Store Bug (`DefaultGame.ini` vs. `SwordPlayer`):**
   `DefaultGame.ini` configures `HighEndGemChance=0.66`, but `SwordPlayer` declares `var config int HighEndGemChance;`, truncating it to `0` so the high-end bonus slot in `SetPlayerCreateNewListOfStoreGems()` (`FRand() < float(0)`) can never trigger.

## 10. Summary of IB2 vs. IB3 Gem Forge Differences

| Mechanic | Infinity Blade II | Infinity Blade III |
| :--- | :--- | :--- |
| **Total Gems / Normal Pool** | `81` total (`62` Normal; `45` on RB 1–5) | `152` total (`128` Normal) |
| **Indoor / Outdoor Variants** | None | `24` variants (`Restrict=1/2`, `+4` recipe tier) |
| **Uber Creation** | $3\times$ identical maxed gems (includes `UberXPGem`, Darkfire/Spectrum `+1000`) | Distinct Normal+In+Out triplets (`SameForUber=0`) or matching (`SameForUber=1`) |
| **Hardcoded Slot Order** | **Strictly enforced** for 6 recipes (`Gems[0]`, `Gems[1]`, `Gems[2]`) | Order-independent |
| **Rainbow Defense Chain** | Forged Light Def (`CookVar=1`) + Forged Dark Def (`CookVar=2`) + Any Hex $\rightarrow$ 100% `UberElementalGem` | Any 3 mixed Elem Def $\rightarrow$ 5% $\rightarrow$ 10% $\rightarrow$ 25% $\rightarrow$ 50% $\rightarrow$ 100% |
| **RNG Input-Gem Ban** | **None** (can roll back an input gem at higher cost) | Rejects any roll matching `Gems[0..2]` |
| **Early Progression Gate** | `Bloodline=6` hides Shapes 6–8 (`ShouldBeHidden`) | Early Bloodline `maxType` cap (`1–2`..`1–5`) |
| **Cook Time & Speed-Up** | Game Months ($\div 15{,}000$, cap `240`m / `120h`), **Gold** speed-up, Gem Set instant finish | Real Hours ($\div 30{,}000$, cap `72h`), **Battle Chips**, Isa/Siris perks |
| **Secret Transmutation** | $3\times$ `ItemDropGem_1` $\rightarrow$ `GlobalScaleRareGem_1` | Removed |