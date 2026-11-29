# Database Conceptual Model

## 1. Purpose

This document defines the conceptual data model of the Photography Business Platform.

It identifies the major business data concepts, their relationships, and their ownership within the application's Bounded Contexts.

The model translates the approved domain and strategic design into a high-level representation of the information that the system must maintain, without prescribing database tables, columns, data types, keys, or database-specific implementation details.

It establishes the conceptual foundation for the subsequent Logical Data Model and Physical Data Model.

---

## 2. Scope and Modeling Principles

### 2.1 Scope

The conceptual data model covers the persistent business information required to support the responsibilities and workflows of the nine Bounded Contexts.

It identifies:

- Major business data concepts that the system must maintain.
- Relationships and cardinalities between those concepts.
- Ownership of data by Bounded Context.
- Important conceptual constraints and business data dependencies.
- Information shared or referenced across Bounded Contexts.

The model covers the business data required by the platform, including booking, photography sessions, clients, services and packages, payments, invoices, inquiries, portfolio content, business information, and notifications.

The model does not define:

- Database tables, columns, or data types.
- Primary keys, foreign keys, or indexes.
- Database-specific constraints or SQL definitions.
- Physical storage structures or performance optimizations.
- Application-level implementation details or Laravel models.

These concerns will be addressed in the subsequent database design stages.

### 2.2 Modeling Principles

The conceptual data model follows these principles:

#### MP-01: Domain Alignment

The model must reflect the approved business domain, ubiquitous language, and domain design decisions.

Data concepts must represent meaningful business information rather than technical implementation details.

#### MP-02: Bounded Context Data Ownership

Each Bounded Context owns the business data required to fulfill its responsibilities.

A context must not assume ownership of another context's data merely because it needs to reference or use that information.

#### MP-03: Aggregate Consistency Boundaries

Aggregate boundaries defined in Tactical Design must be respected when identifying data ownership and consistency requirements.

Entities and value objects belonging to an Aggregate must not automatically be modeled as independent data ownership units.

#### MP-04: Cross-Context References

Relationships between data owned by different Bounded Contexts must preserve their ownership boundaries.

A context may maintain a reference to information owned by another context, but must not directly depend on its internal data structure.

#### MP-05: Business Relationship Representation

Relationships must reflect actual business associations and their applicable cardinalities.

Optional, mandatory, one-to-one, and one-to-many relationships must be distinguished where the domain provides sufficient information.

#### MP-06: Historical Business Information

The model must account for business information that needs to remain historically accurate even when related information changes over time.

Where required by business rules, historical records must preserve the relevant agreed information rather than relying exclusively on current values.

#### MP-07: Conceptual Independence from Database Technology

The model must remain independent of MySQL-specific implementation decisions.

Database-specific structures and mechanisms must not influence the identification of conceptual business data.

#### MP-08: Avoidance of Unnecessary Duplication

The model should avoid unnecessary duplication of authoritative business information.

Where a context requires a local representation or snapshot of information owned elsewhere, its purpose and ownership must be explicit.

#### MP-09: Progressive Refinement

The conceptual model must provide a stable foundation for the Logical Data Model.

Implementation-level details should be introduced only in the appropriate subsequent design stages.

---

## 3. Data Ownership by Bounded Contexts

Each Bounded Context is the authoritative owner of the business data required to fulfill its responsibilities.

Data ownership determines which context is responsible for creating, maintaining, validating, and protecting a particular piece of business information.

Other Bounded Contexts may consume information through explicitly defined contracts or maintain local references and representations when required. Such access does not transfer ownership of the original information.

### 3.1 Booking Management

**Ownership:**

- Booking information, including its lifecycle and agreed booking details.
- Photography sessions associated with a booking.
- Booking-specific service and package selections.
- Agreed service, package, and pricing information preserved as part of the booking.
- Booking financial snapshots required to evaluate booking-related financial conditions.
- Booking status and booking-related business decisions.

**References and dependencies:**

- Client identity and relevant client information owned by Client Management.
- Service and package definitions owned by Services & Packages.
- Payment confirmation information communicated by Payment Management.
- Invoice information owned by Invoice Management, where required for booking-related workflows.

Booking Management does not own payment records, client master data, service definitions, or invoices.

### 3.2 Payment Management

**Ownership:**

