---
title: "AutoSky Autopilot: Advanced Flight Automation"
category: "guides"
tags: ["guide", "autopilot", "AutoSky", "automation"]
date: "2025-01-20"
author: "Zonda Flight Training Team"
version: "1.0"
access_level: "public"
---

# AutoSky Autopilot: Advanced Flight Automation 🤖✈️

The AutoSky autopilot system is one of your Zonda's most sophisticated features, providing automation and assistance from takeoff to landing. This comprehensive guide will help you master AutoSky for safer, more comfortable, and more efficient flight operations.

## AutoSky System Overview

### What is AutoSky?

**AutoSky is an advanced autopilot and flight management system that:**
- Maintains altitude, heading, and airspeed
- Follows GPS flight plans automatically
- Executes precision approaches
- Provides stability augmentation
- Assists in hover operations
- Includes terrain and obstacle avoidance
- Offers emergency auto-land capability

**AutoSky is NOT:**
- ❌ A substitute for pilot vigilance
- ❌ An excuse to stop monitoring flight
- ❌ Approved for unattended operation
- ❌ Capable of handling all situations
- ❌ A replacement for proper training

**You are always pilot-in-command. AutoSky assists, but you remain responsible.**

### System Components

**Hardware:**
- Triple-redundant flight computers
- Multiple GPS/GNSS receivers
- Inertial measurement units (IMUs)
- Air data computers
- Vision-based positioning sensors
- Radar altimeter
- Servo actuators for controls

**Software:**
- Flight control algorithms
- Navigation computer
- Obstacle database
- Terrain database
- Flight management system
- Emergency auto-land logic

**Displays:**
- Autopilot mode annunciations (PFD top)
- Flight director guidance
- Autopilot status page (MFD)
- Warning and caution messages

## Autopilot Modes

### Basic Modes

#### Altitude Hold (ALT)

**Function:** Maintains current altitude

**Engagement:**
1. Press "ALT" button on autopilot panel
2. Or rotate altitude selector to current altitude and press

**Operation:**
- Maintains altitude within ±50 feet
- You control heading and airspeed manually
- Works from 100 feet AGL to 14,000 feet MSL

**Use Cases:**
- Cruise flight
- Reducing workload
- Looking at charts or flight planning
- Taking photos

**Limitations:**
- Does not prevent climb or descent commands
- Does not compensate for severe turbulence
- Requires stable initial conditions

**Disconnect:** Press ALT button again or move controls

#### Heading Hold (HDG)

**Function:** Maintains current heading or selected heading

**Engagement:**
1. Rotate heading bug to desired heading
2. Press "HDG" button
3. Aircraft turns to and maintains selected heading

**Operation:**
- Maintains heading within ±2 degrees
- Standard rate turns (3° per second)
- You control altitude and airspeed manually

**Changing Heading:**
- Rotate heading bug to new heading
- Aircraft turns automatically
- Or press HDG to disconnect, turn manually, press HDG again

**Use Cases:**
- Maintaining course
- Executing turns while hands-free
- Following ATC vectors
- Wind correction

**Limitations:**
- Does not account for wind drift (track ≠ heading)
- Use NAV mode for GPS course tracking

#### Vertical Speed (VS)

**Function:** Maintains selected vertical speed (climb/descend rate)

**Engagement:**
1. Rotate VS selector to desired rate (+/- feet per minute)
2. Press "VS" button
3. Aircraft climbs or descends at selected rate

**Operation:**
- Typical range: -2,000 to +2,000 FPM
- Maintains within ±100 FPM
- You control heading manually
- Airspeed will vary unless you adjust power

**Use Cases:**
- Smooth climbs and descents
- ATC assigned climb/descent rates
- Altitude changes while hands-free

**Cautions:**
- ⚠️ Can cause overspeed in descent (monitor airspeed!)
- ⚠️ Can cause stall in climb (monitor airspeed!)
- ⚠️ Adjust power with collective for airspeed control

**Disconnect:** Press VS button or move controls

#### Airspeed Hold (IAS)

**Function:** Maintains selected indicated airspeed

**Engagement:**
1. Rotate speed selector to desired airspeed
2. Press "IAS" button
3. Aircraft maintains speed by adjusting pitch

**Operation:**
- Maintains within ±3 knots
- Adjusts pitch attitude to hold speed
- You control heading manually
- Altitude will change unless ALT also engaged

