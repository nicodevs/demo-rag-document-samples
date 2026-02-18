---
title: "Parts Picking Procedures"
category: "warehouse"
tags: ["warehouse", "logistics"]
date: "2025-01-09"
author: "Warehouse Operations"
department: "Warehouse"
version: "1.0"
access_level: "private"
---

# Parts Picking Procedures

## Overview

Parts picking is a critical warehouse function that directly impacts order accuracy, customer satisfaction, and operational efficiency. This document outlines standardized procedures for picking parts across various order types and picking methods to ensure accuracy and productivity.

## Pre-Pick Preparation

### Equipment and Tools

Pickers must verify they have required equipment before starting:
- Mobile scanning device (fully charged, logged into WMS)
- Pick cart or tote appropriate for order size
- Box cutter or scissors
- Pen/marker for noting exceptions
- Printed pick list (backup if scanner fails)
- Safety equipment (gloves, safety glasses if required)

### Pick List Review

Before starting pick wave:
1. Review pick list in WMS on mobile device
2. Note total number of picks and estimated completion time
3. Identify any special handling requirements (fragile, hazmat, high-value)
4. Check for customer special instructions
5. Verify starting location and pick path sequence

### Start of Shift Protocol

Pickers complete at start of each shift:
- Clock in using WMS mobile device
- Attend brief daily huddle (5-10 minutes)
- Review any process changes or safety reminders
- Receive pick assignment from supervisor
- Verify equipment functionality (scanner, cart wheels, etc.)

## Picking Methods

### Method 1: Discrete Picking (Single Order)

**When Used:**
- Small orders (1-10 line items)
- Rush or priority orders
- Customer-specific packing requirements
- New picker training

**Procedure:**
1. Scan order number to begin pick
2. WMS displays first pick location and item
3. Travel to location following optimized path
4. Scan location barcode to confirm correct position
5. Verify product matches description on screen
6. Scan product barcode
7. Enter or confirm quantity picked
8. Place items directly into shipping carton or tote
9. System advances to next pick
10. Repeat until all items picked
11. Scan "complete picking" to close order

**Advantages:**
- High accuracy (one order at a time)
- Simpler for training
- Easier to include special instructions

**Disadvantages:**
- Lower productivity for high-volume operations
- More travel time between picks

### Method 2: Batch Picking (Multiple Orders)

**When Used:**
- High-volume periods
- Multiple orders sharing common SKUs
- Experienced pickers with proven accuracy
- Standard products without special handling

**Procedure:**
1. Scan batch ID to begin (typically 5-10 orders per batch)
2. WMS consolidates all picks by location
3. Travel to first location
4. Scan location barcode
5. Pick total quantity needed for all orders in batch
6. Scan product barcode
7. Enter quantity picked
8. Place in separate totes labeled by order (or use pick-to-light system)
9. Continue through all locations
10. Complete batch and transport to packing/sorting area
11. Sort items to individual orders (if not done during picking)

**Sorting Station Process:**
- Each order has designated sorting slot or tote
- Picker distributes items from batch to order slots
- Scan items into each order to maintain accuracy
- Complete sorting; orders flow to packing

**Advantages:**
- Higher productivity (less travel)
- More picks per labor hour
- Efficient for high-volume SKUs

**Disadvantages:**
- Requires additional sorting step
- Potential for mixing orders
- More complex for pickers

### Method 3: Zone Picking

**When Used:**
- Large warehouse with distinct product areas
- Orders with items from multiple zones
- Balanced workload distribution
- Product expertise required for selection

**Procedure:**
1. Warehouse divided into zones (A, B, C, etc.)
2. Each picker assigned to specific zone
3. Pick only items from assigned zone
4. Place picks in order tote with routing label
5. Tote progresses to next zone via conveyor or cart
6. Each zone picker adds their items to tote
7. Final zone picker completes order and routes to packing

**Zone Coordination:**
- WMS sequences picks so orders flow smoothly
- Balance order volume across zones
- Cross-train pickers to work multiple zones
- Monitor bottlenecks and adjust staffing

**Advantages:**
- Picker expertise in product knowledge
- Reduced congestion in aisles
- Scalable for large operations

**Disadvantages:**
- Requires coordination between zones
- Order cycle time longer (passes through multiple zones)
- Unbalanced zones create inefficiency

### Method 4: Pallet/Full-Case Picking

**When Used:**
- Large quantity orders (full cases or pallets)
- Wholesale/distributor customers
- Bulk products
- Industrial customers

