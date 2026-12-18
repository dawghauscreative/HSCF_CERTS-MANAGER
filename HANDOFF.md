# HydroScience COA Badge System: Handoff

This file is the complete brief for running the HydroScience COA badge system. It is written for a Claude assistant working for HydroScience Custom Formulations, and works just as well for a person. Read it fully before making changes.

Built and maintained by Dawg Haus Creative. Current as of December 13, 2026.

## Contents

1. What the system is
2. Where everything lives
3. How it works
4. What site visitors see
5. The badge sheet
6. Reading an HSCF COA
7. Task: a new COA arrives for an existing product
8. Task: add a new product for a brand
9. Task: hide or bring back a badge
10. Embed codes for brands
11. Where brands paste the code
12. Checking that everything works
13. Changing the badge's design or code
14. Troubleshooting
15. Rules for Claude

## 1. What the system is

HydroScience brands put a "3rd Party Verified™" badge on their websites, usually on product pages under the Add to Cart button. The badge shows the HydroScience "3rd Party Verified" logo, the product's lot number, and how many quality screens it passed.

When a shopper clicks the badge, a popup opens with the product's Certificate of Analysis (COA): the quality scorecard, potency against label claim for each active ingredient, and the full COA PDF.

The point is trust: brands show customers their testing, and every badge links back to HydroScience.

## 2. Where everything lives

| Piece | Location | Who controls it |
| --- | --- | --- |
| Badge sheet (the data) | Google Sheet **"HydroScience COA Badges"** in HydroScience's Google Drive, tab `Untitled`: https://docs.google.com/spreadsheets/d/1WJVxknUTupRAIBE_zcrepPESveCscVFOG_7-DwbSQuI/edit | HydroScience (owner marketing@hydrosciencellc.com) |
| Published sheet (what badges read) | https://docs.google.com/spreadsheets/d/e/2PACX-1vR-QIcE9L1UbD7rp9zUscn5neva4zCCKZ02aHEj-kZBBPX0fcIsOJdN5YK-bT0w2rbAJHN36jL4K9yF/pub?output=csv | Created by publishing the sheet to the web as CSV |
| Badge script (the code) | GitHub repo https://github.com/dawghauscreative/HSCF_CERTS-MANAGER | Dawg Haus Creative |
| Hosted script (what websites load) | https://dawghauscreative.github.io/HSCF_CERTS-MANAGER/hs-coa-widget.min.js | Served by GitHub Pages from the repo |
| Test page | https://dawghauscreative.github.io/HSCF_CERTS-MANAGER/ | Shows a light and a dark badge from the sheet's example row |
| Live example | https://hydroscience.health/certifications/ | Uses the example row, in light and dark |
| COA PDFs | HydroScience's media library on `assets.cdn.filesafe.space` | HydroScience |

Everyday work (new lots, new products, hiding badges) only needs **edit access to the sheet**. Changing the badge's design or code needs the repo, which is in the Dawg Haus Creative GitHub account. Send code and design requests to Dawg Haus unless they have given you access.

## 3. How it works

1. A brand pastes a two-line embed code on its site. The code holds only a `badge_id` and a link to the hosted script.
2. When a visitor opens the page, the script loads the published sheet and finds the row with that `badge_id`.
3. The script draws the badge from that row's details. Clicking it opens the popup.

What this means in practice:

- **Edit the sheet row and every site showing that badge updates.** No one re-pastes code. Google caches the published sheet, so changes take up to about 5 minutes to appear.
- **Design changes pushed to the repo reach every site** within about 10 minutes.
- **If a row is missing or set to inactive, the badge doesn't appear at all.** It never shows wrong or partial information.
- The script runs in an isolated layer (Shadow DOM), so the brand's theme can't break the badge and the badge can't break their site.

## 4. What site visitors see

**The badge** comes in three styles:

- **Seal:** logo, "3rd Party Verified™", "Certificate of Analysis", and a line like "Lot A00000 · 4 of 4 screens passed". Light or dark.
- **Pill:** a small "3rd Party Verified | View CoA" button for footers, announcement bars, or next to a price. Light or dark.
- **Floating:** the pill pinned to the bottom-left or bottom-right corner of every page.

**The popup** shows:

- Brand, product, lot, certified date, and expiration date.
- The quality screens, each with a check mark and its result. A screen that didn't pass shows in orange with an X.
- Potency vs. label claim: a bar per active ingredient with its percentage, the label amount, and the tested amount. The badge calculates the percentages from the sheet. An ingredient under 100% shows in orange. When every ingredient is at or above 100%, it adds "Every active ingredient meets or exceeds its label claim."
- The full COA PDF on desktop, with an "Open PDF" button. Phones can't display a PDF inside a page, so phone visitors get a "View full certificate" button that opens it.
- A footer, "Independently tested. Verified by HydroScience™ Certifications.", where the name links to https://hydroscience.health/certifications/.

## 5. The badge sheet

One row per product. **Never rename, reorder, or delete the header row.** New products go in new rows anywhere below it.

| Column | What goes in it | Example |
| --- | --- | --- |
| `badge_id` | Unique ID used in the brand's embed code. Lowercase letters, numbers, and hyphens only. **Never change it once a brand has embedded it**, or their badge disappears | `ultisana-cogniforte` |
| `active` | `yes` shows the badge. `no` hides it on every site | `yes` |
| `brand` | Brand name | `Ultisana` |
| `product` | Product name | `Cogniforte` |
| `lot` | Lot number of the batch currently on sale | `26-0301` |
| `coa_url` | Public link to that lot's COA PDF | `https://assets.cdn.filesafe.space/…/coa.pdf` |
| `certified` | Date of certification, MM/DD/YYYY | `03/01/2026` |
| `expires` | Expiration date, MM/DD/YYYY | `03/01/2028` |
| `potency` | Each active ingredient as `name\|label claim\|tested amount`, separated by `; ` | `Vitamin C\|500 mg\|560 mg; Zinc\|15 mg\|16.2 mg` |
| `tests` | Each Quality Scorecard item as `name:result`, separated by `, `. Always fill it: if left blank, the badge falls back to six old screens marked Passed | `Purity:Passed, Potency:Passed, Heavy Metals:Passed, Microbial:Passed` |
| `notes` | Internal notes. Never shown to visitors | `Lot 26-0301 COA received 03/02/2026` |

In `potency`, the `|` separators are plain vertical bars. The backslashes in the table above are only there to display them.

Optional columns the script also reads, if someone adds them to the header row:

| Column | What it does |
| --- | --- |
| `pages` | Comma-separated image links, one per COA page. The popup then shows the pages as images, which works on phones too |
| `verifier` | Replaces "HydroScience Custom Formulations" in the popup footer |
| `verifier_url` | Replaces the footer link |

**The example row.** `example-daily-foundation` is the demo product. It uses HydroScience's sample COA, so its brand, product, and lot are placeholders ("Example Brand", "Example Product", lot A00000). The test page and https://hydroscience.health/certifications/ both use it. Don't delete it or give its `badge_id` to a real brand.

## 6. Reading an HSCF COA

HydroScience COAs follow the "HydroScience™ Certifications · Certificate of Analysis, 3rd Party Guarantee" template (updated October 2026). Map it to the sheet like this:

| COA section | Sheet column |
| --- | --- |
| 1. General Product Information: Brand Name | `brand` |
| 1. General Product Information: Product Name | `product` |
| 1. General Product Information: Lot Number | `lot` |
| 1. General Product Information: Certification Date | `certified`, written as printed |
| Quality Scorecard: Purity, Potency, Heavy Metals, Microbial | `tests`, for example `Purity:Passed, Potency:Passed, Heavy Metals:Passed, Microbial:Passed`. Use each result exactly as printed |
| 2. Ingredient Verification: Ingredient, Label Claim, Actual Result columns | `potency`, one entry per row, units kept as printed |

The current template has no expiration date, so leave `expires` blank. The popup then leaves that line out.

Sections 3 to 5 (heavy metals, microbial, and chemical analysis) aren't shown on the badge beyond the scorecard. Visitors can read them in the full PDF.

Before entering a COA, check the units in the Ingredient Verification table. The badge calculates each percentage from the two numbers only, so a unit typo (for example label `20 mcg`, actual `22 mg`) still shows the right percentage but prints the mismatched units in the popup. Send a COA with mismatched units back for correction.

