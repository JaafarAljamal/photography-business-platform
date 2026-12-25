# Database Indexes

## 1. Purpose and Scope

### 1.1 Purpose

This document defines the database indexing strategy for the Photography Business Platform using MySQL.

It identifies the indexes required to support expected query patterns, enforce uniqueness where appropriate, and maintain efficient data access across the platform's nine Bounded Contexts.

The indexing design aims to balance query performance, storage overhead, and write-operation costs while preserving the approved database structure and data ownership boundaries.

### 1.2 Scope

This document covers:

- Index design principles and selection criteria.
- Supported index types and their intended usage.
- Primary key and Foreign Key indexing considerations.
- Unique and composite index definitions.
- Query-driven index selection.
- Index definitions for all physical database tables.
- Index design decisions and trade-offs.

This document does not cover:

- Database constraints and integrity rules beyond their indexing implications.
- Database naming conventions.
- Laravel migrations or application-level index implementation.
- Runtime query optimization and production performance monitoring.
- Database migration execution procedures.

These concerns are addressed in their respective design and implementation documents.

### 1.3 Relationship to Other Database Design Documents

The Database Indexes document is derived from the approved database design artifacts and must remain consistent with them.

| Document | Relationship |
|---|---|
| Conceptual Data Model | Establishes the business data concepts and ownership boundaries that indexing must preserve. |
| Logical Data Model | Defines logical entities, relationships, and business-level uniqueness requirements. |
| Physical Data Model | Provides the authoritative physical tables, columns, data types, and key definitions used for index design. |
| Entity Relationship Diagrams | Illustrate table relationships, primary keys, and internal and cross-context references. |
| Database Constraints | Defines database-level integrity rules that may require supporting indexes. |

Index definitions must not introduce new business attributes, alter approved relationships, or violate Bounded Context ownership.

### 1.4 Database Platform

All index definitions target the approved MySQL database platform and its selected storage engine.

Index design must remain compatible with the physical database structure and the single-database Modular Monolith architecture.

---

## 2. Index Design Principles

### 2.1 Query-Driven Indexing

Indexes must be designed based on expected application query patterns rather than added indiscriminately to every column.

Index selection must consider:

- Columns frequently used in `WHERE` conditions.
- Columns used in `JOIN` operations.
- Columns used for sorting and grouping.
- Query patterns involving multiple columns.
- Expected data volume and access frequency.

Each index must serve an identifiable query or integrity requirement.

### 2.2 Primary Key Indexing

Every table must have a Primary Key that uniquely identifies each record.

MySQL automatically creates a unique index for each Primary Key. No additional index should duplicate the Primary Key index.

For tables with composite Primary Keys, the index must follow the approved column order defined in the Physical Data Model.

### 2.3 Foreign Key Indexing

Internal Foreign Key columns must be indexed to support relationship lookups, joins, and referential integrity operations.

When a suitable index already exists with the required Foreign Key column as its leading column, an additional redundant index must not be created.

Foreign Key indexes must remain consistent with the internal relationships defined in the Physical Data Model and ERDs.

### 2.4 Selectivity and Cardinality

Index selection must consider column selectivity and expected cardinality.

Columns with higher selectivity are generally better candidates for standalone indexes because they can narrow query results more effectively.

Low-cardinality columns should not receive standalone indexes without a demonstrated query-performance justification.

### 2.5 Composite Index Design

Composite indexes should be created when application queries commonly filter, sort, or join using multiple columns together.

Column order must reflect the expected query patterns.

The leftmost-prefix principle must be considered: a composite index can support queries that use its leading columns, but not necessarily queries that use only its later columns.

Composite indexes should not be created merely by combining frequently queried columns without evaluating their actual usage patterns.

### 2.6 Unique Indexing

Unique indexes must be used when the approved data model requires uniqueness at the database level.

They must reflect documented uniqueness requirements and must not introduce additional business rules that have not been approved.

A unique index may also support lookup queries using its indexed columns.

### 2.7 Avoiding Redundant Indexes

Indexes must be reviewed for overlap and redundancy.

The design should avoid:

- Duplicate indexes on the same column or column sequence.
- Standalone indexes already covered by the leading column of a suitable composite index.
- Indexes that provide no identifiable query or integrity benefit.
- Excessive indexing that unnecessarily increases storage usage and write-operation costs.

### 2.8 Cross-Context Indexing

Cross-context reference columns may be indexed to support lookups and queries initiated by their owning Bounded Context.

Such indexes do not create Foreign Key constraints or establish database-level relationships between Bounded Contexts.

Cross-context references must preserve the ownership and integrity boundaries defined in the Physical Data Model.

### 2.9 Index Maintenance Considerations

Every additional index introduces storage overhead and may increase the cost of `INSERT`, `UPDATE`, and `DELETE` operations.

Index design must balance read performance against write performance and storage requirements.

Index effectiveness must ultimately be evaluated using representative queries and MySQL execution plans.

---

## 3. Index Types

### 3.1 Primary Indexes

A Primary Key automatically creates a unique index that identifies each record in a table.

Primary indexes:

- Enforce uniqueness and non-nullability of Primary Key values.
- Support direct record lookups.
- Support relationships through referenced Primary Key columns.
- May consist of one column or multiple columns.

All tables must use the Primary Key definitions approved in the Physical Data Model.

### 3.2 Unique Indexes

Unique indexes prevent duplicate values in the indexed column or combination of columns.

They are used to enforce approved database-level uniqueness requirements.

A unique index may be defined on:

- A single column.
- Multiple columns as a composite unique index.

