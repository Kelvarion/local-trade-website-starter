# Local trade website starter

A one-page, mobile-first website template for a local trade business: plumber, electrician, HVAC, roofer, painter and similar. Plain HTML and CSS. No build step, no JavaScript, no frameworks, no web fonts, and no requests to outside servers.

| Phone | Desktop |
|---|---|
| ![Phone view](screenshots/mobile.jpg) | ![Desktop view](screenshots/desktop.jpg) |

Everything in it is a fictional sample ("Sample Plumbing Co.", a `(555)` number, `example.com`). Replace it with your own details.

## What's in it

- Tap-to-call button in the header, a sticky call bar on phones, and a phone link in the footer
- Services, trust badges (placeholders), service-area towns, hours and a FAQ (native `<details>`, so it works without JavaScript)
- `LocalBusiness` structured data as JSON-LD (the `Plumber` type here; change it to yours)
- An "Email for a quote" button that opens the visitor's own email app (no form backend)
- Checked in headless Chrome at 320, 390 and 1280 px wide: no sideways scrolling and no console errors

## Customize it in about 5 minutes

1. Open `index.html` in any text editor. Search for `Sample Plumbing Co.`, `555`, `example.com`, `Anytown`, `123 Example Street`, `ST`, `00000`, `Springfield Heights`, `Lakeview` and `North Ridge`, and replace each with your own details. Also search for `sample` (any capitals): the sample sentences in the intro, hours and FAQ and the "Fictional sample business" line in the footer must be rewritten or deleted. Comments that begin `REPLACE` mark the spots that matter most.
2. Update the JSON-LD block in the `<head>` to match what the page says: name, phone, address, towns served, hours. Keep it identical to your Google Business Profile. Our free generator writes the block from a form: https://kelvarionworks.com/tools/local-business-json-ld-generator/?utm_source=github
3. Edit the badges. Keep only the ones that are true for you, and put your real license number where it says `[your number]`. Do not add star ratings or review counts unless they are real and shown on the page.
4. Change the colors at the top of `styles.css` (the `:root` block).
5. Add your own photos if you like. Keep them small (under 200 KB each) and give each one `width`, `height` and `alt`.
6. Open `index.html` on your phone, then tap every number and button.
7. Last check: search the file again for `sample`, `00000`, `[your` and `555` (use your real number, not a `555` one). Nothing from the starter should be left. The `REPLACE` comments can stay or go.

## Free hosting

**Cloudflare Pages:** create a project, choose "Upload assets" (or connect this repo), and upload the folder. Leave the build command empty and set the output directory to `/`. Then add your domain under Custom domains.

**GitHub Pages:** copy or fork this repo, then go to Settings, Pages, and publish from the `main` branch root.

When you point your domain at the new host, change only the website records (the `www` CNAME and the plain-name A record). Leave your MX and TXT records alone, because those carry your email. Write them down before you start and check your email after.

## Notes

- This is a starting point, not a guarantee of calls or search rankings.
- Checked in a browser. Read it before you publish it, as you would any template.

## Want it done for you?

Rather have us customize, polish and launch a finished site for your business? See the live demos and the $0-upfront, $299 one-time offer at <https://kelvarionworks.com/studio/estimate/?utm_source=github>. You approve the finished site before you pay, and there is a 30-day full refund. How the $299 site works, including who owns the domain: <https://kelvarionworks.com/studio/how-it-works/?utm_source=github>.

Using WordPress? The free Lite plugins are GPLv2 or later and are described at <https://kelvarionworks.com/plugins/?utm_source=github>: [LocalPro Schema and Click-to-Call Bar](https://github.com/Kelvarion/kelvarion-localpro-schema-callbar-lite), [Contractor Quote Block](https://github.com/Kelvarion/kelvarion-contractor-quote-block-lite) and [Before/After Proof Block](https://github.com/Kelvarion/kelvarion-before-after-proof-block-lite).

## License

MIT. See [LICENSE](LICENSE). Use it for your own business or for clients.
