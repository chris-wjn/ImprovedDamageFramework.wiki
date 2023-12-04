## Modifier Application
IDF changes the way attribute modifiers are added to players. IDF will combine all the attribute modifiers into one addition modifier before applying them to the player for attributes that are meant to be a "primary" attribute of an item. For weapons (items in weapon_items_flat.json), this is all the elemental damages, attack speed and knockback, armour pen, force, lifesteal, crit damage and chance, and accuracy. For armour, (items in armour_items_flat.json), this is all the elemental resistances, weight, knockback resistance, evasion, and damage class multipliers.

For example, if you added a +5 physical damage modifier to a sword, and a +25% physical damage multiplier, here's how the calculation would change:

Let $B =$ base physical damage of the player, $M_1 =$ any other addition modifiers to the player(from other items for example),\
$M_2 =$ any other multiply modifiers to the player, $B_T =$ total physical damage attribute of the player.\
VANILLA:\
 -> $(B + M_1 + 5) \times (1.25 + M_2) = B_T$\
 So, in this case, assuming no other modifiers:\
 -> $(1 + 0 + 5) \times (1.25 + 0) = 7.5$

IDF:

(Base attack damage + any other additional modifiers to the player) + (sword attack damage * 1.25) = total attack damage

(1 + 0) + (5 * 1.25) = 7.25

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