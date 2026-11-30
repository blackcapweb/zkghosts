# zkGhosts: Shield the Ghosts

A timed tap game. Ghosts drift across the void: tap the good ones to shield them, and leave the corrupted red ones alone.

**Play it live:** https://blackcapeth.github.io/zkghosts/

## How to play

1. Choose a level, then press **Enter the void**:
   - **Sapling (calm):** fewer, slower ghosts;
   - **Orchard (normal):** the default;
   - **Full corruption:** many fast ghosts.
2. Tap or click ghosts to shield them. You have 25 seconds.

| Ghost | Points |
|---|---|
| Gold | 30 |
| Purple (orchard) | 15 |
| Teal (sapling) | 10 |
| Red (corrupted) | −20, and your combo resets |

3. **Combo:** each good ghost in a row raises the multiplier by one, up to x6. A good ghost scores its points times the multiplier. Tapping a red ghost sets the multiplier back to x1. Ghosts that drift off the screen cost nothing.
4. At the end you get your final score and a rank:

| Score | Rank |
|---|---|
| under 150 | Exposed |
| 150–349 | Half-Shielded |
| 350–599 | Ghostlisted |
| 600 and more | Fully Shielded |

The game also shows your best score on this device, kept in your browser only. Press **Go again** to play another round.

## Run it locally

The game is one file, `index.html`, with no build step and no dependencies. Open it in a browser.

## Note

Unofficial fan game, not affiliated with the zkGhosts team.

## License

[MIT](LICENSE)
