# TableTurn – Decision Log

Client: Kettle & Crumb Cafes LLP
Client Contact: Aditi Joshi
Date: 14 December 2026

## 1. Confirmed Decisions

### Q1 – Table-QR Payment
Payment must be recorded before the drink reaches the bar.

### Q2 – Pickup
Call the guest's name when the drink is ready.

### Q3 – GST
Record Aditi's GST clarification as received.

### Q4 – Seasonal Items
Only Gingerbread Latte and Pumpkin Spice Latte are active until 15 January.

### Q5 – Cafe-specific Choices
Choices can be switched off for a particular cafe or day.

## 2. Pending Assumptions

Questions 6–35: Assumptions to be prepared individually.

Status: Pending Client Confirmation.

No assumption is approved until Aditi confirms it in writing.

### A6 – Bakery Display
Assumption: Bakery items will initially be managed through the existing kitchen workflow. A separate Bakery Display screen will not be introduced unless required.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### A7 – Allergen Handling
Assumption: Use only verified allergen information. Do not assume that a choice removes or adds an allergen. Display verified allergen warnings on relevant screens, including the Kitchen screen.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### A8 – Choice Group Selection Rules
Assumption: Follow only the selection rules explicitly defined in the BRD. Do not invent selection limits or defaults for groups where rules are not specified.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### A9 – Identifying Guests with the Same Name
Assumption: Use the guest's first name along with a short order reference on the pickup screen to distinguish guests with identical names.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### A10 – Cancellation Rules
Assumption: Apply manager approval and a reason when cancelling started drinks as specified in the BRD. Use the existing cancellation reasons for other cancellations. Do not automatically expire unpaid QR orders until a timeout rule is confirmed.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### A11 – Table Number for Counter Orders
Assumption: Keep table number optional for counter orders. Record it only when a dine-in guest is assigned a table.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### A12 – Happy Hour
Assumption: Apply the confirmed Happy Hour rules only to eligible drinks: weekdays, 4:00 pm–6:59 pm, 20% discount, excluding Koregaon Park. Do not introduce additional timed discounts.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation (Partially Clarified – Confirm any remaining order-channel details).

### A13 – Sold-out Handling
Assumption: Track sold-out items and choices separately for each cafe. Recheck availability before accepting payment for an unpaid QR order. Reset sold-out status manually when restocked unless instructed otherwise.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### A14 – Payment Modes and Day Closing
Assumption: Record payment information without processing payments. Follow the BRD rule that a closed day summary is immutable. Do not support split payments or reopening a closed day unless confirmed.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### A15 – Paid Orders and Printing
Assumption: Do not directly edit paid orders; cancel and re-enter them using the approved cancellation process. Print drink stickers after payment is recorded. Use the food slip only when the Kitchen screen is unavailable.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.


# B. MENU EXCEL FILE ASSUMPTIONS

### B1 – Duplicate Item Codes
Assumption: Give each item a unique code while preserving the original item names and modifier relationships. Do not arbitrarily assign existing duplicate codes.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B2 – Regular and Large Sizes
Assumption: Treat clearly matching Regular and Large rows as size variants. Do not invent missing sizes for items listed only once.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B3 – Blank Outlet Prices
Assumption: Treat blank outlet prices as unavailable at that cafe until the client confirms the correct price or availability.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B4 – GST and Price Standardisation
Assumption: Apply Aditi's clarified GST rules: +GST prices exclude GST; plain prices at KP exclude GST; odd-ending prices such as 231 include GST and should be divided by 1.05 and rounded to the nearest rupee. Flag any unclear price for confirmation before import.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation (Partially Clarified – Pending resolution of remaining price discrepancies).

### B5 – Item Categories
Assumption: Retain the existing categories from the Excel file. Do not reclassify items without client confirmation.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B6 – Preparation Stations
Assumption: Standardise Bar/BAR/bar/Barista as Bar and Kitchen/KITCHEN/Kitchn as Kitchen. Keep Bakery Display separate until its workflow is confirmed.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B7 – Happy Hour Eligibility
Assumption: Apply the confirmed 20% Happy Hour discount only to client-confirmed eligible drinks. Do not interpret unclear flags or 50% values as approved discounts.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation (Partially Clarified – Confirm the final eligible item list).

### B8 – Seasonal Items
Assumption: Only Gingerbread Latte and Pumpkin Spice Latte are active until 15 January. Other seasonal items remain inactive.

Date recorded: 14 December 2026.  
Status: Confirmed by Aditi – 14 December 2026.

### B9 – Allergen Data
Assumption: Use verified allergen information for all items. Treat blank or unclear allergen fields as unverified, not allergen-free.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B10 – Modifier Group Names
Assumption: Standardise spelling and capitalisation of modifier group and option names. Keep the groups defined in the BRD, including Add-on, distinct.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B11 – Modifier Prices
Assumption: Preserve the existing item-specific modifier prices rather than forcing one common price across all items. Apply the BRD's GST-exclusive system pricing rule and flag unclear values.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B12 – Missing Modifier Options
Assumption: Use only the modifier options provided for each item. Do not add Regular/Whole milk, No nuts, or other missing options without client confirmation, while preserving explicitly required BRD rules.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### B13 – Unsuitable Modifier Assignments
Assumption: Flag potentially unsuitable item-modifier combinations for review. Do not delete or change source assignments without client confirmation.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.


# C. PRINTED SLIP FORMAT ASSUMPTIONS

### C1 – Outlet Details on Slips
Assumption: Show the correct outlet name on internal slips. Do not display another cafe's address or licence details. Confirm the final header format before implementation.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### C2 – Guest Name on Drink Sticker
Assumption: Use the guest's first name as specified in the BRD. Use an order reference to distinguish identical names. Treat "(large)" as a layout instruction, not printed text.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### C3 – Time and Cafe Code
Assumption: Use a 24-hour timestamp and a configured short outlet code. Include the table number for table-QR orders where available.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### C4 – Allergen Warnings on Drink Stickers
Assumption: Print only verified allergen warnings. Do not label a drink allergen-free based on an unverified modifier.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### C5 – Table and Guest Name on Food Slip
Assumption: Display the table number and guest name for table orders. For counter orders, display the guest name without inventing a table number.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### C6 – Food Choices and Bakery Items
Assumption: Print selected, configured food choices on the food slip. Do not add missing modifiers or change bakery preparation stations without confirmation.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

### C7 – Food Slip Allergens and Layout
Assumption: Include verified allergen warnings where relevant. Keep the Made by field available for handwritten initials and remove unused blank rows from actual printouts.

Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Confirmation.

## 3. First-Slice Design Assumptions

### D1 – Company Accounts
Assumption: The Operations Lead (Aditi Joshi) creates and manages company accounts.  
Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Decision.

### D2 – Outlet Management
Assumption: Only the Operations Lead creates and manages outlets.  
Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Decision.

### D3 – Staff Roles
Assumption: Use three basic roles: Operations Lead, Outlet Manager and Staff, with permissions based on their responsibilities.  
Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Decision.

### D4 – Multiple Outlet Access
Assumption: Each staff member has one login linked to one outlet.  
Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Decision.

### D5 – Staff Accounts
Assumption: The Operations Lead creates staff accounts and issues their login credentials.  
Date recorded: 14 December 2026.  
Status: Assumption – Pending Client Decision.

Note: These five design assumptions are not approved. Questions 6–35 also remain pending, except Question 23, which was confirmed by Aditi on 14 December 2026.
