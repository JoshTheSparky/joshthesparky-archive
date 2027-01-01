# Josh The Sparky - Supervisory Control and Data Acquisition in the NEC

Source: https://www.joshthesparky.com/quick-hits/annexed/supervisory-control-and-data-acquisition-in-the-nec  
Saved: December 31, 2026

---

# The Electrician’s Guide to SCADA Systems in Critical Facilities

### 1. Introduction & Core SCADA System Architecture

If you've spent any real time pulling wire, landing conductors, or troubleshooting gear in a data center, hospital, or water treatment plant, you know that power isn't just about voltage and current—it’s about uptime. When utility power drops out or an engine-generator set trips, Supervisory Control and Data Acquisition (SCADA) systems are the air traffic controllers keeping the place alive.

That brings us to NFPA 70 (National Electrical Code) Informative Annex G. Now, I know what some guys on the job site say: "Josh, it’s an 'informative' annex, not a mandatory code requirement—why should I care?" Here's the truth from the field: Annex G is the engineering blueprint for Critical Operations Power Systems (COPS). When a facility owner or consulting engineer demands zero downtime, Annex G is the benchmark. If you want to build control systems that survive real-world faults rather than falling apart during the first utility flicker, you need to know this standard inside and out.

System Isolation & Failure Immunity

The foundational directive of Annex G comes down to absolute physical and logical separation. Section (A)(1) mandates that any SCADA system serving COPS loads must be strictly separate from the general building management SCADA system.

Why? Because back-office HVAC adjustments or lighting schedules have no business sharing bandwidth, controllers, or processors with mission-critical transfer switches and generator paralleling tailpieces. If a network storm hits the building automation side or a technician fat-fingers a parameter on a VFD controller, that bad traffic must never cross over to trip your critical power lines. Common-cause failure is the enemy here.

To back up that isolation, Section (A)(2) establishes a non-negotiable standard: no single point of failure shall be capable of disabling the SCADA system. To make this failure immunity a reality on the factory floor, Section (A)(5) requires a redundant backup system operating in either warm or hot standby mode. If a primary processor, communication card, or power module dies, the standby PLC steps in seamlessly without dropping system visibility or control functions.

1. (Note: Standard text formatting used per publication guidelines)

  

Control, Protocols, and System Interfaces

An Annex G SCADA deployment isn't just watching from the sidelines—it actively orchestrates the facility's heavy machinery. Under Section (A)(3), the SCADA platform is permitted to monitor and control key utility systems tied to critical loads:

- Fire alarm systems
- Security systems
- Power distribution gear
- Power generation equipment
- HVAC and ventilation systems (specifically damper position, airflow speed, and airflow direction)
- Load shedding equipment
- Fuel levels or hours of operation

Before you ever bend a piece of conduit or mount a enclosure, Section (A)(4) mandates that an operations and maintenance analysis and risk assessment be conducted. This isn't just paperwork—it establishes the baseline maintenance parameter data you'll need to benchmark system performance down the road.

When it comes to hardware selection, Section (A)(6) requires the central controller to be a dedicated Programmable Logic Controller (PLC). Proprietary, closed-loop black boxes won't fly here. Furthermore, Section (A)(7) strictly dictates that the SCADA architecture must utilize open, non-proprietary protocols. From an integration standpoint, this saves facility owners from vendor lock-in and eliminates multi-vendor communication bottlenecks when interfacing switchgear from one manufacturer with automated transfer switches from another.

On the operator side, when an alarm trips at 2:00 AM, a bench technician shouldn't have to decipher cryptic hex codes. Section (A)(9) mandates a Graphical User Interface (GUI) monitor display for all major components, using standardized color schemes recognized by standard operators.

