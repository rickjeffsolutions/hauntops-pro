# HauntOps Pro — Fire Marshal Compliance Guide

> **Last updated:** 2025-10-03 (before opening weekend, obviously)
> **Owner:** @mireille / ops-legal channel
> **Status:** DRAFT — Tariq said get this merged before the 6th or we're dark in TX

---

<!-- TODO: get this reviewed by an actual lawyer, not just Dmitri who "knows someone at the county" -->

## Overview

This document covers the baseline compliance requirements for operating a haunted attraction venue under HauntOps Pro. It is **not** a substitute for local code. Every jurisdiction is different and if you're in Louisiana or Chicago you're on your own because those fire marshals do not play.

This is pulled from our actual audit records for the 2023 and 2024 seasons. Some of this is written weird because I originally drafted it in a spreadsheet at like 1am and then copy-pasted it here. Sorry.

---

## Egress Requirements

### The Basics

Minimum egress width: **44 inches** for any corridor that guests will actually use as an exit path. This is federal ADA + NFPA 101 and there is no negotiating it.

Exit signs must be:
- Illuminated (battery backup required, minimum 90-minute rating)
- Visible from **any point** in a room, not just the door
- Not obstructed by props, fog, strobe lighting, or "ambiance"

<!-- this last one cost us the Shreveport venue in 2022. never again. Mireille still brings it up -->

### Door hardware

All egress doors must open with **single motion, no special knowledge**. This means:
- No padlocks. Not even decorative ones.
- No sliding bolts unless they are on the INSIDE and obviously marked
- Panic hardware (crash bars) required on any assembly occupancy door rated for 50+ persons

If you have a maze-style layout, every dead end needs a clearly marked "EXIT" panel that staff can open from the guest side. Theater-style hinges only. Do NOT use the magnetic locks from the vendor on Amazon — those are for offices, not assembly occupancy. See ticket #441 for the whole saga on that.

### Occupant Load

Formula the platform uses internally:

```
max_guests = floor_area_sqft / occupant_load_factor
```

Occupant load factors by space type:
| Space Type | Factor (sq ft/person) |
|---|---|
| Assembly, concentrated (no fixed seating) | 7 |
| Corridor/pathway | 5 |
| Waiting/queue area | 5 |
| Actor staging rooms | 50 |

These are NFPA 101 Table 7.3.1.2 numbers. HauntOps calculates this automatically from your floor plan if you've uploaded it — if you haven't, why haven't you, go do that now.

---

## Pyrotechnic Inspections

### What counts as pyrotechnics

If it makes fire or sparks and it's not a candle, it probably counts. Specifically:

- Flame bar effects
- CO2 cannons with flash powder add-ons (yes, even the "theatrical" ones)
- Sparkle fountains
- Flash pots
- Any device listed in NFPA 1126 Chapter 4

Fog machines, air cannons (no flash), and LED "fire" effects are **not** pyrotechnics and do not trigger this section. See below for the fog machine thing specifically.

### Inspection cadence

<!-- Konstantin had a whole different schedule in the v1 doc but the fire marshal in Harris County explicitly told us this was wrong so I'm using the actual numbers now -->

| Effect Type | Pre-season inspection | Mid-season check | Post-incident review |
|---|---|---|---|
| Flame bars | Full licensed inspection | Every 14 operating days | Required within 48h |
| Flash pots | Full licensed inspection | Every 7 operating days | Required within 24h |
| Sparkle fountains | Full licensed inspection | Every 21 operating days | Required within 48h |

"Full licensed inspection" = must be performed by a licensed pyrotechnic operator (ATF licensed, state-licensed where required). You cannot have a staff member do this. I don't care how long they've worked there. No.

The inspection log must be kept **on-site** in physical form. PDF on a phone does not count. Print it. File it. The binder goes next to the sprinkler panel, not in someone's car.

### After a misfire or unintended discharge

