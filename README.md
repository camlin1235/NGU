# Numbers Go Up

**Numbers Go Up: Stalk Syndicate** is an experimental single-player expansion of Business Rivals. Survive Stalk Marketeer's goons across six encounters, using the market, permanent volatility upgrades, and effect cards to gain the lead.

## How to play

1. Open the game and select **Begin Campaign**.
2. Enter your trader name. You begin with $1,000 cash and receive $100 turn income. Only card effects can change that base income.
3. There are no player card draws or hands. Buy passive cards directly from the campaign shop and equip them in five persistent slots.
4. Passives remain equipped between turns and pay at the start of each turn. Their income modifier is rolled when purchased: Common and Uncommon add flat income; Rare and Legendary multiply the passive's base income. Scrap equipped passives to open slots.
5. Rivals exist only to sabotage the player. They do not draw ordinary cards, collect income, or invest. Each turn, the rival plays an enemy attack that can halt trading, drain income, seize positions, cap next-turn purchases, suppress gains, or squeeze shares, followed by a market-manipulation card.
6. Clear five rival antes, choosing one permanent **+15% volatility modifier** after each win. Modifiers amplify both positive and negative market movement for that risk tier.
7. At the closing bell after every stock-card draw, all player shares are automatically sold at the resulting prices. Build a fresh allocation at the next turn; carried cash is the capital available to respec.
8. On your turn, review your passive loadout, invest in whole shares across four risk tiers, then finish the turn to resolve the shared four-deck market.
9. Ante scoring happens after that turn's automatic liquidation, so market gains, fees, taxes, and deferred trades are reflected in the final net worth.
10. Visit the campaign shop before Ante 1 and after each cleared ante. Exactly three passives are offered; spend cash to equip them directly into open slots.
11. Refresh the shop for $100 initially. Every paid refresh permanently raises the next refresh price by another $100 for the rest of the campaign.
12. Carry your passive loadout and volatility upgrades through the campaign. After Ante 5, face **Stalk Marketeer** in the five-turn final boss ante.

The only player-facing game version in this branch is the single-player campaign.

Passive shops include income-producing cards such as **Clip Coupons**, **Rental Unit**, **Dividend ETF**, **Syndicate Dividend**, **Royalty Stream**, and **Vending Empire**. Modifier rarity changes the card's income and can make it substantially more powerful.

**Sick Day** prevents trading and the base allowance in the player's next month, but other card effects still apply. **An Offering To The Great Nepobaby** sacrifices any positive number of owned shares: a coin flip raises that stock or lowers every other stock by 1% per share, with prices floored at $0.01.

The Bank can still apply **Shorting** or **Longing** events. Shorting defers purchases until the next turn, caps deferred buying at 25% of current net worth, and carries a 2% financing fee. Longing delays sale proceeds until the next turn.

## Run locally

Serve the project directory with a local web server, for example:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Card artwork is stored locally in [`assets/images/`](assets/images/). The game loads its styling, fonts, and audio library from external CDNs, so those features require an internet connection.

To run the card regression checks, open [http://localhost:8000/tests/card-regressions.html](http://localhost:8000/tests/card-regressions.html).
