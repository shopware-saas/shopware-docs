---
nav:
  title: 'Availability, backups and recovery'
  position: 40
---

# Availability, backups and recovery

Shopware runs and monitors the platform around the clock, so you don't need your own on-call or backup setup. The infrastructure is designed for 99% annual availability and runs redundantly across availability zones, and your shop's data is backed up at least daily, before every update, and off-site.

## Availability

- The infrastructure is designed for 99% annual availability, the same for all plans. Planned maintenance is excluded, as set out in the [GTC](https://www.shopware.com/en/gtc/).
- All systems run redundantly across several availability zones and are designed to tolerate the failure of a zone.
- A 24/7 on-call team responds to platform incidents.

## Status page and incidents

Measured uptime, incidents and planned maintenance are published at [status.shopware.com](https://status.shopware.com). During an incident, updates are posted there as the situation develops.

## Updates and downtime

Most updates switch your shop to the new version without downtime. Updates that include database migrations or storefront changes cause a short downtime per shop while a backup is taken. Such maintenance is announced in advance on the status page.

## Backups

- Every shop database is backed up at least daily and before every update or database migration.
- Off-site backups are stored with a second provider.
- Backups are encrypted and kept for a limited period after the contract ends.
- Search indexes and caches are not backed up; they are rebuilt from the database.

## Restoring your shop

Backups exist to recover your shop from severe failures, such as data corruption or a platform incident. They are not an undo feature, so there is no self-service restore.

::: warning
A restore replaces the whole database. Single products or orders can't be restored on their own, and anything that changed between the backup and the restore is lost. If a restore is needed, Shopware support handles it at no extra cost.
:::

## Disaster recovery

Critical data is replicated to another region. Shopware maintains a disaster recovery plan with defined recovery objectives and tests it regularly.
