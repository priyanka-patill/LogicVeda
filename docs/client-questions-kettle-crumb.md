# KETTLE & CRUMB CAFES LLP

## Client Question List – TableTurn Release 1.0

| Field | Details |
| :--- | :--- |
| **Project Name** | TableTurn, Release 1.0 (Cafe Ordering and Bar Display System) |
| **Client Name** | Kettle & Crumb Cafes LLP |
| **Client Contact** | Aditi Joshi, Operations Lead |
| **Document Purpose** | To consolidate all existing BRD open points and newly identified ambiguities, data inconsistencies, and cross-document conflicts across the Business Requirements Document, Menu Excel file, and Printed Slip formats for client confirmation prior to system design and development. |
| **Date Prepared** | 14 December 2026 |

---

## 1. Confirmed Baseline Requirements (Reference Only)

The following rules and constraints are already clearly established in `KettleCrumb-BRD-v1.0.pdf` and are **not** included in the question list below:

- **Scope Exclusions (Section 5.2):** Loyalty points and a guest mobile app (deferred to Release 2), payment processing and GST invoicing (CafeTill and card machines remain in use until March 2027), Baner bakery production planning, and delivery app integrations are out of scope for Release 1.0.
- **Pricing & GST Rule (Section 11.1, 11.3):** System prices exclude GST; 5% GST is added on the bill. Choice prices are added to the item's size price, and percentage discounts apply to the full drink price including choices.
- **Bar Queue & Display (Section 11.4, R19, R23):** One drink is shown per card on the bar screen even when multiple identical drinks are ordered, ordered by payment sequence, and synced automatically within two seconds.
- **Standard Cancellation Reasons (Section 11.5):** Guest changed mind, wrong entry, item not available, remake, and other (with mandatory note).
- **No Hard Deletion (Section 11.6):** Items, users, and cafes are never deleted; they are marked inactive and preserved in historical records.
- **Closed Day Immutability (Section 7.7 R28, Section 12 Acceptance 9):** A closed day summary does not change.
- **Table Counts (Section 14):** Koregaon Park has Tables 1–16; Viman Nagar has Tables 1–12.
- **Printer Widths (Section 9):** 58 mm sticker printer at the bar and 80 mm receipt printer at the kitchen.

---

## 2. Unresolved Client Questions

> **Guide to Question Classification:**
> - **Existing BRD Open Points (Questions 1–5):** Open points already recorded in Section 15 of `KettleCrumb-BRD-v1.0.pdf`.
> - **Newly Identified Questions (Questions 6–41):** Additional gaps, ambiguities, and cross-document conflicts identified from reviewing the full BRD, all three sheets of `KC_ITEMS_MODIFIERS_10DEC.xlsx`, and both pages of `KettleCrumb_document_formats.pdf`.

---

### A. Business Requirements Document (BRD)

#### 1. [Existing BRD Open Point 1] Table-QR Payment Timing and Queue / Happy Hour Impact
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 15 (Open Point 1); Section 7.4 (R16); Section 7.3 (R13); Section 7.5 (R19)
- **Question:** For table-QR orders at Koregaon Park and Viman Nagar, should the guest pay at the counter before the order reaches the bar, or pay afterwards to a server? If payment happens afterwards, should Happy Hour pricing (R13) and bar queue position (R19) be locked when the order is placed instead of when it is paid?
- **Reason for Clarification:** R13 and R19 both assume payment occurs before preparation; post-service payment requires a clear rule for pricing lock and bar queue ordering.

#### 2. [Existing BRD Open Point 2] Pickup Screen Timing for Mixed Food and Drink Orders
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 15 (Open Point 2); Section 7.5 (R21)
- **Question:** When food and a drink are part of the same order, should the guest's name appear on the pickup screen as soon as the drink is ready, or only once all items in the order (including food) are ready?
- **Reason for Clarification:** Determines when drinks are handed over and whether partial-order pickups are permitted.

#### 3. [Existing BRD Open Point 3] GST Interpretation of the Supplied Menu File
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 15 (Open Point 3); Section 8; Section 11.1
- **Question:** While Section 11.1 confirms that system prices exclude GST (with 5% GST added on the bill), Section 8 notes that `KC_ITEMS_MODIFIERS_10DEC.xlsx` contains a mix of GST-inclusive and GST-exclusive figures. Which rule should be used to interpret the supplied file and confirm the GST-exclusive base prices before loading?
- **Reason for Clarification:** Needed so mixed values in the spreadsheet are converted accurately without double-charging GST.

