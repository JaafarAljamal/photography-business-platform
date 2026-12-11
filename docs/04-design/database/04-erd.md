
# Entity Relationship Diagram (ERD)

## 1. Purpose

This document defines the Entity Relationship Diagrams (ERDs) for the Photography Business Platform. The diagrams translate the approved Logical Data Model and Physical Data Model into a visual representation of database tables, keys, relationships, cardinalities, and Bounded Context ownership.

The ERDs must remain consistent with:

- `docs/04-design/database/01-conceptual-model.md`
- `docs/04-design/database/02-logical-model.md`
- `docs/04-design/database/03-physical-model.md`
- The approved domain and architectural decisions documented in `docs/02-analysis/` and `docs/03-architecture/`.

---

## 2. Scope

The ERD set covers the 19 physical tables owned by the platform's nine Bounded Contexts:

1. Booking Management
2. Payment Management
3. Client Management
4. Services & Packages
5. Invoice Management
6. Inquiry Management
7. Portfolio Management
8. Business Information
9. Notification Management

The diagrams describe the relational structure of the Version 1.0 MySQL database. They do not introduce new entities, tables, columns, or domain relationships.

---

## 3. Diagram Set

| No. | Diagram | Purpose |
|---:|---|---|
| 1 | System-wide ERD Overview | Shows Bounded Context ownership and cross-context references. |
| 2 | Booking Management ERD | Shows Booking Management tables, keys, and internal relationships. |
| 3 | Payment Management ERD | Shows Payment Management tables, keys, and internal relationships. |
| 4 | Client Management ERD | Shows Client Management tables and attributes. |
| 5 | Services & Packages ERD | Shows Services & Packages tables and internal relationships. |
| 6 | Invoice Management ERD | Shows Invoice Management tables and attributes. |
| 7 | Inquiry Management ERD | Shows Inquiry Management tables and attributes. |
| 8 | Portfolio Management ERD | Shows Portfolio Management tables and internal relationships. |
| 9 | Business Information ERD | Shows Business Information tables and attributes. |
| 10 | Notification Management ERD | Shows Notification Management tables and internal relationships. |
| 11 | Cross-Context References | Shows logical references between Bounded Contexts without representing them as database foreign keys. |

Each diagram is maintained as an editable Draw.io source file and an exported PNG image under `docs/04-design/database/erd/`.

---

## 4. Diagram Notation

### 4.1 Relationship Cardinality

Crow's Foot notation is used to represent relationship cardinality and optionality.

| Notation | Meaning |
|---|---|
| `||` | Exactly one |
| `o|` | Zero or one |
| `|{` | One or more |
| `o{` | Zero or more |

### 4.2 Relationship Types

- Solid lines represent enforced foreign-key relationships within the same Bounded Context.
- Dashed lines represent logical references across Bounded Context boundaries. They are not database foreign keys.
- Associative tables are shown as physical tables with their approved composite primary keys.
- Polymorphic references are shown explicitly and must not be interpreted as direct foreign-key relationships.

### 4.3 Table Representation

Detailed Bounded Context ERDs show the physical table name, primary key, foreign key columns, and other relevant columns as defined in `03-physical-model.md`.

The System-wide ERD Overview shows Bounded Contexts and their owned tables at a high level. It does not repeat column-level details.

---

## 5. System-wide ERD Overview

The System-wide ERD Overview presents the nine Bounded Contexts as separate ownership boundaries. It highlights the logical references that connect their data without implying shared ownership or cross-context database foreign keys.

The diagram is maintained in:

- Source: `erd/01-system-overview.drawio`
- Export: `erd/01-system-overview.png`

### 5.1 Bounded Context Ownership

| Bounded Context | Owned Tables |
|---|---|
| Booking Management | `bookings`, `photography_sessions`, `booking_service_selections`, `booking_package_selections`, `booking_package_service_snapshots` |
| Payment Management | `payments`, `refunds` |
| Client Management | `clients` |
| Services & Packages | `services`, `packages`, `package_services` |
| Invoice Management | `invoices` |
| Inquiry Management | `inquiries` |
| Portfolio Management | `portfolio_items`, `portfolio_categories`, `portfolio_item_categories` |
| Business Information | `business_profiles` |
| Notification Management | `notifications`, `notification_delivery_attempts` |

### 5.2 Cross-Context References

| Source Bounded Context | Target Bounded Context | Reference |
|---|---|---|
| Booking Management | Client Management | `bookings.client_id` |
| Booking Management | Services & Packages | `booking_service_selections.service_id`, `booking_package_selections.package_id`, `booking_package_service_snapshots.service_id` |
| Payment Management | Booking Management | `payments.booking_id` |
| Invoice Management | Booking Management | `invoices.booking_id` |
| Invoice Management | Payment Management | `invoices.payment_id` |
| Inquiry Management | Services & Packages | `inquiries.service_id` |
| Notification Management | Recipient's owning Bounded Context | `notifications.recipient_type`, `notifications.recipient_id` (polymorphic reference) |

Cross-context references are validated through the owning contexts' application contracts and integration mechanisms. They are not represented as foreign keys.

---

## 6. Detailed Bounded Context ERDs

Each detailed ERD must:

- Show every physical table owned by the relevant Bounded Context.
- Use the exact table and column names from `03-physical-model.md`.
- Mark primary keys (`PK`) and foreign keys (`FK`).
- Show composite primary keys in full.
- Show all internal foreign-key relationships with their approved cardinality and optionality.
- Exclude cross-context references from the internal foreign-key relationships. Such references are documented in the Cross-Context References diagram.
- Avoid introducing attributes or constraints that are not present in the approved physical model.

---

## 7. Cross-Context Reference Diagram

The Cross-Context References diagram provides a focused view of references between Bounded Contexts.

It must:

- Identify the source table and reference column.
- Identify the target Bounded Context and target concept/table.
- Use dashed connectors distinct from internal foreign-key connectors.
- Indicate polymorphic references explicitly.
- Avoid implying that cross-context references are enforced through database foreign keys.

---

## 8. Design Constraints

The ERDs must preserve the following approved design decisions:

- All nine Bounded Contexts share one MySQL database while retaining independent data ownership.
- Foreign keys are used only for relationships within the same Bounded Context.
- Cross-context references do not create direct database foreign keys.
- `package_services` implements the Package–Service many-to-many relationship.
- `portfolio_item_categories` implements the Portfolio Item–Portfolio Category many-to-many relationship.
- `BookingFinancialSnapshot` and `Financial Position` are not separate physical tables.
- `notifications.recipient_type` and `notifications.recipient_id` form a polymorphic reference.
- Historical booking selections and invoice financial values remain preserved as defined in the Physical Data Model.

---

## 9. Validation and Change Control

Before approving each ERD:

1. Verify that all tables and columns match the Physical Data Model.
2. Verify that every primary key and foreign key is represented correctly.
3. Verify relationship cardinality and optionality against the approved Logical Data Model and Physical Data Model.
4. Verify that cross-context references are not represented as foreign keys.
5. Verify that no additional entities, tables, columns, or relationships have been introduced.
6. Update the Draw.io source and PNG export together.

Any change to an approved relationship or physical table structure must first be reconciled with the Logical Data Model, Physical Data Model, and relevant domain decisions. ERD changes must not silently redefine the approved model.

---

