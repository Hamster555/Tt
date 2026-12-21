# Design baseline and phase status

Last reviewed: 2026-11-23  
Scope: single-controller trim-tab prototype for a roughly 6 m planing boat. This is a development baseline, not a production design or approval to connect motors.

## Phase status

| Phase | Status | Exit condition |
|---|---|---|
| 1. Behavior contract | Complete as a software baseline | Open behavior variables below are resolved before automatic trim logic is enabled |
| 2. Controller and interface choice | ESP32-S3-Touch-AMOLED-1.75-G purchase confirmed; PCB revision and electrical bench checks pending | Verify model/revision, supply path, current draw, usable I/O, mounting, and outdoor readability |
| 3. Actuator and power requirements | Lenco 101 Standard 15054-001 (12 V) selected as preliminary candidate; a distinct 24 V version also exists; vessel electrical system and actuator limits remain TBD | Confirm the 12 V variant is allowed on the boat's direct charging bus (13+ V while running) plus actuator operating/stall current. No voltage regulator/converter is planned in the actuator motor branch; if direct-bus compatibility fails, select a different actuator |
| 4. Firmware structure | Shared testable modules are used by firmware and host tests; firmware remains a Wokwi prototype | ESP32-S3 build, Wokwi lint, and startup simulation passed in CI run 45259694035 attempt 2; no vessel algorithm before its inputs/limits are set |
| 5. Automated checks | Host coverage for P-01–P-10 is implemented against ControlCore; CI run 45259694035 attempt 2 passed host tests, ESP32-S3 build, Wokwi lint, and simulation; P-11/P-12 remain physical-only | Keep P-11/P-12 physical-only; repeat CI for future software changes |
| 6. Bench validation | Checklist prepared; not run | Record results against the selected actuators, driver, supply, and physical override circuit |
| 7. Boat trials and BOM | Pending bench results and operator decisions | Review mounting, visibility, sealed enclosure, wiring, and trial plan; publish an itemized BOM with local delivered prices |


## Work completed in the current pass

