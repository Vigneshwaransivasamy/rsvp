# Open Builder — Final Implementation Plan v7

## 1. Product Definition

Open Builder is a multi-tenant, market-aware white-label exchange experience platform.

It lets a tenant create and manage public exchange websites using:

* **Strapi** for content, media, drafts, approvals, and publishing.
* **Puck** for controlled visual page composition.
* **shadcn-derived UI packages** for implementation primitives.
* **Next.js** for server-first public rendering, SEO, caching, and routing.
* **Provider contracts** for runtime configuration, capabilities, market data, content, vendors, CSP, analytics, and user entitlements.
* **Tenant export tooling** for dedicated deployment and full source-code handover.

The platform must support one page definition producing different rendered experiences by tenant, market, locale, capability policy, and legal/compliance rules.

```text
Tenant
+ MarketProfile
+ Locale
+ Public Capability Snapshot
+ Route/Page Availability Policy
+ Vendor/CSP/SEO Policy
+ Page Content
= Rendered Public Experience
```

Authenticated user actions add a separate entitlement layer:

```text
Tenant
+ MarketProfile
+ Verified User / KYC State
+ Backend Authorization
= Allowed User Action
```

---

# 2. Architecture Principles

## 2.1 Ownership Boundaries

```text
Strapi
  Owns content lifecycle, media, draft/publish, templates, editorial workflow.

Puck
  Owns page-body composition using approved business blocks.

shadcn-derived UI packages
  Own low-level UI primitives and visual implementation.

Next.js
  Owns public SSR/ISR rendering, metadata, caching, route rendering, and client islands.

Runtime control plane
  Owns market, capability, policy, API-routing, vendor, CSP, and entitlement decisions.

Exchange backend
  Owns real authorization for trading, deposits, withdrawals, KYC, account restrictions,
  risk, custody, balances, and all regulated actions.
```

## 2.2 Non-Negotiable Rules

```text
1. Puck never stores feature flags, country rules, API endpoints, CSP rules, or live prices.
2. Strapi is never the authorization source for trading or wallet actions.
3. Public capability snapshots control presentation only.
4. Exchange backend authorization controls actual financial actions.
5. Public SEO content and primary navigation links must exist in server-rendered HTML.
6. Client-side code enhances public pages; it must not create core indexable content.
7. Tenant runtime packages must never import platform-only code.
8. Source handover must produce a buildable, deployable tenant instance without platform access.
9. Every tenant-specific external integration must have a provider interface and handover report.
10. All tenant, market, locale, path, and policy boundaries must be enforced server-side.
```

---

# 3. Deployment Zones and Dependency Rules

## 3.1 Repository Zones

```text
openbuilder/
├── platform/                  # Never handed over
├── deliverables/              # Portable tenant applications
├── packages/                  # Shared licensable packages
└── deployment-composition/    # Deployment-specific provider composition
```

## 3.2 Dependency Rule

```text
platform/
  may depend on packages/
  may depend on deliverables/

deliverables/
  may depend on packages/
  may depend on deployment-composition/
  must never depend on platform/

packages/
  may depend on other packages/
  must never depend on platform/
```

## 3.3 Provider Composition Package

Portable tenant apps must not statically import platform code.

Public and admin applications always import:

```ts
import { createProviders } from "@tenant/provider-composition";
```

Managed deployment composition:

```ts
// platform/managed-provider-composition/src/index.ts
import { createPlatformProviders } from "@platform/control-plane";

export const createProviders = createPlatformProviders;
```

Source-handover deployment composition:

```ts
// deliverables/local-provider-composition/src/index.ts
import { createLocalProviders } from "@openbuilder/provider-local";

export const createProviders = createLocalProviders;
```

The export CLI replaces `@tenant/provider-composition` with the local implementation.

This guarantees that exported tenant source contains no static import from `platform/`.

---

# 4. Core Identity Model

```text
Tenant
  White-label business identity.

Market
  Public/commercial experience identity.
  Examples: AE, IN, EU, GLOBAL.

Jurisdiction
  Regulatory policy grouping.
  May span several markets.

Legal Entity
  Contracting or licensed entity used for disclosures and legal content.

Visitor Location
  Weak signal from CDN geolocation, IP, or browser settings.

KYC Residence
  Strong verified user eligibility signal.

Market code must never be permanently equated with country code.
```

## 4.1 Market Profile

```ts
export type MarketProfile = {
  code: string;
  tenantId: string;
  legalEntityId?: string;

  jurisdictionCodes: string[];

  supportedLocales: string[];
  defaultLocale: string;

  publicDomain?: string;
  apiRoutingKey: string;

  defaultSpotPair?: string;
  defaultFuturesPair?: string;

  supportedCurrencies?: string[];
  supportedPaymentMethods?: string[];
};
```

---

# 5. Provider Architecture

## 5.1 Provider Container

```ts
export type PlatformProviders = {
  runtimeConfig: RuntimeConfigProvider;
  capabilities: CapabilityProvider;
  entitlements: EntitlementProvider;
  marketData: MarketDataProvider;
  content: ContentProvider;
  vendors: VendorRegistryProvider;
  csp: CspPolicyProvider;
  analytics: AnalyticsProvider;
};
```

