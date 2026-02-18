---
title: "Zonda Cirrus - Technical Specifications"
category: "products"
tags: ["cirrus", "specifications", "technical", "performance", "dimensions"]
date: "2025-01-15"
author: "Zonda Product Team"
version: "1.0"
access_level: "public"
model: "cirrus"
---

# Zonda Cirrus: Complete Technical Specifications

## Overview

This document provides comprehensive technical specifications for the Zonda Cirrus Aerodyne Vehicle. All specifications are subject to regional variations based on local regulations and environmental conditions. Performance figures are based on standard testing conditions at sea level with a single 175-lb occupant.

## Dimensions and Weight

### Exterior Dimensions (Ground Mode)
- **Length:** 4,420 mm (174 inches)
- **Width:** 1,850 mm (72.8 inches)
- **Height:** 1,520 mm (59.8 inches)
- **Wheelbase:** 2,650 mm (104.3 inches)
- **Ground Clearance:** 145 mm (5.7 inches)
- **Turning Radius:** 5.2 meters (17 feet)

### Exterior Dimensions (Flight Mode)
- **Length:** 4,420 mm (174 inches)
- **Width (rotors deployed):** 4,850 mm (190.9 inches)
- **Height (rotors deployed):** 2,120 mm (83.5 inches)
- **Rotor Diameter:** 850 mm (33.5 inches) each
- **Rotor Clearance:** 280 mm (11 inches) vertical spacing

### Weight Distribution
- **Curb Weight:** 1,485 kg (3,274 lbs)
- **Gross Vehicle Weight:** 1,850 kg (4,078 lbs)
- **Maximum Payload:** 365 kg (805 lbs)
- **Weight Distribution (empty):** 48% front / 52% rear
- **Weight Distribution (loaded):** 50% front / 50% rear

### Body Construction
- **Primary Structure:** Carbon fiber reinforced polymer (CFRP)
- **Secondary Structure:** Aluminum alloy 7075-T6
- **Crash Structure:** Multi-stage crumple zones with titanium reinforcement
- **Drag Coefficient:** 0.28 (ground mode), 0.34 (flight mode)
- **Structural Strength:** Rated for 6G vertical loads, 4G lateral loads

## Propulsion Systems

### Ground Mode
- **Motor Type:** Four independent permanent magnet synchronous motors (PMSM)
- **Total Power Output:** 280 kW (375 hp)
- **Power per Motor:** 70 kW (94 hp)
- **Peak Torque:** 520 Nm (383 lb-ft) total
- **Torque Distribution:** All-wheel drive with vectored torque control
- **0-60 mph Acceleration:** 5.8 seconds
- **Top Speed (ground):** 105 mph (169 km/h) - electronically limited

### Flight Mode
- **Rotor Configuration:** Eight counter-rotating variable-pitch rotors
- **Rotor Type:** Ducted electric fans with active noise cancellation
- **Flight Motor Type:** Brushless DC motors with redundant controllers
- **Total Flight Power:** 320 kW (429 hp)
- **Power per Rotor:** 40 kW (54 hp)
- **Maximum Thrust:** 22,500 N (5,060 lbf)
- **Hover Efficiency:** 12.5 kg/kW
- **Rotor RPM Range:** 1,200-3,600 RPM
- **Blade Material:** Carbon fiber with titanium leading edges
- **Noise Level:** 68 dB at 50 feet (hover mode)

## Performance Specifications

### Flight Performance
- **Maximum Speed:** 120 mph (193 km/h)
- **Cruise Speed:** 95 mph (153 km/h)
- **Maximum Altitude:** 3,000 feet (914 meters) AGL
- **Service Ceiling:** 10,000 feet (3,048 meters) MSL
- **Rate of Climb:** 1,200 feet/minute (6.1 m/s)
- **Rate of Descent (controlled):** 800 feet/minute (4.1 m/s)
- **Maximum Range (flight):** 85 miles (137 km) at cruise speed
- **Hover Time:** 22 minutes (full battery)
- **Wind Resistance:** Operational up to 30 mph winds, safe landing up to 40 mph

### Ground Performance
- **Maximum Range (ground):** 180 miles (290 km)
- **Combined Range:** Up to 265 miles with optimal ground/air mix
- **Acceleration:** 0-30 mph in 2.1 seconds
- **Braking (60-0 mph):** 115 feet (35 meters)
- **Hill Climbing:** 35% grade
- **Wading Depth:** 12 inches (305 mm)

## Battery and Power Systems

### Main Battery Pack
- **Type:** Solid-state lithium-metal
- **Capacity:** 95 kWh usable (100 kWh total)
- **Voltage:** 800V nominal (720-880V operating range)
- **Chemistry:** Lithium-metal with ceramic electrolyte
- **Cells:** 384 cells in 96s4p configuration
- **Energy Density:** 420 Wh/kg
- **Thermal Management:** Liquid cooling with heat pump integration
- **Warranty:** 8 years / 100,000 miles, 80% capacity retention
- **Cycle Life:** 2,500 full charge cycles (estimated 15-year lifespan)

