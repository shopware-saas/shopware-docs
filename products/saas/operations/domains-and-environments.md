---
nav:
  title: 'Domains, TLS and environments'
  position: 20
---

# Domains, TLS and environments

You connect your own domains yourself in the Administration. Shopware issues and renews all TLS certificates automatically, so you don't have to track certificate expiry.

## Custom domains

- Add a domain with the custom domain wizard in the Administration (**Settings > System**) and verify ownership with a DNS TXT record.
- You can add a domain only for sending email, without routing storefront traffic to SaaS, for example when using a headless frontend.
- Redirects between domains, such as `www` to the apex domain or an old domain to a new one, are self-service in the Administration.
- Redirects that match specific paths, for example old SEO URLs, are set up by Shopware support.

## TLS certificates

Shopware issues and renews TLS certificates automatically for all domains, including your custom domains. Uploading your own certificates is not supported.

## Staging shops

A staging shop is a separate SaaS shop, booked like any other, with no connection to your production shop. Configuration isn't synced between them automatically. To keep a staging shop private, use Shopware's maintenance mode, which supports IP filters and password protection.