## 5.2 Provider Contracts

```ts
export interface RuntimeConfigProvider {
  getTenantConfig(input: {
    tenantCode: string;
  }): Promise<TenantConfig>;

  getMarketProfile(input: {
    tenantCode: string;
    marketCode: string;
  }): Promise<MarketProfile>;
}

export interface CapabilityProvider {
  getPublicSnapshot(input: {
    tenantCode: string;
    marketCode: string;
    locale: string;
  }): Promise<PublicCapabilitySnapshot>;
}

export interface EntitlementProvider {
  getDecision(input: {
    tenantCode: string;
    marketCode: string;
    userId: string;
    product: "spot" | "futures" | "earn" | "staking" | "copyTrading";
    action: "view" | "trade" | "deposit" | "withdraw";
  }): Promise<CapabilityDecision>;
}

export interface MarketDataProvider {
  getSupportedPairs(
    context: MarketApiContext,
  ): Promise<SupportedPairViewModel[]>;

  getDefaultPair(
    context: MarketApiContext,
    product: "spot" | "futures",
  ): Promise<string | null>;

  getTransferCurrencies(
    context: MarketApiContext,
  ): Promise<TransferCurrencyViewModel[]>;

  getMarketSnapshot(
    context: MarketApiContext,
    category: string,
  ): Promise<MarketSnapshot>;
}

export interface ContentProvider {
  getPublishedPage(input: {
    tenantCode: string;
    marketCode: string;
    locale: string;
    path: string;
  }): Promise<PageData | null>;

  getDraftPage(input: {
    pageDocumentId: string;
    previewToken: string;
  }): Promise<PageData | null>;

  getTemplates(input: {
    tenantCode?: string;
    category?: string;
  }): Promise<TemplateData[]>;

  getSeoDefaults(input: {
    tenantCode: string;
    marketCode: string;
  }): Promise<SeoDefaults>;
}

export interface VendorRegistryProvider {
  getPolicy(input: {
    tenantCode: string;
    marketCode: string;
    routeType: "public" | "admin" | "exchange";
  }): Promise<VendorPolicy>;
}

export interface CspPolicyProvider {
  getPolicy(input: {
    tenantCode: string;
    marketCode: string;
    routeType: "public" | "admin" | "exchange";
  }): Promise<CspPolicy>;
}

export interface AnalyticsProvider {
  getConfig(input: {
    tenantCode: string;
    marketCode: string;
  }): Promise<AnalyticsConfig>;
}
```

## 5.3 Provider Implementations

```text
Managed white-label
  Platform provider implementations read platform control-plane services,
  KV/cache stores, policy stores, and shared Strapi.

Dedicated deployment
  Uses platform providers, but points to dedicated tenant infrastructure.

Full source handover
  Uses local providers reading client-owned Strapi, config files,
  client-owned Redis/KV, client APIs, and client vendor configurations.
```

## 5.4 Local Entitlement Provider

The local entitlement provider must fail closed.

```ts
export const unavailableEntitlementDecision: CapabilityDecision = {
  state: "restricted",
  visible: false,
  accessible: false,
  reason: "tenant_disabled",
};
```

Until the handed-over client configures its own entitlement adapter:

```text
Public marketing pages work.
Authenticated trading, wallet, withdrawal, and KYC-gated actions remain unavailable.
No action should fail open.
```

---

# 6. Runtime Context Resolution

## 6.1 Runtime Context

```ts
export type RuntimeContext = {
  tenant: TenantConfig;
  market: MarketProfile;
  locale: string;

  visitor: {
    countryHint?: string;
    selectedMarket?: string;
    authenticated: boolean;
    userId?: string;
    kycCountry?: string;
    kycLevel?: "none" | "basic" | "advanced";
  };

  capabilities: PublicCapabilitySnapshot;

  policies: {
    vendors: VendorPolicy;
    csp: CspPolicy;
    seoDefaults: SeoDefaults;
  };
};
```

## 6.2 Resolution Flow

```text
1. Resolve trusted tenant from host/domain mapping.
2. Resolve market, locale, and path using MarketRouteResolver.
3. Resolve cached tenant configuration and MarketProfile.
4. Resolve cached public capability snapshot.
5. Resolve market-level CSP, vendor, and SEO defaults.
6. Resolve visitor context without making it part of cacheable public content.
7. Build RuntimeContext.
8. Fetch page content using tenant + market + locale + path.
9. Apply PageAvailabilityPolicy.
10. Resolve block view models in batches.
11. Build effective SEO metadata.
12. Render TenantShell + Puck page body.
13. Hydrate only approved client islands.
```

## 6.3 Public Rendering Invariant

For public SEO pages:

```text
Market and locale come from the canonical URL.

Do not vary server-rendered SEO content using:
- browser geolocation
- cookies
- IP-based geo guesses
- client-side location APIs
- user-specific entitlements

Visitor location may only drive:
- a client-side market-switch suggestion
- a non-blocking regional notice
- an authenticated-app decision after server verification
```

This preserves stable cacheability, predictable source HTML, and canonical SEO output.

---

# 7. Capability and Entitlement Model

## 7.1 Capability Decision

