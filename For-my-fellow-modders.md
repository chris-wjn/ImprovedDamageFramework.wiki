# Adding IDF to your dev environment
use cursemaven and go search for my project on curseforge

# Creating an Icon for your attribute
You can add icons for your mod's custom attributes by creating a new font (look at the wiki for how to do this) and then making a localization entry called "idf.icon.[ENTER ATTRIBUTE DESCRIPTION ID HERE]" that points to the unicode for that location in your font bitmap. IDF's icons are done in 16x16.

One thing to note, and I'm sorry this is the case - up until late in development, force was called weight, weight was called defence, and the defence attributes were called resistance. I later changed this for clarity, but many variables meant to represent force around my code are named weight, wgt, wt, or something like that. Sorry if it's confusing.
# Creating Weapons and Armour with IDF
I have created subclasses of SwordItem, DiggerItem, ArmorItem, and my own IDFTier and IDFArmourMaterial classes for you to use to create custom equipment (I made these classes with Canadian spelling for armour, sorry to all my American friends out there).

The parameters should be pretty self-explanatory if you take a peek at my source code. To add attributes other than the main ones I've created constructor parameters for, use the bonusAttributes parameter, which allows you to put as many <Attribute,AttributeModifier> pairs as you want. Good luck!

# Integrating Damage Types
To make something in your mod use IDF damage types, use my classes IDFDamageSource, IDFEntityDamageSource, and IDFIndirectDamageSource instead of their vanilla counterparts. The isConversion field should always be left false in your case. I use it to convert vanilla sources but you will not need to worry about it.

You can also use the PreDamageMultipliersEvent, PreMitigationDamageEvent, PostMitigationDamageEvent, and LivingLifestealEvent to hook into key moments in the damage algorithm. They should come in handy.

ItemAttributeReworkEvent lets you add other modifiers to items' default modifier table if you want, the same way I do with the config system. The other events are self-explanatory.