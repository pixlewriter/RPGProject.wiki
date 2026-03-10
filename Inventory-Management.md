The player has an inventory, which is generated at the beginning of the game. An inventory is a list of all items available in game. When inventory is displayed, only those items which have a quantity greater than zero are displayed.
To add an item to the game
1. Go to the InventoryItem.h file
2. Add your item to the generateInventory function. You need to put in the name (string) and price (int). For example, to add a sword worth 200 gold, enter {"Sword", 200}

To add or remove an item to an inventory using manageInventory.h
The add and remove functions take as arguments the player's inventory (player->inventory) and the name of the item. To add the sword, enter addItem(player->inventory, "Sword"). The function then searches through the player's inventory, finds the sword item, and increments the counter. The remove function works the same way except that it decrements the counter.