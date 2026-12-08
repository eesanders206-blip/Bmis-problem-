# Fair Split: Tip & Bill Splitter

**Problem:** After a group meal, friends argue over who owes what. Splitting the bill evenly is unfair to people who ordered less, and working out tax and tip per person by hand is slow and error-prone.

**Solution:** A one-page website where you:

1. Add everyone at the table.
2. Add each item from the receipt and tap who had it (shared dishes are split between the people who shared them).
3. Enter the tax and pick a tip.

It then shows what each person pays. Tax and tip are divided in proportion to what each person ordered, and every share adds up exactly to the table total, to the cent. You can copy a summary to paste into a group chat. The bill is saved in your browser, so a refresh doesn't lose it.

Live site: https://bmis-problem.eesanders206.workers.dev/

Built as a single `index.html` with no frameworks; deployed on Cloudflare from the `main` branch.
