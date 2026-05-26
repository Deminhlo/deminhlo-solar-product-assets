# DEMINHLO Solar Product Assets

Official product media and optimized fallback assets for DEMINHLO Solar Master.

## Source Policy

- Use manufacturer product pages, datasheets, or official marketing resource libraries first.
- Marketplace pages such as Shopee, DHC Solar, and Sinshop are references for model popularity and price only.
- Third-party watermarked images, reseller banners, and reseller datasheets should not be used as canonical product assets.
- If an official image is not available, keep the product marked as `needs_official_media` in the manifest.

## Directory Layout

```text
originals/{brand_slug}/{model_slug}/
optimized/{brand_slug}/{model_slug}/
manifest/products.json
```

## Image Variants

- `originals`: source images as downloaded or exported from official manufacturer sources.
- `optimized`: compressed display copies for app and wiki use.
- Recommended variants:
  - `desktop`: product detail and wiki lightbox.
  - `mobile`: mobile product cards and wiki pages.
  - `thumb`: list thumbnails and hover previews.

## Usage

The app should read `manifest/products.json` and prefer local product assets first. If local assets are missing, use the `raw.githubusercontent.com` URLs from this repo as fallback.
