# ELUNA Lab — Product & engineering portfolio

ELUNA Lab builds practical commerce software for merchants. This page documents product decisions and engineering capabilities without distributing proprietary production source code, merchant data or billing credentials.

[Visit ELUNA Lab](https://elunalab.com.br/)

## Selected products

| Product | Merchant problem | Solution |
|---|---|---|
| Continuar pelo WhatsApp | A conversation starts without enough order context | Carries product or cart details into assisted sales conversations |
| Catálogo em PDF | Merchants need shareable catalog material | Generates PDF catalogs from structured product information |
| Imagem em Lote | Managing product images manually is time-consuming | Matches and reviews images using product identifiers |
| Personalize | Storefront purchase interactions need merchant-specific customization | Configurable purchase-button experience |
| Mega Menu | Large catalogs need better navigation | Category hierarchy and responsive navigation, in development/review |

Visit the official site for current availability and platform support; this document is not a release-status or pricing source.

## Engineering approach

```mermaid
flowchart LR
  Merchant[Merchant interface] --> App[Application service]
  App --> Adapter[Commerce platform adapters]
  Adapter --> Platform[Store APIs]
  Platform --> Events[Webhooks]
  Events --> App
  App --> Storage[(Application storage)]
  App --> Monitoring[Operational checks]
```

This is a conceptual architecture, not a production topology. Key concerns include authorization, store isolation, integration compatibility, lifecycle consistency, resilient processing, accessible interfaces and observability.

## Selected technical work

- [NubeSDK feature request](https://github.com/TiendaNube/nube-sdk/issues/725): storefront navigation and native extension constraints.
- [SEO Bulk Generator](https://github.com/elidadutra187/seo-bulk-generator): catalog content automation.
- [Growth Metrics Toolkit](https://github.com/elidadutra187/growth-metrics-toolkit): analytics logic.
- [PDF Product Generator](https://github.com/elidadutra187/pdf-product-generator): reusable document processing.
- [n8n E-commerce Automations](https://github.com/elidadutra187/n8n-ecommerce-automations): integration patterns.

No confidential customer names, credentials, internal endpoints, subscription rules or unverified impact metrics are included.
