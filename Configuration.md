# Weapon/Armour files
In these files, you'll find _mostly_ every piece of equipment in your game (including mods). The way this list populates is by first taking the default config, which only includes vanilla items, and then going through a list of all registered items during startup and adding items with mainhand modifiers to the weapon files and items with armour slot modifiers to the armour files.

If there is equipment that didn't get auto-included in either of these files, you can manually add them by simply using the same format as seen in the files already. **Items cannot be in both armour and weapon files at the same time**. Do not try this.

**It is very important for IDF that all equipment is in these files**, as if they are not they will not be seen as equipment by the mod and likely will not work. You can easily tell if they are in the file by CTRL+F'ing the name or in-game if they don't have an IDF-style tooltip.

The actual contents of the files are pretty self-explanatory. In the files suffixed "_flat", values will be added as addition operation modifiers (Operation 0). In the files suffixed "_multiply", values will be added as total multiplication modifiers (Operation 2). I'd recommend reading up on the attribute modifier wiki page before messing with the multiply files. **EQUIPMENT _MUST_ BE IN THE _flat FILE TO BE INCLUDED IN THE _mult FILE, OTHERWISE IT WILL NOT BE READ BY IDF!**

### Things to keep in mind
- Modifiers are added to the item's MAIN ITEM SLOT according to `LivingEntity$getEquipmentSlotForItem`. For example, adding +4 fire damage to a chainmail chestplate will give you +4 fire damage when the chestplate is equipped in the CHEST SLOT, not holding it in your hand.
- Keep in mind how attributes work, it can get a bit confusing even for me.
  - Ranged? and Thrown? are for if the weapon can be thrown like a trident or if it's meant to be used like a bow. This is important because weapons tagged as ranged will not do their damage when swung like a sword. If you don't tag a thrown weapon as thrown it will not do its bonus damage when thrown.
  - With IDF's changes, the default physical damage for a player is 2 instead of 1, and the default max hp is 100 instead of 20.
  - The default movement speed for a player is 0.1
  - The default attack speed for a player is 4.0
  - To give a weapon "vanilla" knockback, add 0.4
  - 0.1 knockback resistance = 10% knockback resistance
  - Lifesteal, Crit Chance, Crit Damage, Armour Pen, and Evasion are percentage values from 0-100
  - Damage Class multipliers are multipliers where 1.0 = 1x, 2.0 = 2x, 0.5 = 0.5x, etc..
  - If you're trying to "convert" a weapon's damage from physical to something else, you have to add a negative modifier equal to the weapons regular damage. Again using the example of an Enchanter's Sword from Ars Nouveau: If I were trying to make this sword do entirely magic damage, I would put -7 physical damage and +7 magic damage in the _flat file.

# Presets
Presets are user-defined in presets.json. They can only be applied to items, not entities, and they will be applied in addition to the other attributes defined for the item in the config. You can see some default presets included by default. You can add more than 1 of the same preset to the same item, and it will duplicate the modifiers defined in that preset as expected.

# Compat
Some mods, such as L_Ender's Cataclysm and Epic Knights have weapons that are incompatible with IDF's config system. In the compat folder, you will find two files called compat_items.json and compat_mods.json. In compat_items.json, you can add item registry names. Any items included here will use a workaround method to apply the config attributes at a slight cost to performance. In compat_mods.json you will enter modid's. Any items from a modid in this file will use the aforementioned workaround. Below are examples of what these files should look like using L_Ender's Cataclysm as an example.

This compat_items.json makes The Incinerator from L_Ender's Cataclysm mod use the workaround config method.
```
[
    "cataclysm:incinerator"
]
```

This compat_mods.json makes all items from L_Ender's Cataclysm use the workaround config method.
```
[
    "cataclysm"
]
```

# Entity Data
Here will be where you can edit the attributes of any mobs in the game. The file will auto-populate itself from every EntityType in your game that isn't the MobCategory "misc". This is to avoid having things like ArrowEntities in the file. The problem is that for some reason Mojang decided an Iron Golem is a misc entity. Logical.

I had to manually add the Iron Golem to the default config. You won't have to, as the file will pull from my default config, but there may be mobs that are registered as misc from other mods. Be warned. Your game will not crash and everything will still run as expected, but these mobs will be incredibly weak as they will have 0 weight and 0 defences.

In this file you will find:
- "Damage Class" is the damage class the mob deals (unless overridden by a held item) and must be one of:
  - "strike"
  - "pierce"
  - "slash"
- "Modifier Tags" are a list of tags I personally created to make it easier to template mobs that are similar. You can add any number of tags including duplicates.
  - "TINY" +3Force, +2Weight, +5Physical Defence, 1.1xSpeed
  - "SMALL" +4Force, +3Weight, +7Physical Defence
  - "MEDIUM" +7Force, +5Weight, +11Physical Defence
  - "LARGE" +8Force, +6Weight, +14Physical Defence
  - "GIANT" +10Force, +8Weight, +20Physical Defence, 0.9xSpeed
  - "AETHER" -1Weight, +10Lightning Defence, -10Dark Defence, +10Holy Defence
  - "NETHER" +10Fire Defence, -10Water Defence
  - "END" -10Water Defence, +10Magic Defence
  - "MAGICAL" -10Physical Defence, +10Magic Defence,
  - "AQUATIC" +10Fire Defence, +10Water Defence, -20Lightning Defence
  - "LIVING" -10Dark Defence, +10Holy Defence
  - "UNDEAD" +10Dark Defence, -10Holy Defence
  - "SHELLED" -0.25Slash
  - "SOFT" +0.25Slash
  - "STURDY" -0.25Strike
  - "FRAGILE" +0.25Strike
  - "IMPENETRABLE" -0.25Pierce
  - "PENETRABLE" +0.25Pierce
  - "FLAMMABLE" -10Fire Defence
  - "EVASIVE" +25%Evasion
- The damage class values default at 1.0 because that is the mob's exact value, not a modifier
- Movement Speed defaults at 1.0 because it is a MULTIPLIER. i.e. setting this to 1.1 will make a mob move 10% faster. This is done because all mobs have a different movement speed, so it would be annoying to have to find the default value for all of them.
- Everything else works as an addition modifier to the mob's attributes. They are added on top of what is already given by the modifier tags.
- Crit is useless for mobs as of now as they can't crit.
- I have no clue what attack speed does for mobs
# Source Catcher
This file is a bit more technical than the other two, and requires a bit of backend knowledge to use properly. It was specifically made for pack creators to include damage sources that are not in vanilla Minecraft. There is an example value in there for MrCrayfish's gun mod that tells IDF what to do with bullet damage. Each entry should take a DamageSource object's msgId. The element values in the JSON object are conversion ratios and should total no greater than 1. Any leftover damage will be left as physical damage. So, having 0.25 for magic, 0.25 for fire, and 0 for everything else means the source will be converted to do 25% fire damage, 25% magic damage, and 50% physical damage. The armour penetration and lifesteal values should be 0 - 100. True damage is damage that ignores any defence.