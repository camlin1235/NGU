# Numbers Go Up

**Numbers Go Up: Stalk Syndicate** is an experimental single-player expansion of Business Rivals. Survive Stalk Marketeer's goons across six encounters, using the market, permanent volatility upgrades, and effect cards to gain the lead.

## How to play

1. Open the game and select **Begin Campaign**.
2. Enter your trader name. You begin with $1,000 cash and receive $100 turn income. Only card effects can change that base income.
3. There are no player card draws or hands. Buy passive cards directly from the campaign shop and equip them in five persistent slots.
4. Passives remain equipped between turns and can provide income, influence market draws, or affect prices. Each card has a fixed rarity and price. Sell equipped passives in the shop for half their purchase price or scrap them during play to open slots; Heavy passives cannot be sold or scrapped.
5. Rivals exist only to sabotage the player. They do not draw ordinary cards, collect income, or invest. Each turn, the rival plays an enemy attack that can halt trading, drain income, seize positions, cap next-turn purchases, suppress gains, or squeeze shares, followed by a market-manipulation card.
6. Clear five rival antes, choosing one permanent **+15% volatility modifier** after each win. Modifiers amplify both positive and negative market movement for that risk tier.
7. At the closing bell after every stock-card draw, all player shares are automatically sold at the resulting prices. Build a fresh allocation at the next turn; carried cash is the capital available to respec.
8. On your turn, review your passive loadout, invest in whole shares across four risk tiers, then finish the turn to resolve the shared four-deck market.
9. Ante scoring happens after that turn's automatic liquidation, so market gains, fees, taxes, and deferred trades are reflected in the final net worth.
10. Visit the campaign shop before Ante 1 and after each cleared ante. Exactly three passives are offered; spend cash to equip them directly into open slots.
11. Refresh the shop for $100 initially. Every paid refresh permanently raises the next refresh price by another $100 for the rest of the campaign.
12. Carry your passive loadout and volatility upgrades through the campaign. After Ante 5, face **Stalk Marketeer** in the five-turn final boss ante.

The only player-facing game version in this branch is the single-player campaign.

Each market deck starts with 13 cards, Ace through King: clubs for Treasury Bonds, hearts for Index, spades for Large Corporation, and diamonds for Crypto. Ace gives the largest negative base move, seven is neutral, and King gives the largest positive move. Banker rank modifiers shift the effective rank within Ace to King. Decks are drawn without replacement; an empty deck is reshuffled when its next card is needed, and all four decks are reshuffled between antes.

Each shop visit also offers three fixed market cards. Refreshing passives never changes these offers. Purchasing a card inserts an extra copy into its matching suit's remaining deck and keeps it through future reshuffles and antes. If a rank is pruned, all copies of that rank are excluded until the ante ends.

Shop offers are selected without duplicate cards, weighted by available rarity: Common 55, Uncommon 30, Rare 12, Legendary 3. Once a tier has no remaining candidates, its weight is removed for that shop roll. Common income cards are cheaper, while legendary effects are powerful and uncommon to find.

**Crypto Compound** increases turn-start income by 2% per Crypto share held at the previous market draw, up to 100%; multiple income multipliers apply in slot order after flat income. **Market Mulligan** has a 60% chance to discard and replace the first draw from one random deck each turn. **Ace Filter** discards and replaces the first Ace seen in each deck per market turn. Replacements can themselves be the same rank after a reshuffle, and a discarded draw is consumed even during Market Crash. **Lucky Seven** adds 2% to the other three assets for each final drawn 7, stacking across draws and copies before closing-bell liquidation.

Each offer also independently rolls a finish: Holographic (20%, 1.25x effect), Shiny (12%, 1.5x), Galactic (3%, 2x), Heavy (7%, cannot be scrapped), or Cardboard (8%, half effect). The remaining 50% have no finish. Finishes scale income, percentage bonuses, and discard chances; chances are capped at 100%. Heavy passives permanently occupy their slot for the campaign.

**Sick Day** prevents trading and the base allowance in the player's next month, but other card effects still apply. **An Offering To The Great Nepobaby** sacrifices any positive number of owned shares: a coin flip raises that stock or lowers every other stock by 1% per share, with prices floored at $0.01.

The Bank can still apply **Shorting** or **Longing** events. Shorting defers purchases until the next turn, caps deferred buying at 25% of current net worth, and carries a 2% financing fee. Longing delays sale proceeds until the next turn.

**Trading Halt** is a rare rival attack that prevents trading on the next turn. After it is played, rivals cannot use it again for three turns, even across ante changes.

**Bad Press** removes only the next turn's $100 base allowance; passive income and future allowances remain intact.

## Run locally

Serve the project directory with a local web server, for example:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Card artwork is stored locally in [`assets/images/`](assets/images/). The game loads its styling, fonts, and audio library from external CDNs, so those features require an internet connection.

To run the card regression checks, open [http://localhost:8000/tests/card-regressions.html](http://localhost:8000/tests/card-regressions.html).
