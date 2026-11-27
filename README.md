# Asphocart

An e-commerce online shop: clothes, books, perfume, attar, art & craft and gadgets. One static page (`index.html`), no build step.

## How it works
- Products live inside `index.html`: the `P` list (all products) and the `PF` list (perfumes with sizes and photos).
- Prices are in Bangladeshi taka (৳).
- The cart sends the order to WhatsApp (`wa.me/8801568186521`). Search `wa.me` in `index.html` to change the number.
- Spray counts per size use `SPR` (15 sprays per ml). Change that number to adjust them.
- Optional: put a short video named `hero.mp4` next to `index.html` and it plays behind the home banner.

## Add a product
Add a line to the `P` list, for example:
`{id:9,k:"Books",n:"Book name",d:"Short description",p:500,c:"#E4E1D8"}`
`k` is the category: Clothes, Books, Perfume, Attar or Gadgets.

## Deploy
Upload this folder to Netlify (Drop, or connect this repo for automatic deploys on every commit).
