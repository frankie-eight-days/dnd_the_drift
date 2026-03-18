# THE DRIFT — Ship Systems, Spacer Skills & Drift Navigation

> *"Space ain't empty, kid. That's the first lie they tell you. The second lie is that the Drift is just a shortcut. You want the truth? The Drift remembers every ship that ever passed through it. And some of those ships remember the Drift right back."*
> — Kael Moro, independent hauler, 40 years on the frontier

---

## 1. Ship Module System

A ship is a body. Modules are its organs. Swap them out, upgrade them, push them past their limits — but respect the machine or it'll kill you faster than anything outside the hull.

### 1.1 Module Slots

Every ship has seven module slots. Each slot accepts one module at a time. Swapping a module requires uninstalling the old one first (Engineering DC 10, 1 hour labor, shipyard recommended).

| Slot | Governs |
|------|---------|
| **Engines** | Thrust, acceleration, maneuverability |
| **Weapons (Hardpoint 1)** | Primary weapons system |
| **Weapons (Hardpoint 2)** | Secondary weapons / point defense |
| **Sensors** | Detection, scanning, targeting assistance |
| **Hull Plating** | Armor, structural integrity, damage resistance |
| **FTL Drive** | Jump range, Drift exposure, cooldown time |
| **Auxiliary** | Catch-all: tractor beams, ECM, medical bay, etc. |

### 1.2 Module Tiers

Not all hardware is created equal. Tier determines capability, cost, and how much trouble you'll be in if customs scans your hold.

| Tier | Name | Prerequisite | Typical Cost (CSC) | Install DC |
|------|------|-------------|-------------------|------------|
| 1 | Civilian | None | 500 - 2,000 | DC 12 |
| 2 | Military-Surplus | Ship hull class B+, engineering crew | 5,000 - 15,000 | DC 16 |
| 3 | Mil-Spec | Ship hull class A, dedicated engineer, power budget | 25,000 - 100,000 | DC 20 |

**Installation** requires a shipyard or skilled engineer with proper tools. The installer makes an Engineering check against the Install DC.

- **Success**: Module installed and functioning at full spec.
- **Failure (miss by 1-4)**: Module installed but glitchy — operates as one tier lower until recalibrated (Engineering DC 14, 2 hours).
- **Critical Failure (miss by 5+)**: Module bricked. Components fused, firmware corrupted, or physical mount damaged. Module is destroyed. Ship takes 3d6 system damage to the relevant slot's subsystems.

### 1.3 Power Budget

Every module draws power from the ship's reactor. Think of it as amperage — you can wire in as many devices as you want, but exceed the breaker rating and things start to smoke.

| Module Tier | Power Draw |
|-------------|-----------|
| Tier 1 (Civilian) | 1 Power Unit (PU) |
| Tier 2 (Military-Surplus) | 2 PU |
| Tier 3 (Mil-Spec) | 4 PU |

**Power Capacity** = Ship's reactor rating. The player's starting ship has a reactor rated at **8 PU**.

Reactor upgrades exist but are rare, expensive, and dangerous to install (always DC 20, failure = radiation leak).

#### Over Budget Effects

| Over Budget | Effect |
|-------------|--------|
| 1-2 PU over | **Brownouts**: Lights flicker. Displays glitch. Random system hiccups. Disadvantage on Sensors checks. Crew gets nervous. |
| 3-4 PU over | **Overload**: As Brownouts, plus one system randomly goes offline each hour. Roll d8: 1 = Engines, 2 = Hardpoint 1, 3 = Hardpoint 2, 4 = Sensors, 5 = Hull Plating (active systems only), 6 = FTL Drive, 7 = Auxiliary, 8 = Life support warning (10 minutes to fix before air quality degrades). |
| 5-6 PU over | **Cascade**: As Overload, plus reactor running hot. Engineering DC 15 each hour or fire breaks out in engineering. 25% chance any system fails when activated (roll d4, fail on 1). Hull temperature rising. |
| 7+ PU over | **Meltdown Risk**: As Cascade, plus reactor containment warning. Klaxons, red lights, AUBREY screaming. If power budget not reduced within 1 hour, reactor breach. Ship destroyed. Everyone aboard dies. No save. |

### 1.4 Module Catalog

#### Engines

| Name | Tier | Power | Effect |
|------|------|-------|--------|
| **Huang-Marelli IN-4 Ion Drive** | 1 | 1 PU | Standard civilian ion propulsion. Reliable, fuel-efficient, slow. Top acceleration 1.2g. The engine equivalent of a sedan — it gets you there, nobody's impressed. Sounds like a low electrical hum that becomes part of the background after a week. |
| **Kessler-Brandt KB-9 Overclocked Drive** | 2 | 2 PU | Military-surplus ion drives with governor removed and injector rings rebored. Top acceleration 3.1g. Runs hot — thermal management is constant. The engine bay smells like ozone and the bulkhead near the drives is warm to the touch. Gives +2 to Astrogation checks for evasive maneuvers. Risk: Engineering DC 12 after any sustained burn over 10 minutes or overheat (engine offline for 1d4 hours to cool). |
| **Commonwealth Naval Drive Mark VI** | 3 | 4 PU | The engine that won the Proxima Campaign. Efficient fusion-electric drive with variable thrust vectoring. Top acceleration 5.8g with inertial compensation. Near-silent at cruise — just a deep subsonic throb you feel in your teeth. +4 to Astrogation checks for maneuvers. No overheat risk. Problem: these are serialized and tracked. Owning one without naval papers is a felony in Commonwealth space. |

#### Weapons — Hardpoint 1 (Primary)

| Name | Tier | Power | Effect |
|------|------|-------|--------|
| **Voss-Hauer Light Railgun** | 1 | 1 PU | Single-barrel electromagnetic accelerator. Fires 20mm tungsten slugs at 2 km/s. Effective range 50km. Damage: 2d8 per hit. Two-round magazine, 6-second cycle between shots. The capacitor bank whines like a dentist's drill before each shot. Enough to discourage pirates in light ships. Not enough for anything with real armor. |
| **Xin-Dao Twin-Linked Autocannon** | 2 | 2 PU | Paired 30mm rotary autocannons with predictive tracking assist. Rate of fire: 200 rounds/minute per barrel. Effective range 30km. Damage: 3d8 per burst (fires in bursts of 20). Magazine holds 2,000 rounds total. The sound is apocalyptic — a buzzsaw roar that rattles everything not bolted down. +1 to attack rolls from tracking assist. |
| **Commonwealth M-7 Mass Driver** | 3 | 4 PU | Naval-grade electromagnetic launcher. Fires 100mm penetrator rounds at 8 km/s. Effective range 200km. Damage: 6d8 per hit, ignores first 2 points of hull armor. Five-round magazine, 12-second cycle. When it fires, every light on the ship dims for a half-second as the capacitors dump. The round arrives before the target hears anything. Serialized. Tracked. Very, very illegal for civilians. |

#### Weapons — Hardpoint 2 (Secondary/Point Defense)

