# Database Logical Model

## 1. Purpose and Scope

### 1.1 Purpose

This document defines the logical data model of the Photography Business Platform.

It translates the approved Conceptual Data Model into a structured representation of the system's data requirements by defining logical entities, their attributes, relationships, and data integrity constraints.

The logical model establishes a technology-independent foundation for the subsequent Physical Data Model and database implementation.

### 1.2 Scope

This document covers:

- Logical entities and their attributes.
- Entity identifiers and logical references.
- Relationships and cardinalities between entities.
- Logical data types and attribute characteristics.
- Nullability, uniqueness, and other logical data integrity constraints.
- Data ownership and consistency across Bounded Contexts.

This document does not define:

- Database tables, columns, indexes, or database-specific constraints.
- MySQL-specific data types, storage engines, or implementation details.
- Laravel migrations, Eloquent models, or application-level implementation structures.
- Physical database optimization decisions.

These implementation concerns belong to the Physical Data Model and subsequent database implementation documentation.

### 1.3 Relationship to Other Data Models

The three data modeling levels have distinct responsibilities:

| Model | Responsibility |
|---|---|
| Conceptual Data Model | Defines business data concepts, their relationships, and ownership within Bounded Contexts. |
| Logical Data Model | Defines logical entities, attributes, identifiers, relationships, and integrity constraints independently of any database technology. |
| Physical Data Model | Defines how the logical model is implemented using the selected database technology, MySQL. |

The Logical Data Model must remain consistent with the approved Conceptual Data Model and the project's approved domain and architectural decisions.

---

## 2. Modeling Principles

The Logical Data Model follows these principles to ensure consistency, clarity, and alignment with the approved domain and architectural design.

### 2.1 Domain Alignment

Logical entities and their attributes must represent established business concepts and rules defined in the approved Domain Model and Conceptual Data Model.

The logical model must not introduce new business concepts or alter approved domain decisions without explicit justification and review.

### 2.2 Bounded Context Data Ownership

Each logical entity belongs to exactly one Bounded Context, which is responsible for its data ownership and integrity.

Relationships between entities owned by different Bounded Contexts must respect the established context boundaries and integration contracts.

### 2.3 Technology Independence

The logical model must remain independent of MySQL, Laravel, and other implementation technologies.

Logical data types and constraints must describe information requirements rather than database-specific implementation mechanisms.

### 2.4 Explicit Entity Identity

Each logical entity must have a clearly defined identity that distinguishes it from other instances of the same entity.

Identity decisions must reflect the entity's domain role and lifecycle rather than anticipated database implementation details.

### 2.5 Explicit Relationships and Cardinalities

Relationships between logical entities must explicitly define their meaning, direction where relevant, and cardinality.

Relationship definitions must be consistent with the approved business rules and aggregate boundaries.

### 2.6 Data Integrity

Logical constraints must express the conditions required to preserve valid and consistent business data.

These include, where applicable:

- Required and optional attributes.
- Uniqueness requirements.
- Referential integrity expectations.
- Valid value ranges and formats.
- Business-rule constraints.

### 2.7 Historical Data Preservation

The model must preserve historically agreed information whenever current business definitions may change over time.

In particular, booking-related selections and agreed pricing must remain distinguishable from the current definitions of Services and Packages.

### 2.8 Separation of Logical and Physical Design

Logical entities, attributes, and relationships must not be prematurely mapped to database tables, columns, indexes, foreign keys, or MySQL-specific data types.

Such implementation decisions belong to the Physical Data Model.

---

## 3. Logical Entity Identification

The Logical Data Model includes the following entities, derived from the approved Conceptual Data Model and grouped by their owning Bounded Context.

| Bounded Context | Logical Entities |
|---|---|
| Booking Management | Booking, Photography Session, Booking Service Selection, Booking Package Selection, Booking Package Service Snapshot |
| Payment Management | Payment, Refund |
| Client Management | Client |
| Services & Packages | Service, Package |
| Invoice Management | Invoice |
| Inquiry Management | Inquiry |
| Portfolio Management | Portfolio Item, Portfolio Category, Portfolio Item Category Association |
| Business Information | Business Profile |
| Notification Management | Notification |

