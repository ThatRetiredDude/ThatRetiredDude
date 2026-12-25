> **"2027 prediction: Legacy bug bounty platforms embrace end-to-end automation — or they're gone by 2028. Standardize reports. Lift the caps. Let them flow."** — @ThatRetiredDude

> *"If you dislike change, you're going to dislike irrelevance even more."* — Gen. Eric Shinseki

---

## Doctrine: Maneuver Warfare in Cyber Defense

Most of modern vulnerability management is still fighting **attrition warfare** with industrial-age bureaucracy—manual triage queues, arbitrary submission caps, and 90-day disclosure clocks.

*MCDP 1 (Warfighting)* teaches a different reality:

### 1. The Nature vs. The Character of Conflict
The **nature of war** never changes. It is a clash of opposing wills defined by friction, uncertainty, fluidity, and disorder. What changes—violently and continuously—is the **character of war**: the environment, the technology, and the speed of engagement.

Autonomous agents haven't changed the *nature* of offensive and defensive security; they have shattered its *character*. Defending an automated battlespace with human-paced ticket queues is static trench defense against mechanized maneuver.

### 2. Tempo & The OODA Loop
In maneuver warfare, **speed is a weapon** and **time is a critical vulnerability**. Victory belongs to the side that generates superior **tempo**—cycling through *Observe, Orient, Decide, Act* faster than the adversary can react.

When you operate inside an opponent's decision cycle, they don't just fall behind; their situational awareness collapses. Legacy bug bounty programs deliberately throttle friendly tempo—capping researchers, debating CVSS semantics for weeks, and bottlenecking intake through human gatekeepers—while adversaries automate reconnaissance and exploitation at machine speed.

### 3. The 80% Patch Now > The 100% Patch in Q3
*MCDP 1* is explicit: waiting for 100% certainty on a fluid battlefield guarantees you act too late.

> *"A good plan violently executed now is better than a perfect plan executed next week."* — Gen. George S. Patton (cited in *MCDP 1*)

In software defense, momentum is survival. Shipping an **80% mitigation in minutes**—closing the exploitable surface, deploying the guardrail, and iterating forward—beats spending three months in committee crafting an architecturally pristine patch while the vulnerability sits exposed in production.

### 4. Willful Blindness Is Not a Defense
Lack of resources is a constraint; having the capital, compute, and capability to audit your own code and failing to do so is **gross negligence**. Choosing not to run continuous discovery against code you ship—or throttling external researchers so your risk ledger stays artificially clean—does not buy plausible deniability. It is **deliberate ignorance**, **willful blindness**, and **reckless disregard** for a baseline **duty of care**: **culpable negligence** that hands adversaries first look at exposures you had every means to find yourself.

If machine-speed vulnerability discovery makes legacy security teams uncomfortable, imagine how they'll feel when they're irrelevant. **Standardize the telemetry. Lift the caps. Automate triage-to-patch. Let them flow.**

---

## Public Builds

* **[Δt (`delta-t`)](https://github.com/ThatRetiredDude/delta-t)** — Defender vs. Attacker Time Margin (`Δt = τ_A − τ_D`): automated `CARVER-V` target-centric vulnerability triage, standalone `MT` (Mitigation Tempo) CVSS overlay, and CISA SSVC scoring in zero-dependency Python.

<p align="center">
  <a href="https://github.com/ThatRetiredDude/delta-t">
    <img src="https://raw.githubusercontent.com/ThatRetiredDude/delta-t/main/assets/delta-t-demo.png" alt="Δt (delta-t) live terminal readout" width="860">
  </a>
</p>

* **[TokenStation5](https://github.com/ThatRetiredDude/TokenStation5)** — Turns a PlayStation 5 into a Tailscale-connected AI endpoint, powered by `ts5`: a from-scratch C++/Vulkan inference engine built specifically for the PS5's RDNA 2 GPU (not `llama.cpp`).
* **[BlueClues](https://github.com/ThatRetiredDude/BlueClues)** — Bluetooth pattern-of-life analysis and counter-surveillance for iPhone.
* **[ps5-relapse-selfhost](https://github.com/ThatRetiredDude/ps5-relapse-selfhost)** — Home-server DNS + Nginx packaging for self-hosting the PS5 Relapse environment cleanly without vendoring exploit code or payloads.

---

## Below the Surface

Not everything lives in public repos—additional patent-pending technology is currently in active development and not yet ready for public release.
