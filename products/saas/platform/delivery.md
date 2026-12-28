---
nav:
  title: 'Delivery, CDN and performance'
  position: 20
---

# Delivery, CDN and performance

Your storefront is served close to your shoppers worldwide, without you setting up or tuning a CDN. Every Shopware SaaS shop is delivered through Fastly's global CDN: cached pages and images are served from locations near your shoppers, images are optimized automatically, and the cache is cleared for you when content changes. All of this is included at no extra cost.

## How a request is served

Cached pages are answered directly at the Fastly edge, close to the shopper. Everything else, such as cart and checkout, is forwarded to your shop's region.

![How a request to a Shopware SaaS shop is served: security checks and page cache at the Fastly edge, uncached requests forwarded to your shop's region](../../../assets/saas-request-flow.svg)

## Content delivery network

- Fastly's full global network serves your storefront, with no regional restriction on delivery.
- Static assets, media and full storefront pages are cached at the edge.
- All traffic is served over HTTPS.

## Image optimization

Images are optimized at the CDN edge, in every SaaS plan.

## Cache invalidation

When products, prices or stock change, the affected cache entries are queued and cleared automatically. Some actions are flushed immediately. If you need all pending changes to appear right away, flush the queue from the Administration or ask support.

## Using your own CDN

Fastly is built into every SaaS shop, so you don't need a CDN of your own. Placing another CDN, for example Cloudflare, in front of a SaaS shop is not supported and may break the shop.
