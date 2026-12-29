---
nav:
  title: 'Performance and CDN'
  position: 20
---

# Performance and CDN

Your storefront is served close to your shoppers worldwide, without you setting up or tuning a CDN. Every Shopware SaaS shop is delivered through Fastly's global CDN: cached pages and images are served from locations near your shoppers, images are optimized automatically, and the cache is cleared for you when content changes. All of this is included at no extra cost.

## How a request is served

Cached pages are answered directly at the Fastly edge, close to the shopper. Everything else, such as cart and checkout, is forwarded to your shop's region.

![How a request to a Shopware SaaS shop is served: security checks and page cache at the Fastly edge, uncached requests forwarded to your shop's region](../../../assets/saas-request-flow.svg)

## Content delivery network

- Fastly's full global network serves your storefront, with no regional restriction on delivery.
- Static assets, media and full storefront pages are cached at the edge.
- All traffic is served over HTTPS.

## Image optimization and thumbnails

Images are optimized and resized at the CDN edge, in every SaaS plan. Shopware SaaS uses [remote thumbnail generation](../../../guides/plugins/plugins/content/media/remote-thumbnail-generation.md): instead of your shop creating and storing a thumbnail file for every size, the CDN generates each size when it's first requested and caches it close to your shoppers.

- **Faster pages:** the storefront loads images in the sizes it needs, so shoppers download less data, especially on mobile.
- **New images are ready right away:** there's no thumbnail generation to wait for after an upload or import.
- **No thumbnail maintenance:** changing thumbnail sizes needs no regeneration, and thumbnails take up no storage in your shop.

## Media uploads

Media files go directly to storage through presigned URLs instead of passing through your shop's application server, so large uploads are faster and more reliable.

## Cache invalidation

When products, prices or stock change, the affected cache entries are queued and cleared automatically. Some actions are flushed immediately. If you need all pending changes to appear right away, flush the queue from the Administration. Learn how [delayed cache invalidation](../../../guides/hosting/performance/performance-tweaks.md#redis-for-delayed-cache-invalidation) works in Shopware.

## Using your own CDN

Fastly is built into every SaaS shop, so you don't need a CDN of your own. Another CDN, such as Cloudflare, can't be placed in front of a SaaS shop.