For diagnostic troubleshooting and post-fault forensics, Section (A)(10) requires the system to log and store critical system parameters at a 15-minute sampling rate—or even faster when out-of-limit conditions occur. After a major disturbance, Section (A)(8) requires the system to assess damage and verify overall system integrity post-event. Finally, to protect historical records against localized physical disasters (like a switchroom fire or pipe burst), Section (A)(11) requires a separate data storage facility located entirely outside the primary hardware's immediate vicinity.

System Parameter

Standard Building Management SCADA

NFPA Annex G COPS SCADA Architecture

System Isolation

Shared across facility automation, lighting, & HVAC

Strictly separate from general building management SCADA (A)(1)

Failure Immunity & Redundancy

Standard single-controller or unbuffered hardware

Single-point failure prohibited; mandatory warm or hot standby (A)(2), (A)(5)

Controller Hardware & Protocols

Flexible / Vendor-proprietary microcontrollers permitted

Mandatory PLC hardware utilizing open, non-proprietary protocols (A)(6), (A)(7)

Data Logging & Storage Location

Local server or shared facility hard drives

15-min (or faster out-of-limit) parameter logging; separate offsite storage facility (A)(10), (A)(11)

Even the smartest PLC processor in the world is useless if the power feeding its terminal strips goes dead.

### 2. Power Supply Resilience: DC Batteries and Surge Protection

In the field, I’ve seen brilliantly programmed control systems go stone-cold silent because someone tapped their control power off a standard AC lighting panel without backup. Annex G eliminates that vulnerability by taking control power off the AC grid entirely.

DC Station Battery System Requirements

Section (B)(1) mandates that the SCADA power supply be backed by a dedicated DC station battery system. This battery bank must operate between 24 and 125 volts DC and carry a mandatory 72-hour operating capacity. That 72-hour run-time guarantees that long after utility power drops and local fuel tanks run low, your control logic, PLC racks, and communication transceivers stay energized.

Here is the kicker for installers: Section (B)(2) explicitly mandates that these SCADA batteries must be physically and electrically isolated from all other battery banks in the facility. You cannot tie your SCADA controllers into the generator's 24V cranking batteries or share switchgear tripping batteries. A heavy inductive crank on the engine starter that dips voltage will pull down your logic boards, causing nuisance resets. Keep your SCADA battery bank dedicated and isolated.

Surge Protection Device (SPD) Integration & Physical Isolation

Transient voltage spikes from lightning strikes or utility switching will obliterate sensitive low-voltage I/O cards in a heartbeat. Section (B)(3) requires a listed Surge Protective Device (SPD) installed directly at the line-side terminals of the SCADA power supply, compliant with Part II of Article 242.

To dump high-energy transients safely, the SPD must be bonded with a direct, short, low-impedance path to ground. But Section (B)(3) doesn't stop at the ground conductor—it gives a critical physical installation directive: protected and unprotected circuits must be physically separated to prevent coupling.

From a hands-on perspective, this means you never route your protected DC output wires in the same wireway, raceway, or gutter space as unprotected line-side conductors. If you bundle them together, a high-voltage transient on the unprotected line will inductively couple right across to the protected wire bundle, completely bypassing your SPD and frying your PLCs downstream.

Field Installation Focus

- 72-Hour Isolated DC Power: Install a dedicated 24–125 V DC station battery system sized for 72 hours of continuous operation, completely isolated from generator starter sets or switchgear tripping batteries (B)(1), (B)(2).
- Line-Side SPD Grounding: Land a listed SPD directly on the line-side terminals of the power supply, keeping grounding leads short and low-impedance per Article 242 Part II (B)(3).
- Physical Raceway Separation: Maintain strict physical separation between protected output conductors and unprotected line-side wiring inside enclosures, gutters, and conduit runs to prevent inductive transient coupling (B)(3).

Once you've secured robust, surge-protected DC power, you must shield the physical control hardware from environmental hazards and cyber threats.

### 3. Hazard Defense: Physical, Environmental, and Cyber Security

