# Turn-Gated Smoke Alarm That Tests Spoken Hush Claims Against Sensor Trajectories

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Environment Monitoring](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=environment-monitoring)

---

### Why We Invented This Technology
Home smoke alarms are the most widely installed environmental monitor on Earth, yet hundreds of millions of households are trained to silence them: they shriek at toast, searing and shower steam, and they signal a low battery with a single hard-to-locate chirp, usually at night. People respond by fanning them with a towel, pulling the battery or taking the unit down and not putting it back. Fire-safety statistics (recalled, not checked for this run) have long attributed roughly three in five home fire deaths to homes with no alarm or a non-working one, with nuisance alarms a leading reason for disabling. If nothing changes, a daily 30-120 second annoyance keeps turning into dead detectors and preventable deaths, hitting hardest in small kitchens, rentals and low-income housing where the alarm sits closest to the stove.

### The Innovation
## Abstract
This smoke alarm inverts two assumptions: that nuisance alarms are cured by lower sensitivity, and that hush is a blind timer. It warns earlier but quietly, asking aloud "Smoke, kitchen. What is it?", then listens for a few seconds. The spoken reply ("toast", "shower") is parsed into a cause class, and each class sets a falsifiable sensor envelope (humidity, CO, heat rate, decay shape). Hush lasts only while measurements agree with the claim; contradiction escalates. The microphone is hardware-gated to the device's own utterances, so it cannot eavesdrop and replies are implicitly addressed. Low-battery chirps become a spoken turn with an on-request broadband locator sound.

## Background & Prior Work
Existing alarms use button hush, a fixed 8–10 minute desensitisation, and multi-criteria sensing. Kidde's "Smart Hush" uses a CO threshold ([US20080211678A1](https://patents.google.com/patent/US20080211678A1/en)). Google/Nest filings describe spoken pre-alarms and humidity-adjusted thresholds ([EP3055846B1](https://patents.google.com/patent/EP3055846B1/en), [US20170132906A1](https://patents.google.com/patent/US20170132906A1/en)). Voice silencing is published: [US 9,697,700](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9697700) uses a wake phrase and filters out the siren. [US20150348400A1](https://patents.google.com/patent/US20150348400A1/en) treats a hush press as a nuisance label for learning. Low-battery finders use proximity triggers or chirp origination ([US9082275B2](https://patents.google.com/patent/US9082275), [US6121874](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6121874)).

In all of these, the occupant's input is a contentless "be quiet" command. None found uses the stated cause as a hypothesis that selects different verification physics. None found powers the microphone only inside windows opened by the alarm's own speech.

## Competitive Landscape & Strategic Edge
Kidde, First Alert (Resideo), Google Nest, X-Sense, Bosch and Siemens compete on sensing sophistication (dual-wavelength optics, CO fusion) or on app connectivity. The blind spot is that toast smoke and smouldering fire are both pyrolysis aerosols, so no sensor can fully separate them. The missing information is in the occupant's head. Connected products extract it through phones, which need radios, accounts and pairing. This design extracts it with a single spoken word and then audits that word against physics. It needs no network, no wake word and no always-on listening, which lowers cost, attack surface and privacy objections. That suits rental housing and low-income markets, where disabled alarms are concentrated.

## Core Concept
**Hardware (all existing parts).**
- Photoelectric forward-scatter chamber (~880 nm; optional 470 nm second emitter).
- RH/temperature sensor, thermistor, optional electrochemical CO cell.
- 85 dBA piezo horn and a small dynamic speaker (~0.5–8 kHz).
- MEMS microphone and a sub-milliwatt keyword/intent processor or Cortex-M4-class MCU.
- Ambient-light photodiode and a sealed lithium primary cell.
- No radio is required.

**Turn gate.** The microphone bias rail and ADC clock are fed by a hardware monostable. Only the trailing edge of the speaker or horn enable signal can trigger it. The window is W = 6 s after a spoken prompt, or the 1.5 s silent interval of the T3 temporal pattern during full alarm. No firmware path powers the microphone otherwise. Audio is processed in RAM and discarded. This has two consequences:
- The device cannot listen unless it has just spoken, so privacy is enforced by the circuit.
- In a multi-alarm home only the unit that spoke is listening, so any reply is addressed to it without a wake word, naming or pairing.

