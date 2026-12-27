# Test menu selection

These checks use the native menus with the default `MENU_INFO_BOX = false`. Test with both a controller and a keyboard.

1. Hold the placement shortcut and release both buttons. Select the buyer, permanent grill and temporary grill in separate attempts. Use a valid location for the permanent grill so the spacing rule does not reject it.
2. Open the basket, choose to eat, and select Cancel. Confirm the fish count and health stay the same. Open the same list again and deliberately choose a fish.
3. At a cooler placed on the ground, select the transfer option and confirm that Jason leaves the cooler on the ground.
4. At a buyer, move the highlight to a source and confirm that the selected source opens. Check that **Sell all** sells the eligible lot at once, including when carrying a cooler. **Pick fish** should open the individual selector. A disabled **Sell common only** row should leave the current menu open. Cancel and verify that control returns.
5. Repeat with quick directional and confirmation presses, then leave a list untouched for 20 seconds and verify that it closes.

The script tracks list navigation because the bundled list helper cannot read the game's highlighted row. It waits for directional input to settle before it confirms an action. Closing the list releases its input before the callback runs.
