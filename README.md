# Numbers Go Up

**Numbers Go Up: Stalk Syndicate** is an experimental single-player expansion of Business Rivals. Out-invest Stalk Marketeer's goons across six encounters, using the market, permanent volatility upgrades, and effect cards to gain the lead.

## How to play

1. Open the game and select **Begin Campaign**.
2. Enter your trader name. You begin with $1,000 cash and receive $100 turn income. Only card effects can change that base income.
3. Draw a fixed five-card hand every turn. The starter deck contains modest cash, defense, income, and market-control cards instead of high-value engines. Played and unplayed cards cycle into a discard pile, which reshuffles when your persistent deck runs out.
4. You may play or discard at most three cards during a turn. **Let's Go!!!** consumes an action when played, then unlocks unlimited card plays and discards for the remainder of that turn.
5. Rivals play an attack card, resolve their own strategy cards, then invest 85% of available cash using their persona allocation. After buying, they play a market-manipulation card to pump a preferred holding, dump your largest position, or rotate into weak momentum.
6. Clear five rival antes, choosing one permanent **+15% volatility modifier** after each win. Modifiers amplify both positive and negative market movement for that risk tier.
7. After choosing an ante reward, all remaining player shares are automatically sold at current prices. The shop then shows the exact target net worth for the next ante.
8. On your turn, play effect cards from your hand, trade whole shares across four risk tiers, then finish the turn to resolve the shared four-deck market.
9. After the stock cards resolve, rebalance your portfolio at the new prices and sell holdings before ante scoring.
10. Visit the campaign shop before Ante 1 and after each cleared ante. Exactly three cards are offered; spend cash to add them permanently to your draw deck.
11. Refresh the shop for $100 initially. Every paid refresh permanently raises the next refresh price by another $100 for the rest of the campaign.
12. Carry your deck and volatility upgrades through the campaign. After Ante 5, face **Stalk Marketeer** in the five-turn final boss ante.

The only player-facing game version in this branch is the single-player campaign.

Shop cards include **Volatility Wrench** (a chosen +10% permanent modifier), **Liquid Capital** (a cash injection), **Portfolio Rebate** (cash based on stock holdings), **Syndicate Dividend** (+$450 monthly income while held), **Money Tree** (held income plus one wager per turn), **Market Deck Pruner** (one random removal per stock deck), **Downside Deck Pruner** (one random negative-card removal per stock deck), and **Let's Go!!!** (unlimited card actions for one turn). Deck removals last for the current ante and reset when the next rival begins.

**Sick Day** prevents trading and the base allowance in the player's next month, but other card effects still apply. **An Offering To The Great Nepobaby** sacrifices any positive number of owned shares: a coin flip raises that stock or lowers every other stock by 1% per share, with prices floored at $0.01.

**A Day Off** is played immediately when drawn. It skips the current turn, or the next turn if drawn after the player has finished, and blocks direct card effects until the start of the following turn. Allowances, recurring accruals and shared market prices still apply.

**Incognito Mode** lasts for the current month. At each remaining opponent's turn, pass the device to the incognito player for private trading, then pass it back. Trade details are omitted from public records; balances remain visible. Profits from private sales and gains on privately purchased shares are excluded from taxes, including after the card expires. Ordinary sales use public shares first; private sales use private shares first. Brokerage fees and deferred trades still apply.

**Shorting** defers purchases until the next turn. In the campaign, deferred buying is capped at 25% of current net worth and carries a 2% financing fee, so immediate same-price buy/sell cannot create free leverage. Sale proceeds first repay outstanding Shorting purchases in order, and any remainder becomes cash. With **Longing**, sale proceeds are delayed and repay purchases when they arrive. Any remaining purchase balance is settled with cash and whole shares, then becomes debt.

## Run locally

Serve the project directory with a local web server, for example:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Card artwork is stored locally in [`assets/images/`](assets/images/). The game loads its styling, fonts, and audio library from external CDNs, so those features require an internet connection.

To run the card regression checks, open [http://localhost:8000/tests/card-regressions.html](http://localhost:8000/tests/card-regressions.html).