#### 4. [Existing BRD Open Point 4] Active Seasonal Items and Date Windows
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`; `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Section / Reference:** Section 15 (Open Point 4); Section 7.2 (R9); `ITEMS` Rows 29, 30, 45, 75, 83, 84; `Read me` Row 4
- **Question:** Which seasonal items in the menu file are currently on sale (noting `Pumpkin Spice Latte` Row 29 and `Gingerbread Latte` Row 84 are marked `ACTIVE = N`, while `Strawberry Frappe` Row 30, `Diwali Kaju Latte` Row 45, `Monsoon Masala Mocha` Row 75, and `Mango Cold Brew` Row 83 are marked `ACTIVE = Y`), and what start and end dates apply to each?
- **Reason for Clarification:** Required to set initial active status and seasonal start/end dates per R9.

#### 5. [Existing BRD Open Point 5] Cafe-Specific Choice Group Differences
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 15 (Open Point 5); Section 7.2 (R6)
- **Question:** Can choice groups and available options differ permanently by cafe (for example, Aundh not stocking almond milk), or do all five cafes share the same choice groups with temporary sold-out control used when needed?
- **Reason for Clarification:** Determines whether choice group availability must be configured per cafe or globally.

#### 6. [Newly Identified] Bakery Display Station Screen and Login
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 5.1 vs Section 6; Section 7.1 (R2); Section 7.5 (R24)
- **Question:** Section 5.1 includes `bakery display` as a station alongside bar and kitchen, but Section 6 (Users), R2, and R24 only mention Bar and Kitchen screens and logins. Does the Bakery Display need its own station screen and login, or should bakery-display items route to the Kitchen screen, the Bar screen, or no preparation screen?
- **Reason for Clarification:** Prevents building an unrequested screen or omitting a required station workflow for items assigned to `Bakery Display`.

#### 7. [Newly Identified] Allergen Rules Across Milk and Food Choices
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.2 (R8); Section 7.5 (R20); Section 10; Section 12 (Acceptance 2)
- **Question:** Beyond `oat milk` removing `dairy` and `no nuts` removing `nuts`, please confirm the exact allergen rules for all other choices—for example, whether `Soy milk`, `Almond milk`, or `Lactose-free` remove a dairy allergen, whether `Almond milk` introduces a nut allergen, and whether `Gluten-free bread` removes a gluten allergen.
- **Reason for Clarification:** Section 10 states a wrong allergen choice is unacceptable; explicit client-confirmed rules are required rather than assuming ingredient effects.

#### 8. [Newly Identified] Highlighting Allergen-Removing Choices on the Kitchen Screen
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.5 (R20, R24); Section 10
- **Question:** R20 requires highlighting drinks with an allergen-removing choice on the Bar screen. Should food items with an allergen-removing choice (such as `Gluten-free bread` or `no nuts`) also be highlighted on the Kitchen screen?
- **Reason for Clarification:** R20 mentions drinks only; confirms whether the same visual safeguard is required for kitchen food preparation.

#### 9. [Newly Identified] Selection Rules and Defaults for Each Choice Group
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.2 (R6, R7)
- **Question:** For each choice group (`Milk`, `Shots`, `Syrup`, `Sweetness`, `Temperature`, and `Add-on`), please confirm: (a) whether selection is required or optional, (b) the minimum and maximum number of selections allowed (including whether duplicate syrups or both `Extra Shot` and `Decaf` are allowed), and (c) the default assumed when nothing is selected.
- **Reason for Clarification:** R7 gives examples only for Milk and Syrup; exact rules for every group are needed to prevent invalid combinations and support fast counter entry (R15).

#### 10. [Newly Identified] Distinguishing Duplicate First Names on the Pickup Screen
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.4 (R15, R16); Section 7.5 (R22); Section 12 (Acceptance 6)
- **Question:** R15 and R16 capture only the guest's first name, whereas R22 requires distinguishing two waiting guests with the same first name on the pickup screen. How should guests with identical first names be told apart (for example, capturing an optional surname initial, showing an order/token number, or showing the drink name)?
- **Reason for Clarification:** Defines what additional identifier (if any) cashiers and table-QR guests must enter and what appears on the pickup display.

#### 11. [Newly Identified] Cancellation Rules for Kitchen Food Items and Full Orders
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.4 (R18); Section 7.5 (R24); Section 11.5
- **Question:** Does the rule requiring Cafe Manager approval and a reason to cancel a started drink (R18) also apply to cancelling food items after the kitchen has started them, or cancelling an entire order?
- **Reason for Clarification:** R18 refers only to drinks on the bar screen; clarifies cancellation governance for kitchen items and full orders.