- Payment records and their lifecycle.
- Payment confirmation and rejection decisions.
- Payment-related details, including payment method and recorded amount.
- Refund records and their lifecycle.
- The authoritative financial position derived from confirmed payments, refunds, and applicable booking financial information.

**References and dependencies:**

- Booking identity and the financial information required to associate and evaluate payments.
- Client identity where required for payment-related operations.

Payment Management is the authoritative owner of payment records and payment confirmation decisions. Booking Management may maintain a booking-specific financial snapshot, but that snapshot does not replace the authoritative payment records or financial position.

### 3.3 Client Management

**Ownership:**

- Client records.
- Client contact information and communication details.
- Client-related information maintained independently of individual bookings.

**References and dependencies:**

- Booking references associated with a client.
- Other contextual information required by client-related workflows.

Client Management owns client identity and client master information. Other contexts must not independently modify or maintain competing authoritative client records.

### 3.4 Services & Packages

**Ownership:**

- Service definitions and descriptions.
- Package definitions and their composition.
- Service and package availability and configuration.
- Current service and package pricing information.
- Other business rules governing the definition and offering of services and packages.

**References and dependencies:**

- References to bookings or other business records only where required by its own workflows.

Booking Management may preserve the service, package, and pricing details agreed at the time of booking. These historical booking details do not transfer ownership of the current service and package definitions from Services & Packages.

### 3.5 Invoice Management

**Ownership:**

- Invoice records and their lifecycle.
- Invoice numbering and issuance information.
- Invoice details associated with an individually confirmed payment.
- The payment and cumulative financial information represented on each invoice.
- Historical invoice information required for accurate financial documentation.

**References and dependencies:**

- Payment identity and confirmed payment information supplied by Payment Management.
- Booking identity and relevant booking information supplied by Booking Management.
- Client information required to identify the invoice recipient.

Invoice Management owns invoice records and their issuance. It does not own payment records or determine whether a payment has been confirmed.

### 3.6 Inquiry Management

**Ownership:**

- Inquiry records.
- Inquiry content and submitted contact details.
- Inquiry status and inquiry lifecycle information.
- Information required to manage and respond to inquiries.

**References and dependencies:**

- Relevant service references where an inquiry concerns a particular service.
- Other contextual information required to process an inquiry.

An inquiry is an independent business record. Creating an inquiry does not create a Client record or transfer ownership of its submitted contact details to Client Management.

### 3.7 Portfolio Management

**Ownership:**

- Portfolio items and their descriptive information.
- Portfolio categories and organization.
- References to portfolio media and associated presentation metadata.
- Publication and visibility information for portfolio content.

**References and dependencies:**

- Media storage resources managed by the external File/Image Storage service.
- Service references where portfolio content is associated with a particular service.

Portfolio Management owns the business information and organization of portfolio content. The actual storage and retrieval of media files are handled by the external storage service.

### 3.8 Business Information

**Ownership:**

- Business profile information.
- Business contact information and public communication details.
- Business location and operating information.
- Other general business information presented through the public experience.

**References and dependencies:**

- External resources or configuration required to present business information.

Business Information is the authoritative owner of general business profile data. Such information must not be duplicated as independently maintained authoritative data in other contexts.

### 3.9 Notification Management

**Ownership:**

- Notification records and their lifecycle.
- Notification recipients and delivery-related information required by the platform.
- Notification content or template references.
- Delivery status and delivery attempt information.
- Information required to track notification processing and outcomes.

**References and dependencies:**

- Business events and relevant data supplied by other Bounded Contexts.
- External Email Service delivery capabilities.

Notification Management owns notification processing and tracking. It does not own the business records that trigger notifications, such as bookings, payments, or invoices.

### 3.10 Ownership Summary

| Bounded Context | Authoritative Business Data |
|---|---|
| Booking Management | Bookings, photography sessions, agreed booking details, booking financial snapshots |
| Payment Management | Payments, payment confirmations, refunds, authoritative financial position |
| Client Management | Client records and client master information |
| Services & Packages | Service definitions, package definitions, composition, and current pricing |
| Invoice Management | Invoice records, issuance, and historical invoice information |
| Inquiry Management | Inquiry records, submitted inquiry details, and inquiry lifecycle |
| Portfolio Management | Portfolio content, organization, and publication information |
| Business Information | Business profile and public business information |
| Notification Management | Notification records, delivery tracking, and processing information |