```ts
export type CapabilityDecision = {
  state: "enabled" | "disabled" | "coming_soon" | "restricted";

  visible: boolean;
  accessible: boolean;

  reason?:
    | "tenant_disabled"
    | "market_restricted"
    | "jurisdiction_restricted"
    | "kyc_required"
    | "account_restricted"
    | "rollout_not_eligible";

  cta?: {
    label: string;
    href: string;
  };

  effectiveAt?: string;
};
```

## 7.2 Public Capability Snapshot

```ts
export type PublicCapabilitySnapshot = {
  version: string;
  tenant: string;
  market: string;

  products: {
    spot: CapabilityDecision;
    futures: CapabilityDecision;
    earn: CapabilityDecision;
    staking: CapabilityDecision;
    copyTrading: CapabilityDecision;
  };

  features: {
    countrySwitcher: CapabilityDecision;
    priceTicker: CapabilityDecision;
    referral: CapabilityDecision;
    liveChat: CapabilityDecision;
  };
};
```

## 7.3 Enforcement Boundary

```text
Public page
  Uses cached CapabilityProvider snapshot.
  Controls visibility, navigation, copy, promotions, and public routes.

Authenticated exchange UI
  Uses EntitlementProvider for per-user decisions.

Order, deposit, withdrawal, KYC, leverage, wallet, and custody APIs
  Use exchange backend authorization only.
```

A frontend decision must never authorize a financial action.

---

# 8. Route and Market Resolution

## 8.1 Market Route Resolver

```ts
export interface MarketRouteResolver {
  resolve(request: Request): {
    tenantCode: string;
    marketCode: string;
    locale: string;
    path: string;
  };

  buildUrl(input: {
    tenantCode: string;
    marketCode: string;
    locale: string;
    path: string;
  }): string;
}
```

## 8.2 Supported Implementations

```text
PathMarketRouteResolver
  domain.com/ae/en/markets

SubdomainMarketRouteResolver
  ae.domain.com/en/markets

CustomDomainMarketRouteResolver
  domain.ae/en/markets
```

All URL generation must use `buildUrl()`:

```text
Canonical URLs
hreflang entries
country switching
redirects
sitemaps
navigation links
CTA links
preview links
```

No component may manually concatenate country/market paths.

## 8.3 Public Route Shape

Use an optional catch-all route:

```text
app/[market]/[locale]/[[...slug]]/page.tsx
```

Normalize the path:

```ts
const path = slug?.length ? `/${slug.join("/")}` : "/";
```

This makes the home route, nested pages, sitemaps, page lookup, and country switching consistent.

## 8.4 Country/Market Switching

Selection priority:

```text
1. Explicit market in canonical URL
2. Verified KYC residence for authenticated user
3. User-selected signed market-preference cookie
4. CDN geo/IP suggestion
5. Tenant default market
```

Rules:

```text
- Never silently replace the explicit URL market using client geo.
- Geo can suggest a switch, not force one.
- Preserve equivalent path where available.
- Fall back to market home if equivalent page is unavailable.
- Warn when selected market conflicts with verified account residency.
```

---

# 9. Strapi Content Model

## 9.1 Production Database

```text
Development:
  SQLite is acceptable for local setup.

Production:
  PostgreSQL is required.
```

Reason:

```text
- Reliable concurrency
- Partial unique indexes
- Transaction safety
- Better operational backup/recovery
- Enforced market-scope page constraints
```

## 9.2 Tenant

```text
Tenant
  - documentId
  - name
  - code
  - domains
  - logo
  - favicon
  - theme config
  - navigation config
  - footer config
  - social links
  - legal entity defaults
  - support contact details
  - default SEO
```

## 9.3 MarketProfile

```text
MarketProfile
  - documentId
  - tenant relation
  - code
  - legal entity relation
  - jurisdiction codes
  - default locale
  - supported locales
  - API routing key
  - default spot/futures pair
  - product/market defaults
```

## 9.4 Page

```text
Page
  - documentId
  - tenant relation
  - title
  - path
  - locale
  - pageType
  - pageLayout
  - puckData
  - puckSchemaVersion
  - marketScope
  - marketCode
  - allowedMarkets
  - SEO override
  - reviewStatus
  - compliance notes
  - preview token metadata
  - audit metadata
```

## 9.5 Page Market Scope

```ts
export type PageMarketScope = "shared" | "market_specific";
```

Rules:

```text
Shared page:
  marketScope = shared
  marketCode = null
  allowedMarkets = null or explicit list

Market-specific page:
  marketScope = market_specific
  marketCode = required
  allowedMarkets = null
```

Lookup order:

```text
1. Market-specific override:
   tenant + marketCode + locale + path

2. Shared fallback:
   tenant + shared + locale + path

3. No page:
   apply PageAvailabilityPolicy
```

## 9.6 Database Constraints

```sql
CREATE UNIQUE INDEX pages_shared_unique
ON pages (tenant_id, locale, path)
WHERE market_scope = 'shared';

CREATE UNIQUE INDEX pages_market_specific_unique
ON pages (tenant_id, locale, path, market_code)
WHERE market_scope = 'market_specific';

ALTER TABLE pages
ADD CONSTRAINT pages_market_scope_check
CHECK (
  (market_scope = 'shared' AND market_code IS NULL)
  OR
  (market_scope = 'market_specific' AND market_code IS NOT NULL)
);
```