Unique indexes must only reflect explicitly approved uniqueness rules. Their definitions will be documented in the relevant table specifications.

### 3.3 Non-Unique Indexes

Non-unique indexes allow duplicate values and improve data retrieval for frequently queried columns.

They are primarily used to support:

- Filtering operations.
- Relationship lookups.
- Sorting operations.
- Queries involving frequently accessed reference columns.

A non-unique index may cover one column or multiple columns.

### 3.4 Composite Indexes

A composite index contains two or more columns in a defined order.

It is useful when queries frequently use the same combination of columns for filtering, sorting, or lookup operations.

The order of columns must reflect expected query patterns and the leftmost-prefix principle.

Composite indexes may be unique or non-unique, depending on the corresponding data integrity requirement.

### 3.5 Full-Text Indexes

MySQL supports Full-Text indexes for searching textual content.

They may be useful for application features that require searching words or phrases within text columns.

Full-Text indexes are not included in the initial indexing design because no approved requirement currently justifies their use.

They may be considered later if documented search requirements and representative query patterns demonstrate a need for them.

### 3.6 Index Algorithm

The initial indexing design uses MySQL's default B-tree index algorithm for Primary, Unique, Non-Unique, and Composite indexes.

No alternative index algorithm is introduced unless a specific requirement justifies it.

### 3.7 Index Types Not Included

The following index types are excluded from the initial design:

- Spatial indexes, because the current data model contains no spatial data or location-based geometric queries.
- Hash indexes, because they are not required by the current application query patterns.
- Full-Text indexes, until a documented search requirement justifies their introduction.

Any future addition must be supported by an explicit requirement and evaluated against the selected MySQL storage engine.

---

## 4. Index Design Strategy

### 4.1 General Strategy

Index design follows a query-driven approach based on the responsibilities of each Bounded Context and the expected application access patterns.

Indexes will be selected to support the platform's primary workflows while avoiding unnecessary duplication and write overhead.

The strategy prioritizes:

- Efficient retrieval of records by their identifiers and business relationships.
- Filtering records by relevant status and date attributes.
- Supporting frequently used administrative listing and lookup operations.
- Efficient access to records through internal and cross-context references.
- Enforcing approved uniqueness requirements.

### 4.2 Bounded Context-Based Indexing

Indexes must be designed according to the data ownership and query responsibilities of each Bounded Context.

Each Bounded Context is responsible for accessing and querying its own tables. Indexes must support these access patterns without introducing database-level dependencies between contexts.

The following indexing considerations apply:

| Bounded Context | Indexing Considerations |
|---|---|
| Booking Management | Support booking retrieval, booking status filtering, session scheduling, and access to selected services and packages. |
| Payment Management | Support payment retrieval by booking reference, payment status, payment dates, and refund relationships. |
| Client Management | Support client identification and retrieval using approved identity attributes. |
| Services & Packages | Support service and package retrieval, availability filtering, and package-service relationship lookups. |
| Invoice Management | Support invoice retrieval by payment reference, booking reference, and invoice status. |
| Inquiry Management | Support inquiry retrieval by status, submission date, and optional service reference. |
| Portfolio Management | Support portfolio item retrieval, publication filtering, and category-based browsing. |
| Business Information | Support efficient retrieval of the business profile record. |
| Notification Management | Support notification retrieval by recipient reference, delivery status, and processing state. |

These considerations guide index selection. Exact index definitions will be specified for each physical table in Section 5.

### 4.3 Filtering and Sorting Patterns

Indexes should support frequently used filtering and sorting combinations.

Particular attention must be given to administrative listing operations, where records may be filtered by status and displayed in chronological order.

Where a query combines filtering and sorting columns, a composite index should be evaluated instead of creating multiple independent indexes.

Index column order must reflect the actual query conditions and sorting requirements.

### 4.4 Relationship Lookup Patterns

Indexes must support lookups through internal Foreign Keys and approved cross-context reference columns.

For internal relationships, Foreign Key indexes must follow the principles defined in Section 2.3.

For cross-context references, indexes may improve lookup performance without introducing Foreign Key constraints or changing data ownership.

### 4.5 Uniqueness and Identity Lookup Patterns

Unique indexes must support database-level uniqueness requirements approved by the data model.

Identity lookup operations must use the complete set of attributes required by the corresponding business rule.

Where uniqueness depends on multiple columns, a composite unique index must be evaluated to enforce that requirement at the database level.

### 4.6 Pagination and Data Retrieval

Indexes should be evaluated for frequently accessed listing operations that use ordering and pagination.

Where queries retrieve records in a predictable order, suitable indexes should be considered to reduce unnecessary sorting and scanning.

Pagination requirements alone do not justify additional indexes; the actual filtering and ordering patterns must determine their design.

### 4.7 Cross-Context Query Boundaries

Indexing must not be used to bypass Bounded Context ownership.

A context may index its own cross-context reference columns to support local lookups, but it must not directly depend on another context's tables through database-level relationships.

Cross-context data access and synchronization must continue to follow the integration mechanisms defined by the system architecture.

### 4.8 Index Definition and Validation

Each proposed index must be documented with:

- Its owning Bounded Context and physical table.
- The indexed column or ordered column combination.
- Its index type.
- The query or integrity requirement it supports.
- Its justification and any relevant trade-offs.

Index definitions must be reviewed against the Physical Data Model and ERDs before approval.

Their effectiveness should be validated using representative SQL queries and MySQL execution plans during implementation and performance testing.

---

## 5. Index Definitions by Bounded Context

### 5.1 Index Definition Rules

The following rules govern the index definitions in this section:

- Every table's Primary Key automatically creates a unique index in MySQL. These indexes are not repeated in the secondary index definitions.
- Only indexes that support identifiable query or integrity requirements are included.
- Composite indexes must use the column order specified in their definitions.
- Unique indexes are identified separately from non-unique indexes.
- An existing index must not be duplicated when it already supports the required lookup through its leading columns.
- Cross-context reference columns may be indexed, but must not be implemented as database Foreign Keys.
- All indexes use the B-tree algorithm selected in Section 3.6 unless explicitly stated otherwise.
- Index names are provisional and will be aligned with the project's Database Naming Conventions document.

### 5.2 Booking Management

#### 5.2.1 `bookings`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique | (`client_id`) | Supports retrieving bookings associated with a Client through the cross-context reference. |
| Non-Unique Composite | (`booking_status`, `created_at`) | Supports filtering bookings by lifecycle status and ordering them chronologically. |

**Design notes:**

- The `client_id` index supports a cross-context lookup and does not create a Foreign Key.
- The composite index supports administrative booking lists filtered by status and ordered by creation time.
- No separate index is required for `booking_id` because it is already covered by the Primary Key index.

#### 5.2.2 `photography_sessions`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique Composite | (`booking_id`, `scheduled_start`) | Supports retrieving a booking's sessions in scheduled order and supports the internal Foreign Key lookup. |
| Non-Unique Composite | (`session_status`, `scheduled_start`) | Supports retrieving sessions by status and scheduled time. |

**Design notes:**

- The first index supports the internal relationship with `bookings` and common session retrieval by booking.
- The second index supports operational queries involving session status and scheduling.
- The `booking_id` leading column in the first index makes a separate standalone index on that column unnecessary.

#### 5.2.3 `booking_service_selections`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique | (`booking_id`) | Supports retrieving selected services for a booking and the internal Foreign Key lookup. |
| Non-Unique | (`service_id`) | Supports lookups through the cross-context Service reference. |

**Design notes:**

- Repeated selections of the same Service within a Booking are permitted; therefore, `service_id` must not have a unique index.
- The `service_id` index does not establish a database Foreign Key to Services & Packages.

#### 5.2.4 `booking_package_selections`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique | (`booking_id`) | Supports retrieving selected packages for a booking and the internal Foreign Key lookup. |
| Non-Unique | (`package_id`) | Supports lookups through the cross-context Package reference. |

**Design notes:**

- Repeated selections of the same Package within a Booking are permitted.
- Neither index introduces a uniqueness requirement on the referenced Package.

#### 5.2.5 `booking_package_service_snapshots`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique | (`booking_package_selection_id`) | Supports retrieving service snapshots belonging to a package selection and the internal Foreign Key lookup. |
| Non-Unique | (`service_id`) | Supports lookups through the cross-context Service reference. |

**Design notes:**

- The snapshot relationship is supported through `booking_package_selection_id`.
- Multiple snapshots may reference the same Service; therefore, `service_id` must not be unique.
- The cross-context Service reference must not have a database Foreign Key.

### 5.3 Payment Management

#### 5.3.1 `payments`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique Composite | (`booking_id`, `payment_status`) | Supports retrieving payments for a booking and filtering them by confirmation status. |
| Non-Unique Composite | (`payment_status`, `recorded_at`) | Supports administrative payment processing lists filtered by status and ordered by recording time. |

**Design notes:**

- `booking_id` is a cross-context reference to Booking Management.
- The first composite index supports retrieving confirmed payments for a particular booking when calculating its Financial Position.
- The second composite index supports processing recorded and unconfirmed payments.
- A separate index on `booking_id` is unnecessary because it is the leading column of the first composite index.
- Neither index creates a Foreign Key to Booking Management.

#### 5.3.2 `refunds`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique | (`payment_id`) | Supports retrieving refunds associated with a payment and the internal Foreign Key lookup. |

**Design notes:**

- A Payment may have multiple Refunds; therefore, `payment_id` must not be unique.
- The index supports refund aggregation and financial calculations within Payment Management.

### 5.4 Client Management

#### 5.4.1 `clients`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Unique Composite | (`email_address`, `phone_number`) | Enforces uniqueness of the normalized email address and phone number combination and supports Client identity matching. |

**Design notes:**

- Client identity matching requires both normalized attributes to match.
- The unique composite index enforces this combination at the database level.
- The index supports lookups using `email_address` alone or the complete combination.
- It does not provide an equivalent indexed lookup by `phone_number` alone because that column is not the leading column.
- No standalone unique indexes are introduced for either attribute because uniqueness is defined on their combination.

### 5.5 Services & Packages

#### 5.5.1 `services`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique Composite | (`status`, `name`) | Supports retrieving and ordering services according to their availability status and name. |

**Design notes:**

- `status` has limited cardinality and is not indexed independently.
- The composite index supports catalog queries that filter by status and sort by service name.
- Service names are not assumed to be unique.

#### 5.5.2 `packages`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique Composite | (`status`, `name`) | Supports retrieving and ordering packages according to their availability status and name. |

**Design notes:**

- `status` has limited cardinality and is not indexed independently.
- The composite index supports catalog queries that filter by status and sort by package name.
- Package names are not assumed to be unique.

#### 5.5.3 `package_services`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique | (`service_id`) | Supports retrieving packages associated with a particular Service and the corresponding internal Foreign Key lookup. |

**Design notes:**

- The composite Primary Key (`package_id`, `service_id`) already supports lookups by `package_id` and prevents duplicate Package-Service associations.
- The additional `service_id` index supports reverse lookups from Service to its associated Packages.
- No separate index is required for `package_id`.

