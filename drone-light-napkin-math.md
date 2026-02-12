# Drone-Mounted Recreational Lighting — Napkin Math

> **Goal:** Mount an LED on a drone to illuminate a **6 × 6 m area** from **6 m height**, bright enough to *see* for recreational use (think: campsite, backyard hangout, night frisbee, etc).

---

## 1. How Much Light Do You Actually Need?

For "being able to see" recreationally, we're not building a construction site. We're somewhere around:

| Reference Point                  | Lux   |
| -------------------------------- | ----- |
| Full moon on a clear night       | ~0.3  |
| **Well-lit parking lot**         | ~10–20 |
| **What we want (comfy seeing)**  | ~20–30 |
| Outdoor workspace                | 50–100 |
| Construction site                | 100–200 |

**20–30 lux** is plenty — you can see faces, the ground, objects, move around safely, toss a ball.

### Raw Lumens

```
Lumens = Lux × Area
       = 25 lux × 36 m²
       = 900 lumens (perfect distribution)
```

Real optics aren't perfect — spill, hotspots, angle losses. Add **~50–80% overhead**:

> **~1,500–2,000 lumens** is the target.

For context, that's roughly **one decent handheld flashlight**.

---

## 2. Beam Angle

To cover 6 m wide from 6 m high:

```
half-angle = arctan(3 / 6) = ~27°
full beam angle ≈ 55–60°
```

A **standard 60° flood optic** fits perfectly. These are cheap and common for high-power LED modules.

---

## 3. LED Power Draw

Modern high-power LEDs run at **~100–150 lm/W** (system level, with driver). Using a conservative **120 lm/W**:

| Target         | Lumens   | LED Power | With driver (~85% eff.) |
| -------------- | -------- | --------- | ----------------------- |
| Minimum seeing | ~1,200   | ~10 W     | **~12 W**               |
| Comfy seeing   | ~1,800   | ~15 W     | **~18 W**               |
| Generous       | ~2,500   | ~21 W     | **~25 W**               |

### Sweet spot: **~15–20 W electrical**, producing ~1,500–2,000 lumens.

That's a single COB LED module (e.g. a Cree CXB or Luminus chip) on a small heatsink.

**Weight of the light module** (LED + optic + heatsink + driver): **~100–200 g**

That's *nothing* — less than a GoPro.

---

## 4. Energy Budget — Light Only

| Light Power | 30 min | 60 min |
| ----------- | ------ | ------ |
| 15 W        | 7.5 Wh | 15 Wh  |
| 20 W        | 10 Wh  | 20 Wh  |
| 25 W        | 12.5 Wh | 25 Wh  |

These numbers are tiny. The light is *not* the problem.

---

## 5. The Real Problem: Drone Hover Power

The drone's motors dwarf the light's power draw by **5–10×**.

| Drone Class                     | AUW (approx) | Hover Power | Typical Battery |
| ------------------------------- | ------------ | ----------- | --------------- |
| Mini (DJI Mini style)           | ~250 g       | ~30–40 W    | ~20–25 Wh      |
| Mid (DJI Air / Mavic style)     | ~800–1000 g  | ~80–120 W   | ~50–80 Wh      |
| Pro (DJI Mavic 3 / Inspire)     | ~1–2 kg      | ~100–150 W  | ~70–100 Wh     |
| Industrial (Matrice-class)      | ~5–7 kg      | ~300–500 W  | ~200–280 Wh    |

Adding a ~200 g light module is negligible on anything mid-size or larger.

---

## 6. Total System Power & Flight Time Estimates

### Scenario A: Mid-size drone + 20 W light

```
Hover:   ~110 W
Light:    ~20 W
Total:   ~130 W

With 77 Wh battery (e.g. DJI Mavic 3 class):
  → 77 / 130 = ~35 min (theoretical)
  → Real-world with reserves: ~25–30 min ✓
```

**30 minutes: ✅ Feasible** — a Mavic-3-class drone can probably do it.

