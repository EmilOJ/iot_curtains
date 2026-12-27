# Shutter PCB — to do

Board state as of the 2026-12-10 20:12 save:
- DRC is clean, apart from 4 harmless silkscreen warnings on U2's top edge.
- The board matches the schematic.

Finished items are removed. The remaining items keep their original numbers.

Done so far:
- **C8 (0.1 µF) added at VSTOR.** It's routed on the top layer to pin 19 and pin 1.
- **C5, C4 and C2 grounds.** All have top-layer ground traces: C5 and C2 to pin 1, C4 to pin 15.
- **LBOOST and LBUCK moved to the back layer,** so the capacitors get the short top-layer paths.
- **C1 placed and routed.** VREF_SAMP runs 3.7 mm to pin 4, and its ground has its own trace to pin 5. R13's ground shares that quiet trace.
- **No pour under R10–R16 and C1** (former 1.3).
- **U1's ground ties to the back pour** through vias at C5, C4 and C2/C8 (former 1.10).
- **C3's 3D model** (former 1.9): skipped, by choice. The real part is 21.5 mm across and 7.4 mm tall (measured). Keep that in mind for the enclosure.
- **Silkscreen labels** (former 1.10): all 35 front labels are 0.8 × 0.8 mm, C3's back label stays 1.0 mm, and there are no overlaps left.
- **Pour strip closed** (former 1.6). The back pour is no closer than 0.4 mm to any divider pad, and nothing is directly under one.
- **Capacitor ground traces** (former 1.7): C4's return to pin 15 is 0.4 mm where there's room. The rest stays 0.2 mm, which is fine at these lengths.
- **C9 (bulk capacitor on VSTOR) skipped** (former 1.8), by choice. If the burst test in 4.2 shows dips, see the fallback there.
- **Power net class** LBOOST, LBUCK, VSTOR, VBAT, VDD and VIN_HARVEST are in class `Power`, 0.4 mm wide. The 0.2 mm parts left are the necks at U1's pins and the short C8 (VSTOR) and C2 (VIN_HARVEST) links, which have no room to widen.
- **Divider block moved next to U1** (former 1.6). The midpoint traces went from 4.7–9.5 mm to 3.4–4.4 mm, with no vias: OK_PROG 4.4, OK_HYST 3.4, VOUT_SET 4.3, VBAT_OV 3.8 mm.
- **LBOOST via moved off L1's pad** (former 1.5). It's now at (73.00, 46.15), with a 0.54 mm gap to the pad.
- **Quiet ground** (former 1.4): C1, R11, R13 and R15 share one trace into U1 pin 5. Nothing on it touches the pour, so it meets the rest of the ground only at U1.

The items below come from Claude's review and an outside review, both checked against the bq25570 datasheet (SLUSBH2G, section 10.1 "Layout Guidelines") and the ELNA supercap catalog.

## Quick glossary

| Term | Meaning on this board |
|---|---|
| **U1** | The bq25570 energy-harvesting charger chip (the small 20-pin square near the right edge). |
| **VSTOR** | U1's main internal power rail, pin 19. The harvester charges it, and the buck converter that makes VDD runs from it. Net name: `Net-(U1-VSTOR)`. |
| **VSS** | U1's ground pins: 1, 9, 15, 17 and the centre pad 21. They are all on net `GND`. |
| **Bypass capacitor** | A small capacitor placed right at a chip's pins to soak up fast current spikes. |
| **Pour** | The filled copper area on the back layer (B.Cu) connected to GND. |
| **Coordinates** | `(x, y)` in mm, as KiCad's status bar shows them with the default page origin. |

U1 pin positions, for orientation (pin 1 is top right):

```
             pin 5  4  3  2  1
                 (y = 50.90, x 68.80 → 70.80)
 pin 6  (68.11, 51.59)          pin 20 LBOOST (71.49, 51.59)
 pin 7                          pin 19 VSTOR  (71.49, 52.09)
 pin 8                          pin 18 VBAT   (71.49, 52.59)
 pin 9  VSS (68.11, 53.09)      pin 17 VSS    (71.49, 53.09)
 pin 10                         pin 16 LBUCK  (71.49, 53.59)
             pin 11 12 13 14 15
                 (y = 54.28, x 68.80 → 70.80; pin 14 = VOUT/VDD, pin 15 = VSS)
```

---

## 1. Board changes (you, in KiCad, before ordering)

All board changes are done.

### Before ordering (you)

- [ ] **J1 wiring note.** J1 pins: 1 = GND, 2 = CLOSE, 3 = STOP, 4 = OPEN. If you crimp the cable yourself, put the shutter's **common** wire on pin 1 and each button line on its pin. Write the order down, or put it on the silkscreen next to J1. Only if the shutter's cable comes with a ready-made connector does its pin order need checking against this.
- [ ] **L1 part choice:** the 22 µH SWPA4018S needs a saturation current above **300 mA**, which is TI's boost requirement. Check the exact part's datasheet or distributor listing.
- [ ] **C4 part choice:** 22 µF 0805, 10 V or higher. Check its DC-bias curve, since it should keep about 10 µF or more at 3 V.

