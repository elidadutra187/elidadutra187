# Engineering notes | Notas de engenharia

**Élida Dutra — ELUNA Lab · December 2026**

A public, independent design note about building reliable commerce automation. It contains general patterns and references to runnable public examples — not production architecture, merchant records, commercial source or a claim that every pattern is deployed in every app.

## Reliable commerce automation

A successful product must do more than render a polished interface. It must maintain a consistent relationship between business intent, the events that arrive, the authenticated tenant and the effect actually recorded.

### 1. Identity before bulk execution

A catalog may contain two products with the same visible name. A bulk operation should match by a stable identifier, detect duplicates and refuse ambiguous input before writing. Preserve identifiers as strings (including leading zeroes). Provide a dry-run and explicit confirmation before paid or destructive operations.

**Explore:** [SEO Bulk Generator](https://github.com/elidadutra187/seo-bulk-generator) and [SKU review demo](https://elidadutra187.github.io/eluna-lab-showcase/demos/).

### 2. Separate intent from outcome

A timeout does not establish whether an operation failed. Record intent, use a stable idempotency key, verify the actual provider outcome and reconcile unknown states before retrying. Authenticate the event and derive tenant identity from the authenticated server context, not an arbitrary caller-supplied field. Persist unique keys at the tenant boundary in a production adapter.

**Explore:** [n8n review workflows](https://github.com/elidadutra187/n8n-ecommerce-automations) and [generic tenant/event contracts](https://github.com/elidadutra187/eluna-lab-showcase/tree/main/packages/tenant-contracts). These examples demonstrate bounded validation; they do not certify production authorization or distributed idempotency.

```mermaid
flowchart LR
  A[Authenticated event] --> B[Validate tenant and stable identity]
  B --> C[Review execution intent]
  C --> D[Authorized adapter]
  D --> E{Known outcome?}
  E -->|Yes| F[Record result]
  E -->|Unknown| G[Reconcile before retry]
```

### 3. AI output is data, not authority

Use an AI assistant to propose changes, retrieve documentation and surface alternatives; do not treat a generated answer as permission to execute. Validate structured outputs, test failure paths and make ambiguous results reviewable. Bound model calls, retain appropriate context and budget deliberately. A public knowledge base or RAG demonstration should use authorized non-sensitive inputs and maintain source provenance.

**Explore:** [Complete App Builder Skills](https://github.com/elidadutra187/Complete-App-Builder-Skills) and [SEO Bulk Generator](https://github.com/elidadutra187/seo-bulk-generator).

### 4. Measure outcomes with explicit denominators

Define the cohort, period, cost and attribution basis before interpreting CAC, LTV or ROAS. Missing margin or impossible denominators are uncertainty, not zero. A metric is a decision aid, not proof of causality.

**Explore:** [Growth Metrics Toolkit](https://github.com/elidadutra187/growth-metrics-toolkit).

### 5. Preserve the customer's experience at integration boundaries

A storefront app should preserve native interactions and accessibility. The public [NubeSDK #725 requirement](https://github.com/TiendaNube/nube-sdk/issues/725) illustrates the importance of stable, supported extension points and restoration behavior when an app is disabled.

## Resumo em português

Uma automação de comércio confiável não é apenas uma sequência de chamadas de API. Ela preserva identidade, autorização, intenção e estado; documenta seus limites e permite revisão humana. Os exemplos públicos acima usam dados fictícios e não substituem homologação em produção.

[Voltar ao portfólio](README.md) · [English profile](README.en.md)
