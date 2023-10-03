# Damage Formula
**_On this page, I will document in detail how the damage formula works. Each section of this page happens in the same order it happens in the actual code. I will include where my custom events fire for modders._**
### PreDamageMultipliersEvent
In the first step, we find the attacking values and the defence values of the defender. As mentioned in the attributes page, the defence values are converted to percentage reduction values here with the method,
```
public static double armourFormula(double d) {
        if (d == 0) return 0;
        if (d < 0) return -100/(1 + Math.exp((d/10) + 2));
        return 100/(1 + Math.exp((-d/10) + 2));
}
```
After grabbing all these values, we pass them into the PreDamageMultipliersEvent so that I and other modders can use the values if they wish.
### Calculating Force/Weight multiplier and Damage Class multipliers.
After the PreDamageMultipliersEvent has been fired, we take the values and calculate a multiplier by the formula $\frac{\sqrt{F}}{\sqrt{W}}$, where $F$ = Force, and $W$ = Weight. This multiplier is clamped between 0.5 and 2, so at most the attack can deal 2x damage and at worst the attack can be reduced to half damage. Let's call this multiplier value $M_1$.

The target is then knocked back by the attack's knockback value multiplied by $M_1$.

We then take the defender's damage class multiplier for the attack's damage class. We will call this multiplier $M_2$.

Finally, every damage value in the attack (physical, fire, water, etc...) is multiplied by both of these multipliers such that $D = D \times M_1 \times M_2$.
### PreMitigationDamageEvent
First we check if the damage is meant to be true damage (damage meant to ignore any defences) and if it is, stop now and damage the target with however much we've calculated so far.

Otherwise, we now fire the PreMitigationDamageEvent so that I and other modders can use these values.
### Enchantments and Resistance Effect
For the damage source-specific protections (Fall, Blast, Fire, Projectile) we reduce the total damage by 6.25% per level of the enchantment the defender is wearing. 6.25% is chosen because it means at 16 levels (level 4 on every piece of armour), the total damage is reduced by 100%.

For the general protection enchantment (Protection), we instead reduce by 1.875% per level, totalling 30% at 16 levels.

Then we calculate the resistance potion effect on the defender. For each level of resistance, all of the defender's reduction values are increased by 20%.

Finally, we hurt the target's armour using the vanilla `LivingEntity$hurtArmor` method, passing in the total damage so far as a parameter.
### PostMitigationDamageEvent
In the last section of the damage handler, we first factor in armour penetration to the physical damage reduction percentage.

Then, all the damage values are reduced by their respective damage reduction values.

We then pass in these post-mitigation damage values to the PostMitigationDamageEvent and fire it so I and other modders can use them.

The final step is to heal the attacker (if there is one) for a percentage equal to the lifesteal value of the post-mitigation total damage.