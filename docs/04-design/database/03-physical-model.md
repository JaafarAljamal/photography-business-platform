# Physical Data Model

## 1. Purpose and Scope

### 1.1 Purpose

This document defines the physical data model of the Photography Business Platform using MySQL as the selected relational database management system.

It translates the approved Logical Data Model into a database-specific design by defining how logical entities, attributes, relationships, and integrity requirements are represented in the physical database.

The Physical Data Model establishes the database structure and technical decisions required before proceeding to database implementation.

### 1.2 Scope

This document covers:

- Physical database organization.
- Mapping logical entities and relationships to database tables.
- Physical table and column definitions.
- Primary and Foreign Key mapping.
- MySQL data type selection.
- Nullability and default value definitions.
- Enumeration representation.
- Monetary and currency representation.
- Physical database design decisions.

This document does not cover:

- Laravel migrations or Eloquent models.
- Application-level repositories or persistence implementations.
- Database migration execution procedures.
- Application deployment and database operations.
- Runtime database performance monitoring.

These concerns belong to subsequent implementation and operational activities.

### 1.3 Relationship to Other Data Models

The Physical Data Model is derived from the approved Logical Data Model and must remain consistent with it.

| Model | Responsibility |
|---|---|
| Conceptual Data Model | Defines business data concepts, relationships, and ownership. |
| Logical Data Model | Defines logical entities, attributes, relationships, and integrity constraints independently of database technology. |
| Physical Data Model | Defines the MySQL database structures and physical implementation decisions required to represent the logical model. |

The Physical Data Model must not introduce new business concepts or change approved logical relationships without reviewing and updating the relevant upstream documentation.

---

## 2. Physical Design Principles

The physical database design follows these principles to preserve domain integrity, architectural boundaries, and data consistency.

### 2.1 Logical Model Fidelity

Every physical table and column must be justified by the approved Logical Data Model or by a documented physical implementation requirement.

Physical design decisions must preserve the meaning, identity, relationships, and integrity requirements of the logical model.

### 2.2 Bounded Context Ownership

Each physical table belongs to exactly one Bounded Context.

The owning Bounded Context is responsible for the data represented by its tables and must control modifications to that data.

Using a single database does not imply shared ownership of data between Bounded Contexts.

### 2.3 Single Database Organization

All Bounded Contexts share one MySQL database.

Tables are logically organized according to their owning Bounded Context without creating separate databases for individual contexts.

### 2.4 Cross-Context Referential Integrity

Relationships between entities owned by different Bounded Contexts must not be enforced through direct database Foreign Key constraints.

Cross-context references are represented using identifier columns and maintained through explicit integration contracts and application-level consistency mechanisms.

### 2.5 Internal Referential Integrity

Relationships between entities owned by the same Bounded Context may use database Foreign Key constraints where appropriate.

Such constraints must preserve the ownership and lifecycle rules established by the domain model.

### 2.6 Historical Data Preservation

Physical structures must preserve historically agreed information independently of subsequent changes to current business definitions.

In particular, booking selections, agreed prices, and package service snapshots must retain their historical meaning.

### 2.7 Data Integrity

The physical database must enforce appropriate integrity requirements through primary keys, unique constraints, Foreign Keys within Bounded Context boundaries, nullability rules, and other suitable database constraints.

Database-level integrity mechanisms must not contradict business rules or aggregate ownership.

### 2.8 Database Technology Alignment

Physical structures and data types must use appropriate MySQL capabilities while preserving the logical meaning of the stored information.

Database-specific decisions must be documented and justified where they materially affect data integrity, compatibility, or maintainability.

### 2.9 Separation from Application Implementation

The physical model describes the database structure independently of Laravel implementation details.

It must not prescribe Eloquent models, migrations, application classes, or framework-specific persistence mechanisms.

---

## 3. Database Organization

### 3.1 Database Architecture

The Photography Business Platform uses a single MySQL database shared by all nine Bounded Contexts.

This organization is consistent with the approved Modular Monolith architecture.

Each Bounded Context owns its logical group of tables, while the database provides a shared physical storage environment.

### 3.2 Bounded Context Organization

The database tables are logically grouped according to the following ownership structure:

| Bounded Context | Data Responsibility |
|---|---|
| Booking Management | Bookings, photography sessions, booking selections, and historical package service snapshots. |
| Payment Management | Payments, refunds, and authoritative financial information. |
| Client Management | Client records and client identity information. |
| Services & Packages | Service and package definitions and their associations. |
| Invoice Management | Issued invoices and their historical financial information. |
| Inquiry Management | Visitor inquiries and their handling information. |
| Portfolio Management | Portfolio items, categories, and their associations. |
| Business Information | Business profile information. |
| Notification Management | Notifications and their delivery attempts. |

### 3.3 Data Ownership and Access Boundaries

Each Bounded Context is the sole owner of its tables and is responsible for maintaining their integrity.

Other Bounded Contexts must not directly modify or depend on the internal data structures of tables they do not own.

Cross-context information exchange must respect the established integration contracts and ownership boundaries.

The shared database is a storage arrangement and must not be treated as permission for unrestricted cross-context data access.

### 3.4 Database and Schema Boundaries

All Bounded Contexts use the same MySQL database and database schema.

Separate databases or schemas per Bounded Context are not introduced in Version 1.0.

Logical ownership is maintained through the database design and application architecture rather than through physical database separation.

---

## 4. Table Mapping

This section maps the approved logical entities and relationships to physical database tables.

Each table is assigned to exactly one owning Bounded Context. Table and primary key names use the proposed `snake_case` naming convention. These names remain subject to the final Database Naming Conventions decisions.

### 4.1 Booking Management

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Booking | `bookings` | `booking_id` |
| Photography Session | `photography_sessions` | `session_id` |
| Booking Service Selection | `booking_service_selections` | `booking_service_selection_id` |
| Booking Package Selection | `booking_package_selections` | `booking_package_selection_id` |
| Booking Package Service Snapshot | `booking_package_service_snapshots` | `snapshot_id` |

### 4.2 Payment Management

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Payment | `payments` | `payment_id` |
| Refund | `refunds` | `refund_id` |

### 4.3 Client Management

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Client | `clients` | `client_id` |

### 4.4 Services & Packages

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Service | `services` | `service_id` |
| Package | `packages` | `package_id` |
| Package-Service Association | `package_services` | Composite Key (`package_id`, `service_id`) |

The `package_services` table physically implements the Many-to-Many relationship between Package and Service.

It is a physical associative table derived from the logical relationship and does not represent an additional independent domain entity.

### 4.5 Invoice Management

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Invoice | `invoices` | `invoice_id` |

### 4.6 Inquiry Management

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Inquiry | `inquiries` | `inquiry_id` |

### 4.7 Portfolio Management

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Portfolio Item | `portfolio_items` | `portfolio_item_id` |
| Portfolio Category | `portfolio_categories` | `category_id` |
| Portfolio Item Category Association | `portfolio_item_categories` | Composite Key (`portfolio_item_id`, `category_id`) |

The `portfolio_item_categories` table implements the logical associative entity Portfolio Item Category Association.

The combination of `portfolio_item_id` and `category_id` uniquely identifies each association.

### 4.8 Business Information

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Business Profile | `business_profiles` | `business_profile_id` |

### 4.9 Notification Management

| Logical Entity | Physical Table | Primary Key |
|---|---|---|
| Notification | `notifications` | `notification_id` |
| Notification Delivery Attempt | `notification_delivery_attempts` | `delivery_attempt_id` |

### 4.10 Cross-Context References

The following physical references connect data owned by different Bounded Contexts.

| Owning Bounded Context | Physical Table | Reference Column | Referenced Bounded Context | Referenced Entity |
|---|---|---|---|---|
| Booking Management | `bookings` | `client_id` | Client Management | Client |
| Booking Management | `booking_service_selections` | `service_id` | Services & Packages | Service |
| Booking Management | `booking_package_selections` | `package_id` | Services & Packages | Package |
| Booking Management | `booking_package_service_snapshots` | `service_id` | Services & Packages | Service |
| Payment Management | `payments` | `booking_id` | Booking Management | Booking |
| Invoice Management | `invoices` | `booking_id` | Booking Management | Booking |
| Invoice Management | `invoices` | `payment_id` | Payment Management | Payment |
| Inquiry Management | `inquiries` | `service_id` | Services & Packages | Service |

These references must not be implemented as direct database Foreign Key constraints.

Their consistency is maintained through the established Bounded Context integration contracts and application-level mechanisms.

### 4.11 Physical Mapping Rules

The following rules govern the mapping of logical entities and relationships to physical database tables:

- Each logical entity must be mapped to one physical table.
- Each physical table must belong to exactly one Bounded Context.
- Every table must have a primary key that preserves the identity defined by the Logical Data Model.
- Physical primary key names may be more specific than their corresponding logical attribute names to avoid ambiguity.
- Many-to-Many relationships must be implemented using associative tables.
- Associative tables without independent logical identities use composite primary keys.
- Relationships between entities owned by the same Bounded Context may use database Foreign Key constraints.
- References between entities owned by different Bounded Contexts must not use direct database Foreign Key constraints.
- Cross-context reference columns preserve the identifiers of externally owned entities without transferring their ownership.
- Booking Financial Snapshot and Financial Position must not be mapped to independent tables because they are not independent logical entities.

---

## 5. Physical Column Definitions

### 5.1 Booking Management