A bulletproof power supply won't help you if a water pipe leaks into your control cabinet or an unauthorized individual tampers with your network switch. Section (C) outlines a unified, multi-layered defense strategy surrounding all SCADA assets.

TRIPLE THREAT DEFENSE FRAMEWORK

- 1. Physical & Environmental Security Controls

  - Restricted access limited strictly to authorized personnel for operational controls and software (C)(1).
  - Environmental protection against dust, dirt, water, and contaminants via application-rated enclosures (C)(2).
  - Maintained enclosure integrity at all conduit and tubing penetrations (C)(3).
  - Mandated co-location of SCADA hardware in the same secure physical spaces as the systems monitored/controlled (C)(4).
- 2. Specialized Fire Protection Systems

  - Mandatory clean/dry agent systems or double-interlocked preaction sprinkler systems utilizing cross-zoned detection (C)(5).
  - Eliminates risk of accidental water discharge onto live PLC hardware.
  - Supervised and continuously monitored via the primary facility fire alarm system per NFPA 72 (C)(5).
- 3. Network & Cybersecurity Infrastructure

  - Prohibits external network connectivity outside secure locations unless encrypted or transmitted via fiber optic media (C)(6).

Physical & Environmental Security Controls

Keeping unauthorized hands off control hardware is step one. Section (C)(1) requires strict physical access controls limiting entry to operational controls and software strictly to authorized personnel. Furthermore, Section (C)(4) mandates that SCADA equipment must be co-located in the same secure physical spaces as the underlying power and utility equipment it monitors and controls.

To defend sensitive electronics from mechanical environments, Section (C)(2) requires enclosures specified to match the environment—protecting internal components against dust, dirt, water, and atmospheric contaminants.

When you bring field conduits, tubing, or control cables into these cabinets, Section (C)(3) dictates that your penetrations must not violate the integrity of the enclosure. That means using proper NEMA/IP-rated Myers hubs, sealing locknuts, and threaded conduit fittings rather than slapping a standard locknut on an open knock-out.

Specialized Fire Protection Systems

Water and live low-voltage electronics do not mix. A standard wet-pipe sprinkler head bursting over a primary PLC cabinet can take down an entire critical facility.

To eliminate that risk, Section (C)(5) mandates specialized fire protection across SCADA spaces:

1. Dry Agent Systems: Gaseous clean-agent systems (such as FM-200 or Novec 1230) that extinguish fires without leaving conductive residue or water damage.
2. Double-Interlocked Preaction Sprinkler Systems: Dry-pipe systems that require a two-stage confirmation—both an optical/smoke detector trip and an actual thermal sprinkler head release—before water charges the piping network.

Furthermore, Section (C)(5) specifies that preaction systems must use cross-zoned detection, meaning two separate detector zones must confirm a fire before preaction valves open. To round out this protection, Section (C)(5) explicitly mandates that these fire systems must be supervised and monitored continuously by the building fire alarm system in full accordance with NFPA 72.

Network & Cybersecurity Infrastructure

In an era where cyber threats target physical industrial automation, network security is just as vital as a padlocked enclosure door. Section (C)(6) mandates that SCADA systems shall not connect to external network communications outside secure locations without encryption or the use of fiber optics.

Using fiber optic cable offers complete immunity to electromagnetic interference (EMI) and electrical noise while being physically difficult to tap. If copper media or external networks are used, encryption ensures that malicious data injection or eavesdropping cannot compromise system stability.

With physical, environmental, and network barriers locked down, maintaining system readiness relies entirely on structured servicing and testing.

### 4. Continuous Reliability: Servicing, Testing, and Concurrent Maintenance

You can install the finest PLC hardware, batteries, and fiber optics money can buy, but if you don't maintain and test the system under load, you're flying blind. Section (D) provides the lifecycle framework that keeps a SCADA system performing over the long haul.

Maintenance Framework & Concurrent Capabilities