```
For 60 min:
  → 130 W × 1 h = 130 Wh needed
  → That's ~1.5–2× the battery of most mid-size drones
  → ❌ Not realistic on a single battery
```

**60 minutes: ❌ Not on a mid-size drone without battery swaps.**

---

### Scenario B: Larger / custom drone + 20 W light

```
Hover:   ~300 W  (heavier drone, but more payload/battery capacity)
Light:    ~20 W
Total:   ~320 W

With 270 Wh battery (e.g. DJI Matrice 350):
  → 270 / 320 = ~50 min (theoretical)
  → Real-world: ~40 min
```

**30 minutes: ✅ Easy.**

**60 minutes: ❌ Still short**, but closer. Two batteries with a swap could do it.

---

### Scenario C: Tethered drone

```
Power comes from the ground via a thin cable.
Light:    ~20 W (or crank it up to 100 W+ because why not)
Hover:   powered from ground
Duration: ∞ (until you unplug it)
```

**30 minutes: ✅**
**60 minutes: ✅**
**All night: ✅**

This is the "correct" answer for extended duration. Companies like **Elistair** and **Fotokite** sell these commercially.

---

## 7. Summary Table

| Approach                        | Light | Flight Time | Cost Ballpark | Practicality |
| ------------------------------- | ----- | ----------- | ------------- | ------------ |
| Mavic-class + 20 W LED         | Good  | ~25–30 min  | ~$1,500–2,500 | ⭐⭐⭐ Easy  |
| Matrice-class + 20 W LED       | Good  | ~35–45 min  | ~$5,000+      | ⭐⭐ Overkill |
| Custom build + big battery     | Good  | ~30–45 min  | ~$1,000–3,000 | ⭐⭐ Fun project |
| Mavic-class + battery swaps    | Good  | 2 × 25 min  | ~$1,800–2,800 | ⭐⭐⭐ Practical |
| Tethered drone                 | Great | Unlimited   | ~$3,000–10,000| ⭐⭐⭐⭐ Best for 60min+ |

---

## 8. Quick Parts List (DIY Light Module)

If you're strapping something to an existing drone:

| Part                            | Example                    | Weight    | Cost     |
| ------------------------------- | -------------------------- | --------- | -------- |
| LED COB module (15–20 W)        | Cree CXB1310 / Luminus CXM | ~5–10 g   | ~$5–15   |
| 60° reflector/optic             | Ledil or Carclo TIR optic  | ~10–20 g  | ~$3–8    |
| Heatsink (small aluminum)       | 40×40 mm pin-fin           | ~30–60 g  | ~$3–5    |
| LED driver (constant current)   | Meanwell LDD-700H or similar| ~10–20 g | ~$5–10   |
| Wiring + mounting               | —                          | ~20–30 g  | ~$5      |
| **Total**                       |                            | **~80–150 g** | **~$20–40** |

Power source: Tap directly off the drone's main LiPo (with appropriate voltage regulation), or a small separate 2S/3S LiPo pack (~50–100 g for 20 Wh).

---

## 9. Key Takeaways

1. **The light is the easy part.** ~20 W, ~150 g, ~$30. A single LED module with a flood optic.
2. **The drone's hover power is 5–10× the light's draw.** The light barely dents flight time.
3. **30 minutes is realistic** on a decent consumer/prosumer drone (Mavic 3 class).
4. **60 minutes is hard** without a tethered system or battery swaps.
5. **For recreation, ~1,500–2,000 lumens with a 60° flood** is the sweet spot — enough to see comfortably, not so much it blinds everyone.

---

*Back-of-napkin calculations. Real-world results will vary with wind, temperature, altitude, drone efficiency, and how much your friends complain about the buzzing.*

---

## 10. Drone Compatibility Matrix

> **Assumptions:** ~20 W light module, ~150–200 g payload. Flight times are estimates with the light running continuously. "Real-world" accounts for wind, reserves, and non-ideal conditions. Costs are approximate street prices (USD, 2024).

### Commercial — Consumer / Prosumer

