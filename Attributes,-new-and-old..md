## Elements
There are 7 elements in IDF. Physical, Fire, Water, Lightning, Magic, Dark, and Holy. Each element has a "damage" attribute and a "defence" attribute (i.e the player and all mobs have fire damage, fire defence, water damage, etc...). The physical element is simply the Attack Damage and Armor attributes from vanilla Minecraft but renamed to fit in with the other elements.
## Weight and Force
Weight and Force are two very important attributes for IDF. Weight represents the literal weight of an entity, whereas Force represents the kinetic energy or momentum of an attack. I introduced these two stats as an effective way of representing weapon weight. Imagine trying to hit an elephant with a wooden sword; it would just bounce off.

While Force is an entirely new attribute introduced by IDF, Weight is the Armor Toughness attribute from vanilla Minecraft but renamed.
## Damage Classes
Damage Classes are multipliers for types of damage that you might find in the game. For example, swords slash, arrows pierce, and shovels hit with blunt force. Every entity has a multiplier for each of the three damage classes (Slash, Pierce, Strike) ranging from 0 to positive infinity, where 1.0 is the default. So an entity with 1.0 Strike Multiplier would take normal damage from strike damage, but an entity with a 1.25 Strike Multiplier would take 125% damage from strike damage.