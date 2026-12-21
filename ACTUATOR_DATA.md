# Actuator and vessel input register

Complete this from the actual actuator datasheet, supplier confirmation, and vessel measurements. Keep unknowns marked `TBD`; do not substitute guessed values. This is a sizing worksheet, not a wiring diagram.

## Preliminary selected candidate: Lenco 101 Standard, part 15054-001

The owner selected Lenco 101 Standard, part 15054-001, as the first actuator to evaluate. The Ozon listing supplied is [this product page](https://www.ozon.ru/product/privod-trantsevyh-plit-standartnyy-elektricheskiy-tsilindr-dlya-trantsevyh-plit-12-b-15054-001-1-sht-1620980332/?__rr=1&sh=GUgZyGpJ_Q); it was not accessible to the browser, so the exact item and seller listing still need to be checked against the part number on the delivered actuator. Lenco's official catalog confirms the 15054-001 as a 12 V 101 Standard with 2.25 in (57.15 mm) stroke. Lenco also lists a 24 V 101 Standard, part 15061-001. These are distinct voltage variants; the existence of the 24 V part does not establish that either one tolerates the other's supply. The 12 V candidate's permitted operating range, including charging and transient conditions, is not published on the product page and remains TBD. Fit to the boat's tabs, mounts, and load is also unconfirmed. Quantity and left/right assignment remain TBD.

| Selection / model | Manufacturer-published voltage and stroke | Current information found | Open checks |
|---|---|---|---|
| **Selected for evaluation:** Lenco 101 Standard, part 15054-001 | 12 V variant; 2.25 in (57.15 mm) stroke; 12.5 in overall length; 5/16 in mounting hardware; 6 ft cable | Operating and stall current: TBD; the Lenco product page does not publish actuator draw | Confirm permitted supply range (including charging voltage and transients), loaded/stall current, tab geometry, force/load, control compatibility, and quantity with Lenco. Manufacturer says the 100 Series actuator is compatible with 100 Series controls/switches only. |
| Lenco 101 Standard, part 15061-001 | Separate 24 V variant; 2.25 in (57.15 mm) stroke | Operating and stall current: TBD | Comparison only; not selected. Confirm matching 24 V supply and control variant with Lenco. |
| Lenco 102, part 15059-001 | 12 V variant; 4.25 in (107.95 mm) stroke | Operating and stall current: TBD; the Lenco product page does not publish actuator draw | Lenco describes this as a trolling-tab / OEM model; confirm suitability, allowed supply range, geometry, and current with Lenco |
| Bennett BOLT BEA2000 | 12 V actuator; 2.5 in (63.5 mm) stroke | Bennett publishes 20 A maximum actuator draw; stall/locked-rotor and normal loaded current remain TBD | Confirm allowed supply range including charging voltage, load-specific current, mounting geometry, and system control compatibility |

The Lenco installation manual wiring diagram lists a 20 A fuse/breaker on a 12 V two-tab kit. That is the kit's upstream protection instruction, not a published per-actuator running or stall-current figure. Bennett's published 20 A maximum actuator draw is model-specific and must not be generalized to other actuators. The 101 Standard data is now the selected preliminary candidate for evaluation; the Lenco 102 and Bennett BEA2000 rows below are comparison references only. None of these figures is a fuse, wire, connector, or driver selection for this project.

Sources: [Lenco 100 Series actuator specifications](https://lencomarine.navico.com/trim/actuators/), [Bennett BOLT actuator specifications](https://bennetttrimtabs.com/product/bolt-electric-trim-tab-systems/), [Bennett BOLT installation manual](https://www.bennetttrimtabs.com/installManuals/BOLT-Set-Manual-WEB-052123.pdf), [Lenco owner manual copy with system wiring diagram](https://www.boathut.com.au/boathutbasel/wp-content/uploads/2020/07/Lenco_Trim_Tab_Manual.pdf), [Bennett BEA2000 catalog flyer with stroke dimension](https://bennetttrimtabs.com/wp-content/uploads/2018/08/BOLT-Flyer2018.pdf). Accessed 2026-11-23.

## Vessel and engine electrical context

Outboard specifications commonly describe the charging system as a nominal 12 V system and publish alternator or available charging current in amperes. That current rating is not a guaranteed voltage range at the battery or actuator. A nominal 12 V battery bus rises above 12 V while charging: a Balmar 12 V marine regulator manual gives 14.1 V as its factory target and allows battery-type-specific adjustment; an outboard charging-system troubleshooting example describes stabilization around 14.5 V for the system under test. These are examples, not a universal specification for all engines. For charging-current examples, Honda lists the BF200/225/250 as a 90 A alternator with 60 A charging output; Honda's smaller BF15/20 page lists a 12 A regulated alternator. Suzuki catalogs likewise specify charging output for 12 V systems. Mercury documents a dual-mode 12 V/48 V charging option on some V10/V12 installations. These examples show why this project must be usable across boat electrical systems without assuming that all engines or boats share one bus voltage.

For this trim controller, engine make/model is not the primary compatibility interface. The nominal vessel bus and exact actuator voltage variant are. The 15054-001 is a 12 V actuator candidate intended for evaluation on a nominal 12 V boat bus, which rises above 12 V while charging. **No voltage regulator/converter is planned in the actuator motor branch.** Confirm the actuator is approved for direct connection to the actual running/charging bus; if not, this actuator is unsuitable for the chosen no-regulator design and a compatible actuator must be selected. The Waveshare board's direct input from the vessel bus is not documented; its board-power source remains a separate open item and must use a supported input.

## Similar trim-tab control architectures

- **Lenco 100 Series:** the manufacturer offers 12 V and 24 V actuator variants. Standard/LED keypad kits can integrate control electronics in the keypad, while two-piece systems put a solid-state control box remotely. The switch kits include retraction functionality. These are product-family-specific components; Lenco states 100 Series actuators are compatible with 100 Series controls/switches only.
- **Bennett BOLT:** the basic BRC4000 rocker is wired directly in the actuator system; indicator and AutoTrim Pro configurations add a relay/control module between helm interface and actuators. Bennett's diagrams label separate actuator branches and a reversible two-wire motor connection. Bennett publishes 12 V and 24 V variants for some BOLT actuator/control products. Its published 20 A maximum draw is specific to the stated BOLT product and must not be used to size the Lenco candidate.
- Both examples separate the human helm control from the motor current path in configurations with a controller module. The project's hardwired manual path must remain independent of ESP32 availability, and software GPIOs must only command a reviewed logic interface. These product examples do not establish this project's safety circuit, current limits, or automatic behavior.

Sources: [Outboard regulated charging-system example](https://www.crowleymarine.com/d/support/electrical-systems), [Balmar 12 V regulator manual](https://www.tadiesels.com/alternators/docs/013-Balmar-BRS-2T-12-Volt-Regulator.pdf), [Honda BF200/225/250 charging specification](https://marine.honda.com/outboards/models/highpower/bf200-225-250), [Honda BF15/20 charging specification](https://marine.honda.com/outboards/models/portable/BF15-20), [Suzuki Marine 2026 catalog](https://assets.suzukimarine.com/wp-content/uploads/2026/02/13125355/Suzuki-Marine-FULL-Catalog-WEB-2026.pdf#page=14), [Mercury dual-mode charging description](https://www.mercurymarine.com/us/en/lifestyle/dockline/the-mercury-alternator-advantage--more-power--more-fun--), [Lenco actuators](https://lencomarine.navico.com/trim/actuators/), [Lenco controls and switches](https://lencomarine.navico.com/controls-and-switches/), [Bennett BOLT wiring diagrams](https://bennetttrimtabs.com/installManuals/BOLT-Wiring-Diagrams-WEB.pdf), [Bennett BOLT product specifications](https://bennetttrimtabs.com/product/bolt-electric-trim-tab-systems/). Reviewed 2026-11-23.

## Engine-running and helm-control interfaces

- **Preferred engine-running indication: analog tachometer signal.** Many mechanical outboard/control-harness combinations provide a tach sender lead at or near the helm. Analog tachometers count pulses; on outboards the source is commonly the alternator/lighting coil or a conditioned tach output. Yamaha's rigging guide says its analog tach receives lighting-coil pulses and requires the pole setting for the particular motor. Faria's instrumentation guide describes the same tach signal and distinguishes it from the gauge's separate switched +12 V power input. A verified tach signal with pulses is a direct indication that the engine is turning; key-on voltage alone is not.
- Monitor the verified tach signal without loading or disturbing the engine/tach circuit. Its waveform and voltage can vary by engine and may be AC/pulse-level rather than logic voltage. Do not connect it directly to an ESP32 GPIO. Use a reviewed high-impedance, protected signal interface; define the running threshold, pulse calibration, debounce, and stale-signal timeout only after identifying the exact motor and control harness. If there is no documented tach output or other supported running indication, AUTO must remain unavailable.
- NMEA 2000 is an alternate engine-data path when the analog tach output is absent or unusable and a supported gateway/network exists. PGN 127488 includes engine RPM (and engine trim); PGN 127489 includes alternator voltage and engine status fields. Fresh nonzero RPM can indicate a running engine; missing/stale data is unknown, not zero RPM. Engine model, gateway, and PGN support must be checked because not every installation publishes every field.
- Mercury SmartCraft is a proprietary CAN network. Mercury's SmartCraft Connect / VesselView Link products bridge supported engine data to NMEA 2000. Yamaha Command Link/Command Link Plus and Suzuki engine interfaces also use manufacturer-specific rigging/gateway components to expose supported data. Do not connect the ESP32 directly to an engine's proprietary CAN wiring or assume all “CAN” ports use the same application protocol.
- Engine remote controls combine distinct functions: throttle/shift, ignition/start/stop, emergency-stop lanyard, neutral safety, and engine power trim/tilt controls. Suzuki's parts catalog lists control box, ignition switch, harness, and control cable separately; its control boxes include trim switches and neutral-safety features. The trim-tab controller may observe a documented tach signal, key-on/wake signal, or supported network data, without modifying engine start/stop, neutral-safety, emergency-stop, throttle/shift, or outboard trim/tilt circuits.
- Manufacturer color coding is not a universal pinout. Yamaha's rigging guide distinguishes Yamaha-standard from ABYC color meanings, and harness implementations vary. Identify the exact engine/control harness and verify the pinout before connecting a wake input; protect and condition the signal before any ESP32 input. Never apply vessel voltage directly to a GPIO.

Sources: [Yamaha rigging guide, analog tachometer and wiring](https://www.yamaha-motor.com.au/-/media/files/brochures/outboards/2019-rigging-guide.ashx?la=en#page=196), [Faria Beede marine instrumentation guide](https://fariabeede.com/site_manuals/IS0100_Q.pdf#page=7), [Honda Marine rigging guide, control-box wire functions](https://aterforsaljare.honda.se/sites/default/files/2021-08/fjarrkontroller.pdf#page=69), [Lenco Pro Control installation manual](https://files.palby.dk/manualer/Lenco/1430604%20Pro%20Control%20Installation%20Manual.pdf#page=8), [Lenco Pro Control keypad interfaces](https://lencomarine.navico.com/controls-and-switches/), [Bennett AutoTrim Pro NMEA 2000 quickstart](https://bennetttrimtabs.com/installManuals/ATP-N2K-Electric-Quickstart-WEB-052123.pdf#page=2), [Mercury SmartCraft description](https://www.mercurymarine.com/sp/fr/lifestyle/dockline/what-is-smartcraftr-and-how-does-it-work), [Mercury SmartCraft Connect FAQ](https://www.mercurymarine.com/content/dam/mercury-marine/uat-fpo-images/gauges-and-controls/smartcraft/2025%20NOV_SmartCraft_Connect_FAQ.pdf#page=4), [Suzuki Marine control boxes and engine interfaces](https://assets.suzukimarine.com/wp-content/uploads/2026/10/02165300/Suzuki-PARTS-Catalog-SEP302026-WEB.pdf#page=9), [NMEA 2000 engine PGNs](https://continuouswave.com/whaler/reference/PGN.html).

## One copy per actuator model

| Variable | Left actuator | Right actuator | Evidence / notes |
|---|---|---|---|
| Manufacturer and exact model | TBD | TBD | Datasheet URL and revision |
| Rated supply voltage and allowed range | TBD | TBD | Include actual boat supply |
| Running current, extend / retract | TBD | TBD | Measure under representative load |
| Stall / locked-rotor current | TBD | TBD | Datasheet or controlled measurement |
| Travel time for full stroke | TBD | TBD | Record load, supply voltage, and direction |
| Stroke length | TBD | TBD | mm |
| Built-in end switches | TBD | TBD | Normally-open/closed, polarity, interrupting rating |
| Position-feedback output | TBD | TBD | Type, range, resolution, failure behavior |
| Duty cycle / thermal limits | TBD | TBD | Include ambient and mounting |
| Mechanical load / force | TBD | TBD | Manufacturer rating and installation geometry |
| Environmental rating | TBD | TBD | Water, salt, vibration, temperature |
| Cable length and conductor | TBD | TBD | Installed route and connector |
| Manufacturer protection requirements | TBD | TBD | Fuse, suppression, polarity, grounding |
| Current at representative operating load | TBD | TBD | Measure during bench testing |

## Vessel and installation variables

| Variable | Value | Evidence / notes |
|---|---|---|
| Nominal and measured supply voltage range at controller | TBD | Include engine off, cranking, charging, and transients |
| Existing battery chemistry/system voltage | TBD | Verify vessel installation |
| Available protected accessory feed | TBD | Circuit rating and cable path |
| Controller/display mounting location | TBD | Exposure, vibration, operator sightline |
| Required visibility in direct sun | TBD | Bench or vessel observation |
| Enclosure / ingress target | TBD | Based on actual mounting location |
| Distance from controller to actuators | TBD | Route length, not straight-line distance |
| Distance from switches to actuators/controller | TBD | Needed for wiring and voltage-drop review |
| Tab mechanical end stops and safe travel | TBD | Vessel/actuator documentation |
| Vessel speed range and planing transition | TBD | GPS log and operator observations |
| Expected turn/roll conditions | TBD | Boat-specific data |
| Manual control layout and illumination voltage | TBD | Panel location and user preference |

## Sizing calculations to complete after data is entered

1. Select one protected motor channel per actuator, with a documented mechanism that prevents opposite-direction energization.
2. Rate each output path for the selected actuator's allowed voltage and measured/declared current, including startup and stall behavior. Do not use the board's GPIO or an I/O expander as the motor path.
3. Calculate the upstream supply and protection for the allowed simultaneous loads and environmental/thermal derating.
4. Calculate conductor size from current, route length, allowable voltage drop, insulation temperature, bundling, and marine environment; verify protection coordinates with conductor capacity.
5. Select the control DC/DC converter from the measured supply range, transient protection plan, controller/display peak load, and temperature.
6. Check end-switch behavior, mechanical limits, timeout, and position-feedback plausibility.
7. Record assumptions and show the completed calculations in the final BOM/design review.

No motor driver, fuse, or wire rating is approved until this register is supported by actual part data and a reviewed calculation.
