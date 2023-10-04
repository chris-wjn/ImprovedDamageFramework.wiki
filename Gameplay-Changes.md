# Vanilla Environmental Damage Sources
Since player max health is no longer somewhat static at 20, IDF changes environmental damage sources like lava, onFire, falling, etc... to deal %maxhp damage instead of flat. Lava is the strongest, dealing 20%maxhp fire damage. The weakest are things like berry bushes, cacti, and a few other things that deal 5%maxhp.

# Player Attacks and Invincibility Frames
In vanilla Minecraft, there is a base amount of knockback on every attack. IDF removes this in favour of making the attack knockback actually useful. Force/Weight also affects knockback dealt on attacks.

IDF provides config options to specify damage sources that incur none or reduced invincibility frames. By default, player attacks and falling don't incur i-frames, and mob attacks incur reduced (half) i-frames. This is done to increase difficulty and nuance of combat.

Finally, IDF cancels any attacks under 40% strength. This is done in tandem with the i-frame change to ensure attack-spamming with high attackspeed weapons doesn't become too strong.