| Drone | AUW | Battery | Hover Power (est.) | Total w/ Light | Theoretical | Real-World | 30 min | 60 min | Cost (approx) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DJI Mini 4 Pro | ~249 g | ~28 Wh | ~35–40 W | ~55–60 W | ~28 min | ~20 min | ❌ barely flies with payload | ❌ | ~$760 |
| DJI Air 3 | ~720 g | ~52 Wh | ~80–90 W | ~100–110 W | ~28 min | ~22 min | ❌ tight | ❌ | ~$1,100 |
| DJI Mavic 3 Classic | ~895 g | ~77 Wh | ~100–110 W | ~120–130 W | ~35 min | ~27 min | ⚠️ marginal | ❌ | ~$1,400 |
| DJI Mavic 3 Pro | ~958 g | ~77 Wh | ~105–115 W | ~125–135 W | ~34 min | ~26 min | ⚠️ marginal | ❌ | ~$2,200 |
| Autel EVO II Pro V3 | ~1.2 kg | ~93 Wh | ~110–130 W | ~130–150 W | ~37 min | ~30 min | ✅ just | ❌ | ~$1,800 |
| Autel EVO Max 4T | ~1.4 kg | ~98 Wh | ~120–140 W | ~140–160 W | ~37 min | ~28 min | ⚠️ marginal | ❌ | ~$7,000 |

**Notes:** Consumer drones don't officially support payloads. You'd be zip-tying or 3D-printing a mount to the underside. Voids warranty. Works fine, but know the risks.

### Commercial — Enterprise / Industrial

| Drone | AUW | Battery | Hover Power (est.) | Total w/ Light | Theoretical | Real-World | 30 min | 60 min | Cost (approx) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DJI Mavic 3 Enterprise | ~920 g | ~77 Wh | ~110 W | ~130 W | ~35 min | ~28 min | ⚠️ marginal | ❌ | ~$3,500 |
| Skydio X10 | ~1.5 kg | ~100 Wh (est.) | ~100–120 W | ~120–140 W | ~43 min | ~35 min | ✅ | ❌ | ~$10,000+ |
| DJI Matrice 30T | ~3.7 kg | ~240 Wh | ~280–320 W | ~300–340 W | ~42 min | ~35 min | ✅ easy | ❌ | ~$10,000+ |
| DJI Matrice 350 RTK | ~6.3 kg | ~274 Wh (2×TB65) | ~300–350 W | ~320–370 W | ~44 min | ~38 min | ✅ easy | ❌ (swap for 2×30) | ~$11,000+ |
| Freefly Alta X | ~6.7 kg | ~600+ Wh (config.) | ~400–500 W | ~420–520 W | ~69 min | ~50 min | ✅ easy | ⚠️ close w/ big pack | ~$15,000+ |
| Acecore Zoe | ~5.5 kg | ~500 Wh (est.) | ~350–400 W | ~370–420 W | ~60+ min | ~45 min | ✅ easy | ⚠️ close | ~$12,000+ |

**Notes:** Enterprise drones have proper payload mounts and accessory ports. The Matrice series and Alta X are workhorses — they're designed to carry cameras and sensors, so a 200 g LED is nothing. Total overkill for recreation, but if you already have access to one...

### Open Source / DIY Builds