- Split the shared prototype into input processing, mode/state handling, command arbitration, simulated actuator timing, and telemetry modules. Firmware and host tests use the same ControlCore.
- Added regression coverage for P-01–P-10, including mode transitions, fault clear, input loss, timed expiry, simulated endpoint stops, and local inputs independent of Wi-Fi. P-11/P-12 remain physical-only.
- Made Wi-Fi startup non-blocking and kept local input servicing outside the Wi-Fi condition.
- Corrected simulated command behavior: web motion is rejected outside MANUAL; HOLD/DEGRADED/FAULT inhibit monitored movement; leaving HOLD or clearing FAULT requires release and a fresh physical press.
- The 1500 ms web limit and 10 second simulated travel are simulation constants only. Hardware motion duration, travel, input requirements, and position source remain TBD.
- CI run [45259694035](https://github.com/Hamster555/Tt/actions/runs/45259694035), attempt 2, passed P-01–P-10 host checks, ESP32-S3 compilation, Wokwi diagram lint, and startup simulation. Attempt 1 failed at Wokwi transport (code 1006); retry passed. Earlier run [45258585571](https://github.com/Hamster555/Tt/actions/runs/45258585571) caught the P-10 endpoint bug, fixed by direction-specific endpoint checks. Local verification cannot run because no host C++ compiler, PlatformIO, Wokwi CLI, or local Wokwi token is available.

## Purchased controller candidate — electrical validation pending

The owner confirms the purchased model is **Waveshare ESP32-S3-Touch-AMOLED-1.75-G** (manufacturer product SKU 31264). Confirm the PCB revision from the unit before assigning pins or power wiring. The -G version includes the LC76G GPS receiver. Official documentation lists USB Type-C and a 3.7 V MX1.25 lithium-battery charge/discharge connector; direct 12–14 V vessel-bus input is not documented, so do not apply vessel voltage to the board. The actual board-power source and its current capacity remain TBD; no additional motor voltage regulator/converter is planned. The external header provides three GPIOs and one UART; reserved I2C and expansion pads and the onboard TCA9554 may support signal I/O after pin/revision verification. None of these pins or expanders is a motor path or the independent manual safety path. Measure board input current with display on, Wi-Fi active, and GPS active before confirming the supported board supply.

The vendor page currently lists the family at **US$29.99–39.99** depending on version. Treat this as a reference only: price, shipping, taxes, and availability depend on the buyer's region. The GPS version includes an LC76G module and GNSS ceramic antenna. The board is not established as a sealed, sunlight-readable marine instrument; it needs an enclosure and direct outdoor readability review.

### Why this candidate

- Keeps the chosen one-MCU architecture and small-display direction.
- Bundles display, touch, IMU, Wi-Fi, and (on the -G version) GPS, leaving a plausible path within the approximate US$100 electronics target.
- Allows a separate motor power module with no MCU.
- Leaves the independent manual switch path outside firmware and GPIO expanders.

### Alternatives retained

| Option | Strength | Cost/fit issue | Current disposition |
|---|---|---|---|
| ESP32-S3-Touch-AMOLED-1.75-G | Integrated display, IMU, GPS, Wi-Fi, and one controller | Limited exposed GPIO; enclosure and glare performance unknown | Preferred bench candidate, pending checks |
| ESP32-S3-DevKitC-1 plus separate display and sensors | Exposes many pins and is a simple breadboard target | More parts, wiring, integration, and enclosure work; display/sensor selection remains | Use for generic software prototyping if the integrated board is unavailable |
| Separate display MCU plus control ESP32 | More distributed display options | Violates the agreed single-controller architecture | Rejected |

The board's onboard IMU can be evaluated for the first prototype; do not add a second IMU or buy a sensor breakout until its vibration, calibration, orientation, and dynamic performance are measured on the vessel.

## Electrical work priority

1. Confirm the purchased board's SKU and PCB revision; map the actual power connector and exposed pins against the matching schematic.
2. Measure controller input current in idle, screen-on, Wi-Fi-active, and GPS-active modes; verify it remains within the selected low-voltage converter's rating.
3. Obtain Lenco's allowed supply range and operating/stall current for 15054-001, or a controlled test result; do not size the actuator stage from the 20 A Lenco kit fuse reference.
4. Draw separate controller and motor power branches from the vessel source. The controller GPIO can command only a reviewed logic interface. Size the reversible actuator stage only after current and voltage limits are confirmed.
5. Keep physical manual switch operation independent of the ESP32 and provide hardware interlocking against simultaneous opposing directions.

No current, fuse, wire, connector, converter, or motor-driver ratings are selected. Mechanical fitment is deferred while electrical data is gathered.

### Compatibility across different engines and vessel systems

The engine is not the voltage selector for this controller. Outboard makers commonly advertise a nominal 12 V charging system and its alternator/charging current (A); that current is not the allowable voltage range at the actuator. A nominal 12 V battery system operates above 12 V during charging: published examples include a 14.1 V factory regulator target and an outboard charging test that stabilizes around 14.5 V. These examples vary by regulator, battery, engine, and operating condition and are not a universal design range. Honda examples range from a regulated 12 A alternator on the BF15/20 to a 90 A alternator / 60 A charging output on the BF200/225/250. Some large Mercury V10/V12 installations offer dual-mode 12 V/48 V charging. The trim system must therefore be specified against the vessel battery/bus and selected actuator variant, not engine make alone.

The Lenco 15054-001 under evaluation is specifically the 12 V variant; Lenco lists a separate 24 V 101 Standard (15061-001). Neither product listing provides a permitted voltage envelope, so charging, cranking, and transient tolerance are TBD and require Lenco data plus vessel measurements. A 12 V label is not evidence that a 12 V actuator can be directly connected to every bus called “12 V.” Do not use a 24 V actuator on a 12 V system, or infer compatibility with a 48 V bus. Design the controller electronics branch and motor branch separately, and treat actuator voltage version as a hardware configuration item.

Comparable products reinforce this architecture: Lenco offers integrated keypad control electronics or a remote solid-state control box for some 100 Series keypad kits, with product-family-specific 12 V/24 V variants. Bennett's basic BRC4000 rocker is wired directly in the BOLT actuator circuit; its indicator/AutoTrim Pro configurations add a relay/control module. These product diagrams are useful architectural references only. The project still requires a manual circuit independent of ESP32 availability, an interlock against opposing directions, and a reviewed logic interface between GPIO and the motor stage.

### Engine and remote-control signals

The engine key/ignition circuit is a useful wake signal, but it does not prove that the engine is running: the key can be ON while the engine is stopped or during cranking. For engine-running state, use the analog tachometer sender where the engine/control harness provides one. Outboard tachometers commonly count pulses from the alternator/lighting coil or a provided tach output; Yamaha's OEM rigging guide confirms that its analog tachometer uses lighting-coil pulses and has selectable 4/6/12-pole settings. Faria's instrumentation guide likewise describes pulse counting and a distinct switched +12 V gauge-power wire. Honda's control-box rigging table lists tachometer signal and switched ignition power as separate leads. The tach lead is therefore an RPM signal, not the switched +12 V key-on wire.

The exact tach waveform and voltage level depend on the engine, rectifier/tach output, and harness. Sense it through a high-impedance, protected interface so the OEM tachometer and engine circuit continue to work. Do not connect this lead directly to an ESP32 GPIO. Keep tach pole calibration, RPM threshold for “running,” debounce, and loss timeout as explicit TBDs until a specific engine/remote harness is identified. If a motor/control provides neither a documented analog tach signal nor another supported running-state data path, AUTO is disabled for that installation.

NMEA 2000 is an alternate engine-data path when the analog tach output is unavailable and the vessel has a supported interface/gateway. PGN 127488 carries engine RPM and outboard trim; PGN 127489 carries alternator potential and discrete engine status. Use fresh supported messages (for example, fresh nonzero RPM as a running indication) and treat missing/stale messages as unknown. Engine-specific interfaces/gateways are still required: Mercury SmartCraft is proprietary CAN; Yamaha Command Link/Command Link Plus and Suzuki rigging have their own compatible hardware paths. “CAN” alone is not a universal application protocol or permission to splice into a motor harness. If neither a documented analog tach signal nor supported engine-running data is available, the automatic function is unavailable for that installation.

Remote throttle controls are also engine-specific systems. Suzuki documents the binnacle control, ignition switch, main harness and control cable as separate equipment, and includes neutral-safety and outboard trim/tilt controls in control-box variants. Observe only a documented ignition/wake output or supported network data. Do not alter engine start/stop, emergency-stop, neutral-safety, throttle/shift, or outboard trim/tilt circuits. Wire colors vary by manufacturer and convention; verify the exact harness pinout. Any 12 V wake signal needs an electrically reviewed, protected input interface before reaching the Waveshare GPIO.

Sources: [Yamaha rigging guide, analog tachometer and wiring](https://www.yamaha-motor.com.au/-/media/files/brochures/outboards/2019-rigging-guide.ashx?la=en#page=196), [Faria Beede marine instrumentation guide](https://fariabeede.com/site_manuals/IS0100_Q.pdf#page=7), [Honda Marine rigging guide, control-box wire functions](https://aterforsaljare.honda.se/sites/default/files/2021-08/fjarrkontroller.pdf#page=69), [Lenco Pro Control installation manual](https://files.palby.dk/manualer/Lenco/1430604%20Pro%20Control%20Installation%20Manual.pdf#page=8), [Bennett AutoTrim Pro NMEA 2000 wiring](https://bennetttrimtabs.com/installManuals/ATP-N2K-Electric-Manual-WEB-052123-8.5x11.pdf#page=10), [Mercury SmartCraft description](https://www.mercurymarine.com/sp/fr/lifestyle/dockline/what-is-smartcraftr-and-how-does-it-work), [Mercury SmartCraft Connect FAQ](https://www.mercurymarine.com/content/dam/mercury-marine/uat-fpo-images/gauges-and-controls/smartcraft/2025%20NOV_SmartCraft_Connect_FAQ.pdf#page=4), [Suzuki rigging parts catalog](https://assets.suzukimarine.com/wp-content/uploads/2026/10/02165300/Suzuki-PARTS-Catalog-SEP302026-WEB.pdf#page=9), [NMEA 2000 engine PGNs](https://continuouswave.com/whaler/reference/PGN.html).

Sources: [Outboard regulated charging-system example](https://www.crowleymarine.com/d/support/electrical-systems), [Balmar 12 V regulator manual](https://www.tadiesels.com/alternators/docs/013-Balmar-BRS-2T-12-Volt-Regulator.pdf), [Honda BF15/20 charging specification](https://marine.honda.com/outboards/models/portable/BF15-20), [Honda BF200/225/250 charging specification](https://marine.honda.com/outboards/models/highpower/bf200-225-250), [Mercury dual-mode charging description](https://www.mercurymarine.com/us/en/lifestyle/dockline/the-mercury-alternator-advantage--more-power--more-fun--), [Lenco actuator variants](https://lencomarine.navico.com/trim/actuators/), [Lenco control and switch architectures](https://lencomarine.navico.com/controls-and-switches/), [Bennett BOLT wiring diagrams](https://bennetttrimtabs.com/installManuals/BOLT-Wiring-Diagrams-WEB.pdf).

## Interface and power architecture

- One ESP32-S3 is the only controller MCU.
- Display and web setup are operator interfaces; loss of Wi-Fi must not stop local control.
- Physical momentary buttons are electrically arranged to control the actuator path without the ESP32. The exact relay/contact arrangement and protection remain an electrical design task.
- Firmware may monitor switch state through an input interface. Loss or failure of that monitor must not disable the independent manual circuit.
- The ESP32 may command only a low-voltage logic interface after an output stage is selected and reviewed. GPIO pins must never drive motors.
- Any GPIO expander is for signals only; its reset, power loss, or bus failure must make software commands inactive.
- Separate control and motor power domains. Final fuses, wiring, connectors, suppression, driver, and supply ratings require actuator data and the vessel supply range.
- Display orientation, enclosure, connector sealing, cable routing, and grounding are unselected.

## Budget worksheet

Target: approximately US$100 for electronics, excluding trim tabs. This is a target, not a promise.

| Cost line | Planning entry | Status |
|---|---:|---|
| Controller/display/GPS board | US$29.99–39.99 vendor family listing | Reference price; select exact variant and delivered price |
| Input/output interface parts | TBD | Depends on GPIO allocation and physical circuit |
| Power conversion and protection | TBD | Depends on vessel electrical system and chosen controller |
| Motor driver / relays / contactors | TBD | Cannot size without actuator voltage and running/stall current |
| Switches, illumination, connectors, cable | TBD | Depends on panel layout and environment |
| IMU/GPS antenna or other sensor parts | TBD | Existing board features may cover these; verify on the bench |
| Enclosure, mounting, sealing | TBD | Must be selected for actual console location |
| Shipping, taxes, spare parts | TBD | Region and retailer dependent |

Do not close the budget or buy the power stage until the TBD rows are priced. If the US$100 target excludes the enclosure, state that explicitly in the final BOM.

## Behavior variables before AUTO is enabled

These are design inputs and unresolved policies, not values to infer:

- `AUTO_REQUIRED_INPUTS`: valid/fresh sensors and their per-mode requirements.
- `GPS_LOSS_POLICY`: stop automatic commands, enter DEGRADED, require a fresh operator action before AUTO resumes.
- `DEGRADED_MANUAL_POLICY`: whether monitored physical buttons continue to work; hardware manual bypass remains independent.
- `LOW_SPEED_POLICY`: behavior for engine off, neutral, and low-speed operation.
- `PLANE_DETECTOR`, `PLANE_ENTRY_THRESHOLD`, `PLANE_EXIT_THRESHOLD`, `PLANE_DWELL_MS`: derive from vessel trials; thresholds must include hysteresis.
- `TURN_INPUT` and `TURN_POLICY`: required sensor/source and handling during turns.
- `MAX_SOFTWARE_COMMAND_MS`: bounded value established after actuator travel testing.
- `POSITION_SOURCE`: measured feedback or labeled timed estimate; never present an estimate as a measurement.
- `ENGINE_RUNNING_SOURCE`: verified analog tach pulse input where available, otherwise supported fresh NMEA 2000 engine RPM/status; TBD per engine/control installation. If no valid source is available, automatic control is unavailable.
- `ENGINE_RUNNING_RPM_THRESHOLD`, `TACH_PULSE_CALIBRATION`, `TACH_SIGNAL_TIMEOUT_MS`: TBD from the actual engine tach output and harness; do not infer pole count, waveform limits, or threshold from wire color.
- `HOLD_MEANING`: outputs off until an explicit new operator action (baseline).
- `FAULT_CLEAR_POLICY`: fault source absent and operator acknowledgement; return to MANUAL with outputs off.
- `WEB_COMMAND_DURING_AUTO_POLICY`: current prototype rejects web motion in AUTO pending confirmation of final web/local priority.
- `DEGRADED_MANUAL_POLICY`: current prototype inhibits monitored firmware motion; physical bypass remains independent and is not represented by Wokwi buttons.

No automatic target positions, thresholds, current ratings, wire sizes, or fuse values are assigned here.

## Evidence and references

Board feature, power connector, and header details: [Waveshare ESP32-S3-Touch-AMOLED-1.75 documentation](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-1.75), [official schematic](https://files.waveshare.com/wiki/ESP32-S3-Touch-AMOLED-1.75/ESP32-S3-Touch-AMOLED-1.75.pdf), and [resource index](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-1.75/Resources-And-Documents). The vendor product page listed US$29.99–39.99 when reviewed on 2026-11-23: [Waveshare product page](https://www.waveshare.com/esp32-s3-touch-amoled-1.75.htm). Generic development-board information: [Espressif ESP32-S3-DevKitC-1](https://www.espressif.com/en/products/devkits/esp32-s3-series/esp32-s3-devkitc-1). I/O-expander reference if needed: [Microchip MCP23017](https://www.microchip.com/en-us/product/MCP23017). An I/O expander is not a safety interlock or motor driver.