This ownership definition establishes the authoritative source for each category of business information. It does not prescribe database tables, physical storage boundaries, or direct database relationships between Bounded Contexts.

---

## 4. Conceptual Data Entities

This section identifies the major business data entities that must be represented in the conceptual data model.

An entity is included when it represents a meaningful business concept with an identity, lifecycle, or independently relevant existence within its owning Bounded Context.

The entities listed below represent conceptual business data, not proposed database tables or Laravel models.

Internal Aggregate entities, Value Objects, domain events, and technical representations are not automatically treated as independent conceptual entities.

### 4.1 Booking Management

| Conceptual Entity | Description |
|---|---|
| Booking | Represents a client's booking arrangement with the photography business, including its lifecycle and agreed terms. |
| Photography Session | Represents an individual photography session associated with a booking, with its own scheduled date, time, location, and completion status. |
| Booking Service Selection | Represents one direct selection of a Service within a Booking. Each selection is a distinct booking item, even when the same Service is selected multiple times. |
| Booking Package Selection | Represents one selection of a Package within a Booking. Each selection is a distinct booking item, even when the same Package is selected multiple times. |

**Additional conceptual information:**

- Agreed booking details preserve the services, packages, and pricing terms accepted for the booking.
- Booking financial snapshot represents the financial information maintained by Booking Management for booking-related decisions.
- Each Booking Service Selection and Booking Package Selection preserves its relevant agreed information independently.

These selections are part of the Booking Aggregate and do not establish independent Aggregate Roots.

Booking financial snapshot and other booking-specific representations remain parts of Booking information rather than independent business entities.

### 4.2 Payment Management

| Conceptual Entity | Description |
|---|---|
| Payment | Represents a payment associated with a booking, including its amount, method, and confirmation lifecycle. |
| Refund | Represents a refund associated with a payment and its refund lifecycle. |

**Additional conceptual information:**

- Financial Position represents the authoritative financial view derived from confirmed payments, refunds, and relevant booking financial information.

- Financial Position is a derived representation owned by Payment Management. It is not treated as an independent transactional business entity in this conceptual model.

### 4.3 Client Management

| Conceptual Entity | Description |
|---|---|
| Client | Represents a person or party that has become a client through submitting a booking request. |

Client contact details and other client attributes are information belonging to Client, not separate conceptual entities.

### 4.4 Services & Packages

| Conceptual Entity | Description |
|---|---|
| Service | Represents a photography or related service offered by the business. |
| Package | Represents an offering composed of one or more services under defined commercial terms. |

The composition of a Package is represented as a business relationship between Package and Service rather than as an independently identified conceptual entity.

### 4.5 Invoice Management

| Conceptual Entity | Description |
|---|---|
| Invoice | Represents an issued financial document associated with an individually confirmed payment and its related booking. |

Invoice details, including the payment information and cumulative financial figures represented on the invoice, are part of the historical invoice record and do not require separate conceptual entities at this stage.

### 4.6 Inquiry Management

| Conceptual Entity | Description |
|---|---|
| Inquiry | Represents an inquiry submitted by a visitor about the photography business, its services, or other relevant matters. |

Submitted contact details and inquiry content are information belonging to Inquiry. An Inquiry does not imply the existence of a Client.

### 4.7 Portfolio Management

| Conceptual Entity | Description |
|---|---|
| Portfolio Item | Represents a published or publishable photography work presented as part of the business portfolio. |
| Portfolio Category | Represents a classification used to organize portfolio items. |

Portfolio media files are externally stored resources. Their storage objects are not treated as business entities owned by Portfolio Management.

### 4.8 Business Information

| Conceptual Entity | Description |
|---|---|
| Business Profile | Represents the general identity and public-facing information of the photography business. |

Contact details, location, and operating information are attributes or components of Business Profile unless subsequent domain analysis establishes an independent identity or lifecycle for any of them.

### 4.9 Notification Management

| Conceptual Entity | Description |
|---|---|
| Notification | Represents a notification generated in response to a relevant business event or application workflow, including its recipient and delivery lifecycle. |

Notification content, delivery attempts, and delivery status are information associated with Notification. They are not identified as independent conceptual business entities at this stage.

### 4.10 Conceptual Entity Inventory

