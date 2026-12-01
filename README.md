# Fitting Room

Resizes App Store screenshots for the support team. The live site is https://fitting-room-xi.vercel.app.

Drop screenshots of any size and it:

- works out whether each one is an iPhone or an iPad screenshot from its shape (you can switch it with one click),
- fits each one into the exact vertical App Store size without stretching or cropping: **iPhone 1179 × 2556** and **iPad 2048 × 2732**,
- fills the leftover space with a blurred copy of the screenshot,
- exports PNGs without transparency, zipped into `iPhone/` and `iPad/` folders.

## How it's built

It's a single `index.html` file with no build step and no dependencies. All the processing happens in the browser, so screenshots never leave the person's computer. The activity log is saved only in each person's browser.

## Deploying

The repo is connected to Vercel. Pushing to `main` deploys to production automatically.

## Editing

- **Sizes:** edit `SPECS` near the top of the script.
- **Quotes:** edit `quotes.js`. It has one quote per line, written as `"quote"` or `["quote", "author"]`. Add new ones at the bottom.
