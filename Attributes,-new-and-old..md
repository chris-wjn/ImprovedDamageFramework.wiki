## Modifier Application
IDF changes the way attribute modifiers are added to players. IDF defines certain attributes as "primary" attributes of items depending on what the item is. For example, weapons' primary attribute would be "attacking" attributes. Elemental damage, lifesteal, attack speed, etc. Armour items' primary attributes would be "defensive" attributes. Elemental defences, weight, damage class multipliers, etc.

Primary attribute modifiers for an item are collected ***before*** being added to the player and calculated into a single addition modifier. This is done for balancing and ease of config. Multiplier operation modifiers can still be added, but they must be placed on equipment that doesn't usually have the specified stat. For example, a diamond chestplate could grant +25% fire damage, and it would multiply the player's total fire damage by 125% as expected, but +25% fire damage on a sword would only multiply the sword's fire damage, before adding it to the player as a sum.

Let's look at an example where a sword has modifiers of +5 Physical Damage, and +25% Physical Damage.

Let:\
$D_B =$ base physical damage of the player\
$D_T =$ total physical damage attribute of the player.\
$M_{S_0} =$ the sword's physical damage addition modifier\
$M_{S_1} =$ the sword's physical damage multiplier modifier\
$M_{O_0} =$ any other addition modifiers from other equipment\
$M_{O_1} =$ any other multiply modifiers from other equipment

VANILLA:

$(D_B + M_{O_0} + M_{S_0}) \times (1 + M_{O_1} + M_{S_1}) = D_T$\
plug in numbers from example, and assume no other modifiers to physical damage attribute:\
$(1 + 0 + 5) \times (1 + 0 + 0.25) = 7.5$

IDF:

$(D_B + M_{O_0} + (M_{S_0} \times (1 + M_{S_1})) \times (1 + M_{O_1}) = D_T$\
plug in numbers from example, and assume no other modifiers to physical damage attribute:\
$(1 + 0 + (5 \times (1 + 0.25)) \times (1 + 0) = 7.25$

### Multipliers
So, if multipliers are calculated on a per-item basis, how do negative multipliers work? Or multipliers on negative values? For example, if I add a +25% physical damage modifier to a sword that has a -2 physical damage modifier already, would that total to -2.25 physical damage? or -1.75 physical damage?

The answer is the second one. Since there are multipliers that are usually negative (attack speed, for example), IDF defines multiplier modifiers as strictly increasing the total value if the multiplier is > 0, and strictly decreasing the total value if the multiplier is < 0. For example, swords usually have an attack speed modifier of -2.4. Adding +25% attack speed to this would make the total -1.6.

The exact math behind this is simply,
If the sum of the addition modifiers is negative, change the multiply_total operator to its reciprocal. I.e., $$1/M$$.

## Elements
There are 7 elements in IDF. Physical, Fire, Water, Lightning, Magic, Dark, and Holy. Each element has a "damage" attribute and a "defence" attribute (i.e the player and all mobs have fire damage, fire defence, water damage, etc...). The physical element is simply the Attack Damage and Armor attributes from vanilla Minecraft but renamed to fit in with the other elements.

Defence stats work a little differently than how you might expect. On items and in your stat screen, each defence is shown as a number similar to vanilla Minecraft's armor system. In the damage algorithm, this number is converted to a percentage using a formula to ensure diminishing returns for values too high. This is done to make it easier for people to interpret numbers, as the percentages work out to be roughly similar to vanilla. The actual formula will be in the damage algorithm section.
## Weight and Force
Weight and Force are two very important attributes for IDF. Weight represents the literal weight of an entity, whereas Force represents the kinetic energy or momentum of an attack. I introduced these two stats as an effective way of representing weapon weight. Imagine trying to hit an elephant with a wooden sword; it would just bounce off. For bows, force is multiplied by the velocity of the arrow.

While Force is an entirely new attribute introduced by IDF, Weight is the Armor Toughness attribute from vanilla Minecraft but renamed. **Weight also affects player hunger.** The heavier you are, the faster your food exhausts.
## Damage Classes
Damage Classes are multipliers for types of damage that you might find in the game. For example, swords slash, arrows pierce, and shovels hit with blunt force. Every entity has a multiplier for each of the three damage classes (Slash, Pierce, Strike) ranging from 0 to positive infinity, where 1.0 is the default. So an entity with 1.0 Strike Multiplier would take normal damage from strike damage, but an entity with a 1.25 Strike Multiplier would take 125% damage from strike damage.

## Auxiliary Attributes
### Lifesteal
Lifesteal is a percentage value from 0 - 100 that heals that much percentage of an attack's post-mitigation damage.
### Crit Chance and Crit Damage
Crit chance is a percentage value from 0 - 100 that represents your chance to crit on an attack. Crit damage is also a percentage value, but has no limit. It is by default 150% (vanilla) and in theory can go below 100, where then your crits would actually do less damage.
### Evasion
Evasion is a percentage value from 0 - 100 that represents your chance to dodge an attack. Dodging an attack simply means the attack is canceled and no damage or effects are applied.
### Armour Penetration
Armour Penetration is a percentage value from 0 - 100 that represents the percentage of PHYSICAL defence that you ignore when attacking. Does not affect other elemental defences.
### Accuracy
This is an attribute that applies a multiplier to the inaccuracy of your projectiles. Default is 0, but the "vanilla" value is 10. Vanilla bows and crossbows would have a value of 10, which is what I gave them in the default config. The math is that it multiplies the max possible inaccuracy by 10/Accuracy.