The following inventory consolidates the entities identified across the nine Bounded Contexts.

| Bounded Context | Conceptual Entities |
|---|---|
| Booking Management | Booking, Photography Session, Booking Service Selection, Booking Package Selection |
| Payment Management | Payment, Refund |
| Client Management | Client |
| Services & Packages | Service, Package |
| Invoice Management | Invoice |
| Inquiry Management | Inquiry |
| Portfolio Management | Portfolio Item, Portfolio Category |
| Business Information | Business Profile |
| Notification Management | Notification |

This inventory establishes the initial set of conceptual entities for relationship modeling.

It does not imply a one-to-one mapping between conceptual entities and database tables. Their persistence structures and internal composition will be determined during the Logical Data Model and subsequent design stages.

---

## 5. Conceptual Relationships and Cardinalities

This section defines the conceptual relationships between the business entities identified in the previous section.

Each relationship describes the business association between two concepts, including its cardinality and optionality where these can be established from the approved business requirements and domain design.

Cardinalities are expressed using the following notation:

- `1..1`: Exactly one.
- `0..1`: Zero or one.
- `1..*`: One or more.
- `0..*`: Zero or more.

The relationships describe business-level associations and ownership boundaries. They do not prescribe foreign keys, database constraints, join tables, or physical implementation structures.

### 5.1 Booking Management Relationships

| ID | Relationship | Cardinality | Description |
|---|---|---|---|
| BR-01 | Client — Booking | Client `1` ↔ Booking `0..*` | A Client may have no bookings or multiple bookings. Every Booking is associated with exactly one Client. |
| BR-02 | Booking — Photography Session | Booking `1` ↔ Photography Session `1..*` | Every Booking contains one or more Photography Sessions. Each Photography Session belongs to exactly one Booking. |

**Notes:**

- The Client–Booking relationship crosses the Client Management and Booking Management Bounded Contexts.
- Booking owns its Photography Sessions within the Booking Aggregate. The relationship does not establish Photography Session as an independent Aggregate.
- A Booking Request creates the Client relationship as part of the booking workflow. An Inquiry does not create this relationship.
- A Booking must contain at least one Photography Session when it is created.

### 5.2 Booking and Services & Packages Relationships

| ID | Relationship | Cardinality | Description |
|---|---|---|---|
| BR-03 | Booking — Booking Service Selection | Booking `1` ↔ Booking Service Selection `0..*` | A Booking may contain zero or more direct Service selections. Each Booking Service Selection belongs to exactly one Booking. |
| BR-04 | Booking Service Selection — Service | Service `1` ↔ Booking Service Selection `0..*` | Each Booking Service Selection refers to exactly one Service. A Service may be selected multiple times across or within Bookings. |
| BR-05 | Booking — Booking Package Selection | Booking `1` ↔ Booking Package Selection `0..*` | A Booking may contain zero or more Package selections. Each Booking Package Selection belongs to exactly one Booking. |
| BR-06 | Booking Package Selection — Package | Package `1` ↔ Booking Package Selection `0..*` | Each Booking Package Selection refers to exactly one Package. A Package may be selected multiple times across or within Bookings. |
| BR-07 | Package — Service | Package `1..*` ↔ Service `0..*` | A Package contains one or more Services. A Service may belong to zero or more Packages. |

**Notes:**

- Booking Service Selection and Booking Package Selection represent distinct commercial selections within a Booking.
- Repeated selections are permitted. Each selection must remain independently identifiable and preserve its relevant agreed information.
- A Booking may contain direct Service selections, Package selections, or both.
- A Booking must contain at least one Service or Package selection.
- A Service may be selected directly and may also be included through one or more selected Packages within the same Booking.
- Package composition remains owned by Services & Packages.
- Booking Management preserves the agreed selection details, while Services & Packages remains the authoritative owner of current Service and Package definitions.

The conceptual model distinguishes the selection of a Package from the Services that compose its definition. These are separate business relationships.

### 5.3 Payment Management Relationships

| ID | Relationship | Cardinality | Description |
|---|---|---|---|
| BR-08 | Booking — Payment | Booking `0..*` ↔ Payment `1` | A Booking may have no payments or multiple payments. Every Payment is associated with exactly one Booking. |
| BR-09 | Payment — Refund | Payment `1` ↔ Refund `0..*` | A Payment may have no refunds or multiple refunds. Every Refund belongs to exactly one Payment. |