**Use Cases:**
- Maintaining specific speed for efficiency
- Descents at constant speed
- Speed restrictions in airspace

**Typical Speeds:**
- Cruise: 90-110 knots
- Efficient cruise: 70-80 knots
- Approach: 60-70 knots
- Hover transition: 30-40 knots

**Combination with VS:**
- Can combine IAS + VS for climbs/descents at constant speed
- System automatically coordinates pitch and power

### Advanced Modes

#### Navigation Mode (NAV)

**Function:** Follows GPS flight plan or direct-to course

**Engagement:**
1. Load or activate flight plan
2. Press "NAV" button
3. Aircraft turns to intercept course and follows it

**Operation:**
- Follows magenta course line on map
- Automatically sequences waypoints
- Maintains course centerline within 0.1 NM
- You control altitude and airspeed (or use ALT + IAS)

**Waypoint Sequencing:**
- Automatically advances to next waypoint
- Announces "Next waypoint [name]" at 1 NM before
- Turns to new course automatically
- Can skip waypoints via MFD

**Use Cases:**
- Cross-country navigation
- Following airways or routes
- Hands-free navigation
- Complex routes

**Coupled with Altitude:**
- NAV + ALT = Full lateral and vertical navigation
- Add IAS for complete automation (you monitor only)

#### Approach Mode (APR)

**Function:** Flies precision GPS approaches

**⚠️ Requires IFR certification and approach loaded in flight plan**

**Engagement:**
1. Load approach procedure in flight plan
2. Intercept final approach course
3. Press "APR" button
4. System captures localizer and glideslope

**Operation:**
- Flies lateral and vertical guidance to runway
- Precision comparable to ILS approach
- Can fly down to minimums (200-400 feet typically)
- Decision height callout
- Missed approach if not visual at DH

**Use Cases:**
- Precision approaches in low visibility (IFR only)
- Practice approaches (with safety pilot)
- Automatic landing at equipped airports

**You must:**
- Monitor approach progress
- Be ready to go around
- Take over at decision height
- Land manually (or use Auto-Land feature)

#### Auto-Land (if equipped)

**Function:** Fully automated landing

**⚠️ Advanced feature - requires special training and certification**

**Engagement:**
1. Established on final approach
2. APR mode active
3. Press "AUTO LAND" button (guarded)
4. Monitor and be ready to take over

**Operation:**
- Flies approach to touchdown
- Flares automatically
- Centers on landing pad/runway
- Touches down smoothly
- Applies brakes
- Comes to complete stop

**Requirements:**
- Equipped airport/pad (special ground equipment)
- GPS precision approach capability
- Weather above Auto-Land minimums
- All systems operational
- Pilot monitoring

**Limitations:**
- Only at equipped locations (limited availability)
- Not approved for passenger-carrying flights (yet) in some jurisdictions
- Pilot must monitor and can take over anytime

**Use Cases:**
- Zero-visibility landings (future certification)
- Precision cargo delivery
- Emergency landing assistance
- Pilot incapacitation

### Hover Assist Modes

#### Hover Hold (HH)

**Function:** Maintains position and heading in hover

**Engagement:**
1. Establish stable hover (10 feet AGL typical)
2. Press "HH" button on collective grip
3. Aircraft maintains position automatically

**Operation:**
- Uses GPS, vision sensors, and IMU
- Maintains position within 3 feet
- Maintains heading within 2 degrees
- You control altitude with collective
- Override by moving cyclic or pedals

**Use Cases:**
- Taking a break during hover
- Looking at maps or displays
- Taking photos
- Passenger boarding
- Precision positioning

**Limitations:**
- Requires GPS lock (6+ satellites)
- Wind limit: 20 knots
- Not for use near obstacles (system needs clear view)
- Surface must be visible (vision sensors)

**Safety:**
- Keep hands on controls
- Monitor position drift
- Be ready to take over
- Disconnect if acting erratically

#### Auto-Hover (Advanced)

**Function:** Automatically establishes and maintains hover at selected location

**Engagement:**
1. Touch location on map (or use coordinates)
2. Press "AUTO HOVER" button
3. Aircraft flies to location and hovers

**Operation:**
- Flies to waypoint automatically
- Transitions to hover automatically
- Maintains position at selected altitude
- You monitor and can take over anytime

**Use Cases:**
- Flying to specific GPS coordinates
- Aerial photography positioning
- Landing zone inspection
- Precise positioning for operations