**Earlier but gentler.** Let S be calibrated obscuration, smoothed as S̄ₖ = S̄ₖ₋₁ + α(Sₖ − S̄ₖ₋₁), with α = 0.05 at 1 Hz (τ ≈ 20 s). Three levels are defined:
- S_alarm is the unit's listed alarm threshold.
- S_pre = 0.4–0.6 × S_alarm.
- S_cap is the hush ceiling the applicable standard allows (understood to be 4 %/ft under UL 217; verify against the current edition).

The ASK state is entered when S̄ ≥ S_pre for 10 s, or when the projected time to alarm t* = (S_alarm − S̄)/(dS̄/dt) falls below 60 s.

**State machine.**
1. **ASK.** The unit speaks at about 60–65 dBA: "Smoke, [room]. What is it?" It then opens the 6 s window. It repeats up to twice at 15 s intervals, 6 dB louder each time. If S̄ reaches S_alarm with no accepted claim, it enters ALARM (standard T3 horn) and keeps listening in the pattern gaps.
2. **PARSE.** An on-device intent classifier maps the reply to a class c. It uses about 20–40 phrases per language and is trained with negation examples such as "not a fire".
   - Classes: COOK (toast, frying, oven), STEAM (shower, kettle), DUST/SPRAY (hairspray, sanding), ORNAMENT (candle, fireplace), FIRE/HELP, NONE.
   - Benign classes need confidence ≥ 0.8. FIRE needs only ≥ 0.5. Ambiguity resolves to NONE, which escalates.
3. **TEST.** A hold is granted only while the envelope E_c holds, evaluated at 1 Hz.
   - *Global predicates, all classes:* S̄ < S_cap; ceiling dT/dt < 4 °C/min (about half the 8.3 °C/min conventional rate-of-rise heat setting); T < 50 °C; if CO is fitted, CO < 30 ppm and ΔCO < 10 ppm since episode start.
   - *STEAM:* requires ΔRH ≥ +10 % RH or dew-point rise ≥ 3 °C in the 3 minutes before trigger, or RH ≥ 75 %. It also requires ΔCO < 3 ppm. Optionally the blue/IR scatter ratio must sit below the unit's calibrated smoke value, since large droplets scatter less wavelength-selectively. If verified, the hold is 10 minutes without challenge.
   - *DUST/SPRAY:* S̄ must peak within 30 s and fall below 0.7 × S_peak within 3 minutes (impulsive source), with CO and temperature flat.
   - *COOK and ORNAMENT:* no shape constraint, because legitimate cooking can keep emitting. Instead a vigilance protocol applies, borrowed from railway dead-man controls. The unit re-challenges ("Still smoky. Still cooking?") at 60, 120, 240, 240… s while S̄ > S_pre. Two missed replies escalate to ALARM. This targets the cook who leaves or falls asleep, which a blind timer cannot detect.
   - *Contradiction:* if a class-specific predicate fails, the unit says "That does not read as steam" and re-asks once. If a global predicate fails, it sounds the full alarm with "This is not cooking. Fire. Leave now." Voice hush then locks out for 5 minutes.
4. **CLEAR.** S̄ < 0.7 × S_pre for 60 s returns the unit silently to monitoring.

All numeric thresholds are design-starting estimates to be tuned in standard fire-room tests.

**Safety invariant.** Every hold is bounded by S_cap and the global predicates. A wrong, habitual or television-spoofed claim therefore gives no less protection than today's button hush. ASK begins below S_alarm, so the dialogue uses time in which a conventional alarm is still silent.

**Trouble as a turn, not a chirp.**
- Battery voltage is sampled daily under a 100 ms load pulse and temperature-compensated. This avoids night-time cold sag crossing the threshold at 3 a.m.
- LOW is latched at a projected reserve of about 30 days (estimate).
- Announcements occur only when the photodiode reports a lit room: "[Room] alarm. Battery low. Say 'where' or 'later'."
- "Where" triggers 10 s of 100 ms broadband noise bursts (0.5–8 kHz, 4 Hz, ~65 dBA) with LED strobe.
- "Later" defers 8 h. No reply retries with back-off from 1 h to 4 h.
- The standard once-a-minute trouble signal remains only as a final-week backstop.

**Energy (estimate).** An episode of three 2 s utterances at 0.3 W plus about 18 s of listening at 5 mW costs about 2 J. A CR123A-class cell stores about 16 kJ. A 10 µA baseline uses about 9.5 kJ in ten years. The margin covers on the order of a thousand dialogues.