Booking Financial Snapshot and Financial Position are not identified as independent logical entities. The Booking Financial Snapshot is a non-authoritative representation within Booking Management, reflecting relevant financial information received from Payment Management. The Financial Position is the authoritative financial representation owned by Payment Management.

---

## 4. Entity Attributes

This section defines the logical attributes of each entity, including its meaning, logical data type, and whether it is required or optional.

### 4.1 Booking Management

#### Booking

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Booking Identifier | Uniquely identifies the booking. | Identifier | Required |
| Client Identifier | Identifies the client associated with the booking. | Identifier | Required |
| Booking Status | Represents the booking's current lifecycle state. | Enumeration | Required |
| Agreed Total | Total amount agreed for the booking. | Money | Required |
| Created At | Records when the booking was created. | Date and Time | Required |
| Updated At | Records when the booking was last updated. | Date and Time | Optional |

#### Photography Session

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Session Identifier | Uniquely identifies the photography session. | Identifier | Required |
| Booking Identifier | Identifies the booking to which the session belongs. | Identifier | Required |
| Scheduled Start | Date and time scheduled for the session. | Date and Time | Required |
| Scheduled End | Scheduled end date and time, if applicable. | Date and Time | Optional |
| Location | Location agreed for the session. | Text | Optional |
| Session Status | Represents the session's current state. | Enumeration | Required |
| Created At | Records when the session was created. | Date and Time | Required |
| Updated At | Records when the session was last updated. | Date and Time | Optional |

#### Booking Service Selection

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Selection Identifier | Uniquely identifies the service selection within a booking. | Identifier | Required |
| Booking Identifier | Identifies the booking containing the selection. | Identifier | Required |
| Service Identifier | Identifies the selected service. | Identifier | Required |
| Agreed Service Name | Preserves the service name agreed at booking time. | Text | Required |
| Agreed Description | Preserves the agreed service description, when applicable. | Text | Optional |
| Agreed Price | Preserves the price agreed for this selection. | Money | Required |

#### Booking Package Selection

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Selection Identifier | Uniquely identifies the package selection within a booking. | Identifier | Required |
| Booking Identifier | Identifies the booking containing the selection. | Identifier | Required |
| Package Identifier | Identifies the selected package. | Identifier | Required |
| Agreed Package Name | Preserves the package name agreed at booking time. | Text | Required |
| Agreed Description | Preserves the agreed package description, when applicable. | Text | Optional |
| Agreed Price | Preserves the price agreed for this selection. | Money | Required |

#### Booking Package Service Snapshot

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Package Service Snapshot Identifier | Uniquely identifies the service snapshot within the selected package. | Identifier | Required |
| Booking Package Selection Identifier | Identifies the package selection containing this service snapshot. | Identifier | Required |
| Service Identifier | Identifies the original service represented by this snapshot. | Identifier | Required |
| Agreed Service Name | Preserves the service name at the time of booking. | Text | Required |
| Agreed Description | Preserves the service description agreed at booking time, when applicable. | Text | Optional |

### 4.2 Payment Management

#### Payment

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Payment Identifier | Uniquely identifies the payment. | Identifier | Required |
| Booking Identifier | Identifies the booking associated with the payment. | Identifier | Required |
| Recorded Amount | Records the amount submitted for confirmation. | Money | Required |
| Payment Channel | Identifies the external payment channel used. | Enumeration | Required |
| Payment Status | Represents the payment's confirmation status. | Enumeration | Required |
| Recorded At | Records when the payment was recorded. | Date and Time | Required |
| Confirmed At | Records when the payment was confirmed. | Date and Time | Optional |

#### Refund

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Refund Identifier | Uniquely identifies the refund. | Identifier | Required |
| Payment Identifier | Identifies the payment associated with the refund. | Identifier | Required |
| Refund Amount | Records the amount successfully refunded. | Money | Required |
| Refund Reason | Describes the reason for the refund. | Text | Optional |
| Refunded At | Records when the refund was successfully processed. | Date and Time | Required |

