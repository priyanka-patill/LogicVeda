# TableTurn – Client Assumptions for Confirmation

**Client:** Kettle & Crumb Cafes LLP  
**Client Contact:** Aditi Joshi  
**Date:** 14 December 2026

The following assumptions are proposed for Questions 6–35. None of these assumptions will be treated as confirmed until you approve or correct them.

## A. BRD – Pending Assumptions

### 6. Bakery Display
**Source:** BRD Sections 5.1, 6, 7.1 (R2), 7.5 (R24).  
**Proposed assumption:** Bakery items will follow the existing Kitchen workflow. A separate Bakery Display screen will not be introduced unless confirmed.

### 7. Allergen Handling
**Source:** BRD Sections 7.2 (R8), 7.5 (R20), 10 and 12 (Acceptance 2).  
**Proposed assumption:** Display only verified allergen information. Do not assume that any modifier removes or adds an allergen. Show verified warnings on relevant screens.

### 8. Choice Group Selection Rules
**Source:** BRD Section 7.2 (R6, R7).  
**Proposed assumption:** Follow only the selection limits and defaults explicitly specified in the BRD. Do not invent missing rules.

### 9. Guests with the Same Name
**Source:** BRD Sections 7.4 (R15, R16), 7.5 (R22) and 12 (Acceptance 6).  
**Proposed assumption:** Display the guest's first name with a short order reference to distinguish guests with identical names.

### 10. Cancellation Rules
**Source:** BRD Sections 7.4 (R16, R18) and 11.5.  
**Proposed assumption:** Follow the cancellation and manager-approval rules explicitly stated in the BRD. Do not introduce additional cancellation rules without confirmation.

### 11. Table Number for Counter Orders
**Source:** BRD Sections 7.4 (R15, R16) and 14.  
**Proposed assumption:** Keep the table number optional for counter orders and record it when a dine-in guest has an assigned table.

### 12. Happy Hour
**Source:** BRD Sections 7.3 (R12, R13), 11.2 and 12 (Acceptance 4).  
**Proposed assumption:** Apply the 20% discount to eligible drinks on weekdays from 4:00 pm to 6:59 pm, excluding Koregaon Park. Assume it applies to both QR and counter orders unless corrected.

### 13. Sold-out Handling
**Source:** BRD Section 7.6 (R25, R26) and Section 6.  
**Proposed assumption:** Track sold-out items and choices separately for each cafe. Check availability again before accepting payment for an unpaid QR order. Keep an item sold out until staff manually mark it available again.

### 14. Payment Modes and Day Closing
**Source:** BRD Sections 5.2, 7.4 (R15) and 7.7 (R27, R28).  
**Proposed assumption:** Record payment information only; do not process payments. A closed day summary remains immutable. Assume one payment mode per order unless split payments are confirmed.

### 15. Paid Orders and Printing
**Source:** BRD Sections 7.4 (R15), 7.5 (R19) and 9.  
**Proposed assumption:** Do not directly edit paid orders. Use the approved cancellation process and re-enter the order. Print drink stickers after payment is recorded.

## B. MENU EXCEL – Pending Assumptions

### 16. Duplicate Item Codes
**Source:** Menu Excel – duplicate item-code entries.  
**Proposed assumption:** Flag duplicate codes for review. Do not assign new codes or change existing item relationships without confirmation.

### 17. Regular and Large Sizes
**Source:** Menu Excel – Regular/Large item entries.  
**Proposed assumption:** Treat clearly matching Regular and Large entries as size variants. Do not create missing sizes.

### 18. Blank Outlet Prices
**Source:** Menu Excel – blank outlet-price cells.  
**Proposed assumption:** Treat blank prices as unavailable at that cafe until the correct price or availability is confirmed.

### 19. GST and Price Standardisation
**Source:** Menu Excel – outlet prices and GST inconsistencies; Aditi's clarification on 14 December.  
**Proposed assumption:** Apply the confirmed rules: prices marked +GST exclude GST; plain prices at Koregaon Park exclude GST; odd-ending prices such as 231 include GST and should be divided by 1.05 and rounded to the nearest rupee. Flag other unclear prices rather than guessing.

