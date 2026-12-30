# Hazard Analysis and Risk Assessment (HARA)

| | |
|---|---|
| **Document ID** | BPM-HARA-001 |
| **Status** | Draft complete, not independently reviewed |
| **Input** | [Item definition](01-item-definition.md), BPM-ITEM-001 |
| **Reference** | ISO 26262:2018, Part 3 (concept phase) |

> **Self-study project, not a certified safety case.** The system is fictional
> and the ratings are made for learning. Definitions are paraphrased; the
> standard itself is the authority.

## 1. Method

1. Take each malfunctioning behaviour (MF) from the item definition.
2. Combine it with a driving situation to form a **hazardous event** (HE).
3. Rate severity, exposure and controllability, and write down why.
4. Determine the ASIL.
5. Write a safety goal for each hazardous event that has an ASIL.

**Safety mechanisms inside the item are not credited here.** The HARA asks how
bad the failure would be without them. Crediting the redundant sensors or the
hydraulic fallback now would hide the risk that justifies having them.

## 2. Rating guide

**Severity (S): how badly could people be hurt?**

| Class | Meaning |
|---|---|
| S0 | No injuries |
| S1 | Light to moderate injuries |
| S2 | Severe injuries, survival probable |
| S3 | Life-threatening or fatal injuries |

**Exposure (E): how often is the vehicle in this situation?**
Rate the driving situation, not how often the fault occurs.

| Class | Meaning | Rough share of driving time |
|---|---|---|
| E0 | Practically never | - |
| E1 | Very rare | Not specified |
| E2 | Low | Below 1 % |
| E3 | Medium | 1 % to 10 % |
| E4 | High | Above 10 % |

For short situations that happen often, exposure can be rated by frequency
instead: E4 almost every drive, E3 about once a month or more, E2 a few times a
year, E1 less than once a year.

**Controllability (C): can the driver or others avoid the harm?**

| Class | Meaning | Rough share able to avoid harm |
|---|---|---|
| C0 | Controllable in general | - |
| C1 | Simply controllable | 99 % or more |
| C2 | Normally controllable | 90 % to 99 % |
| C3 | Difficult or impossible to control | Below 90 % |

**ASIL.** If any class is 0, no ASIL is assigned. Otherwise, adding the three
numbers gives the same result as the table in the standard:

| S + E + C | 10 | 9 | 8 | 7 | 6 or less |
|---|---|---|---|---|---|
| **Result** | ASIL D | ASIL C | ASIL B | ASIL A | QM |

### Worked example from a different system

*Both low-beam headlamps fail while driving at night on an unlit rural road.*

| | Rating | Reason |
|---|---|---|
| S | S3 | Leaving the road or a collision at rural speed can be fatal |
| E | E3 | Unlit rural roads at night are a modest share of driving time |
| C | C2 | Most drivers can slow down and stop using remaining light |
| ASIL | **B** | 3 + 3 + 2 = 8 |

## 3. Hazardous events

| ID | Malfunction | Driving situation | Possible consequence |
|---|---|---|---|
| HE-01 | MF-01 No braking | City, 50 km/h, pedestrian on a crossing ahead | Pedestrian is hit |
| HE-02 | MF-01 No braking | Motorway, 130 km/h, approaching the end of a traffic jam | High-speed rear-end collision |
| HE-03 | MF-01 No braking | Parking, about 5 km/h, people nearby | Low-speed contact with a person or object |
| HE-04 | MF-02 Too little braking | Rural road, 90 km/h, approaching a junction | Vehicle enters the junction, side collision |
| HE-05 | MF-03 Unrequested full braking | Motorway, 130 km/h, vehicle following closely | Struck from behind |
| HE-06 | MF-03 Unrequested full braking | Rural bend, 70 km/h, snow-covered road | Loss of stability, vehicle leaves its lane |
| HE-07 | MF-04 Too much braking | City, 50 km/h, vehicle following | Struck from behind at lower speed |
| HE-08 | MF-05 Late braking | City, 50 km/h, vehicle ahead brakes hard | Rear-end collision |
| HE-09 | MF-06 Braking continues after release | Motorway, 130 km/h, after light braking in traffic | Unexpected slowing, struck from behind |

## 4. Risk assessment

Ratings are engineering judgement based on the stated assumptions; no accident or
traffic statistics were used.

