# Weapon Configuration Reference

Complete reference guide for all weapons in KLBQ-Macro configuration.

## Table of Contents

1. [Weapon Parameter Guide](#weapon-parameter-guide)
2. [Attacker Weapons](#attacker-weapons)
3. [Defender Weapons](#defender-weapons)
4. [Recommended Settings](#recommended-settings)
5. [Character-Specific Loadouts](#character-specific-loadouts)
6. [Fine-Tuning Guide](#fine-tuning-guide)

## Weapon Parameter Guide

### Understanding Values

```lua
WeaponName = Value  -- Recoil compensation strength
```

**Value Range:** 0-10
- **0**: No compensation (disabled)
- **1-3**: Light compensation (low recoil weapons)
- **4-6**: Medium compensation (standard weapons)
- **7-9**: Heavy compensation (high recoil weapons)
- **10**: Maximum compensation (extreme recoil)

### Configuration Variables

Each weapon has two configuration options:

1. **Primary Value** (`WeaponNumber`)
   - Default recoil compensation
   - Used for normal firing

2. **G-Key Binding** (`Weapon_Gkey`)
   - Keyboard shortcut to activate weapon profile
   - 0 = disabled

## Attacker Weapons

### Assault Rifles

#### R4-C (Ash)
```lua
R4CNumber = 6
R4C_Gkey = 1
R4Ckey = 5        -- Secondary value
```
- **Type:** High fire rate assault rifle
- **Recoil:** High horizontal and vertical
- **Recommended:** 5-7
- **Notes:** Benefits significantly from compensation

#### AK-12 (Fuze, Ace)
```lua
AK12Number = 6
AK12_Gkey = 2
AK12key = 6
```
- **Type:** Hard-hitting assault rifle
- **Recoil:** Moderate vertical, low horizontal
- **Recommended:** 5-7
- **Notes:** First few shots very controllable

#### F2 (Twitch)
```lua
F2Number = 4
F2_Gkey = 3
F2key = 4
```
- **Type:** High fire rate assault rifle
- **Recoil:** High vertical and horizontal
- **Recommended:** 4-6
- **Notes:** One of the highest recoil weapons

#### C8-SFW (Buck)
```lua
C8Number = 5
C8_Gkey = 4
C8key = 5
```
- **Type:** Very high fire rate carbine
- **Recoil:** Extremely high
- **Recommended:** 5-7
- **Notes:** Difficult to control without compensation

#### 556XI (Thermite)
```lua
XI556Number = 0
XI_Gkey = 5
XIkey = 0
```
- **Type:** Balanced assault rifle
- **Recoil:** Low to moderate
- **Recommended:** 0-3
- **Notes:** Very controllable, may not need compensation

#### L85A2 (Sledge, Thatcher)
```lua
TYNumber = 0
L85A_Gkey = 6
DCkey = 0
```
- **Type:** Low recoil assault rifle
- **Recoil:** Very low
- **Recommended:** 0-2
- **Notes:** Easiest assault rifle to control

#### AR33 (Thatcher)
```lua
AR33Number = 0
AR33_Gkey = 7
AR33key = 0
```
- **Type:** High fire rate assault rifle
- **Recoil:** Moderate
- **Recommended:** 3-5

#### 416-C Carbine (see Defender section - also used by Buck)

### Submachine Guns (Attacker)

#### MPX (Valkyrie - Defense, but listed here)
```lua
MPXNumber = 5
MPX_Gkey = 8
MPXkey = 0
```
- **Type:** Low damage SMG
- **Recoil:** Low
- **Recommended:** 0-3

### Marksman Rifles

Most DMRs don't require recoil compensation as they are semi-automatic.

### Light Machine Guns

#### M249 (Gridlock)
```lua
-- Not configured in current version
```
- **Recommendation:** Would need 4-6 if configured

## Defender Weapons

### Submachine Guns

#### 416-C Carbine (Jäger)
```lua
C416Number = 0
C416_Gkey = 9
C416Ckey = 0
```
- **Type:** Carbine (technically assault rifle)
- **Recoil:** Low to moderate
- **Recommended:** 0-4
- **Notes:** Very popular and controllable

#### MP7 (Bandit)
```lua
MP7Number = 0
MP7_Gkey = 10
MP7key = 0
```
- **Type:** High fire rate SMG
- **Recoil:** Low
- **Recommended:** 0-3
- **Notes:** Excellent without compensation

#### MP5 (Doc, Rook)
```lua
MP5Number = 0
MP5_Gkey = 11
MP5key = 0
```
- **Type:** Classic SMG
- **Recoil:** Very low
- **Recommended:** 0-2
- **Notes:** One of the easiest guns in the game

#### MP5SD (Echo)
```lua
MP5SDNumber = 0
MP5SD_Gkey = 12
MP5SDkey = 0
```
- **Type:** Suppressed SMG
- **Recoil:** Very low
- **Recommended:** 0-2
- **Notes:** Similar to MP5

#### Scorpion EVO 3 A1 (Ela)
```lua
ELANumber = 8
ELA_Gkey = 13
```
- **Type:** Extremely high fire rate SMG
- **Recoil:** Extreme horizontal
- **Recommended:** 7-9
- **Notes:** Most challenging SMG to control

#### UMP45 (Castle, Pulse)
```lua
UMP45Number = 0
UMP45_Gkey = 14
UMP45key = 0
```
- **Type:** Low fire rate SMG
- **Recoil:** Very low
- **Recommended:** 0-1
- **Notes:** Extremely controllable

#### K1A (Vigil)
```lua
K1ANumber = 0
K1A_Gkey = 15
K1Akey = 0
```
- **Type:** Moderate fire rate SMG
- **Recoil:** Low
- **Recommended:** 0-3

#### FMG-9 (Smoke, Nøkk)
```lua
FMGNumber = 0
FMG_Gkey = 16
FMGkey = 0
```
- **Type:** Enclosed SMG
- **Recoil:** Low
- **Recommended:** 0-2

#### 9x19VSN (Kapkan, Tachanka)
```lua
V9X19Number = 0
V9X19_Gkey = 17
V9X19key = 0
```
- **Type:** High fire rate SMG
- **Recoil:** Moderate
- **Recommended:** 3-5

#### T-5 SMG (Lesion)
```lua
T5SMGNumber = 0
T5SMG_Gkey = 18
T5SMGkey = 0
```
- **Type:** Moderate fire rate SMG
- **Recoil:** Low
- **Recommended:** 0-3

#### MX4 Storm (Alibi)
```lua
MX4Number = 0
MX4_Gkey = 19
MX4key = 0
```
- **Type:** High fire rate SMG
- **Recoil:** Low to moderate
- **Recommended:** 2-4

#### AUG A2 (Kaid, Wamai)
```lua
AUGNumber = 0
AUG_Gkey = 20
```
- **Type:** Carbine-class SMG
- **Recoil:** Low
- **Recommended:** 0-3

### Shotguns

Shotguns generally don't require recoil compensation:

#### TCSG12 (Kaid, Goyo)
```lua
TC12Number = 0
TC12_Gkey = 21
TC12key = 0
```
- **Type:** Semi-auto slug shotgun
- **Recoil:** High per shot
- **Recommended:** 0-2 (for follow-up shots)

### Light Machine Guns (Defender)

#### G8A1 (IQ - Attack, but used by Amaru too)
```lua
G8Number = 0
G8_Gkey = 22
G8key = 0
```
- **Type:** High capacity LMG
- **Recoil:** Moderate
- **Recommended:** 3-5

## Recommended Settings

### By Operator Role

#### Entry Fragger (High Aggression)
```lua
R4CNumber = 6      -- Ash
AK12Number = 6     -- Ace
ELANumber = 8      -- Ela
```

#### Support Player (Balanced)
```lua
L85A2Number = 2    -- Sledge/Thatcher
MP5Number = 0      -- Doc/Rook
556XINumber = 0    -- Thermite
```

#### Anchor (Defensive Hold)
```lua
416CNumber = 3     -- Jäger
MP7Number = 2      -- Bandit
K1ANumber = 2      -- Vigil
```

### By Experience Level

#### Beginner (Learning Recoil)
```lua
-- Use higher values to learn weapons
R4CNumber = 7
C8Number = 7
ELANumber = 9
```

#### Intermediate (Building Muscle Memory)
```lua
-- Moderate values for balance
R4CNumber = 5
C8Number = 5
ELANumber = 7
```

#### Advanced (Minimal Assistance)
```lua
-- Low values or disabled
R4CNumber = 3
C8Number = 3
ELANumber = 5
```

## Character-Specific Loadouts

### Attacker Loadouts

#### Ash (Entry Fragger)
```lua
R4CNumber = 6      -- Primary
-- Alternative: G36C (not configured, low recoil)
```

#### Thermite (Hard Breacher)
```lua
XI556Number = 0    -- Very controllable
```

#### Buck (Soft Breacher)
```lua
C8Number = 5       -- High recoil carbine
```

#### Twitch (Intel/Support)
```lua
F2Number = 4       -- High fire rate
```

### Defender Loadouts

#### Jäger (Roamer)
```lua
416CNumber = 3     -- Versatile carbine
```

#### Bandit (Roamer/Anchor)
```lua
MP7Number = 2      -- Fast fire rate
```

#### Ela (Roamer)
```lua
ELANumber = 8      -- Highest recoil SMG
```

#### Doc/Rook (Anchor)
```lua
MP5Number = 0      -- Easiest SMG
```

## Fine-Tuning Guide

### Step 1: Establish Baseline

1. Start with recommended value
2. Test in Training Grounds
3. Fire full magazine at wall
4. Note bullet spread pattern

### Step 2: Adjust Vertical Compensation

**Bullets going up:** Increase value by 1-2
```lua
WeaponNumber = 4  -- Change to 5 or 6
```

**Bullets going down:** Decrease value by 1-2
```lua
WeaponNumber = 6  -- Change to 4 or 5
```

### Step 3: Consider Horizontal Recoil

Some weapons (Ela's Scorpion, C8) have significant horizontal recoil:
- Macro primarily compensates vertical
- Manual control still needed for horizontal
- Higher values help but won't eliminate horizontal kick

### Step 4: Test Different Scenarios

Test weapon in multiple situations:
1. **Close Range** (5-10m)
2. **Medium Range** (10-20m)
3. **Long Range** (20m+)

Adjust if weapon performs poorly at critical ranges.

### Step 5: Scope-Specific Tuning

Different optics may require different values:
- **1x Sights:** Standard values
- **1.5x Sights:** May need -1 adjustment
- **2.0x/2.5x Sights:** May need -2 adjustment
- **ACOG (3.0x):** May need -2 to -3 adjustment

### Advanced: Per-Scope Configuration

Create separate profiles for different scopes:
```lua
-- 1x sight setup
R4C_1x = 6

-- 1.5x sight setup
R4C_15x = 5

-- ACOG setup
R4C_acog = 4
```

## Configuration Tips

### General Guidelines

1. **Start Conservative:** Begin with lower values
2. **Increment Slowly:** Change by 1-2 at a time
3. **Test Thoroughly:** Full magazine tests minimum
4. **Consider DPI:** Higher DPI may need lower values
5. **Match Sensitivity:** In-game sensitivity affects results

### Common Mistakes

❌ **Too High Values**
- Recoil pulls below target
- Unnatural feel
- Over-correction

❌ **Forgetting Right-Click Setting**
```lua
Rightclicknextfire = true  -- Must ADS to activate
```

❌ **Ignoring In-Game Settings**
- Check in-game sensitivity
- Verify mouse DPI
- Consider aspect ratio effects

### Pro Tips

✅ Use Training Grounds for testing  
✅ Test at multiple ranges  
✅ Compare with macro OFF vs ON  
✅ Adjust per your playstyle  
✅ Lower is often better (more natural feel)  

## Weapon Categories Summary

| Category | Typical Range | Examples |
|----------|---------------|----------|
| Low Recoil | 0-3 | MP5, UMP45, 556XI, L85A2 |
| Medium Recoil | 4-6 | R4-C, AK-12, 416-C |
| High Recoil | 7-9 | Scorpion EVO, C8-SFW, F2 |

## Support

For weapon-specific questions:
- [GitHub Issues](https://github.com/BlueSkyXN/KLBQ-Macro/issues)
- [Setup Guide](./SETUP.md)
- [Main Documentation](../README.md)

---

**Note:** All recommendations are starting points. Personal preference, playstyle, mouse DPI, and in-game sensitivity will affect optimal values. Experiment and adjust to find what works best for you.
