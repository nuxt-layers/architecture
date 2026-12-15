# Artefact catalogue

> **Summary:** Lists the approved software artefacts and links to their designs and descriptors.

The [generated architecture index](architecture-index.json) lets development tools find artefacts, their identifiers and relationships. The [Artefact Definition](artefact-definition.md) defines the descriptor and classification rules. The [document hierarchy](../README.md#which-document-wins) determines which requirements take precedence. Inclusion in the catalogue or index does not prove implementation readiness.

## Approved capability awaiting conceptual design

| Artefact | Type | Proposed classification | Conceptual design proforma |
|---|---|---|---|
| `policy` | capability | foundation | [Policy](capabilities/policy/capability-record.md) |

The [Policy capability decision](decisions/ADR-0018-policy-governance-and-commercial-entitlements.md#policy-capability-boundary) approves this reusable responsibility. Registration in the canonical inventory and generated index requires its complete human-accepted conceptual specification and descriptor; the proforma is not a design acceptance or implementation claim.

## Canonical inventory

| Artefact | Type | Classification | Design | Descriptor |
|---|---|---|---|---|
| `accounting` | capability | domain | [Design](capabilities/accounting/capability-record.md) | [Descriptor](capabilities/accounting/artefact.json) |
| `api-gateway` | composition | technical | [Design](compositions/api-gateway/compositions-record.md) | [Descriptor](compositions/api-gateway/artefact.json) |
| `assessment` | capability | domain | [Design](capabilities/assessment/capability-record.md) | [Descriptor](capabilities/assessment/artefact.json) |
| `asset` | capability | domain | [Design](capabilities/asset/capability-record.md) | [Descriptor](capabilities/asset/artefact.json) |
| `attendance` | capability | domain | [Design](capabilities/attendance/capability-record.md) | [Descriptor](capabilities/attendance/artefact.json) |
| `audit` | capability | platform | [Design](capabilities/audit/capability-record.md) | [Descriptor](capabilities/audit/artefact.json) |
| `authentication` | capability | foundation | [Design](capabilities/authentication/capability-record.md) | [Descriptor](capabilities/authentication/artefact.json) |
| `authorisation` | capability | foundation | [Design](capabilities/authorisation/capability-record.md) | [Descriptor](capabilities/authorisation/artefact.json) |
| `billing` | capability | domain | [Design](capabilities/billing/capability-record.md) | [Descriptor](capabilities/billing/artefact.json) |
| `booking` | capability | domain | [Design](capabilities/booking/capability-record.md) | [Descriptor](capabilities/booking/artefact.json) |
| `caching` | service | foundation | [Design](services/caching/services-record.md) | [Descriptor](services/caching/artefact.json) |
| `checkout` | capability | domain | [Design](capabilities/checkout/capability-record.md) | [Descriptor](capabilities/checkout/artefact.json) |
| `clock` | service | foundation | [Design](services/clock/services-record.md) | [Descriptor](services/clock/artefact.json) |
| `comments-engine` | capability | platform | [Design](capabilities/comments-engine/capability-record.md) | [Descriptor](capabilities/comments-engine/artefact.json) |
| `configuration` | capability | foundation | [Design](capabilities/configuration/capability-record.md) | [Descriptor](capabilities/configuration/artefact.json) |
| `content-editor` | presentation | presentation | [Design](presentation/content-editor/presentation-record.md) | [Descriptor](presentation/content-editor/artefact.json) |
| `content-security` | service | platform | [Design](services/content-security/services-record.md) | [Descriptor](services/content-security/artefact.json) |
| `course` | capability | domain | [Design](capabilities/course/capability-record.md) | [Descriptor](capabilities/course/artefact.json) |
| `credentials` | capability | domain | [Design](capabilities/credentials/capability-record.md) | [Descriptor](capabilities/credentials/artefact.json) |
| `cryptographic` | library | foundation | [Design](libraries/cryptographic/stateless-library-record.md) | [Descriptor](libraries/cryptographic/artefact.json) |
| `employment` | capability | domain | [Design](capabilities/employment/capability-record.md) | [Descriptor](capabilities/employment/artefact.json) |
| `enrolment` | capability | domain | [Design](capabilities/enrolment/capability-record.md) | [Descriptor](capabilities/enrolment/artefact.json) |
| `error-normalisation` | library | technical | [Design](libraries/error-normalisation/stateless-library-record.md) | [Descriptor](libraries/error-normalisation/artefact.json) |
| `events` | capability | domain | [Design](capabilities/events/capability-record.md) | [Descriptor](capabilities/events/artefact.json) |
| `export` | library | technical | [Design](libraries/export/stateless-library-record.md) | [Descriptor](libraries/export/artefact.json) |
| `facility` | capability | domain | [Design](capabilities/facility/capability-record.md) | [Descriptor](capabilities/facility/artefact.json) |
| `federation` | service | technical | [Design](services/federation/services-record.md) | [Descriptor](services/federation/artefact.json) |
| `file-library` | library | technical | [Design](libraries/file-library/stateless-library-record.md) | [Descriptor](libraries/file-library/artefact.json) |
| `gallery` | presentation | presentation | [Design](presentation/gallery/presentation-record.md) | [Descriptor](presentation/gallery/artefact.json) |
| `gaming` | composition | presentation | [Design](compositions/gaming/compositions-record.md) | [Descriptor](compositions/gaming/artefact.json) |
| `help` | presentation | presentation | [Design](presentation/help/presentation-record.md) | [Descriptor](presentation/help/artefact.json) |
| `iam-integration` | composition | foundation | [Design](compositions/iam-integration/compositions-record.md) | [Descriptor](compositions/iam-integration/artefact.json) |
| `identity` | capability | foundation | [Design](capabilities/identity/capability-record.md) | [Descriptor](capabilities/identity/artefact.json) |
| `integrations` | service | platform | [Design](services/integrations/services-record.md) | [Descriptor](services/integrations/artefact.json) |
| `inventory` | capability | domain | [Design](capabilities/inventory/capability-record.md) | [Descriptor](capabilities/inventory/artefact.json) |
| `invoice` | capability | domain | [Design](capabilities/invoice/capability-record.md) | [Descriptor](capabilities/invoice/artefact.json) |
| `job` | capability | domain | [Design](capabilities/job/capability-record.md) | [Descriptor](capabilities/job/artefact.json) |
| `legal-compliance` | capability | foundation | [Design](capabilities/legal-compliance/capability-record.md) | [Descriptor](capabilities/legal-compliance/artefact.json) |
| `localisation` | capability | platform | [Design](capabilities/localisation/capability-record.md) | [Descriptor](capabilities/localisation/artefact.json) |
| `location` | capability | platform | [Design](capabilities/location/capability-record.md) | [Descriptor](capabilities/location/artefact.json) |
| `logging` | service | foundation | [Design](services/logging/services-record.md) | [Descriptor](services/logging/artefact.json) |
| `logistics` | capability | domain | [Design](capabilities/logistics/capability-record.md) | [Descriptor](capabilities/logistics/artefact.json) |
| `mailer` | service | platform | [Design](services/mailer/services-record.md) | [Descriptor](services/mailer/artefact.json) |
| `manufacturing` | capability | domain | [Design](capabilities/manufacturing/capability-record.md) | [Descriptor](capabilities/manufacturing/artefact.json) |
| `marketplace` | capability | domain | [Design](capabilities/marketplace/capability-record.md) | [Descriptor](capabilities/marketplace/artefact.json) |
| `media` | capability | platform | [Design](capabilities/media/capability-record.md) | [Descriptor](capabilities/media/artefact.json) |
| `membership` | capability | domain | [Design](capabilities/membership/capability-record.md) | [Descriptor](capabilities/membership/artefact.json) |
| `message-queue` | service | platform | [Design](services/message-queue/services-record.md) | [Descriptor](services/message-queue/artefact.json) |
| `metadata` | capability | platform | [Design](capabilities/metadata/capability-record.md) | [Descriptor](capabilities/metadata/artefact.json) |
| `moderation` | capability | platform | [Design](capabilities/moderation/capability-record.md) | [Descriptor](capabilities/moderation/artefact.json) |
| `notifications` | service | platform | [Design](services/notifications/services-record.md) | [Descriptor](services/notifications/artefact.json) |
| `observability` | service | platform | [Design](services/observability/services-record.md) | [Descriptor](services/observability/artefact.json) |
| `office` | composition | presentation | [Design](compositions/office/compositions-record.md) | [Descriptor](compositions/office/artefact.json) |
| `order` | capability | domain | [Design](capabilities/order/capability-record.md) | [Descriptor](capabilities/order/artefact.json) |
| `organisation-console` | composition | presentation | [Design](compositions/organisation-console/compositions-record.md) | [Descriptor](compositions/organisation-console/artefact.json) |
| `page-builder` | presentation | presentation | [Design](presentation/page-builder/presentation-record.md) | [Descriptor](presentation/page-builder/artefact.json) |
| `party` | capability | domain | [Design](capabilities/party/capability-record.md) | [Descriptor](capabilities/party/artefact.json) |
| `payment-gateway` | service | domain | [Design](services/payment-gateway/services-record.md) | [Descriptor](services/payment-gateway/artefact.json) |
| `payroll` | capability | domain | [Design](capabilities/payroll/capability-record.md) | [Descriptor](capabilities/payroll/artefact.json) |
| `pricing` | capability | domain | [Design](capabilities/pricing/capability-record.md) | [Descriptor](capabilities/pricing/artefact.json) |
| `privacy` | capability | foundation | [Design](capabilities/privacy/capability-record.md) | [Descriptor](capabilities/privacy/artefact.json) |
| `process` | capability | platform | [Design](capabilities/process/capability-record.md) | [Descriptor](capabilities/process/artefact.json) |
| `product` | capability | domain | [Design](capabilities/product/capability-record.md) | [Descriptor](capabilities/product/artefact.json) |
| `profile` | capability | foundation | [Design](capabilities/profile/capability-record.md) | [Descriptor](capabilities/profile/artefact.json) |
| `project` | capability | platform | [Design](capabilities/project/capability-record.md) | [Descriptor](capabilities/project/artefact.json) |
| `publisher` | capability | platform | [Design](capabilities/publisher/capability-record.md) | [Descriptor](capabilities/publisher/artefact.json) |
| `qualification` | capability | domain | [Design](capabilities/qualification/capability-record.md) | [Descriptor](capabilities/qualification/artefact.json) |
| `quality` | capability | domain | [Design](capabilities/quality/capability-record.md) | [Descriptor](capabilities/quality/artefact.json) |
| `recruitment` | capability | domain | [Design](capabilities/recruitment/capability-record.md) | [Descriptor](capabilities/recruitment/artefact.json) |
| `reporting` | capability | platform | [Design](capabilities/reporting/capability-record.md) | [Descriptor](capabilities/reporting/artefact.json) |
| `reviews` | capability | platform | [Design](capabilities/reviews/capability-record.md) | [Descriptor](capabilities/reviews/artefact.json) |
| `rich-text` | library | technical | [Design](libraries/rich-text/stateless-library-record.md) | [Descriptor](libraries/rich-text/artefact.json) |
| `scheduler` | service | platform | [Design](services/scheduler/services-record.md) | [Descriptor](services/scheduler/artefact.json) |
| `search` | service | platform | [Design](services/search/services-record.md) | [Descriptor](services/search/artefact.json) |
| `seo` | service | platform | [Design](services/seo/services-record.md) | [Descriptor](services/seo/artefact.json) |
| `shop` | composition | presentation | [Design](compositions/shop/compositions-record.md) | [Descriptor](compositions/shop/artefact.json) |
| `shopping-basket` | capability | domain | [Design](capabilities/shopping-basket/capability-record.md) | [Descriptor](capabilities/shopping-basket/artefact.json) |
| `site-hosting` | service | platform | [Design](services/site-hosting/services-record.md) | [Descriptor](services/site-hosting/artefact.json) |
| `storage` | service | platform | [Design](services/storage/services-record.md) | [Descriptor](services/storage/artefact.json) |
| `subscription` | capability | domain | [Design](capabilities/subscription/capability-record.md) | [Descriptor](capabilities/subscription/artefact.json) |
| `task` | capability | platform | [Design](capabilities/task/capability-record.md) | [Descriptor](capabilities/task/artefact.json) |
| `template-engine` | library | technical | [Design](libraries/template-engine/stateless-library-record.md) | [Descriptor](libraries/template-engine/artefact.json) |
| `temporal-gateway` | adapter | technical | [Design](adapters/temporal-gateway/adapters-record.md) | [Descriptor](adapters/temporal-gateway/artefact.json) |
| `theme-manager` | presentation | foundation | [Design](presentation/theme-manager/presentation-record.md) | [Descriptor](presentation/theme-manager/artefact.json) |
| `time-attendance` | capability | domain | [Design](capabilities/time-attendance/capability-record.md) | [Descriptor](capabilities/time-attendance/artefact.json) |
| `todo` | composition | presentation | [Design](compositions/todo/compositions-record.md) | [Descriptor](compositions/todo/artefact.json) |
| `training` | capability | domain | [Design](capabilities/training/capability-record.md) | [Descriptor](capabilities/training/artefact.json) |
| `ui` | presentation | presentation | [Design](presentation/ui/presentation-record.md) | [Descriptor](presentation/ui/artefact.json) |
| `user` | presentation | presentation | [Design](presentation/user/presentation-record.md) | [Descriptor](presentation/user/artefact.json) |
| `uuid-generator` | library | technical | [Design](libraries/uuid-generator/stateless-library-record.md) | [Descriptor](libraries/uuid-generator/artefact.json) |
| `verification` | capability | platform | [Design](capabilities/verification/capability-record.md) | [Descriptor](capabilities/verification/artefact.json) |
| `warehouse` | capability | domain | [Design](capabilities/warehouse/capability-record.md) | [Descriptor](capabilities/warehouse/artefact.json) |
| `workflow` | capability | platform | [Design](capabilities/workflow/capability-record.md) | [Descriptor](capabilities/workflow/artefact.json) |
| `workforce-scheduling` | capability | domain | [Design](capabilities/workforce-scheduling/capability-record.md) | [Descriptor](capabilities/workforce-scheduling/artefact.json) |

## Architecture and infrastructure

These governing and operational specifications are not software artefacts and have no artefact descriptors.

- [application-composition](architecture/application-composition.md)
- [installation-architecture](architecture/installation-architecture.md)
- [artefact-discovery](architecture/artefact-discovery.md)
- [infrastructure](infrastructure/infrastructure/infrastructure-record.md)
- [information](architecture/information.md)
- [persistence](architecture/persistence.md)
- [responsibility-boundaries](architecture/responsibility-boundaries.md)

## Scope and boundary references

Only software artefacts appear in the inventory. Naming an organisational template, specialist variant or host application does not by itself create a capability with new responsibilities. See the relevant designs and architectural models:

| Subject | Authoritative source |
|---|---|
| Organisational positions, appointments and reporting relationships | [Responsibility boundaries](architecture/responsibility-boundaries.md#organisational-positions-appointments-and-reporting-relationships), [Job](capabilities/job/capability-record.md), [Employment](capabilities/employment/capability-record.md) |
| Organisational archetypes and applied configuration | [Organisation Console](compositions/organisation-console/compositions-record.md), [Configuration](capabilities/configuration/capability-record.md) |
| Domain allocations, commercial agreements and establishment | [Responsibility boundaries](architecture/responsibility-boundaries.md) |
| Contract relationships, discovery and actual dependency validation | [Artefact Discovery](architecture/artefact-discovery.md), [Composition Standard](standards/composition-standard.md) |
| Tenant governance and commercial entitlements | [ADR-0017](decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md), [ADR-0018](decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| Metering, usage and application assembly | [Application composition](architecture/application-composition.md) |
| Review integrity and external reputation providers | [Reviews](capabilities/reviews/capability-record.md), [Integrations](services/integrations/services-record.md) |
| Translation and language variants supplied by each artefact | [Localisation](capabilities/localisation/capability-record.md) |

### Inventory exclusions

These names denote functions or specialisations of existing owners, not additional approved artefacts:

| Function or concept | Owner or boundary |
|---|---|
| Image and media libraries; document publishing; blogs | Media; Publisher; Publisher specialisation respectively |
| Workshops | Event or Course specialisation, according to purpose |
| Background scheduling and event transport | Scheduler and Message Queue respectively |
| Personal and tenant administration | Identity and relevant authorised presentation; Profile owns personal data |
| Legal obligation mapping and external connectors | Legal Compliance and Integrations respectively; governed policy management and evaluation follow ADR-0018 |
| Document search | Search |
| General contracts, finance, procurement or usage | Existing domain and resource owners; see the responsibility and application composition models above |

An optional Trustpilot adapter is an Integrations-owned provider adapter, not a required Reviews dependency or necessarily a separate artefact. Reviews does not own personalised product recommendations. Any proposed independent boundary requires architectural approval.

Published compatibility identifiers remain in the owning descriptors and generated index. Changes to published identifiers and contracts require the applicable compatibility and migration approval.
