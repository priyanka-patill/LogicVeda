# TableTurn – Initial Design Document

**Client:** Kettle & Crumb Cafes LLP  
**Project:** TableTurn  
**Version:** 1.0  
**Date:** 14 December 2026  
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
5. MenuItem – item ID, code, name, category and preparation station.
6. OutletItem – item ID, outlet ID, price and availability.
7. ModifierGroup – group ID and group name.
8. ModifierOption – option ID, group ID, name and additional price.
9. ItemModifierGroup – connects menu items with their available modifier groups.
10. MenuImportJob – import ID, status and processing details.
11. MenuImportRow – source row, processing result and error or correction details.

Relationships:
- One company can have multiple outlets.
- Each outlet belongs to one company.
- Staff access is linked to an outlet through UserOutletAccess.
- Menu items can have outlet-specific prices and availability.
- Menu items can have multiple modifier groups and options.

All company-specific records will be isolated. Inactive records will be retained rather than permanently deleted.

The five first-slice design assumptions remain pending client approval.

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