### 5.6 Invoice Management

#### 5.6.1 `invoices`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Unique | (`invoice_number`) | Enforces uniqueness of the business invoice number. |
| Unique | (`payment_id`) | Enforces the rule that each Payment may be associated with at most one Invoice and supports invoice lookup by Payment. |
| Non-Unique Composite | (`booking_id`, `issued_at`) | Supports retrieving a booking's invoices in issuance order. |

**Design notes:**

- `invoice_number` is a business identifier and must be unique.
- `payment_id` is a cross-context reference to Payment Management. Its unique index does not create a Foreign Key.
- The unique index on `payment_id` enforces the approved one-to-zero-or-one Payment-to-Invoice association.
- `booking_id` is also a cross-context reference and must not have a database Foreign Key.
- A separate index on `booking_id` is unnecessary because it is the leading column of the composite index.

### 5.7 Inquiry Management

#### 5.7.1 `inquiries`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique Composite | (`inquiry_status`, `submitted_at`) | Supports filtering inquiries by status and ordering them by submission time. |
| Non-Unique | (`service_id`) | Supports lookups through the optional cross-context Service reference. |

**Design notes:**

- The status and submission-time index supports administrative inquiry handling.
- `service_id` is optional and may be NULL.
- Its index does not create a Foreign Key to Services & Packages.
- No uniqueness requirement is introduced for inquiry contact information.

### 5.8 Portfolio Management

#### 5.8.1 `portfolio_items`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique Composite | (`status`, `display_order`) | Supports retrieving portfolio items by publication status and their configured display order. |

**Design notes:**

- The index supports public retrieval of Published items in display order.
- It also supports administrative filtering by item status.
- No standalone index is introduced for the low-cardinality `status` column.

#### 5.8.2 `portfolio_categories`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique | (`display_order`) | Supports retrieving and ordering portfolio categories according to their configured display order. |

**Design notes:**

- The index supports category listing without requiring an additional lookup condition.
- No uniqueness requirement is introduced for `display_order`.

#### 5.8.3 `portfolio_item_categories`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique | (`category_id`, `portfolio_item_id`) | Supports retrieving portfolio items associated with a particular category and the corresponding internal Foreign Key lookup. |

**Design notes:**

- The composite Primary Key (`portfolio_item_id`, `category_id`) already supports lookups by `portfolio_item_id` and prevents duplicate associations.
- The additional reverse index supports category-based portfolio browsing.
- No separate index is required for `portfolio_item_id`.

### 5.9 Business Information

#### 5.9.1 `business_profiles`

No secondary indexes are proposed for this table.

**Design notes:**

- The Primary Key index is sufficient for retrieving the business profile record.
- The current data model does not establish additional query or uniqueness requirements that justify secondary indexes.
- Additional indexes may be considered if future requirements introduce specific lookup patterns.

### 5.10 Notification Management

#### 5.10.1 `notifications`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique Composite | (`recipient_type`, `recipient_id`, `created_at`) | Supports retrieving notifications for a specific recipient in chronological order. |

**Design notes:**

- `recipient_type` and `recipient_id` together identify the polymorphic recipient reference.
- The index supports recipient-specific notification history.
- The index does not create a Foreign Key because the recipient may belong to different Bounded Contexts.
- No restriction is introduced that limits recipients to Client records.

#### 5.10.2 `notification_delivery_attempts`

| Index Type | Columns (Order) | Purpose |
|---|---|---|
| Non-Unique Composite | (`notification_id`, `attempted_at`) | Supports retrieving delivery attempts for a notification in chronological order and the internal Foreign Key lookup. |
| Non-Unique Composite | (`attempt_status`, `attempted_at`) | Supports retrieving delivery attempts by processing status and attempt time. |

**Design notes:**

- The first index supports notification delivery history and internal relationship lookups.
- The second index supports processing and reviewing pending or failed delivery attempts.
- A separate index on `notification_id` is unnecessary because it is the leading column of the first composite index.

### 5.11 Index Coverage Summary

The proposed secondary index definitions cover all 19 physical tables across the nine Bounded Contexts.

The following rules apply:

- Every table retains its automatically created Primary Key index.
- Additional indexes are introduced only where they support an identified query or integrity requirement.
- Unique indexes enforce only the approved uniqueness requirements.
- Composite indexes are ordered according to their intended query patterns.
- Internal Foreign Key columns are covered by suitable indexes.
- Cross-context references are indexed where lookup requirements justify it, without introducing database Foreign Keys.
- Tables without an identified secondary indexing requirement retain only their Primary Key indexes.

The final index inventory, composite index considerations, unique index requirements, and cross-context indexing rules are consolidated in the following sections.

---

## 6. Composite Index Design

### 6.1 Purpose

Composite indexes are used when application queries frequently access records through a combination of columns.

Their design must reflect actual filtering, sorting, and lookup patterns while considering column order, selectivity, and index coverage.

The composite indexes defined in Section 5 are consolidated and justified below.

### 6.2 Composite Index Inventory

