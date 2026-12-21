# Codex handoff — Trim Controller

This file carries the current project context into a Codex task. The original ChatGPT Project and this repository are separate; this is a concise decision and progress handoff, not a copy of the full ChatGPT conversation.

## Project objective

Develop software and hardware for a modular trim-tab controller for a roughly 6 m planing boat. The present code is a Wokwi software prototype only.

## Agreed constraints

- One ESP32 is the only controller MCU; no MCU belongs in the power module.
- Physical manual switches must have an electrical actuator path independent of ESP32 firmware and GPIO.
- Opposite directions on one actuator must never be energized together.
- Boot, reset, detected faults, and software stop conditions leave software outputs off.
- Manual input cancels AUTO. Required-input loss must stop AUTO, enter DEGRADED, and never restart AUTO automatically when data returns.
- Web UI is for setup/status; local control must not depend on Wi-Fi.
- Small display, illuminated physical buttons, and a web settings UI are the direction. CAN/NMEA is optional.
- Waveshare ESP32-S3-Touch-AMOLED-1.75-G (SKU 31264) purchase confirmed; verify PCB revision. No actuator, driver, fuse, cable, connector, enclosure, or final GPIO selection has been approved.
- Keep unknown vessel and actuator values as TBD. Do not invent AUTO thresholds or power ratings.

## Current implementation

Current source branch: work/codex-trimtab-modules, latest repository commit 10af468 (documentation; source remains the previously validated firmware prototype; no firmware release).