**Requirements:**
- Clear area for hover
- GPS lock
- No obstacles in path
- Visual conditions (recommended)

### Flight Director (FD)

**Function:** Provides guidance cues without controlling aircraft

**What It Does:**
- Shows command bars on attitude indicator
- Tells you what pitch and bank to fly
- Guides you to follow autopilot modes
- You fly manually, it shows the way

**Engagement:**
1. Press "FD" button
2. Select mode (HDG, NAV, APR, etc.)
3. Fly to align aircraft symbol with command bars

**Use Cases:**
- Hand-flying with guidance
- Learning to fly approaches
- Smoother manual flying
- Autopilot training

**Technique:**
- Keep aircraft symbol aligned with command bars
- Small, smooth corrections
- Think "fly the needles"
- Good instrument flying practice

## Using AutoSky Effectively

### Autopilot Engagement Rules

**When to Engage:**

**✅ Safe to engage:**
- Trimmed, stable flight
- At least 200 feet AGL
- Airspeed stable
- No unusual conditions
- Clear of traffic
- In cruise or on established approach

**❌ Do NOT engage:**
- Takeoff (below 200 AGL)
- Landing (final 50 feet)
- Turbulent conditions (severe)
- System warnings present
- Unusual attitude
- Emergency situations
- Training maneuvers

### Monitoring the Autopilot

**You MUST actively monitor:**

**Every Few Seconds:**
- Altitude (verify holding or changing as expected)
- Heading (verify correct)
- Airspeed (verify in safe range)
- Course tracking (on magenta line?)
- System status (green annunciations)

**Continuously:**
- Traffic (see and avoid)
- Terrain (adequate clearance)
- Weather (avoiding hazards)
- Battery (sufficient for flight)
- System behavior (acting normally?)

**Never:**
- ❌ Fall asleep
- ❌ Read books or use phone excessively
- ❌ Leave pilot seat
- ❌ Ignore warning messages
- ❌ Assume autopilot will fix problems

### Disconnecting the Autopilot

**Multiple ways to disconnect:**

**Primary Method:**
- Press red "AP DISC" button on control stick
- Immediate disconnect
- Audio warning "Autopilot disconnected"

**Other Methods:**
- Press mode button (disconnects that mode)
- Move flight controls beyond disconnect threshold
- Press master autopilot button OFF
- Emergency disconnect (circuit breaker)

**When to Disconnect:**

**Immediate disconnect:**
- Autopilot acting erratically
- Not following desired path
- Traffic conflict
- Terrain conflict
- System warning
- Any unusual behavior
- Taking over manually

**Practice disconnecting:**
- Know where disconnect button is (by feel)
- Practice smooth transitions to manual flight
- Don't fight the autopilot (disconnect first)

### Autopilot Failures

**What if autopilot fails?**

**Indications:**
- "AUTOPILOT FAIL" message
- Autopilot disconnects automatically
- Red X through autopilot annunciation
- Loss of specific mode

**Immediate Actions:**
1. **Hand-fly the aircraft** - Take control immediately
2. **Verify control** - Check all axes responding
3. **Maintain situational awareness** - Know your position, altitude, heading
4. **Assess situation** - What failed? Can you continue flight?

**Continued Flight:**
- If VFR and comfortable hand-flying: Continue to destination
- If IFR and lost autopilot: Declare emergency, request vectors
- If tired or uncomfortable: Land as soon as practical
- Report failure to ATC if in controlled airspace

**Flight Director Still Works:**
- FD often works even if autopilot fails
- Use FD guidance for easier hand-flying
- Provides same guidance, you fly manually

## Advanced AutoSky Features

### Flight Plan Management

**Creating Flight Plans with AutoSky:**

1. **Enter Departure and Destination:**
   - Touch FPL button on MFD
   - Enter identifiers or names
   - Or use Direct-To for simple routing

2. **Add Waypoints:**
   - Insert via airways
   - Add user waypoints
   - Or let AutoSky choose routing

3. **Altitude Planning:**
   - Assign altitude to each leg
   - AutoSky can suggest optimal altitudes
   - Consider airspace and winds

4. **Activate Plan:**
   - Review complete route
   - Press "Activate"
   - Engage NAV mode to follow

**In-Flight Modifications:**
- Add or remove waypoints
- Change altitude
- Skip waypoint (direct to next)
- Return to previous waypoint
- Insert holds

