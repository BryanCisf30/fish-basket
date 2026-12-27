# Test cooler persistence and freshness

1. Keep a rod catch in the basket and another in the cooler. Repeat with the harpoon. Try a full, carried, or unavailable cooler, then keep that same fish in the basket or retry later. If storage fails after reeling in, use A / E to choose again. If an existing cooler is elsewhere, confirm that only the explicit cooler choice brings it over with its existing stock.
2. Open the cooler on the ground and move a selected fish in each direction. With more than eight fish in the cooler, navigate to the next page and select a fish there. Run Move all with the destination partly full, then confirm the excess stays in the source and grilled fish stay in the basket.
3. Open **View cooler contents** with fish stored and compare the names, weights, and deterioration with the equivalent basket rows. Check pagination, confirm that selecting a fish leaves it in the cooler, and verify the option is greyed out when empty. Check the new labels in English, German, and Spanish.
4. Empty the cooler. Put it in a trunk, save and reload. Repeat with the empty cooler on the ground. If the original vehicle is unavailable, look for the cooler at its last saved position.
5. Compare a fish of the same age in each container. Moving it should preserve its decay percentage. Selling it should yield the same freshness adjustment at the same buyer. Check that rotten fish cannot be sold, grilled or eaten.
6. Open a save made by the original mod, one made by the earlier freshness prototype, and a save from this branch. Preserve counts, weights and cooked flags. An already-rotten prototype fish stays rotten.
7. On a copy of the save, reload with the original mod. Fish records are still readable and freshness metadata is ignored. The original mod can drop the extra metadata if it saves again, so keep a backup if you plan to alternate versions.

The packaged mod is tested with the default native menus. Verify trunk restoration and prop placement in VODKA before release, since the offline simulations cannot test streamed props or vehicle handles.

### Finding a cooler left behind

Set the empty or stocked cooler down, check its map marker nearby, travel more than 150 m away, and check the map again. On return, the cooler should still be usable at the same position. Repeat after saving and reloading. If the stored vehicle becomes unavailable, check for the marker at the cooler's last known position.

### Selling from the cooler

Bring a cooler holding several saleable fish to a buyer. Choose **Sell from cooler**, then **Sell all**. Confirm that the entire saleable lot is paid for in one transaction and that the empty cooler remains available. Repeat with **Pick fish** to confirm that it opens the individual selector. Check that **Sell common only** is disabled when there are no eligible common fish.