1. Immediately clear the area
2. Do not attempt to reset the effect
3. Call the licensed operator. Their number is in your HauntOps venue profile under Emergency Contacts
4. Document in the HauntOps incident log within 2 hours — this is the legal timestamp
5. Do not operate any pyrotechnic effects until the operator clears them

---

## Actor Headcount Rules

### Minimum staffing ratios

<!-- this section was a nightmare to standardize because every state is different. what's here is the most conservative version that passes everywhere we've operated. Mireille reviewed this one. -->

| Venue capacity (guests/hour) | Minimum non-performer staff | Notes |
|---|---|---|
| Up to 100 | 3 | Includes 1 designated safety monitor |
| 101–250 | 5 | Includes 2 designated safety monitors |
| 251–500 | 8 | Includes 3 designated safety monitors |
| 500+ | consult local AHJ | We don't have data above this, contact Tariq |

"Safety monitor" means someone whose ONLY job in an emergency is to direct guests to exits. They cannot also be running a scare effect. They cannot be in costume that obscures their face. They need a vest or clearly visible designation. This is non-negotiable.

### Actor placement restrictions

- No actor may physically touch a guest. Ever. Regardless of what your state law says about "implied consent" — just don't. See: every lawsuit we've had.
- Actors in tight corridor spaces need a clear "break away" path that doesn't require them to go through the guest area
- No actor staging areas directly adjacent to flame effects without a 36-inch clearance minimum
- Actor headcount must be logged at start of each operating night in HauntOps — this is your timestamp if anything goes wrong

### Egress actor protocol

Every actor must know the nearest two exits from their position. This is part of onboarding. If they don't know, they don't go in. Test them. It's in the HauntOps onboarding checklist — use it.

---

## The Fog Machine Permit Question

Okay. Someone is going to ask you about this. A fire marshal, an inspector, a worried parent, a journalist who's writing a puff piece. Here's the answer.

### Short answer to give

> "Our fog machines are water-based fluid effects, not combustion-based. They are not regulated under pyrotechnics codes. We maintain MSDS documentation for all fluid on-site. Our smoke detectors are rated for theatrical haze environments."

<!-- this is the actual language Mireille got from the county attorney in 2023. use it. do not improvise. -->

### What you actually need

1. **MSDS / SDS sheets** for every fog fluid you use. Keep them in the compliance binder.
2. **Detector documentation** — if you have air-sampling or beam-type smoke detectors instead of ionization (because ionization goes off constantly with fog), you need documentation showing why you made that choice and that the system was installed by a licensed contractor.
3. **Ventilation records** — some jurisdictions require air exchange rates to be documented for venues with high fog output. Check your local AHJ. Texas and Florida are the pain points here.

If someone asks for a "fog machine permit," there is no such thing in most jurisdictions. But don't say "there's no such thing" in a way that sounds dismissive. Say "fog machines used with water-based fluids don't require a separate permit — here's our documentation." Then hand them the binder. Being cooperative costs nothing.

If they still push back: stop talking, call Tariq, do not sign anything.

---

## Platform integration notes

HauntOps will automatically flag compliance issues in the dashboard when:
- Venue capacity exceeds calculated max from uploaded floor plan
- Pyrotechnic inspection dates are overdue (14-day warning, then red)
- Actor log hasn't been submitted for current operating night

These are warnings, not locks. You can still operate. But if something happens and the log shows the warning was active, that's a problem in court. Tariq was very clear about this.

---

## Revision history

| Date | Who | What |
|---|---|---|
| 2023-09-18 | @konstantin | Initial draft |
| 2024-01-12 | @mireille | Rewrote egress section after Harris County audit |
| 2024-09-30 | @mireille | Added pyro cadence table, updated actor ratios |
| 2025-10-03 | me | Cleaned up, added fog machine section, merged from the old Google Doc |

<!-- TODO: someone needs to check if the Louisiana numbers are different. I think they are. blocked since March 14 on this -->
<!-- also: get the Georgia addendum from Dmitri, he has it somewhere, JIRA-8827 -->