---

## 2. Verification (Claude runs these once you save)

- [ ] **DRC, ERC and the board-vs-schematic check:** all clean.
- [ ] **Widths:** power nets are 0.4 mm, necked down only at U1.
- [x] **Footprints against datasheets** (checked 2026-12-10):
  - [x] **U1:** the pinout matches TI's pin table for all 20 pins, plus the pad. Pins 9 and 17 are "NC, connect to ground via the PowerPAD", and they are on GND. The pin 1 corner and counter-clockwise numbering match TI's RGR drawing. The pads (0.25 × 0.88 mm) and centre pad (2.0 mm) are close to TI's example land pattern (0.24 × 0.6 mm, 2.05 mm), which is fine.
  - [x] **C3:** the holes are 0.9 × 1.6 mm oval slots, with the long side across the pitch line, and the pads are 1.9 × 2.6 mm. The 1.2 × 0.5 mm tabs (Emil measured 1.2 × 0.5) fit with about 0.3 mm to spare on each axis. The measured pitch is about 4.85 mm, within the catalog's 5.0 ± 0.3. The 5.0 mm pitch, 21.5 mm outline and "+" mark at pad 1 (VBAT) are all correct. Trim the leads after soldering: about 1.9 mm sticks out on the front, near U2.
  - [x] **L1/L2:** 22 µH and 10 µH are the values TI requires. The KiCad library footprint for the Sunlord SWPA4018S was not checked against Sunlord's drawing, since no datasheet could be fetched. Distributors list the 10 µH part's Isat as 1.6 A, against TI's > 200 mA. Confirm the 22 µH part's Isat is > 300 mA (TI's boost requirement) when ordering.
  - [x] **Q1–Q3 (AO3400A, SOT-23):** pad 1 = G, pad 2 = S, pad 3 = D, matching AOS's pinout.
  - [x] **D1–D3 (BAT54J, SOD-323F):** pad 1 = cathode on VIN_HARVEST, matching Nexperia's pinout.
  - [x] **U2 (MDBT50Q-1MV2):** VDD and VDDH are both on VDD, which is normal-voltage mode, so leaving DCCH unconnected is fine. SWDIO/SWDCLK go to J2 and P0.18 to RST. Antenna keepouts are on both copper layers at the board edge.
  - [ ] **J1:** pin 1 = GND, 2 = CLOSE, 3 = STOP, 4 = OPEN. Check this against the shutter's actual cable before ordering.
- [ ] **C4 (22 µF, VDD):** TI asks for "at least 22 µF" on VOUT. A 22 µF 0805 at 3 V can lose half its capacitance to DC bias. Pick a 10 V-rated part and check its DC-bias curve. C6 (10 µF) also sits on VDD, which helps.
- [ ] **Silk warnings (optional):** only the 4 harmless warnings on U2's outline at the top edge remain. Nudge U2 down 0.1 mm to clear them.

## 3. Production files (Claude generates, you review)

- [ ] **Generate the package with kicad-cli:**
  - Gerbers, which are the copper, mask and silkscreen layers.
  - Drill files.
  - A BOM, the parts list.
  - A placement (CPL) file, with part positions for the assembly house.
- [ ] **Review the Gerbers:** open them in a Gerber viewer, such as the board house's own preview, before ordering.
- [ ] **Assembly note: ask for thorough flux cleaning.** The reason is in 1.3: leftover flux near the high-value resistors shifts the voltage thresholds.

## 4. Bring-up tests (on the real hardware, with an oscilloscope)

- [ ] **4.1 Cold start.** Start with C3 fully discharged (short it through a resistor first), then connect the harvesting source. Scope VSTOR and VDD, and check that VDD comes up cleanly once VSTOR passes about 3.42 V.
- [ ] **4.2 Radio bursts.** While the board pairs and advertises over BLE, scope VSTOR and VDD.
  - **The risk:** C3's internal resistance (up to 30 Ω) times about 10 mA of radio current is about 0.3 V. That's the whole gap between U1 turning VDD on (3.42 V) and off (3.12 V). If VSTOR dips below 3.12 V during a burst, VDD shuts off and the radio resets.
  - **If it dips:** there are no pads for C9. Options:
    - Fit a larger capacitor in C5's 0603 pads (10–22 µF, X5R, ≥10 V). Check it against the datasheet's guidance on CSTOR size, since a bigger CSTOR also slows the cold start.
    - Solder a bulk capacitor across C5 or C3 by hand on the prototype, to confirm the fix before the next board revision.
- [ ] **4.3 Voltage set points.** Measure with a meter:
  - VDD should be about **2.99 V**.
  - VDD should switch on at about **3.42 V** and off at about **3.12 V** on VSTOR.
  - C3 should stop charging at about **4.18 V**.
- [ ] **4.4 Radio range.** Test with the full-size C3 and the enclosure fitted, since both sit near the antenna.
- [ ] **4.5 Real shutter wiring.** Test with the actual OPEN, STOP and CLOSE lines connected through J1.