| Name | Tier | Power | Effect |
|------|------|-------|--------|
| **Meridian PDC-3 Point Defense Cluster** | 1 | 1 PU | Three small-caliber automatic guns with basic tracking. Designed to intercept incoming missiles and debris. Automated — rolls its own attack (+3) against incoming projectiles. Damage to ships: 1d6 (not designed for it). Sounds like popcorn in a tin can. |
| **Kessler-Brandt Flak Screen** | 2 | 2 PU | Military-surplus area-denial system. Launches proximity-fused fragmentation shells that create a debris cloud. Intercepts missiles automatically (+5 to intercept). Can be fired offensively as a close-range shotgun blast: 4d6 damage, 10km range, hits everything in a cone. Reloading the magazine takes 2 rounds. The ship shudders when it fires. |
| **Commonwealth Interceptor Torpedo System** | 3 | 4 PU | Smart torpedo launcher with autonomous pursuit capability. Carries 4 torpedoes (reloads at station). Each torpedo: 8d6 damage, 500km range, +7 to hit, can pursue for 3 rounds. Torpedoes can be spoofed (Signals Intelligence DC 18 to decoy). The launch tubes are external — you hear a hollow thunk, then silence, then the distant flare of the motor igniting. |

#### Sensors

| Name | Tier | Power | Effect |
|------|------|-------|--------|
| **NavCom Standard Sensor Package** | 1 | 1 PU | Basic radar, thermal, and optical sensors. Detection range 100,000km for ship-sized objects. Enough to not hit anything and file a proper flight plan. No stealth detection capability. Scan resolution: can identify ship class at 50,000km. The display is a flat green scope that looks like it hasn't been updated since your grandfather was flying. |
| **Aegis Military LIDAR Array** | 2 | 2 PU | Active LIDAR with multi-spectrum thermal imaging. Detection range 500,000km. Can detect stealth-coated ships at 100,000km (Sensors check DC 15). Targeting assist: +2 to weapon attack rolls when locked on. Scan resolution: can identify ship model and loadout at 200,000km. The array rotates on the hull with a faint mechanical whir — three articulated pods sweeping in coordinated arcs. |
| **Commonwealth Deep-Space Passive Array** | 3 | 4 PU | Mil-spec sensor suite with passive detection capability. Detection range 2,000,000km. Detects stealth ships at 500,000km without revealing your own position (passive mode). Targeting assist: +4 to weapon attack rolls. Can intercept unencrypted communications within range. Scan resolution: can read hull markings and detect life signs at 100,000km. The array is enormous — a deployable lattice that extends 40 meters from the hull, gossamer-thin and terrifyingly delicate. Takes 10 minutes to deploy or retract. |

#### Hull Plating

| Name | Tier | Power | Effect |
|------|------|-------|--------|
| **Standard Composite Plating** | 1 | 1 PU | Layered ceramic-steel composite. Ship Armor Class: 12. Damage reduction: 1. Handles micrometeorites and minor debris. Dents, scratches, weathers. Every ship in a frontier port looks like this — patchwork grey with scorch marks and filler compound where the worst hits landed. |
| **Reactive Armor System** | 2 | 2 PU | Explosive-reactive panels over composite base. Ship AC: 15. Damage reduction: 3. Reactive panels detonate outward on impact, disrupting incoming projectiles. Each panel is single-use — after 3 hits to the same section, that section reverts to base composite (AC 12, DR 1). Replacement panels cost 500 CSC per set. You can hear them go off from inside — a sharp crack, then silence. Crew learns not to flinch. |
| **Commonwealth Ablative Plating** | 3 | 4 PU | Self-regenerating ablative layer over hardened titanium-ceramic core. Ship AC: 18. Damage reduction: 5. Ablative layer boils off on impact, dispersing energy. Regenerates 1 DR per hour in non-combat conditions. The hull has a distinctive blue-black sheen that Commonwealth crews call "dress blues." Almost impossible to source outside military channels. |

#### FTL Drive

| Name | Tier | Power | Effect |
|------|------|-------|--------|
| **Tanaka-Fuji Standard Jump Drive** | 1 | 1 PU | Basic FTL. Maximum range: 10 light-years per jump. Transit time: 1d6+4 hours per light-year. Drift Exposure: base 1d4 + transit hours. Cooldown: 24 hours between jumps. The transition is rough — reality tears like wet paper and the ship groans through every beam. Most crews take sedatives. The drive housing vibrates at a frequency that makes your fillings ache. |
| **Tanaka-Fuji Shielded Jump Drive** | 2 | 2 PU | Military-surplus FTL with Drift shielding. Maximum range: 20 light-years per jump. Transit time: 1d4+2 hours per light-year. Drift Exposure: base 1d4 + transit hours **-2** (minimum 1). Cooldown: 12 hours. The transition is smoother — still wrong, still nauseating, but the shielding keeps the worst of it out. The drive emits a low harmonic during transit that some crews find soothing and others find deeply unsettling. |
| **Experimental Corridor Drive** | 3 | 4 PU | Prototype technology reverse-engineered from Builder artifacts. Can use Builder corridors — pre-existing FTL routes with stable geometry. Maximum range: 50 light-years per jump (corridor) or 25 light-years (open Drift). Transit time: 1d4 hours per jump (corridor) or 1d4+2 hours per light-year (open). Drift Exposure: **-1d4** (corridor, minimum 0) or base -2 (open). Cooldown: 6 hours. The corridor transition is eerie — instead of the usual violent tear, reality folds neatly, like a page turning. The ship moves through structured space that someone built. The walls of the corridor are visible if you look out a viewport. Don't look. |

#### Auxiliary

| Name | Tier | Power | Effect |
|------|------|-------|--------|
| **Cargo Crane / Tractor Beam** | 1 | 1 PU | Short-range tractor system for docking, cargo transfer, and salvage. Range: 500 meters. Can move objects up to 50 tons. Useful for pulling wreckage into the cargo bay, docking with disabled ships, or nudging debris out of the flight path. The beam is visible in atmosphere — a shimmering distortion cone. In vacuum, you only know it's working by the way things start to move. |
| **ECM Suite (Electronic Countermeasures)** | 2 | 2 PU | Military-surplus jamming and spoofing package. Can jam enemy sensors (-4 to their Sensors checks against you), spoof transponder identity (Signals Intelligence DC 16 to see through it), and deploy electromagnetic chaff clouds (missiles must reacquire, Sensors DC 14). Active jamming reveals your position to anyone with half-decent sensors. The suite draws enough power that the lights perceptibly dim when it activates. Everything electronic within 20 meters of the emitter array behaves strangely — datapads glitch, comms crackle. |
| **Commonwealth Medical Bay / AI Core** | 3 | 4 PU | Choose one at installation: **Advanced Medical Bay** — full surgical suite with diagnostic AI, drug synthesizer, and cryogenic stasis pod. Heals 2d8+4 HP per hour of treatment (vs 1d8 standard rest). Can stabilize any injury short of death. Can synthesize most medications given raw materials. Can perform surgery (DC 15 Medicine check with +4 from equipment). OR **AI Core Expansion** — dedicated processing module for AUBREY. Unlocks advanced analysis: +2 to all Signals Intelligence and Engineering checks made aboard ship, real-time tactical overlay during combat (+1 to all weapon attack rolls), and autonomous ship operation for up to 4 hours (AUBREY can fly while crew sleeps, but won't fight — she'll wake you). |

