# Pokémon Set Tracker

**Download one file, open it, start tracking.** No installs, no accounts, no code.

> Unofficial fan project. Not affiliated with or endorsed by Nintendo, The Pokémon Company, TCGplayer, or any service named below. Pokémon and card names are trademarks of their owners.

## Get started

1. **[Download pokemon-set-tracker.html](https://github.com/Prisonmike1108/pokemon-set-tracker/releases/latest/download/pokemon-set-tracker.html)**
2. **Double-click it.** It opens in your web browser. I tested it in Chrome-style browsers (Chrome, Edge); others should work but I haven't tried them.
3. **Tick off cards.** Open the **Sets** tab, pick a set (Base Set, Jungle and Fossil are ready; press **+ Add set** for any other), and check the cards you own. Each card you check is added to your **Portfolio** (Near Mint, quantity 1) and removed again if you uncheck it. Edit an entry there to set its condition, quantity and what you paid.

Prefer not to download anything? **[Open it online](https://prisonmike1108.github.io/pokemon-set-tracker/)** and start right away. Your collection is saved in your browser for that web address, so it is separate from a downloaded copy; use Export and Import to move between them.

Keep the file somewhere you'll find it, such as your Desktop. Your collection is saved inside your browser on that computer, so use the same browser each time, and press **Export** now and then to save a backup file. **Import** puts it back, or moves it to another computer.

## What you get

- **Home page:** the app opens on a Pokémon Center-style front page with a row of Poké Balls that light up as your collection grows, progress for each set, your Portfolio value and 30-day change, and quick actions.
- **Wishlist page:** search every set by Pokémon name, card number or set name (or a mix, like "gengar fossil"), press Add to wishlist, and the card is kept on your list with its picture. "Got it" moves a card into your collection and Portfolio. Search results and your list show TCGplayer market prices: a built-in snapshot (dated) for every card, and live Near Mint prices when you add a JustTCG key and press Refresh. Make as many wishlists as you like (tabs across the top), pick which one a card goes into when you add it, and switch the layout between List, Grid and Large grid.
- **Star celebration:** adding a card to a wishlist sets off a screen full of yellow stars that pile up at the bottom. Press Clean up stars and a cartoon pickup crew, a driver and his dog, rolls across to sweep them away. (Skipped if your system asks for reduced motion.)
- **Set checklists:** every card with its picture, rarity, a search box and filters, plus a wishlist and a separate "1st Edition" toggle.
- **Price graphs:** with a JustTCG key, click any card to see its price history over 7 days, 30 days, 90 days or a year, by condition, with the low, average, high and swing. Each card uses one lookup, then its graph is saved for about 20 hours. Not available for the Chinese sets.
- **Collection cost by condition:** the Home page adds up the cards you have, the cards you still need, or full sets, at each condition from Near Mint to Damaged. It uses real JustTCG prices where the app has them and estimates for the rest, and tells you how many are estimated.
- **Collection filters:** search your sets on Home, filter them by progress or era, and sort by completion, cards, value, age or name.
- **Breakdowns:** click a number on Sets, Home or Portfolio to see what makes it up: have and missing cards, value, cost to finish, price changes and more. Keep clicking to go from a set to a rarity to a single card.
- **Add cards from a file:** Import can also add a prepared card list (a JSON file marked `merge`) to what you already have, with condition, printing and quantity. Entries you edited are kept, and importing the same file twice changes nothing. Restoring a normal backup still replaces your collection.
- **Chinese Gem Pack sets:** Gem Pack Vols. 1 to 7 (Simplified Chinese) are in the **+ Add set** list under "Chinese (Simplified)", with full checklists and card pictures. TCGplayer doesn't sell these, so there is no price feed for them; set your own price on a card in the Portfolio to track its value.
- **Unlimited by default:** prices and logging assume the Unlimited printing, with 1st Edition as its own choice. For Jungle, Fossil, Team Rocket, Gym and Neo, where TCGplayer only has 1st Edition pictures, the app shows Unlimited scans instead.
- **Portfolio:** total value, profit and loss, top gainers and losers, and a chart over time.
- **Buy links:** each card links to the live TCGplayer listings for the condition and printing you pick, so you can compare sellers and shipping there.
- **Prepare to sell:** add the cards you want to sell (from your Portfolio, or search any card), choose the printing, condition and quantity, and get a suggested list price, what you'd keep after TCGplayer's seller fees, and a link to the live listings for that condition. Pick a pricing style (fast sale, fair price, or patient), then copy the list or download it as a CSV. A web page can't read TCGplayer's live listings, so the suggestion comes from the market price and lowest listing price; check the live listings link before you list. The fee rates are editable under the gear button (the defaults are TCGplayer's standard rates when checked: [see their fees page](https://help.tcgplayer.com/hc/en-us/articles/201357836-Fees)).
- **Dashboard layout and themes:** a title banner with tabs across the top (Home, Sets, Portfolio, Wishlist, Prepare to sell). Home shows summary tiles, your collection and your Portfolio. A slim rail on the left holds Theme and Settings (on a phone they sit at the bottom). Theme picks Light, Dark or Auto and one of eight color themes (Classic, Fire, Water, Grass, Electric, Psychic, Fairy, Dark).

## Getting fresh prices (optional)

Out of the box prices come from a free feed that updates rarely and has nothing for the newest sets. To get fresh TCGplayer prices, including a real price for each condition:

1. Create a free account at [justtcg.com](https://justtcg.com) and choose the **Free** plan (100 lookups a day).
2. Copy your API key from their dashboard.
3. In the tracker, click the **⚙** button, paste the key and press **Save & test**.

The key stays in your browser and is left out of your backup files. *This feature was built from JustTCG's documented interface and tested against a stand-in, not the live service, so treat it as unproven until you try your key.*

## Good to know

- It's a personal tool, tested by hand in a browser. There is no automated test suite for the page.
- The list of sets is a snapshot (its date is shown in **+ Add set**). Sets released later will arrive in a newer version of the file.
- Card pictures load from the internet, so you need to be online to see them: TCGplayer, [Scrydex](https://scrydex.com), the Pokémon TCG API, and for the older sets above, [Pokellector](https://www.pokellector.com), whose scans carry their watermark in the enlarged view. Please be considerate of their servers.
- Prices are estimates, not offers to buy or sell. A condition without a real price is valued as a percentage of Near Mint, which you can adjust under ⚙.
- Browsers can clear saved data (for example when you clear browsing data), so keep an Export backup.

## Credits

Set and card catalog snapshot from [TCGCSV](https://tcgcsv.com) (TCGplayer data). Prices from TCGplayer via TCGCSV, pokemontcg.io, or [JustTCG](https://justtcg.com). Gem Pack card lists and pictures from [PriceCharting](https://www.pricecharting.com).

## For power users (optional)

The [`extras`](extras) folder has a small Python helper that fetches daily prices for whole sets, can backfill up to a year of price history, and can keep your data in a file. You do not need it for anything above.

The app's font is [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans), Copyright 2020 The Plus Jakarta Sans Project Authors, used under the [SIL Open Font License 1.1](https://openfontlicense.org).
