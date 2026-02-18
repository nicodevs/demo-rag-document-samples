---
title: "Inventory Storage Locations"
category: "warehouse"
tags: ["warehouse", "logistics"]
date: "2025-01-09"
author: "Warehouse Operations"
department: "Warehouse"
version: "1.0"
access_level: "private"
---

# Inventory Storage Locations

## Overview

Zonda's warehouse utilizes a systematic location system to optimize storage efficiency, picking productivity, and inventory accuracy. This document outlines the warehouse layout, location naming conventions, storage zone designations, and slotting optimization principles.

## Warehouse Layout and Dimensions

### Facility Specifications

**Main Warehouse:**
- Total square footage: 150,000 sq ft
- Clear height: 32 feet
- Number of dock doors: 12 (8 receiving, 4 shipping)
- Racking system: Selective pallet racking and flow racks
- Climate control: Main area ambient; separate temp-controlled zones

**Storage Capacity:**
- Pallet positions: 8,500
- Shelving units: 425 sections
- Floor storage: 25,000 sq ft
- Mezzanine storage: 15,000 sq ft (second level for small parts)

### Warehouse Zones

The warehouse is divided into functional zones:

**Zone A - Fast-Moving Products (Forward Pick Area):**
- Location: Front of warehouse near shipping
- Size: 25,000 sq ft
- Storage type: Flow racks, carton flow shelving
- Replenishment: High-frequency from reserve locations
- Products: Top 20% SKUs representing 80% of picks

**Zone B - Medium-Moving Products (Primary Reserve):**
- Location: Center warehouse area
- Size: 40,000 sq ft
- Storage type: Selective pallet racking (4 levels high)
- Access: Forklift and order picker equipment
- Products: Mid-velocity items, case pick locations

**Zone C - Slow-Moving Products (Deep Storage):**
- Location: Rear of warehouse
- Size: 35,000 sq ft
- Storage type: Deep lane pallet racking (double-deep)
- Access: Deep-reach forklifts
- Products: Slow movers, seasonal items, overstock

**Zone D - Bulk Floor Storage:**
- Location: West side of warehouse
- Size: 20,000 sq ft
- Storage type: Floor stacked pallets (max 4 high)
- Products: Large quantities, heavy items, frequent full-pallet picks

**Zone E - Mezzanine Small Parts:**
- Location: Above Zone A (second level)
- Size: 15,000 sq ft
- Storage type: Bin shelving and flow racks
- Access: Stairs and goods lift
- Products: Small parts, hardware, accessories

**Zone F - Special Storage:**
- Refrigerated/Freezer: 5,000 sq ft (40°F cooler, 0°F freezer)
- Hazmat Storage: 3,000 sq ft (fire-rated room with spill containment)
- High-Value Cage: 2,000 sq ft (secure fenced area)
- Returns/Quarantine: 3,000 sq ft staging area

**Zone G - Shipping/Staging:**
- Location: Front of warehouse adjacent to shipping docks
- Size: 10,000 sq ft
- Function: Order staging, packing stations, parcel sorting

## Location Naming Convention

### Location Code Structure

Zonda uses a hierarchical location code: **ZONE-AISLE-BAY-LEVEL-POSITION**

Example: **A-12-05-C-3**
- **A** = Zone (A-G as defined above)
- **12** = Aisle number (two digits, 01-99)
- **05** = Bay number (position along aisle, 01-99)
- **C** = Level (A=floor, B=2nd level, C=3rd level, D=4th level, E=5th level)
- **3** = Position (1-4, for multiple positions within bay/level)

### Location Suffixes

Special location designators:
- **-P:** Pick location (primary picking face)
- **-R:** Reserve location (bulk storage behind pick face)
- **-D:** Damaged goods holding
- **-Q:** Quarantine/quality hold
- **-RTV:** Return to vendor staging

Example: **A-12-05-A-1-P** (Zone A, Aisle 12, Bay 5, Floor level, Position 1, Pick location)

### Location Types

**Fixed Locations:**
- Permanently assigned to specific SKU
- Same product always stored in this location
- Used for fast-moving items with dedicated space
- Pick face replenished from reserve locations

**Random/Dynamic Locations:**
- Any product can be stored in any available location
- WMS tracks what SKU is stored where
- Used for slow movers and overstock
- Maximizes space utilization

**Bulk Floor Locations:**
- Large areas designated by grid coordinates
- Example: **D-FLOOR-10** (Zone D, floor location 10)
- Measured in pallet positions (typically 10x10 foot squares)

## Storage Zone Details and Requirements

### Zone A: Forward Pick Area

