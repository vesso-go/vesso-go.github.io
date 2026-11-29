# VESSO GO Garage — website

**Live:** https://vesso-go.github.io · **Shop:** [VESSOGO on Etsy](https://www.etsy.com/shop/VESSOGO)

Glue-free 3D print model kits, laser & CNC vehicle files and maker bundles, designed and test-built in our garage.
This repository is the shop's website: a static site served by GitHub Pages, no build step.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site |
| `products.json` | Catalogue: Etsy listing id, price, image, category, badge |
| `posts.json` | News posts, newest first |
| `VESSO_GO_Free_Sample_30_Designs.zip` | Free 30-design sample pack |
| `*.webp`, `og-cover.jpg` | Site images |
| `robots.txt`, `sitemap.xml`, `404.html` | Search engines and error page |

## Winter Loot Hunt

`loot.json` drives the `#hunt` section: 8 tiers, clues and SHA-256 hashes of the discount codes (hidden codes never appear in the page source). To change a code, create it in Etsy and replace the tier's `hash` with the SHA-256 of the UPPERCASE code. `loot-hunt-pin.jpg` is the Pinterest image.

## Updating the site

Edit `products.json` or `posts.json` on GitHub and commit; the site updates in a minute or two.

---

**Türkçe:** VESSO GO Garage'ın web sitesi. Ürünler Etsy'de satılıyor; site yalnızca vitrin. Ürün ya da haber eklemek için
`products.json` veya `posts.json` dosyasını düzenlemen yeterli.

© VESSO GO Garage. Designs and images are not licensed for reuse.
