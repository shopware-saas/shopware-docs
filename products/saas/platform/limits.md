---
nav:
  title: 'Scaling and limits'
  position: 30
---

# Scaling and limits

Shopware SaaS scales with your shop: traffic peaks such as campaigns are handled automatically, without booking capacity in advance. There are no fixed limits on your catalog or traffic. The technical values below help you plan imports and integrations.

## Technical values

| Area                                                  | Value                                                 |
| ----------------------------------------------------- | ----------------------------------------------------- |
| Products, variants, orders, customers, sales channels | No fixed limit                                        |
| Bandwidth and traffic                                 | No fixed cap                                          |
| Memory and execution time per request                 | Limited; split large operations into smaller requests |
| API requests                                          | Rate limiting keeps the platform fast for every shop  |

All usage is subject to fair use. For large data volumes, use pagination or the import/export feature.

## Background jobs

Shopware runs background jobs such as imports, exports, indexing and scheduled tasks for you. Processing is balanced so every shop on the platform stays fast, which means very large datasets may take a little longer to process.
