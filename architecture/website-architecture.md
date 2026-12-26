# Website architecture

[Project overview](../README.md) | [Live website](https://cafedegen.com/)

The following **conceptual diagram** represents Shopify platform conventions and publicly detected technology categories. It is not a verified production topology or data-flow audit.

```mermaid
flowchart TD
    A[Store visitor] --> B[Shopify storefront]
    B --> C[Dawn theme presentation]
    B --> D[Shopify commerce services]
    D --> E[Checkout and payment options]
    B -. detected services .-> F[Klaviyo and Klaviyo Forms]
    B -. detected services .-> G[Appstle]
    B -. detected services .-> H[Analytics and marketing tags]
    B -. detected tools .-> I[Performance and delivery tools]
```

## Component boundaries
| Layer | Role |
|---|---|
| Storefront | Customer-facing presentation and navigation |
| Theme | Dawn-based presentation; exact template changes are not disclosed |
| Commerce | Shopify-managed commerce capabilities |
| Integrations | Detected marketing, loyalty and payment services; configuration is not verified |
| Delivery | Detected Cloudflare, HTTP/3 and performance tooling |

No private endpoints, credentials, customer records or checkout implementation details are included. See [technology overview](../docs/technology-overview.md).
