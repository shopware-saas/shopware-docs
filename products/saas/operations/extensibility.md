---
nav:
  title: 'Extensibility and APIs'
  position: 10
---

# Extensibility and APIs

You extend Shopware SaaS through the [app system](../../../concepts/extensions/apps-concept.md): themes, app scripts that run inside SaaS, apps from the Shopware Store, your own private apps, webhooks and the APIs. Many customizations need no server of your own. Because Shopware runs the platform for you, extensions are built as apps rather than plugins.

## Start without a backend

Many customizations run entirely inside SaaS, with nothing for you to host or operate:

- **Themes** change the look and templates of your storefront.
- **App scripts** run your logic inside SaaS, for example to [adjust the cart](../../../guides/plugins/apps/app-scripts/cart-manipulation.md), [load additional data for the storefront](../../../guides/plugins/apps/app-scripts/data-loading.md) or [add custom API endpoints](../../../guides/plugins/apps/app-scripts/custom-endpoints.md).
- **Apps from the Shopware Store** marked **Cloud** are ready to install.

## How apps connect

App scripts and themes run inside SaaS. App backends, headless frontends and your other systems run elsewhere and talk to your shop through webhooks and the Admin and Store APIs.

![How apps and other systems connect to a Shopware SaaS shop through webhooks, the Admin API and the Store API](../../../assets/saas-app-connections.svg)

## What you can customize

| Option                                             | Supported on SaaS                |
| -------------------------------------------------- | -------------------------------- |
| Extensions marked **Cloud** in the Shopware Store  | Yes                              |
| Private apps (your own, not listed in the Store)   | Yes                              |
| App scripts                                        | Yes, run inside SaaS             |
| Themes                                             | Yes, delivered as an app         |
| Headless frontends, for example Shopware Frontends | Yes                              |
| Plugins                                            | No, extensions are built as apps |
| Changes to Shopware's core                         | No                               |
| Database, server or container access               | No                               |

Extensions that work on Shopware SaaS are marked **Cloud** in the [Shopware Store](https://store.shopware.com). You may also see Shopware SaaS called "Shopware Cloud"; both names refer to the same product.

## Add a backend when you need one

When your app reacts to events, syncs data with other systems, or provides payment methods or tax providers, it gets a small backend of its own. You can run it wherever suits you, for example as a serverless function. The [App SDKs](../../../guides/plugins/apps/app-sdks/index.md) take care of registration, request signing and authenticated API calls, so you can focus on your app's logic.

The [app base guide](../../../guides/plugins/apps/app-base-guide.md) lists which features need a backend. You or the app developer host it, outside the SaaS infrastructure.

## APIs

- The full Admin API and Store API are available, so you connect ERP, PIM and other systems the same way as with any Shopware shop. Use API integrations for access.
- Direct database access and SSH access are not available. Use the APIs and the import/export feature to read and change data.
- Rate limiting is in place to protect the platform.
- Split large payloads into several requests, for example with pagination.

## Webhooks

Webhooks are supported. Failed deliveries are retried using Shopware's standard retry logic.