---

## 2. Spacer Skills

Six skills for life beyond atmosphere. These replace standard tool proficiencies for spacer-specific tasks. A character proficient in a Spacer Skill adds their proficiency bonus. A character without proficiency can still attempt most checks but rolls straight ability.

### 2.1 Astrogation (INT)

The art of getting from here to there without dying. Plotting courses through three-dimensional space, calculating delta-v budgets, reading star charts, managing orbital mechanics, and — when everything goes wrong — pulling off the kind of maneuver that people name after you.

| DC | Example Task |
|----|-------------|
| 8 | Plot a standard course between two well-charted systems on established routes. Read a nav beacon. Calculate fuel for a routine transit. |
| 12 | Plot a course through a moderately trafficked region with known hazards. Execute a standard orbital insertion. Calculate a fuel-efficient transfer orbit. Identify your position from star positions alone. |
| 15 | Plot a course through uncharted space with partial survey data. Execute an emergency deceleration burn without structural damage. Calculate a gravity-assist slingshot around a gas giant. Navigate an asteroid field at speed. |
| 18 | Plot a micro-jump (sub-light-year FTL hop) with precision exit coordinates. Execute a combat-speed atmospheric skip — using a planet's upper atmosphere to change vector without slowing down. Navigate a debris field from a recent battle while avoiding active weapons fire. |
| 22 | Plot a Drift course that minimizes exposure by threading between known anomaly zones. Execute a synchronized multi-vector approach (arrive at a target from two directions simultaneously using drones or allied ships). Calculate a three-body orbital insertion with no nav computer. |
| 25 | Plot a course through an unstable Builder corridor that's partially collapsed. Execute a cold-start emergency jump with no pre-plotted course (you'll arrive *somewhere*). Navigate inside a Drift storm — something that the manual says is impossible. |

### 2.2 Engineering (INT)

The hands-on skill. Repairing hull breaches, rerouting power through backup conduits, diagnosing a fault from the sound the reactor makes, and improvising solutions from whatever's in the parts locker. For a trained electronics engineer, this is where years of real expertise pay off.

| DC | Example Task |
|----|-------------|
| 8 | Replace a blown fuse or tripped breaker. Restart a system after a clean shutdown. Identify a component by sight. Read a schematic. Check power draw with a multimeter. |
| 12 | Diagnose a short circuit from symptoms. Reroute power around a damaged relay — basic impedance matching to prevent signal reflection on the bypass. Patch a non-critical hull breach with sealant. Swap a module with proper tools and a schematic. Recalibrate a sensor array that's drifted out of alignment. |
| 15 | Repair a damaged system mid-combat with improvised tools. Trace an intermittent fault through a wiring harness — measuring signal-to-noise ratios at junction points to isolate the degraded connection. Manage thermal runaway in an overloaded power bus (reroute load, increase cooling, shed non-essential draw). Reverse-engineer a common commercial component without documentation. |
| 18 | Jury-rig a destroyed system into partial functionality using salvaged parts. Perform PCB-level repair on a damaged control board — bridging burned traces, matching impedance on replacement components, reflowing solder on heat-damaged joints. Modify a module to exceed its rated specifications (risk of failure, but +1 tier performance temporarily). Build a functioning device from scrap with a clear purpose (beacon, jammer, detonator). |
| 22 | Interface two incompatible systems from different manufacturers/species. Modify the ship's power regulation to accept a non-standard reactor (alien, prototype, or salvaged). Diagnose and repair damage to the FTL drive during transit without shutting it down (catastrophic if failed). Design and fabricate a custom circuit board from raw materials given access to a proper workshop. |
| 25 | Repair Builder technology. Reverse-engineer mil-spec encryption hardware. Modify the reactor to safely exceed its rated output by 50% (requires understanding the full thermal envelope, power regulation cascade, and failsafe architecture). Interface a human system with Drift-touched technology that shouldn't be compatible with anything. |

### 2.3 Xenobiology (INT/WIS)

Everything non-human. Alien species, Drift phenomena, Builder artifacts, unknown organisms, and the weird stuff that doesn't fit any other category. Use INT for analytical assessment, WIS for intuitive recognition.

| DC | Example Task |
|----|-------------|
| 8 | Identify a known alien species on sight. Recognize common Drift flora/fauna from training materials. Determine if alien food is safe for human consumption (common species). |
| 12 | Assess the threat level of an unknown organism from observed behavior. Identify a Builder artifact as Builder-origin (not what it does, just what it is). Recognize signs of Drift contamination in organic matter. Determine an alien species' basic biology — atmosphere needs, diet, vulnerabilities. |
| 15 | Predict the behavior of an unknown organism from anatomical observation. Assess the function of a Builder artifact from its form and energy signature. Identify the biological effects of an unknown Drift phenomenon. Perform first aid on an alien species you've encountered before. |
| 18 | Identify a completely unknown organism's taxonomy, biology, and probable threat level from a brief encounter. Determine the operating principles of a Builder artifact through careful examination. Recognize the early signs of Drift mutation in a human crew member. Synthesize a counter-agent for alien toxin with proper lab equipment. |
| 22 | Communicate basic concepts with a non-verbal alien intelligence through behavioral observation. Activate a Builder artifact safely. Predict how a Drift anomaly will evolve over time. Identify the species that built a ruin from fragmentary remains thousands of years old. |
| 25 | Understand Builder language or notation. Predict a Drift entity's behavior or motivation. Interface biologically with alien technology (risky — requires WIS save or Drift Exposure). Perform surgery on a species you've never encountered using first principles of comparative anatomy. |

### 2.4 Zero-G Combat (DEX/STR)

Fighting without gravity is nothing like fighting on the ground. Every action has an equal and opposite reaction. Fire a gun and you spin. Throw a punch and you both go flying. The good ones learn to use it. Use DEX for finesse and maneuvering, STR for brute-force actions and grappling.

