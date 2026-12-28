---
nav:
  title: Shopware SaaS
  position: 10
---

# Shopware SaaS

Shopware SaaS is Shopware run as a fully managed cloud service. Shopware hosts, secures, scales and updates your shop and continuously improves the software and infrastructure underneath it. You customize your shop through the [app system](../../concepts/extensions/apps-concept.md) and themes.

## What Shopware runs for you

- Servers, databases, search and scaling
- A global CDN with full page cache and image optimization
- TLS certificates for all your domains
- A mail service for transactional emails
- Updates and security patches
- Backups, monitoring and a 24/7 on-call team

You focus on your shop and your customizations.

## Who Shopware SaaS is for

Shopware SaaS is for merchants who want to sell without running infrastructure. You still shape your shop the way you want: with apps from the Shopware Store, your own private apps, app scripts that run directly inside SaaS, custom themes, webhooks and the Admin and Store APIs.

Need to change Shopware's core? Then [Shopware PaaS Native](../paas/shopware/index.md) or self-hosting is the better fit.

## At a glance

| Topic         | Shopware SaaS                                                                                          |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| Hosting       | AWS, with regions in the EU and the US, chosen when the shop is created                                |
| CDN           | Fastly global network, full page cache, image optimization included                                    |
| Availability  | Infrastructure designed for 99% annual availability, redundant across availability zones, 24/7 on-call |
| Backups       | At least daily and before every update, plus off-site copies                                           |
| Security      | ISO 27001 certified, DDoS protection, encryption at rest and in transit, SSO with 2FA                  |
| Limits        | No fixed limits on products, orders, customers or traffic; fair use applies; maximum file size 30 MB   |
| Customization | Apps, app scripts, private apps, themes, Store extensions marked **Cloud**                             |
| APIs          | Full Admin API and Store API                                                                           |
| Access        | Administration and APIs; no database or SSH access                                                     |
| Updates       | Automatic; new versions and security patches typically reach SaaS before the self-hosted release       |
| Pricing       | Technical services included in the plan fee                                                            |

Contractual commitments are defined in the [GTC](https://www.shopware.com/en/gtc/). This documentation describes the service and may change.

## In this section

### [Platform](platform/index.md)

- [Hosting and data residency](platform/hosting.md)
- [Delivery, CDN and performance](platform/delivery.md)
- [Limits and scaling](platform/limits.md)
- [Availability, backups and recovery](platform/availability.md)

### [Security and compliance](security.md)

Certifications, encryption, network protection, admin login and shared responsibility.

### [Running your shop](operations/index.md)

- [Extensibility and APIs](operations/extensibility.md)
- [Domains, TLS and environments](operations/domains-and-environments.md)
- [Email delivery](operations/email.md)
- [Updates and releases](operations/updates.md)
- [Logs, monitoring and support](operations/support.md)

### [Data and pricing](commercial/index.md)

- [Data ownership, export and exit](commercial/data-and-exit.md)
- [What's included](commercial/whats-included.md)
