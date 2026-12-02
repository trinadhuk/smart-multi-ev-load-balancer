# Multi-EV Dynamic Load Balancing PoC (When a 2nd Car Plugs In)

A lightweight, zero-dependency Python proof-of-concept extending a single smart EV charger to a **dual-EV site (`2 × 32 A` chargers behind a shared `40 A` breaker)**. Demonstrates real-time local **Dynamic Load Balancing (DLB)**, **ISO 15118 Plug & Charge** priority allocation, **IEC 61851 `6 A` minimum pilot current handling**, and **Cloud VPP curtailment coordination**.

---

## Architecture

```mermaid
flowchart TB
    CLOUD["Cloud VPP / Flexibility Platform<br/>(MQTT QoS 1 / OpenADR 3.0)<br/>Site Cap: 40 A -> 20 A -> 10 A"]
    EDGE["Local Edge Load Balancer<br/>(multi_ev_balancer.py)<br/>40 A Breaker Guard | Priority Allocator | 6 A IEC Floor"]

    EV1["Charger 1 (EVSE-1)<br/>EV-FamilySUV (68% SoC)<br/>OCPP 2.0.1 / ISO 15118"]
    EV2["Charger 2 (EVSE-2)<br/>EV-Commuter (18% SoC, Urgent)<br/>OCPP 2.0.1 / ISO 15118"]
    CT["Site CT Clamp / Breaker<br/>Hard Limit: 40.0 A"]

    CLOUD <-->|"Site Curtailment & Telemetry"| EDGE
    EDGE <-->|"SetChargingProfile (A)"| EV1
    EDGE <-->|"SetChargingProfile (A)"| EV2
    CT -->|"Real-Time Site Current"| EDGE
```

---

## Why This Edge Use Case Matters

When two `32 A` (`7.4 kW`) EV chargers share a `40 A` (`9.2 kW`) residential or workplace feeder, plugging in a second car simultaneously draws **`64 A`** — instantly tripping the circuit breaker unless an **Edge Load Balancer** reacts locally in milliseconds:

1. **Instant Breaker Protection (`40 A` Cap):** Local edge control overrides any cloud setpoint so combined current never exceeds `40.0 A`.
2. **Urgency-Weighted Sharing (Not Naive 50/50):** Using vehicle SoC and departure priority (as provided by **ISO 15118**), urgent low-battery **Car 2 (`18%` SoC)** receives **`26.0 A`** while **Car 1 (`68%` SoC)** drops smoothly to **`14.0 A`**.
3. **IEC 61851 `6 A` Minimum Pilot Floor:** EVs cannot safely charge below `6 A` (`0 < I < 6 A` causes charger faults or rapid relay wear). When a severe grid failsafe lowers site capacity to **`10 A` (`< 2 × 6 A`)**, the Edge Balancer gracefully pauses lower-priority Car 1 (`SUSPENDED_EVSE`, `0 A`) so urgent Car 2 keeps charging cleanly at `10.0 A`.
4. **Automatic Capacity Reclaim:** The moment Car 1 unplugs (`TransactionEvent: Ended`), Car 2 automatically ramps back to full **`32.0 A`**.

---

## Verified Test Results

![Multi-EV Dynamic Load Balancing Chart](results/load_balance_chart.svg)

> **Interactive Browser Demo:** Open [`dashboard.html`](dashboard.html) in any browser to step through the 10-event timeline or interactively drag the Cloud VPP Site Cap slider (`0–40 A`) and plug/unplug Car 1 & Car 2 live.

Raw step-by-step measurements are saved in [`results/load_balance_events.csv`](results/load_balance_events.csv) and [`results/test_summary.md`](results/test_summary.md).

| Metric / Safety Test | Unmanaged Dual Chargers | Edge Dynamic Load Balancer | Status |
| :--- | :---: | :---: | :---: |
| **Peak Site Current (Breaker Limit: 40.0 A)** | 64.0 A (OVERLOAD!) | **40.0 A** | **PASS** |
| **Circuit Breaker Trips (> 40.0 A)** | 7 events | **0 events** | **PASS** |
| **IEC 61851 6 A Minimum Violations (`0 < I < 6 A`)** | N/A | **0 violations** | **PASS** |
| **Priority Allocation (Urgent Car 2 vs Car 1)** | None (overload trip) | **Car 2: 26.0 A / Car 1: 14.0 A** | **PASS** |
| **Graceful Pause Below 12 A (`2 × 6 A` floor)** | Fault / rapid cycling | **Car 1 paused (`SUSPENDED_EVSE`), Car 2 @ 10.0 A** | **PASS** |
| **Auto Ramp-Up When Car 1 Unplugs** | Manual reset needed | **Car 2 ramped smoothly to 32.0 A** | **PASS** |

---

## Quick Start

### Standalone Simulation (Zero Dependencies)
```bash
python multi_ev_balancer.py
```

### Optional: Stream Live Events to Public MQTT Broker
```bash
pip install -r requirements.txt
python multi_ev_balancer.py --mqtt
```
Publishes each balancing event to `centrica/poc/site01/multi_ev/telemetry` on `test.mosquitto.org:1883` (QoS 1).

---

## Production Hardening & Next Steps

- **OCPP 2.0.1 Composite Charging Profiles:** Replace simulated allocations with OCPP `SetChargingProfile` (`TxProfile` + `ChargingStationMaxProfile`) and `TransactionEvent` hooks.
- **Anti-Flapping / Hysteresis Timers:** Add a minimum pause/resume hold timer (e.g., 5–10 minutes) before cycling a paused EV back on to protect vehicle onboard contactors.
- **3-Phase Load Balancing:** Extend current allocation across `L1 / L2 / L3` phases for UK commercial depots and apartment blocks.
- **Offline Failsafe:** If a charger loses local communication with the Edge Load Balancer (Modbus/OCPP heartbeat loss), enforce a safe local default limit (`6 A` or `0 A`).
