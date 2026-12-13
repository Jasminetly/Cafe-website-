# Cafe website

A static one-page site for a cafe (placeholder name: Haven Street Coffee). Plain HTML, CSS and JavaScript, no build step.

## Run locally

```
npx serve .
```

## Deploy to Vercel

1. Import this repository at https://vercel.com/new.
2. Leave Framework Preset as "Other". No build command or output directory is needed.
3. Deploy. Vercel serves `index.html` from the repository root.

Or from the command line: `npx vercel --prod`.

## Customise

Edit `index.html`: the menu items are in the `MENU` object, opening hours are in the `H` array, and the address and contact details are in the "Find us" section.