## 9.7 Publish and Approval Model

Use two independent states:

```text
Strapi document state:
  draft | published

Platform review state:
  in_progress | pending_review | approved | rejected
```

Publish rule:

```text
A page can be published only when:
  reviewStatus = approved
  AND Strapi publish action is invoked through the approved BFF workflow.
```

The BFF must own:

```text
- Tenant isolation
- Role checks
- Zod validation
- Puck schema migration
- Risk classification
- Compliance workflow
- Audit log
- Publish permission
```

Normal tenant editors must not directly mutate approval status or bypass the BFF.

---

# 10. Puck Architecture

## 10.1 Puck Responsibilities

Puck stores only:

```text
- Approved block type
- Block instance ID
- Presentation properties
- CTA labels and safe hrefs
- Image/media references
- Strapi document references
- Layout variant selections
```

Puck never stores:

```text
- API endpoints
- tenant secrets
- feature flags
- country/jurisdiction rules
- raw HTML
- arbitrary JavaScript
- arbitrary Tailwind classes
- arbitrary CSS
- copied market prices
- copied fees
- copied transfer limits
- copied KYC rules
```

## 10.2 Block Definition Contract

Every block must be represented once in a shared contract package.

```text
packages/block-contracts/
  hero-banner/
    schema.ts
    types.ts
    risk.ts
    allowed-page-types.ts
    data-requirements.ts
```

Each block definition supplies:

```text
1. TypeScript props type
2. Zod validation schema
3. Risk classification
4. Allowed page types
5. Required data resolver keys
6. Puck editor field mapping
7. RSC-safe renderer mapping
8. Default values
9. Migration functions
10. Test fixtures
```

This avoids drift between:

```text
Puck fields
Zod schemas
Renderer props
Data resolvers
Compliance rules
```

## 10.3 V1 Approved Blocks

```text
HeroBanner
SectionHeading
FeatureGrid
ImageTextSplit
StatsBar
PriceTickerBar
CoinTable
ProductPromo
SecurityGrid
LogoCloud
Testimonials
FAQ
CTABanner
RichText
Disclaimer
```

Explicitly excluded from V1:

```text
Generic Container
Generic Flex
Generic Columns
Generic Spacer
Generic Button
Generic Card
Generic Tabs
Navbar block
Footer block
Custom HTML
Custom CSS
Arbitrary Tailwind input
Custom scripts
```

## 10.4 Shared Chrome Outside Puck

```text
TenantNavbar
TenantFooter
TenantShell
Dev ribbon
Compliance notices
Country switcher
Cookie consent
KYC overlays
Modal and toast roots
```

These are tenant-shell concerns, never page-body Puck blocks.

## 10.5 Server and Editor Package Split

```text
packages/
  puck-contracts/       # Types, Zod, migrations, risk
  puck-renderer/        # RSC-safe public renderer only
  puck-editor/          # Admin-only Puck editor config and custom fields
```

Public website import rule:

```text
tenant-web may import:
  puck-contracts
  puck-renderer

tenant-web must never import:
  puck-editor
  Puck editor UI
  admin-only packages
```

## 10.6 Server-First Config Creation

```ts
export function createPageConfig(
  runtime: RuntimeContext,
  blockData: BlockData,
) {
  return {
    components: {
      ProductPromo: {
        render: createProductPromoBlock(runtime),
      },
    },
  };
}
```

Public blocks receive runtime at configuration creation time.

Public blocks must not depend on client context hooks.

Client context is allowed only for client islands:

```text
Country switcher
Live ticker updater
Account menu
Cookie consent
KYC modal
Region suggestion modal
```

## 10.7 FAQ and Public Navigation

For SEO-facing FAQ output:

```text
Use native details/summary semantics by default.
```

For public navigation:

```text
All crawlable destinations must be present as server-rendered anchor elements.
A button may control submenu visibility, but it must not be the only route mechanism.
```

---

# 11. Block Data and Market API Layer

## 11.1 Block Data Flow

```text
Puck JSON
  says what to display.

RuntimeContext
  says what market, policies, and capabilities apply.

Block data resolver
  fetches safe, normalized view models.

Renderer
  decides how to present the approved data.
```

## 11.2 Batch Resolution

Never allow every block to independently call APIs.

```text
1. Inspect Puck page tree.
2. Collect data requirements from visible blocks.
3. Batch requests by provider and market.
4. Resolve normalized view models.
5. Pass blockData into createPageConfig().
```

Example:

```text
PriceTickerBar + CoinTable
  → one market snapshot request where possible

Two product blocks
  → one capability snapshot already in RuntimeContext

Three FAQ blocks
  → one content lookup for required FAQ groups
```

## 11.3 Market Data Rules

```text
Supported pairs
  Resolved through MarketDataProvider using tenant + market.

Default pair
  Priority:
  1. URL pair
  2. User’s last valid pair
  3. MarketProfile default pair
  4. First allowed supported pair

Transfer currencies
  Resolved using tenant + market + product + authenticated user context.

Puck block inputs
  May select category or display variant.
  Must not directly hardcode unsupported pairs or transfer currencies.
```

