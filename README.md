# Home Game: Learn Poker & Settle Up

**Problem:** New players don't know how poker works, and after a home game nobody agrees on who owes whom. Working out payments between up to 10 people by hand is slow, and it's easy to make mistakes.

**Solution:** A one-page website with four tabs:

- **Learn to play:** how Texas Hold'em works, what happens in one hand, the moves you can make, hand rankings with card pictures, beginner tips and a glossary.
- **Practice:** an 8-question "which hand wins?" quiz with explanations.
- **Settle up:** enter up to 10 players and whether each one won or lost, and how much. The site checks that winnings and losses balance, then shows the fewest payments needed to settle (for example, "Ben pays Ana $45.00"). You can copy the result to a group chat.
- **Past games:** saved games and all-time standings for each player.

Everything is saved in the browser on the device you use, so a refresh doesn't lose a game in progress.

Live site: https://bmis-problem.eesanders206.workers.dev/

Built as a single `public/index.html` with no frameworks. `wrangler.jsonc` tells Cloudflare to serve the `public` folder; the site deploys from the `main` branch.