| Bounded Context | Table | Indexed Columns (Order) | Index Type | Purpose |
|---|---|---|---|---|
| Booking Management | `bookings` | (`booking_status`, `created_at`) | Non-Unique | Filter bookings by status and retrieve them chronologically. |
| Booking Management | `photography_sessions` | (`booking_id`, `scheduled_start`) | Non-Unique | Retrieve sessions belonging to a booking in scheduled order. |
| Booking Management | `photography_sessions` | (`session_status`, `scheduled_start`) | Non-Unique | Retrieve sessions by status and scheduled time. |
| Payment Management | `payments` | (`booking_id`, `payment_status`) | Non-Unique | Retrieve payments for a booking and filter them by status. |
| Payment Management | `payments` | (`payment_status`, `recorded_at`) | Non-Unique | Retrieve payment records by processing status and recording time. |
| Client Management | `clients` | (`email_address`, `phone_number`) | Unique | Enforce the approved combined Client identity uniqueness rule. |
| Services & Packages | `services` | (`status`, `name`) | Non-Unique | Retrieve services by availability status and name. |
| Services & Packages | `packages` | (`status`, `name`) | Non-Unique | Retrieve packages by availability status and name. |
| Invoice Management | `invoices` | (`booking_id`, `issued_at`) | Non-Unique | Retrieve invoices associated with a booking in issuance order. |
| Inquiry Management | `inquiries` | (`inquiry_status`, `submitted_at`) | Non-Unique | Retrieve inquiries by processing status and submission time. |
| Portfolio Management | `portfolio_items` | (`status`, `display_order`) | Non-Unique | Retrieve portfolio items by publication status and display order. |
| Notification Management | `notifications` | (`recipient_type`, `recipient_id`, `created_at`) | Non-Unique | Retrieve notifications for a specific polymorphic recipient in chronological order. |
| Notification Management | `notification_delivery_attempts` | (`notification_id`, `attempted_at`) | Non-Unique | Retrieve delivery attempts for a notification in chronological order. |
| Notification Management | `notification_delivery_attempts` | (`attempt_status`, `attempted_at`) | Non-Unique | Retrieve delivery attempts by processing status and attempt time. |

### 6.3 Column Ordering Principles

The order of columns in a composite index determines which query patterns the index can support efficiently.

The following principles apply:

- Columns used in equality conditions should generally precede columns used for range conditions or sorting.
- The most useful leading column must reflect the expected query patterns.
- Columns used only after a non-leading column cannot generally benefit from the composite index independently.
- Index ordering must be evaluated against the actual SQL query conditions and ordering requirements.
- Column order must not be changed without reviewing the queries and index coverage that depend on it.

### 6.4 Leftmost-Prefix Principle

MySQL can use a composite index to support queries that reference its leftmost columns in their defined order.

For example, an index on:

`(booking_status, created_at)`

can support queries that filter by `booking_status`, or by both `booking_status` and `created_at`.

It does not generally provide the same index access benefit for queries filtering only by `created_at`.

This principle must be considered when deciding whether an additional standalone index is necessary.

### 6.5 Composite Indexes and Foreign Key Coverage

A composite index may also support an internal Foreign Key lookup when the Foreign Key column is its leading column.

Examples include:

- `photography_sessions (booking_id, scheduled_start)`
- `payments (booking_id, payment_status)`
- `notification_delivery_attempts (notification_id, attempted_at)`

In these cases, a separate standalone index on the leading Foreign Key column is not required.

### 6.6 Composite Indexes and Uniqueness

A composite unique index enforces uniqueness of the complete indexed column combination.

For `clients`, the unique index on `(email_address, phone_number)` ensures that the same normalized email and phone combination cannot be stored more than once.

It does not require either column to be individually unique.

### 6.7 Avoiding Unnecessary Composite Indexes

Composite indexes must not be introduced solely because multiple columns frequently appear in the same table.

Before adding one, the design must establish:

- The expected query pattern it supports.
- The importance and frequency of that query.
- The appropriate column order.
- Whether an existing index already provides sufficient coverage.
- The additional storage and write-operation costs.

### 6.8 Validation Requirements

Composite index effectiveness must be evaluated using representative application queries and MySQL execution plans.

Validation should confirm:

- Whether the intended index is selected by the query optimizer.
- Whether filtering and sorting operations benefit from the index.
- Whether an additional index is genuinely necessary.
- Whether the index introduces avoidable write or storage overhead.

Any change to an approved composite index must be reviewed against Sections 5, 7, and 8 to preserve consistency across the index definitions.

---

## 7. Unique Indexes

### 7.1 Purpose

Unique indexes enforce uniqueness rules at the database level and prevent duplicate values or combinations from being stored.

They complement application-level validation but do not replace it.

Only uniqueness requirements explicitly established by the physical data model and approved business rules are enforced through unique indexes.

### 7.2 Unique Index Definitions

| Bounded Context | Table | Unique Columns | Purpose |
|---|---|---|---|
| Client Management | `clients` | (`email_address`, `phone_number`) | Prevent duplicate Client identity combinations. |
| Invoice Management | `invoices` | (`invoice_number`) | Ensure every invoice has a unique business number. |
| Invoice Management | `invoices` | (`payment_id`) | Enforce one invoice per confirmed payment. |

### 7.3 Client Identity Uniqueness

The unique composite index on `clients (email_address, phone_number)` enforces uniqueness of the combined identity values.

The identity matching rule requires both normalized email and normalized phone number to match before an existing Client can be reused.

Therefore:

- Both values must be normalized consistently before persistence.
- The database enforces uniqueness of the stored combination.
- Email address alone is not required to be unique.
- Phone number alone is not required to be unique.
- Application-level identity matching must follow the same normalization rules.

### 7.4 Invoice Number Uniqueness

The unique index on `invoices (invoice_number)` ensures that no two invoices share the same invoice number.

Invoice number generation must produce unique values and handle potential conflicts safely.

The database remains the final enforcement point for this uniqueness requirement.

### 7.5 One Invoice per Payment