## 11.4 View Models

UI blocks receive normalized view models only.

```ts
export type MarketRowViewModel = {
  symbol: string;
  displayName: string;
  href: string;
  iconUrl?: string;
  price: string;
  change24h: {
    value: number;
    formatted: string;
    direction: "up" | "down" | "flat";
  };
};
```

No block may receive raw exchange API responses.

---

# 12. Shell Slots and Overlay Policy

## 12.1 Shell Slots

```text
TenantShell
  - beforeHeader
  - afterHeader
  - beforeMain
  - main
  - afterMain
  - beforeFooter
  - overlayRoot
  - modalRoot
  - toastRoot
```

## 12.2 Overlay Instruction

```ts
export type OverlayInstruction = {
  id: string;

  type:
    | "kyc_required"
    | "region_notice"
    | "maintenance"
    | "cookie_consent"
    | "app_download"
    | "age_gate";

  slot: "afterHeader" | "beforeMain" | "overlayRoot";

  priority: number;
  blocking: boolean;

  conditions: {
    markets?: string[];
    routes?: string[];
    authenticated?: boolean;
    capability?: string;
  };
};
```

## 12.3 Priority Order

```text
1. Critical compliance notice
2. KYC blocking state
3. Maintenance notice
4. Country selection suggestion
5. Cookie consent
6. Marketing promotion
```

The overlay resolver must:

```text
- Evaluate all conditions server-side where possible.
- Produce a sorted overlay list.
- Ensure only one blocking overlay is active.
- Preserve dismissals using safe client storage or signed cookies.
- Prevent individual features from mounting unmanaged popups.
```

## 12.4 Development Ribbon

```text
Development ribbon is compile-time environment controlled.
It must never render in production builds.
```

---

# 13. Page Availability Policy

```ts
export type PageAvailabilityPolicy = {
  pageType: string;

  allowedMarkets?: string[];
  blockedMarkets?: string[];

  requiredCapabilities?: string[];

  requiredUserState?: {
    authenticated?: boolean;
    kycLevel?: "basic" | "advanced";
  };

  behaviorWhenUnavailable:
    | "not_found"
    | "redirect_home"
    | "show_region_notice"
    | "show_coming_soon";
};
```

Evaluation order:

```text
1. Does the page exist for this tenant/market/locale/path?
2. Is page market scope valid?
3. Is page type allowed for this market?
4. Are required public capabilities visible?
5. Does the page require authenticated or KYC state?
6. Apply declared unavailable behavior.
```

This prevents hidden-but-reachable pages such as:

```text
/futures
/earn
/staking
/launchpad
/referral
/institutional
```

---

# 14. SEO Architecture

## 14.1 Effective SEO Composition

```text
Tenant SEO defaults
+ Market SEO policy
+ Page SEO override
+ MarketRouteResolver-generated canonical URL
= Effective SEO policy
```

```ts
export type EffectiveSeoPolicy = {
  title: string;
  description?: string;
  canonicalUrl: string;
  robots: "index,follow" | "noindex,nofollow";
  hreflang: Array<{
    locale: string;
    href: string;
  }>;
  structuredData: unknown[];
};
```

## 14.2 Canonical Rule

Canonical URLs must be generated through `MarketRouteResolver.buildUrl()`.

Manual canonical overrides:

```text
- Allowed only for controlled exceptions.
- Must be validated against allowed tenant domains.
- Must never cross tenant boundaries.
- Must never bypass the selected market resolver.
```

## 14.3 Robots and Sitemaps

For path-market routing:

```text
domain.com/robots.txt
domain.com/sitemap.xml
domain.com/sitemaps/ae/en.xml
domain.com/sitemaps/in/en.xml
```

Rules:

```text
robots.txt:
  Stable per host.
  Never varies by cookie, IP, or browser location.

sitemap.xml:
  Sitemap index.

market sitemap:
  Includes only published, indexable, market-allowed,
  locale-allowed, canonical routes.

preview routes:
  Excluded from sitemap.
  Always noindex,nofollow.
```

## 14.4 Metadata Rules

Every public page must server-render:

```text
- title
- meta description
- canonical
- robots policy
- Open Graph metadata
- locale/hreflang links where relevant
- structured data where applicable
- primary heading
- primary navigation anchors
- visible page content
```

---

# 15. CSP, Vendor Scripts, and Consent

## 15.1 Two CSP Modes

```text
Public SEO pages:
  Static/ISR-compatible policy.
  No dynamic inline scripts.
  No per-request nonce requirement.
  Edge-safe policy manifest.

Admin and authenticated exchange surfaces:
  May use stricter dynamic CSP/nonces where required.
  Must not share public-page caching assumptions.
```

## 15.2 Edge-Safe CSP Manifest

Generate validated deploy-time manifests:

```text
config/.generated/
  csp-manifest.json
  vendor-manifest.json
  route-policy-manifest.json
```

The edge proxy/middleware:

```text
1. Resolves market from host/path.
2. Reads generated policy manifest.
3. Applies headers.
4. Does not call Strapi.
5. Does not call control plane.
6. Does not call a remote feature flag API.
```