### 4.3 Client Management

#### Client

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Client Identifier | Uniquely identifies the client. | Identifier | Required |
| Full Name | Client's full name. | Text | Required |
| Email Address | Client's email address. | Email Address | Required |
| Phone Number | Client's contact number. | Phone Number | Required |
| Created At | Records when the client was created. | Date and Time | Required |
| Updated At | Records when the client information was last updated. | Date and Time | Optional |

**Identity matching:**

Client identity is established by the Client Identifier.

The normalized Email Address and normalized Phone Number are used together as the matching attributes when identifying an existing Client during a Booking Request.

Normalization is applied for comparison purposes and does not introduce separate logical attributes.

### 4.4 Services & Packages

#### Service

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Service Identifier | Uniquely identifies the service. | Identifier | Required |
| Name | Service name. | Text | Required |
| Description | Describes the service. | Text | Optional |
| Current Price | Current price of the service. | Money | Required |
| Status | Indicates whether the service is available. | Enumeration | Required |
| Created At | Records when the service was created. | Date and Time | Required |
| Updated At | Records when the service was last updated. | Date and Time | Optional |

#### Package

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Package Identifier | Uniquely identifies the package. | Identifier | Required |
| Name | Package name. | Text | Required |
| Description | Describes the package. | Text | Optional |
| Current Price | Current package price. | Money | Required |
| Status | Indicates whether the package is available. | Enumeration | Required |
| Created At | Records when the package was created. | Date and Time | Required |
| Updated At | Records when the package was last updated. | Date and Time | Optional |

### 4.5 Invoice Management

#### Invoice

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Invoice Identifier | Uniquely identifies the invoice. | Identifier | Required |
| Invoice Number | Human-readable invoice reference. | Text | Required |
| Booking Identifier | Identifies the booking associated with the invoice. | Identifier | Required |
| Payment Identifier | Identifies the confirmed payment represented by the invoice. | Identifier | Required |
| Payment Amount | Gross amount of the individually confirmed payment represented by the invoice. | Money | Required |
| Cumulative Paid Amount | Net amount paid for the booking at the time of invoice issuance, after accounting for processed refunds. | Money | Required |
| Remaining Balance | Outstanding booking balance at the time of issuance. | Money | Required |
| Issued At | Records when the invoice was issued. | Date and Time | Required |

### 4.6 Inquiry Management

#### Inquiry

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Inquiry Identifier | Uniquely identifies the inquiry. | Identifier | Required |
| Sender Name | Name of the person submitting the inquiry. | Text | Required |
| Email Address | Sender's email address. | Email Address | Required |
| Phone Number | Sender's contact number. | Phone Number | Optional |
| Subject | Inquiry subject. | Text | Required |
| Message | Inquiry content. | Text | Required |
| Service Identifier | Optional reference to the Service relevant to the Inquiry. | Identifier | Optional |
| Submitted At | Records when the inquiry was submitted. | Date and Time | Required |
| Inquiry Status | Represents the inquiry's handling status. | Enumeration | Required |

### 4.7 Portfolio Management

#### Portfolio Item

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Portfolio Item Identifier | Uniquely identifies the portfolio item. | Identifier | Required |
| Title | Portfolio item title. | Text | Required |
| Description | Describes the portfolio item. | Text | Optional |
| Media Reference | Identifies the externally stored media resource. | Resource Reference | Required |
| Display Order | Determines the item's display position. | Integer | Required |
| Status | Indicates whether the item is publicly visible. | Enumeration | Required |
| Created At | Records when the item was created. | Date and Time | Required |
| Updated At | Records when the item was last updated. | Date and Time | Optional |

#### Portfolio Category

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Category Identifier | Uniquely identifies the portfolio category. | Identifier | Required |
| Name | Category name. | Text | Required |
| Description | Describes the category. | Text | Optional |
| Display Order | Determines the category's display position. | Integer | Required |
| Created At | Records when the category was created. | Date and Time | Required |
| Updated At | Records when the category was last updated. | Date and Time | Optional |