#### 12. [Newly Identified] Cancellation or Expiry of Unpaid Table-QR Orders
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.4 (R16)
- **Question:** How should an unpaid table-QR order be cancelled or expired if the guest leaves or changes their mind before paying?
- **Reason for Clarification:** Prevents unpaid table-QR orders from remaining open indefinitely in the system.

#### 13. [Newly Identified] Table Numbers for Counter Dine-In Orders
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.4 (R15 vs R16); Section 14
- **Question:** Are table numbers used only for table-QR orders at Koregaon Park (Tables 1–16) and Viman Nagar (Tables 1–12), or do counter orders (R15) ever record a table number for dine-in guests?
- **Reason for Clarification:** Determines whether counter order entry needs an optional table field and how kitchen food slips identify counter dine-in orders.

#### 14. [Newly Identified] Happy Hour Schedule, Eligibility, and Table-QR Applicability
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 3 (Item 5) vs Section 11.2; Section 12 (Acceptance 4)
- **Question:** There is a discrepancy between Section 3 Item 5 (`"4 to 7 pm, selected cold drinks at 20 per cent off"`) and Section 11.2 (`"4.00 to 6.59 pm, Monday to Friday, 20 per cent off drinks marked for happy hour, at all cafes except Koregaon Park"`, with Acceptance 4 confirming 7:00 pm is excluded). Please confirm the final Happy Hour rule—specifically: (a) exact time window and days, (b) Koregaon Park exclusion, (c) whether eligibility is cold drinks only or all marked drinks, and (d) whether it applies to Viman Nagar table-QR orders.
- **Reason for Clarification:** Resolves conflicting time, scope, and drink-eligibility descriptions within the BRD before configuring automated Happy Hour pricing.

#### 15. [Newly Identified] Other Timed Price Rules Beyond Happy Hour
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.3 (R12); Section 11.2
- **Question:** Apart from Happy Hour, are any other timed price rules required for Release 1.0?
- **Reason for Clarification:** R12 refers to timed price rules in general while Section 11.2 defines only Happy Hour; confirms whether any other scheduled discounts are needed at launch.

#### 16. [Newly Identified] Sold-Out Scope, Unpaid QR Impact, and Daily Reset
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.6 (R25, R26); Section 6
- **Question:** When marking an item sold out at a cafe, does sold-out apply to the entire item or can individual sizes (such as Large only) be marked sold out? Also, what happens to an unpaid table-QR order if an item or choice sells out before payment, and does sold-out status reset automatically at day close or manually upon restocking?
- **Reason for Clarification:** Clarifies size-level vs item-level stock control, unpaid QR-order handling, and daily stock reset behaviour.

#### 17. [Newly Identified] Payment Mode Options for Day Summary Recording
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 5.2; Section 7.4 (R15); Section 7.7 (R27)
- **Question:** Although payment processing and GST invoicing remain on CafeTill in Release 1.0, Section 5.2, R15, and R27 require recording how each order was paid for the Day Summary. Which exact payment mode options (for example, Cash, Card, UPI) must be selectable?
- **Reason for Clarification:** Ensures Day Summary totals by payment mode match the payment modes recorded in CafeTill.

#### 18. [Newly Identified] Editing Paid Orders
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.4 (R15, R18)
- **Question:** Once an order is paid, can a cashier edit an item or choice on that order, or must it be cancelled and re-entered?
- **Reason for Clarification:** Clarifies order-modification workflow at the counter after payment is recorded.

#### 19. [Newly Identified] Drink Sticker Printing Trigger
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 3 (Item 2); Section 7.5 (R19); Section 9
- **Question:** Should drink stickers print automatically when an order is paid, or when the barista taps "made" on the bar screen?
- **Reason for Clarification:** Aligns the 58 mm bar sticker printer trigger with the new digital bar screen workflow.

#### 20. [Newly Identified] Triggering Kitchen Food Slip Printing When Screen Is Down
- **Source Document:** `KettleCrumb-BRD-v1.0.pdf`
- **Section / Reference:** Section 7.5 (R24); Section 9
- **Question:** How should staff trigger Kitchen Food Slip printing on the 80 mm printer when the kitchen screen is down?
- **Reason for Clarification:** Ensures a reliable manual or automatic fallback when the kitchen Android tablet loses connectivity or power.

