**_On this page, I will document in detail how the damage formula works. Each section of this page happens in the same order it happens in the actual code. I will include where my custom events fire for modders._**
### PreDamageMultipliersEvent
In the first step, we find the attacking values and the defence values of the defender. As mentioned in the attributes page, the defence values are converted to percentages here with the method,
```
public static double armourFormula(double d) {
        if (d == 0) return 0;
        if (d < 0) return -100/(1 + Math.exp((d/10) + 2));
        return 100/(1 + Math.exp((-d/10) + 2));
}
```
After grabbing all these values, we pass them into the PreDamageMultipliersEvent so myself and other modders can use the values if they wish.
### Calculating Force/Weight multiplier and Damage Class multipliers.
After 