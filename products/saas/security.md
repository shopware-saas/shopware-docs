---
nav:
  title: 'Security and compliance'
  position: 30
---

# Security and compliance

Shopware is ISO 27001 certified, encrypts data at rest and in transit, protects every shop with DDoS protection and default geo-blocking, and secures admin access through the Shopware Account with 2FA.

## Certifications

- Shopware is ISO 27001 certified, including Shopware SaaS. The certificate is available on request.
- External security firms run regular penetration tests.

## Encryption

- **At rest:** all databases, file storage and backups are encrypted, with keys managed by Shopware.
- **In transit:** storefront and APIs are reachable over HTTPS only, with current encryption standards.

## Network protection

- DDoS protection through Fastly.
- Rate limiting protects the platform and your shop.

### Geo-blocking

By default, a shop can only be reached by visitors from Europe (the whole continent, including non-EU countries such as the UK, Switzerland and Norway) and North America. To sell to other continents or countries, contact Shopware support to have them allowed for your shop.

## Admin login

- Admins sign in to the Administration with their Shopware Account (single sign-on); there is no separate shop password.
- Two-factor authentication is available through the Shopware Account.
- External systems such as ERPs connect through API integrations; password login over the API is disabled.
- An IP allowlist is available only for Shopware's maintenance mode, not for the Administration in general.

## Payment card data

Card data never passes through Shopware SaaS. Payments are handled by payment providers such as Shopware Payments, PayPal or Mollie.

## Security patches

Security patches are applied automatically and usually reach SaaS before they are released publicly for self-hosted Shopware.

## Access by Shopware staff

Only authorized Shopware engineers have system-level access, used to fix errors, on a least-privilege basis and over encrypted connections. All infrastructure activity is logged. Support can access your Administration only through a support link you create.

## Shared responsibility

Shopware is responsible for the security and operation of the SaaS infrastructure; you are responsible for how you configure and use your shop.

| Shopware                                            | You (merchant or agency)                                     |
| --------------------------------------------------- | ------------------------------------------------------------ |
| Information security of the infrastructure          | Your shop configuration                                      |
| Hosting, scaling, CDN, backups                      | Access and user management in the Administration             |
| Updates and security patches, applied automatically | Content not originating from Shopware or the Shopware Store  |
| Monitoring and incident response                    | Extensions and themes you build, and keeping them compatible |
| Encryption at rest and in transit                   | Client systems that support current encryption standards     |

Source: [GTC](https://www.shopware.com/en/gtc/).

## Reporting a vulnerability

Report security issues through [GitHub security advisories](https://github.com/shopware/shopware/security/advisories/new). Shopware also runs a bug bounty program.