## Physics & Logical Feasibility
Each predicate rests on established behaviour:
- Water-droplet events raise humidity and dew point, and add no CO.
- Flaming fires drive ceiling temperature rates beyond cooking levels.
- Aerosol from a removed impulsive source decays rather than grows.
- Broadband sound is far easier to localise than a brief ~3 kHz tone. It offers interaural time cues below ~1.5 kHz and level cues above ~3 kHz, whereas a narrowband chirp sits where both are weak and room reflections dominate.

Listening inside the T3 gap is plausible. With domestic reverberation times of roughly 0.4–0.6 s, horn sound decays about 60 dB in half a second, leaving about 1 s for a one-word reply. This is an estimate and needs measurement.

Critical assumptions are that keyword recognition stays adequate at 2–5 m in domestic noise, and that an occupant who is asleep, absent or impaired produces no accepted reply. In that case the unit behaves as a conventional alarm.

## Implementation Readiness & Key Constraints
**Roadmap (estimates).**
- *Months 0–6:* breadboard on an existing multi-criteria alarm platform. Collect multilingual reply phrases, including speech recorded under horn noise.
- *Months 6–12:* tune envelopes in fire-room tests against the standard smouldering, flaming and cooking-nuisance scenarios. Run a red-team spoofing study.
- *Months 12–24:* certification engagement and field pilot.
- *Cost:* about US$3–6 million in total, within the US$10 million ceiling.

**Constraints.**
- Standards bodies must accept voice-initiated silencing and a spoken trouble signal that precedes the mandated chirp.
- The classifier needs accent and child-speech coverage.
- The turn gate must be demonstrably implemented in hardware for privacy claims to be auditable.
- Room labels require an install-time selector switch.
- The button hush must remain for users who cannot speak or hear.

## Utility & Purpose
The design removes the main reasons households disable alarms. An attended nuisance event becomes a quiet question and a one-word answer, with no shrieking siren and no chair-climbing. A dying battery becomes a daytime sentence that names its room and can be told "later" or "where". The alarm stays powered, and its early threshold is more sensitive than before. Beneficiaries include renters, families with sleeping children, elderly occupants who cannot reach ceilings, landlords, fire services and housing authorities facing disabled-alarm fatalities. The vigilance protocol adds protection against unattended cooking that current hush functions lack.

## Potential Applications & Impact
Immediate uses are residential smoke and combination smoke/CO alarms, both battery and hardwired. Others include hotel rooms and student housing, where steam and aerosol false alarms trigger costly call-outs, and care homes and recreational vehicles.

The claim-then-verify pattern generalises to any safety sensor whose ambiguity can only be resolved by human context. Examples are CO alarms ("generator running"), gas detectors, industrial aspirating detectors during maintenance, and laboratory air monitors.

Two wider effects are plausible. First, falsified claims are self-labelled data: a human hypothesis paired with a sensor trajectory, useful for refining standards' nuisance tests. Second, the turn-gated microphone offers a template for voice interfaces in privacy-sensitive devices. Open publication keeps both the envelope logic and the gate circuit available to low-cost manufacturers.

## Market/Adoption Feasibility (If Applicable)
The added bill of materials is a microphone, a keyword processor and a small speaker if not already present. That is estimated at US$3–6 at volume, against retail prices of US$20–50 for voice-capable alarms. No cloud, app or subscription is required, so the design scales to markets with poor connectivity. Enabling technology is mature: sub-milliwatt keyword-spotting silicon, commodity RH/T sensors and sealed ten-year cells. Barriers are certification timelines, liability conservatism among incumbents and multilingual model coverage. Insurer and housing-code incentives for alarms that stay installed could speed adoption.

## Risk & Counterarguments
- **Misrecognition.** Noise, accents or speech impairment may cause it. Failures resolve to a conventional alarm, so the cost is annoyance, not reduced safety.
- **Habituation.** Occupants may answer "toast" reflexively. The envelope and vigilance challenges bound this, but human-factors testing is essential.
- **Spoofing.** Television speech cannot exceed button-hush risk because of the invariant.
- **Miscalibrated envelopes.** They could wrongly reject legitimate steam claims, leaving nuisance alarms in place.
- **Regulation.** Regulators may refuse voice silencing or deferred trouble signals.
- **Privacy perception.** Any microphone invites suspicion, so the hardware gate must be independently verifiable.
- **Accessibility.** Deaf or non-verbal users need the retained button and visual cues.