**Notes:**

- BR-08 crosses the Booking Management and Payment Management Bounded Contexts.
- Payment Management owns Payment records and their confirmation lifecycle. Booking Management does not own or directly manage Payment.
- A Payment may be recorded before confirmation. Its existence alone does not imply that the associated Booking is confirmed.
- BR-09 respects the Tactical Design decision that Refund is an entity within the Payment Aggregate.
- Multiple Refund records are permitted, subject to the applicable refund limit.
- The total amount refunded across all Payments associated with a Booking must not exceed the cumulative amount of Confirmed Payments for that Booking.
- Payments that have been recorded but not confirmed are excluded from the refund limit calculation.
- The refund limit is evaluated at the Booking financial level, rather than independently against each Payment.

### 5.4 Invoice Management Relationships

| ID | Relationship | Cardinality | Description |
|---|---|---|---|
| BR-10 | Booking — Invoice | Booking `0..*` ↔ Invoice `1` | A Booking may have no invoices or multiple invoices. Every Invoice is associated with exactly one Booking. |
| BR-11 | Payment — Invoice | Payment `1` ↔ Invoice `0..1` | A Payment may have no invoice or exactly one invoice. Every Invoice represents exactly one individually confirmed Payment. |

**Notes:**

- BR-10 crosses the Booking Management and Invoice Management Bounded Contexts.
- BR-11 crosses the Payment Management and Invoice Management Bounded Contexts.
- An Invoice is generated for an individually confirmed Payment, not only after the booking has been fully paid.
- A Payment does not require an Invoice before it is confirmed. Invoice generation is a subsequent business operation.
- Invoice Management owns Invoice records. It consumes the relevant booking and payment information without taking ownership of those records.

### 5.5 Inquiry Management Relationships

Inquiry is an independent business concept.

No mandatory relationship is established between Inquiry and Client, Booking, or any other conceptual entity.

An Inquiry may contain submitted contact details and may refer to a Service when relevant. Such information does not establish a Client record or a Booking relationship.

### 5.6 Portfolio Management Relationships

| ID | Relationship | Cardinality | Description |
|---|---|---|---|
| BR-12 | Portfolio Category — Portfolio Item | Portfolio Category `0..*` ↔ Portfolio Item `0..*` | A Portfolio Category may organize multiple Portfolio Items. A Portfolio Item may belong to multiple categories or remain uncategorized. |

**Notes:**

- The relationship is owned by Portfolio Management.
- Portfolio media files are stored by the external File/Image Storage service. Their storage references are not modeled as relationships to business entities in this section.

### 5.7 Business Information Relationships

Business Profile has no mandatory relationship with another conceptual entity in the current scope.

It represents the general business information managed by Business Information and consumed by other parts of the application when needed.

### 5.8 Notification Management Relationships

Notification is created in response to relevant business events or application workflows.

The current conceptual model does not establish direct entity relationships between Notification and Booking, Payment, Invoice, or Client.

Notification Management receives the information required for notification processing through explicit integration contracts. References to originating business records may be maintained as notification context, but they do not transfer ownership of those records.

### 5.9 Cross-Context Relationship Summary

| ID | Related Concepts | Owning Bounded Contexts | Nature of Relationship |
|---|---|---|---|
| BR-01 | Client — Booking | Client Management / Booking Management | Client association |
| BR-04 | Booking Service Selection — Service | Booking Management / Services & Packages | Historical service selection |
| BR-06 | Booking Package Selection — Package | Booking Management / Services & Packages | Historical package selection |
| BR-08 | Booking — Payment | Booking Management / Payment Management | Payment association |
| BR-10 | Booking — Invoice | Booking Management / Invoice Management | Invoice association |
| BR-11 | Payment — Invoice | Payment Management / Invoice Management | Payment representation |

Cross-context relationships represent business associations or information dependencies. They do not authorize direct access to another Bounded Context's internal data or establish physical database relationships.

### 5.10 Relationship Modeling Constraints

The following constraints must be preserved during subsequent database design:

- Booking and its Photography Sessions remain within the same Aggregate boundary.
- Payment and its Refunds remain within the same Aggregate boundary.
- Invoice remains an independent Aggregate owned by Invoice Management.
- Payment confirmation remains the responsibility of Payment Management.
- Booking confirmation remains the responsibility of Booking Management.
- Invoice generation remains the responsibility of Invoice Management.
- Cross-context information exchange must use explicit integration contracts and must not rely on direct access to another context's internal implementation.
- Historical agreed booking information must remain distinguishable from current Service and Package definitions.
- Payment Management must enforce the Booking-level refund limit using the cumulative amount of Confirmed Payments, excluding unconfirmed Payments.

The relationships and cardinalities in this section form the conceptual basis for the Logical Data Model. Any unresolved business rules must be clarified before they are translated into database constraints.

---

## 6. Conceptual Constraints and Business Rules

This section records the conceptual constraints and business rules that the data model must preserve.

These rules are derived from the approved business requirements and domain design. They describe business meaning and consistency expectations rather than database-specific implementation mechanisms.

### 6.1 Booking Constraints

**CC-01 — Client Association**

Every Booking must be associated with exactly one Client.

A Client may be associated with multiple Bookings.

**CC-02 — Session Requirement**

Every Booking must contain at least one Photography Session.

Each Photography Session belongs to exactly one Booking and remains within the Booking Aggregate.

**CC-03 — Booking Request and Client Creation**

Submitting a Booking Request establishes the client relationship as part of the booking workflow.

Submitting an Inquiry alone must not create a Client record.

**CC-04 — Historical Agreed Information**

A Booking must preserve the relevant service, package, and pricing information agreed at the time of booking.

Changes to current Service or Package definitions must not silently alter the historical terms of an existing Booking.

**CC-05 — Booking Lifecycle Ownership**

Booking Management owns the Booking lifecycle and booking confirmation decisions.

Payment confirmation is a separate decision owned by Payment Management and may provide information used by Booking Management to evaluate its own rules.

### 6.2 Payment Constraints

**CC-06 — Payment Association**

Every Payment must be associated with exactly one Booking.

A Booking may have no Payments or multiple Payments.

**CC-07 — Payment Confirmation Ownership**

Payment Management is the authoritative owner of payment records and payment confirmation decisions.

The existence of a Payment record does not, by itself, mean that the Payment is confirmed or that the Booking is confirmed.

**CC-08 — Refund Association**

Every Refund belongs to exactly one Payment.

Refund records remain within the Payment Aggregate and are managed by Payment Management.

**CC-09 — Financial Information Ownership**

Payment Management owns the authoritative financial position derived from confirmed payments and relevant booking financial information.

The Booking Financial Snapshot maintained by Booking Management is a context-specific representation and must not be treated as the authoritative payment record or financial position.

**CC-10 — Booking Completion**

A Booking is complete only when all required Photography Sessions are completed and the agreed total has been fully paid.

The conceptual model must distinguish session completion from booking completion.

### 6.3 Invoice Constraints

**CC-11 — Invoice and Payment Association**

Every Invoice represents exactly one individually confirmed Payment.

A Payment may have no Invoice or at most one Invoice.

**CC-12 — Invoice Generation Timing**

Invoice generation is associated with an individually confirmed Payment and does not depend on the Booking being fully paid.

**CC-13 — Invoice Historical Accuracy**

An Invoice must preserve the payment and cumulative financial information represented when it is issued, including the applicable paid amount and remaining balance.

Subsequent payments or changes to current business information must not silently alter an issued Invoice's historical contents.

**CC-14 — Invoice Ownership**

Invoice Management owns Invoice records, their issuance, and their lifecycle.

It does not own Payment records or determine whether a Payment has been confirmed.

### 6.4 Service and Package Constraints

**CC-15 — Package Composition**

Every Package must contain at least one Service.

A Service may be offered independently and may be included in multiple Packages.

**CC-16 — Historical Selection**

Booking Management preserves the agreed Service and Package information for each Booking.

Services & Packages remains the authoritative owner of current Service and Package definitions and pricing.

**CC-17 — Independent and Repeated Selections**

A Booking may contain multiple independent selections of the same Service or Package.

The same Service may be selected directly and may also be included through one or more selected Packages within the same Booking.

Each selection must remain independently identifiable and preserve its relevant agreed information.

**CC-18 — Booking Service or Package Selection Requirement**

