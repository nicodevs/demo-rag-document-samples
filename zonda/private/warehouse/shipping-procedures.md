---
title: "Shipping Procedures"
category: "warehouse"
tags: ["warehouse", "logistics"]
date: "2025-01-09"
author: "Warehouse Operations"
department: "Warehouse"
version: "1.0"
access_level: "private"
---

# Shipping Procedures

## Overview

Zonda's shipping procedures ensure accurate, timely, and cost-effective delivery of products to customers. These procedures cover order processing, picking, packing, carrier selection, and shipment documentation to maintain high customer satisfaction and minimize shipping errors.

## Order Processing and Release

### Order Entry and Validation

Customer orders enter WMS through:
- Electronic Data Interchange (EDI) from major customers
- Web order portal integration
- Manual entry by Customer Service
- ERP system integration

**Order Validation Checks:**
- Customer account status (credit hold, payment terms)
- Product availability and inventory allocation
- Shipping address completeness and validity
- Special handling or delivery requirements
- Hazmat restrictions and carrier capabilities
- International shipping compliance (if applicable)

### Order Priority Assignment

Orders are prioritized for processing:
1. **Emergency/Expedited:** Same-day shipping required; flagged in red
2. **Next Day:** Must ship by end of current business day
3. **Standard:** Ship within 24-48 hours
4. **Backorder:** Ship when inventory arrives (auto-released when available)
5. **Scheduled:** Ship on specific future date per customer request

### Wave Planning

Warehouse Manager creates pick waves daily:
- Morning wave release: 8:00 AM (for same-day shipping)
- Afternoon wave release: 1:00 PM (for next-day shipping)
- Wave grouping by: Carrier, zone, delivery date, special handling
- Wave size: 50-150 order lines per wave (optimized for efficiency)

### Inventory Allocation

WMS allocates inventory using FIFO (First In, First Out) logic:
- Oldest lot/expiration dates selected first
- Reserves inventory to specific orders
- Prevents overselling available stock
- Considers pick location optimization
- Handles partial allocation for split shipments

## Picking Procedures

### Pick List Generation

After wave release, WMS generates pick lists showing:
- Order number and customer name
- SKU number and description
- Pick location (aisle, bay, level)
- Quantity to pick
- Serial/lot number requirements
- Special handling notes

Pick lists are organized by:
- Warehouse zone (to minimize travel)
- Pick location sequence (serpentine path optimization)
- Pick method (case, pallet, or each)

### Picking Methods

**Discrete Picking (Order-by-Order):**
- One picker handles complete order
- Used for small orders (1-10 line items)
- Picks directly into shipping carton
- Higher accuracy; lower productivity

**Batch Picking:**
- Pick multiple orders simultaneously
- Used for orders sharing common SKUs
- Pick to totes or carts; sort later
- Higher productivity for high-volume SKUs

**Zone Picking:**
- Warehouse divided into zones by product type
- Each picker handles assigned zone
- Orders progress through zones sequentially
- Efficient for large warehouses with diverse products

**Pallet Picking:**
- Full pallet quantities picked
- Minimal handling reduces damage
- Forklift operators handle pallet moves
- Used for large customer orders

### Pick Verification

Pickers verify accuracy during picking:
- Scan barcode on shelf location
- Scan product barcode
- Enter or confirm quantity picked
- System validates correct item and location
- Alerts on discrepancies (wrong item, wrong quantity)

**Physical Verification:**
- Compare product label to pick list description
- Verify SKU number matches exactly
- Check product condition (no damage)
- Confirm lot/serial numbers if tracked
- Initial pick list upon completion

### Short Picks and Adjustments

When inventory is unavailable at pick location:
1. Picker marks short on pick list
2. System creates inventory adjustment task
3. Inventory control investigates discrepancy
4. Available quantity elsewhere allocated (if exists)
5. Customer service notified of backorder
6. Order held for complete shipment or shipped partial (per customer preference)

## Quality Control and Inspection

### Pick Accuracy Verification

Quality Control performs random audit on 10% of picks:
- Select completed pick totes before packing
- Verify SKU matches pick list
- Recount quantities
- Check product condition
- Document accuracy in WMS

**Error Handling:**
- Picker retrained on errors exceeding 2% error rate
- Pattern errors trigger systematic review
- Critical errors (wrong product shipped) trigger immediate investigation

### Product Condition Check

Packers inspect all items before packing:
- No physical damage to product or packaging
- Labels are intact and legible
- Sealed packages are not open or tampered
- Expiration dates are within acceptable range (min. 75% shelf life remaining)
- Product matches order description