**Configuration:**
- Carton flow racks: 3 levels deep x 10 bays long
- Bin shelving: 5 shelves high for small items
- Flow racks gravity-fed (FIFO rotation)
- Ergonomic pick height: Levels B and C (waist to shoulder)

**Slotting Criteria for Zone A:**
- Daily pick velocity > 50 lines
- Small to medium size (fits in carton flow lane)
- Low weight (< 30 lbs for manual handling)
- High order frequency

**Replenishment:**
- Auto-replenishment trigger: When qty drops below 2 days supply
- Replenishment source: Zone B or C reserve locations
- Replenishment during off-peak hours (6-8 AM)
- Min/max quantities set per SKU

### Zone B: Primary Reserve

**Racking Specifications:**
- Beam levels: 4 high (A, B, C, D)
- Bay width: 96 inches (two pallet positions per bay)
- Load capacity: 4,000 lbs per pallet position
- Aisle width: 12 feet (standard forklift access)

**Storage Rules:**
- Level A (floor): Heaviest items, full pallet picks
- Level B-C: Standard pallets, case picks
- Level D (top): Lightweight overstock, slow movers

**Slotting Criteria for Zone B:**
- Medium pick velocity (10-50 lines per day)
- Case pick or full pallet quantities
- Reserve storage for Zone A fast movers
- Direct picking for medium-velocity SKUs

### Zone C: Deep Storage

**Configuration:**
- Double-deep pallet racking (2 pallets deep per position)
- 5 beam levels high
- Requires deep-reach forklift (extended forks)
- Last-in, first-out (LIFO) access pattern

**Slotting Criteria for Zone C:**
- Low pick velocity (< 10 lines per day)
- Seasonal products during off-season
- Overstock beyond Zone B capacity
- Large lot quantities of same SKU

**Access Considerations:**
- Retrieve front pallet to access rear pallet
- Used for SKUs with single-lot storage (same SKU in both positions)
- Not suitable for high-turnover or FIFO-required items

### Zone D: Bulk Floor Storage

**Layout:**
- Painted floor grid: 10 ft x 10 ft locations
- 400 pallet positions marked
- Stackable up to 4 pallets high (with proper stability)
- Direct access for forklifts (no racking constraints)

**Suitable Products:**
- High-volume single SKUs (more than 10 pallets)
- Extremely heavy items (> 3,000 lbs per pallet)
- Oversized items that don't fit racking
- Full-pallet-only picks (never case picks)

**Storage Guidelines:**
- Heavier pallets on bottom of stack
- Stable, compatible pallets only when stacking
- Leave aisles between stacks for access
- Maximum stack height: 16 feet (4 pallets @ 4 ft each)

### Zone E: Mezzanine Small Parts

**Design:**
- Steel mezzanine platform with 250 lbs/sq ft capacity
- Bin shelving: 7 levels high, 12 inches deep per bin
- Small parts flow racks for high-volume items
- Accessed via stairways and goods lift (500 lb capacity)