## 7. Task: a new COA arrives for an existing product

The badge doesn't read the PDF. Every value it shows comes from the sheet, so **update the whole row, not just the link**. Changing only `coa_url` would show the new report next to the old lot number and potency figures.

1. Get the new COA PDF and its public link, normally from HydroScience's filesafe.space media library.
2. Read the COA using the mapping in section 6.
3. Find the product's row by `badge_id`. Replace `lot`, `coa_url`, `certified`, `expires`, `potency`, and `tests`. Leave `badge_id` alone.
4. Add a line to `notes` with the lot and the date the COA came in.
5. Wait about 5 minutes. Then open the brand's page or the test page and confirm the new lot shows.

## 8. Task: add a new product for a brand

1. Choose a `badge_id` in the form `brand-product`, for example `nativeone-beef-organs`. Make sure no other row uses it.
2. Add a row and fill every column from the product's COA, following section 7.
3. Set `active` to `yes`.
4. Send the brand the embed code from section 10 with their `badge_id` in it, plus the paste instructions from section 11.
5. Once they've installed it, check their live page shows the badge.

## 9. Task: hide or bring back a badge

- **To hide:** set `active` to `no`. The badge disappears from every site within about 5 minutes. Don't delete the row.
- **To bring it back:** set `active` to `yes`.

## 10. Embed codes for brands

In each code, replace `BADGE_ID` with the product's `badge_id`, keeping the quotes. The second line is the same for every product.

Light seal (the default):

```html
<div data-hs-coa="BADGE_ID"></div>
<script src="https://dawghauscreative.github.io/HSCF_CERTS-MANAGER/hs-coa-widget.min.js"></script>
```

Dark seal, for dark sections and footers:

```html
<div data-hs-coa="BADGE_ID" data-theme="dark"></div>
<script src="https://dawghauscreative.github.io/HSCF_CERTS-MANAGER/hs-coa-widget.min.js"></script>
```

Small pill, light:

```html
<div data-hs-coa="BADGE_ID" data-variant="pill"></div>
<script src="https://dawghauscreative.github.io/HSCF_CERTS-MANAGER/hs-coa-widget.min.js"></script>
```

Small pill, dark:

```html
<div data-hs-coa="BADGE_ID" data-variant="pill" data-theme="dark"></div>
<script src="https://dawghauscreative.github.io/HSCF_CERTS-MANAGER/hs-coa-widget.min.js"></script>
```

Floating badge, bottom-left corner:

```html
<div data-hs-coa="BADGE_ID" data-variant="float"></div>
<script src="https://dawghauscreative.github.io/HSCF_CERTS-MANAGER/hs-coa-widget.min.js"></script>
```

Floating badge, bottom-right corner:

```html
<div data-hs-coa="BADGE_ID" data-variant="float" data-position="right"></div>
<script src="https://dawghauscreative.github.io/HSCF_CERTS-MANAGER/hs-coa-widget.min.js"></script>
```

Notes:

- With several badges on one page, the `<script>` line only needs to appear once.
- To center a badge, wrap it: `<div style="text-align:center"><div data-hs-coa="BADGE_ID"></div></div>`.
- For the floating badge to appear on every page, put its code somewhere site-wide. In Divi: Theme Options → Integration → the box for code added to the end of the page.
- If a brand's platform blocks scripts loaded from other addresses, Dawg Haus can supply a longer self-contained version of the code that still reads from the sheet. That version doesn't receive design updates automatically.

## 11. Where brands paste the code

The code must go in a block that runs code, not a text block. A text block shows the code as text on the page.

| Platform | Block to use |
| --- | --- |
| WordPress (block editor) | **Custom HTML** block |
| Divi | **Code** module, not Text |
| Themify Builder | **HTML/Text** module. Themify's "Code" module only displays code as text |
| Shopify | Online Store → Themes → Customize → switch to Products → **Add block → Custom Liquid**, placed under Add to Cart |
| GoHighLevel | **Custom JS/HTML** element |
| Other builders | A block named Custom HTML, Code, or Embed that runs code |

Things to tell brands:

- **Save, then check the live page.** Most builders don't run the badge inside their editor, so it looks blank while editing.
- **WordPress, Divi, and Themify need an Administrator account.** On other roles, WordPress strips the code when saving.
- **On Shopify, one product template applies to every product using it.** For different badges per product, each product needs its own template, or Dawg Haus can set up an automatic per-product version.
- **Wix places embed code in a small separate frame,** so the popup can't cover the page. Talk to Dawg Haus before promising Wix support.

## 12. Checking that everything works

| Check | How |
| --- | --- |
| Script and sheet are both working | Open the test page. Both badges should show the example row's lot (currently A00000) and "4 of 4 screens passed" |
| A row is published correctly | Open the published sheet link from section 2 and find the row |
| A brand's badge is working | Open their live page, click the badge, and check the popup's lot and dates |
| A change has gone through | Wait 5 minutes after editing the sheet, then reload the page |

## 13. Changing the badge's design or code

This needs write access to the repo, which is in the Dawg Haus Creative GitHub account.

| File | Purpose |
| --- | --- |
| `hs-coa-widget.js` | Readable source. All edits happen here |
| `hs-coa-widget.min.js` | Compressed copy that websites load |
| `index.html` | The test page |
| `README.md` | Short summary for developers |
| `HANDOFF.md` | This file |

After editing the source, rebuild the compressed file:

```
npx terser hs-coa-widget.js -c -m --comments "/^!/" --format ascii_only=true -o hs-coa-widget.min.js
```

Then commit and push both files. GitHub Pages republishes within a few minutes, and every site picks up the change.

Things to keep:

- **Keep both files plain ASCII.** Write special characters as `\u` escapes, because characters like arrows show up garbled on some sites.
- **The sheet address is set near the top of `hs-coa-widget.js` as `SHEET_URL`.** If the sheet is ever re-published under a new link, update it there and push.
- **The logo is embedded in the script as `LOGO`.** It shows green on the badge and in white in the popup header.
- **Test on a light page, a dark page, and a phone-width screen before pushing.** Every site gets the change at once.

## 14. Troubleshooting

| What you see | Likely cause | Fix |
| --- | --- | --- |
| The code shows on the page as text | Pasted into a text block, or the account isn't an Administrator | Move it to the block named in section 11, logged in as an Administrator |
| Nothing where the badge should be | Viewing the builder's editor, a cached page, a `badge_id` with no matching row, or a row set to `active` = `no` | Check the live page, clear the site's cache, and check the ID matches the sheet exactly |
| Badge shows old details | Google's 5-minute cache, or the site's own cache | Wait 5 minutes, then clear the site's cache |
| Every badge disappeared at once | The published sheet link stopped working, the repo was made private, or GitHub Pages was turned off | Open the published CSV link and the hosted script link. Whichever fails is the cause |
| Popup PDF is blank or missing | `coa_url` is wrong, private, or the file moved | Open the link directly, then fix it in the sheet |
| A screen shows orange, or potency is under 100% | The sheet says so | Check the row against the COA. If it's correct, that's the real result |
| Arrows or dots look like odd characters | Code was edited or only partly copied | Paste a fresh copy of the code |

## 15. Rules for Claude

- **Wording: the seal and popup say "3rd Party Verified™", never "guaranteed" or "guarantee"** (Matt, Dec 17, 2026; brand book). Also avoid "certified safe", "pure", "clean", "toxin-free" and FDA-approved claims in anything a visitor sees.
- **Only enter values printed on the COA.** Never estimate, round, or fill in a missing value.
- **Stop if the COA is incomplete.** If a field is missing, unreadable, or still a template placeholder like `[Enter Lot Number]` or `[MM/DD/YYYY]`, leave the old value and ask a person.
- **Flag bad results before saving.** If any screen says something other than Passed, or any ingredient tested below its label claim, tell a person before updating the sheet. The badge shows it publicly in orange.
- **Never change a `badge_id` that a brand is using.** Their badge would disappear.
- **Never delete rows or touch the header row.** Hide a product with `active` = `no` instead.
- **If you can't edit the sheet,** write out the finished row values so a person can paste them in.
- **After any change, verify it on the live page or test page** and say what you checked.
- **Send design or code change requests to Dawg Haus Creative** unless you've been given repo access.
