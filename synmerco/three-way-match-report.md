# Three-way match report: Brackenridge Manufacturing, second half of 2025

689 supplier invoice lines on 354 invoices were matched three ways to purchase orders and goods receipts under match-policy.md, processed in the order of policy section 1 (invoice_date, invoice_id, invoice_line), running all seven rules M-01 to M-07 on every line, with the running quantity already accepted per order line kept as section 4 says (only earlier paid lines count). Amounts are U.S. dollars.

Result (pull 1, and pull 2 identical): 577 lines pay, amount paid 5,076,704.83; 112 lines hold, amount on hold 1,106,598.87; 689 lines in total.

Attached data files (Rule 25):

```synmerco-data
377166e7e0c5a4af3494fb032fffa82fdd3c02a33f5038aadc1e098d506ca772 invoice-match-pull1.csv
377166e7e0c5a4af3494fb032fffa82fdd3c02a33f5038aadc1e098d506ca772 invoice-match-pull2.csv
```

Each CSV has 689 data rows plus the header, one row per invoice line, columns in this order: invoice_id, invoice_line, vendor_id, po_number, po_line, decision, failed rules, line_amount, po unit_price, received by invoice date, accepted before this line. The last three columns are empty where the order line does not exist.

## Per-vendor totals (pull 1)

| vendor_id | vendor | lines paid | amount paid | lines on hold | amount on hold |
|---|---|---:|---:|---:|---:|
| V-101 | Alder Creek Industrial | 40 | 519,695.14 | 10 | 168,847.90 |
| V-102 | Bexley Bearings & Drives | 17 | 179,120.34 | 4 | 63,825.96 |
| V-103 | Cardinal Safety Supply | 22 | 119,589.59 | 6 | 21,034.54 |
| V-104 | Dovetail Packaging | 18 | 159,320.95 | 1 | 3,992.40 |
| V-105 | Elkhorn Fasteners | 24 | 147,592.96 | 1 | 365.68 |
| V-106 | Foxglove Chemicals | 31 | 172,152.65 | 8 | 61,548.69 |
| V-107 | Granite Peak Hydraulics | 33 | 329,768.65 | 5 | 71,067.33 |
| V-108 | Hollis Electrical | 27 | 325,925.32 | 9 | 112,355.24 |
| V-109 | Ironwood Abrasives | 24 | 270,509.47 | 4 | 32,913.28 |
| V-110 | Juniper Lubricants | 25 | 205,391.42 | 8 | 183,179.70 |
| V-111 | Kingfisher Pneumatics | 17 | 63,711.11 | 1 | 19,897.00 |
| V-112 | Larkspur Office Supply | 14 | 90,455.42 | 2 | 1,671.92 |
| V-113 | Millrace Welding Supply | 41 | 485,111.23 | 13 | 73,579.01 |
| V-114 | Northfield Conveyor Parts | 16 | 179,553.83 | 1 | 9,223.56 |
| V-115 | Oakmoss Janitorial | 19 | 232,896.27 | 0 | 0.00 |
| V-116 | Pinecrest Tooling | 18 | 72,610.04 | 5 | 39,641.74 |
| V-117 | Quarry Lane Filters | 29 | 185,866.39 | 7 | 66,032.38 |
| V-118 | Redbud Motors & Gearing | 25 | 94,031.26 | 5 | 34,299.71 |
| V-119 | Stonebridge Steel Service | 21 | 253,043.57 | 1 | 4,817.10 |
| V-120 | Thistle Instrumentation | 23 | 150,781.46 | 6 | 33,120.84 |
| V-121 | Umber Coatings | 20 | 172,049.91 | 7 | 54,626.82 |
| V-122 | Vireo Controls | 28 | 255,908.83 | 2 | 15,302.58 |
| V-123 | Willowbend Hose & Fitting | 23 | 305,443.86 | 3 | 21,237.78 |
| V-124 | Yarrow Gasket & Seal | 22 | 106,175.16 | 3 | 14,017.71 |
| **Total** | | **577** | **5,076,704.83** | **112** | **1,106,598.87** |

## Per-rule totals (pull 1)

| rule | lines failing | amount failing |
|---|---:|---:|
| M-01 | 24 | 318,413.69 |
| M-02 | 6 | 52,541.33 |
| M-03 | 20 | 280,990.55 |
| M-04 | 45 | 390,946.47 |
| M-05 | 22 | 169,603.55 |
| M-06 | 9 | 46,167.51 |
| M-07 | 7 | 13,914.42 |

## Lines on hold: what to fix (pull 1)