**Procedure:**
1. Review pallet pick list (shows full pallet or case quantities)
2. Use forklift or pallet jack to access location
3. Scan location barcode
4. Verify pallet contains correct SKU and quantity
5. Scan pallet barcode or product barcode
6. Confirm full pallet/case quantity picked
7. Transport pallet to staging area
8. Place pallet in designated staging lane by order
9. Mark pick complete in WMS

**Safety Requirements:**
- Only certified forklift operators perform pallet picks
- Verify pallet stability before moving
- Use appropriate equipment for pallet weight
- Follow safe stacking guidelines when building multi-pallet orders

## Pick Verification and Accuracy

### Scan Verification

WMS scan verification prevents errors:
- **Location Verification:** Must scan correct location before picking
- **Product Verification:** Product barcode must match expected SKU
- **Quantity Verification:** System confirms quantity is reasonable
- **Error Alerts:** Audio/visual alert if wrong item or location scanned

Picker must correct error before proceeding. System logs all error attempts for analysis.

### Visual Verification

In addition to scanning, pickers verify:
- Part number on product label matches pick list
- Product description matches expected item
- Quantity picked is accurate (count or weigh)
- Product condition is acceptable (no damage)
- Correct lot number or expiration date (if tracked)

### Weight Verification

For small parts or high-quantity picks:
- Weigh picked quantity on calibrated scale
- Compare actual weight to expected weight (system calculates based on unit weight)
- Variance exceeding 5% triggers alert for recount
- Document weight verification on pick record

### 100% Scan Requirement

All picks must be scanned; manual entry prohibited except:
- Barcode damaged or unscannable (photo required of SKU label)
- Manual entry requires supervisor override code
- Manual picks flagged for QC verification before packing

## Special Handling Procedures

### Lot and Serial Number Tracking

For lot-controlled items:
1. WMS displays required lot numbers (FIFO allocation)
2. Pick only from specified lot
3. Scan lot barcode or enter lot number manually
4. System verifies lot is correct and not expired
5. Document lot number on pick list

For serialized items:
1. Scan each individual serial number
2. System tracks serial from stock to customer
3. Verify quantity of serials picked matches order quantity

### Expiration Date Management

Products with expiration dates:
- Pick from oldest expiration first (FIFO)
- Minimum remaining shelf life: 75% of total (customer requirement)
- Reject expired or short-dated products
- Flag short-dated exceptions for supervisor review
- Document expiration dates on pick record

### Fragile Items

Special care for fragile products:
- Handle with both hands; no tossing
- Place gently in cart or tote
- Separate from heavy items
- Mark tote as "FRAGILE"
- Use padded dividers if available
- Alert packing team to fragile contents

### Hazardous Materials

Hazmat picking requires certified pickers:
- Verify hazmat certification is current
- Wear required PPE (gloves, goggles, etc.)
- Use hazmat-approved containers
- Do not mix incompatible materials
- Follow quantity limits per shipment
- Complete hazmat log with pick details
- Store in designated hazmat staging area

### High-Value Items

Items valued over $500:
- Pick from secure high-value cage
- Supervisor authorization to access cage
- Verify serial numbers or identifiers
- Photograph item with pick list (documentation)
- Place in sealed security bag
- Obtain supervisor verification before leaving cage

### Cold Chain Products

Temperature-sensitive items:
- Minimize time out of cooler/freezer (< 15 minutes)
- Use insulated totes for transport
- Pick cold chain items last (close to packing)
- Monitor temperature with data loggers if required
- Document temperature at time of pick

## Exception Handling

### Short Picks (Item Not Available)

When item is not at pick location:
1. Scan location to verify you're in correct place
2. Look in adjacent locations (possible misplacement)
3. Mark short pick in WMS
4. System creates inventory discrepancy task
5. Order placed on hold or picked short
6. Notify supervisor immediately for high-priority orders

**Supervisor Actions:**
- Search alternate locations in system
- Check receiving area for recent receipts
- Investigate if item was recently picked (possible error)
- Contact customer service regarding backorder or substitution

### Wrong Item at Location

When location contains different product than expected:
1. Do not pick incorrect item
2. Mark discrepancy in WMS
3. Photograph location and product label
4. Create inventory correction task
5. Supervisor investigates root cause
6. Correct item found and pick completed

### Damaged Products

When product at location is damaged:
1. Do not pick damaged item
2. Photograph damage
3. Mark product as damaged in WMS
4. Place damaged item in damage cart
5. Pick from alternate location if available
6. Create damage report for inventory adjustment