### 20. Item Categories
**Source:** Menu Excel – item category entries.  
**Proposed assumption:** Retain the existing categories. Do not reclassify items without confirmation.

### 21. Preparation Stations
**Source:** Menu Excel – Bar, Barista, Kitchen and Bakery Display entries.  
**Proposed assumption:** Standardise Bar/Barista variations as Bar and Kitchen spelling variations as Kitchen. Keep Bakery Display items flagged for confirmation instead of automatically assigning them to another station.

### 22. Happy Hour Eligibility
**Source:** Menu Excel – Happy Hour flags and discount values; BRD Section 7.3.  
**Proposed assumption:** Apply only the confirmed 20% discount to client-confirmed eligible drinks. Do not treat unclear flags or other discount values as approved.

### 23. Seasonal Items
**Source:** Menu Excel – seasonal item status; Aditi's reply on 14 December.  
**Proposed assumption:** Only Gingerbread Latte and Pumpkin Spice Latte remain active until 15 January. Other seasonal items remain inactive.

**Status:** Confirmed by Aditi on 14 December 2026.

### 24. Allergen Data
**Source:** Menu Excel – allergen information across menu items.  
**Proposed assumption:** Use only verified allergen information. Treat blank or unclear allergen fields as unverified, not allergen-free.

### 25. Modifier Group Names
**Source:** Menu Excel – modifier group names and variations.  
**Proposed assumption:** Standardise spelling and capitalisation while keeping distinct modifier groups separate.

### 26. Modifier Prices
**Source:** Menu Excel – item-specific modifier prices; BRD pricing rules.  
**Proposed assumption:** Preserve the existing item-specific modifier prices. Flag unclear prices and GST treatment for confirmation.

### 27. Missing Modifier Options
**Source:** Menu Excel – missing options, including Regular/Whole milk and No nuts.  
**Proposed assumption:** Use only the options provided in the source file and explicitly required by the BRD. Do not add missing options without confirmation.

### 28. Unsuitable Modifier Assignments
**Source:** Menu Excel – modifier-to-item assignments.  
**Proposed assumption:** Flag potentially unsuitable combinations for review. Do not delete or change existing assignments without confirmation.

## C. PRINTED SLIP FORMATS – Pending Assumptions

### 29. Outlet Details on Slips
**Source:** Printed Slip PDF – outlet header, address and registration details.  
**Proposed assumption:** Show the correct outlet's details on its slips. Do not display another cafe's address or registration details.

### 30. Guest Name on Drink Sticker
**Source:** Printed Slip PDF – drink sticker example.  
**Proposed assumption:** Print the guest's first name. Use an order reference to distinguish identical names. Treat size information as a separate order detail, not part of the guest's name.

### 31. Time and Cafe Code
**Source:** Printed Slip PDF – timestamp, cafe code and table details.  
**Proposed assumption:** Use a 24-hour timestamp and a configured short outlet code. Include the table number for table orders where available.

### 32. Allergen Warnings on Drink Stickers
**Source:** Printed Slip PDF – drink sticker allergen labels.  
**Proposed assumption:** Print only verified allergen warnings. Do not label a drink allergen-free based on an unverified modifier.

### 33. Table and Guest Name on Food Slip
**Source:** Printed Slip PDF – food slip Table/Name fields.  
**Proposed assumption:** Show the table number and guest name for table orders. For counter orders, show the guest name without inventing a table number.

### 34. Food Choices and Bakery Items
**Source:** Printed Slip PDF – food choices and preparation details; Menu Excel – modifier and station entries.  
**Proposed assumption:** Print the selected, configured food choices. Do not add missing modifiers or change bakery preparation stations without confirmation.

### 35. Food Slip Allergens and Layout
**Source:** Printed Slip PDF – allergen warning, Made by field and blank rows.  
**Proposed assumption:** Include verified allergen warnings where relevant. Retain the Made by field for staff initials. Any final layout changes will be shared separately for design approval.

---

**Confirmation requested:** Please review each proposed assumption and confirm it or provide the correction. All unconfirmed items will remain pending. No implementation beyond the approved first slice will begin before written design approval.