The unique index on `invoices (payment_id)` enforces the rule that each confirmed payment can have no more than one associated invoice.

This supports idempotent invoice generation when the same `PaymentConfirmed` event is received more than once.

The unique index does not create a Foreign Key relationship because `payment_id` references an entity owned by another Bounded Context.

### 7.6 Unique Indexes and NULL Values

MySQL unique indexes permit multiple `NULL` values in indexed columns.

Accordingly:

- Columns participating in mandatory uniqueness rules must be defined as `NOT NULL` in the physical model.
- Nullable unique columns require explicit review of their intended business semantics.
- The uniqueness behavior of nullable columns must not be mistaken for a guarantee that only one record can contain `NULL`.

### 7.7 Avoiding Redundant Unique Indexes

Before introducing a unique index, verify that:

- The uniqueness rule is explicitly required.
- The indexed columns and their order match the intended rule.
- An existing Primary Key or Unique Index does not already enforce the same uniqueness.
- The index does not impose a stricter rule than the approved business requirements.

No additional unique indexes are introduced beyond those listed in Section 7.2.

### 7.8 Validation Requirements

Unique index definitions must be validated against:

- The approved physical data model.
- The Client identity matching and normalization rules.
- The invoice numbering strategy.
- The one-invoice-per-payment rule.
- Application behavior when a uniqueness conflict occurs.

Any change to a unique index must be reviewed against Sections 5, 6, 8, and 10 to preserve consistency across the database design.

---

## 8. Foreign Key Indexes

### 8.1 Purpose

Foreign Key indexes improve the performance of relationship lookups and operations involving internally related records.

This section defines the indexing requirements for Foreign Key columns within the same Bounded Context.

Cross-context references are addressed separately in Section 9 and must not be treated as Foreign Keys.

### 8.2 Foreign Key Indexing Rules

The following rules apply:

- Every internal Foreign Key relationship must have an appropriate supporting index.
- An existing Primary Key or secondary index may satisfy the indexing requirement if the Foreign Key column is the leading column.
- A separate standalone index must not be created when an existing index already provides sufficient coverage.
- Composite indexes may support both application queries and Foreign Key lookups.
- Foreign Key indexes do not replace the Foreign Key constraints defined in the database design.

### 8.3 Foreign Key Index Coverage

The following table identifies the internal Foreign Key columns and their supporting indexes.

| Bounded Context | Table | Foreign Key Column | Supporting Index |
|---|---|---|---|
| Booking Management | `photography_sessions` | `booking_id` | (`booking_id`, `scheduled_start`) |
| Booking Management | `booking_service_selections` | `booking_id` | (`booking_id`) |
| Booking Management | `booking_package_selections` | `booking_id` | (`booking_id`) |
| Booking Management | `booking_package_service_snapshots` | `booking_package_selection_id` | (`booking_package_selection_id`) |
| Payment Management | `refunds` | `payment_id` | (`payment_id`) |
| Services & Packages | `package_services` | `service_id` | (`service_id`) |
| Services & Packages | `package_services` | `package_id` | Composite Primary Key (`package_id`, `service_id`) |
| Portfolio Management | `portfolio_item_categories` | `portfolio_item_id` | Composite Primary Key (`portfolio_item_id`, `category_id`) |
| Portfolio Management | `portfolio_item_categories` | `category_id` | (`category_id, portfolio_item_id`) |
| Notification Management | `notification_delivery_attempts` | `notification_id` | (`notification_id`, `attempted_at`) |

### 8.4 Composite Index Coverage

A composite index satisfies the indexing requirement for an internal Foreign Key when that column is its leading column.

The following composite indexes provide Foreign Key coverage:

- `photography_sessions (booking_id, scheduled_start)` covers `booking_id`.
- `notification_delivery_attempts (notification_id, attempted_at)` covers `notification_id`.
- `portfolio_item_categories (category_id, portfolio_item_id)` covers `category_id`.

The following composite Primary Keys provide coverage for their respective leading Foreign Key columns:

- `package_services (package_id, service_id)` covers `package_id`.
- `portfolio_item_categories (portfolio_item_id, category_id)` covers `portfolio_item_id`.

The additional index on `package_services (service_id)` provides coverage for the reverse lookup using `service_id`.

No additional standalone indexes are required for these Foreign Key columns.

### 8.5 Foreign Key Indexes and Referential Integrity

Indexes improve the performance of Foreign Key lookups, but they do not enforce referential integrity by themselves.

Referential integrity is enforced through the Foreign Key constraints defined in the physical database design.

The approved deletion and update behavior for internal relationships remains:

- `ON DELETE RESTRICT`
- `ON UPDATE RESTRICT`

Index definitions must remain consistent with the Foreign Key relationships documented in the physical data model and ERD.

### 8.6 Avoiding Redundant Indexes

Before adding a Foreign Key index, verify that:

- The Foreign Key column is not already covered by a suitable Primary Key or secondary index.
- The column is the leading column of the supporting composite index.
- The existing index supports the required relationship lookup.
- No duplicate standalone index is introduced unnecessarily.

### 8.7 Validation Requirements

Foreign Key index coverage must be reviewed against:

- Internal relationships in the approved ERD.
- Foreign Key definitions in the physical data model.
- Composite index definitions in Section 5.
- MySQL Foreign Key indexing requirements.
- Representative relationship lookup and deletion operations.

Any change to Foreign Key index coverage must be reviewed against Sections 5, 6, 9, and 10 to preserve consistency across the database design.

---

## 9. Cross-Context Reference Indexing

### 9.1 Purpose

