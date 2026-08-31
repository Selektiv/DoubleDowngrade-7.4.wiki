
## Distance hit % table for weapons using ammunition

Current ordinary-arrow results
With maxhitchance="90":
`<html><body>
<!--StartFragment--><html><head></head><body>
Distance skill | Accuracy at every legal range
-- | --
10 | 55%
30 | 65%
50 | 75%
70 | 85%
80+ | 90%

</body></html><!--EndFragment-->
</body>
</html>`

## Physical weapon damage

Melee and distance weapons now use the same classic base-damage formula:
`Damage = ceil(((5 × Skill + 50) × AdjustedAttack × Roll) / 10000)`

This can also be expressed as:
`Damage = ceil((5 × (Skill + 10) × AdjustedAttack × Roll) / 10000)`

Character level is not included. Physical weapon damage is determined by:
* Relevant weapon skill
* Weapon attack value
* Fight mode
* Random damage roll
* Vocation damage multiplier

## Random damage roll

Normal attacks use the average of two independent rolls from 0–99:
`Roll = (random(0, 99) + random(0, 99)) / 2`

This produces a triangular distribution:

Results near the middle are common.
Extremely low and high hits are uncommon.
A zero-damage roll is possible.
The average roll is approximately 49.5.

## Fight modes
Fight mode modifies the attack value before damage is calculated:
`<html><body>
<!--StartFragment--><html><head></head><body>
Fight mode | Adjusted attack
-- | --
Full attack | Approximately 120%
Balanced | 100%
Full defence | Approximately 60%

</body></html><!--EndFragment-->
</body>
</html>`
The implementation uses integer arithmetic:
`Full attack:  Attack + floor(Attack × 0.2)
Balanced:     Attack
Full defence: Attack - floor(Attack × 0.4)`

Because fractions are discarded, the result may differ slightly from an exact percentage.

## Vocation multiplier (Currently not implemented to be used)
After calculating raw damage, the appropriate vocation multiplier is applied:
`Melee damage   × meleeDamageMultiplier
Distance damage × distDamageMultiplier`
The resulting fractional portion is discarded.

## Melee attacks
Melee damage uses:
`Skill  = the skill belonging to the equipped weapon
Attack = the weapon's attack value`
For example, swords use sword fighting, axes use axe fighting, and clubs use club fighting.

Melee attacks can subsequently be reduced or blocked by both:
* Shield defence
* Armor

## Example Armor/Def
A character with skill 70, using an attack 46 weapon in balanced mode:
`Base factor = (5 × 70 + 50) × 46
            = 18,400`
Maximum raw hit:
`ceil((18,400 × 99) / 10,000) = 183`
Approximate average raw hit before mitigation:
`(18,400 × 49.5) / 10,000 ≈ 91`
These values are before armor, shield defence and any vocation multiplier.

## Distance attacks
For ammunition weapons:
`Attack = ammunition attack + bow/crossbow attack`

For throwing weapons:
`Attack = throwing weapon attack`

Distance and melee therefore share the same raw physical-damage formula, but distance combat still differs through its separately documented hit-chance calculation.

Physical distance attacks are reduced by armor but do not use shield defence.

## Current scope and exceptions
This change currently applies to the physical component of player melee and distance weapon attacks.

It does not yet convert:

This change currently applies to the physical component of player melee and distance weapon attacks.

It does not yet convert:

* Elemental weapon damage
* Wand or rod damage
* Spell and rune formulas
* Monster melee formulas

Most importantly, elemental weapon damage still uses the newer level-dependent weapon formula. A weapon containing physical and elemental damage can therefore currently use two different calculation models. That is something we should address deliberately later.