## 15.3 CSP Baseline

Public pages should include restrictive directives such as:

```text
default-src 'self'
object-src 'none'
base-uri 'self'
frame-ancestors 'self'
form-action 'self'
```

Market-specific policies add only approved sources:

```text
script-src
connect-src
img-src
font-src
style-src
media-src
frame-src
worker-src
```

## 15.4 Vendor Registry

Vendor configuration must be declarative.

```ts
export type VendorDefinition = {
  id: string;

  category:
    | "essential"
    | "analytics"
    | "marketing"
    | "support";

  allowedTenants?: string[];
  allowedMarkets: string[];
  allowedRoutes?: string[];

  scriptOrigins: string[];
  connectOrigins: string[];
  imageOrigins?: string[];
  frameOrigins?: string[];

  requiresConsent: boolean;
};
```

Rules:

```text
- Puck blocks cannot add scripts.
- Tenants cannot paste arbitrary JavaScript.
- Vendor registry drives both script rendering and CSP allowlists.
- Non-essential vendors require consent.
- Vendor scripts load only on required routes/layouts.
- Disabled vendor means no script output and no CSP allowlist.
```

---

# 16. Caching and Revalidation

## 16.1 Cache Contract

| Data                | Cache Key                               |        TTL | Invalidation             |
| ------------------- | --------------------------------------- | ---------: | ------------------------ |
| Tenant config       | `tenant:{code}:config`                  |   5–15 min | Tenant config publish    |
| MarketProfile       | `tenant:{code}:market:{market}`         |  15–60 min | Market profile update    |
| Public capabilities | `tenant:{code}:market:{market}:caps`    | 30–120 sec | Capability policy update |
| SEO defaults        | `tenant:{code}:market:{market}:seo`     |   5–15 min | SEO config publish       |
| Vendor policy       | `tenant:{code}:market:{market}:vendors` |   5–15 min | Vendor policy publish    |
| CSP policy          | `tenant:{code}:market:{market}:csp`     |   5–15 min | Security policy publish  |
| Market snapshot     | `tenant:{code}:market:{market}:prices`  |   2–30 sec | Market refresh           |
| User entitlement    | request/action scoped                   |          0 | Account/KYC change       |

## 16.2 Cache Rules

```text
Public capabilities may be briefly stale for presentation.

Public capabilities must never authorize:
- trading
- withdrawals
- deposits
- KYC approval
- leverage
- account access
- custody actions

Backend authorization must always use current user/account data.
```

## 16.3 Revalidation Webhooks

Webhook receiver requirements:

```text
- HMAC signature validation
- Timestamp validation
- Replay protection using event ID
- Idempotent processing
- Tenant/market/path validation
- Structured audit log
- Failure alerts and retries
```

Revalidation behavior:

```text
Normal editorial update:
  Invalidate content tag.

Tenant nav/footer/theme update:
  Invalidate tenant-level tag.

Urgent legal/compliance update:
  Invalidate relevant tags.
  Revalidate exact route/path.
```

---

# 17. Preview Architecture

Preview requirements:

```text
- Short-lived signed preview token.
- Token scoped to tenant + page document + draft revision.
- Reads draft content only.
- No cache.
- noindex,nofollow.
- Separate preview headers.
- No analytics or marketing vendor scripts.
- Token cannot access another tenant’s content.
- Preview URL expires and supports revocation.
```

Preview must not share public ISR cache keys.

---

# 18. Content Governance, RBAC, and Compliance

## 18.1 Roles

```text
Platform Super Admin
Platform Operations
Tenant Owner
Tenant Admin
Marketing Editor
Content Editor
Compliance Reviewer
Developer / Theme Maintainer
Read-only Auditor
```

## 18.2 Content Risk Classes

```text
Low:
  SectionHeading
  FeatureGrid
  ImageTextSplit
  FAQ
  LogoCloud

Medium:
  HeroBanner
  CTABanner
  StatsBar
  Testimonials

High:
  ProductPromo
  SecurityGrid
  Disclaimer
  Fees
  Earn/staking claims
  Futures/leverage content
  Security/regulatory claims
```

## 18.3 Publish Flow

```text
Editor saves Puck draft
  → BFF validates tenant and role
  → migrate Puck schema
  → validate every block with Zod
  → validate URLs/media/document references
  → calculate highest page risk
  → update review status
  → write Strapi draft
  → write immutable audit event

Reviewer approves
  → BFF verifies permission
  → Strapi publishes
  → webhook invalidates caches
  → page becomes public
```

## 18.4 Rich Text and Media Security

```text
Rich text:
  Structured/sanitized content only.
  No script tags, iframes, inline event handlers, or unsafe embeds.

Media:
  Use approved storage origins.
  Restrict image types and dimensions.
  Validate SVG handling.
  Use generated image variants where possible.
  Store stable Strapi documentId references.
```

---

# 19. Source Handover and Tenant Export

## 19.1 Delivery Models

```text
Managed white-label
  You host and operate.
  Client receives configuration access, not source.

Dedicated deployment
  Dedicated tenant infrastructure.
  You retain source ownership unless separately contracted.

Full source handover
  Client receives tenant-specific runtime source,
  licensed packages, content export, infrastructure templates,
  local provider configuration, and documentation.
```

