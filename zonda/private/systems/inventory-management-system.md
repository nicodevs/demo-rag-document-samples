---
title: "Inventory Management System Guide"
category: "systems"
tags: ["system", "software"]
date: "2025-01-10"
author: "IT Department"
department: "IT"
version: "1.0"
access_level: "private"
---

# Inventory Management System Guide

## Overview
The Inventory Management System (IMS) is integrated with ZondaCore ERP to provide real-time visibility and control over product inventory, warehouse operations, and fulfillment processes. This guide covers essential features for warehouse staff, inventory planners, and operations personnel.

## System Access

**Login:** Access IMS through ZondaCore ERP at erp.zonda.com/inventory or via dedicated warehouse terminals using employee badge scan.

**Mobile Access:** Warehouse mobile app available for iOS and Android devices. Download "Zonda Warehouse" from app stores and use standard credentials.

**Role-Based Access:**
- Warehouse Staff: Receiving, picking, packing, shipping transactions
- Inventory Planners: Replenishment, purchasing, analytics
- Operations Managers: Full access plus reporting and configuration
- Finance: Read-only access for inventory valuation reporting

## Warehouse Locations and Organization

### Facility Structure

**Warehouse Locations:**
- ATX: Austin, Texas (main distribution center)
- CHI: Chicago, Illinois (regional fulfillment)
- DEN: Denver, Colorado (regional fulfillment)

Each warehouse subdivided into zones:
- Receiving dock (RCV)
- Put-away staging (STG)
- Active picking area (PICK)
- Bulk storage (BULK)
- Packing and shipping (SHIP)

### Bin Location System

Systematic location codes ensure accurate inventory placement:
- Format: ZONE-AISLE-BAY-LEVEL
- Example: PICK-A12-05-3 (Pick zone, Aisle A12, Bay 05, Level 3)

**Slotting Strategy:**
- Fast-moving items: Pick zone at waist level (A items)
- Medium velocity: Pick zone upper/lower levels (B items)
- Slow movers: Bulk storage area (C items)
- Overstock: Bulk storage with pick zone replenishment

### ABC Classification

Products classified by sales velocity for optimal placement:
- **A items:** Top 20% of SKUs representing 80% of volume
- **B items:** Next 30% of SKUs representing 15% of volume
- **C items:** Remaining 50% of SKUs representing 5% of volume

System automatically recalculates ABC classification quarterly based on rolling 12-month sales data.

## Receiving Operations

### Inbound Shipment Process

**Step 1: Pre-Receiving (ASN - Advanced Shipping Notice)**
When vendor provides ASN, system creates expected receipt:
- PO number and expected arrival date
- Line items and quantities expected
- Packing list and BOL (bill of lading) details

**Step 2: Physical Receipt**
1. Truck arrives at receiving dock and checks in
2. Assign dock door and unload into staging area
3. Scan PO barcode or enter PO number in RF scanner
4. System displays expected items and quantities
5. Scan product barcode and confirm quantity received
6. Note any discrepancies (overage, shortage, damage)
7. Attach photos of damaged goods
8. Complete receiving transaction

**Step 3: Quality Inspection**
For quality-checked items:
- Move to QC holding area
- QC inspector validates samples
- Pass: Release to put-away
- Fail: Quarantine and notify vendor for return authorization
- System updates inventory status to Available or Quarantined

**Step 4: Put-Away**
1. System generates put-away tasks assigning optimal bins
2. Warehouse associate picks up pallet or cart from receiving
3. Scan item barcode and put-away location
4. Confirm placement and quantity
5. System updates bin inventory balance
6. Inventory now available for picking

### Receiving Best Practices

- Inspect all shipments for visible damage before accepting
- Count and verify quantities against packing slip
- Report shortages and overages immediately to buyer
- Complete receiving within 4 hours of dock arrival
- Stage overflow in temporary locations if destination bins full
- Label received items with receipt date for FIFO tracking

## Inventory Control and Accuracy

### Cycle Counting

Ongoing physical counts verify system accuracy:

**Cycle Count Frequency:**
- A items: Weekly (high-value, fast-moving)
- B items: Monthly
- C items: Quarterly
- Problem items: Ad-hoc as needed