### 5.1.1 `bookings`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `booking_id` | Uniquely identifies the booking. | Identifier | NOT NULL, PRIMARY KEY |
| `client_id` | References the Client associated with the booking. | Identifier | NOT NULL |
| `booking_status` | Represents the booking's current lifecycle state. | Enumeration | NOT NULL |
| `agreed_total` | Total amount agreed for the booking. | Money | NOT NULL |
| `created_at` | Records when the booking was created. | Date and Time | NOT NULL |
| `updated_at` | Records when the booking was last updated. | Date and Time | NULL |

**Design notes:**

- `booking_id` is the primary key owned by Booking Management.
- `client_id` is a cross-context reference to Client Management and must not have a direct Foreign Key constraint.
- `booking_status` stores one of the approved Booking Status values defined in the Logical Data Model.
- `agreed_total` preserves the total amount agreed for the booking.
- Currency representation will be addressed in Section 10.
- The Booking Financial Snapshot is not introduced as a separate table or as additional columns at this stage.

### 5.1.2 `photography_sessions`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `session_id` | Uniquely identifies the photography session. | Identifier | NOT NULL, PRIMARY KEY |
| `booking_id` | References the booking to which the session belongs. | Identifier | NOT NULL |
| `scheduled_start` | Date and time scheduled for the session. | Date and Time | NOT NULL |
| `scheduled_end` | Scheduled end date and time, if applicable. | Date and Time | NULL |
| `location` | Location agreed for the session. | Text | NULL |
| `session_status` | Represents the session's current state. | Enumeration | NOT NULL |
| `created_at` | Records when the session was created. | Date and Time | NOT NULL |
| `updated_at` | Records when the session was last updated. | Date and Time | NULL |

**Design notes:**

- `session_id` is the primary key.
- `booking_id` references a Booking within the same Bounded Context and may be enforced through a Foreign Key.
- `session_status` uses the approved Photography Session Status values.
- A session remains independently identifiable within its Booking Aggregate.

### 5.1.3 `booking_service_selections`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `booking_service_selection_id` | Uniquely identifies the service selection within a booking | Identifier | NOT NULL, PRIMARY KEY |
| `booking_id` | References the booking containing the selection. | Identifier | NOT NULL |
| `service_id` | References the selected Service. | Identifier | NOT NULL |
| `agreed_service_name` | Preserves the service name agreed at booking time. | Text | NOT NULL |
| `agreed_description` | Preserves the agreed service description, when applicable. | Text | NULL |
| `agreed_price` | Preserves the price agreed for this selection. | Money | NOT NULL |

**Design notes:**

- `booking_service_selection_id` provides an independent identity for each selection.
- `booking_id` is an internal reference to Booking Management and may use a Foreign Key.
- `service_id` is a cross-context reference to Services & Packages and must not use a direct Foreign Key.
- Repeated selections of the same Service within a Booking are permitted.
- Agreed service information and pricing must remain preserved independently of subsequent changes to the Service definition.

### 5.1.4 `booking_package_selections`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `booking_package_selection_id` | Uniquely identifies the package selection within a booking. | Identifier | NOT NULL, PRIMARY KEY |
| `booking_id` | References the booking containing the selection. | Identifier | NOT NULL |
| `package_id` | References the selected Package. | Identifier | NOT NULL |
| `agreed_package_name` | Preserves the package name agreed at booking time. | Text | NOT NULL |
| `agreed_description` | Preserves the agreed package description, when applicable. | Text | NULL |
| `agreed_price` | Preserves the package price agreed for this selection. | Money | NOT NULL |

**Design notes:**

- `booking_package_selection_id` provides an independent identity for each package selection.
- `booking_id` is an internal reference and may use a Foreign Key.
- `package_id` is a cross-context reference to Services & Packages and must not use a direct Foreign Key.
- Repeated selections of the same Package within a Booking are permitted.
- The agreed package price is preserved independently of subsequent changes to the current Package price.
- The selected package's agreed service contents are represented by `booking_package_service_snapshots`.

### 5.1.5 `booking_package_service_snapshots`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `snapshot_id` | Uniquely identifies the service snapshot within the selected package. | Identifier | NOT NULL, PRIMARY KEY |
| `booking_package_selection_id` | References the package selection containing this snapshot. | Identifier | NOT NULL |
| `service_id` | References the original Service represented by this snapshot. | Identifier | NOT NULL |
| `agreed_service_name` | Preserves the service name at the time of booking. | Text | NOT NULL |
| `agreed_description` | Preserves the service description agreed at booking time, when applicable. | Text | NULL |

**Design notes:**

- `snapshot_id` provides an independent identity for each service snapshot.
- `booking_package_selection_id` is an internal reference to Booking Package Selection and may use a Foreign Key.
- `service_id` is a cross-context reference and must not use a direct Foreign Key.
- Each snapshot belongs to exactly one Booking Package Selection.
- Multiple snapshots may reference the same Service.
- The package price is not duplicated in these snapshots; it remains in `booking_package_selections.agreed_price`.
- Snapshot information must remain unchanged when the original Service definition changes.

### 5.2 Payment Management

### 5.2.1 `payments`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `payment_id` | Uniquely identifies the payment. | Identifier | NOT NULL, PRIMARY KEY |
| `booking_id` | References the booking associated with the payment. | Identifier | NOT NULL |
| `recorded_amount` | Records the amount submitted for confirmation. | Money | NOT NULL |
| `payment_channel` | Identifies the external payment channel used. | Enumeration | NOT NULL |
| `payment_status` | Represents the payment's confirmation status. | Enumeration | NOT NULL |
| `recorded_at` | Records when the payment was recorded. | Date and Time | NOT NULL |
| `confirmed_at` | Records when the payment was confirmed. | Date and Time | NULL |

**Design notes:**

- `payment_id` is the primary key owned by Payment Management.
- `booking_id` is a cross-context reference to Booking Management and must not use a direct database Foreign Key constraint.
- `recorded_amount` preserves the amount submitted for confirmation.
- `payment_channel` represents the external payment channel used, such as cash or bank transfer.
- `payment_status` represents the payment confirmation lifecycle.
- `confirmed_at` remains nullable until the payment is confirmed.
- Payment confirmation is managed independently of Booking confirmation.
- Payment Management owns the authoritative Financial Position for each Booking.
- The Financial Position is derived from Confirmed Payments and successfully processed Refunds; it is not represented by an independent table in this model.

### 5.2.2 `refunds`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `refund_id` | Uniquely identifies the refund. | Identifier | NOT NULL, PRIMARY KEY |
| `payment_id` | References the payment associated with the refund. | Identifier | NOT NULL |
| `refund_amount` | Records the amount successfully refunded. | Money | NOT NULL |
| `refund_reason` | Describes the reason for the refund. | Text | NULL |
| `refunded_at` | Records when the refund was successfully processed. | Date and Time | NOT NULL |

**Design notes:**

- `refund_id` is the primary key.
- `payment_id` references a Payment owned by the same Bounded Context and may use a database Foreign Key constraint.
- Each Refund belongs to exactly one Payment.
- A Payment may have multiple Refunds.
- Each Refund represents an amount that has been successfully returned.
- `refunded_at` records the successful processing time.
- The total amount of processed Refunds must not exceed the total amount of Confirmed Payments associated with the Booking.
- A processed Refund reduces the Booking's Net Amount Paid.
- Refund calculations and their financial effects are managed by Payment Management.

### 5.3 Client Management

### 5.3.1 `clients`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `client_id` | Uniquely identifies the client. | Identifier | NOT NULL, PRIMARY KEY |
| `full_name` | Client's full name. | Text | NOT NULL |
| `email_address` | Client's email address. | Email Address | NOT NULL |
| `phone_number` | Client's contact number. | Phone Number | NOT NULL |
| `created_at` | Records when the client was created. | Date and Time | NOT NULL |
| `updated_at` | Records when the client information was last updated. | Date and Time | NULL |

**Design notes:**

- `client_id` is the primary key owned by Client Management.
- `email_address` and `phone_number` are both required.
- Client identity matching uses the combination of normalized email address and normalized phone number.
- The combination of normalized email address and normalized phone number must be unique across Client records.
- A Client must be reused during a Booking Request only when both normalized attributes match.
- Normalization rules must be applied consistently when storing and comparing these attributes.
- The physical implementation of normalization and uniqueness will be defined in the relevant database constraints and design decisions.
- Client Management owns the Client data and controls modifications to it.
- References to Client records from other Bounded Contexts must respect the established cross-context ownership rules.

### 5.4 Services & Packages

### 5.4.1 `services`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `service_id` | Uniquely identifies the service. | Identifier | NOT NULL, PRIMARY KEY |
| `name` | The service name. | Text | NOT NULL |
| `description` | Describes the service. | Text | NULL |
| `current_price` | The current price of the service. | Money | NOT NULL |
| `status` | Indicates the current status of the service. | Enumeration | NOT NULL |
| `created_at` | Records when the service was created. | Date and Time | NOT NULL |
| `updated_at` | Records when the service information was last updated. | Date and Time | NULL |

**Design notes:**

- `service_id` is the primary key owned by Services & Packages.
- `current_price` represents the service's current catalog price.
- Historical prices agreed upon in bookings are preserved in Booking Management and must not be affected by subsequent changes to the current service price.
- `status` represents the service's availability status in the service catalog.
- Services & Packages owns the Service data and controls modifications to it.
- References to Service records from other Bounded Contexts must respect the established cross-context ownership rules.