Cross-context reference indexes improve the performance of queries that access records through identifiers owned by other Bounded Contexts.

These references represent logical relationships between independently owned data.

They must not be implemented as database Foreign Keys.

### 9.2 Cross-Context Indexing Rules

The following rules apply:

- Cross-context reference columns must not have Foreign Key constraints.
- A reference column should be indexed when application queries or administrative operations require efficient lookup through that reference.
- Index selection must reflect the expected query patterns of the owning Bounded Context.
- A suitable existing index may provide coverage when the reference column is its leading column.
- Indexing a cross-context reference does not transfer ownership of the referenced data.
- Referential consistency across Bounded Contexts is maintained through application-level rules and integration mechanisms.

### 9.3 Cross-Context Reference Index Coverage

The following table identifies cross-context references and their supporting indexes.

| Owning Bounded Context | Table | Reference Column | Referenced Bounded Context | Supporting Index |
|---|---|---|---|---|
| Booking Management | `bookings` | `client_id` | Client Management | (`client_id`) |
| Booking Management | `booking_service_selections` | `service_id` | Services & Packages | (`service_id`) |
| Booking Management | `booking_package_selections` | `package_id` | Services & Packages | (`package_id`) |
| Booking Management | `booking_package_service_snapshots` | `service_id` | Services & Packages | (`service_id`) |
| Payment Management | `payments` | `booking_id` | Booking Management | (`booking_id`, `payment_status`) |
| Invoice Management | `invoices` | `booking_id` | Booking Management | (`booking_id`, `issued_at`) |
| Invoice Management | `invoices` | `payment_id` | Payment Management | Unique (`payment_id`) |
| Inquiry Management | `inquiries` | `service_id` | Services & Packages | (`service_id`) |

### 9.4 References Without Additional Indexes

Not every cross-context reference requires a dedicated index.

The following references are not assigned additional indexes in the current design:

- `notifications.recipient_type` and `notifications.recipient_id`: covered by the composite index (`recipient_type`, `recipient_id`, `created_at`).
- Other polymorphic or optional references without an established query requirement: no additional index is introduced unless justified by an identified access pattern.

### 9.5 Polymorphic References

The `notifications` table uses a polymorphic recipient reference consisting of:

- `recipient_type`
- `recipient_id`

The composite index:

`(recipient_type, recipient_id, created_at)`

supports retrieving notifications for a specific recipient in chronological order.

Because the recipient may belong to different Bounded Contexts, this relationship cannot be enforced through a conventional Foreign Key constraint.

### 9.6 Cross-Context Ownership and Integrity

Cross-context indexes do not establish database-level referential integrity.

Each Bounded Context remains responsible for its own data and business rules.

The application must handle:

- Validation of referenced identifiers when required by a business operation.
- References to records that may have been deactivated or are no longer available.
- Consistency between contexts through defined integration events and application workflows.
- Duplicate or repeated event processing without creating inconsistent data.

Cross-context references must not introduce direct database dependencies that compromise Bounded Context ownership.

### 9.7 Avoiding Redundant Cross-Context Indexes

Before adding a cross-context reference index, verify that:

- An identified query or access pattern requires it.
- The reference column is covered by an existing suitable index.
- The index does not duplicate an existing Primary Key or secondary index.
- The index supports the owning context's responsibilities.
- The expected performance benefit justifies its storage and write costs.

### 9.8 Validation Requirements

Cross-context reference indexes must be reviewed against:

- Cross-context references documented in the physical data model.
- Logical relationships shown in the Cross-Context References ERD.
- Index definitions in Section 5.
- Composite and unique index coverage in Sections 6 and 7.
- Application-level integration and consistency rules.

Any change must preserve the separation of data ownership and must not introduce cross-context Foreign Key constraints.

---

## 10. Index Design Decisions

### 10.1 Purpose

This section records the key decisions governing the database indexing strategy.

These decisions establish a consistent basis for implementing, reviewing, and evolving indexes while preserving the approved physical data model and Bounded Context boundaries.

### 10.2 Indexing Approach

The database uses a query-driven indexing strategy.

Indexes are defined according to:

- Expected application query patterns.
- Filtering and sorting requirements.
- Internal relationship lookups.
- Cross-context reference lookups.
- Business uniqueness requirements.

Indexes must not be introduced without an identified query or integrity requirement.

### 10.3 Primary Key Indexes

Every table uses its approved Primary Key definition.

MySQL automatically creates a unique index for each Primary Key.

No additional index is defined for a Primary Key unless a separate access pattern justifies a different index structure.

Composite Primary Keys also provide index coverage for queries using their leading columns.

### 10.4 Secondary and Composite Indexes

Secondary indexes are limited to the definitions documented in Section 5.

Composite indexes are preferred when a combination of columns supports an identified query pattern.

Their column order must reflect the expected filtering and sorting conditions and follow the leftmost-prefix principle.

Standalone indexes must not duplicate coverage already provided by an existing Primary Key or suitable secondary index.

### 10.5 Unique Indexes

Unique indexes are restricted to the approved business uniqueness requirements:

- `clients (email_address, phone_number)`
- `invoices (invoice_number)`
- `invoices (payment_id)`

These indexes enforce uniqueness at the database level without introducing additional uniqueness rules beyond the approved business requirements.

### 10.6 Foreign Key Indexes

Every internal Foreign Key relationship must have suitable index coverage.

An existing composite index or composite Primary Key may satisfy this requirement when the Foreign Key column is the leading column.

Separate standalone indexes must not be created when equivalent coverage already exists.

### 10.7 Cross-Context Reference Indexes