Section (D)(1) divides the required maintenance program into three mandatory pillars:

1. Documented Preventive Maintenance Program (D)(1)(1): A written, systematic schedule covering physical inspections, lug torque checks, battery capacity testing, and controller recalibrations.
2. Concurrent Maintenance Capabilities (D)(1)(2): The system must be engineered so technicians can test, troubleshoot, repair, or replace any component or subsystem without dropping critical facility loads.
3. Retention of Operational Data (D)(1)(3): The code explicitly highlights that data retention is a core component of the maintenance program, ensuring historical event logs, alarm trends, and parameter records are preserved for fault diagnosis and performance evaluation.

Let's talk about Concurrent Maintenance from an installer's standpoint. If a switchgear PLC card fails, you can't ask a critical hospital or data center to shut down for an afternoon so you can swap hardware. The system architecture—utilizing dual-processor racks, redundant power supplies, and isolated communication paths—must allow you to hot-swap or field-bench test a bad module while the redundant unit handles 100% of the active load.

Contingency Testing & Code References

Section (D)(2) requires SCADA systems to be tested periodically under actual or simulated contingency conditions. Simulated testing forces the logic to execute automated failovers, engine-generator start commands, and load shedding routines without risking unnecessary load drops.

Informational notes attached to Section (D)(2) give us practical tools for setting up these test protocols:

- Informational Note No. 1 points out that periodic testing routines can directly duplicate or be derived from the functional performance testing procedures supplied by individual component manufacturers.
- Informational Note No. 2 directs electricians and plant engineers straight to NFPA 70B, Standard for Electrical Equipment Maintenance, for established industry procedures covering testing, cleaning, and maintenance of low-voltage automation assemblies.

SCADA Servicing & Testing Checklist

- [ ] Documented PM Program (D)(1)(1): Written schedules established for routine torque checks, battery capacity testing, and hardware cleaning.
- [ ] Concurrent Maintenance Verification (D)(1)(2): System architecture verified to allow swapping cards, power supplies, or communication modules without interrupting load power.
- [ ] Operational Data Retention (D)(1)(3): Historical parameter logs, event records, and alarm data systematically backed up and retained for diagnostic trending.
- [ ] Simulated Contingency Testing (D)(2): Automated failovers, generator start calls, and load-shed routines periodically verified under live or simulated outage conditions.
- [ ] Standard Alignment (Informational Notes 1 & 2): Testing procedures cross-referenced against manufacturer functional testing guides and NFPA 70B guidelines.

### 5. Conclusion & The "Sparky's Summary" Checklist

When you boil down NFPA Informative Annex G, the core philosophy is simple: zero single points of failure, absolute control power isolation, robust physical/cyber defense, and seamless live-load servicing. If you build and maintain your critical facility SCADA infrastructure to these standards, you'll deliver a system that stands up to utility outages, hardware failures, and environmental stresses without dropping load.

Keep this field checklist on your clipboard during your next commissioning job or facility audit:

1. [ ] COPS System Isolation: Confirm critical operations SCADA is completely separate from general building management SCADA (A)(1).
2. [ ] Redundancy & Standby Verification: Verify no single point of failure exists; confirm redundant system is online in warm or hot standby (A)(2), (A)(5).
3. [ ] Open PLC Architecture: Verify primary controllers, whether PLCs are utilizing open, non-proprietary protocols, supported by a documented O&M risk assessment (A)(4), (A)(6), (A)(7).
4. [ ] Dedicated 72-Hour DC Station Battery: Inspect the 24–125 V DC station battery bank to confirm 72-hour capacity, isolated completely from generator or switchgear battery sets (B)(1), (B)(2).
5. [ ] Line-Side SPD & Physical Wire Separation: Verify listed SPD on line-side terminals with short, direct grounding per Article 242 Part II, ensuring protected DC wires are physically separated from unprotected conductors (B)(3).
6. [ ] Hazard Defense & Encrypted Comms: Confirm application-rated enclosures, sealed conduit penetrations, cross-zoned dry agent or double-interlocked preaction fire protection monitored per NFPA 72, and fiber optic cable or encryption for external networks (C)(1)–(C)(6).
7. [ ] Concurrent Maintenance & Contingency Testing: Confirm components can be serviced or replaced while redundant hardware serves the load, supported by documented PMs, historical data retention, and simulated contingency testing aligned with NFPA 70B (D)(1), (D)(2).