| ID | S | Reason | E | Reason | C | Reason | ASIL |
|---|---|---|---|---|---|---|---|
| HE-01 | S3 | Unprotected pedestrian hit at close to 50 km/h because the vehicle does not slow down; fatal injuries are realistic | E3 | City driving is frequent, but a pedestrian crossing directly ahead is only a modest share of driving time | C3 | About 2 s to react at 30 m; an average driver is surprised and unlikely to think of the parking brake or steer away safely in time | **C** |
| HE-02 | S3 | Collision with slow or stopped traffic at up to 130 km/h; fatal injuries are realistic in both vehicles | E3 | Motorway driving is frequent, but approaching the end of a traffic jam is only a modest share of driving time; estimate, no traffic data used | C3 | The driver must first notice the failure while covering about 36 m every second, and adjacent lanes may be blocked | **C** |
| HE-03 | S2 | A typical contact at 5 km/h causes minor injuries, but a small child or a person trapped against an object could be severely injured | E4 | Rated by frequency: parking manoeuvres happen on almost every drive | C2 | At about 1.4 m/s most drivers can steer away or use the parking brake, and most people can step aside; very short distances leave less time | **B** |
| HE-04 | S3 | Side collision at a rural junction, where the car door gives little protection; fatal injuries are realistic | E3 | Approaching a junction on a rural road is a regular but modest share of driving time | C3 | Assumes half the braking is lost and pressing harder does not help: braking distance doubles from about 39 m to 78 m (8 and 4 m/s², dry road), so many drivers could not stop in time | **C** |
| HE-05 | S3 | Struck from behind at motorway speed; the first impact may be survivable, but a spin, barrier impact or further collisions make fatal injuries realistic | E4 | Having a vehicle close behind is normal on busy motorways and can last a long time | C3 | The driver is not pressing the pedal and cannot release it; avoiding the crash depends mostly on the following driver, who is close and does not expect full braking | **D** |
| HE-06 | S3 | Vehicle may slide into oncoming traffic or a roadside obstacle; fatal injuries are realistic | E2 | Snow-covered roads are rare over a year for a typical driver in Germany; E3 could apply in snowy regions | C3 | Very little grip; most ordinary drivers could not recover the slide. ESC is outside the item and not credited | **B** |
| HE-07 | S1 | Rear-end collision with a small speed difference; light to moderate injuries expected | E4 | Being followed by another vehicle is common in city traffic | C2 | City speeds give most following drivers time to react | **A** |
| HE-08 | S2 | Rear-end collision at reduced speed; severe injuries possible, survival probable | E3 | A vehicle ahead braking hard is a regular but modest share of city driving | C3 | Assumes a 0.5 s delay (about 7 m at 50 km/h); the driver cannot make up the lost time | **B** |
| HE-09 | S3 | The vehicle may slow almost to a stop on the motorway and be struck at high speed; fatal injuries are realistic | E3 | Light braking in motorway traffic is a regular but modest share of driving time | C2 | Assumes light braking only: the vehicle slows gently, so most following drivers can brake or change lanes | **B** |

### Questions to think about

| ID | Question |
|---|---|
| HE-01 | Should exposure cover all city driving, or only moments with a pedestrian ahead? How much time does the driver have to react? |
| HE-02 | How often do you approach stopped traffic on a motorway? Could the driver steer around it? |
| HE-03 | Compare it with HE-01: same fault, different speed. Which ratings change? |
| HE-04 | The driver still has some braking. Does pressing harder help? |
| HE-05 | Who has to control this event: your driver, or the driver behind? |
| HE-06 | How often do people drive on snow-covered roads? Can an average driver catch a skid? |
| HE-07 | How does a city rear-end collision differ from HE-05 in severity? |
| HE-08 | How long would the delay have to be before it matters? What delay will you assume? |
| HE-09 | The braking is light. Is it as hard to control as the full braking in HE-05? |

## 5. Safety goals

Each goal states what the vehicle must avoid, without prescribing a technical
solution, and takes the highest ASIL of the hazardous events it covers.

| ID | Safety goal | Covers | ASIL | Safe state |
|---|---|---|---|---|
| SG-01 | The vehicle shall not lose or significantly delay the braking requested by the driver | HE-01, HE-02, HE-03, HE-04, HE-08 | **C** | SS-01 |
| SG-02 | The vehicle shall not brake without a request, or brake significantly more than the driver requested | HE-05, HE-06, HE-07 | **D** | SS-01 |
| SG-03 | The vehicle shall not continue braking after the driver has released the pedal | HE-09 | **B** | SS-01 |

"Significantly" will be replaced by measurable limits in the safety concept.

**Conflict between goals:** if the driver's request is unknown, releasing the
brakes could violate SG-01 and applying them could violate SG-02. Neither
"always brake" nor "always release" is therefore a safe state on its own.

### Safe state SS-01

Electronic braking is switched off and its pressure released, the driver can
brake through the hydraulic fallback, and the driver is warned.

- **SG-01:** the driver can still brake, with higher pedal force and less
  deceleration.
- **SG-02 and SG-03:** the system can no longer create or hold brake pressure by
  itself.

SS-01 relies on assumption A-04 (the fallback does not depend on the pedal
sensors) and on open point OP-03 (how much deceleration the fallback provides).
The fallback is used here as part of the protection; it was not credited in the
S/E/C ratings.

If only one sensor fails, degraded operation with the healthy sensor may be
possible before entering SS-01. This will be decided in the safety concept.

## 6. Review record

| Date | Reviewer | Result |
|---|---|---|
| | | Not yet reviewed |