## 19.2 Export Contents

```text
apps/
  web/
  admin/
  cms/

packages/
  ui-core/
  ui-public/
  puck-contracts/
  puck-renderer/
  puck-editor/              only when licensed
  provider-contracts/
  provider-local/
  runtime-context/
  capability-engine/
  market-data/
  block-data/
  shell-slots/
  seo-policy/
  security-policy/
  vendor-registry/
  market-routing/
  strapi-client/
  tenant-config/

config/
  tenant.json
  markets/
  vendors/
  csp/
  overlays/
  feature-policies/

strapi-export/
  content types
  components
  database export
  media manifest
  media
  roles and permissions
  import script

infrastructure/
  Terraform
  Docker
  CI templates
  environment template
```

## 19.3 Export Must Exclude

```text
Platform control plane
Tenant provisioning
Internal admin
Cross-tenant audit logs
Other tenants’ content
Other tenants’ configuration
Master secrets
Custody/signing systems
Risk engine
Fraud models
Internal compliance rules
Platform-only proprietary packages
```

## 19.4 Export CLI

```bash
pnpm tenant:export \
  --tenant cryptodemo \
  --mode full-source \
  --output ./dist/cryptodemo-instance
```

Export steps:

```text
1. Freeze tenant configuration revision.
2. Run all page and content migrations.
3. Export only tenant-owned Strapi content/media/roles.
4. Generate market configuration files.
5. Generate local provider composition.
6. Replace platform composition with local composition.
7. Copy allowed packages and deliverable applications.
8. Generate CSP/vendor/overlay edge manifests.
9. Generate Terraform, Docker, and CI templates.
10. Generate SBOM and third-party notices.
11. Run license compatibility gate.
12. Generate INTEGRATION_REPORT.md.
13. Run isolated build, typecheck, test suite, and smoke deployment.
14. Generate release manifest and checksums.
```

## 19.5 Integration Report

Every export must include:

```text
INTEGRATION_REPORT.md
```

It must state:

```text
- Integration name
- Included, adapter-only, excluded, or placeholder status
- Required client credentials
- Required endpoint configuration
- Required webhook configuration
- Required client vendor contract
- Fail-closed behavior when not configured
```

## 19.6 Licensing Gate

Export fails for blocked licenses.

```json
{
  "allowed": [
    "MIT",
    "Apache-2.0",
    "BSD-2-Clause",
    "BSD-3-Clause",
    "ISC"
  ],
  "reviewRequired": [
    "LGPL-2.1",
    "LGPL-3.0",
    "MPL-2.0"
  ],
  "blocked": [
    "GPL-2.0",
    "GPL-3.0",
    "AGPL-3.0"
  ]
}
```

---

# 20. Monorepo Structure

```text
openbuilder/
├── platform/
│   ├── control-plane/
│   ├── tenant-provisioning/
│   ├── compliance-workflow/
│   ├── internal-admin/
│   ├── audit-log-service/
│   ├── managed-provider-composition/
│   └── tenant-export-cli/
│
├── deliverables/
│   ├── tenant-web/
│   ├── tenant-admin/
│   ├── tenant-cms/
│   ├── local-provider-composition/
│   ├── tenant-config-template/
│   └── tenant-infra-template/
│
├── packages/
│   ├── provider-contracts/
│   ├── provider-local/
│   ├── runtime-context/
│   ├── capability-engine/
│   ├── market-data/
│   ├── block-contracts/
│   ├── block-data/
│   ├── shell-slots/
│   ├── seo-policy/
│   ├── security-policy/
│   ├── vendor-registry/
│   ├── market-routing/
│   ├── ui-core/
│   ├── ui-public/
│   ├── puck-contracts/
│   ├── puck-renderer/
│   ├── puck-editor/
│   ├── strapi-client/
│   └── tenant-config/
│
├── deployment-composition/
│   ├── managed/
│   └── local/
│
├── turbo.json
├── package.json
└── .env.example
```

---

# 21. MVP Vertical Slice

The MVP must prove the architecture before adding all blocks and integrations.

## 21.1 MVP Scope

```text
1. Provider contracts and local provider implementations.
2. Managed/local provider composition package.
3. Tenant, MarketProfile, Page, Template, and SEO models in Strapi.
4. PostgreSQL production schema and partial unique indexes.
5. PathMarketRouteResolver.
6. Optional catch-all public route.
7. RuntimeContext resolution.
8. TenantShell with server-rendered navigation and footer.
9. HeroBanner, FAQ, and ProductPromo blocks.
10. Puck editor save flow through BFF.
11. Shared page plus market-specific override lookup.
12. Cached public capability snapshots.
13. PageAvailabilityPolicy.
14. Dynamic metadata, robots, sitemap index, and market sitemaps.
15. Edge-safe CSP/vendor manifest generation.
16. Country switcher route mapping.
17. Tenant export using LocalRuntimeConfigProvider.
18. AE/IN differential rendering proof.
```

## 21.2 Required AE/IN Demonstration

Use identical Puck homepage JSON.