### 5.4.2 `packages`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `package_id` | Uniquely identifies the package. | Identifier | NOT NULL, PRIMARY KEY |
| `name` | The package name. | Text | NOT NULL |
| `description` | Describes the package. | Text | NULL |
| `current_price` | The current price of the package. | Money | NOT NULL |
| `status` | Indicates the current status of the package. | Enumeration | NOT NULL |
| `created_at` | Records when the package was created. | Date and Time | NOT NULL |
| `updated_at` | Records when the package information was last updated. | Date and Time | NULL |

**Design notes:**

- `package_id` is the primary key owned by Services & Packages.
- `current_price` represents the current catalog price of the package.
- Historical package prices agreed upon in bookings are preserved in Booking Management and must not be affected by subsequent changes to the current package price.
- `status` represents the package's availability status in the package catalog.
- A package must contain at least one Service, as required by the Logical Data Model.
- Services & Packages owns the Package data and controls modifications to it.

### 5.4.3 `package_services`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `package_id` | References the package participating in the relationship. | Identifier | NOT NULL, PRIMARY KEY, FOREIGN KEY |
| `service_id` | References the service included in the package. | Identifier | NOT NULL, PRIMARY KEY, FOREIGN KEY |

**Design notes:**

- This table physically implements the many-to-many relationship between Package and Service.
- The composite primary key consists of (`package_id`, `service_id`).
- `package_id` references `packages.package_id`.
- `service_id` references `services.service_id`.
- Both foreign keys are internal to Services & Packages and may enforce referential integrity at the database level.
- The composite primary key prevents the same Service from being associated with the same Package more than once.
- This table is a physical implementation of an existing logical relationship, not an additional Domain Entity or Aggregate Root.
- The rule requiring every Package to contain at least one Service cannot be enforced by these foreign keys alone. Its enforcement strategy will be addressed in the database constraints and validation design.

### 5.5 Invoice Management

### 5.5.1 `invoices`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `invoice_id` | Uniquely identifies the invoice. | Identifier | NOT NULL, PRIMARY KEY |
| `invoice_number` | The unique business number assigned to the invoice. | Text | NOT NULL |
| `booking_id` | References the Booking associated with the invoice. | Identifier | NOT NULL |
| `payment_id` | References the confirmed Payment associated with the invoice. | Identifier | NOT NULL |
| `payment_amount` | The gross amount of the payment associated with the invoice. | Money | NOT NULL |
| `cumulative_paid_amount` | The net amount paid for the Booking up to the invoice issue time. | Money | NOT NULL |
| `remaining_balance` | The remaining Booking balance at the invoice issue time. | Money | NOT NULL |
| `issued_at` | Records when the invoice was issued. | Date and Time | NOT NULL |

**Design notes:**

- `invoice_id` is the primary key owned by Invoice Management.
- `invoice_number` identifies the invoice as a business document and must be unique.
- `booking_id` references a Booking owned by Booking Management. It is a cross-context reference and must not be implemented as a direct foreign key.
- `payment_id` references a Payment owned by Payment Management. It is also a cross-context reference and must not be implemented as a direct foreign key.
- Each invoice must reference exactly one confirmed Payment.
- Each Payment may be associated with at most one Invoice.
- The Booking referenced by the invoice and the Booking referenced by its Payment must be the same.
- `payment_amount` preserves the gross amount of the individual Payment associated with the invoice.
- `cumulative_paid_amount` preserves the net amount paid for the Booking at the time the invoice is issued, including processed refunds up to that time.
- `remaining_balance` preserves the outstanding balance at the time the invoice is issued.
- Financial values stored in an issued invoice are historical snapshots and must not be recalculated or modified when subsequent Payments or Refunds occur.
- Invoice Management owns invoice records and controls their creation and lifecycle.
- Invoice generation and invoice email delivery are separate responsibilities. Email delivery is handled through Notification Management.

### 5.6 Inquiry Management

### 5.6.1 `inquiries`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `inquiry_id` | Uniquely identifies the inquiry. | Identifier | NOT NULL, PRIMARY KEY |
| `sender_name` | The name of the person submitting the inquiry. | Text | NOT NULL |
| `email_address` | The sender's email address. | Email Address | NOT NULL |
| `phone_number` | The sender's phone number. | Phone Number | NULL |
| `subject` | The subject of the inquiry. | Text | NOT NULL |
| `message` | The inquiry message. | Text | NOT NULL |
| `service_id` | References the related Service, if provided. | Identifier | NULL |
| `submitted_at` | Records when the inquiry was submitted. | Date and Time | NOT NULL |
| `inquiry_status` | Indicates the current status of the inquiry. | Enumeration | NOT NULL |

**Design notes:**

- `inquiry_id` is the primary key owned by Inquiry Management.
- `sender_name`, `email_address`, `subject`, and `message` are required inquiry information.
- `phone_number` is optional.
- `service_id` is an optional reference to a Service owned by Services & Packages.
- `service_id` is a cross-context reference and must not be implemented as a direct foreign key.
- An Inquiry remains independent of Booking and Client records.
- Submitting an Inquiry must not automatically create a Client.
- `inquiry_status` represents the inquiry's current processing status.
- Inquiry Management owns inquiry records and controls their lifecycle.

### 5.7 Portfolio Management

### 5.7.1 `portfolio_items`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `portfolio_item_id` | Uniquely identifies the portfolio item. | Identifier | NOT NULL, PRIMARY KEY |
| `title` | The portfolio item's title. | Text | NOT NULL |
| `description` | Describes the portfolio item. | Text | NULL |
| `media_reference` | References the media resource associated with the portfolio item. | Media Reference | NOT NULL |
| `display_order` | Determines the item's display position in the portfolio. | Integer | NOT NULL |
| `status` | Indicates the current status of the portfolio item. | Enumeration | NOT NULL |
| `created_at` | Records when the portfolio item was created. | Date and Time | NOT NULL |
| `updated_at` | Records when the portfolio item was last updated. | Date and Time | NULL |

**Design notes:**

- `portfolio_item_id` is the primary key owned by Portfolio Management.
- `media_reference` stores a reference to the media resource; the actual media file is managed by the configured File/Image Storage infrastructure.
- `display_order` determines the relative display position of the item.
- `status` represents the item's publication or availability status in the portfolio.
- Portfolio Management owns portfolio item data and controls its lifecycle.

### 5.7.2 `portfolio_categories`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `category_id` | Uniquely identifies the portfolio category. | Identifier | NOT NULL, PRIMARY KEY |
| `name` | The category name. | Text | NOT NULL |
| `description` | Describes the portfolio category. | Text | NULL |
| `display_order` | Determines the category's display position. | Integer | NOT NULL |
| `created_at` | Records when the category was created. | Date and Time | NOT NULL |
| `updated_at` | Records when the category was last updated. | Date and Time | NULL |

**Design notes:**

- `category_id` is the primary key owned by Portfolio Management.
- `display_order` determines the relative display position of the category.
- Portfolio Management owns portfolio category data and controls its modifications.

### 5.7.3 `portfolio_item_categories`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `portfolio_item_id` | References the portfolio item participating in the association. | Identifier | NOT NULL, PRIMARY KEY, FOREIGN KEY |
| `category_id` | References the portfolio category participating in the association. | Identifier | NOT NULL, PRIMARY KEY, FOREIGN KEY |

**Design notes:**

- This table physically implements the many-to-many relationship between Portfolio Item and Portfolio Category.
- The composite primary key consists of (`portfolio_item_id`, `category_id`).
- `portfolio_item_id` references `portfolio_items.portfolio_item_id`.
- `category_id` references `portfolio_categories.category_id`.
- Both foreign keys belong to Portfolio Management and may enforce referential integrity at the database level.
- The composite primary key prevents associating the same Portfolio Item with the same Category more than once.
- This table is the physical implementation of the existing logical associative entity `Portfolio Item Category Association`, not an additional Domain Entity or Aggregate Root.

### 5.8 Business Information

### 5.8.1 `business_profiles`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `business_profile_id` | Uniquely identifies the business profile. | Identifier | NOT NULL, PRIMARY KEY |
| `business_name` | The name of the photography business. | Text | NOT NULL |
| `description` | Describes the photography business. | Text | NULL |
| `base_currency_code` | Identifies the platform's base currency using an ISO 4217 three-letter currency code. | Currency Code | NOT NULL |
| `contact_email` | The business contact email address. | Email Address | NOT NULL |
| `contact_phone` | The business contact phone number. | Phone Number | NULL |
| `whatsapp_number` | The business WhatsApp contact number. | Phone Number | NULL |
| `business_address` | The business address. | Text | NULL |
| `updated_at` | Records when the business profile was last updated. | Date and Time | NOT NULL |

**Design notes:**

- `business_profile_id` is the primary key owned by Business Information.
- The table stores the business profile independently of Client records.
- `business_name` and `contact_email` are required.
- `contact_phone`, `whatsapp_number`, and `business_address` are optional.
- `updated_at` records the last modification time of the business profile.
- Business Information owns the business profile data and controls its modifications.
- `base_currency_code` stores the platform's configured base currency.
- The column uses `CHAR(3)` to store ISO 4217 currency codes.
- All monetary columns across the platform are interpreted using this currency.
- The base currency must not be changed after financial transactions have been recorded unless an explicit migration strategy preserves historical financial data.

### 5.9 Notification Management

