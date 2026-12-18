# TableTurn – Initial Design Document

**Client:** Kettle & Crumb Cafes LLP  
**Project:** TableTurn  
**Version:** 1.0  
**Date:** 14 December 2026  
**Updated:** 18 December 2026  
**Status:** Awaiting Client Approval

## 1. Purpose

This document describes the proposed design for the first development slice of TableTurn. It covers company management, outlet management and staff login.

The objective is to establish the basic company structure and secure user access before expanding the system.

## 2. Scope of the First Slice

### 2.1 Company Management

- Create and maintain company records.
- Store basic company information.
- Associate outlets with their respective companies.
- Ensure that company data is separated from other companies.

### 2.2 Outlet Management

- Create and maintain outlets under a company.
- Store outlet details such as outlet name, address and contact information.
- Ensure that every outlet belongs to the correct company.
- Restrict outlet access to authorised users.

### 2.3 Staff Login

- Provide a login interface for staff.
- Authenticate users using approved login credentials.
- Identify the company and outlet access associated with each user.
- Restrict unauthorised access.
- Provide a logout option.

## 3. Proposed Technical Approach

The proposed technology stack is:

- Frontend: React 18 with TypeScript
- Backend: Node.js 22
- Database: PostgreSQL
- ORM: Prisma
- Supporting infrastructure: Redis and Docker, where required by the approved design.

Authentication and session-management details will be finalised after client confirmation.

## 4. Basic Data Relationships

- One company can have multiple outlets.
- Each outlet belongs to one company.
- Staff accounts are associated with a company and their authorised outlet access.
- Users must not access information belonging to companies or outlets for which they are not authorised.

## 5. Security Considerations

- Passwords must be securely hashed.
- Authentication and access permissions must be validated on the server.
- Company and outlet boundaries must be enforced by the backend.
- Unauthorised requests must be rejected.

## 6. Proposed Data Model

The system will use PostgreSQL with Prisma.

The main entities will be:

1. Company – company ID, name and status.
2. Outlet – outlet ID, company ID, name, address and status.
3. User – user ID, name, email, password hash and status.
4. UserOutletAccess – user ID, outlet ID and role.
5. MenuItem – item ID, code, name, category, preparation station, seasonal flag, seasonal active-until date and status (active/inactive).
6. OutletItem – item ID, outlet ID, price and availability.
7. ChoiceGroup – choice group ID, group name (e.g., Milk Options, Shots, Syrup, Sweetness, Temperature, Add-on) and status.
8. ChoiceOption – option ID, choice group ID, option name (e.g., Oat Milk, Almond Milk), additional price and status.
9. ItemChoiceGroup – join entity connecting MenuItem (item ID) and ChoiceGroup (choice group ID), allowing one ChoiceGroup to be reused across many MenuItem records.
10. OutletChoiceAvailability – outlet ID, choice option ID, day of week (e.g., Monday), optional specific date and availability status (isAvailable), allowing specific choices to be switched off per cafe and day.
11. MenuImportJob – import ID, status and processing details.
12. MenuImportRow – source row, processing result and error or correction details.

Relationships:
- One company can have multiple outlets.
- Each outlet belongs to one company.
- Staff access is linked to an outlet through UserOutletAccess.
- Menu items can have outlet-specific prices and availability through OutletItem.
- Choice groups are defined once in ChoiceGroup (with their options in ChoiceOption) and linked to multiple menu items through ItemChoiceGroup.
- One ChoiceGroup can be linked to many MenuItem records, and one MenuItem can link to multiple ChoiceGroup records.
- Choice availability can be overridden per outlet and day of week through OutletChoiceAvailability.

All company-specific records will be isolated. Inactive records will be retained rather than permanently deleted.

The five first-slice design assumptions remain pending client approval.

### 6.1 Reusable Choice Groups (`MenuItem` ↔ `ItemChoiceGroup` ↔ `ChoiceGroup`)

To eliminate duplicate option lists per item, choice groups are created once and shared across multiple menu items:

- **`ChoiceGroup`** stores each reusable group once (for example, `Milk Options`, `Shots`, `Syrup`).
- **`ChoiceOption`** belongs to one `ChoiceGroup` (for example, `Oat Milk`, `Almond Milk`, `Soy Milk`, `Lactose-Free`, `Skimmed` under `Milk Options`).
- **`ItemChoiceGroup`** acts as the linking (many-to-many join) table between `MenuItem` and `ChoiceGroup`:
  - `MenuItem (1) ────< ItemChoiceGroup >──── (1) ChoiceGroup (1) ────< ChoiceOption`
  - One `ChoiceGroup` (such as `Milk Options`) can be linked via multiple `ItemChoiceGroup` rows to many menu items (such as `Cafe Latte`, `Cappuccino`, `Iced Latte`, and `Flat White`).
  - One `MenuItem` can link to multiple `ChoiceGroup` records (such as `Milk Options`, `Shots`, and `Syrup`) via `ItemChoiceGroup`.
- Selection limits (required vs optional, minimum/maximum picks, and defaults) and item-specific vs group-level option pricing remain **Pending Client Confirmation**.

### 6.2 Cafe-Specific and Day-Specific Choice Availability (`OutletChoiceAvailability`)

Choices must support being switched off for a specific cafe and day of the week without disabling the option for other cafes or other days:

- **`OutletChoiceAvailability`** stores overrides keyed by `outletId`, `choiceOptionId`, and `dayOfWeek` (plus an `isAvailable` boolean flag and optional effective date/reason):
  - `Outlet (1) ────< OutletChoiceAvailability >──── (1) ChoiceOption`
- **Example (Aundh on Mondays):**
  - Record 1: `outlet = Aundh`, `choiceOption = Almond Milk`, `dayOfWeek = Monday`, `isAvailable = false`
  - Record 2: `outlet = Aundh`, `choiceOption = Oat Milk`, `dayOfWeek = Monday`, `isAvailable = false`
- When resolving the live menu for an outlet on a given day (`GET /api/v1/outlets/{id}/menu`), any `ChoiceOption` with `isAvailable = false` for that outlet and day is hidden/blocked for both counter and table-QR orders at that outlet, while remaining available at all other cafes and on other days.
- Ad-hoc mid-day stockouts (such as oat milk running out on a weekend at Koregaon Park) and manual restock reset rules remain **Pending Client Confirmation**.

### 6.3 Seasonal Items Representation

- `MenuItem` tracks seasonal visibility using `isSeasonal`, `status` (`active` / `inactive`), and `activeUntil` (and optional `activeFrom`).
- **Confirmed seasonal rule:** Only **Gingerbread Latte** and **Pumpkin Spice Latte** are active until **15 January** (`status = active`, `activeUntil = 15 January`). All other seasonal items in the menu file must remain inactive (`status = inactive`).

## 7. Menu File Loading Approach

Source file: KC_ITEMS_MODIFIERS_10DEC.xlsx

The file contains:
- ITEMS sheet: 83 rows.
- MODIFIERS sheet: 420 rows.
- Read me note.

Proposed process:

1. Upload the Excel file through the menu import API.
2. Create a background import job using BullMQ.
3. Read and validate both sheets.
4. Check duplicate codes, missing prices, inconsistent names, modifier assignments and unclear allergen information.
5. Apply only client-approved corrections and standardisation rules.
6. Save valid records in PostgreSQL.
7. Generate a row-by-row report showing loaded, corrected, rejected or pending rows.
8. Prevent duplicate records when the same file is imported again.

No menu data will be loaded until the client approves the proposed handling rules.

## 8. Measurable Targets

Based on BRD Sections 10, 11 and 12:

1. Support the expected peak of 3 orders per minute at Koregaon Park.
2. Support approximately 1,400 orders per day.
3. Support up to 50 staff logged in simultaneously.
4. After a 2-minute Wi-Fi disconnection, all paid drinks must appear on the bar screen after reconnection.
5. After a 2-minute Wi-Fi disconnection, all drinks paid for during that period must appear after reconnection.
6. Allergen information must use verified data. Unverified allergen information must not be presented as safe.
7. Menu import must account for all 83 item rows and 420 modifier rows.
8. Re-importing the same file must not create duplicates.
9. Users from another company must not access Kettle & Crumb records.
10. Passwords must never be stored in readable form.
11. Backup restoration must be demonstrated successfully.

## 9. Project Risks and Mitigation

1. Incorrect allergen information: Use verified client-approved allergen data and flag unclear entries.
2. Inconsistent menu data: Validate every row and produce an import report.
3. Duplicate imports: Use unique identifiers and idempotent import processing.
4. Unclear client decisions: Keep assumptions pending until written confirmation.
5. Network interruptions: Provide reconnection and synchronisation handling.
6. Unauthorised access: Enforce authentication, role permissions and company-level data isolation on the server.
7. Scope changes: Obtain written approval before implementing changes beyond the approved scope.

## 10. Approval Status

This document describes the proposed design. Company management, outlet management, staff roles and menu handling assumptions remain subject to client confirmation.

No development beyond the first slice will begin until written approval is received from the client.

## 11. Client-Confirmed Workflow and Menu Rules

The following decisions were confirmed by the client and apply to the design:

1. **Table-QR Payment and Bar Queue:** A drink reaches the bar only after payment is recorded at the counter or by a server. Unpaid table-QR orders must not appear on the bar screen until payment is recorded.
2. **Drink and Food Order Pickup:** When an order contains both drinks and food, the drink is called on the pickup screen as soon as it is ready, while food is brought to the table or called separately by the kitchen.
3. **Reusable Choice Groups:** Choice groups are created once (such as `Milk Options`) and reused across multiple menu items via `ItemChoiceGroup`.
4. **Seasonal Items:** Only **Gingerbread Latte** and **Pumpkin Spice Latte** are active until **15 January**. All other seasonal items must remain inactive.
5. **Cafe-Specific and Day-Specific Choice Availability:** Choices can be switched off for a specific cafe and day (for example, Aundh has no almond milk or oat milk on Mondays).

## 12. Decisions Pending Client Confirmation

All unconfirmed items remain **Pending Client Confirmation** and will not be treated as final until written approval is received:

1. **First-Slice Design Assumptions (D1–D5):** Responsibility for creating/managing company accounts, outlet accounts, and staff accounts; staff roles/permissions in slice 1; and whether staff can access multiple outlets with one login (**Pending Client Confirmation**).
2. **Ordering, Station, and Pickup Details:** `Bakery Display` screen vs kitchen workflow routing; distinguishing duplicate guest first names on the pickup screen; food/order cancellation approval rules and unpaid table-QR order expiry; table number entry for counter orders; post-payment order editing; and drink sticker / offline food slip print triggers (**Pending Client Confirmation**).
3. **Happy Hour and Pricing Clarifications:** Final Happy Hour eligibility list and confirmation of weekday/time/channel details; whether additional timed price rules are needed; payment mode list for Day Summary; resolution of remaining ambiguous Excel prices and modifier GST/pricing rules (**Pending Client Confirmation**).
4. **Menu Data and Allergen Verification:** Verified allergen tags for all 83 items and exact allergen-removal/addition rules for choices (plus whether food allergen warnings are highlighted on the Kitchen screen); resolution of duplicate item codes, blank outlet prices, size merging, categories, `PREP_AT` station names, choice group selection limits/defaults, missing options (`Regular milk`, `No nuts`), and unsuitable item-modifier links (**Pending Client Confirmation**).
5. **Printed Slip Layouts:** Outlet-specific headers/codes on slips, surname initial capture on Drink Stickers, table number on table-QR Drink Stickers, `Note` column labels, `Table / Name` format for counter orders, Food Slip choices vs Excel (`Add egg`, `Warm`), Food Slip allergen column, and `Made by` / blank rows on 80 mm printouts (**Pending Client Confirmation**).