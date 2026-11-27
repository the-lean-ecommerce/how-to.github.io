---
layout: post
title: "How to Check Shopify Image URLs and Alt Text Before Import"
description: "Review Shopify product CSV image URLs and alt text before import with a small, repeatable media-field preflight."
date: 2026-11-27 04:34:36 +0000
categories: [how-to]
tags: [shopify, csv, product-images, accessibility, ecommerce]
canonical_url: ""
image: "/assets/img/posts/2026-11-27-how-to-check-shopify-image-urls-and-alt-text-before-import/cover-6c9a9d58ee43.webp"
---

# How to Check Shopify Image URLs and Alt Text Before Import

You can prevent most Shopify product-media surprises by reviewing the image fields in a copy of your product CSV before import. Confirm that each `Image Src` is a final public image URL, every image row belongs to the intended handle, gallery positions are deliberate, and `Image Alt Text` describes the pictured view. You need an exported product CSV, a short list of the products you mean to change, and a browser.

Shopify imports product images from URLs in the CSV. Its [product CSV guidance](https://help.shopify.com/en/manual/products/import-export/using-csv) documents the image fields and advises brief, descriptive image alt text. This is a small, controlled preflight: make the intended media change visible, review it, and retain a receipt.

![A product CSV row with image, URL, and descriptive text fields under review](/assets/img/posts/2026-11-27-how-to-check-shopify-image-urls-and-alt-text-before-import/image-01-3523e9022985.webp)

## 1. Save a backup and define the change

In Shopify, export the products you will touch. Save the downloaded file unchanged, for example `2026-11-27-products-before-media.csv`, then work only on a copy such as `spring-bottle-image-review.csv`. Write the scope before you edit: three replacements for one collection, alt text for twelve new photos, or one added gallery image per handle. This stops an export from becoming a vague bulk-edit surface.

If the source photos still need a deliberate crop, compression, or format decision, finish that first with the [product-image preparation workflow](https://how-to.the-lean-ecommerce.com/2026/11/19/how-to-prepare-shopify-product-images-before-you-upload-them/). The expected result is one restore point and one explicitly scoped working CSV.

## 2. Inspect the four media columns as a table

Open the working copy in [CSV Viewer](https://tiny-online.tools/data-tools/csv-viewer). It makes a wide export readable as a table without requiring a spreadsheet app. Tiny Online Tools describes its utilities as browser-based with no uploads, which is useful for a quick look at an internal catalog export.

| CSV field | Review question | Expected result |
| --- | --- | --- |
| `Handle` | Does this row belong to the intended product? | Present on each added-image row. |
| `Image Src` | Is it the final, reachable file? | One complete public image URL. |
| `Image Position` | Is the gallery order intentional? | A positive, chosen position. |
| `Image Alt Text` | Can someone understand this view without seeing it? | A brief product-view description. |

A CSV is text-only, so Shopify needs image URLs hosted on an existing website. A local filename, an editor preview, or a private-drive URL is not a reliable product-media source. The expected result is a visible media record you can verify, rather than a row that merely looks filled in.

## 3. Test URLs before you make more rows

Open one planned `Image Src` in a logged-out or private browser window. It should resolve directly to the intended image without a login prompt, expiring share page, or HTML download screen. Then compare the actual picture to the product handle in the same row. A syntactically valid URL can still show the wrong color, old package, or unrelated SKU.

For each additional product image, Shopify uses a separate row. Copy the product handle, add the reviewed image URL, and set the image position intentionally. Keep other fields blank unless you mean to change them. Shopify’s [CSV image instructions](https://help.shopify.com/en/manual/products/import-export/using-csv#add-multiple-product-images-to-your-csv-file) explain the one-row-per-image pattern.

## 4. Describe the image, not a keyword list

Shopify’s [media accessibility guidance](https://help.shopify.com/en/manual/products/product-media/add-alt-text) recommends concise, descriptive alt text and identifies 125 characters or fewer as a useful target. Start with what is visible and add the detail that makes this frame different from the others.

Use this rule: a front product view needs product type, color or material, and orientation; a detail view should name the feature it establishes; a context image should describe the product and context without inventing a benefit. For example, use `Blue insulated bottle standing upright` for a primary shot and `Close view of the blue bottle lid and carry loop` for its detail image. Do not repeat the full product title or stack keywords.

![Three product media records checked before a CSV import](/assets/img/posts/2026-11-27-how-to-check-shopify-image-urls-and-alt-text-before-import/image-02-3e98bc268baf.webp)

## 5. Detect accidental repeated image rows

If more than one person has touched the export, duplicate rows can appear. Open the copy in [CSV Deduplicator](https://tiny-online.tools/data-tools/csv-deduplicator) and inspect the potential duplicate count before deleting anything. Compare full rows for truly identical media records. When the question is whether one image has been added twice, compare `Handle` plus `Image Src`; never deduplicate by handle alone because one product may correctly have several gallery images.

The tool lets you choose comparison fields and keep first or last matches. Treat that as a review aid, not permission to erase data silently. If its count is surprising, cancel and resolve the rows manually. The same minimum-change approach is useful in the adjacent guide on [preparing a Shopify customer CSV before sharing it](https://how-to.the-lean-ecommerce.com/2026/10/31/how-to-prepare-a-shopify-customer-csv-before-sharing-it/).

## 6. Record a five-line import receipt

Before importing, add five facts to the change ticket: the backup filename and time; handles in scope; number of added or replaced image rows; one URL checked per product type; and the person reviewing the storefront. Import the smallest useful batch. Then open one changed product, confirm image order, confirm the image itself, and confirm the saved alt text on desktop and mobile.

If another teammate owns the source files, add the [product-image handoff guide](https://the-lean-ecommerce.github.io/2026/11/26/a-shopify-product-image-handoff-that-keeps-the-master-intact/) to the ticket. It keeps source ownership and the import change from becoming one unclear task.

![A protected CSV moves through a release check into an orderly product catalog](/assets/img/posts/2026-11-27-how-to-check-shopify-image-urls-and-alt-text-before-import/image-03-66e1c6de2abb.webp)

## Troubleshooting branches

**The URL opens for me but not Shopify.** Test it while logged out. Use a final publicly accessible image URL, not a session-bound preview link.

**Every row repeats the same alt text.** Keep shared product facts, but revise the phrase when the photo shows a different angle, feature, or context.

**The deduplicator finds valid gallery images.** Restore the working copy and compare `Handle` with `Image Src`, or inspect full rows. Multiple images for one handle are normal.

**The wrong gallery image appears first.** Re-check `Image Position` before import. Gallery order is a merchandising choice, not a cosmetic afterthought.

## Make this repeatable

The reliable sequence is brief: back up the export, limit the scope, inspect image rows, test URLs, write descriptive alt text, check duplicates with the right key, import a small batch, and review the result. [Tiny Online Tools](https://tiny-online.tools/) gives you focused browser tools for the table-view and duplicate-review parts of that sequence. Choose one product with two images today and reuse the receipt on the next catalog change.