---

### B. Menu Excel File (`KC_ITEMS_MODIFIERS_10DEC.xlsx`)

#### 21. [Newly Identified] Duplicate Item Codes Across Distinct Items
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Sheet / Reference:** `ITEMS` (`CODE`, Rows 10, 12, 16, 17, 21, 22, 24, 28, 36, 39, 48, 67, 76, 82); `MODIFIERS` (`ITEM_CODE`)
- **Question:** Seven item codes are each assigned to two different items: `KC211` (`Cappuccino Large` & `Iced Americano Large`), `KC204` (`Americano` & `Caramel Latte Regular`), `KC324` (`Nachos` & `Hot Chocolate`), `KC328` (`Basque Cheesecake` & `Vietnamese Iced Coffee`), `KC250` (`Chilli Cheese Toast` & `Matcha Latte LRG`), `KC226` (`Hazelnut Latte` & `Banana Bread`), and `KC234` (`Iced Latte` & `Chamomile Tea (L)`). Which item should keep each existing code, and what new unique codes should be assigned to the other seven items?
- **Reason for Clarification:** Item codes must uniquely identify each item across `ITEMS`, `MODIFIERS`, and order records without mislinking data.

#### 22. [Newly Identified] Merging Regular/Large Drink Pairs and Confirming Single-Size Drinks
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`; `KettleCrumb-BRD-v1.0.pdf`
- **Sheet / Reference:** `ITEMS` (`NAME`, all 83 rows); BRD Section 7.2 (R5)
- **Question:** Twenty drinks appear as separate base/`Regular` and `Large` rows (using `Regular`, `Large`, `(L)`, `- L`, and `LRG`), while 13 other drinks (e.g., `Cortado` Row 2, `Masala Chai` Row 4, `Affogato` Row 8, `Espresso` Row 23, `Filter Kaapi` Row 35, and Seasonal rows 29, 30, 45, 75, 83, 84) appear only once. Should each of the 20 pairs be merged into a single item with `Regular` and `Large` sizes, and are the remaining 13 drinks single-size only?
- **Reason for Clarification:** Required to configure item sizes accurately per R5 without assuming missing sizes or renaming unlabelled items without confirmation.

#### 23. [Newly Identified] Blank Cafe Prices for Twelve Menu Items
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Sheet / Reference:** `ITEMS` (`PRICE_KP`–`PRICE_AUN`, Rows 2, 17, 21, 32, 33, 48, 54, 63, 64, 67, 71, 81)
- **Question:** Twelve items have a blank price at one cafe: `Cortado` (`KC275`, Row 2, VMN), `Nachos` (`KC324`, Row 17, AUN), `Basque Cheesecake` (`KC328`, Row 21, KOT), `Brownie` (`KC329`, Row 32, AUN), `Brownie with Ice Cream` (`KC330`, Row 33, BAN), `Banana Bread` (`KC226`, Row 48, KOT), `Masala Omelette` (`KC308`, Row 54, KP), `Avocado Toast` (`KC293`, Row 63, AUN), `Matcha Latte` (`KC249`, Row 64, KP), `Vietnamese Iced Coffee` (`KC328`, Row 67, AUN), `Classic Pancakes` (`KC311`, Row 71, KOT), and `Lemon Iced Tea LRG` (`KC261`, Row 81, VMN). For each item, does the blank mean it is not sold at that cafe, or is the price missing?
- **Reason for Clarification:** Blank values must not be assumed to mean zero or unavailable; client confirmation is required before loading cafe prices.

#### 24. [Newly Identified] Confirming GST-Exclusive Base Prices Across Mixed Formats
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Sheet / Reference:** `ITEMS` (`PRICE_KP`–`PRICE_AUN`); `MODIFIERS` (`PRICE`); `Read me` (Row 2)
- **Question:** `ITEMS` price cells mix four formats: plain round numbers, `+GST` strings (e.g., `300+GST`), `Rs ` prefixes (e.g., `Rs 200`), and non-round figures that appear to include 5% GST rounded or truncated (e.g., `Cortado` Row 2 KP `231`, `Caramel Latte Large` Row 3 KOT `315`, `Oreo Frappe Regular` Row 6 KOT/AUN `304`, `Spanish Latte (L)` Row 42 KP `346` and BAN/KOT `326`, `Butter Croissant` Row 69 KOT/VMN/AUN `168`). Also, `Cinnamon Roll` (Row 19) is `200` at VMN vs `190` at BAN/KOT/AUN. Please confirm the exact GST-exclusive base price for every affected cell in `ITEMS`, whether BAN, KOT, VMN, and AUN share identical base prices, and whether `MODIFIERS` `PRICE` values already exclude GST.
- **Reason for Clarification:** Provides the exact GST-exclusive base prices needed to satisfy Section 11.1 and prevent double-charging GST on import.

#### 25. [Newly Identified] Standardizing Menu Categories and Resolving Size Mismatches
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Sheet / Reference:** `ITEMS` (`CATEGORY`, all 83 rows)
- **Question:** Nine categories are used (`Coffee`, `Cold Coffee`, `Tea`, `Beverage`, `Seasonal`, `Food`, `Mains`, `Bakery`, `All Day Breakfast`), with inconsistencies across sizes and apparent misclassifications—for example, `Hot Chocolate` (Row 24), `Flat White` (Row 77), `Matcha Latte` (Row 64), `Cafe Latte` (Row 66), `Turmeric Latte Regular/Large` (Rows 27, 37), and `Spanish Latte Regular` (Row 80) are under `Cold Coffee`; `Classic Frappe` (Row 15) and `Iced Latte` (Row 76) are under `Coffee`; `Brownie` (Row 32), `Chocolate Chip Cookie` (Row 52), and `Blueberry Muffin` (Row 70) are under `Mains`; `Peri Peri Fries` (Row 20) and `Shakshuka` (Row 18) are under `Bakery`; and `Penne Arrabbiata` (Row 74) is under `All Day Breakfast`. What is the intended category list and the correct category for each item?
- **Reason for Clarification:** Ensures counter and table-QR menus group items logically and keeps Regular/Large sizes in the same category.

#### 26. [Newly Identified] Standardizing Preparation Station Names and Bakery Display Routing
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Sheet / Reference:** `ITEMS` (`PREP_AT`, all 83 rows)
- **Question:** Eight station labels appear: `Bar` (22), `BAR` (12), `bar` (10), `Barista` (9), `Kitchen` (16), `KITCHEN` (4), `Kitchn` (9), and `Bakery Display` (1 — `Butter Croissant`, Row 69). Should `Bar`/`BAR`/`bar`/`Barista` all map to `Bar`, and `Kitchen`/`KITCHEN`/`Kitchn` map to `Kitchen`? Also, should other baked items (`Cinnamon Roll` Row 19, `Almond Croissant` Row 34, `Chocolate Croissant` Row 38, `Banana Bread` Row 48, `Chocolate Chip Cookie` Row 52, `Blueberry Muffin` Row 70) be assigned to `Bakery Display` or `Kitchen`?
- **Reason for Clarification:** Ensures every item routes accurately to its preparation station.

#### 27. [Newly Identified] Resolving Happy Hour Flags and Discount Conflicts in `ITEMS`
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`; `KettleCrumb-BRD-v1.0.pdf`
- **Sheet / Reference:** `ITEMS` (`HAPPY_HR`, all 83 rows); BRD Section 3.5 & 11.2
- **Question:** `HAPPY_HR` uses eight values (`Y`, `Yes`, `HH`, `20%`, `50%`, `N`, `No`, and 16 blanks) and shows three issues: (a) `Cortado` (`KC275`, Row 2) says `50%` instead of `20%`; (b) 26 non-cold-named drinks (e.g., `Chamomile Tea`, `Cappuccino`, `Filter Kaapi`, `Hot Chocolate`, `Cafe Latte`, `Flat White`, `Matcha Latte`) are marked eligible despite Section 3.5 referring to "selected cold drinks"; and (c) 6 drinks have blank `HAPPY_HR` (`Masala Chai` Row 4, `Espresso` Row 23, `Classic Frappe Large` Row 25, `Caramel Latte Regular` Row 39, `Mocha Large` Row 40, `Spanish Latte Regular` Row 80) including sizes whose paired size is marked eligible. Which exact drinks qualify for Happy Hour, and at what discount percentage?
- **Reason for Clarification:** Prevents applying wrong automated Happy Hour discounts across sizes and beverage types.

