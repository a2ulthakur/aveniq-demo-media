# Catalog
Shopify product CSV will be created after product imagery is available. Verify variant SKUs, image URLs, prices and inventory before importing into Aveniq Development only.

## Asset mapping

`../asset-manifest.json` lists tracked source imagery and commit-pinned GitHub raw URLs. It does **not** define Shopify variant-to-image assignments. Build CSV mappings only for verified matching products/colors; upload to the Shopify development store before configuring final preset images. Avoid pulling raw GitHub media into the distributed theme package.
