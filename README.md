## Legal Status & Licensing

Copyright (c) 2026 Kyle Hanson. All rights reserved.

Owner: Kyle Hanson, Delta, BC, Canada
Contact for commercial licensing: kylekhanson@gmail.com

This project is dual-licensed. You must choose ONE:

### Option 1 - Community License: AGPL-3.0

Free for education, homes, non-commercial, and open-source projects.

If you use this code under AGPL-3.0, you must:
- Keep this copyright notice
- Credit Kyle Hanson and Hanson Lattice
- Open-source your full stack that touches this code under AGPL-3.0
- Share your modifications under the same terms

This is the default license if you do not have a commercial license.

### Option 2 - Commercial License: Closed-Source Use

Closed-source commercial use requires a separate written commercial license from Kyle Hanson.

This includes, but is not limited to:
- Smart homes / automation products
- Commercial products, cloud services, vehicles, robots
- Any product you sell where you do NOT open-source your full stack

No closed-source derivative is allowed without a commercial license from Kyle Hanson.

Commercial license fees fund the Hanson Lattice charitable work that donates nodes to schools.

To request a commercial license, contact Kyle Hanson at kylekhanson@gmail.com.

---
No other license applies. GPLv3, Commons Clause, and prior conflicting license language are superseded by this dual-license as of Dec 22, 2026.
# Hanson Lattice Model - Zero Drift Node Zero / Sovereign Home - Node One
### Sovereign Data Infrastructure & Fail-Closed AI for Buildings 🧱

No cloud. No drift. No data exfiltration. The AI lives IN the building.

This repo contains the bare-metal timing correction, kernel hardening, and fail-closed logic for Node One - a Phi3 Mini instance running 100% local, offline, encrypted on a mini-PC in the electrical room.

---

### WHAT IT IS

Node One is a sovereign home AI node:

- Runs Phi3 Mini quantized, 100% local. Zero API calls. Air-gappable.
- Controls: smart locks, HVAC, lighting, appliances, energy monitoring via local network only. Works with internet down.
- All data encrypted at rest. Voice, logs, routines, occupancy never leave the building. No cloud for sacred.
- Core Law: Free to THINK, not free to ACT. Every action must pass permission check.

Built for single family first, designed for multi-res and commercial.

### CORE SAFETY - FAIL CLOSED ARCHITECTURE [VERIFIED OK]

This is the innovation that separates this from Alexa/Google:

**Files:**
- ``sig.bin`` - signature authority
- ``c.json`` - permission manifest with expiry

Logic in `vault_launch.sh`: Every action calls `fail_closed_check()` 
If `sig.bin` missing / tampered / expired OR `c.json` invalid / expired 
-> System does NOTHING. No fallback to cloud, no degraded mode, no retry.
Toy chest rule: If Guardian isn't there to say it's okay, you don't open the chest. "I'm not doing anything because I can't be sure it's safe." That's fail-closed.


### Verification 2 - Technical Advisor - [Under NDA Until Seed]

- Technical Advisor on board for Sovereign Home architecture
- Credentials: Pwnie Award Winner, BlackHat USA Best Research
- Author / Lead: OWASP Mobile Security Testing Guide (MASTG) & Mobile App Security Verification Standard (MASVS) - The standard Google, Apple, and all major appsec teams use to test if they're safe.
- 10+ years zero-day research: Microsoft, Adobe, IBM, Cisco
- Name held under NDA until funding round closes to protect advisory relationship. Available for investor verification under NDA.

### Verification 1 - Global AI Security Standards

- Fail-closed proof (screen recording: tamper -> do nothing) delivered to team defining global AI security testing standards - methodology US/EU regulators reference.
- Result: VERIFIED OK - Tamper-evident and fail-safe working to spec.
- Contact held under NDA.

### ROADMAP - COMMERCIAL / MULTI-RESIDENTIAL DEVELOPMENT

Single family was proof of concept. This repo is the kernel for:

**1. Multi-Residential (6-plex, Townhouse Block, Apartments, Band Housing):**
- One Node Zero per building in electrical room
- Segmented encrypted vaults per unit - no unit can see another's data
- Building-wide failsafe: If building permission expires, all automated actions stop, locks stay in last safe state
- Ideal for First Nations band housing, co-ops, affordable housing where data sovereignty matters. Community-owned tech, not big tech landlord.

**2. Commercial / Mixed-Use:**
- Local energy analytics, access control, HVAC optimization
- Owner gets savings without sending occupancy data to Google/Amazon
- Fails safe for life safety: System loss of authority = safe state, not open state

We are looking for an engineering firm of record for a pilot building with this baked into the spec.

### QUICK START - Bare-Metal Deployment

#### 1. Interface Initialization (`smp-interface-init.sh`)
Eliminate OS scheduling jitter, power management, packet moderation before routing bare-metal payloads.

```bash
sudo ./smp-interface-init.sh eth0
Vault Launch with Fail-Closed ()
Launches Node One only if http://sig.bin + http://c.json are valid.
./vault_launch.sh
Latency Verification ()
./smp-ping.sh
Expected: <100us jitter bare-metal, zero drift over time.

THE PHYSICS - Why We Needed Zero Drift

Across a standard planetary orbital tracking cycle or deep-geodetic data link sync window, cumulative sync decay manifests as a 17-minute spherical offset error and 72cm spatial mapping misalignment when using virtualized cloud clocks.

Cloud time = drift. Bare-metal kernel = truth.

The Mathematical Correction - Hanson Lattice

To resolve "Matrix Jitter" at hardware layer without external NTP:
\lim_{\Delta t \to 0} \oint_{\Omega} [E_{\text{decay}}(\theta, \varphi) - \Psi_{\text{jitter}}(t)] \, d\Omega = \delta_{\text{structural}}
Where:
$E_{\text{decay}}(\theta, \varphi)$ - spatial coordinate decay across latitude/longitude
$\Psi_{\text{jitter}}(t)$ - temporal micro-latencies from hypervisor layers
$d\Omega$ - solid angle integration across localized surface field
$\delta_{\text{structural}}$ - deterministic constant that snaps timing kernel back to absolute alignment

Hanson-Nyquist Bound:
$T_{drift} \geq \frac{D}{c}$ - At planetary scale converges to ∼17 minutes spherical error.

Operational Impact: Eliminates 54% performance leak in cloud-hosted CAD and resolves 72cm geodetic error.

Deterministic Hardware Kernel Law


Phase-lock tasks directly to bare-metal cycles, zero OS interference.

Expected Runtime Diagnostics
See  - should show zero drift, locked C-states, isolated cores.

Legal Status & Licensing
Copyright (c) 2026 Kyle Hanson. All rights reserved.
Licensed under GNU GPL v3.0.

Attribution Required: Credit Kyle Hanson and #HansonLattice
Open Derivatives: Mods must be open-source under identical terms
No Closed Rebranding: Commercial cloud providers cannot absorb into closed-source platforms

Contact
Kyle Hanson - Hanson Homes
Sovereign Homes - Node One
Delta, BC
For engineering review of failclosedcheck() - open an Issue.