#### 28. [Newly Identified] Verified Allergen Classification for All 83 Menu Items
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`; `KettleCrumb-BRD-v1.0.pdf`
- **Sheet / Reference:** `ITEMS` (`ALLERGENS`, all 83 rows); BRD Section 7.2 (R8) & Section 10
- **Question:** `ALLERGENS` uses inconsistent free text (`milk`, `Contains milk`, `Dairy`, `Nuts`, `Egg`, `Gluten`, `Contains gluten & milk`, `gluten, dairy`, and 28 blank rows) and conflicts across paired sizes of the same drink (for example, `Iced Americano` Row 47 = `milk` vs `Iced Americano Large` Row 12 = blank; `Cappuccino` Row 26 = blank vs `Cappuccino Large` Row 10 = `milk`; `Turmeric Latte Regular` Row 37 = `milk` vs `Turmeric Latte Large` Row 27 = blank; `Matcha Latte` Row 64 = `Contains milk` vs `Matcha Latte LRG` Row 36 = blank; `Cafe Latte` Row 66 = blank vs `Cafe Latte (L)` Row 49 = `Contains milk`; `Mocha` Row 60 = blank vs `Mocha Large` Row 40 = `milk`; `Flat White` Row 77 = blank vs `Flat White Large` Row 41 = `Contains milk`; `Classic Frappe` Row 15 = blank vs `Classic Frappe Large` Row 25 = `Contains milk`; `Caramel Latte Regular` Row 39 = blank vs `Caramel Latte Large` Row 3 = `Contains milk`). Several drink, bakery, and savoury rows also contain unexpected or partial entries (such as `Espresso` Row 23 = `milk`, `Chamomile Tea` Rows 7 & 82 = `Contains milk`/`milk`, `Lemon Iced Tea` Rows 31 & 81 = `milk`/`Dairy`, `Peach Iced Tea` Rows 65 & 79 = `Dairy`, `Nachos` Row 17 = `Egg`, `Peri Peri Fries` Row 20 = `Nuts`). Without assuming ingredients from item names, can the client provide a verified allergen classification (`Dairy`, `Nuts`, `Gluten`, `Egg`, or None) for all 83 items?
- **Reason for Clarification:** Accurate client-verified allergen tags are essential for guest safety and correct on-screen/sticker warnings (Section 10).

#### 29. [Newly Identified] Standardizing Choice Group Names and Option Casing
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`; `KettleCrumb-BRD-v1.0.pdf`
- **Sheet / Reference:** `MODIFIERS` (`GROUP` & `OPTION`, Rows 2–421); BRD Section 7.2 (R6)
- **Question:** `MODIFIERS` uses 16 variations of group names (e.g., `Milk`, `MILK`, `Milk options`, plus `Add-on` on Rows 388–421) and inconsistent option casing (`oat milk`, `Oat milk`, `Oat Milk`). Should these be consolidated into six standardized Choice Groups (`Milk`, `Shots`, `Syrup`, `Sweetness`, `Temperature`, `Add-on`) with standardized option names?
- **Reason for Clarification:** Confirms canonical group and option names before migrating from CafeTill item lists to reusable Choice Groups (R6).