### Backup Power Systems
- **Emergency Battery 1:** 15 kWh lithium-ion (15-minute flight)
- **Emergency Battery 2:** 15 kWh lithium-ion (15-minute flight)
- **Emergency Battery 3:** 10 kWh lithium-ion (10-minute flight)
- **Ultra-Capacitor Bank:** 2.5 kWh for instant power delivery
- **Total Backup Capacity:** 40 kWh
- **Backup System Weight:** 185 kg (408 lbs)

### Charging Specifications
- **Onboard Charger:** 11 kW AC (Level 2)
- **DC Fast Charging:** 150 kW maximum
- **Charge Time (10-80%):** 28 minutes DC fast charge
- **Charge Time (0-100%):** 35 minutes DC fast charge
- **Charge Time (0-100%):** 9 hours Level 2 AC
- **Charge Port:** CCS Combo 2 (US/Europe), GB/T (China)
- **Solar Panel (optional):** 300W roof-mounted panel, adds 5-8 miles/day

## Avionics and Control Systems

### Flight Control System
- **Primary Flight Computer:** Quad-core redundant system
- **Flight Control Algorithm:** Model predictive control with AI assistance
- **Update Rate:** 400 Hz for critical systems
- **Sensor Fusion:** Kalman filtering with 15 independent sensors
- **Autopilot Capability:** Full 3D autonomous navigation
- **Manual Override:** Always available via physical controls

### Sensor Suite
- **Forward Radar:** 77 GHz long-range (250m range)
- **Corner Radars:** 4x 24 GHz short-range (80m range)
- **Lidar:** Solid-state 128-beam (200m range, 0.1° resolution)
- **Cameras:** 8x 4K cameras with 360° coverage
- **Ultrasonic Sensors:** 12x for close-range detection
- **Barometric Altimeters:** Dual redundant, ±1m accuracy
- **GPS/GNSS:** Triple-redundant multi-constellation (GPS, GLONASS, Galileo, BeiDou)
- **IMU:** 9-axis inertial measurement unit, ±0.01° accuracy
- **Air Data System:** Pitot-static with AOA sensor

### Communication Systems
- **Cellular Connectivity:** 5G modem with global coverage
- **V2V Communication:** DSRC/C-V2X for vehicle-to-vehicle
- **ADS-B:** Automatic Dependent Surveillance-Broadcast Out/In
- **Emergency Beacon:** 406 MHz ELT with GPS position
- **Satellite Communication:** Optional Iridium connection
- **Wi-Fi:** Dual-band 802.11ax (Wi-Fi 6)
- **Bluetooth:** 5.2 with multi-device pairing

## Safety Systems

### Passive Safety
- **Airbags:** 6 airbags (front, side, curtain)
- **Seatbelts:** 4-point racing harness with pre-tensioners
- **Roll Cage:** Integrated carbon fiber safety cell
- **Impact Absorption:** Multi-stage crumple zones
- **Fire Suppression:** Automatic extinguisher in battery compartment
- **Safety Cell Strength:** Withstands 50G impacts

### Active Safety (Ground Mode)
- **ABS:** 4-channel anti-lock braking
- **Traction Control:** Independent motor control per wheel
- **Stability Control:** Yaw control with torque vectoring
- **Emergency Brake Assist:** Automatic maximum braking
- **Lane Keeping Assist:** Active steering correction
- **Adaptive Cruise Control:** 0-105 mph range

### Active Safety (Flight Mode)
- **Collision Avoidance:** 360° automatic obstacle detection
- **AutoLand:** Emergency autonomous landing
- **Terrain Following:** Automatic altitude adjustment
- **Weather Detection:** Integrated weather radar
- **Icing Protection:** Heated rotor blades and sensors
- **Redundant Controls:** Triple-redundant flight surfaces

## Interior Specifications

### Seating and Comfort
- **Seating Capacity:** 2 adults
- **Seat Type:** Sport bucket seats with lumbar support
- **Seat Adjustment:** 8-way power (16-way optional)
- **Seat Material:** Vegan leather standard, Nappa leather optional
- **Heating/Cooling:** All seats standard
- **Storage:** 280 liters (9.9 cu ft) rear cargo area
- **Cup Holders:** 4 total
- **USB Ports:** 6 (4x USB-C, 2x USB-A)
- **Wireless Charging:** 2 pads (15W each)

### Climate Control
- **System Type:** Heat pump with automatic climate control
- **Heating Capacity:** 6 kW
- **Cooling Capacity:** 5 kW
- **Air Filtration:** HEPA with activated carbon
- **Cabin Pressurization:** Maintains 8,000 ft pressure equivalent up to 10,000 ft altitude
- **Humidity Control:** Active dehumidification
- **Defrost/Demist:** Rapid windscreen clearing (30 seconds)

### Infotainment System
- **Display Type:** 15-inch OLED touchscreen
- **Resolution:** 2560x1600 pixels
- **Processor:** Octa-core ARM-based
- **Memory:** 16 GB RAM, 512 GB storage
- **Operating System:** Zonda OS 3.0 (Linux-based)
- **Voice Control:** Natural language processing, 24 languages
- **Navigation:** Real-time 3D mapping with airspace integration
- **Audio System:** 8-speaker premium sound (440W total)
- **Microphones:** 4 beam-forming mics with noise cancellation