Defective items are:
- Removed from shipment
- Tagged and placed in damaged goods area
- Replacement pick task created
- Inventory adjusted for damaged unit

## Packing Procedures

### Packing Station Setup

Each packing station equipped with:
- Packing workbench with scale
- Computer terminal with WMS access
- Barcode scanner
- Tape dispenser and packing materials
- Shipping label printer
- Void fill materials (peanuts, paper, bubble wrap)
- Box cutter and scissors
- Measuring tape

### Carton Selection

Select appropriate carton size:
- Minimize void space (products should fill 75-90% of carton)
- Standard carton sizes: Small (12x10x6), Medium (16x12x10), Large (20x16x12), XL (24x20x16)
- Use manufacturer's original packaging when suitable
- Consider dimensional weight pricing for carrier cost
- Maximum box weight: 50 lbs (split heavy orders into multiple boxes)

### Packing Best Practices

**Fragile Items:**
- Wrap individually in bubble wrap or foam
- Use dividers to prevent item-to-item contact
- Mark "FRAGILE" on all sides of carton
- Use double-walled boxes for heavy or fragile items

**Multiple Items:**
- Heaviest items on bottom
- Group similar items together
- Separate items with void fill material
- Ensure items cannot shift during transit

**Void Fill:**
- Fill all empty spaces to prevent movement
- Use air pillows, crumpled paper, or peanuts
- Ensure cushioning on all six sides for fragile items
- Do not overfill; box should close easily

**Sealing:**
- Tape all seams (top, bottom, and side flaps)
- Use minimum 2-inch wide packing tape
- H-pattern taping for standard boxes
- Additional reinforcement for heavy boxes

### Packing Verification

Before sealing carton:
1. Scan all items packed; verify against order
2. Include packing slip inside carton (on top)
3. Verify quantities match order completely
4. Check for special customer requirements (gift wrap, literature, etc.)
5. Weigh package and compare to expected weight (within 5% tolerance)

WMS validates:
- All order line items scanned and packed
- No extra items included
- Special instructions followed
- Package weight is reasonable

## Labeling and Documentation

### Shipping Label Generation

WMS generates shipping label containing:
- Carrier tracking barcode
- Destination address (validated against USPS/carrier database)
- Return address (Zonda warehouse)
- Service level (Ground, 2-Day, Overnight, etc.)
- Package weight and dimensions
- Special handling codes (signature required, Saturday delivery, etc.)
- Reference numbers (order number, PO number)

**Label Placement:**
- Upper right area of carton (largest flat surface)
- Fully adhered; no wrinkles or bubbles
- Not placed over seams or edges
- Previous labels covered or removed
- Barcode clearly scannable

### Packing Slip

Packing slip includes:
- Customer name and order number
- Ship-to and bill-to addresses
- Itemized list with SKU, description, quantity
- Lot/serial numbers (if applicable)
- Backorder items noted (if partial shipment)
- Special notes or instructions
- Zonda contact information for questions

### Hazardous Materials Labeling

For hazmat shipments:
- Affix DOT hazmat labels to package
- Include emergency response contact
- Complete shipper's declaration for dangerous goods
- Ensure carrier acceptance and certification
- Maintain hazmat shipping log

### International Shipments

International documentation includes:
- Commercial invoice (3 copies)
- Certificate of origin
- Export license (if required)
- Country-specific documents
- Harmonized tariff codes
- Value declaration for customs

Attach documents in weatherproof pouch on exterior of package.

## Carrier Selection and Rate Shopping

### Carrier Options

Zonda contracts with multiple carriers:
- **UPS:** Primary small parcel carrier
- **FedEx:** Alternative small parcel; air freight
- **USPS:** Lightweight packages; residential delivery
- **Regional Carriers:** Cost-effective regional zones
- **LTL Freight:** Pallet quantities or shipments over 150 lbs
- **Specialized Carriers:** Temperature-controlled, high-value, oversized

### Rate Shopping

WMS automatically selects carrier based on:
- Package weight and dimensions
- Destination zone
- Service level required (ground vs. expedited)
- Carrier rates and surcharges
- Delivery time commitments
- Special handling requirements

Shipping supervisor overrides automatic selection when:
- Customer specifies preferred carrier
- Cost differential is significant (over $5)
- Carrier performance issues identified
- Volume commitments need balancing

### Service Level Selection

**Ground Service (Standard):**
- Most economical option
- 3-7 business days depending on zone
- Used for 80% of shipments