#### 30. [Newly Identified] Modifier Pricing Variations Across Items, Sizes, or Cafes
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Sheet / Reference:** `MODIFIERS` (`PRICE`, Rows 2–421)
- **Question:** In `MODIFIERS`, the same option has different prices across rows: `Oat milk` (Rs 50/60/70), `Almond milk` (Rs 60/70/80), `Soy milk` (Rs 40/50/60), `Lactose-free` (Rs 30/40/50), `Extra shot` (Rs 40/50/60), `Decaf` (Rs 20/30/40), `Vanilla syrup` (Rs 30/40), `Caramel`/`Hazelnut syrup` (Rs 30/40/50), `Sugar-Free Vanilla` (Rs 40/50/60), and `Honey` (Rs 10/20/30). Should modifier prices vary intentionally by item, drink size, or cafe, or should each option have a consistent price across items (and if varying, what are the pricing rules)?
- **Reason for Clarification:** Clarifies whether observed price differences reflect intentional rules (by item, size, or cafe) or legacy data inconsistencies before setting up Choice Groups (R6).

#### 31. [Newly Identified] Missing Modifiers, `Regular milk`, and `No nuts` Options
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`; `KettleCrumb-BRD-v1.0.pdf`
- **Sheet / Reference:** `ITEMS` & `MODIFIERS` (Rows 2–421); BRD Section 7.2 (R7) & Section 7.5 (R20)
- **Question:** `Hazelnut Latte (L)` (`KC227`, Item Row 51) and `Mango Cold Brew` (`KC336`, Item Row 83) have zero modifiers, and many drinks omit options from their groups (e.g., `Cappuccino Large` `KC211` lacks `Oat milk`; `Hot Chocolate` `KC324` and `Cafe Latte (L)` `KC215` lack `Milk` options). In addition, `MODIFIERS` contains no `Regular / Whole milk` option (needed if Milk is "pick one" per R7) and no `No nuts` option (referenced in R20). Which Choice Groups belong to each item, and should `Regular milk` and `No nuts` be added?
- **Reason for Clarification:** Ensures no item is missing required customisation choices or standard allergen-removal options.

#### 32. [Newly Identified] Removing Unsuitable Item–Modifier Links
- **Source Document:** `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Sheet / Reference:** `MODIFIERS` (`ITEM_CODE`, `ITEM_NAME`, `GROUP`, `OPTION`, Rows 39–421)
- **Question:** Many items have unsuitable modifiers attached: `Lemon Iced Tea Regular` (`KC260`, Rows 161–165) and `Peach Iced Tea Large` (`KC267`, Rows 360–364) have `Milk` options; `Lemon Iced Tea LRG` (`KC261`, Rows 375, 378) has `Decaf` and `extra hot`; `Peach Iced Tea` (`KC264`, Row 300) has `Decaf`; `Chamomile Tea (L)` (`KC234`, Row 379) has `Extra Shot`; `Chamomile Tea` (`KC268`, Rows 39–40) has both `Extra hot` and `Less ice`; cold drinks (`Classic Frappe` Row 86, `Oreo Frappe - L` Row 332, `Iced Americano Large` Row 75) have `Extra hot`; and sweet items (`Cinnamon Roll` Rows 394–395, `Basque Cheesecake` Row 398, `Brownie` Row 400, `Brownie with Ice Cream` Row 401, `Chocolate Croissant` Row 402, `Banana Bread` Rows 406–409, `Tiramisu Jar` Rows 416–419, `Nachos` Rows 392–393) have `Add egg`, `Add chicken`, `Extra cheese`, or `Gluten-free bread`. Should these item-modifier links be removed?
- **Reason for Clarification:** Prevents invalid or confusing customisation options from appearing on cashier and table-QR menus.