### 5.9.1 `notifications`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `notification_id` | Uniquely identifies the notification. | Identifier | NOT NULL, PRIMARY KEY |
| `recipient_type` | Identifies the type of entity represented by the recipient reference. | Text | NOT NULL |
| `recipient_id` | Identifies the recipient within its owning Bounded Context. | Identifier | NOT NULL |
| `notification_type` | Identifies the business purpose or type of the notification. | Enumeration | NOT NULL |
| `created_at` | Records when the notification was created. | Date and Time | NOT NULL |

**Design notes:**

- `notification_id` is the primary key owned by Notification Management.
- `recipient_type` and `recipient_id` together physically represent the logical `Recipient Reference`.
- `recipient_type` identifies the recipient category, while `recipient_id` identifies the referenced record within its owning Bounded Context.
- The recipient reference does not transfer ownership of the referenced entity to Notification Management.
- The recipient reference may identify different supported recipient types; it must not be restricted to Client records.
- `recipient_id` is a cross-context reference and must not be implemented as a direct foreign key.
- `notification_type` identifies the business purpose of the notification.
- Notification Management owns notification records and controls their lifecycle.

### 5.9.2 `notification_delivery_attempts`

| Column | Description | Logical Type | Requirement |
|---|---|---|---|
| `delivery_attempt_id` | Uniquely identifies the delivery attempt. | Identifier | NOT NULL, PRIMARY KEY |
| `notification_id` | References the notification associated with the delivery attempt. | Identifier | NOT NULL, FOREIGN KEY |
| `channel` | Identifies the delivery channel used for the attempt. | Enumeration | NOT NULL |
| `delivery_destination` | Identifies the destination used for the delivery attempt. | Text | NOT NULL |
| `attempt_status` | Indicates the outcome or current status of the delivery attempt. | Enumeration | NOT NULL |
| `attempted_at` | Records when the delivery attempt was initiated. | Date and Time | NOT NULL |
| `sent_at` | Records when the notification was successfully sent, if applicable. | Date and Time | NULL |
| `failure_reason` | Describes why the delivery attempt failed, if applicable. | Text | NULL |

**Design notes:**

- `delivery_attempt_id` is the primary key owned by Notification Management.
- `notification_id` references `notifications.notification_id` and is an internal relationship within the same Bounded Context.
- A Notification may have multiple Delivery Attempts.
- Every Delivery Attempt must belong to exactly one Notification.
- `channel` identifies the delivery channel used for the attempt.
- `delivery_destination` stores the actual destination used for delivery, such as an email address or phone number.
- `attempt_status` records the outcome or current state of the delivery attempt.
- `sent_at` remains NULL when the notification has not been successfully sent.
- `failure_reason` is optional and is populated when a delivery attempt fails.
- Each delivery attempt is recorded independently to preserve the notification delivery history.
- Notification Management owns notification records and delivery attempt records.

---

## 6. Primary and Foreign Key Mapping

### 6.1 Primary Key Strategy

The database uses surrogate primary keys to uniquely identify records across the physical data model.

The following principles apply:

- Each entity table must have a primary key.
- Primary key columns must be NOT NULL and uniquely identify their records.
- Surrogate identifiers are used instead of business attributes as primary keys.
- Primary key values are generated by the application or database according to the selected identifier generation strategy.
- Primary key values must remain stable throughout the lifetime of a record.
- Composite primary keys are used for associative tables where the combination of their participating identifiers uniquely identifies each association.
- Primary keys must not encode business meaning or depend on mutable attributes.
- Identifier generation and physical data type details are defined in the relevant physical design sections.

### 6.2 Primary Key Mapping

| Bounded Context | Table | Primary Key |
|---|---|---|
| Booking Management | `bookings` | `booking_id` |
| Booking Management | `photography_sessions` | `session_id` |
| Booking Management | `booking_service_selections` | `booking_service_selection_id` |
| Booking Management | `booking_package_selections` | `booking_package_selection_id` |
| Booking Management | `booking_package_service_snapshots` | `snapshot_id` |
| Payment Management | `payments` | `payment_id` |
| Payment Management | `refunds` | `refund_id` |
| Client Management | `clients` | `client_id` |
| Services & Packages | `services` | `service_id` |
| Services & Packages | `packages` | `package_id` |
| Services & Packages | `package_services` | (`package_id`, `service_id`) |
| Invoice Management | `invoices` | `invoice_id` |
| Inquiry Management | `inquiries` | `inquiry_id` |
| Portfolio Management | `portfolio_items` | `portfolio_item_id` |
| Portfolio Management | `portfolio_categories` | `category_id` |
| Portfolio Management | `portfolio_item_categories` | (`portfolio_item_id`, `category_id`) |
| Business Information | `business_profiles` | `business_profile_id` |
| Notification Management | `notifications` | `notification_id` |
| Notification Management | `notification_delivery_attempts` | `delivery_attempt_id` |

### 6.3 Foreign Key Strategy

Foreign keys enforce referential integrity between tables within the same Bounded Context.

The following principles apply:

- Foreign keys may be defined between tables owned by the same Bounded Context.
- Cross-context references must not be implemented as direct database foreign keys.
- Each Bounded Context remains responsible for the integrity and lifecycle of its own data.
- Cross-context references are maintained through application-level contracts and integration mechanisms.
- A shared database does not imply shared data ownership or unrestricted access to another Bounded Context's tables.
- Foreign key constraints must reference primary keys or explicitly defined unique candidate keys.
- Foreign key deletion and update behaviors must preserve the established business rules and historical records.
- Referential integrity requirements that cannot be enforced through database foreign keys must be handled through the owning Bounded Context and its integration contracts.

### 6.4 Internal Foreign Key Mapping

The following foreign key relationships are defined between tables within the same Bounded Context.

| Bounded Context | Child Table | Foreign Key Column | Referenced Table | Referenced Column |
|---|---|---|---|---|
| Booking Management | `photography_sessions` | `booking_id` | `bookings` | `booking_id` |
| Booking Management | `booking_service_selections` | `booking_id` | `bookings` | `booking_id` |
| Booking Management | `booking_package_selections` | `booking_id` | `bookings` | `booking_id` |
| Booking Management | `booking_package_service_snapshots` | `booking_package_selection_id` | `booking_package_selections` | `booking_package_selection_id` |
| Payment Management | `refunds` | `payment_id` | `payments` | `payment_id` |
| Services & Packages | `package_services` | `package_id` | `packages` | `package_id` |
| Services & Packages | `package_services` | `service_id` | `services` | `service_id` |
| Portfolio Management | `portfolio_item_categories` | `portfolio_item_id` | `portfolio_items` | `portfolio_item_id` |
| Portfolio Management | `portfolio_item_categories` | `category_id` | `portfolio_categories` | `category_id` |
| Notification Management | `notification_delivery_attempts` | `notification_id` | `notifications` | `notification_id` |

**Referential Actions:**

- `ON DELETE RESTRICT` applies to all listed foreign key relationships.
- `ON UPDATE RESTRICT` applies to all listed foreign key relationships.
- Primary key values are immutable and must not be changed after record creation.
- Parent records must not be physically deleted while dependent records reference them.
- Associative records must be explicitly removed through their owning Bounded Context when removal is permitted by business rules.
- Historical booking, payment, invoice, and notification records must be preserved according to their respective lifecycle rules.

### 6.5 Cross-Context References

Cross-context references are represented by identifier columns without direct database foreign key constraints.

The following references are maintained through application-level contracts and integration mechanisms.

| Source Bounded Context | Source Table | Reference Column | Target Bounded Context | Target Concept |
|---|---|---|---|---|
| Booking Management | `bookings` | `client_id` | Client Management | Client |
| Booking Management | `booking_service_selections` | `service_id` | Services & Packages | Service |
| Booking Management | `booking_package_selections` | `package_id` | Services & Packages | Package |
| Booking Management | `booking_package_service_snapshots` | `service_id` | Services & Packages | Service |
| Payment Management | `payments` | `booking_id` | Booking Management | Booking |
| Invoice Management | `invoices` | `booking_id` | Booking Management | Booking |
| Invoice Management | `invoices` | `payment_id` | Payment Management | Payment |
| Inquiry Management | `inquiries` | `service_id` | Services & Packages | Service |
| Notification Management | `notifications` | (`recipient_type`, `recipient_id`) | Recipient's Owning Bounded Context | Recipient |

**Design notes:**

- Cross-context identifier columns must use the same identifier representation as the referenced identifiers.
- The owning Bounded Context is responsible for validating references when they are created or changed.
- Cross-context references must be validated through explicit application contracts or integration mechanisms.
- A Bounded Context must not directly modify records owned by another Bounded Context.
- The absence of a database foreign key does not remove the requirement to maintain reference integrity.
- Historical references must remain interpretable even when the referenced record is subsequently modified or becomes unavailable.
- Recipient references are polymorphic and are identified by the combination of `recipient_type` and `recipient_id`. They must not be constrained to a single recipient entity or Bounded Context.

### 6.6 Referential Integrity Rules

The following rules govern referential integrity across the physical data model.

#### 6.6.1 Internal Referential Integrity

- Every Photography Session must reference an existing Booking.
- Every Booking Service Selection must reference an existing Booking.
- Every Booking Package Selection must reference an existing Booking.
- Every Booking Package Service Snapshot must reference an existing Booking Package Selection.
- Every Refund must reference an existing Payment.
- Every Package Service association must reference an existing Package and Service.
- Every Portfolio Item Category association must reference an existing Portfolio Item and Portfolio Category.
- Every Notification Delivery Attempt must reference an existing Notification.