Every Booking must contain at least one Booking Service Selection or Booking Package Selection.

A Booking may contain direct Service selections, Package selections, or both.

This requirement is independent of the requirement to contain at least one Photography Session.

### 6.5 Inquiry Constraints

**CC-19 — Inquiry Independence**

An Inquiry is an independent business record.

Creating an Inquiry does not require or imply the existence of a Client or Booking.

**CC-20 — Inquiry Data Ownership**

Inquiry Management owns the submitted inquiry content and contact details maintained as part of the Inquiry.

The presence of contact details in an Inquiry does not transfer ownership of those details to Client Management.

### 6.6 Portfolio Constraints

**CC-21 — Portfolio Organization**

Portfolio Items may be associated with zero or more Portfolio Categories.

A Portfolio Category may organize zero or more Portfolio Items.

**CC-22 — Media Storage Responsibility**

Portfolio Management owns portfolio content and its presentation-related information.

The actual media files are stored and managed by the external File/Image Storage service.

### 6.7 Notification Constraints

**CC-23 — Notification Ownership**

Notification Management owns Notification records and their processing and delivery lifecycle.

It does not own the business records that cause notifications to be generated.

**CC-24 — Cross-Context Information**

Notification processing must use information received through explicit integration contracts.

Maintaining contextual references to originating business records does not transfer ownership of those records to Notification Management.

### 6.8 Cross-Context and Modeling Constraints

**CC-25 — Bounded Context Ownership**

Each category of authoritative business information must have one owning Bounded Context.

Other contexts may consume information or maintain purpose-specific representations without becoming authoritative owners of the original information.

**CC-26 — Aggregate Boundaries**

Conceptual relationships must not violate the Aggregate boundaries established in Tactical Design.

Booking and its Photography Sessions remain within the Booking Aggregate. Payment and its Refunds remain within the Payment Aggregate. Invoice remains an independent Aggregate.

**CC-27 — Explicit Integration**

Cross-context information exchange must use explicit contracts and integration mechanisms.

The conceptual model does not imply direct access to another Bounded Context's internal data structures.

**CC-28 — Conceptual and Physical Separation**

The constraints in this section express business meaning.

Their implementation as database constraints, application validations, transactional behavior, or integration safeguards will be determined in subsequent design stages.

### 6.9 Clarified Business Rules

The following business rules have been clarified and approved. They must be preserved in the subsequent database design stages.

**CR-01 — Repeated Service Selections**

A Booking may include the same Service multiple times as a direct selection.

A Booking may also include the same Service through one or more selected Packages, including cases where that Service has already been selected directly.

Repeated selections are permitted because they may represent separate requirements for different individuals within the same booking.

**CR-02 — Repeated Package Selections**

A Booking may include the same Package multiple times.

Each selection represents a distinct booking item and must retain its own identity and relevant agreed information.

**CR-03 — Refund Limit Based on Confirmed Payments**

The total amount refunded across all Payments associated with a Booking must not exceed the cumulative amount of Confirmed Payments for that Booking.

Payments that have been recorded but not confirmed are excluded from the refund limit calculation.

The refund limit is evaluated at the Booking financial level, rather than independently against each Payment.

Since the refund limit spans multiple Payment Aggregates associated with the same Booking, Payment Management must coordinate its enforcement using the authoritative Booking-level financial position. The rule must not be treated as a constraint that can be validated solely within an individual Payment Aggregate.

**CR-04 — Photography Session Required at Booking Creation**

A Booking must contain at least one Photography Session when it is created.

The system does not retain a Booking without at least one defined Photography Session.

**CR-05 — Session Scheduling Changes Before Booking Acceptance**

Before a Booking is accepted, its session scheduling information may be modified.

The Client may modify the booking information within the permitted pre-acceptance workflow.

**CR-06 — Session Scheduling Changes After Booking Acceptance**

After a Booking has been accepted, the Client cannot independently modify session scheduling information through the platform.

Any subsequent changes to session dates, times, or locations must be agreed upon with the Photographer and handled through the agreed communication process.

**CR-07 — Completed Session Scheduling**

Once a Photography Session has been completed, its scheduling information must no longer be modified as part of the normal booking workflow.

The completed session's historical scheduling information must remain preserved.

These clarified rules replace the corresponding unresolved assumptions recorded in the previous version of this section.

---