---

### C. Printed Slip Formats (`KettleCrumb_document_formats.pdf`)

#### 33. [Newly Identified] Header Address, GSTIN, and FSSAI Details Across All Five Cafes
- **Source Document:** `KettleCrumb_document_formats.pdf`
- **Page / Element:** Page 1 (Drink Sticker) & Page 2 (Food Slip) – Header block
- **Question:** Both formats display `Lane 6, Koregaon Park, Pune 411001` along with a `GSTIN` and `FSSAI Lic. No.`. When printed at Baner, Kothrud, Viman Nagar, and Aundh, should the header dynamically show each cafe's own address and FSSAI licence number, or should address/GSTIN/FSSAI be omitted on internal bar stickers and kitchen slips (since tax receipts stay on CafeTill per BRD Section 5.2)?
- **Reason for Clarification:** Prevents printing Koregaon Park's address on stickers and kitchen slips at the other four cafes.

#### 34. [Newly Identified] Capturing Surname Initial for Drink Sticker Format (`NAME: RAHUL S.`)
- **Source Document:** `KettleCrumb_document_formats.pdf`; `KettleCrumb-BRD-v1.0.pdf`
- **Page / Element:** Page 1 (Drink Sticker) – `NAME: RAHUL S.` field; BRD Section 7.4 (R15, R16) & Section 7.5 (R22)
- **Question:** Page 1 prints `RAHUL S.` (first name plus surname initial), whereas BRD R15 and R16 collect only the guest's first name. Should ordering screens collect an optional surname initial to support this sticker format (and help tell duplicate first names apart per R22)?
- **Reason for Clarification:** Clarifies whether an optional surname initial field is required at order entry to match the sticker layout.

#### 35. [Newly Identified] Short Cafe Codes and Timestamp Meaning on Drink Stickers
- **Source Document:** `KettleCrumb_document_formats.pdf`
- **Page / Element:** Page 1 (Drink Sticker) – `Order 09:07  KP` field
- **Question:** Page 1 shows a 24-hour time (`09:07`) and cafe code (`KP`). Please confirm the exact short cafe codes to print for the other four cafes (for example, `BAN`, `KOT`, `VMN`, `AUN`) and whether `09:07` represents order-paid time.
- **Reason for Clarification:** Ensures consistent cafe identification and timestamp meaning across all five cafes.

