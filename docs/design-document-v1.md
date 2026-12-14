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

## 6. Exclusions from This First Slice

The following features are outside the scope of this initial design:

- Menu and modifier management
- Order creation and management
- Kitchen and bar display screens
- Payment processing
- Reports and day summaries
- Menu imports

These features will be covered in later design stages.

## 7. Client Confirmations Required

1. Who should have permission to create and manage company records?
2. Who should be allowed to create and manage outlets?
3. Which staff roles and permissions are required for the initial login?
4. Can a staff member access more than one outlet?
5. What process should be used to create staff accounts and issue login credentials?

## 8. Approval Request

Please review the proposed first-slice design and confirm whether it meets your expectations.

Written approval is requested before development proceeds beyond this initial slice.

**Approval Status: Pending**