These rules are enforced through database foreign key constraints.

#### 6.6.2 Cross-Context Referential Integrity

- Every Booking must reference a valid Client.
- Every Booking Service Selection must reference a valid Service.
- Every Booking Package Selection must reference a valid Package.
- Every Booking Package Service Snapshot must reference a valid Service.
- Every Payment must reference a valid Booking.
- Every Invoice must reference a valid Booking and a valid confirmed Payment.
- Every Inquiry with a specified Service Identifier must reference a valid Service.
- Every Notification must reference a valid recipient through its recipient type and identifier.

These rules are validated through the owning Bounded Context's application contracts and integration mechanisms.

#### 6.6.3 Cross-Context Consistency Rules

- The Booking referenced by an Invoice must be the same Booking referenced by its associated Payment.
- A Payment must belong to the Booking identified by its `booking_id`.
- A Refund must not exceed the remaining refundable amount permitted by the Booking's confirmed payments and processed refunds.
- A Payment may be associated with at most one Invoice.
- A Client reference must resolve to the Client identified by `client_id`.
- Historical Booking selections and package service snapshots must preserve the agreed information independently of subsequent Service or Package modifications.
- Cross-context consistency must not depend on a single database transaction spanning multiple Bounded Contexts.

#### 6.6.4 Integrity Enforcement

- Database constraints enforce internal referential integrity.
- Application-level validation enforces cross-context reference validity and business consistency.
- Integration events communicate relevant changes between Bounded Contexts.
- Integration event consumers must be idempotent and tolerate duplicate or out-of-order event delivery.
- Transactional Outbox mechanisms must be used where reliable publication of integration events is required.
- Cross-context operations must not bypass the ownership and consistency rules of the involved Bounded Contexts.

---

## 7. Data Type Selection

### 7.1 Data Type Selection Principles

Physical data types are selected according to the nature, constraints, and expected usage of each attribute.

The following principles apply:

- Use MySQL native data types that accurately represent the intended data.
- Select data types that provide sufficient capacity without unnecessary storage overhead.
- Use consistent data types for identifiers and their corresponding references.
- Preserve the precision of financial values and avoid floating-point representations for monetary data.
- Use appropriate character lengths for bounded text attributes.
- Use temporal data types that preserve the required date and time precision.
- Store timestamps consistently using UTC.
- Use nullable columns only when the corresponding attribute is optional or its value may legitimately be unavailable.
- Avoid database-specific data representations that introduce unnecessary complexity.
- Ensure that selected data types support the integrity and lifecycle requirements of the owning Bounded Context.

### 7.2 Identifier Data Types

All surrogate identifier columns use `BIGINT UNSIGNED`.

The following rules apply:

- Surrogate primary key columns use `BIGINT UNSIGNED AUTO_INCREMENT`.
- Foreign key columns use the exact same data type and signedness as their referenced primary keys.
- Cross-context reference columns use `BIGINT UNSIGNED` to maintain consistency with the referenced identifiers.
- Composite primary key columns use `BIGINT UNSIGNED` for each participating identifier.
- Identifier columns must not allow NULL values when they represent required relationships.
- Auto-increment generation is used only for independently generated surrogate identifiers.
- Composite primary keys do not use auto-increment generation.

The following identifier columns use `BIGINT UNSIGNED AUTO_INCREMENT`:

- `booking_id`
- `session_id`
- `booking_service_selection_id`
- `booking_package_selection_id`
- `snapshot_id`
- `payment_id`
- `refund_id`
- `client_id`
- `service_id`
- `package_id`
- `invoice_id`
- `inquiry_id`
- `portfolio_item_id`
- `category_id`
- `business_profile_id`
- `notification_id`
- `delivery_attempt_id`

The following columns use `BIGINT UNSIGNED` as part of composite primary keys:

- `package_services.package_id`
- `package_services.service_id`
- `portfolio_item_categories.portfolio_item_id`
- `portfolio_item_categories.category_id`

All other identifier reference columns use `BIGINT UNSIGNED`, including cross-context references.

The database generates surrogate identifier values when new records are inserted. Generated identifiers remain immutable throughout the lifetime of their records.

### 7.3 Text and String Data Types

#### 7.3.1 Character Set and Collation

The database uses `utf8mb4` as the character set for text data.

The following principles apply:

- All textual columns must support the `utf8mb4` character set.
- The selected collation must support Arabic and English text.
- Text comparison and sorting behavior must be consistent across the database.
- Case-insensitive comparison is used for email addresses and other attributes where case-insensitive matching is required.
- Collation behavior must not replace application-level normalization rules.
- The database default character set and collation must be consistent with the character set and collation of individual textual columns.

#### 7.3.2 Bounded String Types

`VARCHAR(n)` is used for textual attributes with defined or reasonably bounded maximum lengths.

The following mappings apply:

| Table | Column | MySQL Data Type |
|---|---|---|
| `clients` | `full_name` | `VARCHAR(150)` |
| `inquiries` | `sender_name` | `VARCHAR(150)` |
| `business_profiles` | `business_name` | `VARCHAR(150)` |
| `services` | `name` | `VARCHAR(150)` |
| `packages` | `name` | `VARCHAR(150)` |
| `booking_service_selections` | `agreed_service_name` | `VARCHAR(150)` |
| `booking_package_selections` | `agreed_package_name` | `VARCHAR(150)` |
| `booking_package_service_snapshots` | `agreed_service_name` | `VARCHAR(150)` |
| `portfolio_items` | `title` | `VARCHAR(200)` |
| `portfolio_categories` | `name` | `VARCHAR(100)` |
| `inquiries` | `subject` | `VARCHAR(200)` |
| `invoices` | `invoice_number` | `VARCHAR(50)` |
| `clients` | `email_address` | `VARCHAR(254)` |
| `inquiries` | `email_address` | `VARCHAR(254)` |
| `business_profiles` | `contact_email` | `VARCHAR(254)` |
| `clients` | `phone_number` | `VARCHAR(16)` |
| `inquiries` | `phone_number` | `VARCHAR(16)` |
| `business_profiles` | `contact_phone` | `VARCHAR(16)` |
| `business_profiles` | `whatsapp_number` | `VARCHAR(16)` |
| `notifications` | `recipient_type` | `VARCHAR(50)` |
| `notification_delivery_attempts` | `delivery_destination` | `VARCHAR(254)` |
| `portfolio_items` | `media_reference` | `VARCHAR(2048)` |
| `photography_sessions` | `location` | `VARCHAR(500)` |
| `business_profiles` | `business_address` | `VARCHAR(500)` |

**Design notes:**

- The selected lengths represent maximum storage limits, not substitutes for application-level validation.
- Email addresses use `VARCHAR(254)` to accommodate the maximum supported email address length.
- Phone numbers use `VARCHAR(16)` to support the E.164 international format, including the leading `+` sign.
- Names, titles, and other user-facing text must support Arabic and English characters through the configured `utf8mb4` character set.
- Historical agreed names must remain unchanged when the corresponding Service or Package catalog record is modified.
- `media_reference` stores a stable media resource reference rather than the media file itself.
- `delivery_destination` stores the destination appropriate to the delivery channel.
- The selected lengths must be enforced consistently by application-level validation.

#### 7.3.3 Long Text Data Types

`TEXT` is used for attributes containing descriptions, messages, or explanatory content whose length may vary significantly.

The following mappings apply:

| Table | Column | MySQL Data Type |
|---|---|---|
| `services` | `description` | `TEXT` |
| `packages` | `description` | `TEXT` |
| `booking_service_selections` | `agreed_description` | `TEXT` |
| `booking_package_selections` | `agreed_description` | `TEXT` |
| `booking_package_service_snapshots` | `agreed_description` | `TEXT` |
| `inquiries` | `message` | `TEXT` |
| `portfolio_items` | `description` | `TEXT` |
| `portfolio_categories` | `description` | `TEXT` |
| `business_profiles` | `description` | `TEXT` |
| `refunds` | `refund_reason` | `TEXT` |
| `notification_delivery_attempts` | `failure_reason` | `TEXT` |

**Design notes:**

- `TEXT` is reserved for variable-length descriptive content.
- Long text columns must not be used for identifiers, codes, or attributes with clearly defined length limits.
- Historical descriptions stored in Booking Management must remain unchanged when the corresponding Service or Package description is modified.
- Application-level validation must enforce reasonable content limits according to the relevant business requirements.
- Long text columns must not be used as primary keys or foreign keys.

#### 7.3.4 Email Address and Phone Number Representation

Email addresses use `VARCHAR(254)`.

The following rules apply:

- Email addresses are stored in normalized canonical form.
- Leading and trailing whitespace must be removed.
- Email addresses are normalized to lowercase for consistent matching.
- Email validation is performed at the application level.
- Database collation must support case-insensitive email comparison.

Phone numbers use `VARCHAR(16)`.

The following rules apply:

- Phone numbers are stored in E.164 international format.
- The leading `+` sign is preserved.
- Phone number validation and normalization are performed at the application level.
- Local phone number formats must be converted to E.164 before storage.
- Optional phone number attributes may contain NULL.

The same canonical representation rules apply to email addresses and phone numbers wherever these attributes are stored.

Notification delivery destinations must be normalized according to their delivery channel.

#### 7.3.5 Media Reference Representation

The `portfolio_items.media_reference` column uses `VARCHAR(2048)`.

The following rules apply:

- The column stores a reference to a media resource managed by the configured File/Image Storage infrastructure.
- The actual media file is not stored in the database.
- The reference should identify a stable storage resource, such as a storage key or path.
- Temporary or expiring access URLs must not be treated as permanent media references.
- Media storage and retrieval responsibilities remain outside the Portfolio Management database schema.

#### 7.3.6 Text Data Type Mapping

The selected MySQL text data types are summarized below.

| Logical Data | MySQL Data Type |
|---|---|
| General bounded text | `VARCHAR(n)` |
| Long descriptions and messages | `TEXT` |
| Email Address | `VARCHAR(254)` |
| Phone Number | `VARCHAR(16)` |
| Media Reference | `VARCHAR(2048)` |
| Recipient Type | `VARCHAR(50)` |
| Delivery Destination | `VARCHAR(254)` |

Specific column lengths are defined in the preceding mappings.

### 7.4 Numeric Data Types

Integer data types are used for numeric attributes that represent whole-number values.

The following mappings apply:

| Table | Column | MySQL Data Type |
|---|---|---|
| `portfolio_items` | `display_order` | `INT UNSIGNED` |
| `portfolio_categories` | `display_order` | `INT UNSIGNED` |

**Design notes:**

- `INT UNSIGNED` is used for display ordering values because they represent non-negative whole numbers.
- The selected type provides sufficient capacity for ordering portfolio items and categories without requiring a larger integer type.
- Display ordering values must not contain fractional components.
- Application-level validation must ensure that assigned values comply with the relevant ordering rules.
- Floating-point types (`FLOAT` and `DOUBLE`) must not be used for values requiring exact numeric representation.
- Monetary attributes are excluded from this section and are defined separately in Section 10 — Currency and Monetary Representation.
- Identifier attributes are defined separately in Section 7.2 — Identifier Data Types.

### 7.5 Temporal Data Types

`DATETIME(6)` is used for attributes representing date and time values.

The following mappings apply:

| Table | Column | MySQL Data Type |
|---|---|---|
| `bookings` | `created_at` | `DATETIME(6)` |
| `bookings` | `updated_at` | `DATETIME(6)` |
| `photography_sessions` | `scheduled_start` | `DATETIME(6)` |
| `photography_sessions` | `scheduled_end` | `DATETIME(6)` |
| `photography_sessions` | `created_at` | `DATETIME(6)` |
| `photography_sessions` | `updated_at` | `DATETIME(6)` |
| `payments` | `recorded_at` | `DATETIME(6)` |
| `payments` | `confirmed_at` | `DATETIME(6)` |
| `refunds` | `refunded_at` | `DATETIME(6)` |
| `clients` | `created_at` | `DATETIME(6)` |
| `clients` | `updated_at` | `DATETIME(6)` |
| `services` | `created_at` | `DATETIME(6)` |
| `services` | `updated_at` | `DATETIME(6)` |
| `packages` | `created_at` | `DATETIME(6)` |
| `packages` | `updated_at` | `DATETIME(6)` |
| `invoices` | `issued_at` | `DATETIME(6)` |
| `inquiries` | `submitted_at` | `DATETIME(6)` |
| `portfolio_items` | `created_at` | `DATETIME(6)` |
| `portfolio_items` | `updated_at` | `DATETIME(6)` |
| `portfolio_categories` | `created_at` | `DATETIME(6)` |
| `portfolio_categories` | `updated_at` | `DATETIME(6)` |
| `business_profiles` | `updated_at` | `DATETIME(6)` |
| `notifications` | `created_at` | `DATETIME(6)` |
| `notification_delivery_attempts` | `attempted_at` | `DATETIME(6)` |
| `notification_delivery_attempts` | `sent_at` | `DATETIME(6)` |

**Design notes:**

- `DATETIME(6)` provides microsecond precision for date and time values.
- All stored date and time values must use UTC.
- Application-level components are responsible for converting between UTC and the applicable local time zone when accepting or displaying date and time values.
- `DATETIME(6)` is preferred over `TIMESTAMP` to avoid automatic time zone conversion by MySQL and its more limited supported date range.
- Optional date and time attributes must allow `NULL` according to their definitions in Section 5.
- Required date and time attributes must not allow `NULL`.
- Date and time values representing historical business events must remain unchanged after creation.
- No separate time zone columns are introduced in this physical model.

### 7.6 Boolean Data Types

MySQL does not provide a separate native Boolean storage type. The `BOOLEAN` and `BOOL` aliases are represented internally as `TINYINT(1)`.

The following principles apply:

- `TINYINT(1)` is the selected physical representation for Boolean attributes when required.
- Boolean values must be restricted to `0` (false) and `1` (true).
- Database constraints and application-level validation must enforce the permitted values.
- Boolean columns must use `NOT NULL` when the attribute is mandatory.
- Nullable Boolean columns are permitted only when the domain explicitly distinguishes an unknown or unavailable value from both true and false.
- No Boolean columns are currently defined in the Physical Data Model.
- New Boolean attributes must not be introduced without a corresponding requirement in the Logical Data Model.

### 7.7 Data Type Mapping Summary

The following table summarizes the physical data type decisions defined in this section.

| Attribute Category | MySQL Data Type | Application |
|---|---|---|
| Surrogate Identifiers | `BIGINT UNSIGNED AUTO_INCREMENT` | Independently generated primary keys |
| Identifier References | `BIGINT UNSIGNED` | Foreign keys and cross-context references |
| Composite Primary Key Components | `BIGINT UNSIGNED` | Associative table identifiers |
| Bounded Text | `VARCHAR(n)` | Names, titles, email addresses, phone numbers, codes, and references |
| Long Text | `TEXT` | Descriptions, messages, and explanatory content |
| Integer Values | `INT UNSIGNED` | Display ordering values |
| Date and Time | `DATETIME(6)` | Timestamps and scheduled date and time values |
| Boolean Values | `TINYINT(1)` | Boolean attributes when introduced by the Logical Data Model |

**Additional rules:**

- All textual columns use the `utf8mb4` character set.
- All stored date and time values use UTC.
- Identifier references must use the same data type and signedness as their referenced identifiers.
- Monetary attributes are excluded from this mapping and are defined separately in Section 10 — Currency and Monetary Representation.
- Enumeration attributes are addressed separately in Section 9 — Enumeration Representation.
- No Boolean columns are currently defined in the Physical Data Model.
- Data type decisions must remain consistent across tables and Bounded Contexts.

---

## 8. Nullability and Default Values

### 8.1 Nullability Principles

Column nullability is determined by the mandatory or optional nature of the corresponding attribute in the Logical Data Model.

The following principles apply:

- Columns representing mandatory attributes must use `NOT NULL`.
- Columns representing optional attributes must allow `NULL`.
- `NULL` represents the absence of a value and must not be used as a substitute for empty strings, zero values, or default business states.
- Optional attributes must remain nullable unless an explicit business rule requires a value.
- Identifier columns representing required relationships must use `NOT NULL`.
- Primary key columns must always use `NOT NULL`.
- Nullable columns must not weaken mandatory business relationships or domain invariants.
- Application-level validation must enforce business requirements that cannot be expressed through column nullability alone.
- Nullability decisions must remain consistent with the Logical Data Model and the physical column definitions in Section 5.

### 8.2 Nullable Column Mapping

The following columns allow `NULL` values because their corresponding attributes are optional in the Logical Data Model.

| Bounded Context | Table | Column |
|---|---|---|
| Booking Management | `bookings` | `updated_at` |
| Booking Management | `photography_sessions` | `scheduled_end` |
| Booking Management | `photography_sessions` | `location` |
| Booking Management | `photography_sessions` | `updated_at` |
| Booking Management | `booking_service_selections` | `agreed_description` |
| Booking Management | `booking_package_selections` | `agreed_description` |
| Booking Management | `booking_package_service_snapshots` | `agreed_description` |
| Payment Management | `payments` | `confirmed_at` |
| Payment Management | `refunds` | `refund_reason` |
| Client Management | `clients` | `updated_at` |
| Services & Packages | `services` | `description` |
| Services & Packages | `services` | `updated_at` |
| Services & Packages | `packages` | `description` |
| Services & Packages | `packages` | `updated_at` |
| Inquiry Management | `inquiries` | `phone_number` |
| Portfolio Management | `portfolio_items` | `description` |
| Portfolio Management | `portfolio_items` | `updated_at` |
| Portfolio Management | `portfolio_categories` | `description` |
| Portfolio Management | `portfolio_categories` | `updated_at` |
| Business Information | `business_profiles` | `description` |
| Business Information | `business_profiles` | `contact_phone` |
| Business Information | `business_profiles` | `whatsapp_number` |
| Business Information | `business_profiles` | `business_address` |
| Notification Management | `notification_delivery_attempts` | `sent_at` |
| Notification Management | `notification_delivery_attempts` | `failure_reason` |

**Design notes:**

- All columns not listed in this table must use `NOT NULL`.
- Nullable foreign key columns are not introduced by this model.
- Optional descriptions and contact details use `NULL` when not provided.
- `payments.confirmed_at` remains `NULL` until the payment is confirmed.
- `notification_delivery_attempts.sent_at` remains `NULL` until the delivery attempt is successfully sent.
- `notification_delivery_attempts.failure_reason` remains `NULL` when no failure reason applies.
- `photography_sessions.scheduled_end` may be `NULL` when an end time has not been specified.
- `updated_at` may be `NULL` when a record has not yet been updated after creation.

### 8.3 Default Value Principles

