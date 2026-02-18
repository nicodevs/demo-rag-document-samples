---
title: "Returns Processing"
category: "warehouse"
tags: ["warehouse", "logistics"]
date: "2025-01-09"
author: "Warehouse Operations"
department: "Warehouse"
version: "1.0"
access_level: "private"
---

# Returns Processing

## Overview

Zonda's returns processing procedures ensure efficient, accurate handling of customer returns, vendor returns, and internal transfers. Proper returns management protects inventory accuracy, maintains customer satisfaction, and recovers product value when possible.

## Return Types and Categories

### Customer Returns (RMA - Return Merchandise Authorization)

**Reasons for Customer Returns:**
- Defective product or quality issues
- Wrong item shipped (Zonda error)
- Damaged in transit
- Customer ordering error
- Buyer's remorse or change of mind
- Warranty returns
- Overstock or discontinued by customer

### Vendor Returns (RTV - Return to Vendor)

**Reasons for Vendor Returns:**
- Defective product received
- Wrong item shipped by vendor
- Damaged during shipping
- Overshipment from vendor
- Obsolete inventory return authorization
- Product recall
- Vendor exchange or upgrade program

### Internal Returns

- Transfers between Zonda warehouse locations
- Manufacturing returns (assembled products to components)
- Customer accommodation exchanges (swap defective for new)

## Customer Return Authorization Process

### RMA Request and Approval

**Customer Initiates Return:**
1. Customer contacts Customer Service by phone, email, or web portal
2. Customer provides: Order number, items to return, reason for return
3. Customer Service verifies: Original purchase, return eligibility, return window

**Return Eligibility Rules:**
- Standard return period: 30 days from delivery
- Extended return period: 90 days for defective items
- Non-returnable items: Custom orders, clearance items (marked "final sale"), opened software
- Restocking fee: 15% for non-defective returns (customer error)

**RMA Creation:**
1. Customer Service creates RMA in system
2. RMA includes: RMA number, return reason code, disposition instructions
3. Customer receives: RMA number, return shipping label, return instructions
4. RMA logged in WMS for warehouse visibility

### Return Shipping Methods

**Prepaid Return Label (Zonda Responsibility):**
- Defective products
- Shipping errors by Zonda
- Quality issues
- Damaged in transit

**Customer Pays Return Shipping:**
- Customer ordering errors
- Buyer's remorse
- Change of mind
- Restocking fee applies

**Customer Choice of Carrier:**
- Customer may use preferred carrier
- Tracking number must be provided to Customer Service
- Insurance recommended for high-value items

## Receiving Customer Returns

### Return Receipt Process

1. **Package Arrival:**
   - Receiving associate identifies package as return (RMA label or marking)
   - Separate from regular receipts
   - Place in designated returns processing area
   - Scan tracking number or RMA barcode into WMS

2. **Initial Inspection:**
   - Verify RMA number matches package
   - Check for external damage
   - Photograph package exterior (documents condition as received)
   - Open package carefully (preserve contents and packing materials)

3. **Content Verification:**
   - Compare contents to RMA (items and quantities)
   - Verify serial numbers or lot numbers if tracked
   - Check for included accessories, manuals, packaging
   - Note any discrepancies (missing items, extra items)

4. **Condition Assessment:**
   - Inspect product physical condition
   - Test functionality (if testing equipment available)
   - Assign condition code: New, Like New, Used, Defective, Damaged, Unsellable
   - Photograph product showing condition
   - Document findings in WMS

### Return Condition Codes

**A - New/Unopened:**
- Original packaging intact and sealed
- No signs of use
- Fully resalable as new
- Return to stock at full value

**B - Like New/Opened:**
- Packaging opened but product unused
- Product in perfect condition
- May require repackaging
- Resalable with minor refurbishment

**C - Used/Good Condition:**
- Shows signs of use but fully functional
- Cosmetic imperfections (scratches, marks)
- All components present
- Resalable as open box or refurbished

**D - Defective:**
- Product does not function properly
- Manufacturing defect or damage
- Requires repair or return to vendor
- Not resalable without repair

**E - Damaged:**
- Physical damage rendering product unsellable
- Broken parts or components
- Salvage for parts or scrap
- Vendor claim or disposal

**F - Wrong Item:**
- Customer returned different product than authorized
- Cross-reference to identify actual item
- Contact customer to resolve

## Return Disposition

### Disposition Decision Matrix

Returns Coordinator determines disposition based on condition and return reason:

**Condition A or B + No Quality Issue:**
- **Action:** Return to stock (restocking)
- **Location:** Primary pick location or reserve storage
- **Timeline:** Same business day
- **Valuation:** Full inventory value

**Condition C + Functional:**
- **Action:** Rework/refurbish area
- **Location:** QC inspection area
- **Timeline:** Inspect and refurbish within 5 business days
- **Valuation:** Reduced value (70-90% of original)

**Condition D + Defective:**
- **Action:** Quarantine for vendor return or warranty claim
- **Location:** RTV staging area
- **Timeline:** Vendor RMA within 10 business days
- **Valuation:** Pending vendor credit

**Condition E + Damaged:**
- **Action:** Scrap or salvage
- **Location:** Disposal area
- **Timeline:** Dispose within 15 business days
- **Valuation:** Write-off or salvage value

**Condition F + Wrong Item:**
- **Action:** Contact customer; return to customer or re-receive
- **Location:** Hold area
- **Timeline:** Resolution within 3 business days
- **Valuation:** Per actual item received

### Restocking Process

For returns approved for restocking (Condition A or B):
1. Remove any RMA stickers or markings
2. Verify packaging is presentable (repackage if needed)
3. Inspect product one final time
4. Scan into inventory at assigned location
5. WMS updates inventory quantity
6. Item available for sale immediately

**Repackaging Standards:**
- Use original packaging if undamaged
- Substitute with new packaging if original damaged
- Ensure all components and documentation included
- Seal packages professionally
- Apply new "like new" sticker if opened

### Refurbishment Process

For returns requiring refurbishment:
1. QC technician inspects and tests product
2. Clean and restore cosmetic condition
3. Repair minor functional issues
4. Replace missing or damaged components
5. Repackage in open-box packaging
6. Apply refurbished label and grade sticker
7. Reduce price per refurbished pricing policy
8. Restock in refurbished inventory section

## Vendor Return Process (RTV)

### RTV Authorization

Returns Coordinator obtains vendor authorization:
1. Contact vendor with return request
2. Provide: Reason for return, quantity, PO number, date received
3. Vendor issues RMA number and return instructions
4. Confirm: Ship-to address, prepaid label availability, credit or replacement
5. Enter vendor RMA in WMS

### RTV Preparation

1. **Gather Products:**
   - Pull items from quarantine or storage
   - Verify quantities against vendor RMA
   - Include required documentation (original packing slip, defect description)

2. **Packaging:**
   - Use original vendor packaging if available
   - Ensure adequate protection for transit
   - Include vendor RMA paperwork inside package
   - Affix vendor's return shipping label

3. **Documentation:**
   - Complete vendor return form with: Vendor name, RMA number, items returned, reason codes
   - Obtain supervisor approval for returns over $500
   - Attach copies of original receiving documents
   - Photograph packaged return

### RTV Shipment

