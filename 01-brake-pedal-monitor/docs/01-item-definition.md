# Item Definition: Driver Brake Request

| | |
|---|---|
| **Document ID** | BPM-ITEM-001 |
| **Status** | Draft, not reviewed |
| **Reference** | ISO 26262:2018, Part 3 (concept phase) |

> **Self-study project, not a certified safety case.** The system is fictional.
> All values are assumptions chosen for this exercise and do not come from any
> employer, customer or production vehicle.

## 1. Purpose of the item

The item detects how far the driver presses the brake pedal and turns this into
a deceleration of the vehicle.

It is a **brake-by-wire** system. In normal operation there is no direct
hydraulic connection between the pedal and the wheels, so the vehicle brakes
only if the pedal is measured and processed correctly. This is why the pedal
signal is safety-relevant.

## 2. Vehicle and use

| Topic | Assumption |
|---|---|
| Vehicle | Passenger car with a human driver |
| Maximum speed | 180 km/h |
| Roads | Urban, rural and motorway |
| Conditions | Day and night; dry, wet and snow-covered roads |
| Users | Licensed drivers with no special training |

## 3. Functions

| ID | Function |
|---|---|
| F-01 | Measure the brake pedal travel |
| F-02 | Calculate the driver's brake request from the pedal travel |
| F-03 | Build up brake pressure to match the request |
| F-04 | Release brake pressure when the driver releases the pedal |

## 4. Boundary and interfaces

```mermaid
flowchart LR
    D([Driver]) --> P[Brake pedal]
    subgraph ITEM[Item]
        P --> A[Travel sensor A]
        P --> B[Travel sensor B]
        A --> E[Brake ECU]
        B --> E
        E --> H[Pressure actuator]
    end
    PWR[Power supply] --> E
    H --> W[Wheel brakes]
    E <--> C[Vehicle CAN]
```

| Interface | Direction | Content |
|---|---|---|
| Driver | In | Pedal travel |
| Power supply | In | 12 V nominal |
| Wheel brakes | Out | Brake pressure |
| Vehicle CAN | In | Vehicle speed |
| Vehicle CAN | Out | Brake request, system status, driver warning |

**Outside the item:** wheel brakes, tyres, brake lamps, ABS/ESC functions,
automatic emergency braking, regenerative braking and the parking brake.
Their possible influence is recorded under the open points.

## 5. Preliminary architecture

- Sensors A and B measure the same pedal travel independently.
- Their output characteristics differ, so a fault affecting both in the same way
  is easier to notice.
- The brake ECU reads both sensors every 10 ms.
- If electronic braking is unavailable, a hydraulic fallback lets the driver
  brake by muscle force, with higher pedal force and less deceleration.

The software in this project will implement the **pedal signal monitoring**
inside the brake ECU. The item is wider than this software because hazards have
to be judged at vehicle level.

## 6. Known ways the function can fail

| ID | Malfunctioning behaviour | Example cause |
|---|---|---|
| MF-01 | No braking when requested | Pedal signal lost or stuck at zero |
| MF-02 | Less braking than requested | Sensor offset or wrong scaling |
| MF-03 | Braking without a request | Signal wrongly shows a pressed pedal |
| MF-04 | More braking than requested | Sensor offset or wrong scaling |
| MF-05 | Braking starts too late | Processing delay |
| MF-06 | Braking continues after pedal release | Signal stuck at its last value |

## 7. Assumptions

| ID | Assumption |
|---|---|
| A-01 | The wheel brakes work correctly when pressure is applied |
| A-02 | The driver is able to operate the pedal |
| A-03 | The vehicle speed received over CAN is correct |
| A-04 | The hydraulic fallback does not depend on the pedal sensors |

## 8. Open points

| ID | Question | Status |
|---|---|---|
| OP-01 | Which legal braking requirements apply, for example UN Regulation No. 13-H? | Open |
| OP-02 | How would automatic emergency braking or regenerative braking affect the hazards? | Open |
| OP-03 | How much deceleration can the hydraulic fallback provide? | Open |
| OP-04 | Do both sensors share a power supply? This matters for common-cause failures. | Open |