| DC | Example Task |
|----|-------------|
| 8 | Move in a straight line in microgravity without tumbling. Fire a weapon while braced against a surface. Activate mag-boots on a hull surface. Orient yourself after being spun. |
| 12 | Fight effectively in zero-G with mag-boots (melee or ranged). Perform a controlled EVA translation between two points with handholds. Use recoil from a weapon to change your vector intentionally. Board a ship through a standard airlock under non-combat conditions. |
| 15 | Fight in free-float without mag-boots — maintain orientation and attack effectively. Perform a boarding action against a hostile ship (breach and enter while under fire). Use the environment to ricochet off surfaces and change direction mid-combat. Sprint along a hull exterior in mag-boots while the ship is maneuvering. |
| 18 | Engage multiple opponents in free-float and maintain spatial awareness of all of them. Perform a zero-G breach-and-clear of a compartment (entry, threat assessment, engagement in under 6 seconds). Use an opponent's mass and momentum against them — redirect a charging enemy into a wall or out an airlock. Fight on the exterior of a ship during combat maneuvers. |
| 22 | Fight effectively in a debris field — using cover that's moving, changing vector mid-engagement, tracking targets through tumbling wreckage. Perform an unassisted EVA transfer between two ships that are maneuvering relative to each other. Disarm a zero-G opponent and use their weapon in the same motion. |
| 25 | Fight in hard vacuum with a compromised suit and still function effectively. Perform a zero-G insertion through a hull breach on a spinning ship. Engage an opponent in Drift-warped gravity where physics is unreliable and directions keep changing. |

### 2.5 Signals Intelligence (INT/WIS)

The electronic battlespace. Intercepting communications, analyzing sensor data, jamming enemy systems, detecting anomalies in the EM spectrum, and understanding what the universe is saying on every frequency. Use INT for technical analysis, WIS for pattern recognition and intuitive detection.

| DC | Example Task |
|----|-------------|
| 8 | Monitor standard communication channels. Read unencrypted sensor data. Identify a ship by its transponder signal. Detect an active radar ping directed at you. Tune a communications array to a known frequency. |
| 12 | Intercept and decode lightly encrypted civilian communications. Perform basic spectrum analysis — identify signal types, frequencies, and approximate origin bearing. Detect a ship running silent at medium range (they're trying not to be seen but don't have mil-spec stealth). Identify jamming and switch to a clear frequency. |
| 15 | Crack standard military encryption given time (1d4 hours). Perform detailed RF analysis — identify specific transmitter hardware from signal characteristics, detect frequency-hopping patterns, isolate a weak signal from background noise. Spoof a transponder signal convincingly. Detect anomalous electromagnetic emissions that don't match any known source (Drift phenomena, unknown technology, hidden installations). |
| 18 | Crack current-generation military encryption in the field (1d4 x 10 minutes). Analyze an alien transmission for structure and meaning without understanding the language. Perform real-time electronic warfare — jam enemy communications while maintaining your own through spread-spectrum techniques and adaptive antenna patterns. Detect a mil-spec stealth ship from its thermal shadow or drive emission residuals. |
| 22 | Crack top-tier encryption (Commonwealth black-site level). Intercept and decode Drift-space transmissions (signals that shouldn't exist — they propagate through the Drift itself and arrive before they're sent). Locate a hidden installation from its passive electromagnetic emissions alone — tracing waste heat, power line harmonics, and communication leakage. Perform full electronic order of battle — identify every ship, station, and satellite in a system from their EM signatures. |
| 25 | Decode Builder signal architecture. Communicate through the Drift (experimental — requires FTL drive modification and may attract attention). Detect a transmission that's been erased — reconstruct deleted communications from residual EM echoes in local space (only works within hours of transmission). Interface directly with an alien communication system. |

### 2.6 Command (CHA/WIS)

Leadership under fire. Managing crew, giving tactical orders, maintaining morale in the long dark between stars, reading people, and making the hard calls that nobody else wants to make. Use CHA for inspiring and persuading, WIS for reading situations and people.