### Vertical Navigation (VNAV)

**Automatic altitude management:**

**VNAV Function:**
- Climbs and descends automatically to meet altitude constraints
- Smooth, efficient altitude changes
- Calculates top-of-climb and top-of-descent
- More passenger-comfortable than manual

**Using VNAV:**
1. Load flight plan with altitude constraints
2. Engage NAV mode (lateral)
3. Press VNAV button (vertical)
4. System climbs/descends to meet constraints

**VNAV Displays:**
- "TOC" (Top of Climb) on map
- "TOD" (Top of Descent) on map
- Vertical profile view on MFD
- Altitude constraint at each waypoint

**Coupled NAV+VNAV:**
- Complete 3D flight path following
- AutoSky handles lateral and vertical
- You monitor and control power
- Or engage IAS for complete automation

### Obstacle and Terrain Avoidance

**AutoSky includes automatic avoidance:**

**How It Works:**
- Database of terrain and obstacles
- Continuous comparison with flight path
- Predicts conflicts 60 seconds ahead
- Alerts pilot to hazards
- Can automatically maneuver around (if enabled)

**Alerts:**
- **Caution (Yellow):** Obstacle/terrain ahead within 30-60 seconds
- **Warning (Red):** Obstacle/terrain ahead within 30 seconds
- Audio "Caution, obstacle" or "Terrain, terrain"

**Auto-Avoidance:**
- If enabled, system will climb or turn to avoid
- "AVOIDING TERRAIN" annunciation
- Pilot can override by disconnecting autopilot
- Not a substitute for pilot awareness

**Settings:**
- Enable/disable auto-avoidance (settings page)
- Set alert sensitivity (high/medium/low)
- Set minimum clearance (default 500 feet)

**Use Cases:**
- Mountain flying
- Urban operations
- Night flying
- Reduced visibility
- Extra safety layer

### Traffic Avoidance

**AutoSky integrates with traffic systems:**

**Traffic Alerts:**
- ADS-B traffic displayed
- Audio and visual alerts for conflicts
- AutoSky aware of nearby traffic

**Auto-Avoidance (if enabled):**
- System can automatically maneuver for traffic
- "AVOIDING TRAFFIC" annunciation
- Climbs, descends, or turns as appropriate
- Pilot can override

**Coordination with Pilot:**
- Pilot has final authority
- Can disable auto-avoidance
- Should still visually acquire traffic
- Report "Traffic in sight" to ATC

**Limitations:**
- Only sees ADS-B equipped traffic
- Visual scanning still required
- Not certified as collision avoidance (yet)
- Assist feature, not guarantee

### Emergency Auto-Land

**Automatic emergency landing capability:**

**When to Use:**
- Pilot incapacitation
- Loss of visibility (inadvertent IMC)
- Loss of control (spatial disorientation)
- Emergency situation beyond pilot capability

**Activation:**
1. Press and hold red "EMERGENCY" button (3 seconds)
2. Or passenger can activate from cabin panel
3. Voice: "Emergency Auto-Land activated"

**What Happens:**
- AutoSky takes full control
- Analyzes nearby airports and landing sites
- Selects best landing location
- Flies aircraft to that location
- Executes approach and landing automatically
- Shuts down systems after landing
- Broadcasts emergency on 121.5 MHz
- Sends GPS position to rescue services

**Override:**
- Pilot can take control anytime by pressing disconnect
- Or moving flight controls
- Override if pilot recovers

**Requirements:**
- GPS operational
- Sufficient battery for flight to landing site
- Terrain database current
- Flight control system operational

**Success Rate:**
- 95%+ in testing
- Best chance of survival if pilot incapacitated
- Still experimental (check certification status)

**Tell Your Passengers:**
- Show them emergency button location
- Explain when to use (if you're unconscious or can't fly)
- System will land the aircraft automatically
- Stay seated and belted until stopped

## Autopilot Limitations

### What AutoSky Cannot Do

**Cannot Handle:**
- ❌ Severe turbulence (may disconnect)
- ❌ All traffic (requires pilot scanning)
- ❌ All weather (pilot must avoid hazards)
- ❌ System failures (requires pilot response)
- ❌ Complex ATC instructions (requires pilot input)
- ❌ Emergencies (pilot must manage)
- ❌ Judgment calls (pilot decision-making)