Database default values are applied only when they represent a valid and consistent value for the corresponding attribute.

The following principles apply:

- Columns must not define default values unless explicitly justified by the data model or a technical requirement.
- Mandatory business attributes must be provided explicitly by the application.
- Domain status and lifecycle attributes must not receive implicit database defaults.
- Monetary attributes must not default to zero unless explicitly required by a business rule.
- Optional attributes must use `NULL` when no value is available, rather than an arbitrary default.
- Identifier values are generated through their defined primary key generation strategy.
- Creation and event timestamps must be assigned explicitly by the application or an approved database mechanism.
- `updated_at` must not receive an automatic default value that implies an update has occurred.
- Default values must not conceal missing data or bypass application-level validation.
- Any future default value must be documented with its purpose and scope before implementation.

### 8.4 Default Value Mapping

No explicit database default values are currently defined for the columns in the Physical Data Model.

The following rules apply:

- Mandatory business attributes must be supplied explicitly by the application.
- Domain status and lifecycle values must be assigned by the corresponding domain operations.
- Monetary values must be supplied explicitly.
- Optional attributes use `NULL` when no value is available.
- Surrogate identifiers are generated through `AUTO_INCREMENT`, which is an identifier generation mechanism rather than a business default value.
- Creation, confirmation, submission, and other event timestamps are assigned through the application's approved time management mechanism.
- No implicit default values are introduced for status, monetary, textual, or temporal attributes.

Any future database default must be justified by an explicit requirement and documented in this section before implementation.

---

## 9. Enumeration Representation

### 9.1 Enumeration Representation Principles

Enumeration attributes represent a predefined set of valid values defined by the domain.

The following principles apply:

- Enumeration values are stored using `VARCHAR(50)`.
- MySQL native `ENUM` types are not used.
- Stored values must correspond exactly to the values defined by the owning Bounded Context.
- Enumeration values must be validated by the application before persistence.
- Database constraints may additionally enforce permitted values where appropriate.
- Enumeration values must not be assigned implicit database defaults.
- Adding, renaming, or removing an enumeration value must be treated as an explicit domain and schema compatibility change.
- Enumeration values must remain consistent with the corresponding domain definitions, lifecycle rules, and integration contracts.
- Enumeration attributes must not contain arbitrary user-provided values.

### 9.2 Enumeration Column Mapping

All enumeration attributes use `VARCHAR(50)`.

| Bounded Context | Table | Column | Description |
|---|---|---|---|
| Booking Management | `bookings` | `booking_status` | Booking lifecycle status |
| Booking Management | `photography_sessions` | `session_status` | Photography Session lifecycle status |
| Payment Management | `payments` | `payment_channel` | Payment channel |
| Payment Management | `payments` | `payment_status` | Payment lifecycle status |
| Services & Packages | `services` | `status` | Service availability status |
| Services & Packages | `packages` | `status` | Package availability status |
| Inquiry Management | `inquiries` | `inquiry_status` | Inquiry lifecycle status |
| Portfolio Management | `portfolio_items` | `status` | Portfolio Item publication status |
| Notification Management | `notifications` | `notification_type` | Notification classification |
| Notification Management | `notification_delivery_attempts` | `channel` | Notification delivery channel |
| Notification Management | `notification_delivery_attempts` | `attempt_status` | Delivery attempt status |

**Design notes:**

- All mapped columns use `VARCHAR(50) NOT NULL`.
- Enumeration values are stored as textual identifiers, not numeric codes.
- Each Bounded Context owns the definitions and valid values of its enumeration attributes.
- The same textual value may be used in different Bounded Contexts only when its meaning and semantics are consistent.
- Enumeration values must not be translated in database storage. Localization is handled at the presentation layer.
- The permitted values for each enumeration are documented separately from this physical column mapping.

### 9.3 Approved Enumeration Values

| Attribute | Approved Values |
|---|---|
| `booking_status` | `Submitted`, `AdditionalInformationRequested`, `Approved`, `Confirmed`, `InProgress`, `Completed`, `Rejected`, `Cancelled`, `Terminated` |
| `session_status` | `Scheduled`, `InProgress`, `Completed` |

---

### 9.4 Remaining Enumeration Value Definitions

This section defines the proposed permitted values for enumeration attributes whose values have not yet been formally established in the approved domain documentation.

The proposed values must remain consistent with the responsibilities and lifecycle rules of their owning Bounded Contexts.

#### 9.4.1 Payment Management

**Payment Channel**

| Value | Description |
|---|---|
| `Cash` | Payment received in cash |
| `BankTransfer` | Payment received through a bank transfer |
| `Other` | Payment received through another agreed external payment method |

**Payment Status**

| Value | Description |
|---|---|
| `Recorded` | Payment has been received externally and recorded in the platform, but has not yet been confirmed |
| `Confirmed` | The recorded Payment has been verified and confirmed by the Photographer |

**Design notes:**

- The Photographer records a Payment only after receiving the payment externally.
- A newly recorded Payment starts with the `Recorded` status.
- The Photographer verifies and confirms each recorded Payment.
- `confirmed_at` is populated when the Payment is confirmed and remains NULL while the Payment is unconfirmed.
- `PaymentConfirmed` is raised when a Payment is confirmed.
- The initial release does not include a Payment rejection status.
- Refund is an independent entity within the Payment Aggregate and is not represented as a Payment status.

#### 9.4.2 Services & Packages

**Service Status and Package Status**

The same set of values applies to both attributes.

| Value | Description |
|---|---|
| `Active` | Available for new Booking selections |
| `Inactive` | Unavailable for new Booking selections |

**Design notes:**

- Only Active Services and Packages may be selected for new Bookings.
- Changing a Service or Package to Inactive does not delete its record.
- Deactivation does not affect existing Bookings or their agreed terms.
- Historical agreed information stored in Booking selections and snapshots must remain unchanged.

#### 9.4.3 Inquiry Management

**Inquiry Status**

| Value | Description |
|---|---|
| `New` | Inquiry has been submitted and is awaiting review |
| `InProgress` | The Photographer is reviewing or handling the Inquiry |
| `Responded` | A response has been provided to the Inquiry |
| `Closed` | Inquiry handling has been completed |

**Design notes:**

- A newly submitted Inquiry starts with the `New` status.
- `Responded` does not necessarily mean that the Inquiry is closed, as further follow-up may be required.
- Closing an Inquiry does not create a Booking or Client.
- Inquiry Management remains independent of Booking Management.

#### 9.4.4 Portfolio Management

**Portfolio Item Status**

| Value | Description |
|---|---|
| `Draft` | Portfolio Item is being prepared and is not publicly visible |
| `Published` | Portfolio Item is publicly visible |
| `Archived` | Portfolio Item is no longer available for public presentation but remains stored |

**Design notes:**

- Only Published Portfolio Items are visible to public visitors.
- Draft and Archived items remain stored and are not publicly displayed.
- Archiving a Portfolio Item does not imply deletion of its media files or associated data.

#### 9.4.5 Notification Management

**Notification Type**

| Value | Description |
|---|---|
| `BookingRequestSubmitted` | A Booking Request has been submitted |
| `BookingRequestAdditionalInformationRequested` | Additional information is required for a Booking Request |
| `BookingRequestApproved` | A Booking Request has been approved |
| `BookingRequestRejected` | A Booking Request has been rejected |
| `BookingConfirmed` | A Booking has been confirmed |
| `InvoiceGenerated` | An Invoice has been generated for a confirmed Payment |

**Design notes:**

- Notification types identify the business situation for which a Notification is created.
- The names are aligned with the corresponding Domain Event names where applicable.
- Not every Domain Event requires a Notification.
- Notification creation must follow the notification rules of Notification Management.
- A Notification is independent of its delivery attempts.

**Notification Delivery Channel**

| Value | Description |
|---|---|
| `Email` | Notification delivered through email |

**Design notes:**

- Email is the supported notification delivery channel in the initial release.
- Additional channels require an explicit scope and design decision.

**Notification Delivery Attempt Status**

| Value | Description |
|---|---|
| `Pending` | The delivery attempt has started and its outcome is not yet known |
| `Sent` | The Email Service has accepted the message for sending |
| `Failed` | The delivery attempt has failed |

**Design notes:**

- `Pending` represents an attempt in progress, not a Notification waiting in a queue before an attempt starts.
- `attempted_at` is populated when the delivery attempt starts.
- `Sent` indicates successful submission to the Email Service; it does not guarantee delivery to the recipient's inbox.
- `sent_at` is populated when the Email Service accepts the message for sending.
- `failure_reason` is populated when the delivery attempt fails.
- A failed delivery attempt does not invalidate the associated Notification or Invoice.
- Each retry is recorded as a separate Notification Delivery Attempt, preserving the history of previous attempts.

 ---

## 10. Currency and Monetary Representation

### 10.1 Monetary Representation Principles

The platform uses a single base currency for all financial operations.

The following principles apply:

- The Photographer configures one base currency for the photography business.
- All monetary values across the platform are expressed in the configured base currency.
- The same currency applies to Bookings, Services, Packages, Payments, Refunds, and Invoices.
- Currency conversion and multi-currency transactions are outside the scope of the initial release.
- Monetary values must use exact decimal representation.
- Floating-point data types (`FLOAT` and `DOUBLE`) must not be used for monetary attributes.
- Monetary calculations must preserve decimal precision and avoid binary floating-point arithmetic.
- Historical financial records must preserve their original monetary values.
- The base currency must not be changed after financial transactions have been recorded, unless an explicit migration strategy preserves the interpretation of historical records.
- Rounding rules must be explicit and consistently applied.
- Payment Management owns the authoritative financial position.
- Booking Management may retain agreed financial information but does not own the authoritative financial position.