**Slotting Criteria:**
- Small size (fits in bins 12" x 12" x 12")
- Lightweight (< 5 lbs per unit)
- High-value small items
- Hardware, fasteners, small components

**Organization:**
- Products grouped by category/family
- Alpha-numeric sequence within category
- Barcode labels on every bin
- Clear bin fronts for visual verification

### Zone F: Special Storage Areas

**Refrigerated Cooler (40°F):**
- Size: 3,000 sq ft walk-in cooler
- Pallet racking: 2 levels high
- Monitored temperature with alarms
- Products: Temperature-sensitive materials, certain chemicals
- Access: Insulated clothing required for extended periods

**Freezer (0°F):**
- Size: 2,000 sq ft walk-in freezer
- Floor stacked pallets (no racking)
- Temperature monitoring and backup system
- Products: Frozen goods, long-term cold storage
- Access: Thermal gear required; limit time to 15-minute intervals

**Hazmat Storage:**
- Fire-rated room with 4-hour rating
- Spill containment system (floor drains to containment)
- Explosion-proof lighting and electrical
- Emergency eyewash and shower stations
- Segregated by hazmat class (flammables, oxidizers, corrosives)
- Maximum capacity: 150 pallets

**High-Value Cage:**
- 12-foot high security fencing with lockable gate
- 24/7 video surveillance
- Access controlled by badge or key (manager authorization)
- Products: High-dollar items (> $500 per unit), electronics, theft-prone items
- Inventory cycle count: Weekly

**Returns/Quarantine Area:**
- Open staging area near receiving
- Segregated by disposition: RTV, rework, scrap, customer return
- Not available for picking
- Product inspected and dispositioned within 5 business days

## Slotting Optimization Strategy

### ABC Classification

Products classified by pick velocity:
- **A Items:** Top 20% of SKUs; 80% of picks (stored in Zone A and front of Zone B)
- **B Items:** Next 30% of SKUs; 15% of picks (stored in Zone B)
- **C Items:** Remaining 50% of SKUs; 5% of picks (stored in Zone C and D)

### Slotting Factors

WMS algorithms consider:
- **Velocity:** Pick frequency and quantity
- **Cube Movement:** Units picked x cubic volume (prioritize high cube movers forward)
- **Weight:** Heavier items at lower levels
- **Size:** Match product size to slot size (minimize wasted space)
- **Compatibility:** Group complementary products picked together
- **Special handling:** Hazmat, temperature, security requirements

### Slotting Review Cycle

Warehouse conducts slotting analysis:
- **Weekly:** Identify top 50 SKU changes in velocity
- **Monthly:** Rebalance Zone A pick slots
- **Quarterly:** Full warehouse slot optimization review
- **Annually:** Complete re-slot project during slow season

### Re-Slotting Process

1. WMS generates re-slot recommendations
2. Warehouse manager reviews and approves changes
3. Re-slot tasks created during off-peak hours
4. Inventory moved to new optimal locations
5. WMS updated with new location assignments
6. Old locations made available for other products

## Location Accuracy and Cycle Counting

### Cycle Count Program

**Count Frequency by Zone:**
- Zone A (Fast Pick): Weekly cycle count (every location counted 52x per year)
- Zone B (Reserve): Monthly cycle count (every location counted 12x per year)
- Zone C (Deep Storage): Quarterly cycle count (every location counted 4x per year)
- Zone F (High-Value): Weekly cycle count
- Zone F (Other Special): Monthly cycle count

**Daily Count Tasks:**
- WMS generates count tasks daily based on schedule
- Target: 50-75 locations counted per day
- Counts performed during slow operational hours
- Counters use mobile devices; blind counts (no expected quantity shown)

**Discrepancy Resolution:**
1. Variance exceeding 2% triggers recount
2. Second counter performs verification count
3. If still discrepant, manager investigates root cause
4. Inventory adjusted after investigation
5. Root cause documented and addressed

**Accuracy Target:**
- Location accuracy: 99.5% (quantity at location matches system)
- SKU accuracy: 99.8% (correct item at location)

### Location Audits

Warehouse conducts random location audits:
- 25 random locations audited weekly
- Verify: Correct SKU, correct quantity, location barcode intact
- Check for damage, overstock, or safety issues
- Results tracked in quality metrics

## Empty Location Management

### Available Locations

Empty locations tracked in WMS:
- Status: Empty, available for putaway
- Condition: Good (clean, labels intact) or needs maintenance
- Size classification: Pallet, case, bin
- Zone and accessibility

### Location Maintenance

Warehouse associates maintain locations:
- Remove old labels and product residue
- Repair damaged shelving or racking
- Verify barcode labels are scannable
- Report structural issues to maintenance
- Flag location out of service if unsafe

## Location Capacity Planning

### Capacity Monitoring

Warehouse manager monitors:
- Pallet positions occupied vs. total (target: 85% utilization)
- Empty locations by zone and type
- Future inventory growth projections
- Seasonal capacity requirements

**Capacity Alerts:**
- 90% capacity utilization: Implement overstock controls
- 95% capacity utilization: Initiate overflow planning
- 98% capacity utilization: Emergency measures (off-site storage, liquidation)

### Expansion Planning

When sustained capacity exceeds 90%:
1. Analyze product mix and velocity changes
2. Optimize slotting to reclaim space
3. Evaluate racking reconfiguration options
4. Consider mezzanine or high-bay expansion
5. Assess third-party warehousing for overflow
6. Develop business case for facility expansion

## Safety and Accessibility

### Aisle Widths

Minimum aisle widths:
- Main aisles (forklift traffic): 12 feet
- Pick aisles (pedestrian): 5 feet
- Cross aisles (emergency egress): 8 feet
- Mezzanine aisles: 4 feet

### Load Capacity Markings

All racking displays capacity signage:
- Maximum load per beam level
- Maximum load per bay (total of all levels)
- Load capacity inspected annually
- Damaged racking immediately tagged out of service

### Emergency Access

Warehouse maintains:
- Clear paths to emergency exits (marked in red)
- Fire extinguisher access (within 50 feet of any location)
- Emergency lighting for power outages
- Assembly points marked outside building

## Contact

Location and storage questions:
- Warehouse Manager: warehousemanager@zonda.com
- Slotting Analyst: slotting@zonda.com
- Cycle Count Supervisor: inventorycontrol@zonda.com