Cross-context reference columns may be indexed when required by application query patterns.

Such indexes:

- Do not create Foreign Key constraints.
- Do not transfer data ownership between Bounded Contexts.
- Do not establish database-level referential integrity.
- Must remain consistent with the approved cross-context integration design.

### 10.8 Excluded Index Types

The initial database design uses B-tree indexes for Primary Keys, Unique Indexes, Non-Unique Indexes, and Composite Indexes.

The following index types are excluded from the initial implementation:

- Full-text indexes.
- Spatial indexes.
- Hash indexes.

They may be reconsidered only when a concrete requirement justifies their introduction.

### 10.9 Performance and Maintenance Trade-offs

Index design must balance query performance against database storage and write-operation costs.

Every additional index can increase the cost of:

- INSERT operations.
- UPDATE operations affecting indexed columns.
- DELETE operations.
- Database storage and index maintenance.

The design therefore prioritizes useful, non-redundant indexes over maximizing the number of indexed columns.

### 10.10 Consistency with Database Design

All index definitions must remain consistent with:

- The approved physical data model.
- The Entity Relationship Diagrams.
- Bounded Context ownership.
- Internal Foreign Key relationships.
- Cross-context reference rules.
- Approved business uniqueness requirements.

Any change to a table, column, relationship, or query requirement must trigger a review of the affected indexes.

### 10.11 Implementation Boundary

This document defines the logical and physical indexing design for the initial database implementation.

It does not define:

- Laravel migration implementation.
- Runtime query optimization.
- Production index monitoring.
- Database-specific deployment procedures.
- Future indexing changes without supporting query evidence.

These concerns will be addressed during implementation, testing, and operational optimization.

---

## 11. Index Review and Validation

### 11.1 Purpose

This section defines the review and validation criteria for the approved database indexing design.

Its purpose is to ensure that indexes support the expected application queries, preserve database integrity requirements, and avoid unnecessary duplication or maintenance overhead.

### 11.2 Design Review Checklist

Before approving an index definition, verify that:

- The index supports an identified application query or uniqueness requirement.
- The indexed table and columns exist in the approved physical data model.
- The index belongs to the correct Bounded Context.
- The column order reflects the expected query conditions.
- Existing Primary Keys and secondary indexes do not already provide sufficient coverage.
- Internal Foreign Key relationships have appropriate index coverage.
- Cross-context references do not introduce Foreign Key constraints.
- Unique indexes enforce only approved business rules.
- The expected performance benefit justifies the storage and write-operation costs.

### 11.3 Query-Based Validation

During implementation and testing, representative application queries must be evaluated against the approved index definitions.

Validation should cover:

- Booking retrieval by Client and booking status.
- Photography session retrieval by Booking, status, and scheduled time.
- Payment retrieval by Booking and payment status.
- Client identity lookup using normalized email and phone values.
- Service and package catalogue retrieval.
- Invoice retrieval by Booking and Payment.
- Inquiry retrieval by status and submission time.
- Portfolio retrieval by publication status and display order.
- Notification retrieval by recipient and creation time.
- Notification delivery attempt retrieval by notification and processing status.

### 11.4 MySQL Execution Plan Review

MySQL execution plans must be inspected for representative queries using `EXPLAIN`.

The review should evaluate:

- Whether the intended index is considered by the query optimizer.
- Whether index access reduces unnecessary row scanning.
- Whether filtering and sorting operations use the expected index.
- Whether the query examines an excessive number of rows.
- Whether a full table scan is justified for the query's expected result size.

Index selection by the optimizer is not, by itself, proof of efficient query execution.

### 11.5 Uniqueness and Integrity Validation

Unique indexes and internal Foreign Key index coverage must be validated against their intended rules.

Validation must confirm that:

- Duplicate Client identity combinations are rejected.
- Duplicate invoice numbers are rejected.
- More than one invoice cannot reference the same Payment.
- Internal Foreign Key relationships have suitable supporting indexes.
- Cross-context references remain free of database Foreign Key constraints.

### 11.6 Redundancy and Coverage Review

The complete index inventory must be reviewed to identify:

- Duplicate indexes.
- Composite indexes that make standalone indexes unnecessary.
- Indexes that are not supported by an identified query or integrity requirement.
- Missing index coverage for approved access patterns.
- Indexes whose column order does not match their intended query patterns.

Any proposed change must be evaluated against its impact on existing query patterns and index coverage.

### 11.7 Change Management

Changes to the approved indexing design must be documented and reviewed before implementation.

A proposed change must identify:

- The affected Bounded Context and table.
- The index definition being added, modified, or removed.
- The query or integrity requirement motivating the change.
- Existing index coverage and potential redundancy.
- Expected read, write, and storage implications.
- Required updates to related database documentation and diagrams, where applicable.

Changes must remain consistent with the physical data model, ERD, and database constraints.

### 11.8 Acceptance Criteria

The indexing design is considered complete when:

- All 19 physical tables have been reviewed for index requirements.
- All approved index definitions are documented in Section 5.
- Composite index definitions and column ordering are documented.
- All approved uniqueness requirements have corresponding unique indexes.
- All internal Foreign Key relationships have suitable index coverage.
- Required cross-context references have appropriate index coverage without Foreign Key constraints.
- No unnecessary duplicate indexes remain in the approved design.
- The indexing strategy is consistent with the physical data model and ERD.

### 11.9 Implementation and Operational Follow-up

The approved index definitions will be implemented during the database implementation phase.

Representative queries and execution plans will be validated during application testing.

Production performance monitoring and future index optimization remain operational responsibilities and are outside the scope of this document.

---
