# 12V 2.5A DC UPS — Build & Wiring Guide
### For a Jio Fiber router, 4S3P pack (12x 18650, 2000mAh)

This guide walks every wire in the system, subsystem by subsystem, in the order you should build and test them. **Build and test each subsystem separately before connecting the next one** — don't wire the whole thing at once.

---

## 1. Parts and their pinouts

| Part | Pins/terminals you'll use |
|---|---|
| SMPS (24V 5A) | AC L, AC N, AC GND (input) · +V, −V (24V DC output) |
| Charging buck (XL4015 #1) | IN+, IN− · OUT+, OUT− · two trimpots: one sets output voltage (CV), one sets current limit (CC) |
| Output buck (XL4015 #2) | IN+, IN− · OUT+, OUT− · same two trimpots |
| BMS (4S) | P+, P− (pack terminals — battery side) · C+/C− or combined with P+/P− depending on board (charge & discharge share the same P+/P− on most simple 4S boards) · B0, B1, B2, B3, B4 (balance leads — one per cell junction) |
| IRF4905 MOSFET (TO-220) | Gate (G), Drain (D), Source (S) — **verify with a multimeter/datasheet for your exact part before wiring; pinout can vary slightly by batch** |
| SR560 diode | Anode (unmarked end), Cathode (banded end) |
| 1kΩ resistor | No polarity |
| 4700µF capacitor | Long leg = +, short leg / stripe = − |
| Router | Barrel jack — **check polarity with a multimeter on the original adapter before wiring; most Jio ONT/router units are center-positive, but confirm yours** |

---

## 2. Subsystem A — Mains input and SMPS

1. Wire AC mains L and N into the SMPS's AC input terminals. Connect earth/ground if the SMPS chassis has a ground terminal.
2. Do **not** connect anything to the DC output yet.
3. Power it on and measure across +V/−V with a multimeter. Confirm it reads ~24V before proceeding. If your SMPS has an output trimpot, you can fine-tune it here, but 24V is fine as-is.
4. Power off before continuing.

---

## 3. Subsystem B — Charging buck, calibrated with a dummy load (no battery yet)

**Do this before the battery is anywhere near the circuit.**

1. Wire SMPS +V/−V → charging buck IN+/IN−.
2. Connect a multimeter across the buck's OUT+/OUT−. Do **not** connect the battery yet.
3. Power on. Turn the **voltage** trimpot until OUT+/OUT− reads **16.6V**.
4. Now you need to set the current limit. The easiest safe method: short OUT+ to OUT− through a low-value power resistor (or a car headlight bulb as a dummy load) and measure current in series with a multimeter, adjusting the **current** trimpot until it reads your target charge current (**2–3A** for this pack, i.e. roughly 0.3–0.5C on the 6Ah pack). If you don't have a good dummy load, many buck modules let you approximate this by briefly shorting OUT+ to OUT− directly through the meter on a high current range — only do this if you're confident with the module, since a dead short with no current limiting set can spike hard.
5. Power off. Voltage and current limits are now set — don't touch the pots again once the battery's connected unless you're deliberately re-tuning.

---

## 4. Subsystem C — Battery pack and BMS

You should already have your 4 groups of 3 cells matched and ready (see previous step-by-step).

1. Join each group of 3 cells in parallel first — this gives you 4 "super-cells" of ~6000mAh at ~3.7V nominal each.
2. Connect the 4 groups in series into your battery holder: group 1's negative to group 2's positive, group 2's negative to group 3's positive, and so on. This gives you the full 4S string: one overall + terminal, one overall − terminal, and 3 internal junctions.
3. Wire the BMS balance leads:
   - B0 → overall pack negative (before group 1)
   - B1 → junction between group 1 and group 2
   - B2 → junction between group 2 and group 3
   - B3 → junction between group 3 and group 4
   - B4 → overall pack positive (after group 4)
4. Wire BMS P− to the pack's overall negative, and P+ to the pack's overall positive **through** the BMS's protection circuit (P+ is the protected output, not the raw cell positive — check your board's silkscreen, this varies by board layout).
5. Before connecting anything else, measure BMS P+/P− with a multimeter. You should read the full pack voltage (should be close to what your 4S string reads directly). If it reads 0V or very low, a balance lead is likely miswired or reversed — stop and recheck before going further.

---

## 5. Subsystem D — Charging the pack for the first time

1. Now connect the charging buck's OUT+/OUT− (already calibrated in Section 3) to the BMS's P+/P−.
2. Power the SMPS on and monitor with a multimeter. Charging current should taper down as the pack approaches 16.6V — that's the CC/CV behavior working correctly.
3. Let it charge fully at least once before moving to the switching stage, so you're testing the auto-switch with a genuinely full pack.

---

## 6. Subsystem E — Isolation diode and MOSFET switch

1. **Diode:** wire SMPS +V → SR560 anode. The cathode (banded end) goes to the common junction node (call this Node C — it's where the diode output and the MOSFET output will meet).
2. **MOSFET:** wire the battery's positive terminal (BMS P+, after the BMS) to the MOSFET **Source**. Wire the MOSFET **Drain** to Node C (same junction the diode feeds).
3. **Gate control:** wire the MOSFET **Gate** to SMPS +V (so that when mains is present, the higher SMPS voltage on the gate relative to the battery-referenced source holds the MOSFET off). Wire the **1kΩ resistor** between the Gate and the battery negative / circuit ground, so that when SMPS +V disappears, the gate is pulled down and the MOSFET turns on.
4. **Test before trusting it:** with the battery connected but SMPS powered off, measure Node C voltage — it should read close to battery voltage (MOSFET on, diode blocking reverse). Then power the SMPS on and measure Node C again — it should read close to 24V minus one diode drop (~23.4V), and if you probe the MOSFET Source, it should **not** be pulled up to that same voltage (confirming the MOSFET is actually off, not leaking through the body diode as discussed earlier). If the Source voltage does creep up toward Node C's voltage with the SMPS on, your MOSFET orientation is reversed — swap Source and Drain.

---

## 7. Subsystem F — Buffer capacitor and output buck

1. Wire the 4700µF capacitor across Node C to ground, **respecting polarity** (long leg / + to Node C, short leg / stripe to ground). Getting this backward can cause the capacitor to fail, sometimes violently — double-check before powering on.
2. Wire Node C → output buck IN+, and circuit ground → output buck IN−.
3. With no router connected yet, power on and measure OUT+/OUT− with a multimeter. Adjust the voltage trimpot until it reads **12.0V**. Leave the current trimpot maxed (or wherever gives you a full 2.5A capability — check your specific module's documentation for how its current limit trimpot behaves).
4. Power off.

---

## 8. Final connection — the router

1. Confirm your router's barrel jack polarity and size once more with a multimeter on the original adapter.
2. Wire output buck OUT+/OUT− to a matching barrel connector, respecting polarity.
3. Power the whole system on, plug the router in, and confirm it boots normally on mains power.
4. **Test the switchover:** with the router running, unplug the SMPS from AC. The router should stay powered without a reboot. Then plug mains back in and confirm it switches back and resumes charging.

---

## Safety checklist before first full power-up

- [ ] Every electrolytic capacitor's polarity double-checked
- [ ] MOSFET Source/Drain orientation verified by the Node C test in Section 6
- [ ] Charging buck voltage confirmed at 16.6V and current confirmed at 2–3A **before** the battery was ever connected
- [ ] Output buck confirmed at 12.0V **before** the router was connected
- [ ] BMS balance leads wired to the correct junctions, verified by a full-pack voltage reading at P+/P−
- [ ] A 3A fuse in series with the battery's positive lead, ahead of the MOSFET
- [ ] Router barrel jack polarity confirmed against the original adapter