#### Portfolio Item Category Association

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Portfolio Item Identifier | Identifies the associated portfolio item. | Identifier | Required |
| Category Identifier | Identifies the associated category. | Identifier | Required |

### 4.8 Business Information

#### Business Profile

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Business Profile Identifier | Uniquely identifies the business profile. | Identifier | Required |
| Business Name | Name of the photography business. | Text | Required |
| Description | Describes the business. | Text | Optional |
| Base Currency Code | Identifies the single currency used for all financial operations (ISO 4217 three-letter currency code).	 | Currency Code | Required |
| Contact Email | Business contact email address. | Email Address | Required |
| Contact Phone | Business contact phone number. | Phone Number | Optional |
| WhatsApp Number | Business WhatsApp contact number. | Phone Number | Optional |
| Business Address | Business address. | Text | Optional |
| Updated At | Records when the profile was last updated. | Date and Time | Required |

### 4.9 Notification Management

#### Notification

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Notification Identifier | Uniquely identifies the notification. | Identifier | Required |
| Recipient | Identifies the intended recipient through the identity owned by the recipient's Bounded Context. | Recipient Reference | Required |
| Notification Type | Identifies the notification's purpose. | Enumeration | Required |
| Created At | Records when the notification was created. | Date and Time | Required |

#### Notification Delivery Attempt

| Attribute | Description | Logical Type | Requirement |
|---|---|---|---|
| Delivery Attempt Identifier | Uniquely identifies the delivery attempt. | Identifier | Required |
| Notification Identifier | Identifies the notification associated with the attempt. | Identifier | Required |
| Channel | Identifies the delivery channel used for the attempt. | Enumeration | Required |
| Delivery Destination | Records the destination address used for the attempt. | Text | Required |
| Attempt Status | Represents the outcome of the delivery attempt. | Enumeration | Required |
| Attempted At | Records when the delivery attempt occurred. | Date and Time | Required |
| Sent At | Records when the notification was successfully sent, if applicable. | Date and Time | Optional |
| Failure Reason | Describes why the delivery attempt failed, when applicable. | Text | Optional |

---

## 5. Relationships and Cardinalities

This section defines the logical relationships and cardinalities between entities.

### 5.1 Booking Management

| Relationship | Cardinality |
|---|---|
| Booking — Photography Session | One-to-Many (1:N) |
| Booking — Booking Service Selection | One-to-Many (1:N) |
| Booking — Booking Package Selection | One-to-Many (1:N) |
| Booking Package Selection — Booking Package Service Snapshot | One-to-Many (1:N) |
| Service — Booking Package Service Snapshot | One-to-Many (1:N) |

Each Photography Session and selection belongs to exactly one Booking.

Each Booking Package Service Snapshot belongs to exactly one Booking Package Selection and references exactly one Service. A Booking Package Selection may contain multiple service snapshots, and a Service may be referenced by multiple snapshots.

### 5.2 Payment Management

| Relationship | Cardinality |
|---|---|
| Payment — Refund | One-to-Many (1:N) |

Each Refund belongs to exactly one Payment.

Each Refund represents a successfully processed refund and contributes to the Booking's cumulative refunded amount.

The financial effect of a Refund is evaluated at the Booking level through the authoritative Financial Position owned by Payment Management.

### 5.3 Client and Booking Management

| Relationship | Cardinality |
|---|---|
| Client — Booking | One-to-Many (1:N) |

Each Booking is associated with exactly one Client.

### 5.4 Services & Packages

| Relationship | Cardinality |
|---|---|
| Service — Booking Service Selection | One-to-Many (1:N) |
| Package — Booking Package Selection | One-to-Many (1:N) |
| Package — Service | Many-to-Many (M:N) |
| Service — Inquiry | One-to-Many (1:N) |

### 5.5 Booking, Payment, and Invoice Management

| Relationship | Cardinality |
|---|---|
| Booking — Payment | One-to-Many (1:N) |
| Booking — Invoice | One-to-Many (1:N) |
| Payment — Invoice | One-to-One (0..1 : 1) |

Each Invoice represents exactly one confirmed Payment. A Payment may have no Invoice or one Invoice.