### Canopy and Glazing
- **Type:** Single-piece panoramic glass canopy
- **Material:** Laminated polycarbonate with UV protection
- **UV Blocking:** 99.9%
- **Tinting:** Electrochromic (5 levels, automatic adjustment)
- **Visibility:** 270-degree field of view
- **Emergency Exit:** Explosive bolt system for canopy removal
- **Bird Strike Rating:** Rated for 4 lb bird at 120 mph

## Materials and Construction

### Primary Materials
- **Body Panels:** Carbon fiber reinforced polymer (CFRP)
  - Tensile Strength: 3,500 MPa
  - Weight Reduction: 40% vs aluminum
  - Corrosion Resistance: Excellent

- **Chassis:** Aluminum space frame (7075-T6)
  - Yield Strength: 503 MPa
  - Weight: 148 kg
  - Torsional Rigidity: 28,000 Nm/degree

- **Battery Enclosure:** Aramid fiber composite with thermal barriers
  - Fire Resistance: 2-hour rating
  - Impact Resistance: 50G without cell damage

- **Landing Gear:** Titanium alloy (Ti-6Al-4V)
  - Strength-to-Weight Ratio: Highest available
  - Drop Test Rating: 12 ft/s vertical descent

## Environmental Specifications

### Operating Conditions
- **Temperature Range:** -20°C to +50°C (-4°F to 122°F)
- **Storage Temperature:** -30°C to +60°C (-22°F to 140°F)
- **Humidity Range:** 5% to 95% non-condensing
- **Altitude Range:** -1,000 to +10,000 feet MSL
- **Water Resistance:** IP65 rating for all exterior components
- **Salt Spray Resistance:** 1,000 hours (ASTM B117)

### Emissions and Efficiency
- **CO2 Emissions:** 0 g/km (tailpipe)
- **Noise Emissions (ground):** 58 dB at idle, 72 dB at full throttle
- **Noise Emissions (flight):** 68 dB hover, 74 dB cruise (at 50 feet)
- **Energy Consumption (ground):** 52.8 kWh/100 miles
- **Energy Consumption (flight):** 111.8 kWh/100 miles
- **Energy Consumption (mixed):** 71.5 kWh/100 miles (optimal route)

## Maintenance and Serviceability

### Service Intervals
- **Basic Service:** Every 10,000 miles or 6 months
- **Major Service:** Every 30,000 miles or 18 months
- **Battery Service:** Every 50,000 miles or 4 years
- **Rotor Inspection:** Every 5,000 miles or annual
- **Rotor Replacement:** 50,000 miles or 5 years
- **Tire Replacement:** 25,000-35,000 miles

### Fluid Capacities
- **Coolant System:** 12 liters (3.2 gallons) - 10-year service life
- **Brake Fluid:** 1.2 liters (0.32 gallons) - DOT 5.1
- **Windscreen Washer:** 4 liters (1.1 gallons)
- **Hydraulic Fluid (landing gear):** 0.8 liters (0.21 gallons)

### Software Updates
- **Update Frequency:** Monthly over-the-air updates
- **Update Size:** 500 MB - 2 GB typical
- **Update Time:** 15-30 minutes (during idle)
- **Manual Update:** USB port available for offline updates

## Certifications and Compliance

### Regulatory Approvals
- **FAA:** Part 23 certification (USA)
- **EASA:** CS-23 certification (Europe)
- **CAAC:** CCAR-23 certification (China)
- **DOT:** FMVSS compliance for ground operation
- **FCC:** Part 15 compliance for electronics
- **ISO:** ISO 26262 (functional safety), ISO 21448 (SOTIF)

### Environmental Certifications
- **ISO 14001:** Environmental management
- **REACH:** Compliance for materials
- **RoHS:** Restriction of hazardous substances
- **Battery Recycling:** 95% recyclability commitment

## Warranty Coverage

### Standard Warranty
- **Vehicle:** 5 years / 75,000 miles (whichever first)
- **Battery:** 8 years / 100,000 miles (80% capacity minimum)
- **Rotors:** 5 years / 50,000 miles
- **Electronics:** 5 years / unlimited miles
- **Paint/Finish:** 3 years / unlimited miles
- **Corrosion:** 10 years / unlimited miles (perforation)

### Extended Warranty Options
- **Premium:** 8 years / 120,000 miles
- **Ultimate:** 10 years / 150,000 miles
- **Component Coverage:** Includes all major systems
- **Roadside Assistance:** 24/7 ground and aerial recovery

## Conclusion

The Zonda Cirrus represents the pinnacle of entry-level aerodyne vehicle engineering, combining proven technologies with innovative solutions to deliver reliable, efficient, and safe personal flight. These specifications demonstrate our commitment to transparency and excellence in every aspect of the vehicle's design and operation.

For additional technical information, please contact Zonda Technical Support or visit your authorized Zonda dealer.
