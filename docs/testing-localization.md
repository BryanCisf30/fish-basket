# Test Spanish localization

Use GTA VI 1.0.2.1 with VISE. Keep a copy of the installed runtime script before replacing it.

- With `LANGUAGE = "auto"`, set the game's language to Spanish and reload Fish Basket. Check the catch prompt, basket, species and rarity, cooler, grilling, and vendor messages.
- Repeat with English and German. With a language that Fish Basket does not support, check that English is displayed.
- With the game in English, set `LANGUAGE = "es"` and check that Fish Basket uses Spanish. Change the game's weight units and check that the mod still follows them when `WEIGHT_UNIT = "auto"`.

The runtime script must stay below the 262,144-byte VISE source limit. The annotated source retains the full comments.
