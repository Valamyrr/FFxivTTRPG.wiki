# Create and fill a character sheet

1. In the actors tab, click on `Create Actor`.

![](https://www.pixenli.com/image/rWqoDBoH)

2. Write your character's name on the popup window and click on its confirm button.

3. Make sure the left sidebar is visible as below. Otherwise, click on the arrow to display it.

![](https://www.pixenli.com/image/h7BbcaU3)

4. To change your character's image, click on it (by  default, it is a hooded character image provided by Foundry). It will prompt a window with your server's files to choose from for a new image.

5. By default, you have 0 health point and no health max. You can edit your health points directly through inputs inside your health bar.

6. To add or remove mana points, you have to use respectively right or left click on your mana bar.

# Add Abilities & Traits

1. In the items tab, click on Create Item and choose the ability type you want. (You can choose from the compendium if you have one)

![](https://www.pixenli.com/image/00FCSd4J)

2. Drag & drop your ability onto your character sheet. There are four categories. Limit break can be found in "Traits & Other effects".

3. You can fill an ability's properties by clicking on its image. [Foundry has a dice tutorials for formulas](https://foundryvtt.com/article/dice/).

# Attributes

1. Head to your character's info: ![](https://github.com/Valamyrr/FFxivTTRPG/blob/master/assets/hud/character.png)

2. Each meteor is an input field to edit your primary attributes.

3. Clicking on a primary attribute name rolls 1d20 and adds any modifier to this attribute (titles, traits and others).

# Inventory

1. Head to your character's inventory: ![](https://github.com/Valamyrr/FFxivTTRPG/blob/master/assets/hud/inventory.png)

2. Any type defined in the inventory [config](https://github.com/Valamyrr/FFxivTTRPG/blob/master/module/helpers/config.mjs#L129) is displayed in the 27 cells. They can be moved and switched. Position is persistent.

3. Currencies are displayed until you set its value to a negative value.

4. Augments often grant abilities or grant a base effect. To link an ability, you first have to find its ID. There are multiple ways to do so. The easiest one is to open your web console (F12) and type the command `game.items.getName("Aetherwall")._id ` (using the right Ability name).

# Minions & Pets

1. To show Pets on a character sheet, the corresponding setting (last tab on the sheet) must be set to True. Then, a Pet Actor can be dropped on a Character Sheet and it will be shown as a block.

# Character Settings

1. Head to your character's settings : ![](https://github.com/Valamyrr/FFxivTTRPG/blob/master/assets/hud/configuration.png)

2. There, you can change your character's name, level and class (among those [defined in the config](https://github.com/Valamyrr/FFxivTTRPG/blob/master/module/helpers/config.mjs#L102)).