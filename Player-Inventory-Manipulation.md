Manipulating the player's inventory as nbt is now possible thanks to block loot tables and the `/drop` command!  
The steps are as follows:
1. Call `ensconcer:inventory/start_editing` as the player

   This will copy the player's inventory to a temporary location in the shared jukebox, and copy the hotbar slots into the shared shulker box. You can then edit slots 0-8 as if these were the player's hotbar.

2. Call `ensconcer:inventory/step/hotbar_to_inventory` as the player

   This will save the modified hotbar slots to the player, and copy the inventory slots into the shared shulker box. You can then edit every slot in the shared shulker box as if they were the player's inventory slots, except that the slot numbers are 0-27 instead of 9-36

3. Call `ensconcer:inventory/step/inventory_to_armor` as the player

   This will save the modified inventory slots to the player, and copy the armor slots into the shared shulker box. You can then edit slots 0-3 as if they were the player's armor slots, in the order: feet, leggings, chest, head

4. Call `ensconcer:inventory/step/armor_to_offhand` as the player

   This will save the modified armor slots to the player, and copy the offhand slot into the shared shulker box. You can then edit slot 0 as if it was the player's offhand slot

5. Call `ensconcer:inventory/finish_editing` as the player

   This will save the modified offhand slot to the player

> **Note**: This process uses global state, and so you must complete an entire iteration of this before starting another one. An easy way to do this is to put all these calls in one function with the steps inbetween, and calling that function.