### 10.2 Monetary Data Type

All monetary attributes across the platform use the MySQL `DECIMAL(15,2)` data type.

**Design notes:**

- `DECIMAL(15,2)` provides 15 total digits, including 2 fractional digits.
- The maximum positive value is `9,999,999,999,999.99`.
- Exact decimal representation is required for monetary values.
- Floating-point data types (`FLOAT` and `DOUBLE`) must not be used for monetary attributes.
- All monetary columns must use the same precision and scale.
- Application-level monetary calculations must preserve decimal precision.
- Currency-specific rounding and display rules are addressed separately.

### 10.3 Currency Representation

The platform uses a single base currency configured in the Business Profile.

The following rules apply:

- The base currency is stored in `business_profiles.base_currency_code`.
- The currency code uses the ISO 4217 three-letter format.
- All monetary values across the platform are expressed in the configured base currency.
- Individual monetary records do not store separate currency codes.
- Currency conversion and multi-currency transactions are outside the scope of the initial release.
- The configured base currency must not be changed after financial transactions have been recorded unless an explicit migration strategy preserves historical financial data.

### 10.4 Monetary Column Mapping

All monetary columns across the platform use the MySQL `DECIMAL(15,2)` data type.

The following table defines the complete mapping of monetary attributes.

| Bounded Context | Table | Column | Description | MySQL Data Type |
|---|---|---|---|---|
| Booking Management | `bookings` | `agreed_total` | Total amount agreed for the Booking | `DECIMAL(15,2)` |
| Booking Management | `booking_service_selections` | `agreed_price` | Agreed price of the selected Service | `DECIMAL(15,2)` |
| Booking Management | `booking_package_selections` | `agreed_price` | Agreed price of the selected Package | `DECIMAL(15,2)` |
| Payment Management | `payments` | `recorded_amount` | Amount received and recorded by the Photographer | `DECIMAL(15,2)` |
| Payment Management | `refunds` | `refund_amount` | Amount returned to the Client | `DECIMAL(15,2)` |
| Services & Packages | `services` | `current_price` | Current price of the Service | `DECIMAL(15,2)` |
| Services & Packages | `packages` | `current_price` | Current price of the Package | `DECIMAL(15,2)` |
| Invoice Management | `invoices` | `payment_amount` | Amount of the confirmed Payment associated with the Invoice | `DECIMAL(15,2)` |
| Invoice Management | `invoices` | `cumulative_paid_amount` | Net amount paid for the Booking when the Invoice was issued | `DECIMAL(15,2)` |
| Invoice Management | `invoices` | `remaining_balance` | Remaining Booking balance when the Invoice was issued | `DECIMAL(15,2)` |

**Design notes:**

- All listed columns use `DECIMAL(15,2) NOT NULL`.
- All monetary values are expressed in the platform's configured base currency.
- `agreed_total` represents the total amount agreed for the Booking and is independent of the current catalog prices.
- `agreed_price` preserves the agreed price of each Service or Package selection at the time of the agreement.
- `recorded_amount` represents an externally received payment recorded by the Photographer.
- `refund_amount` represents an amount successfully returned to the Client.
- `current_price` represents the current catalog price and does not modify historical Booking selections.
- Invoice monetary columns preserve the financial values applicable when the Invoice was issued.
- `cumulative_paid_amount` represents the cumulative net amount paid, taking confirmed Payments and processed Refunds into account.
- `remaining_balance` represents the remaining amount of the agreed Booking total at the time of Invoice issuance.
- Monetary values stored in historical records must not be recalculated from current catalog prices or subsequent financial transactions.

### 10.5 Monetary Precision and Rounding

The platform uses a consistent two-decimal monetary precision across all financial operations.

The following rules apply:

- All monetary values are stored with two fractional digits.
- Monetary calculations must use exact decimal arithmetic.
- Binary floating-point arithmetic must not be used for monetary calculations.
- Intermediate calculations must preserve their exact decimal results without unnecessary rounding.
- When a calculated monetary result contains more than two fractional digits, it must be rounded to two decimal places before persistence.
- The platform uses the Round Half Up rounding rule.
- Rounding must be applied consistently across Booking Management, Payment Management, and Invoice Management.
- Application-level calculations and persisted monetary results must produce consistent values.
- Historical monetary records must preserve their stored values and must not be recalculated because of subsequent financial transactions or changes to catalog prices.

### 10.6 Monetary Consistency Rules

The following rules ensure monetary consistency across the platform:

- All monetary values must use the platform's configured base currency.
- All monetary columns must use `DECIMAL(15,2)`.
- A Booking's agreed total is the authoritative agreed amount for that Booking within Booking Management.
- The Photographer may update the agreed total while the Booking remains active, subject to agreement with the Client.
- Confirmed Payments contribute to the Booking's financial position.
- Recorded but unconfirmed Payments must not contribute to the authoritative financial position.
- Processed Refunds reduce the net amount paid.
- The cumulative net amount paid is calculated as the sum of confirmed Payments minus processed Refunds.
- The remaining balance is calculated as the agreed Booking total minus the cumulative net amount paid.
- Payment Management owns the authoritative financial position and its calculations.
- Booking Management maintains only the financial information required for its Booking lifecycle decisions.
- Each Invoice preserves the applicable payment amount, cumulative net amount paid, and remaining balance at its issuance time.
- Historical Invoice monetary values must not change when subsequent Payments, Refunds, or Booking price adjustments occur.
- Cross-Bounded Context financial consistency must be maintained through explicit integration contracts and reliable event processing.

---

## 11. Physical Design Decisions

This section consolidates the key physical design decisions established throughout this document. These decisions provide a consistent reference for database implementation and must remain aligned with the approved Logical Data Model and domain architecture.

### 11.1 Physical Design Decision Register

| ID | Decision Area | Approved Decision |
|---|---|---|
| PD-01 | Database Platform | MySQL is the relational database platform for Version 1.0. |
| PD-02 | Database Organization | All Bounded Contexts share one MySQL database. |
| PD-03 | Data Ownership | Each Bounded Context retains ownership of its tables and data. |
| PD-04 | Table Organization | Tables are grouped logically by Bounded Context within the shared database. |
| PD-05 | Table Naming | Table names use plural `snake_case`. |
| PD-06 | Primary Keys | Entity tables use surrogate `BIGINT UNSIGNED AUTO_INCREMENT` primary keys. |
| PD-07 | Associative Tables | Associative tables use composite primary keys where appropriate. |
| PD-08 | Cross-Context References | Cross-context references use identifiers without direct database foreign keys. |
| PD-09 | Internal Referential Integrity | Foreign keys enforce relationships within the same Bounded Context. |
| PD-10 | Identifier Representation | Primary keys, foreign keys, and reference columns use compatible identifier data types. |
| PD-11 | Text Encoding | Textual data uses `utf8mb4` to support Arabic and English content. |
| PD-12 | Temporal Representation | Date and time attributes use `DATETIME(6)` and are stored in UTC. |
| PD-13 | Monetary Representation | Monetary attributes use the exact fixed-point representation defined in Section 10. |
| PD-14 | Currency Configuration | The platform uses one base currency configured through `business_profiles.base_currency_code`, stored as `CHAR(3)` using ISO 4217 currency codes. |
| PD-15 | Enumeration Representation | Enumeration attributes use `VARCHAR(50)` with explicitly defined permitted values. |
| PD-16 | Nullability | Column nullability reflects the mandatory and optional attributes defined by the Logical Data Model. |
| PD-17 | Default Values | No implicit database defaults are introduced for business attributes or lifecycle states. |
| PD-18 | Historical Data | Agreed Booking information and historical financial records are preserved independently of subsequent changes to source records. |
| PD-19 | Financial Authority | Payment Management owns the authoritative Financial Position; no separate Financial Position table is introduced. |
| PD-20 | Booking Financial Snapshot | Booking Financial Snapshot remains part of the Booking Aggregate and does not require a separate physical table. |
| PD-21 | Cross-Context Coordination | Cross-context consistency is maintained through application-level contracts and integration events rather than cross-context foreign keys or global database transactions. |

### 11.2 Implementation Boundaries

The physical database design establishes the following implementation boundaries:

- The shared database does not imply shared data ownership between Bounded Contexts.
- A Bounded Context must not directly modify another Bounded Context's data.
- Cross-context references must be validated through the appropriate application contracts and integration mechanisms.
- Historical Booking selections and agreed information must remain preserved even when the underlying Services or Packages change.
- Financial calculations must use the authoritative financial data owned by Payment Management.
- Invoice records preserve the financial values applicable at their issuance time.
- Changing the configured base currency after financial transactions have been recorded requires an explicit migration strategy that preserves historical financial records.
- Currency conversion and multi-currency support are outside the scope of Version 1.0.

### 11.3 Decision Consistency

All physical database implementation work must comply with the decisions documented in this section and their detailed definitions in Sections 1–10.

If a future requirement necessitates changing an approved physical design decision:

- The affected domain and architectural decisions must be reviewed.
- The relevant sections of this document must be updated.
- Related database design artifacts must remain consistent.
- The change must be documented through the project's Architecture Decision Records when it affects an architectural decision.

No implementation-specific change may silently alter the approved domain model or physical data structure.

---