| DC | Example Task |
|----|-------------|
| 8 | Give a routine order to a loyal crew. Maintain composure in a mildly stressful situation. Read obvious emotional states in a conversation. Delegate tasks efficiently during standard operations. |
| 12 | Inspire a nervous crew before a dangerous transit. Give clear tactical orders under pressure (+1 to crew's next relevant check). Talk down a frightened civilian. Detect when someone is lying about something they're not good at hiding. Coordinate crew actions during an emergency (fire, hull breach, system failure). |
| 15 | Rally a demoralized crew after a defeat or loss. Issue complex multi-stage tactical orders during ship combat (two crew members get +1 to their next checks). Negotiate with a hostile party who has reason to shoot first. Read someone's hidden agenda from conversational subtext. Maintain crew cohesion during extended hardship (low supplies, no shore leave, dangerous territory). |
| 18 | Inspire a crew to attempt something genuinely suicidal and believe they'll survive. Coordinate a full ship's crew during a crisis — everyone knows their role, everyone moves, no one freezes (+2 to all crew checks for the next round). Talk your way past a Commonwealth checkpoint with forged papers and a wanted ship. Detect a deep-cover operative through behavioral inconsistencies. |
| 22 | Prevent a mutiny through force of personality alone. Issue a tactical order so precise and well-timed it changes the outcome of an engagement (one crew member gets advantage on their next check). Convince a hostile faction to stand down when they have every advantage. Read the unspoken power dynamics in a room full of people you've never met. |
| 25 | Inspire absolute loyalty in someone who was planning to betray you. Coordinate multiple ships in combat as a fleet commander. Negotiate a ceasefire between two factions that are actively shooting at each other. See through a deception so complete that the deceiver believes their own cover story. |

---

## 3. Drift Navigation

### 3.1 Overview

FTL travel in the Drift universe requires transiting through a parallel dimensional space called the Drift. It is not hyperspace. It is not a wormhole. It is a place. The physics are wrong there. Time doesn't flow consistently. Spatial geometry is non-Euclidean. Electromagnetic radiation behaves differently. And there are things in the Drift — remnants, echoes, or entities. Nobody agrees on which.

The Commonwealth's official position is that the Drift is a navigable dimensional anomaly and that all reported "encounters" during transit are the result of sensory distortion and psychological stress. This is the lie they tell cadets. Experienced spacers know better. They've heard the whispers. They've seen the lights that move against the transit vector. They've lost time — not minutes, but hours, arriving days before they should have or weeks after.

Most people sleep through transit. Smart people sleep through transit. The ones who stay awake learn things they can't unlearn.

### 3.2 Jump Procedure

Every FTL transit follows the same five-step sequence. Each step requires a check. Failure at any step has consequences.

**Step 1: Plot Course**
- **Check**: Astrogation (DC varies)
- DC 8 for well-charted routes between major systems
- DC 12 for secondary routes or routes with known hazards
- DC 15 for uncharted space or partially surveyed regions
- DC 18 for micro-jumps requiring precision exit coordinates
- DC 22+ for unstable corridors or Drift storm navigation
- **Failure**: Course is off. Add 1d6 hours to transit time. Exit coordinates are imprecise (1d100 x 1,000km off target).
- **Critical Failure (miss by 5+)**: Course is dangerously off. Add 2d6 hours transit, exit in unknown location, +1d4 Drift Exposure.

**Step 2: Spool FTL Drive**
- **Check**: Engineering DC 10 (DC 14 if drive is damaged, DC 18 if jury-rigged)
- Spooling takes 10 minutes for a healthy drive. Rushing it (1 minute) adds +4 to DC.
- **Failure**: Drive fails to spool. Must wait 1d4 x 10 minutes and try again. If in combat, that time matters.
- **Critical Failure**: Drive spools but with instability. Transit exposure doubled. Engineering DC 15 during transit each hour or the drive hiccups — violent course correction, 2d6 bludgeoning damage to unsecured crew and cargo.

**Step 3: Enter the Drift**
- No check — the transition is automatic once the drive engages.
- Narrate the transition: Reality cracks. Color drains from everything for a half-second, then floods back wrong — blues too blue, reds shifted toward violet. The ship groans through its frame like something is pulling it in two directions. There's a sound no one can describe but everyone recognizes — a tearing, a folding, a chord struck on an instrument that shouldn't exist. Then the viewports go white, and the white ripples, and you're through.
- Crew members without Drift experience must make a WIS save DC 10 or be nauseated for 1d4 hours (disadvantage on all checks).

**Step 4: Transit**
- Duration based on distance and drive tier (see FTL Drive modules).
- Roll for Drift Events once per 4 hours of transit (see 3.4).
- Crew can perform normal shipboard activities, but all INT and WIS checks take a -1 penalty during Drift transit (the wrongness of the place wears on cognition).
- The Drift is visible through viewports. It looks different to every person. Common descriptions: an ocean of pale light, a forest of crystalline structures, an infinite corridor, static on every frequency. Some people see faces. Don't look too long.

**Step 5: Exit the Drift**
- **Check**: Astrogation DC 10 (familiar space), DC 14 (unfamiliar space), DC 18 (if course was imprecise from Step 1 failure)
- **Success**: Clean exit at plotted coordinates.
- **Failure**: Exit 1d100 x 10,000km off target. Orientation scrambled — takes 1d4 hours to get bearings.
- **Critical Failure**: Exit is violent. Ship takes 2d6 system damage, crew takes 1d6 bludgeoning. Location unknown — Astrogation DC 15 to determine position.

### 3.3 Drift Exposure

Cumulative. Tracked on both the character sheet and ship log. Every living thing that passes through the Drift absorbs something. The more jumps, the more exposure. It accumulates faster than it fades.

**Base Exposure per Jump**: 1d4 + transit hours (round up)

**Modifiers**:
| Modifier | Effect |
|----------|--------|
| Shielded Jump Drive (Tier 2) | -2 to exposure total |
| Builder Corridor transit | -1d4 to exposure total (minimum 0) |
| Damaged FTL Drive | +1d4 to exposure total |
| Extended transit (+4 hours beyond base estimate) | +1 per 4 extra hours |
| Awake during transit | +1 (sleeping reduces sensory input) |
| Previous exposure 16+ | +1 (cumulative sensitivity) |

**Exposure Thresholds**:

| Level | Range | Effects |
|-------|-------|---------|
| **Clean** | 0-5 | No effects. Normal transit. Mild nausea on entry and exit that passes quickly. AUBREY reports nominal biometrics. |
| **Touched** | 6-15 | Occasional deja vu. Minor time distortion during jumps — you check the clock and it's later or earlier than expected by minutes. Vivid dreams that you remember in unusual detail. WIS save DC 10 after each jump or experience a brief vision — a flash of an image, a few words spoken in a voice you don't recognize, a smell that doesn't belong on a ship. The visions are disorienting but brief. AUBREY notes slightly elevated neural activity during transit. |
| **Exposed** | 16-25 | Waking visions at random moments, not just during transit. -1 to WIS checks during Drift transit. Hearing whispers at the edge of audibility — sometimes in languages you know, sometimes not. Noticing impossible correlations — a pattern in the stars that matches a circuit diagram, a face in the Drift that looks like someone you'll meet tomorrow. AUBREY detects anomalous brain activity: unusual theta-wave patterns during sleep, occasional micro-seizure activity in the temporal lobe. She recommends shore leave. |
| **Saturated** | 26-35 | Sustained hallucinations possible even in normal space. Disadvantage on WIS checks during Drift transit. Losing small amounts of time — minutes, occasionally an hour. You're somewhere, then you're somewhere else, and the clock has moved. Crew notices behavioral changes: thousand-yard stare, talking to yourself, responding to sounds no one else hears. The visions now contain verifiable information — names, coordinates, events that haven't happened yet. AUBREY flags a medical alert and recommends grounding. |
| **Critical** | 36+ | Reality fractures at the seams. Cannot distinguish vision from reality during Drift transit without a WIS save DC 15. DM may call for WIS saves to resist acting on visions that feel absolutely real. Possible dissociative episodes: hours of lost time, waking in locations you don't remember going to, logs showing actions you don't remember taking. Other crew members are afraid of you. AUBREY flags emergency medical status and may recommend cryo-stasis for transit. The visions are no longer fragmentary — they're coherent, detailed, and feel more real than the ship around you. Whatever is in the Drift, it knows your name. |

**Recovery**:
- 1 point per full day (24 hours) in normal space, at rest.
- Active duty in normal space: 1 point per 2 days.
- **Driftanol** (anti-Drift medication): Suppresses symptoms and reduces exposure by 1d4 points temporarily (8 hours). Does not truly reduce exposure — when it wears off, symptoms return at full intensity. Costs 200 CSC per dose. Addictive with regular use (WIS save DC 12 after 5th consecutive dose or develop dependency).
- Certain Builder artifacts have unknown effects on exposure. Some seem to reduce it. Some seem to do something else entirely.

### 3.4 Drift Events Table

Roll d20 once per 4 hours of Drift transit. At Exposure 16+, roll twice and take the worse result.

| d20 | Event |
|-----|-------|
| 1 | **Hull Contact.** Something hits the ship from outside. Not debris — there's no debris in the Drift. A single impact, heavy, deliberate. Hull integrity holds, but sensors register a mass pressed against the outer hull for 1d4 minutes before it releases. Exterior cameras show nothing. There's a mark on the hull after exit — a handprint, or something shaped like one, burned into the plating at 400 degrees. |
| 2 | **Time Slip.** The ship's clocks disagree. Bridge says it's been 3 hours. Engineering says 7. Both are right — their clocks match their local experience. Takes 1d4 hours to resynchronize. One crew member is 1d4 hours older than they should be. |
| 3 | **The Voice.** The ship's internal comm system activates on its own. A voice speaks — calm, clear, and human. It says a name. One of the crew recognizes it as someone they lost. Comms logs show no activation. WIS save DC 13 for the affected crew member or they're shaken (disadvantage on checks for 1 hour). |
| 4 | **Sensor Ghost.** Sensors detect another ship running a parallel course, 2,000km off the port beam. Same heading, same speed. It matches the profile of the player's ship exactly. It doesn't respond to hails. It's gone after 1d6 hours. If the player scans it (Sensors DC 15), the readings are identical to their own ship — same power signature, same mass, same crew count. |
| 5 | **Navigation Drift.** The plotted course shifts by 1d4 degrees without input. Astrogation DC 12 to correct. If uncorrected, adds 1d6 hours to transit and the exit is off-target. |
| 6 | **Power Fluctuation.** Reactor output drops by 2 PU for 1d4 hours. Systems may go offline depending on power budget. Engineering DC 12 to identify cause (there is no cause — it corrects itself). |
| 7 | **Whisper Frequency.** AUBREY detects a signal on a frequency that shouldn't propagate in the Drift. Signals Intelligence DC 14 to isolate it. Success: it's a repeating sequence — coordinates in a system the player hasn't been to. Failure: just static. Either way, it stops after 20 minutes. |
| 8 | **Crew Nightmare.** One crew member (random or lowest loyalty) has a violent nightmare and wakes screaming. They won't talk about it. -1 loyalty until they get a full rest cycle in normal space. If the player asks the right questions (Command DC 14), the crew member describes seeing the destination before arrival — but wrong, ruined, burning. |
| 9 | **Luminous Debris.** The viewports show something drifting past — wreckage, but it's glowing faintly. It looks like a ship, but the design is wrong. Too many angles. The wreckage tumbles past over the course of an hour and is gone. Xenobiology DC 15: the design doesn't match any known species. The metal, if it is metal, is warm. |
| 10-11 | **Uneventful Transit.** Nothing happens. The Drift is empty and quiet. This is somehow worse. |
| 12 | **Static Bloom.** All electronics display a burst of static simultaneously — screens, comms, sensors, even the coffee maker's display. Lasts 6 seconds. When it clears, everything is normal. Engineering DC 10 confirms no damage. If anyone was looking at a screen during the bloom, they saw an image in the static. Everyone saw something different. |
| 13 | **Mild Spatial Distortion.** Gravity fluctuates for 1d4 minutes. Objects drift, liquids float, crew stumbles. No damage, but anything unsecured goes flying. DEX save DC 10 or take 1d4 bludgeoning from bouncing off a bulkhead. |
| 14 | **Temperature Drop.** One compartment of the ship drops to near-freezing for 1d4 hours. Environmental systems show nominal — the cold isn't registering on any sensor. It's just there. Breath mists. Frost forms on surfaces. Then it's gone. |
| 15 | **AUBREY Anomaly.** The ship's AI pauses mid-sentence, then says something she shouldn't know — a detail about a crew member's past, a fact about the destination that hasn't been briefed, or a phrase in a language she doesn't have in her database. She has no record of saying it. AUBREY herself is confused. |
| 16 | **Clear Passage.** The Drift feels... calm. Ordered. Like someone swept the path clean. Transit time reduced by 2 hours. Drift Exposure reduced by 1 for this jump. If the player has Exposure 16+, they feel watched — not hostile, but attentive, like a nurse checking vitals. |
| 17 | **Signal Echo.** The ship receives a transmission from itself — a message the player will send in the future. The content is garbled but partially intelligible (DM provides a cryptic fragment relevant to an upcoming plot event). Signals Intelligence DC 16 to extract more detail. |
| 18 | **Builder Marker.** Sensors detect a structure in the Drift — a geometric shape, perfectly regular, hanging in the non-space. It's clearly artificial. It does not appear on any chart. If approached (Astrogation DC 15 to maneuver in the Drift), it can be scanned (Xenobiology DC 16): Builder origin, function unknown, but it's emitting a low-power signal toward a specific real-space coordinate. |
| 19 | **Vision (Player).** The player character receives a full sensory vision. They see a place, a person, or an event. It feels completely real — they can smell it, feel the temperature, hear ambient sound. It lasts 1d4 minutes subjective time (seconds real time). WIS save DC 14 or +1 Drift Exposure. The vision contains one piece of genuinely useful information buried in the imagery. |
| 20 | **The Corridor Opens.** The ship's sensors detect a Builder corridor — a stable FTL lane, previously uncharted. It intersects the current transit path. The player can choose to enter it (reduces remaining transit time by half, -1d4 Drift Exposure) or ignore it. If entered, mark it on the star chart. It leads somewhere. Whether the player wants to go there is another question. |

### 3.5 Visions

Visions are the DM's primary tool for delivering mystery, foreshadowing, and clues. They are also the primary sign of Drift deterioration. The player should never be sure which.

**How Visions Work (DM Guide)**:

- **Exposure 0-5**: No visions. Transit is just unpleasant.
- **Exposure 6-15**: Visions are brief flashes — a face, a word, a smell. Easy to dismiss. The content is ambiguous and could be coincidence. Deliver one per jump, maximum.
- **Exposure 16-25**: Visions are scenes — 10-30 seconds of full sensory experience. They contain specific, verifiable details (a name the player will hear next session, a location they'll visit, an event that's happening elsewhere right now). Deliver one per jump, and occasionally one in normal space when the player is tired or stressed.
- **Exposure 26-35**: Visions are extended and interactive. The player can look around, examine details, sometimes hear conversations. They contain critical plot information that the player cannot get any other way. But they also contain distortions — details that are wrong, people who say things they wouldn't say, places that are slightly off. The player must learn to filter signal from noise. Deliver 1-2 per jump and 1 per day in normal space.
- **Exposure 36+**: Visions are indistinguishable from reality. The DM may narrate a scene without telling the player it's a vision. Only when details don't match (a dead NPC is alive, a destroyed location is intact, the player has equipment they don't have) should the player start to question. This is the terrifying stage — the player can't trust their own senses. Use sparingly but ruthlessly.

**Vision Content Should**:
- Be delivered as sensory experiences, not exposition. The player sees, hears, feels, smells. They don't read a text crawl.
- Always contain one true thing and at least one ambiguous or false thing (at Exposure 16+).
- Reference real campaign elements — NPCs, locations, factions, events. Never invent vision-only content that doesn't connect to the actual game.
- Escalate in coherence and accuracy as exposure increases. Early visions are noise. Later visions are signal with noise. Late-stage visions are almost entirely signal — which is worse, because it means the Drift is inside the player's head.

### 3.6 Builder Corridors

Pre-existing FTL routes built by a civilization that vanished before humanity reached the stars. The Builders left behind corridors — stable tunnels through the Drift with fixed entry and exit points, consistent geometry, and vastly reduced Drift exposure.

**Properties**:
- Fixed routes between fixed points. You enter at Point A, you exit at Point B. No deviation.
- Transit is faster (hours, not days) and safer (reduced exposure, minimal Drift events).
- The corridors have walls. They're visible through viewports — smooth, dark surfaces that reflect the ship's running lights. The geometry is wrong but consistent. Some crews describe it as flying through the inside of a bone.
- Corridors are stable but not eternal. Some have degraded — partial collapses, unstable sections, debris from ships that didn't make it. Navigating a degraded corridor is Astrogation DC 18+.
- Some corridors are charted and heavily trafficked. These are the safest FTL routes in known space — trade routes, military supply lines, colonial connections.
- Some corridors are charted but restricted. The Commonwealth controls access to several military-relevant corridors.
- Some corridors are uncharted. They're out there. Entry points can be detected (Sensors DC 18 during Drift transit, or DC 22 from normal space). Where they go is unknown until someone flies through.
- Some corridors go places nobody should go. Destinations with no stars, no planets, nothing on any chart. Just coordinates in empty space — except the Builder Markers suggest they weren't always empty.

**Known Corridor Network** (starting campaign):
Specific routes will be charted on the star map asset. The player begins knowing 3-4 major corridors (common knowledge) and will discover others through exploration, quest rewards, and Drift visions.

---

## 4. Field Repairs & Jury-Rigging

Ships break. That's not a possibility, it's a schedule. The question is whether the engineer fixes it before the next thing breaks.

### 4.1 Salvage

Everything out here is a potential parts bin.

| Source | Typical Grade | Examples |
|--------|--------------|---------|
| Wreckage / battle debris | Scrap | Bent hull plate, fused wiring, shattered optics. Good for raw materials only. |
| Derelict ships | Functional | Intact modules (often outdated), sealed cargo, surviving electronics. Need inspection before use. |
| Station markets / junkyards | Functional to Military | Tested and graded components, surplus military gear, refurbished modules. Costs money but saves time. |
| Military salvage (restricted) | Military | Intact mil-surplus equipment from battlefield recovery. Commonwealth claims ownership of all military salvage — possession without authorization is a crime. |
| Builder artifacts | Exotic | Unknown composition, unknown function, unknown risk. Valuable to researchers, collectors, and the desperate. |

**Salvage Procedure**: Locate salvage (Sensors check), assess safety (Engineering or Xenobiology check to confirm it's not irradiated, booby-trapped, or corroded beyond use), extract (Engineering check, DC based on conditions — EVA in a debris field is harder than docking with a stable derelict), assess quality (Engineering DC 12 to grade the salvage accurately).

### 4.2 Repairs

Standard repairs restore a damaged system to full functionality using proper parts and procedures.

| Damage Severity | Engineering DC | Time | Parts Required |
|----------------|---------------|------|---------------|
| Minor (flickering, reduced performance) | DC 10 | 1 hour | Basic supplies (always available aboard ship) |
| Moderate (system at half effectiveness) | DC 14 | 2-4 hours | Functional-grade components (from stores or salvage) |
| Severe (system offline) | DC 18 | 6-12 hours | Matching replacement parts or skilled fabrication |
| Critical (system destroyed) | DC 22 | 24+ hours | Full replacement module or shipyard facilities |

### 4.3 Jury-Rigging

When you don't have the right parts, enough time, or a stable surface to work on. Jury-rigs are temporary — they work, but they won't last.

- **DC**: Repair DC -4 (easier to slap together, harder to make last).
- **Time**: One-quarter of standard repair time.
- **Parts**: One grade lower than proper repair (Scrap instead of Functional, etc.).
- **Lifespan**: 1d6 uses or 1d6 days (whichever comes first), then the fix degrades one severity level. A jury-rigged fix that degrades becomes the original damage plus a Quirk.
- **Stacking**: Jury-rigging a jury-rig adds +4 to the DC and the result is fragile — 1d4 uses or days.

### 4.4 Proper Repairs

Done at a shipyard, station workshop, or with a well-equipped engineering bay and proper parts.

- **DC**: As standard Repairs table.
- **Time**: As standard Repairs table.
- **Result**: Permanent fix. System restored to full rated performance.
- **Bonus**: If the Engineering check exceeds the DC by 5+, the repair is clean enough to also clear one existing Quirk on that system.

### 4.5 Failure Table

| Miss DC By | Result |
|-----------|--------|
| 1-4 | **Quirk.** The repair works, but with unintended behavior. The system does something extra — a repaired sensor array pings at random intervals, a patched hull section creaks loudly in temperature changes, a rerouted power conduit runs warm. Functional but annoying, and potentially a problem at the worst moment. |
| 5-9 | **Unstable.** The repair holds for 1d6 uses or activations, then fails again — returning to the original damage state. The engineer knows it's unstable (they can feel it). Proper parts and a second attempt can fix it, but the window is limited. |
| 10+ | **Catastrophic.** The part is destroyed. The repair attempt made it worse. The system takes an additional severity level of damage (Moderate becomes Severe, Severe becomes Critical). If the system was already Critical, something adjacent is damaged too — fire, electrical cascade, or structural compromise in the surrounding area. 2d6 damage to anyone in the compartment. |

---

## 5. Crew Loyalty System

A ship runs on trust. The captain gives orders; the crew follows them. That's the deal. But trust is earned, spent, and sometimes broken.

### 5.1 Loyalty Scale

Every crew member has a Loyalty score from 1 to 10. Starting loyalty depends on how they were recruited and their initial disposition toward the captain.

| Score | State | Description |
|-------|-------|-------------|
| 1 | **Mutinous** | Actively working against the captain. Will sabotage, steal, or coordinate with enemies if the opportunity arises. Waiting for the right moment. |
| 2 | **Hostile** | Won't follow dangerous orders. Will obey routine tasks with visible contempt. Looking for a way off the ship at the next port. May be talking to other crew. |
| 3 | **Resentful** | Questions orders openly. Does minimum required work. Complains to other crew. Will follow orders in a crisis but slowly and poorly. |
| 4 | **Discontent** | Unhappy but functional. Follows orders with visible reluctance. Morale is low. Does good work when watched, mediocre work when not. |
| 5 | **Neutral** | Professional. Does the job as specified, nothing more. No particular attachment to the captain or the ship. Here for the paycheck. |
| 6 | **Professional** | Solid crew member. Takes initiative on routine tasks. Comfortable with the captain's leadership. Starting to invest in the ship's success. |
| 7 | **Loyal** | Goes above and beyond. Volunteers for extra duty. Defends the captain in crew conversations. Trusts the captain's judgment on risky calls. |
| 8 | **Devoted** | Will take personal risks for the captain and the ship. Genuine affection and respect. Confides personal information. First to step up in a crisis. |
| 9 | **Bonded** | Considers the ship home and the crew family. Will put themselves in serious danger without being asked. Absolute trust. Would turn down better offers to stay. |
| 10 | **Ride or Die** | Will die for the captain without hesitation. Not suicidal — they just believe in this crew so completely that the math is simple. These people are worth it. This only happens through shared extreme experience. |

### 5.2 Loyalty Modifiers

| Event | Modifier |
|-------|----------|
| Captain risks themselves for a crew member | +2 |
| Successful mission with good pay | +1 |
| Captain remembers a personal detail and acts on it | +1 |
| Fair distribution of profits/loot | +1 |
| Captain stands up for crew against authority | +1 |
| Shore leave granted when due | +1 |
| Crew member's personal quest advanced | +2 |
| Crew member's personal quest completed | +3 (minimum loyalty 8) |
| Crew member saved from death by captain's actions | +2 |
| Captain takes the dangerous job themselves instead of ordering crew | +1 |
| Unfair profit split (captain takes lion's share) | -1 |
| Captain blames crew for own mistake | -2 |
| Crew member injured on a reckless order | -2 |
| Fellow crew member died on captain's orders | -2 |
| Captain lies to crew (and they find out) | -3 |
| Prolonged hardship with no shore leave (2+ weeks) | -1 per week |
| Captain breaks a promise | -2 |
| Captain abandons or sacrifices a crew member | -3 to all crew |
| Near-death experience with no explanation or apology | -1 |
| Unpaid wages | -1 per pay period missed |

### 5.3 Loyalty Checks

When the captain issues an order that's dangerous, morally questionable, or outside normal duty, the crew member makes a Loyalty Check.

**Roll**: d20 + Loyalty Modifier (Loyalty score - 5, so Loyalty 7 = +2, Loyalty 3 = -2)

| Order Type | DC |
|-----------|-----|
| Mildly risky (EVA repair in non-combat, entering a rough port) | DC 8 |
| Dangerous (combat stations, boarding action, hazardous salvage) | DC 12 |
| Very dangerous (suicide run, fighting overwhelming odds, Drift transit with damaged drive) | DC 16 |
| Morally questionable (smuggling, deception, abandoning someone) | DC 14 |
| Morally repugnant (murder, betrayal of allies, war crimes) | DC 20 |
| Suicidal AND morally wrong | DC 24 |

**Failure Results**:
- **Miss by 1-4**: Crew member hesitates, argues, then complies — but slowly. -1 to their check for the task. Other crew notice the hesitation.
- **Miss by 5-9**: Crew member refuses the order. They state their objection. Can be overruled with a Command check (DC 14) but that costs -1 loyalty.
- **Miss by 10+**: Crew member refuses loudly. Other crew members must make their own Loyalty checks at +2 DC (the refusal is contagious). If the captain forces the issue, -2 loyalty to the refusing member and -1 to all witnesses.

### 5.4 Mutiny Rules

When two or more crew members drop below Loyalty 3, they begin coordinating. This runs as a faction clock.

**Mutiny Clock (5 Steps)**:

| Step | Stage | Signs |
|------|-------|-------|
| 1 | **Grumbling** | Private complaints. Crew talk in small groups that go quiet when the captain enters. No overt action. Command DC 12 to detect. |
| 2 | **Organizing** | A leader emerges among the discontented. They're testing other crew — feeling out who's on their side. Loyalty checks for borderline crew (4-5) to see if they're recruited. Command DC 15 to detect. |
| 3 | **Planning** | The mutineers have a plan: take the ship at a specific moment (during Drift transit, at port, during a crisis). They've secured weapons access or identified their moment. Command DC 18 to detect. Signals Intelligence DC 16 to catch their communications. |
| 4 | **Ready** | The mutineers are waiting for their moment. One more trigger (a bad order, a crisis, a port call) and they move. Command DC 20 to detect. This is the last chance to prevent violence. |
| 5 | **Mutiny** | It happens. Armed crew seize key positions (bridge, engineering, armory). The captain has minutes to respond. Loyal crew must make Loyalty checks DC 14 to fight for the captain (not just refuse the mutineers — actively resist). Combat ensues. |

**Advancing the Clock**: +1 step per session where conditions don't improve. +1 additional step if the captain does something that drops any crew member to Loyalty 1. Pauses if the captain actively addresses grievances (raises loyalty of discontented crew to 4+). Reverses 1 step if the captain resolves the underlying cause.

**Preventing Mutiny**: Talk to your crew. Pay them fairly. Don't get them killed for nothing. It's not complicated. It's just hard when the universe is trying to kill everyone.

### 5.5 Personal Quests

Every crew member has a personal quest — something that matters to them outside of the job. It defines who they are when they're not on duty.

**Structure**:
- **Discovery**: The player learns about the quest through conversation, observation, or crisis. The crew member doesn't present it as a quest — they mention it in passing, it comes up during a tough moment, or the player finds evidence of it (a letter, a photo, a recording). Command DC 12 to notice the significance.
- **Pursuit**: The player decides to help. This requires going out of the way — the personal quest is never on the critical path. It costs time, resources, or risk that the player could spend on the main plot. The crew member never asks directly; they're surprised and grateful when the captain makes it a priority.
- **Completion**: The quest resolves. It might be a reunion, a resolution, a recovery, or a reckoning. The outcome depends on the player's choices and the dice. It doesn't have to end happily — but it has to end meaningfully.

**Reward**: Completing a personal quest sets the crew member's loyalty to 8 minimum (if below 8, it goes to 8; if already 8+, it goes up by +2). The crew member also gains a permanent mechanical benefit — a new skill proficiency, a contact, a piece of equipment, or a personal resolve that grants advantage on one specific type of check going forward.

---

## Appendix: Quick Reference Card

### Power Budget
- Tier 1: 1 PU | Tier 2: 2 PU | Tier 3: 4 PU
- Starting reactor: 8 PU
- Over budget: Brownouts (1-2) / Overload (3-4) / Cascade (5-6) / Meltdown (7+)

### Module Installation
- Tier 1: DC 12 | Tier 2: DC 16 | Tier 3: DC 20
- Failure (miss 1-4): Glitchy, one tier lower
- Critical failure (miss 5+): Bricked, 3d6 system damage

### Drift Exposure
- Base: 1d4 + transit hours
- Shielded drive: -2 | Corridor: -1d4 | Damaged drive: +1d4
- Thresholds: Clean (0-5) / Touched (6-15) / Exposed (16-25) / Saturated (26-35) / Critical (36+)
- Recovery: 1/day rest, 1/2 days active. Driftanol: -1d4 temporary (8 hrs)

### Spacer Skills
- Astrogation (INT) — navigation, piloting, orbital mechanics
- Engineering (INT) — repair, fabrication, diagnostics
- Xenobiology (INT/WIS) — alien life, Drift phenomena, Builder tech
- Zero-G Combat (DEX/STR) — microgravity fighting, EVA, boarding
- Signals Intelligence (INT/WIS) — comms, EW, spectrum analysis
- Command (CHA/WIS) — leadership, tactics, crew management

### Repairs
- Minor DC 10 (1hr) / Moderate DC 14 (2-4hr) / Severe DC 18 (6-12hr) / Critical DC 22 (24+hr)
- Jury-rig: DC -4, quarter time, lasts 1d6 uses or days
- Failure: Quirk (1-4) / Unstable (5-9) / Catastrophic (10+)

### Crew Loyalty
- Scale: 1 (Mutinous) to 10 (Ride or Die)
- Loyalty modifier = Score - 5
- Mutiny clock: 5 steps, advances each session if unaddressed
- Personal quest completion: Loyalty set to 8 minimum

### Jump Sequence
1. Plot Course (Astrogation)
2. Spool Drive (Engineering DC 10+)
3. Enter Drift (automatic, crew WIS save DC 10)
4. Transit (Drift Events per 4 hours)
5. Exit (Astrogation DC 10-18)

### Currency
- CSC (Commonwealth Standard Credits)
- 1 CSC = roughly one meal at a station cantina
- A working-class spacer earns 500-800 CSC/month
- Ship fuel (full tank): 200-500 CSC depending on port
- Docking fees: 50-200 CSC/day