#### 36. [Newly Identified] Showing Table Number on Table-QR Drink Stickers
- **Source Document:** `KettleCrumb_document_formats.pdf`
- **Page / Element:** Page 1 (Drink Sticker) – Header / Order line vs Page 2 (`Table / Name`)
- **Question:** Unlike the Kitchen Food Slip (Page 2), the Drink Sticker (Page 1) has no table number field. For table-QR orders at Koregaon Park and Viman Nagar, should the Drink Sticker also display the table number?
- **Reason for Clarification:** Helps servers and baristas match table-QR drinks to the correct table.

#### 37. [Newly Identified] Allergen Callout Labels in Drink Sticker `Note` Column
- **Source Document:** `KettleCrumb_document_formats.pdf`; `KettleCrumb-BRD-v1.0.pdf`
- **Page / Element:** Page 1 (Drink Sticker) – `Note` column (`** DAIRY FREE **`) vs BRD R8, R20
- **Question:** Page 1 displays `** DAIRY FREE **` in the `Note` column next to `Oat milk`. Please confirm the exact labels to print in the `Note` column for other allergen-removing choices (such as `Almond milk`, `Soy milk`, `Lactose-free`, `No nuts`) and whether base item allergens should also be flagged if not removed.
- **Reason for Clarification:** Standardises allergen callouts on cup stickers to match bar screen warnings.

#### 38. [Newly Identified] Counter Order Formatting in Food Slip `Table / Name` Field
- **Source Document:** `KettleCrumb_document_formats.pdf`; `KettleCrumb-BRD-v1.0.pdf`
- **Page / Element:** Page 2 (Food Slip) – `Table / Name: T-4 / Neha` field; BRD Section 7.4 (R15, R16) & Section 9
- **Question:** Page 2 shows `T-4 / Neha` (with a `T-` prefix for table 4), whereas counter orders do not capture a table number by default. What should print in the `Table / Name` field for counter orders (for example, `Counter / Neha` or just `Neha`), and is `T-<number>` standard for all table-QR orders?
- **Reason for Clarification:** Ensures consistent identification across table-QR orders and counter orders.

#### 39. [Newly Identified] Food Slip Choices (`Add egg`, `Warm`) and Bakery Routing Conflicts with Excel
- **Source Document:** `KettleCrumb_document_formats.pdf`; `KC_ITEMS_MODIFIERS_10DEC.xlsx`
- **Page / Element:** Page 2 (Food Slip) – `Item` and `Choices` table (`Avocado Toast` / `Add egg`; `Butter Croissant` / `Warm`) vs Excel `ITEMS` & `MODIFIERS`
- **Question:** Page 2 shows `Avocado Toast` with `Add egg` and `Butter Croissant` with `Warm`. However, in `KC_ITEMS_MODIFIERS_10DEC.xlsx`, `Avocado Toast` (`KC293`, `MODIFIERS` Rows 420–421) has no `Add egg` option, `Warm` does not appear anywhere in `MODIFIERS`, and `Butter Croissant` (`KC278`, `ITEMS` Row 69) is assigned to `Bakery Display` rather than `Kitchen`. Should `Add egg` be added to `Avocado Toast`, should `Warm` be added as a modifier for bakery items, and should warmed bakery items route to the Kitchen screen/slip?
- **Reason for Clarification:** Resolves direct contradictions between the sample Kitchen Food Slip and the Menu Excel workbook.

#### 40. [Newly Identified] Adding an Allergen Warning Column or Note to the Food Slip
- **Source Document:** `KettleCrumb_document_formats.pdf`
- **Page / Element:** Page 2 (Food Slip) – Table columns vs Page 1 (`Note` column)
- **Question:** Unlike the Drink Sticker (Page 1), the Food Slip (Page 2) has no `Note` or allergen column. Should an allergen warning column or note be added to the Food Slip for choices such as `Gluten-free bread` or `no nuts`?
- **Reason for Clarification:** Ensures kitchen food slips highlight allergen-removing choices with the same clarity as bar drink stickers.

#### 41. [Newly Identified] `Made by` Line and Blank Padding Rows on 80 mm Thermal Food Slips
- **Source Document:** `KettleCrumb_document_formats.pdf`
- **Page / Element:** Page 2 (Food Slip) – `Made by` line and blank table rows
- **Question:** Is the `Made by` line at the bottom intended to stay blank for handwritten kitchen initials when the screen is down, and should blank padding rows in the item table be omitted on actual 80 mm thermal printouts?
- **Reason for Clarification:** Confirms print layout expectations and avoids wasting thermal receipt paper.
