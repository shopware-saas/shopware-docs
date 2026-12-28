---
nav:
  title: 'Limits and scaling'
  position: 30
---

# Limits and scaling

Shopware SaaS scales with your shop: traffic peaks such as campaigns are handled automatically, without booking capacity in advance. There are no fixed limits on your catalog or traffic. The technical values below help you plan uploads, imports and integrations.

## Technical values

| Limit                                                 | Value                                                 |
| ----------------------------------------------------- | ----------------------------------------------------- |
| Products, variants, orders, customers, sales channels | No fixed limit                                        |
| Bandwidth and traffic                                 | No fixed cap                                          |
| Maximum file size                                     | 30 MB                                                 |
| Memory and execution time per request                 | Limited; split large operations into smaller requests |
| API requests                                          | Rate limiting is in place to protect the platform     |

All usage is subject to fair use. For large data volumes, use pagination or the import/export feature.

## Background jobs

Shopware runs background jobs such as imports, exports, indexing and scheduled tasks for you. There are no hard limits, but throughput is capped to protect the platform, so very large datasets may take longer to process.