**Cycle Count Process:**
1. System generates daily cycle count tasks
2. Counter assigned zones or specific SKUs
3. Count physical inventory without looking at system quantity
4. Enter count into RF scanner or mobile app
5. If variance exceeds tolerance (±2%), recount
6. Supervisor investigates and approves adjustment
7. System updates inventory balance and tracks accuracy

**Accuracy Targets:**
- Overall inventory accuracy: 98% or higher
- High-value item accuracy: 99.5% or higher
- Location accuracy: 99% or higher

### Physical Inventory

Annual wall-to-wall inventory count:
- Scheduled during slow period (typically year-end)
- All inventory counted and verified
- Freeze all transactions during count period
- Count teams assigned zones with double-count verification
- Variances investigated and resolved
- Financial adjustment to match physical count
- Root cause analysis for significant variances

### Inventory Adjustments

Adjustments made for:
- Cycle count discrepancies
- Damaged or obsolete inventory write-offs
- Customer returns
- Sample or demo unit usage
- Theft or unexplained shrinkage

**Adjustment Process:**
1. Create adjustment transaction in IMS
2. Specify SKU, location, and quantity adjustment
3. Select reason code (damage, found, lost, etc.)
4. Add detailed explanation and photos if applicable
5. Manager approval required for adjustments over $500
6. Financial impact posted to inventory variance GL account

## Picking and Fulfillment

### Order Picking Methods

**Discrete Picking (Default):**
- One order picked at a time
- Used for large orders or urgent shipments
- Picker follows optimized route through warehouse

**Batch Picking:**
- Multiple orders picked simultaneously
- System groups orders with common items
- Reduces travel time and increases efficiency
- Sort into individual orders at pack station

**Wave Picking:**
- Orders released in scheduled waves throughout day
- Allows workload balancing and shipping cutoff management
- Typical waves: Morning (10 AM), Afternoon (2 PM), Express (4 PM)

### Pick Task Execution

1. Picker logs into RF scanner or mobile app
2. System assigns next pick task based on priority
3. Navigate to pick location following system directions
4. Scan location barcode to confirm correct bin
5. Scan product barcode to verify correct item
6. Enter or confirm quantity picked
7. Place items in tote or cart with order label
8. Continue to next pick location until order complete
9. Deliver picked order to packing station

**Pick Accuracy Expectations:**
- Target: 99.5% or higher pick accuracy
- Scanned confirmation required for all picks
- Supervisor review for repeat errors
- Retraining for pickers below 98% accuracy

### Packing and Shipping

**Packing Process:**
1. Packer scans order number barcode
2. Verify all items present against pick list
3. Select appropriate box size to minimize dimensional weight
4. Pack items securely with protective materials
5. Print and affix shipping label
6. Scan box tracking number to close order
7. Place on outbound staging for carrier pickup

**Shipping Carrier Integration:**
- System automatically selects carrier based on rules engine
- Considers shipping method, cost, delivery time, zone
- Generates shipping labels and tracking numbers
- Transmits tracking info to customer via email
- Manifests closed and transmitted to carriers at cutoff time

**Shipping Cutoff Times:**
- Ground shipping: 4:00 PM for same-day processing
- 2-day shipping: 3:00 PM
- Next-day/overnight: 2:00 PM
- Will-call/customer pickup: 5:00 PM

## Inventory Replenishment

### Reorder Point Planning

System automatically suggests replenishment based on:
- **Reorder Point (ROP):** Inventory level triggering replenishment
- **Safety Stock:** Buffer inventory for demand variability
- **Lead Time:** Vendor delivery time from PO to receipt
- **Order Quantity:** Economic order quantity (EOQ) or min order

**ROP Formula:** (Average Daily Demand × Lead Time) + Safety Stock

### Replenishment Process

**Automated Suggestions:**
System generates daily replenishment report showing:
- Items below reorder point
- Recommended order quantity
- Preferred vendor and last cost
- Available budget and approval status

**Planner Actions:**
1. Review replenishment suggestions
2. Adjust quantities based on promotions or seasonality
3. Consolidate orders to meet vendor minimums
4. Create purchase requisitions
5. Submit for approval and PO generation

### Stock Transfers Between Warehouses

Transfer inventory to balance stock levels:
1. Create transfer order in IMS
2. Specify from/to warehouse and items/quantities
3. System reserves inventory at source location
4. Generate transfer shipping documents
5. Ship product and update as in-transit
6. Receiving warehouse processes as inbound receipt
7. Inventory available at destination