## Open Questions & Future Research Directions
- What reply vocabulary do people actually use under stress, and across languages?
- What vigilance cadence gives the best trade-off between safety and annoyance?
- Can dual-wavelength ratios tighten the STEAM envelope enough to justify a higher verified ceiling? That is an optional embodiment requiring standards change, with the risk of masking a co-occurring fire.
- How reliably does light-gated announcement avoid sleep disruption in shift-worker homes?
- Can interconnected units share one occupant's claim without weakening implicit addressing?
- Do falsification logs, kept on-device, improve future cooking-nuisance test design?
- Would tactile or visual reply channels extend the protocol to deaf users?

## Novelty Threshold Justification
**Medium Novelty.** Voice silencing itself is anticipated by [US 9,697,700](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9697700) (wake phrase, siren filtering). Sensor-conditioned hush is anticipated by [US20080211678A1](https://patents.google.com/patent/US20080211678A1/en), and spoken pre-alarms by [EP3055846B1](https://patents.google.com/patent/EP3055846B1/en). The concept is therefore narrowed to what three searches did not find:
1. The semantic content of the reply selects a cause-specific, falsifiable sensor envelope, with contradiction used as an escalation trigger.
2. A hardware gate powers the microphone only after the device's own emission, giving wake-word-free implicit addressing.
3. Dead-man vigilance re-challenges during cooking holds.
4. A turn-addressed "where" reply triggers a broadband locator sound.

Three searches cannot prove absence, so these are claims of apparent novelty.

## References & Prior Art Checks
- [US 9,697,700](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9697700), voice-command silencing with wake phrase.
- [US20080211678A1](https://patents.google.com/patent/US20080211678A1/en), CO-based Smart Hush.
- [US20170132906A1](https://patents.google.com/patent/US20170132906A1/en) and [EP3055846B1](https://patents.google.com/patent/EP3055846B1/en), steam logic and spoken pre-alarm.
- [US20150348400A1](https://patents.google.com/patent/US20150348400A1/en), hush press as learning label.
- [US9082275B2](https://patents.google.com/patent/US9082275) and [US6121874](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6121874), low-battery finder and chirp origination.
- From recall, not searched: UL 217 and EN 14604 alarm standards; Nest Protect spoken "Heads-Up" product behaviour; the duplex theory of sound localisation.

**Prior art searched:**
1. "smoke alarm voice command hush patent microphone activated only during pre-alarm speech recognition silence nuisance alarm". Used: US 9,697,700. The Kidde manuals returned showed button hush with outbound voice only.
2. "smoke detector user states cause "cooking" or "steam" spoken reply verified against sensor data before silencing alarm patent". Used: US20150348400A1, US20080211678A1, US20170132906A1, EP3055846B1. No direct hit.
3. "smoke alarm low battery chirp locate which unit responds to voice or clap broadband locator sound patent". Used: US9082275B2, US6121874. Also returned: [US20140240136A1](https://patents.google.com/patent/US20140240136A1/en), [US10176805B2](https://patents.google.com/patent/US10176805B2/en), [WO1990001759A1](https://patents.google.com/patent/WO1990001759A1/en). No direct hit.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/turn-gated-smoke-alarm-that-tests-spoken-hush-claims-against-sensor-trajectories)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-turn-gated-smoke-alarm-that-tests-spoken-hush-claims-against-sensor-trajectories)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-turn-gated-smoke-alarm-that-tests-spoken-hush-claims-against-sensor-trajectories)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Turn-Gated-Smoke-Alarm-That-Tests-Spoken-Hush-Claims-Against-Sensor-Trajectories.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Turn-Gated-Smoke-Alarm-That-Tests-Spoken-Hush-Claims-Against-Sensor-Tr.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Turn-Gated-Smoke-Alarm-That-Tests-Spoken-Hush-Claims-Against-Sensor-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/J1jOPOTpADdVaZ9q7ZjUC5SsW27o9VLPd6Jsn2mAy9A)
- [View Implementation Guide on Arweave](https://arweave.net/zIdtWYshC9kgsbtUpKWxqp-xxqwOZ9rtW80s1rSHX8o)

**Suggested Citation:**
> Unpatentable.org (2026). *Turn-Gated Smoke Alarm That Tests Spoken Hush Claims Against Sensor Trajectories.* Defensive Publication Series.
> https://unpatentable.org/innovation/turn-gated-smoke-alarm-that-tests-spoken-hush-claims-against-sensor-trajectories

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Environment Monitoring",
  "published": "2026-12-13",
  "arweave_main_tx": "J1jOPOTpADdVaZ9q7ZjUC5SsW27o9VLPd6Jsn2mAy9A",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "zIdtWYshC9kgsbtUpKWxqp-xxqwOZ9rtW80s1rSHX8o",
  "value_unlocked": "$24B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