| Platform / Frame | Typical AUW | Typical Battery | Hover Power (est.) | Total w/ Light | Theoretical | Real-World | 30 min | 60 min | Cost (approx) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Holybro X500 V2** (quad, ArduPilot/PX4) | ~1.8 kg (w/ 4S 5Ah) | ~74 Wh (4S 5000mAh) | ~120–150 W | ~140–170 W | ~26 min | ~20 min | ❌ needs bigger battery | ❌ | ~$300–500 + battery |
| **Holybro X500 V2** (w/ 6S 5Ah) | ~2.0 kg | ~111 Wh (6S 5000mAh) | ~110–140 W | ~130–160 W | ~42 min | ~32 min | ✅ | ❌ | ~$350–550 + battery |
| **Holybro S500** (quad, ArduPilot/PX4) | ~1.6 kg | ~74 Wh (4S 5000mAh) | ~100–130 W | ~120–150 W | ~30 min | ~23 min | ⚠️ marginal | ❌ | ~$250–400 + battery |
| **F450/S500 clone** (quad, ArduPilot) | ~1.5–2.0 kg | ~74 Wh (4S 5000mAh) | ~110–140 W | ~130–160 W | ~28 min | ~22 min | ⚠️ marginal | ❌ | ~$150–300 + battery |
| **Tarot 680 Pro** (hex, ArduPilot) | ~4.0 kg (w/ 6S 10Ah) | ~222 Wh (6S 10000mAh) | ~200–280 W | ~220–300 W | ~44 min | ~35 min | ✅ easy | ❌ | ~$400–700 + battery |
| **Tarot 680 Pro** (hex, dual 6S 10Ah) | ~4.8 kg | ~444 Wh | ~250–320 W | ~270–340 W | ~78 min | ~55 min | ✅ easy | ⚠️ close | ~$500–900 + batteries |
| **Custom endurance hex** (large props, efficient motors, ArduPilot) | ~5–7 kg | ~400–600 Wh | ~250–400 W | ~270–420 W | ~60–85 min | ~45–60 min | ✅ easy | ⚠️ to ✅ | ~$800–2,000 + batteries |

**Notes:** Open-source gives you full flexibility — you choose the frame, motors, props, FC, and battery. ArduPilot and PX4 both support autonomous loiter (hover in place), which is exactly what you'd want. Key efficiency levers: **bigger props + lower KV motors = longer flight time**. A 13–15" prop hex on 6S is the sweet spot for endurance with a light payload.

### Tethered Systems

| System | Type | Max Altitude | Payload | Light Power Budget | 30 min | 60 min | All Night | Cost (approx) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Elistair Orion 2 LE** | Commercial tethered | ~100 m | ~2.5 kg | 100+ W easy | ✅ | ✅ | ✅ | ~$20,000+ |
| **Fotokite Sigma** | Commercial tethered | ~60 m | ~1 kg | 50+ W easy | ✅ | ✅ | ✅ | ~$15,000+ |
| **DIY tethered** (ArduPilot + ground PSU + tether cable) | Custom | ~20–50 m | flexible | 100+ W easy | ✅ | ✅ | ✅ | ~$500–2,000 |

**Notes:** Tethered is the "cheat code" for duration. Ground power supply feeds the drone through a thin cable. No battery limits. The trade-off is you're anchored to a spot and altitude is limited by cable weight. For a **stationary** rec setup (lighting a campsite, backyard, event), this is honestly the best answer. A DIY tethered rig with a $300 open-source quad and a bench power supply is a very doable weekend project.

---

## 11. Matrix Summary — The Quick Answer

| | 30 Minutes | 60 Minutes |
| --- | --- | --- |
| **Cheapest option** | DIY quad (Holybro X500 + 6S battery) — **~$500** | DIY tethered quad — **~$500–1,000** |
| **Easiest option** | Autel EVO II Pro or DJI Mavic 3 + strapped LED — **~$1,500–2,000** | Battery swap on any ⚠️/✅ drone above |
| **Best bang for buck** | Tarot 680 hex + ArduPilot + 6S 10Ah — **~$600–800** | Same hex + dual batteries — **~$800–1,000** |
| **Money is no object** | DJI Matrice 350 RTK — **~$11,000+** | Freefly Alta X w/ big pack or Elistair tethered |
| **Set and forget** | Any tethered system | Any tethered system |

---

### Legend

| Symbol | Meaning |
| --- | --- |
| ✅ | Comfortably achievable |
| ⚠️ | Marginal — possible but cutting it close, may need ideal conditions |
| ❌ | Not practical on a single charge |

---

*All figures are napkin estimates. Actual flight times depend heavily on wind, temperature, payload mounting (drag), hover efficiency, and battery health. Always maintain safe landing reserves (~20% battery). Check your local drone regulations — flying at night may require additional waivers or certifications depending on jurisdiction.*