## Returns and Reverse Logistics

### Customer Returns Processing

**Return Authorization:**
1. Customer service issues RMA (return merchandise authorization)
2. RMA includes reason code and disposition instruction
3. Customer ships product back with RMA number

**Receiving Returns:**
1. Scan RMA barcode when shipment arrives
2. Inspect product condition
3. Determine disposition:
   - **Restock:** Item in resalable condition, return to inventory
   - **Rework:** Minor repair needed before resale
   - **Scrap:** Defective beyond repair, write off
   - **Vendor Return:** Vendor defect, return to supplier

**Restocking:**
- Place item in return staging area
- Complete quality check and repackaging if needed
- Generate put-away task to return to inventory
- Update available inventory quantity
- Close RMA and process customer refund or exchange

### Vendor Returns

Return defective items to vendors:
1. Request RMA from vendor
2. Create vendor return in IMS
3. Pick items from inventory
4. Pack and ship to vendor
5. Track credit or replacement shipment
6. Update inventory and accounts payable

## Inventory Reporting and Analytics

### Standard Reports

**Inventory Valuation:**
- Total inventory value by location and category
- Slow-moving and obsolete inventory report
- Inventory aging analysis
- Reserve for obsolescence calculation

**Operational Metrics:**
- Inventory turns and days on hand
- Fill rate and backorder analysis
- Receiving productivity (units per hour)
- Pick accuracy and productivity
- Order cycle time (order to ship)

**Exception Reports:**
- Negative inventory balances
- Items without activity in 90+ days
- Overstock vs. forecasted demand
- Stock outs and lost sales

### Dashboard and KPIs

Real-time warehouse performance dashboard:
- Orders shipped today vs. target
- Pick/pack productivity by hour
- Inventory accuracy percentage
- Aging of open orders (overdue)
- Receiving backlog (hours to put-away)

**Goal Metrics:**
- Order fulfillment within 24 hours: 95%
- Same-day shipping for orders by cutoff: 98%
- Inventory accuracy: 98%+
- Pick/pack productivity: 100 units per hour
- Warehouse space utilization: 85%

## Mobile Warehouse Application

### RF Scanner and Mobile Devices

**Supported Devices:**
- Zebra handheld RF scanners (warehouse-issued)
- iOS/Android smartphones or tablets (BYOD approved)

**Mobile Functions:**
- Receiving and put-away
- Picking and pack verification
- Cycle counting
- Inventory lookups and adjustments
- Location transfers
- Return processing

**Operating in Offline Mode:**
Mobile app caches critical data for offline operation:
- Sync transactions when network restored
- Queue up to 100 transactions locally
- Visual indicator shows online/offline status
- Automatic reconnection when signal available

## Inventory Optimization

### Demand Forecasting

System analyzes historical sales to predict future demand:
- Statistical forecasting algorithms
- Seasonal patterns and trending
- Promotional lift factors
- New product ramp planning
- SKU rationalization recommendations

**Forecast Accuracy Tracking:**
- Measured monthly by product category
- Target: 85% or better forecast accuracy
- Continuous improvement through planner overrides
- Machine learning improves predictions over time

### Inventory Reduction Initiatives

Strategies to minimize excess inventory:
- Vendor-managed inventory (VMI) programs
- Just-in-time (JIT) delivery for high-volume items
- Consignment inventory arrangements
- Drop-ship fulfillment from vendors
- Clearance and liquidation of slow movers

**Obsolescence Prevention:**
- Quarterly review of aging inventory
- Pricing promotions to move slow SKUs
- Return or credit arrangements with vendors
- Donation of unsalable goods for tax benefit

## Training and Support

**New Warehouse Employee Training:**
- Safety and forklift certification
- IMS system navigation and RF scanner usage
- Receiving and put-away procedures
- Picking techniques and accuracy
- Packing and shipping best practices
- Cycle counting and inventory control

**Support Resources:**
- IMS Help Desk: inventory@zonda.com or extension 7350
- Mobile app help within application
- Video tutorials for common tasks
- Quick reference guides posted in warehouse

For inventory system questions or technical support, contact the IMS Help Desk or your warehouse supervisor.