- src/main.cpp is the Wokwi adapter. The shared ControlCore in src/control_logic.h is called by firmware and host tests.
- Behavior is split into input_processing.h, mode_state.h, command_arbitration.h, actuator_simulation.h, and telemetry.h.
- test/control_logic_test.cpp exercises the same state, command, input, timing, simulation, and telemetry paths used by firmware for P-01 through P-10. P-11 and P-12 remain physical bench checks only.
- Wi-Fi startup is non-blocking. Local input handling runs every loop whether or not Wi-Fi is connected.
- AUTO remains a validity-gated placeholder and does not calculate trim from boat data.
- Owner-selected preliminary actuator candidate: Lenco 101 Standard, part 15054-001 (12 V, 57.15 mm stroke). Lenco separately lists a 24 V 101 Standard, part 15061-001; this is a distinct product variant, not evidence of cross-voltage tolerance. Current and permitted operating voltage (including charging and transients) remain TBD. Mechanical fit is deferred.
- Earlier baseline CI run [45241019073](https://github.com/Hamster555/Tt/actions/runs/45241019073) passed, but predates this refactor.
- CI run [45258585571](https://github.com/Hamster555/Tt/actions/runs/45258585571) exposed the P-10 endpoint bug; the fix uses direction-specific endpoint checks. CI run [45259694035](https://github.com/Hamster555/Tt/actions/runs/45259694035), attempt 2, passed P-01–P-10, ESP32-S3 build, Wokwi lint, and Wokwi simulation. Attempt 1 hit a Wokwi API transport close (code 1006); retry passed.
- Local verification could not run on the Codex host: g++, pio, and wokwi-cli are unavailable, and WOKWI_CLI_TOKEN is not present locally.

## Project documents

Read these before changing hardware behavior:

1. `AGENTS.md`
2. `CONTROL_REQUIREMENTS.md`
3. `DESIGN_BASELINE.md`
4. `ACTUATOR_DATA.md`
5. `BENCH_VALIDATION.md`

## Next work — electrical priority

1. Verify the confirmed Waveshare board's PCB revision; map its power input and exposed pins from the matching schematic.
2. Record the actual vessel nominal electrical system (12/24/48 V if applicable) and measure the bus across engine off, cranking, and charging; published engine charging amperes are not an actuator input-voltage specification.
3. Measure controller input current with display, Wi-Fi, and GPS active; obtain Lenco 15054-001's allowed direct-bus voltage range (including the 13+ V charging condition) and running/stall current. No motor-branch voltage regulator/converter is planned; if the 12 V variant is not approved for direct use on this bus, change actuator candidate.
4. Draw separate controller and motor power branches and preserve the hardware-independent manual path/interlock. Mechanical fitment is deferred; P-11/P-12 still require physical bench evidence.

## Electrical research update

- Honda publishes nominal 12 V charging examples with very different available current: BF15/20 lists a 12 A regulated alternator; BF200/225/250 lists a 90 A alternator and 60 A charging output. These figures describe charging current, not the voltage envelope at the actuator.
- Mercury documents an optional dual-mode 12 V/48 V charging system on some V10/V12 installations. Treat this as an example of vessel-system variation, not a basis to assume this project's actuator supports 48 V.
- Lenco offers 12 V and 24 V actuator variants. Lenco 100 Series keypad kits may have integrated control electronics or a remote solid-state control box. Bennett BOLT diagrams show a direct rocker arrangement and a separate control/relay module for indicator/AutoTrim Pro variants. These are comparison references; do not copy their protection ratings into this design.
- The controller should be designed around a verified vessel battery/bus and explicit actuator voltage variant, independent of engine make. All actuator range, current, and transient tolerance are still TBD. Sources are recorded in `ACTUATOR_DATA.md` and `DESIGN_BASELINE.md`.
- Preferred engine-running input is the documented analog tach signal at the engine/remote harness. OEM tachometers count pulses from the lighting coil/stator or a provided tach output; Yamaha's rigging guide specifies lighting-coil pulses and motor-dependent pole settings. Honda's control-box rigging table separates tach signal from switched ignition power. The signal is not a universal 12 V on/off line; confirm its waveform and voltage before interface design. Key-on/wake is separate and does not prove engine-running.
- If no usable analog tach signal exists, supported NMEA 2000 PGNs 127488 (RPM/trim) and 127489 (alternator voltage/status) through the correct engine interface/gateway are an alternate. Stale or absent engine-running data means AUTO unavailable. Do not splice into engine proprietary CAN or engine safety/shift circuits.
- No regulated motor supply is planned. The candidate actuator must be confirmed for direct operation from the actual boat DC bus while charging; otherwise select a compatible actuator instead of adding a motor voltage regulator.
- Suzuki control-box documentation separates the remote control, ignition switch, main harness, and control cable and includes neutral-safety and outboard trim/tilt functions. Engine remote wiring is engine-specific. The controller may monitor only a documented wake signal or network data through a protected input/interface.

## Hardware inputs still needed

Fill ACTUATOR_DATA.md with exact actuator models, permitted direct-bus supply range, running/stall current, stroke/travel, end switches or position feedback, duty cycle, route lengths, the boat's DC system measured across off/cranking/charging states, and the exact analog tach signal or supported NMEA 2000 engine interface available. Then review display mounting/sunlight conditions, manual panel layout, degraded-mode permissions, web-command priority in AUTO, and whether the approximately US$100 electronics target excludes enclosure and shipping.

## Current unresolved software variables

- AUTO_REQUIRED_INPUTS: GPS validity is currently only a simulation placeholder.
- WEB_COMMAND_DURING_AUTO_POLICY: prototype rejects web movement in AUTO; confirm final web/local semantics.
- DEGRADED_MANUAL_POLICY: prototype inhibits monitored firmware movement in DEGRADED; independent hardwired manual control is not simulated.
- MAX_SOFTWARE_COMMAND_MS: TBD from actuator travel and bench data. The 1500 ms limit is only a simulator API ceiling.
- POSITION_SOURCE: simulated percentage is not measured actuator position.
- HOLD_MEANING: prototype stops outputs and requires release plus a fresh press after returning to MANUAL; confirm operator meaning.

## Continuity note

The source ChatGPT Project is named `trimtabs`. Its synced mirror folder is not this repository; do not use its `sources/` folder as a writable checkout. Codex should open this GitHub repository or its local clone as the working project. The ChatGPT conversation remains available separately and is not automatically imported into Codex history.
