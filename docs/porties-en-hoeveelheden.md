> Uitgebreide achtergrond bij [CLAUDE.md](../CLAUDE.md). Lees dit voordat je aan dit onderdeel werkt.

# Portions

Two different numbers, and mixing them up is the bug this model exists to prevent:

- **What the recipe is written for** — `rcPorties(rc)`: `S.rcServings[rc.id]` if the user corrected it, otherwise `rc.servings`, otherwise 2. Editable from the recipe detail; `setRcPorties` writes it.
- **How many people are eating this slot** — `slotPorties(day,rowId)`: `rc.porties` stored on the slot itself if set, otherwise `slotEters(day,rowId)` — 3 for dinner, 1 for an `apart:true` row or Shelley's own row on a separate-eating day, otherwise household minus one. `setSlotPorties` writes it onto the slot, so the same recipe can be cooked for two on Tuesday and six on Saturday.

`scaleAmt(amt, van, naar)` parses the amount with `parseAmt`, multiplies by `naar/van` and re-renders it with `fmtAmt`; it returns the string untouched when there is no number at all (`n.s.`, `handje`). See Hoeveelheden below. The old fixed `HH = 3` is gone — `basisPorties()` is simply `eters().length` (`S.cfg.huishouden` had no UI and would have silently beaten the visible chips, so it is no longer read). The shopping list and recipe detail both scale through this pair, never through a constant.

# Hoeveelheden

Eén parser, drie functies, en alles wat met hoeveelheden rekent gaat erdoorheen:

- **`parseAmt(a)`** → `{n, eh, ruw, smaak}`. Splitst "300 g", "½ el", "1½ blikje", "2" en "n.s." in een getal en een eenheid. **`½ ¼ ¾ ⅓ ⅔ ⅛` tellen als getal** — 47 ingrediënten in de kast staan zo genoteerd en die schaalden vroeger niet mee, want de oude regex zocht naar een cijfer. `EENHEID_ALIAS` maakt van `gram`/`gr` één `g`, zodat het optelt. `smaak` markeert "n.s.", "snufje" en "naar smaak": daar valt niets aan te rekenen.
- **`fmtAmt(n, eh)`** → tekst. `g` en `ml` rond je op hele getallen af (geen 487½ g), andere maten op één decimaal, en **alles zonder maat naar boven op een heel getal** — anderhalf ei bestaat niet in de winkel.
- **`fmtGetal(n)`** schrijft 0,5 als `½`, net zoals de recepten dat doen.

`boodschappen()` **telt op per eenheid** in `it.delen`. Daarvoor werden losse tekstjes naast elkaar gezet ("70g + 40g + 120g + 60g") en verdwenen twee gelijke hoeveelheden zelfs helemaal, doordat er op de tekst werd ontdubbeld. Wat geen getal heeft (`handje`) blijft los in `it.los` staan; `it.amount` is de regel die je ziet.
