# Multi-EV Dynamic Load Balancing — Verification Summary

| Metric / Safety Test | Unmanaged Dual Chargers | Edge Dynamic Load Balancer | Status |
| :--- | :---: | :---: | :---: |
| **Peak Site Current (Breaker Limit: 40.0 A)** | 64.0 A (OVERLOAD!) | **40.0 A** | **PASS** |
| **Circuit Breaker Trips (> 40.0 A)** | 7 events | **0 events** | **PASS** |
| **IEC 61851 6 A Minimum Violations (`0 < I < 6 A`)** | N/A | **0 violations** | **PASS** |
| **Priority Allocation (Urgent Car 2 vs Car 1)** | None (50/50 trip) | **Car 2: 26.0 A / Car 1: 14.0 A** | **PASS** |
| **Graceful Pause Below 12 A (`2 x 6 A` floor)** | Fault / rapid cycling | **Car 1 paused (`SUSPENDED_EVSE`), Car 2 @ 10.0 A** | **PASS** |
| **Auto Ramp-Up When Car 1 Unplugs** | Manual reset needed | **Car 2 ramped smoothly to 32.0 A** | **PASS** |
