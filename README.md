# Catalog Attribute Normalizer

> **Work in progress.** This service is not available for public use yet. Please do not use it or send it any data. Nothing is for sale, new sign-ups are closed, and there is no support or availability promise.

**Taxonomy-grounded catalog attribute normalizer.** Messy multi-source catalogs — titles,
descriptions, images — in; consistent attributes, units, and grounded category mappings out. For
merchant-ops teams and feed-tool developers wrangling a Shopify export, a supplier CSV, and a marketplace
scrape that each spell "size" or "material" differently.

## What it does

- Accepts a batch of raw products (`title`, `description`, `raw_attributes`), returns normalized
  attributes (canonicalized sizes/colors/units) plus category mappings for whichever taxonomies you
  request (Google Product Taxonomy, Shopify, Amazon).
- Works as an MCP server (`normalize_catalog` tool) or a plain HTTPS API.

### Example (MCP tool call)

```json
{
  "tool": "normalize_catalog",
  "input": {
    "products": [{ "title": "...", "description": "...", "raw_attributes": { "size": "Lrg", "Color": "Navy Blue" } }],
    "target_taxonomies": ["google", "shopify"]
  }
}
```

```json
{
  "results": [
    {
      "schema_version": "2.0",
      "source_title": "...",
      "category_paths": {
        "google": { "path": ["Apparel & Accessories", "Clothing", "Shirts & Tops"], "leaf_id": null, "confidence": 0.9 },
        "shopify": { "path": ["Apparel & Accessories", "Clothing", "Tops"], "leaf_id": "aa-3-1", "confidence": 0.85 }
      },
      "attributes": {
        "size": { "value": "L", "provenance": "canonicalized" },
        "color": { "value": "navy", "provenance": "canonicalized" }
      }
    }
  ]
}
```

`attributes` is keyed by a controlled vocabulary (`size`, `color`, `material`, `gender`, `sleeve_length` —
unrecognized keys are dropped, not passed through under a model-chosen name). Each value's `provenance`
is `"canonicalized"` when it came from your own `raw_attributes` input for that product (deterministic
cleanup only, no recall) or `"extracted"` when the model inferred it from the title/description and it
wasn't in your input — treat `"extracted"` values as a suggestion, the same way you'd treat a
low-confidence `category_paths` entry.

## Status

The MCP server is a work in progress and not available for public use yet. New sign-ups are closed.

**Paid plans:** none. Nothing is for sale.

## Why not just use a category classifier?

Category-classification APIs tell you *what* a product is. They don't touch the messier problem:
standardizing *attributes* across sources that each spell them differently. See the [full comparison](docs/comparison.md), or read
[why "clean product data" is actually two different problems](docs/attribute-normalization-vs-classification.md)
(canonicalization vs. classification, and why they fail differently).

## Source availability & support

This repository hosts the documentation for the hosted service. The service implementation is not open source. Bug reports and feature requests are welcome in this repo's Issues; you can also reach us at <contact@acjlabs.com>.