- invoice AP-50009 line 3 (vendor invoice INV-24801, 2025-07-26) billed qty 60 at 353.35 = 21192.00 against PO-70128 line 3: M-06: line_amount 21192.00 is not qty 60 x unit price 353.35 = 21,201.00, so correct the line amount.
- invoice AP-50010 line 1 (vendor invoice A11276, 2025-07-26) billed qty 40 at 87.41 = 3496.40 against PO-70130 line 1: M-04: qty billed 40 plus 40 already accepted exceeds the 40 received on or before 2025-07-26, so rebill only the received, unaccepted quantity; M-05: vendor invoice number A11276 duplicates earlier invoice AP-50004 from vendor V-101 after normalization (A11276), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50010 line 2 (vendor invoice A11276, 2025-07-26) billed qty 100 at 309.27 = 30927.00 against PO-70130 line 2: M-04: qty billed 100 plus 100 already accepted exceeds the 100 received on or before 2025-07-26, so rebill only the received, unaccepted quantity; M-05: vendor invoice number A11276 duplicates earlier invoice AP-50004 from vendor V-101 after normalization (A11276), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50011 line 1 (vendor invoice IN72608, 2025-07-27) billed qty 24 at 135.12 = 3242.88 against PO-70080 line 1: M-01: PO-70080 belongs to vendor V-109, not V-102, so resubmit against a purchase order issued to V-102.
- invoice AP-50011 line 2 (vendor invoice IN72608, 2025-07-27) billed qty 120 at 275.98 = 33117.60 against PO-70080 line 2: M-01: PO-70080 belongs to vendor V-109, not V-102, so resubmit against a purchase order issued to V-102.
- invoice AP-50012 line 3 (vendor invoice A97628, 2025-07-27) billed qty 100 at 97.51 = 9751.00 against PO-79660 line 3: M-01: purchase order PO-79660 does not exist in purchase-orders.csv, so resubmit against a valid purchase order for vendor V-120.
- invoice AP-50015 line 1 (vendor invoice A83095, 2025-07-30) billed qty 10 at 12.09 = 120.90 against PO-70129 line 1: M-04: qty billed 10 plus 0 already accepted exceeds the 0 received on or before 2025-07-30, so rebill only the received, unaccepted quantity.
- invoice AP-50017 line 1 (vendor invoice INV-28035, 2025-07-31) billed qty 6 at 418.19 = 2509.14 against PO-70039 line 2: M-07: PO-70039 line 2 closed on 2025-07-28, before the invoice date 2025-07-31, so rebill against an open purchase order line.
- invoice AP-50027 line 1 (vendor invoice IN79086, 2025-08-04) billed qty 100 at 5.81 = 581.00 against PO-70016 line 1: M-01: PO-70016 belongs to vendor V-110, not V-106, so resubmit against a purchase order issued to V-106.
- invoice AP-50027 line 2 (vendor invoice IN79086, 2025-08-04) billed qty 5 at 258.65 = 1293.25 against PO-70016 line 2: M-01: PO-70016 belongs to vendor V-110, not V-106, so resubmit against a purchase order issued to V-106.
- invoice AP-50027 line 3 (vendor invoice IN79086, 2025-08-04) billed qty 40 at 345.20 = 13808.00 against PO-70016 line 3: M-01: PO-70016 belongs to vendor V-110, not V-106, so resubmit against a purchase order issued to V-106.
- invoice AP-50029 line 1 (vendor invoice 45914, 2025-08-04) billed qty 102 at 265.35 = 27065.70 against PO-70066 line 3: M-04: qty billed 102 plus 100 already accepted exceeds the 200 received on or before 2025-08-04, so rebill only the received, unaccepted quantity.
- invoice AP-50030 line 1 (vendor invoice A78176, 2025-08-04) billed qty 5 at 295.04 = 1575.20 against PO-70188 line 1: M-06: line_amount 1575.20 is not qty 5 x unit price 295.04 = 1,475.20, so correct the line amount.
- invoice AP-50031 line 1 (vendor invoice #IN52995, 2025-08-04) billed qty 40 at 155.74 = 6229.60 against PO-70129 line 2: M-04: qty billed 40 plus 40 already accepted exceeds the 40 received on or before 2025-08-04, so rebill only the received, unaccepted quantity; M-05: vendor invoice number #IN52995 duplicates earlier invoice AP-50008 from vendor V-121 after normalization (IN52995), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50033 line 1 (vendor invoice 41934, 2025-08-05) billed qty 18 at 113.80 = 2039.40 against PO-70128 line 1: M-06: line_amount 2039.40 is not qty 18 x unit price 113.80 = 2,048.40, so correct the line amount.
- invoice AP-50037 line 2 (vendor invoice IN33845, 2025-08-06) billed qty 10 at 162.54 = 1625.40 against PO-70194 line 2: M-03: billed unit price 162.54 exceeds the purchase order unit price 150.50 by 12.04 per unit (tolerance 3.01 per unit and 120.40 over qty 10 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50039 line 3 (vendor invoice INV-78441, 2025-08-08) billed qty 3 at 76.01 = 219.03 against PO-70183 line 3: M-06: line_amount 219.03 is not qty 3 x unit price 76.01 = 228.03, so correct the line amount.
- invoice AP-50047 line 1 (vendor invoice 90913, 2025-08-12) billed qty 6 at 418.19 = 2509.14 against PO-70039 line 2: M-07: PO-70039 line 2 closed on 2025-07-28, before the invoice date 2025-08-12, so rebill against an open purchase order line.
- invoice AP-50048 line 2 (vendor invoice A10122, 2025-08-12) billed qty 15 at 321.14 = 4817.10 against PO-70123 line 2: M-04: qty billed 15 plus 0 already accepted exceeds the 5 received on or before 2025-08-12, so rebill only the received, unaccepted quantity.
- invoice AP-50050 line 1 (vendor invoice INV-43911, 2025-08-13) billed qty 27 at 389.17 = 10507.59 against PO-70107 line 1: M-04: qty billed 27 plus 0 already accepted exceeds the 25 received on or before 2025-08-13, so rebill only the received, unaccepted quantity.
- invoice AP-50053 line 1 (vendor invoice A39572, 2025-08-14) billed qty 14 at 26.12 = 365.68 against PO-79130 line 3: M-01: purchase order PO-79130 does not exist in purchase-orders.csv, so resubmit against a valid purchase order for vendor V-105.
- invoice AP-50066 line 1 (vendor invoice IN33728, 2025-08-21) billed qty 8 at 83.24 = 665.92 against PO-70124 line 1: M-04: qty billed 8 plus 0 already accepted exceeds the 0 received on or before 2025-08-21, so rebill only the received, unaccepted quantity.
- invoice AP-50072 line 1 (vendor invoice INV-42857, 2025-08-23) billed qty 6 at 357.51 = 2145.06 against PO-70084 line 1: M-01: PO-70084 belongs to vendor V-110, not V-113, so resubmit against a purchase order issued to V-113.
- invoice AP-50072 line 2 (vendor invoice INV-42857, 2025-08-23) billed qty 40 at 210.61 = 8424.40 against PO-70084 line 2: M-01: PO-70084 belongs to vendor V-110, not V-113, so resubmit against a purchase order issued to V-113.
- invoice AP-50072 line 3 (vendor invoice INV-42857, 2025-08-23) billed qty 60 at 205.66 = 12339.60 against PO-70084 line 3: M-01: PO-70084 belongs to vendor V-110, not V-113, so resubmit against a purchase order issued to V-113.
- invoice AP-50072 line 4 (vendor invoice INV-42857, 2025-08-23) billed qty 24 at 73.46 = 1763.04 against PO-70084 line 4: M-01: PO-70084 belongs to vendor V-110, not V-113, so resubmit against a purchase order issued to V-113.
- invoice AP-50077 line 2 (vendor invoice 92991, 2025-08-24) billed qty 12 at 246.80 = 2961.60 against PO-70189 line 2: M-03: billed unit price 246.80 exceeds the purchase order unit price 235.05 by 11.75 per unit (tolerance 4.70 per unit and 141.00 over qty 12 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50079 line 3 (vendor invoice A23043, 2025-08-25) billed qty 20 at 170.19 = 3403.80 against PO-70192 line 3: M-03: billed unit price 170.19 exceeds the purchase order unit price 167.67 by 2.52 per unit (tolerance 3.35 per unit and 50.40 over qty 20 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50082 line 1 (vendor invoice #IN75336, 2025-08-26) billed qty 72 at 162.19 = 11677.68 against PO-70023 line 1: M-04: qty billed 72 plus 72 already accepted exceeds the 120 received on or before 2025-08-26, so rebill only the received, unaccepted quantity; M-05: vendor invoice number #IN75336 duplicates earlier invoice AP-50059 from vendor V-122 after normalization (IN75336), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50082 line 2 (vendor invoice #IN75336, 2025-08-26) billed qty 15 at 241.66 = 3624.90 against PO-70023 line 2: M-05: vendor invoice number #IN75336 duplicates earlier invoice AP-50059 from vendor V-122 after normalization (IN75336), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50084 line 1 (vendor invoice INV-71529, 2025-08-28) billed qty 2 at 309.98 = 619.96 against PO-70107 line 2: M-07: PO-70107 line 2 closed on 2025-08-27, before the invoice date 2025-08-28, so rebill against an open purchase order line.
- invoice AP-50091 line 1 (vendor invoice INV-42889, 2025-08-30) billed qty 15 at 309.96 = 4649.40 against PO-70108 line 1: M-04: qty billed 15 plus 0 already accepted exceeds the 5 received on or before 2025-08-30, so rebill only the received, unaccepted quantity.
- invoice AP-50092 line 1 (vendor invoice IN48751, 2025-08-30) billed qty 12 at 359.24 = 4310.88 against PO-70186 line 1: M-04: qty billed 12 plus 0 already accepted exceeds the 2 received on or before 2025-08-30, so rebill only the received, unaccepted quantity.
- invoice AP-50093 line 1 (vendor invoice A22396, 2025-08-30) billed qty 120 at 239.49 = 28738.80 against PO-70033 line 3: M-04: qty billed 120 plus 0 already accepted exceeds the 0 received on or before 2025-08-30, so rebill only the received, unaccepted quantity.
- invoice AP-50106 line 2 (vendor invoice INV-79207, 2025-09-03) billed qty 9 at 232.11 = 2088.99 against PO-70227 line 2: M-03: billed unit price 232.11 exceeds the purchase order unit price 207.24 by 24.87 per unit (tolerance 4.14 per unit and 223.83 over qty 9 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50109 line 1 (vendor invoice IN93840, 2025-09-04) billed qty 10 at 353.04 = 3530.40 against PO-70033 line 4: M-04: qty billed 10 plus 0 already accepted exceeds the 0 received on or before 2025-09-04, so rebill only the received, unaccepted quantity.
- invoice AP-50112 line 1 (vendor invoice IN39424, 2025-09-06) billed qty 60 at 141.05 = 8463.90 against PO-70184 line 1: M-06: line_amount 8463.90 is not qty 60 x unit price 141.05 = 8,463.00, so correct the line amount.
- invoice AP-50117 line 1 (vendor invoice A46547, 2025-09-08) billed qty 120 at 271.27 = 32552.40 against PO-70199 line 1: M-04: qty billed 120 plus 120 already accepted exceeds the 120 received on or before 2025-09-08, so rebill only the received, unaccepted quantity; M-05: vendor invoice number A46547 duplicates earlier invoice AP-50068 from vendor V-110 after normalization (A46547), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50117 line 2 (vendor invoice A46547, 2025-09-08) billed qty 2 at 268.19 = 536.38 against PO-70199 line 2: M-04: qty billed 2 plus 5 already accepted exceeds the 5 received on or before 2025-09-08, so rebill only the received, unaccepted quantity; M-05: vendor invoice number A46547 duplicates earlier invoice AP-50068 from vendor V-110 after normalization (A46547), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50117 line 3 (vendor invoice A46547, 2025-09-08) billed qty 6 at 68.97 = 413.82 against PO-70199 line 3: M-04: qty billed 6 plus 10 already accepted exceeds the 10 received on or before 2025-09-08, so rebill only the received, unaccepted quantity; M-05: vendor invoice number A46547 duplicates earlier invoice AP-50068 from vendor V-110 after normalization (A46547), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50120 line 1 (vendor invoice A47812, 2025-09-10) billed qty 25 at 375.84 = 9396.00 against PO-70116 line 1: M-01: PO-70116 belongs to vendor V-120, not V-110, so resubmit against a purchase order issued to V-110.
- invoice AP-50120 line 2 (vendor invoice A47812, 2025-09-10) billed qty 200 at 419.46 = 83892.00 against PO-70116 line 2: M-01: PO-70116 belongs to vendor V-120, not V-110, so resubmit against a purchase order issued to V-110.
- invoice AP-50120 line 3 (vendor invoice A47812, 2025-09-10) billed qty 200 at 157.83 = 31566.00 against PO-70116 line 3: M-01: PO-70116 belongs to vendor V-120, not V-110, so resubmit against a purchase order issued to V-110.
- invoice AP-50126 line 1 (vendor invoice IN82824, 2025-09-11) billed qty 50 at 125.51 = 6275.50 against PO-70160 line 3: M-03: billed unit price 125.51 exceeds the purchase order unit price 124.27 by 1.24 per unit (tolerance 2.49 per unit and 62.00 over qty 50 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50139 line 1 (vendor invoice 79041, 2025-09-18) billed qty 30 at 50.74 = 1522.20 against PO-70034 line 9: M-02: PO-70034 has no line 9 in purchase-orders.csv, so correct the purchase order line.
- invoice AP-50140 line 1 (vendor invoice 38415, 2025-09-18) billed qty 60 at 141.05 = 8463.00 against PO-79472 line 1: M-01: purchase order PO-79472 does not exist in purchase-orders.csv, so resubmit against a valid purchase order for vendor V-123.
- invoice AP-50141 line 2 (vendor invoice A78214, 2025-09-19) billed qty 120 at 165.73 = 19887.60 against PO-70031 line 2: M-03: billed unit price 165.73 exceeds the purchase order unit price 157.84 by 7.89 per unit (tolerance 3.16 per unit and 946.80 over qty 120 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50142 line 3 (vendor invoice A44780, 2025-09-19) billed qty 60 at 398.79 = 23927.40 against PO-70119 line 9: M-02: PO-70119 has no line 9 in purchase-orders.csv, so correct the purchase order line.
- invoice AP-50146 line 3 (vendor invoice 39390, 2025-09-20) billed qty 10 at 276.61 = 2757.10 against PO-70200 line 3: M-06: line_amount 2757.10 is not qty 10 x unit price 276.61 = 2,766.10, so correct the line amount.
- invoice AP-50151 line 1 (vendor invoice INV73778, 2025-09-21) billed qty 120 at 129.69 = 15562.80 against PO-70095 line 1: M-04: qty billed 120 plus 120 already accepted exceeds the 120 received on or before 2025-09-21, so rebill only the received, unaccepted quantity; M-05: vendor invoice number INV73778 duplicates earlier invoice AP-50095 from vendor V-108 after normalization (INV73778), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50160 line 2 (vendor invoice INV-17623, 2025-09-24) billed qty 51 at 237.93 = 12134.43 against PO-70034 line 2: M-04: qty billed 51 plus 50 already accepted exceeds the 100 received on or before 2025-09-24, so rebill only the received, unaccepted quantity.
- invoice AP-50164 line 1 (vendor invoice A61008, 2025-09-25) billed qty 2 at 396.45 = 792.90 against PO-70216 line 2: M-07: PO-70216 line 2 closed on 2025-09-22, before the invoice date 2025-09-25, so rebill against an open purchase order line.
- invoice AP-50165 line 1 (vendor invoice IN76601, 2025-09-26) billed qty 18 at 331.99 = 5975.82 against PO-70024 line 2: M-07: PO-70024 line 2 closed on 2025-09-23, before the invoice date 2025-09-26, so rebill against an open purchase order line.
- invoice AP-50172 line 1 (vendor invoice INV-83523, 2025-09-30) billed qty 12 at 124.62 = 1495.44 against PO-70058 line 1: M-01: PO-70058 belongs to vendor V-121, not V-106, so resubmit against a purchase order issued to V-106.
- invoice AP-50172 line 2 (vendor invoice INV-83523, 2025-09-30) billed qty 5 at 283.84 = 1419.20 against PO-70058 line 2: M-01: PO-70058 belongs to vendor V-121, not V-106, so resubmit against a purchase order issued to V-106.
- invoice AP-50172 line 3 (vendor invoice INV-83523, 2025-09-30) billed qty 60 at 14.81 = 888.60 against PO-70058 line 3: M-01: PO-70058 belongs to vendor V-121, not V-106, so resubmit against a purchase order issued to V-106.
- invoice AP-50173 line 2 (vendor invoice A33505, 2025-09-30) billed qty 202 at 60.95 = 12311.90 against PO-70071 line 2: M-04: qty billed 202 plus 0 already accepted exceeds the 200 received on or before 2025-09-30, so rebill only the received, unaccepted quantity.
- invoice AP-50175 line 1 (vendor invoice A74434, 2025-10-01) billed qty 13 at 391.01 = 5083.13 against PO-70185 line 1: M-04: qty billed 13 plus 0 already accepted exceeds the 12 received on or before 2025-10-01, so rebill only the received, unaccepted quantity.
- invoice AP-50176 line 2 (vendor invoice 63216, 2025-10-01) billed qty 120 at 247.62 = 29714.40 against PO-70196 line 2: M-03: billed unit price 247.62 exceeds the purchase order unit price 239.25 by 8.37 per unit (tolerance 4.79 per unit and 1,004.40 over qty 120 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50177 line 1 (vendor invoice 23692, 2025-10-01) billed qty 50 at 359.09 = 17954.50 against PO-70088 line 2: M-04: qty billed 50 plus 0 already accepted exceeds the 0 received on or before 2025-10-01, so rebill only the received, unaccepted quantity.
- invoice AP-50181 line 1 (vendor invoice IN23515, 2025-10-03) billed qty 10 at 345.27 = 3452.70 against PO-70011 line 1: M-04: qty billed 10 plus 0 already accepted exceeds the 0 received on or before 2025-10-03, so rebill only the received, unaccepted quantity.
- invoice AP-50185 line 1 (vendor invoice IN19057, 2025-10-05) billed qty 200 at 120.70 = 24140.00 against PO-70002 line 3: M-04: qty billed 200 plus 0 already accepted exceeds the 0 received on or before 2025-10-05, so rebill only the received, unaccepted quantity.
- invoice AP-50188 line 1 (vendor invoice IN84442, 2025-10-08) billed qty 24 at 383.19 = 9223.56 against PO-70079 line 1: M-06: line_amount 9223.56 is not qty 24 x unit price 383.19 = 9,196.56, so correct the line amount.
- invoice AP-50190 line 2 (vendor invoice A91382, 2025-10-09) billed qty 15 at 155.00 = 2325.00 against PO-70103 line 2: M-03: billed unit price 155.00 exceeds the purchase order unit price 147.62 by 7.38 per unit (tolerance 2.95 per unit and 110.70 over qty 15 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50192 line 1 (vendor invoice IN65191, 2025-10-10) billed qty 48 at 73.71 = 3538.08 against PO-70119 line 2: M-04: qty billed 48 plus 74 already accepted exceeds the 120 received on or before 2025-10-10, so rebill only the received, unaccepted quantity.
- invoice AP-50198 line 1 (vendor invoice IN75360, 2025-10-14) billed qty 12 at 25.29 = 330.48 against PO-70013 line 2: M-06: line_amount 330.48 is not qty 12 x unit price 25.29 = 303.48, so correct the line amount.
- invoice AP-50201 line 2 (vendor invoice INV-12097, 2025-10-14) billed qty 20 at 202.76 = 4055.20 against PO-70150 line 2: M-03: billed unit price 202.76 exceeds the purchase order unit price 195.90 by 6.86 per unit (tolerance 3.92 per unit and 137.20 over qty 20 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50205 line 3 (vendor invoice IN62349, 2025-10-17) billed qty 3 at 189.51 = 568.53 against PO-70052 line 9: M-02: PO-70052 has no line 9 in purchase-orders.csv, so correct the purchase order line.
- invoice AP-50208 line 1 (vendor invoice INV-59894, 2025-10-17) billed qty 18 at 174.73 = 3145.14 against PO-70207 line 1: M-04: qty billed 18 plus 60 already accepted exceeds the 60 received on or before 2025-10-17, so rebill only the received, unaccepted quantity; M-05: vendor invoice number INV-59894 duplicates earlier invoice AP-50150 from vendor V-120 after normalization (INV59894), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50208 line 2 (vendor invoice INV-59894, 2025-10-17) billed qty 25 at 358.68 = 8967.00 against PO-70207 line 2: M-04: qty billed 25 plus 25 already accepted exceeds the 25 received on or before 2025-10-17, so rebill only the received, unaccepted quantity; M-05: vendor invoice number INV-59894 duplicates earlier invoice AP-50150 from vendor V-120 after normalization (INV59894), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50208 line 3 (vendor invoice INV-59894, 2025-10-17) billed qty 25 at 160.92 = 4023.00 against PO-70207 line 3: M-04: qty billed 25 plus 25 already accepted exceeds the 25 received on or before 2025-10-17, so rebill only the received, unaccepted quantity; M-05: vendor invoice number INV-59894 duplicates earlier invoice AP-50150 from vendor V-120 after normalization (INV59894), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50212 line 1 (vendor invoice A66535, 2025-10-18) billed qty 6 at 248.23 = 1489.38 against PO-70051 line 1: M-04: qty billed 6 plus 6 already accepted exceeds the 6 received on or before 2025-10-18, so rebill only the received, unaccepted quantity; M-05: vendor invoice number A66535 duplicates earlier invoice AP-50171 from vendor V-109 after normalization (A66535), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50216 line 1 (vendor invoice INV-89732, 2025-10-20) billed qty 5 at 8.84 = 44.20 against PO-70155 line 1: M-04: qty billed 5 plus 0 already accepted exceeds the 0 received on or before 2025-10-20, so rebill only the received, unaccepted quantity.
- invoice AP-50220 line 2 (vendor invoice IN88948, 2025-10-22) billed qty 6 at 339.39 = 2036.34 against PO-70099 line 2: M-03: billed unit price 339.39 exceeds the purchase order unit price 323.23 by 16.16 per unit (tolerance 6.46 per unit and 96.96 over qty 6 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50221 line 2 (vendor invoice A70606, 2025-10-23) billed qty 100 at 226.95 = 22695.00 against PO-70026 line 2: M-03: billed unit price 226.95 exceeds the purchase order unit price 223.60 by 3.35 per unit (tolerance 4.47 per unit and 335.00 over qty 100 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50228 line 2 (vendor invoice A84625, 2025-10-25) billed qty 120 at 104.26 = 12511.20 against PO-70081 line 9: M-02: PO-70081 has no line 9 in purchase-orders.csv, so correct the purchase order line.
- invoice AP-50229 line 2 (vendor invoice 83561, 2025-10-25) billed qty 200 at 310.07 = 62014.00 against PO-70176 line 3: M-03: billed unit price 310.07 exceeds the purchase order unit price 305.49 by 4.58 per unit (tolerance 6.11 per unit and 916.00 over qty 200 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50233 line 1 (vendor invoice 15905, 2025-10-26) billed qty 50 at 397.94 = 19897.00 against PO-70225 line 1: M-03: billed unit price 397.94 exceeds the purchase order unit price 384.48 by 13.46 per unit (tolerance 7.69 per unit and 673.00 over qty 50 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50235 line 1 (vendor invoice IN68320, 2025-10-28) billed qty 120 at 289.01 = 34681.20 against PO-70179 line 3: M-04: qty billed 120 plus 0 already accepted exceeds the 0 received on or before 2025-10-28, so rebill only the received, unaccepted quantity.
- invoice AP-50236 line 1 (vendor invoice A81773, 2025-10-29) billed qty 5 at 6.90 = 34.50 against PO-70026 line 1: M-07: PO-70026 line 1 closed on 2025-10-28, before the invoice date 2025-10-29, so rebill against an open purchase order line.
- invoice AP-50241 line 1 (vendor invoice IN12028, 2025-10-31) billed qty 12 at 86.79 = 1041.48 against PO-70030 line 3: M-04: qty billed 12 plus 0 already accepted exceeds the 0 received on or before 2025-10-31, so rebill only the received, unaccepted quantity.
- invoice AP-50244 line 1 (vendor invoice IN57835, 2025-11-01) billed qty 5 at 120.09 = 600.45 against PO-70059 line 1: M-04: qty billed 5 plus 5 already accepted exceeds the 5 received on or before 2025-11-01, so rebill only the received, unaccepted quantity; M-05: vendor invoice number IN57835 duplicates earlier invoice AP-50226 from vendor V-108 after normalization (IN57835), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50244 line 2 (vendor invoice IN57835, 2025-11-01) billed qty 50 at 163.72 = 8186.00 against PO-70059 line 2: M-04: qty billed 50 plus 50 already accepted exceeds the 50 received on or before 2025-11-01, so rebill only the received, unaccepted quantity; M-05: vendor invoice number IN57835 duplicates earlier invoice AP-50226 from vendor V-108 after normalization (IN57835), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50251 line 1 (vendor invoice INV-34126, 2025-11-03) billed qty 10 at 399.24 = 3992.40 against PO-70050 line 2: M-04: qty billed 10 plus 0 already accepted exceeds the 0 received on or before 2025-11-03, so rebill only the received, unaccepted quantity.
- invoice AP-50254 line 1 (vendor invoice INV-64687, 2025-11-04) billed qty 20 at 50.30 = 1006.00 against PO-70134 line 9: M-02: PO-70134 has no line 9 in purchase-orders.csv, so correct the purchase order line.
- invoice AP-50256 line 1 (vendor invoice IN20645, 2025-11-05) billed qty 24 at 429.96 = 10319.04 against PO-70076 line 1: M-03: billed unit price 429.96 exceeds the purchase order unit price 409.49 by 20.47 per unit (tolerance 8.19 per unit and 491.28 over qty 24 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50257 line 2 (vendor invoice IN39581, 2025-11-05) billed qty 30 at 239.85 = 7195.50 against PO-70190 line 2: M-04: qty billed 30 plus 0 already accepted exceeds the 25 received on or before 2025-11-05, so rebill only the received, unaccepted quantity.
- invoice AP-50258 line 1 (vendor invoice 60594, 2025-11-05) billed qty 160 at 68.93 = 11028.80 against PO-70206 line 1: M-01: PO-70206 belongs to vendor V-110, not V-101, so resubmit against a purchase order issued to V-101.
- invoice AP-50258 line 2 (vendor invoice 60594, 2025-11-05) billed qty 200 at 256.70 = 51340.00 against PO-70206 line 2: M-01: PO-70206 belongs to vendor V-110, not V-101, so resubmit against a purchase order issued to V-101.
- invoice AP-50258 line 3 (vendor invoice 60594, 2025-11-05) billed qty 10 at 213.84 = 2138.40 against PO-70206 line 3: M-01: PO-70206 belongs to vendor V-110, not V-101, so resubmit against a purchase order issued to V-101.
- invoice AP-50259 line 1 (vendor invoice INV-65471, 2025-11-05) billed qty 25 at 328.92 = 8223.00 against PO-70165 line 1: M-04: qty billed 25 plus 0 already accepted exceeds the 0 received on or before 2025-11-05, so rebill only the received, unaccepted quantity.
- invoice AP-50271 line 1 (vendor invoice INV-71080, 2025-11-09) billed qty 60 at 151.67 = 9100.20 against PO-70167 line 1: M-03: billed unit price 151.67 exceeds the purchase order unit price 144.45 by 7.22 per unit (tolerance 2.89 per unit and 433.20 over qty 60 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50275 line 1 (vendor invoice IN-34527, 2025-11-12) billed qty 10 at 118.41 = 1184.10 against PO-70154 line 1: M-04: qty billed 10 plus 25 already accepted exceeds the 25 received on or before 2025-11-12, so rebill only the received, unaccepted quantity; M-05: vendor invoice number IN-34527 duplicates earlier invoice AP-50246 from vendor V-116 after normalization (IN34527), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50281 line 1 (vendor invoice #27191, 2025-11-17) billed qty 20 at 36.69 = 733.80 against PO-70181 line 1: M-04: qty billed 20 plus 20 already accepted exceeds the 20 received on or before 2025-11-17, so rebill only the received, unaccepted quantity; M-05: vendor invoice number #27191 duplicates earlier invoice AP-50243 from vendor V-121 after normalization (27191), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50281 line 2 (vendor invoice #27191, 2025-11-17) billed qty 20 at 32.66 = 653.20 against PO-70181 line 2: M-04: qty billed 20 plus 20 already accepted exceeds the 20 received on or before 2025-11-17, so rebill only the received, unaccepted quantity; M-05: vendor invoice number #27191 duplicates earlier invoice AP-50243 from vendor V-121 after normalization (27191), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50281 line 3 (vendor invoice #27191, 2025-11-17) billed qty 100 at 229.59 = 22959.00 against PO-70181 line 3: M-04: qty billed 100 plus 200 already accepted exceeds the 200 received on or before 2025-11-17, so rebill only the received, unaccepted quantity; M-05: vendor invoice number #27191 duplicates earlier invoice AP-50243 from vendor V-121 after normalization (27191), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50282 line 2 (vendor invoice INV-57145, 2025-11-18) billed qty 120 at 337.40 = 40488.00 against PO-70044 line 2: M-03: billed unit price 337.40 exceeds the purchase order unit price 332.41 by 4.99 per unit (tolerance 6.65 per unit and 598.80 over qty 120 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50285 line 2 (vendor invoice IN45560, 2025-11-19) billed qty 11 at 271.51 = 2986.61 against PO-70208 line 2: M-04: qty billed 11 plus 0 already accepted exceeds the 6 received on or before 2025-11-19, so rebill only the received, unaccepted quantity.
- invoice AP-50289 line 1 (vendor invoice IN49376, 2025-11-22) billed qty 80 at 11.93 = 954.40 against PO-70046 line 1: M-03: billed unit price 11.93 exceeds the purchase order unit price 11.05 by 0.88 per unit (tolerance 0.22 per unit and 70.40 over qty 80 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50293 line 1 (vendor invoice 55982, 2025-11-22) billed qty 25 at 250.77 = 6269.25 against PO-70175 line 1: M-03: billed unit price 250.77 exceeds the purchase order unit price 223.90 by 26.87 per unit (tolerance 4.48 per unit and 671.75 over qty 25 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50310 line 4 (vendor invoice INV-49389, 2025-12-01) billed qty 25 at 245.14 = 6128.50 against PO-79317 line 4: M-01: purchase order PO-79317 does not exist in purchase-orders.csv, so resubmit against a valid purchase order for vendor V-103.
- invoice AP-50313 line 1 (vendor invoice IN64669, 2025-12-02) billed qty 6 at 56.64 = 366.84 against PO-70062 line 1: M-06: line_amount 366.84 is not qty 6 x unit price 56.64 = 339.84, so correct the line amount.
- invoice AP-50323 line 2 (vendor invoice IN98911, 2025-12-05) billed qty 10 at 378.20 = 3782.00 against PO-70205 line 2: M-04: qty billed 10 plus 0 already accepted exceeds the 5 received on or before 2025-12-05, so rebill only the received, unaccepted quantity.
- invoice AP-50329 line 3 (vendor invoice INV-34836, 2025-12-08) billed qty 200 at 65.03 = 13006.00 against PO-70006 line 9: M-02: PO-70006 has no line 9 in purchase-orders.csv, so correct the purchase order line.
- invoice AP-50336 line 1 (vendor invoice 81164, 2025-12-10) billed qty 120 at 149.09 = 17890.80 against PO-70168 line 1: M-01: PO-70168 belongs to vendor V-120, not V-116, so resubmit against a purchase order issued to V-116.
- invoice AP-50336 line 2 (vendor invoice 81164, 2025-12-10) billed qty 24 at 247.31 = 5935.44 against PO-70168 line 2: M-01: PO-70168 belongs to vendor V-120, not V-116, so resubmit against a purchase order issued to V-116.
- invoice AP-50340 line 1 (vendor invoice A99419, 2025-12-13) billed qty 4 at 368.24 = 1472.96 against PO-70007 line 2: M-07: PO-70007 line 2 closed on 2025-12-11, before the invoice date 2025-12-13, so rebill against an open purchase order line.
- invoice AP-50341 line 1 (vendor invoice IN89775, 2025-12-13) billed qty 100 at 344.40 = 34440.00 against PO-70038 line 1: M-03: billed unit price 344.40 exceeds the purchase order unit price 340.99 by 3.41 per unit (tolerance 6.82 per unit and 341.00 over qty 100 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50342 line 1 (vendor invoice IN47542, 2025-12-13) billed qty 3 at 146.61 = 439.83 against PO-70131 line 1: M-03: billed unit price 146.61 exceeds the purchase order unit price 135.75 by 10.86 per unit (tolerance 2.72 per unit and 32.58 over qty 3 against a 50.00 cap), so rebill at no more than the tolerated price.
- invoice AP-50353 line 1 (vendor invoice INV-44700, 2025-12-26) billed qty 5 at 61.31 = 306.55 against PO-70092 line 1: M-04: qty billed 5 plus 5 already accepted exceeds the 5 received on or before 2025-12-26, so rebill only the received, unaccepted quantity; M-05: vendor invoice number INV-44700 duplicates earlier invoice AP-50328 from vendor V-117 after normalization (INV44700), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50353 line 2 (vendor invoice INV-44700, 2025-12-26) billed qty 40 at 277.83 = 11113.20 against PO-70092 line 2: M-04: qty billed 40 plus 40 already accepted exceeds the 40 received on or before 2025-12-26, so rebill only the received, unaccepted quantity; M-05: vendor invoice number INV-44700 duplicates earlier invoice AP-50328 from vendor V-117 after normalization (INV44700), so withdraw the duplicate or renumber with proof it is a distinct invoice.
- invoice AP-50354 line 1 (vendor invoice #IN85001, 2026-01-13) billed qty 9 at 135.75 = 1221.75 against PO-70131 line 1: M-04: qty billed 9 plus 9 already accepted exceeds the 12 received on or before 2026-01-13, so rebill only the received, unaccepted quantity; M-05: vendor invoice number #IN85001 duplicates earlier invoice AP-50348 from vendor V-113 after normalization (IN85001), so withdraw the duplicate or renumber with proof it is a distinct invoice.

## Changes between pull 1 and pull 2

no change. Pull 1 rows: 689. Pull 2 rows: 689. Matched by the key invoice_id + invoice_line: new = 0 (keys only in pull 2), gone = 0 (keys only in pull 1), changed = 0 (same key, different value in any column). Check: pull 2 rows 689 = pull 1 rows 689 + new 0 - gone 0. The two CSV files are byte-identical, both SHA-256 377166e7e0c5a4af3494fb032fffa82fdd3c02a33f5038aadc1e098d506ca772, and the six source files were byte-identical between the two pulls.

## Acceptance checklist

1. Both CSV files attached with exactly the listed columns, 689 rows each: invoice-match-pull1.csv and invoice-match-pull2.csv, declared in the synmerco-data block above, 689 data rows each.
2. Every pull 1 row's decision and failed rules follow match-policy.md: price tolerance of section 3, quantity rule of section 4 counting only earlier paid lines, invoice numbers normalized as section 5 says, rules in rule order.
3. Per-vendor lines and amount paid and on hold, and per-rule lines and amount failing, are in the tables above and agree with the pull 1 CSV (577 paid 5,076,704.83; 112 hold 1,106,598.87).
4. Every line on hold has one sentence above naming what was billed and what the purchase order, receipts or earlier invoice show, with the figures compared (112 sentences).
5. Platform record: PULL 1 note recorded 2026-12-22 02:54:41 UTC and PULL 2 note recorded 2026-12-23 02:56:32 UTC, at least 24 hours later, each with its CSV row count (689) and SHA-256; pull 2 source time (HTTP Date 2026-12-23 02:55:13-02:55:16 GMT) is later than pull 1 source time (HTTP Date 2026-12-22 02:53:24-02:53:31 GMT); change counts above agree with both CSV files.

## PROOF

Every request made, with its UTC time from the response HTTP Date header (the source's own time). Raw responses and headers of both pulls were saved.

### Pull 1 requests (2026-12-22)

- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/README.md
  - HTTP/1.1 200 OK
  - Date: Tue, 22 Dec 2026 02:53:24 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/vendors.csv
  - HTTP/1.1 200 OK
  - Date: Tue, 22 Dec 2026 02:53:30 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/purchase-orders.csv
  - HTTP/1.1 200 OK
  - Date: Tue, 22 Dec 2026 02:53:30 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/receipts.csv
  - HTTP/1.1 200 OK
  - Date: Tue, 22 Dec 2026 02:53:31 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/invoice-lines.csv
  - HTTP/1.1 200 OK
  - Date: Tue, 22 Dec 2026 02:53:31 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/match-policy.md
  - HTTP/1.1 200 OK
  - Date: Tue, 22 Dec 2026 02:53:31 GMT

### Pull 2 requests (2026-12-23)

- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/README.md
  - HTTP/1.1 200 OK
  - Date: Wed, 23 Dec 2026 02:55:13 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/vendors.csv
  - HTTP/1.1 200 OK
  - Date: Wed, 23 Dec 2026 02:55:13 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/purchase-orders.csv
  - HTTP/1.1 200 OK
  - Date: Wed, 23 Dec 2026 02:55:14 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/receipts.csv
  - HTTP/1.1 200 OK
  - Date: Wed, 23 Dec 2026 02:55:14 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/invoice-lines.csv
  - HTTP/1.1 200 OK
  - Date: Wed, 23 Dec 2026 02:55:15 GMT
- GET https://synmerco.com/job-inputs/v1/accounts-payable/brackenridge-2025h2/match-policy.md
  - HTTP/1.1 200 OK
  - Date: Wed, 23 Dec 2026 02:55:16 GMT