### Incorrect Quantity at Location

When location has insufficient quantity:
1. Pick available quantity
2. Mark partial pick in WMS
3. System adjusts order (pick from another location or backorder)
4. Report discrepancy for cycle count investigation

## Pick Quality Control

### Random Audits

QC performs random pick audits:
- Select 5-10% of completed picks for verification
- Verify SKU, quantity, and condition
- Check for lot/serial documentation if required
- Document audit results in WMS
- Provide feedback to picker

**Audit Failure:**
- Immediate retraining for picker
- 100% audit of picker's work until accuracy improves
- Disciplinary action for repeated errors

### Self-Verification

Pickers perform self-check before completing pick:
- Review pick list to ensure all items picked
- Verify quantities match exactly
- Check for special instructions completed
- Ensure tote or carton is properly labeled
- Scan order barcode to finalize pick

### Error Rate Targets

Picker performance measured by:
- **Pick Accuracy:** 99.7% target (correct item and quantity)
- **Productivity:** 150 lines per hour target (varies by pick method)
- **Quality Score:** Combination of accuracy, speed, and safety

Picker scoreboards displayed in warehouse showing daily performance by individual and team.

## Pick Productivity Optimization

### Pick Path Optimization

WMS optimizes pick path to minimize travel:
- Serpentine pattern through aisles
- Start at location closest to staging area
- Group picks by zone
- Minimize backtracking

Pickers follow WMS-guided sequence; deviations require supervisor approval.

### Pick Efficiency Techniques

**Proper Cart Loading:**
- Heavy items on bottom
- Fragile items on top or separated
- Maximize cart capacity before returning to staging

**Minimize Wasted Motion:**
- Organize tools for easy access
- Stage carts at optimal positions
- Use both hands when possible
- Avoid excessive reaching or bending

**Time Management:**
- Complete full wave before breaks
- Communicate delays immediately
- Ask for help on oversized or difficult picks
- Minimize distractions (no phone use during picking)

### Batch and Wave Optimization

Warehouse manager optimizes wave creation:
- Balance pick volume across pickers
- Group orders by carrier or route for efficient packing
- Time waves to meet carrier pickup schedules
- Adjust wave size based on picker experience level

## Training and Certification

### New Picker Training

Training program (40 hours total):
- **Day 1-2:** Warehouse safety, WMS basics, picking theory (classroom)
- **Day 3-5:** Shadow experienced picker (observation)
- **Week 2:** Supervised picking with feedback (start with discrete picking)
- **Week 3-4:** Independent picking with random audits

Certification requires:
- 99% accuracy on 100 supervised picks
- Productivity at 80% of standard rate
- Safety knowledge test (pass score: 90%)

### Ongoing Training

Quarterly refresher training:
- New product introductions
- Process improvements or changes
- Safety reminders and incident reviews
- Technology updates (WMS enhancements)

Cross-training program:
- Train all pickers in multiple pick methods
- Rotate through different warehouse zones
- Develop backup skills (receiving, packing)

## Pick Performance Metrics

Warehouse tracks KPIs:
- **Pick Accuracy Rate:** (Correct picks / Total picks) x 100
- **Units Picked Per Hour:** Total units / Total labor hours
- **Lines Picked Per Hour:** Total order lines / Total labor hours
- **First-Time Pick Rate:** Picks completed without exceptions
- **Short Pick Rate:** Percentage of picks resulting in short/stock-out

Individual picker metrics reviewed weekly with performance coaching.

## Safety During Picking

### Proper Lifting Techniques

- Bend knees, not back
- Keep load close to body
- Team lift for items over 50 lbs
- Use mechanical assistance for heavy items
- Never lift above shoulder height without ladder or equipment

### Ladder Safety

When picking from upper shelves:
- Use proper industrial ladder (not cart or pallet)
- Maintain 3-point contact
- Never overreach; move ladder instead
- Inspect ladder for damage before use

### Aisle Safety

- Watch for forklift traffic; stay in designated pedestrian zones
- Maintain situational awareness
- Report spills or hazards immediately
- Keep aisles clear of carts and obstacles
- Use warning devices (horn, lights) on powered equipment

## Contact

Picking operations questions:
- Picking Supervisor: pickingsupervisor@zonda.com
- Pick accuracy concerns: qualitycontrol@zonda.com
- Equipment issues: maintenance@zonda.com