1. Tender to carrier (use vendor's preferred carrier)
2. Obtain tracking number and proof of shipment
3. Update WMS with tracking and ship date
4. Email vendor with RMA and tracking information
5. File RTV documents for follow-up

### Vendor Credit Tracking

Accounts Payable tracks vendor credits:
- Follow up if credit not received within 30 days
- Verify credit amount matches return value
- Resolve discrepancies with vendor
- Close RTV in WMS upon credit receipt

## Financial Processing

### Customer Refund Process

After return is received and dispositioned:

**Full Refund (Zonda Error, Defective):**
- Process refund to original payment method
- Refund amount: Full product cost + original shipping
- Timeline: Within 2 business days of receipt
- No restocking fee

**Standard Refund (Customer Error):**
- Process refund to original payment method
- Refund amount: Product cost minus restocking fee (15%)
- Return shipping not refunded
- Timeline: Within 5 business days of receipt

**Exchange:**
- No refund processed
- Ship replacement item at no additional charge
- If upgrade, customer pays difference
- If downgrade, customer receives credit

**Store Credit:**
- Issue store credit for full product value (no restocking fee)
- Credit code sent via email
- Valid for 12 months from issue date

### Restocking Fee Policy

Restocking fee (15%) applied when:
- Customer ordered wrong item
- Customer changed mind
- Non-defective return outside 30-day window (up to 90 days)

Restocking fee waived when:
- Product is defective
- Shipping error by Zonda
- Return due to Zonda's quality issue
- Premium customer status (VIP accounts)

### Inventory Adjustments

Returns impact inventory in WMS:
- **Restocked Returns:** Increase inventory quantity in active locations
- **Defective/Damaged:** Adjust to damaged goods account
- **RTV:** Reduce inventory; track in RTV account pending vendor credit
- **Disposed:** Write off inventory value to scrap expense

Finance reviews return adjustments monthly for accuracy.

## Return Analytics and Metrics

### Return Rate Tracking

Warehouse reports return metrics:
- **Overall Return Rate:** (Units returned / Units shipped) x 100 (Target: < 5%)
- **Return Rate by Product Category:** Identify problematic product lines
- **Return Rate by Reason Code:** Track defects, damages, shipping errors
- **Return Processing Cycle Time:** Days from receipt to disposition (Target: < 3 days)
- **Restocking Percentage:** Returns restocked vs. scrapped (Target: > 80%)

### Return Reason Analysis

Monthly review of return reasons:
- Identify quality issues requiring vendor corrective action
- Spot trends in shipping damage (packing improvements needed)
- Detect listing errors (wrong description or images)
- Find patterns in customer ordering errors (improve product information)

### Cost of Returns

Finance calculates return costs:
- Return shipping expense
- Labor for inspection and processing
- Refurbishment costs
- Inventory write-downs
- Restocking labor
- Total cost as % of revenue (Target: < 2%)

## Returns Quality Control

### Inspection Standards

QC inspector verifies:
- Return reason accurately documented
- Condition code properly assigned
- Disposition aligns with company policy
- Photos and documentation complete
- Serial/lot numbers recorded
- Inventory adjustments processed correctly

Random audit: 20% of returns undergo secondary inspection.

### Return Fraud Prevention

Watch for indicators of return fraud:
- Empty boxes or wrong items returned
- Used items returned as new repeatedly (same customer)
- High-value items returned without components
- Serial number mismatches
- Tampered or resealed packaging

**Suspected Fraud Protocol:**
1. Do not process refund immediately
2. Document evidence (photos, video)
3. Escalate to Returns Manager
4. Contact customer to resolve discrepancy
5. Deny refund if fraud confirmed
6. Flag customer account (restrict future returns if pattern)

## Warranty Returns

### In-Warranty Defective Returns

For products covered by manufacturer warranty:
1. Customer Service verifies warranty status (date of purchase, serial number)
2. Determine if repair or replacement per warranty terms
3. If replacement: Ship new unit; receive defective unit back
4. Process defective unit as vendor return (warranty claim)
5. Track warranty returns separately for vendor reimbursement

### Out-of-Warranty Returns

For products outside warranty period:
- Offer repair service (customer pays repair cost)
- Offer replacement at discounted price
- Customer may return for disposal (no refund)
- Evaluate trade-in or upgrade programs

## Returns Processing Efficiency

### Dedicated Returns Team

Returns processed by specialized team:
- Returns Coordinator (supervisor)
- Returns Associates (inspect and process)
- QC Inspectors (technical evaluation)
- RTV Specialist (vendor returns)

Benefits: Higher accuracy, faster processing, expertise in disposition decisions.

### Processing Timeline Standards

- **Receive to inspect:** Same business day
- **Inspect to disposition decision:** Within 1 business day
- **Disposition to restocking:** Same business day
- **Disposition to refund processing:** Within 2 business days
- **Total cycle time (receive to complete):** 3 business days average

### Continuous Improvement

Quarterly review of returns processes:
- Identify bottlenecks in workflow
- Update disposition guidelines based on trends
- Improve packaging to reduce return damages
- Enhance product descriptions to reduce ordering errors
- Collaborate with vendors to reduce defective shipments

## Safety and Compliance

### Hazmat Returns

Special handling for hazmat returns:
- Only certified associates handle hazmat returns
- Inspect packaging integrity (no leaks or damage)
- Store in hazmat area separate from regular returns
- Follow DOT regulations for re-shipment
- Dispose per environmental regulations if cannot return

### Product Recalls

For recalled products:
1. Identify recalled SKUs in inventory
2. Pull from all locations (active stock, returns, quarantine)
3. Segregate in designated recall area
4. Follow manufacturer's recall instructions
5. Track quantity and disposition
6. Submit for vendor credit or disposal

## Contact

Returns processing questions:
- Returns Coordinator: returns@zonda.com
- Customer refund status: customerservice@zonda.com
- Vendor return status: vendorreturns@zonda.com
- Return policy questions: returnpolicy@zonda.com
