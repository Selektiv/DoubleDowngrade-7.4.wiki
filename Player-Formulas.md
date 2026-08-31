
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

