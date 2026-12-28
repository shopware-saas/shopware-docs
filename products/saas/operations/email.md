---
nav:
  title: 'Email delivery'
  position: 30
---

# Email delivery

Shopware SaaS includes a mail service for transactional emails such as order confirmations and password resets. Shopware operates it on infrastructure with an established sending reputation, so you don't run, secure or tune your own mail server.

## Default sender address

By default, emails are sent from a Shopware address on `mail.shopware.store`. To send from your own address instead, add your own sending domain.

## Sending from your own domain

Add your sending domain in the Administration under **Domains** and add the DNS records shown there. Shopware then signs all emails from your domain with DKIM. Adding SPF and DMARC records is recommended for better deliverability.

## Own SMTP server and delivery logs

- All transactional email goes through Shopware's mail service; using your own SMTP server or email provider is not supported.
- Delivery logs, bounces and complaints aren't shown in the Administration.
