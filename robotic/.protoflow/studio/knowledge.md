# OpenEDA Robotics – Delivery Robot Controller Rev D: project knowledge
Faithful reproduction of ESP32 delivery robot controller: power in, two LM2596 bucks, CP2102 USB-UART, ESP32, DRV8833 carrier, 2x VL53L0X carriers.

## Status
- Phase: Checking the design
- Last working on: Reviewing the entire board placement, routing, footprint constraints, and DRC while preserving the 0.30 mm GND clearance.
- Board: 116.5 × 102.5 mm; Expanded existing outline 10 mm per side; no component or track moved.

## Decisions (settled)
- Unsourced parts: MBR560, fuses, SW1 (ON-OFF-ON), motors, Pololu carriers drawn as generic symbols - No catalog part / CAD; not substituted without user approval
- Passives: 0603 ceramics/resistors, SMD electrolytics - Defaults
- Ground net clearance: Keep 0.30 mm - User explicitly chose to retain the current clearance.

## Worked out
- Current DRC: At 0.2 mm board clearance, 9 footprint-internal clearance findings remain on J5, U1, U3, D3 and D4; 2 GND and 1 USB_DP connections remain open. Moving a footprint cannot change its own pad-to-pad clearance.
- USB routing: USB J5-to-U3 routing is long and largely uncoupled; the attempted pair route added redundant copper without resolving the open connection and was reverted.
- Placeholder footprints: Several fuses, diodes, electrolytic capacitors, switch and carriers use generic PinHeader footprints; their physical and current ratings must be verified before fabrication.
- Ground routing blocker: U3.3 is blocked by neighboring USB_DP and RI pads: GND net-class clearance is 0.30 mm while its 0.5 mm-pitch pads leave roughly 0.22 mm between neighboring copper pads; attempted 0.2 mm trace was blocked without changing rules.
- Ground zone adjustment: Extended existing B.Cu GND zone to cover the expanded left-side USB region y=55–80 mm; no footprints or routes moved. DRC and open connection counts unchanged.
- USB pair attempt: Reverted duplicate tracks and vias introduced by unsuccessful USB pair route; no USB connectivity improvement.
- CP2102 minimum land width: CP2102-GMR datasheet p.13 recommends 0.20–0.30 mm perimeter land width at 0.50 mm pitch. Current U3 footprint uses 0.28 mm lands, leaving about 0.22 mm between pads; the bundled alternative uses 0.25 mm lands, leaving 0.25 mm and still fails a 0.30 mm ground clearance. No verified replacement footprint applied.
- Regulator footprint clearance: U1 1.50 mm circular pads on 1.70 mm pitch leave about 0.20 mm; GND’s 0.30 mm constraint flags adjacent pads. U2 uses 1.40 mm pads on 1.71 mm pitch, but its substitute footprint and hole fit for U1 are not yet verified.
- Footprint sourcing: A CP2102-GMR external CAD lookup was unavailable because credentials were not configured. USB connector datasheet PDF had no extractable package dimensions. Keep current parts and footprints until verified.

## Next steps
1. Check the complete board and identify safe in-scope fixes.
2. Apply targeted fixes and recheck; report any unresolved fabrication or clearance blockers.
