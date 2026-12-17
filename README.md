# Warden Core Systems

**Zero-GC, Burst-Compiled Spatial Hashing & Rate-Limiting Tools for Unity**

Warden Core Systems builds high-performance, allocation-free C# tools engineered for Unity DOTS/ECS, authoritative multiplayer servers, anti-cheat validation, and massive AI crowd simulations.

---

## Core Features (`WardenTabula64Fast`)
- **Zero Garbage Collection:** Built entirely on `NativeArray` and `Unity.Burst` for predictable frame times.
- **8x8x8 Spatial Zobrist Hashing:** Fast deterministic spatial bucket lookups with 8D neighbor bleed support.
- **Dynamic Hysteresis & Budget Rate-Limiting:** Built-in presets for FPS Anti-Cheat, MMO Ability Guards, Swarm Throttling, and Zombie Crowd AI.
- **64-Bit Coordinate Masking:** Instant bitmask validation and dynamic key decay under high load.

---

## Quick Start
1. Import the **Warden Core** package into your Unity project (`Unity 2022.3 LTS` or newer recommended).
2. Ensure **Burst** (`com.unity.burst`) and **Collections** (`com.unity.collections`) are installed via the Unity Package Manager.
3. Initialize the engine using `Allocator.Persistent` and call `.Dispose()` on cleanup.

---

## Support & Bug Reports
Need integration help or found an issue?
- **GitHub Issues:** Open a ticket in the [Issues](https://github.com) tab above.
- **Direct Email:** `[a.beddows@gmail.com]`


<!--
**WardenCoreSystems/WardenCoreSystems** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