**2-Day Service:**
- Customer paid upgrade
- Guaranteed second business day delivery
- Used for urgent restocks

**Overnight Service:**
- Emergency orders only
- Next business day by 10:30 AM or 3:00 PM
- Requires manager approval due to cost

**Freight Service:**
- Shipments over 150 lbs or large dimensionals
- Pallet quantities
- Tailgate delivery (no loading dock) or inside delivery options

## Shipment Manifesting and Closeout

### End-of-Day Manifest

Shipping supervisor closes shipments daily:
- Generate end-of-day manifest from WMS
- Transmit shipment details to carriers electronically
- Print manifest summary report
- Verify all packages scanned and labeled
- Identify any missing packages

**Carrier Pickup:**
- Scheduled daily pickups: UPS (4:00 PM), FedEx (5:00 PM)
- Organize packages by carrier in staging area
- Driver scans packages at pickup
- Obtain signed pickup receipt
- File receipt as proof of tender to carrier

### Late Shipments

Packages ready after regular pickup:
- Hold until next business day (standard shipments)
- Deliver to carrier drop-off location (expedited shipments)
- Notify customer of shipping delay
- Upgrade service at no charge if delay causes issue

## Shipment Tracking and Communication

### Customer Notifications

WMS automatically sends email notifications:
- Order acknowledgment (upon order entry)
- Shipment confirmation with tracking number (upon manifest)
- Delivery confirmation (when carrier confirms delivery)

Tracking information includes:
- Carrier name and tracking number
- Estimated delivery date
- Link to carrier tracking website

### Problem Shipment Handling

**Lost Packages:**
1. Wait 7 business days for ground, 3 days for expedited
2. File trace with carrier
3. If not located within 10 days, file claim
4. Replace order and ship at no charge to customer

**Damaged in Transit:**
1. Customer reports damage to customer service
2. Request photos of damage
3. File damage claim with carrier
4. Send replacement immediately
5. Arrange pickup of damaged goods (if required by carrier)

**Delivery Exceptions:**
1. Monitor carrier exception reports daily
2. Contact customer for address corrections
3. Arrange re-delivery or will-call pickup
4. Refuse return if package is deliverable

## Shipping Metrics and KPIs

Warehouse management tracks:
- **Order Accuracy:** 99.7% target (correct items shipped)
- **On-Time Shipment:** 98% orders shipped by promised date
- **Shipping Cost as % of Sales:** Target 4-6%
- **Orders Shipped Per Labor Hour:** 25 orders/hour target
- **Damage Rate:** Less than 0.3% of shipments
- **Carrier Performance:** On-time delivery by carrier (target 95%)

## Returns and Refused Shipments

### Customer Refused Delivery

When package is refused by customer:
1. Carrier returns to Zonda warehouse
2. Receiving processes as return (inspect condition)
3. Customer service determines reason for refusal
4. Restocking fee applied per return policy
5. Process credit or refund per customer agreement

### Undeliverable Packages

For packages returned as undeliverable:
1. Verify address in customer database
2. Contact customer to obtain correct address
3. Reship at customer's expense (if customer error)
4. Reship at Zonda's expense (if internal error)
5. Update customer address in system

## Special Handling Requirements

### Signature Required

For high-value shipments (over $500):
- Add signature confirmation to shipment
- Direct signature (recipient only) for over $1,000
- Adult signature required for age-restricted items

### Hold for Pickup

Customer requests hold at carrier facility:
- Add hold for pickup notation during label generation
- Carrier holds at destination facility
- Customer shows ID for pickup
- No additional charge for this service

### Saturday Delivery

For time-sensitive orders:
- Available via UPS and FedEx (additional charge)
- Order must ship by Friday morning
- Customer authorization required (premium service)

## Compliance and Regulatory

### Export Control

International shipments reviewed for:
- Export license requirements
- Restricted party screening
- Embargoed countries
- ITAR or EAR controlled items

### California Proposition 65

Products requiring Prop 65 warnings:
- Include warning label on product or package
- Provide notification on packing slip
- Document compliance in shipping records

## Continuous Improvement

Shipping department conducts:
- Weekly shipping error root cause analysis
- Monthly carrier performance reviews
- Quarterly rate negotiation reviews
- Annual shipping process optimization audit

## Contact

Shipping questions or issues:
- Shipping Supervisor: shipping@zonda.com
- Tracking inquiries: customerservice@zonda.com
- Carrier issues: logistics@zonda.com
