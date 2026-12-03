[README.md](https://github.com/user-attachments/files/35771734/README.md)
# Directional Drilling & Intercept Simulator: Quick Review

**S. Siddhu | SOGE | Central**
CalGEM Central District Field Engineering Unit · Version 3.2 · December 2026

---

## What it is

A single-file training simulator, `Directional_Drilling_Intercept_Sim.html`, for staff who review and permit **intercept well abandonments (IWAs)**. It shows how a directional well is planned and steered, and how it is guided onto an existing casing with magnetic ranging. It also walks through how an IWA program places cement.

A companion deck, `Directional_Drilling_Ranging_IWA_Training.pptx` (46 slides with speaker notes), teaches the concepts and walks through the simulator tab by tab.

## How to open

- Open the HTML file from the FEU SharePoint page in Edge or Chrome.
- There is nothing to install and no internet connection is needed. No scripts run outside the browser.
- Set **Animation speed** (0.25×–4×) on the tab bar to slow down or speed up every animation.

## Tabs at a glance

| Tab | What you do | What it teaches |
|---|---|---|
| **1 · Well Plan & Concepts** | Enter KOP, build rate, target TVD/displacement/azimuth; press **▶ Drill it** | Profile anatomy (KOP, build, EOB, hold, drop), MD vs TVD, quadrant bearings, declination |
| **2 · Whipstock Kickoff** | Step through open-hole or cased-hole whipstock runs | Pilot bit and rat hole; window mill and watermelon mill; wellbore 00 vs 01 |
| **3 · Steering: Motor vs Conventional** | Slide/rotate a mud motor with a toolface dial, or use a whipstock plus rotary BHAs | Toolface (MTF < 5°, GTF ≥ 5°), reactive torque, bit walk, motor yield, survey lag, trip cost |
| **4 · Ranging & Intercept (IWA)** | Auto-drill to the approach depth, range, steer to a soft tag, step through the IWA program | Position uncertainty, ranging methods, bullseye reading, hard stop, plug back and redrill, cement volumes |
| **5 · BHA, Toolface & Reference** | Orientation calculator, toolface chart, labeled BHA, adjustable bent housing | Motor BHA components, scribe-line alignment, glossary, assumptions |

## Key visuals

- **Well animation:** a 3-D earth cutaway at true vertical scale with formation tops, rig, casing, and a PDC bit that turns while drilling. Drag it to rotate.
- **Bit close-up:** a PDC bit with mud going down the pipe, out the nozzles and up the annulus with cuttings. It shows sliding vs rotating, and each ranging method.
- **Labeled BHA (8-1/2" hole):** bit, 6-3/4" motor (power section, transmission, bent housing, bearing section), string stabilizer, float sub, UBHO/mule-shoe key, Monels with MWD, crossovers, collars, HWDP and jar.
- **Bullseye:** looks down the old well at the bit's depth. Gold ring = uncertainty; green ring = contact (soft tag); orange dots = where the bit goes in the next 30/60/90 ft.

## Ranging methods (Tab 4)

| Method | What happens | Rig time per reading | Default range / accuracy* |
|---|---|---|---|
| **Ranging while drilling** (default) | Readings arrive every 10 ft while the bit drills | None | 60 ft · ±8% · ±6° |
| **Connection ranging** | A 5–10 min pause while a stand is added; bit near bottom, circulating | ≈ 9 min | 80 ft · ±5% · ±4° |
| **Conventional wireline** | Stop, circulate, pull the BHA, run the tool on wireline, trip back in | 1.5 hr + trips + 3 hr | 150 ft · ±5% · ±3° |

\*Illustrative and editable under **Ranging tool settings**.

## McKittrick Front 435 / 435 R preset

Built from the IWA program dated 3-30-2020 and the 06/25/2020 memo.

- **Old well:** 7" 26# casing cemented at 2,004'. 3-1/2" 9.3# tubing cemented at 1,604'. A **hard tag at 794'** is why an intercept is needed. Perforations at 1,687'–1,702'. ETD 1,920'.
- **Point of intercept:** 1,601' TVD. **Hard stop:** 1,646' TVD.
- **Intercept well:** 10-3/4" surface casing at 320'. 7" casing set about 100' above the point of intercept.
- **Memo tops:** Amnicola 795', Antelope 1,667'. **Isolation top:** 1,400' MD.
- **Program steps (animated):** casing → drill and range → soft tag → mill → cavity shot → clean out → cement to 100' above the 7" shoe → tag → abandon the intercept well.

## Quick exercises

1. **Hit the target (Tab 3, motor):** reach the 50 ft target radius with every dogleg under 8°/100 ft.
2. **Motor vs conventional (Tab 3):** drill the same plan both ways and compare rig hours.
3. **Find the old well (Tab 4):** auto-drill, then range and steer to a soft tag above the hard stop. Use 10-ft courses inside about 20 ft.
4. **Review like a regulator (Tab 4):** use wireline ranging only, with a new random seed. Compare rig time, then fill in the reviewer's checklist.

## Assumptions & limits

- Positions use the minimum curvature method. Motor yield is one constant rate while sliding; the ≈5.3 × bend-angle fill-in is only a rough rule.
- Position uncertainty grows linearly with depth (ft per 1,000 ft MD) and is lateral only. It is **not an ISCWSA model**.
- Ranging range and accuracy, and rig times, are illustrative teaching values.
- The old well is drawn at its surveyed position. Ranging re-locates the intercept well relative to it.
- The ~100 ft McKittrick surface spacing is inferred from MD − TVD at the point of intercept. Verify it against the actual locations.
- This is a training aid only. The operator's program, the ranging service company's models and CalGEM requirements govern.

## Files

| File | Purpose |
|---|---|
| `Directional_Drilling_Intercept_Sim.html` | The simulator (post to FEU SharePoint) |
| `Directional_Drilling_Ranging_IWA_Training.pptx` | 46-slide training deck with speaker notes |
| `README.md` | This quick review |