Keep your connections tight, your raceways separated, and your battery banks tested—and I’ll see you on the next job site!

← [View Chapter 9 Home](../../chapter-9/index.md)

← [Back To ANNNEXED Home](../index.md)

← [Back To Quick Hits Home](../../index.md)

⚠️ Educational NoticeQuick Hits are educational explanations based on my understanding of the NEC. Always verify requirements in the current adopted NEC, applicable local amendments, manufacturer instructions, and with the AHJ.

JoshTheSparky is an independent educational resource and is not affiliated with or endorsed by the National Fire Protection Association (NFPA). The National Electrical Code® (NEC®) is a registered trademark of the NFPA. Always consult the current official NEC and your local Authority Having Jurisdiction (AHJ) for enforceable code requirements.

[[ HOME ]](../../../home/index.md)

[[ ABOUT ]](../../../home/about/index.md)

[[ RESUME ]](../../../home/about/resume/index.md)

[[ F.A.Q. ]](../../../home/about/faq/index.md)

[[ START HERE ]](../../../sparkytube/index.md)

[[ SPARKY-TUBE ]](../../../sparkytube/index.md)

[[ SPARKY-TV ]](../../../sparkytv/index.md)

[[ SPARKY-FM ]](../../../sparkyfm/index.md)

[[ LIVE ]](../../../live/index.md)