The Invoice preserves the gross amount of its associated Payment and the Booking's cumulative Net Amount Paid and Remaining Balance at the time of issuance.

These values are historical and remain unchanged after subsequent payments or refunds.

### 5.6 Portfolio Management

| Relationship | Cardinality |
|---|---|
| Portfolio Category — Portfolio Item | Many-to-Many (M:N) |

#### Portfolio Item Category Association

The Many-to-Many relationship is represented by the Portfolio Item Category Association logical associative entity.

The combination of Portfolio Item Identifier and Category Identifier uniquely identifies each association.

Each association references exactly one Portfolio Item and one Portfolio Category. A Portfolio Item or Portfolio Category may participate in zero or more associations.

### 5.7 Notification Management

| Relationship | Cardinality |
|---|---|
| Notification — Notification Delivery Attempt | One-to-Many (1:N) |

Each Notification Delivery Attempt belongs to exactly one Notification. A Notification may have zero or more delivery attempts.

### 5.8 Entities Without Mandatory Relationships

The following entities have no mandatory relationships with other entities in the current logical model:

- Business Profile
- Notification

Inquiry has an optional relationship with Service, as defined in Section 5.4.

A Notification may exist without any delivery attempts. However, every Notification Delivery Attempt must belong to exactly one Notification.

---

## 6. Logical Constraints

The following constraints define the logical integrity requirements of the data model.

| ID | Entity / Relationship | Constraint |
|---|---|---|
| LC-01 | All Entities | Every logical entity must have a unique identity, defined by a dedicated identifier or, where appropriate, a unique combination of attributes. |
| LC-02 | Booking | Every Booking must be associated with exactly one Client. |
| LC-03 | Booking | Every Booking must contain at least one Photography Session. |
| LC-04 | Booking | Every Booking must contain at least one Booking Service Selection, at least one Booking Package Selection, or both. |
| LC-05 | Photography Session | Every Photography Session must belong to exactly one Booking. |
| LC-06 | Booking Selections | Every selection must belong to exactly one Booking and reference its corresponding Service or Package. |
| LC-07 | Package — Service | Every Package must contain at least one Service. |
| LC-08 | Payment | Every Payment must reference exactly one Booking. |
| LC-09 | Refund | Every Refund must reference exactly one Payment. |
| LC-10 | Refund | The total amount of processed Refunds across all Payments of a Booking must not exceed the total amount of its Confirmed Payments. Unconfirmed Payments must be excluded from this calculation. |
| LC-11 | Invoice | Every Invoice must reference exactly one Booking and one confirmed Payment. The referenced Payment must belong to the same Booking. |
| LC-12 | Invoice | A Payment may be associated with at most one Invoice. |
| LC-13 | Portfolio Item — Category | Each association must reference exactly one Portfolio Item and one Portfolio Category. |
| LC-14 | Portfolio Item — Category | The combination of Portfolio Item Identifier and Category Identifier must be unique. |
| LC-15 | Service / Package Selections | Repeated selections of the same Service or Package within a Booking are permitted and must remain independently identifiable. |
| LC-16 | Historical Booking Data | Agreed service, package, and pricing information must remain preserved independently of current definitions. |
| LC-17 | Booking / Payment | Booking confirmation and Payment confirmation are separate lifecycle responsibilities. |
| LC-18 | Booking Completion | A Booking can be completed only when all its Photography Sessions are completed and its agreed total is fully paid. |
| LC-19 | Inquiry | An Inquiry must not automatically create a Client. |
| LC-20 | Notification | Notification records must reference their intended recipient and delivery information without owning the originating business data. |
| LC-21 | Cross-Context Relationships | Cross-context references must respect Bounded Context ownership and established integration contracts. |
| LC-22 | Payment Management owns the authoritative Financial Position. Net Amount Paid equals total Confirmed Payments minus total processed Refunds. Remaining Balance equals the agreed booking total minus Net Amount Paid. The Booking Financial Snapshot is non-authoritative and must not be used as the source of truth for financial calculations or decisions. |
| LC-23 | Booking Package Service Snapshot | Each Booking Package Service Snapshot must belong to exactly one Booking Package Selection and reference exactly one Service. |
| LC-24 | Booking Package Selection | Each Booking Package Selection must contain at least one Booking Package Service Snapshot, preserving the package contents agreed at booking time. |
| LC-25 | Historical Package Contents | Agreed service information in each Booking Package Service Snapshot must be preserved independently of subsequent changes to the corresponding Service definition. |
| LC-26 | Notification Delivery Attempt | Every Notification Delivery Attempt must belong to exactly one Notification. |
| LC-27 | Client | The combination of normalized Email Address and normalized Phone Number must be unique across Client records. |
| LC-28 | Client Identity Matching | A Client must be reused during a Booking Request only when both normalized Email Address and normalized Phone Number match. Matching either attribute alone is insufficient. |
| LC-29 | Refund / Financial Position | Every processed Refund must reduce the Net Amount Paid of the associated Booking by its Refund Amount. |
| LC-30 | Financial Position | Net Amount Paid must equal the total Confirmed Payments minus the total processed Refunds associated with the Booking. |
| LC-31 | Financial Position | Remaining Balance must equal the agreed booking total minus Net Amount Paid. |
| LC-32 | Invoice | Payment Amount must preserve the gross amount of the individually confirmed Payment represented by the Invoice. |
| LC-33 | Invoice | Cumulative Paid Amount must preserve the Booking's Net Amount Paid at the time of Invoice issuance, accounting for all processed Refunds up to that time. |
| LC-34 | Invoice | Remaining Balance must preserve the Booking's Remaining Balance at the time of Invoice issuance. |
| LC-35 | Invoice Historical Data | Subsequent Payments or Refunds must not retroactively modify the financial values preserved in an issued Invoice. |