**Remember:** AutoSky is a tool, not a replacement for pilot skill and judgment.

### Environmental Limitations

**Wind:**
- High winds (>30 knots): Hover modes may not work
- Gusts: May cause rougher flight
- Severe turbulence: May disconnect for safety

**Weather:**
- Icing: Not approved for autopilot use (hand-fly to exit)
- Thunderstorms: Pilot must avoid (autopilot won't)
- Low visibility: IFR certification required

**Terrain:**
- Mountains: Database may not be 100% current
- Wires: Not all obstacles in database
- Pilot must maintain visual clearance

### System Limitations

**GPS Dependent:**
- Most modes require GPS
- If GPS lost, many features unavailable
- Backup with VOR navigation if needed

**Database Currency:**
- Navigation database expires (28-day cycle)
- Obstacle database updated quarterly
- Expired databases limit functionality

**Sensor Failures:**
- If key sensors fail, autopilot may be unavailable
- Backup instruments always available
- Hand-fly if autopilot degraded

## Autopilot Training and Proficiency

### Required Training

**Before using autopilot:**
- Complete ground training (this guide)
- Hands-on training with instructor
- Practice each mode individually
- Practice mode combinations
- Practice failures and disconnects
- Understand limitations

**Initial Training Syllabus:**

**Lesson 1:** Basic Modes
- Altitude hold
- Heading hold
- Flight director

**Lesson 2:** Vertical Modes
- Vertical speed
- Airspeed hold
- Combined modes

**Lesson 3:** Navigation
- NAV mode
- Following flight plans
- Waypoint management

**Lesson 4:** Approaches
- APR mode (if IFR rated)
- Coupled approaches
- Go-arounds with autopilot

**Lesson 5:** Hover Modes
- Hover hold
- Auto-hover
- Emergency procedures

**Lesson 6:** Emergency Procedures
- Autopilot failures
- Unusual conditions
- Emergency auto-land

### Maintaining Proficiency

**Regular Practice:**
- Use autopilot on every flight (don't let skills atrophy)
- Practice disconnects and reconnects
- Practice each mode periodically
- Stay familiar with button locations

**Periodic Review:**
- Review this guide every 6 months
- Practice with instructor annually
- Review after any AutoSky software update
- Stay current with new features

**Don't Become Dependent:**
- Hand-fly regularly (maintain manual skills)
- Don't use autopilot for takeoff/landing
- Practice without autopilot on some flights
- Be ready to fly without it

### Autopilot Discipline

**Good Habits:**
- ✅ Brief autopilot use before flight
- ✅ Check autopilot status on pre-flight
- ✅ Monitor continuously
- ✅ Disconnect if uncertain
- ✅ Report anomalies to maintenance
- ✅ Keep databases current
- ✅ Understand what it's doing

**Bad Habits:**
- ❌ Excessive reliance on autopilot
- ❌ Inattention while autopilot flying
- ❌ Not knowing how to disconnect
- ❌ Using autopilot outside limitations
- ❌ Ignoring system warnings
- ❌ Not understanding modes
- ❌ Letting manual skills atrophy

## Conclusion

AutoSky is a powerful tool that makes flying easier, safer, and more comfortable. When used properly, it reduces workload, improves precision, and provides an extra safety layer. However, it requires understanding, training, and active monitoring.

**Key AutoSky Principles:**

1. 🤖 **Autopilot Assists** - It helps, but you're still pilot-in-command
2. 👀 **Always Monitor** - Never stop paying attention
3. 🔴 **Know How to Disconnect** - By feel, in seconds
4. 📚 **Understand Limitations** - Know what it can't do
5. ✈️ **Maintain Manual Skills** - Hand-fly regularly
6. 🎓 **Get Proper Training** - Don't learn on your own
7. 🔧 **Keep Systems Updated** - Software and databases

With proper training and use, AutoSky will become your trusted copilot, making every flight smoother and safer. Respect its capabilities and limitations, and it will serve you well.

**AutoSky Support:**
- Training: training@zondaaviation.com
- Technical: autopilot@zondaaviation.com
- Software Updates: updates.zondaaviation.com
- Emergency: 1-800-FLY-ZNDA

*Fly smarter with AutoSky!* 🤖✈️

---

**Next Recommended Reading:**
- Navigation Systems Guide
- Flight Controls Basics
- Emergency Procedures (Autopilot Failures)