[[ FEED ]](http://www.joshthesparky.com/feed)

[[ LEARN ]](../../../sparkytube/index.md)

[[ SOURCES ]](../../../learn/sources/index.md)

[[ Fitness ]](../../../learn/fitness/index.md)

[[ Productivity ]](../../../learn/productivity/index.md)

[[ Tutorials ]](../../../learn/tutorials/index.md)

[[ Mind Courses ]](../../../learn/mind-courses/index.md)

[[ Essays ]](../../../learn/essays/index.md)

[[ Educational Webinars ]](../../../learn/educational-webinars/index.md)

[[ The Electrician Knowledge Iceberg ]](../../../learn/the-electrician-knowledge-iceberg/index.md)

[[ Sparky Tunes ]](../../../community/sparky-tunes/index.md)

[[ Quick Hits ]](../../index.md)

[[ Chapter 1 ]](../../chapter-1/index.md) 

[[ Chapter 2 ]](../../chapter-2/index.md) 

[[ Chapter 3 ]](../../chapter-3/index.md)

[[ Chapter 4 ]](../../chapter-4/index.md)

[[ Chapter 5 ]](../../chapter-5/index.md)

[[ Chapter 6 ]](../../chapter-6/index.md)

[[ Chapter 7 ]](../../chapter-7/index.md)

[[ Chapter 8 ]](../../chapter-8/index.md)

[[ Chapter 9](../../chapter-9/index.md) ]

[[ ANNEXED ]](../index.md)

[[ Brain Busters ]](../../../brain-busters/index.md) 

[[ Sparky Find It ]](../../../sparky-find-it/index.md)

[[ Newsletter ]](../../../newsletter/index.md)

[[ QUESTION OF THE WEEK ]](../../../question-of-the-week/index.md) 

[[ Sparky Weekly ]](../../../sparky-weekly/index.md)

[[ Sparky's Journal ]](../../../sparkys-journal/index.md)

[[ Sparkys Reviews ]](../../../sparkys-reviews/index.md)

[[ Community ]](../../../community/index.md)

[[ Supported AI ]](../../../learn/supported-ai/index.md)

[[ Sparkys Trade News ]](../../../community/sparkys-trade-news/index.md)

[[ Network ]](../../../network/index.md)

[[ Sitemap ]](../../../sitemap/index.md)

[[ Search ]](../../../search/index.md)

[[ Investment Learning ]](../../../learn/investment-learning/index.md)

[[ Bible Study ]](../../../learn/bible-study/index.md)

[[ TIMELINE](http://www.joshthesparky.com/timeline) ]

[[ Shop ]](../../../shop/index.md)

[[ App ]](../../../app/index.md)

[[ Jingle Jam ]](../../../jingle-jam/index.md)

[[ Sparkys Trade News ]](../../../community/sparkys-trade-news/index.md)

[[ Investing ]](../../../investing/index.md)

[[ Support ]](../../../support/index.md)

[[ SparkyRacingTV ]](../../../sparkyracingtv/index.md)

[[ iRacing ]](../../../iracing/index.md)

[[ Subscribe ]](../../../subscribe/index.md)

[[ Contact ]](../../../contact/index.md)

[[ Policies Index ]](../../../policies-index/index.md)

[[ Sparky Gaming ]](../../../community/sparky-gaming/index.md)

[[ Sparky Sports Bar ]](../../../community/sparky-sports-bar/index.md)

[[ Featured Sparkys ]](../../../community/featured-sparkys/index.md)

Direct Routing & Professional Contact InfoTo make sure your message gets to the right place immediately, use our dedicated routing system:

- ⚡ Trade & Code Questions: ask@joshthesparky.com — For National Electrical Code inquiries, calculation questions, and study discussions.
- 🛠️ Content & Feature Nominations: request@joshthesparky.com — For topic suggestions, article ideas, or tool features.
- 💼 Business & Partnerships: business@joshthesparky.com — For trade sponsorships, professional collaborations, and platform inquiries.
- 📞 Direct Phone Availability: +1 (508) 499-8110 (Available every day from 4:00 AM to 10:00 PM ET).

[FAST TRAX](http://necchat.com)[®](https://www.fasttraxsystem.com/aff/107) [COMMUNITY](http://necchat.com).

[NiteNerds™](http://nitenerds.com/blog)

[Proud User of Fast Trax](https://fasttraxsystem.com/aff/107/)[®](https://www.fasttraxsystem.com/aff/107) [System.](https://fasttraxsystem.com/aff/107/)

[FAST TRAX](http://fasttraxtube.com)[®](https://www.fasttraxsystem.com/aff/107) [TUBE](http://fasttraxtube.com).

[TRADEHOG™  AI.](http://tradehog.net)

2026 - [JoshTheSparky.com](../../../index.md) | [Business@JoshTheSparky.com](mailto:Business@JoshTheSparky.com)   
Phone Available (4 AM-10 PM) | +1 ( 508-499-8110 )[Proud User of FastTrax System and Electrical Code Academy](https://fasttraxsystem.com)

[Terms of Service](https://www.joshthesparky.com/policies-index/terms-of-service)  | [Privacy Policy](https://www.joshthesparky.com/policies-index/privacy-policy)  | [Network Policy](https://www.joshthesparky.com/policies-index/network-partners-and-advertising-policy) | [Contact](../../../contact/index.md)

[Youtube.com/@JoshTheSparky4](http://youtube.com/@JoshTheSparky4)[Instagram.com/JoshTheSparky4](http://instagram.com/JoshTheSparky4)[TikTok.com/@JoshTheSparky4](http://tiktok.com/@JoshTheSparky4)[LinkedIn.com/in/JoshTheSparky](http://linkedin.com/JoshTheSparky)[FaceBook.com/JoshTheSparky](http://facebook.com/JoshTheSparky)[X.com/JoshTheSparky](http://x.com/JoshTheSparky)