---

## 7. Logical Data Types

The following logical types define the information represented by entity attributes, independently of database-specific data types.

| Logical Type | Description |
|---|---|
| Identifier | Uniquely identifies an entity or logical reference. |
| Text | Represents textual information. |
| Integer | Represents whole numeric values. |
| Decimal | Represents precise numeric values. |
| Money | Represents monetary amounts with defined precision and currency. |
| Date | Represents a calendar date. |
| Time | Represents a time of day. |
| Date and Time | Represents a specific date and time. |
| Email Address | Represents an email address. |
| Phone Number | Represents a contact telephone number. |
| Enumeration | Represents a value selected from a predefined set. |
| Resource Reference | Identifies an externally stored resource. |
| Recipient Reference | Identifies the intended recipient using an identity managed by the recipient's owning Bounded Context. |

---

## Appendix A — Enumerations and Currency Rule

### A.1 Booking Status

The Booking Status enumeration contains the following values:

- `Submitted`
- `AdditionalInformationRequested`
- `Approved`
- `Confirmed`
- `InProgress`
- `Completed`
- `Rejected`
- `Cancelled`
- `Terminated`

`Completed`, `Rejected`, `Cancelled`, and `Terminated` are terminal states under normal business operations.

The business meaning and permitted transitions of these states are defined in `docs/02-analysis/03-booking-lifecycle.md`.

### A.2 Photography Session Status

The Photography Session Status enumeration contains the following values:

- `Scheduled`
- `InProgress`
- `Completed`

A Photography Session begins in `Scheduled` and transitions to `InProgress` when the photographer starts the session. It transitions to `Completed` when the session is completed.

The permitted transitions are:

| Current Status | Trigger | Next Status |
|---|---|---|
| Scheduled | Photography Session started | InProgress |
| InProgress | Photography Session completed | Completed |

`Completed` is a terminal state under normal business operations.

A Booking may be `Terminated` while one or more of its Photography Sessions remain incomplete. Terminating a Booking does not, by itself, mark those sessions as `Completed`.

### A.3 Currency Rule

All monetary amounts associated with a Booking, its Payments, Refunds, Financial Position, and Invoices must use the same explicitly agreed currency.

The currency is established as part of the agreed Booking terms. Currency conversion is outside the scope of Version 1.0 and must not be inferred from the photographer’s or Client’s location.

---
