# Numbers Go Up

**Numbers Go Up** is a turn-based market strategy game about investing through volatility. Compete against AI traders or friends in local pass-and-play, buy and sell assets across four risk tiers, and use cards to change your fortunes or disrupt your opponents.

## How to play

1. Open the game and select **Select Game Mode**.
2. Choose a mode:
   - **Bull & Bear $100K:** Start with $1,000 and receive a monthly allowance. Reach $100,000 net worth to win, or finish with the highest net worth after 24 turns.
   - **Business Rivals:** Start with $100,000, but pay escalating operating expenses each turn. Be the last player with positive net worth.
3. Choose **Solo vs. AI** or **Pass & Play**, set 2–8 players, enter names and choose AI traders where applicable, then start the game.
4. On your turn, review your cards and play any useful ones. Cards can give or cost cash, change income, grant investments, or affect other players. Some cards have passive effects while held.
5. At the trading desk, buy or sell whole shares of Treasury Bonds, an Index fund, a Large Corporation, or Crypto. Higher-risk assets can move more sharply. Unspent cash carries over.
6. Finish your turn when you’re done trading. Once everyone has acted, four market decks determine how asset prices change. Check the market results and your net worth before the next turn.

On later turns, review the turn recap before the card and trading phases. In Pass & Play, hand the device to the next player when prompted.

**Sick Day** prevents trading and the base allowance in the player's next month, but other card effects still apply. **An Offering To The Great Nepobaby** sacrifices any positive number of owned shares: a coin flip raises that stock or lowers every other stock by 1% per share, with prices floored at $0.01.

**A Day Off** is played immediately when drawn. It skips the current turn, or the next turn if drawn after the player has finished, and blocks direct card effects until the start of the following turn. Allowances, recurring accruals and shared market prices still apply.

**Incognito Mode** lasts for the current month. At each remaining opponent's turn, pass the device to the incognito player for private trading, then pass it back. Trade details are omitted from public records; balances remain visible. Profits from private sales and gains on privately purchased shares are excluded from taxes, including after the card expires. Ordinary sales use public shares first; private sales use private shares first. Brokerage fees and deferred trades still apply.

**Shorting** defers purchases until the next turn. Sale proceeds first repay outstanding Shorting purchases in order, and any remainder becomes cash. With **Longing**, sale proceeds are delayed and repay purchases when they arrive. Any remaining purchase balance is settled with cash and whole shares, then becomes debt.

## Run locally

Serve the project directory with a local web server, for example:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Card artwork is stored locally in [`assets/images/`](assets/images/). The game loads its styling, fonts, and audio library from external CDNs, so those features require an internet connection.

To run the card regression checks, open [http://localhost:8000/tests/card-regressions.html](http://localhost:8000/tests/card-regressions.html).