```text
AE:
  Futures promo hidden.
  UAE legal disclaimer.
  UAE market pairs.
  UAE vendor policy.
  UAE API/WebSocket CSP origins.
  UAE sitemap routes.

IN:
  Futures visible but KYC-gated.
  India legal disclaimer.
  India market pairs.
  India vendor policy.
  India API/WebSocket CSP origins.
  India sitemap routes.
```

The demonstration passes only when:

```text
One page JSON
+ one tenant
+ two MarketProfiles
+ two policy/capability snapshots
=
two correct server-rendered market experiences
without page duplication or code fork.
```

---

# 22. Post-MVP Delivery Phases

## Phase 1 — Foundation

```text
- Monorepo boundaries
- Provider contracts
- Local provider implementations
- PostgreSQL and Strapi models
- Route resolver
- Runtime context
- Cache adapter
- Deployment composition
```

## Phase 2 — Public Rendering

```text
- Tenant shell
- SSR-safe navigation
- SEO metadata
- Page lookup and market fallback
- Puck renderer
- Hero, FAQ, ProductPromo
- Page availability handling
```

## Phase 3 — Runtime Policies

```text
- Capability snapshot store
- Market data gateway
- Pair/default-pair/transfer-currency resolvers
- Vendor registry
- CSP manifest pipeline
- Overlay policy engine
- Country switcher
```

## Phase 4 — Authoring and Governance

```text
- Puck editor
- Block field configuration
- Template browser
- Strapi external data selectors
- BFF validation
- Risk classification
- Compliance approval
- Preview URLs
- Audit log
```

## Phase 5 — Full Block Registry

```text
- Remaining 12 approved blocks
- Batch data resolvers
- Live data islands
- Responsive behavior
- Dark/light tenant themes
- Accessibility pass
```

## Phase 6 — Source Handover

```text
- Export CLI
- Content/media export
- Local provider composition
- Infrastructure generation
- License gate
- SBOM
- Integration report
- Isolated deployment test
```

## Phase 7 — Hardening

```text
- Penetration testing
- CSP validation
- Tenant isolation tests
- Performance budget
- Failover testing
- Backup and restore drills
- Cache invalidation drills
- Export reproducibility tests
```

---

# 23. CI, Security, and Acceptance Tests

## 23.1 Build and Quality Checks

```bash
turbo build
turbo typecheck
turbo lint
turbo test
```

## 23.2 Dependency Boundary Checks

Fail CI when:

```text
tenant-web imports platform/
tenant-admin imports platform/ directly
public app imports puck-editor
public app imports admin-only packages
packages import platform/
export output contains platform imports
```

## 23.3 SSR HTML Checks

For each public route, test raw HTML contains:

```text
- primary navigation anchor links
- title and canonical
- H1
- hero content
- FAQ question and answer text
- page content
- no Puck editor UI
- no admin controls
```

## 23.4 Security Checks

```text
- Unknown Puck block rejected.
- Unsafe URL rejected.
- javascript: URL rejected.
- Raw HTML/script/iframe rejected.
- Media origin rejected when unapproved.
- Cross-tenant Strapi document reference rejected.
- Page market-scope database constraint enforced.
- Preview token cannot access other tenant or expired draft.
- Webhook signature/replay validation enforced.
- Local entitlement provider fails closed.
```

## 23.5 Differential Rendering Checks

Using the same Puck JSON:

```text
AE and IN must differ correctly in:
- navigation
- ProductPromo state
- disclaimer
- supported pairs
- CSP connect-src
- vendor scripts
- sitemap membership
- canonical/hreflang output
```

## 23.6 Source Handover Checks

```text
- Exported tenant builds in a clean environment.
- Exported tenant runs with local providers.
- No platform import exists in output.
- No other tenant data exists in output.
- SBOM is generated.
- License policy passes.
- Integration report is complete.
- Client secrets are absent.
- Fresh deployment passes smoke tests.
```

---

# 24. Final Definition of Done

The platform is ready for commercial tenant onboarding only when all statements below are true:

```text
A marketing editor can create a page using approved Puck blocks.

The page is stored as validated, versioned Puck JSON in Strapi.

The same page renders server-side with crawlable content and links.

The same page can render differently by market without duplication.

Feature decisions are cached for public presentation but never authorize financial actions.

Country-specific APIs are routed through provider adapters, not directly by UI components.

robots, sitemaps, metadata, canonical URLs, CSP, and vendor scripts are market-aware.

All popup and mount behavior is governed through TenantShell slots and overlay policy.

Public app bundles contain no editor dependencies.

Tenant source export produces a clean, standalone, client-deployable instance.

Exported clients receive only tenant-specific runtime code, content, configuration, and licensed packages.

No client receives other tenants’ data, platform control plane, master secrets, custody systems, risk engine, or internal operations tooling.
```

# Final Locked Decision

```text
Build an opinionated, server-first, market-aware exchange-site builder.

Do not build a generic drag-and-drop website maker.

Puck controls approved page composition.
Strapi controls content lifecycle.
Providers control runtime decisions.
Next.js renders the experience.
The exchange backend authorizes financial actions.
Tenant exports replace providers, not architecture.
```
