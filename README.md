# Anoxic Iron Panning Between Irrigation Wells for Arsenic Capture in Sacrificial Sink Cells

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Agriculture & Food Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems)
**Subdomain:** [Integrated Resource Management](https://unpatentable.org/innovation/?domain=agriculture-food-systems&subdomain=integrated-resource-management)

---

### Why We Invented This Technology
Arsenic in drinking wells has an owner (public-health and water agencies test and paint tubewells), but the same aquifer water pumped onto rice paddies through millions of shallow irrigation wells has none. Water agencies stop at the drinking tap, agriculture ministries are judged on yield and food-safety regulators test only export or market grain, so nobody is responsible for the soil. The sufferers are rice-dependent farm families across Bangladesh, West Bengal, Nepal's Terai, Vietnam and Cambodia, likely tens of millions of people, who eat this rice two or three times a day and so get chronic arsenic exposure (skin lesions, cancers, impaired child development) even where the drinking well has been fixed. Published estimates put the arsenic load on Bangladesh's paddy soils at roughly a thousand tonnes a year, so if nothing changes soils keep accumulating it, yields fall from arsenic toxicity, and the food-borne dose rises year after year.

### The Innovation
## Abstract
Shallow irrigation wells differ sharply in dissolved iron, phosphate and arsenic, yet each is operated alone and its iron is wasted as channel scale. This concept treats geogenic ferrous iron as a routable sorbent. Each well gets a signed "sorbent index". Iron-surplus water is carried unaerated in lay-flat hose and "panned" in a calculated ratio into the discharge of an iron-deficit well. The streams meet at a shared earthen sink cell, where aeration co-precipitates the pooled arsenic. Food plots downstream become "dark zones" in the sense of spatial-audio sound-zone control. A salt-slug impulse-response test and paired iron readings verify performance without routine arsenic analysis.

## Background & Prior Work
Fe(II) oxidation co-precipitates arsenic, but phosphate and silicate compete for the iron (Roberts et al. 2004). Hug, Leupin and Berg (2008) condensed this into a molar index, ([Fe] − 1.8[P])/[As], with about 40 as the adequacy threshold as quoted by a citing paper. They concluded that much Bangladeshi groundwater lacks enough natural iron, whereas Red River water does not.

For irrigation, Lineberger et al. (2013) showed that long, wide, winding earthen channels remove more arsenic, while tarp-lined channels remove almost none. Polizzotto et al. (2015) added jute-mesh structures, later described as modestly successful. Brammer listed settling tanks and ferric dosing as untested ideas.

All of this treats one well at a time, aerates as early as possible, and regards lined or piped conveyance as a loss. None balances iron between wells.

## Competitive Landscape & Strategic Edge
Commercial arsenic technology targets drinking water at roughly 1 m³/h: household iron-matrix filters, community iron-arsenic removal plants, electrocoagulation, adsorbent media. Irrigation pumps deliver about 36–54 m³/h (10–15 L/s), where consumable media or purchased coagulant are unaffordable; ferrous sulfate dosing would cost on the order of a season's irrigation fee (estimate). Agronomic options (alternate wetting and drying, raised beds, cultivar choice) reduce uptake but not the load.

The blind spot is the well mosaic. Neighbouring wells differ widely in chemistry, and hose-based water markets already let two wells reach the same plots. Nobody uses one well's surplus iron as the coagulant for another's arsenic. The rival resource, purchased iron, is replaced by scheduling.

## Core Concept
**Signed sorbent index (inverted assumption: iron is a resource, not a nuisance).** Each well *i* is characterised once with field kits for As, Fe and P, and assigned

σᵢ = [Fe]ᵢ − β[P]ᵢ − Φ*[As]ᵢ (µmol/L),

with starting values β = 1.8 and Φ* = 40 from the Hug et al. index, recalibrated on site. Positive σ means spare iron; negative σ means the well cannot capture its own arsenic. Because σ is signed, mixing waters cancels a deficit the way an anti-phase signal cancels noise. Arsenic deposition alone is non-negative and cannot be cancelled; the net iron budget can.

**Lossless conveyance and convergent aeration (inverted assumption: do not aerate at the wellhead).** Donor water travels in full-flowing lay-flat hose with no pre-aeration. Lineberger's tarp-lined result indicates that such conveyance removes negligible arsenic or iron, so the hose is used as a delay line that preserves Fe(II). For 200 m of 100 mm hose at 10 L/s, transit takes about 2.6 minutes and friction head is roughly 3 m (Hazen–Williams estimate, C≈140). A 125–150 mm hose or a reduced donor flow lowers this.

Donor and deficit hoses discharge together onto a stepped brick cascade with a 0.3–0.5 m drop at the head of a plot cluster. The cascade supplies oxygen (10 mg/L Fe needs about 1.4 mg/L O₂) and strips CO₂. Under the Stumm–Lee rate law, rate ∝ [Fe(II)][OH⁻]²·pO₂, so each 0.5 pH unit gained speeds oxidation tenfold. Iron therefore oxidises in the presence of the pooled arsenic, which is co-precipitation, more effective than adsorption on aged floc.

**Sacrificial sink cell (inverted assumption: concentrate, do not spread).** The mixed stream enters unlined, serpentine earthen lanes; Lineberger found soil contact, width and length all beneficial. Plan area is

A = max(Q/vₒ, Qτ/h),

with surface loading vₒ = 0.2–0.5 m/h, residence τ ≥ 30 min and depth h = 0.10–0.15 m (design estimates to be confirmed). For Q = 54 m³/h this gives about 180 m² active. Three lanes with two active total about 270 m², under 1% of a 3 ha cluster. The last third of each lane carries a permeable brick-chip check berm or dense non-food grass to strain floc. Outflow goes to food plots by plot-to-plot cascade.

**Panning law and dispatch.** For donor *s* and deficit well *d*, the donor flow fraction that zeroes the net index is

g* = −σ_d / (σ_s − σ_d).

Worked example:

| Well | Fe (mg/L) | P (mg/L) | As (µg/L) | σ (µmol/L) |
|---|---|---|---|---|
| Donor | 10 | 0.5 | 50 | ≈ +123 |
| Deficit | 3 | 0.6 | 200 | ≈ −88 |

This gives g* ≈ 0.42. The mix carries about 137 µg/L As at index ≈ 40, where neither the deficit well alone (index ≈ 7) nor simple dilution reaches adequacy.

For many wells and sinks, the steps are:
1. Measure each discharge Qᵢ and signature.
2. Build the hose-reach graph of wells to sinks.
3. For each sink *k*, compute Φ_k = Σqᵢ([Fe]ᵢ − β[P]ᵢ)/Σqᵢ[As]ᵢ.
4. Minimise arsenic passed to food plots, Σ_k(Σqᵢ[As]ᵢ)(1 − f(Φ_k)), subject to cluster water demand, pump hours, hose head and Σqᵢ ≤ vₒA_k. The capture curve *f* is saturating and fitted on site.
5. Solve greedily by equal marginal gain: assign each increment of donor flow to the sink with the largest marginal arsenic capture until the marginals equalise.

Because Φ_k is the arsenic-flux-weighted mean of the source indices, Jensen's inequality guarantees that blending captures at least as much total arsenic wherever *f* is concave. Below the phosphate threshold (Φ ≤ 0) *f* is flat, so the dispatcher must refuse mixes that strand donor iron on phosphate. This is why naive blending is insufficient. Substituting low-arsenic donor water for part of the deficit well's pumping also cuts the arsenic mass abstracted.

**Lane load balancing.** Lanes rotate by weighted round-robin on cumulative iron received. A resting lane drains and dries, which oxidises adsorbed Fe(II) and consolidates floc into crust. Gates open gradually over 2–5 minutes, a crossfade, so that no bore scours the deposits.

In the example cluster (3 ha, an assumed 1,000 mm per season, 30,000 m³) the sink receives about 4 kg As and 180 kg Fe. That is about 340 kg of hydroxide, a millimetre-scale crust carrying on the order of 1% arsenic if fully captured (estimate). Once a year, before the monsoon, the top 1–2 cm is scraped into the cell's raised perimeter berm, kept above flood level under perennial non-food cover so that it stays oxic.

**Calibration without arsenic instruments.** A 1–2 kg salt slug at the cascade with a low-cost conductivity meter at the outlet gives the sink's impulse response. It yields discharge by dilution gauging, Q = M/∫ΔC dt, and the residence-time distribution E(t). Predicted first-order conversion is 1 − ∫E(t)e^(−kt)dt. An early-fraction index ∫₀^τ E dt, analogous to acoustic clarity, flags short-circuiting, and baffles are adjusted until it is low. Routine checks use paired unfiltered iron strips at inlet and outlet. Arsenic capture is inferred as κ times iron capture, with κ set by a paired arsenic kit test each season. A per-plot ledger of Q × hours × outlet arsenic gives the contrast ratio (arsenic retained in sinks over arsenic delivered to food plots).

**Optional embodiment (higher risk).** Where the pumps cannot run concurrently, the donor discharges first and its fresh floc, retained on the berms, polishes the deficit well's later flow. Adsorption on pre-formed floc is weaker than co-precipitation, so the efficiency is unverified.

## Physics & Logical Feasibility
Iron and arsenic mass are conserved; the system only relocates deposition from food plots to the sink. Oxygen demand is small and met by a low cascade. The settling area follows from surface-loading theory. The Jensen gain follows from the concavity of saturating sorption and holds only above the phosphate-neutralisation threshold.

Critical assumptions:
- Donor wells with positive σ exist within hose reach.
- Fe(II) stays dissolved during minutes of anoxic transit. This is supported by the lined-channel result and by kinetics at wellhead pH.
- Silicate- and phosphate-stabilised colloids are captured by soil contact and straining. This is the least certain step.
- The Hug threshold, derived for drinking-water treatment, is conservative for the mass-load reduction irrigation needs.

Partial capture is still useful. As(III)-dominated water will underperform As(V).

## Implementation Readiness & Key Constraints
All components exist: lay-flat hose, brick cascades, earthen lanes, field kits for As, Fe and P, conductivity meters, and a spreadsheet or phone dispatcher.

Roadmap:
1. Survey signatures of 200–500 wells in two or three contrasting villages to quantify the frequency of donor–deficit pairs (year 1).
2. Run paired-hose sink trials measuring f(Φ), κ and colloid breakthrough (years 1–3).
3. Monitor soil and grain arsenic over several seasons against control clusters (years 2–6).
4. Integrate with water-seller scheduling and extension services (years 5–10).

Key constraints are hose friction head on suction-lift pumps, coordination of concurrent pumping between owners, land for the sink cell and safe crust custody. The decisive unknown is whether village-scale iron budgets are positive often enough.

## Utility & Purpose
The system gives pump owners and smallholders a reagent-free way to cut the arsenic mass reaching paddy soil, using equipment and labour they already command. It fits the unowned space between drinking-water, agriculture and food-safety mandates because it needs no laboratory and no regulator-operated plant.

Immediate beneficiaries are subsistence rice households in iron-bearing, arsenic-affected aquifers of Bangladesh, West Bengal, the Terai, and the Mekong and Red River deltas. Pump owners benefit from less iron fouling of hoses and fields, since iron is deliberately dropped in the sink. The salt-slug step also produces the first discharge and arsenic-load record for otherwise unmonitored wells.

## Potential Applications & Impact
Beyond rice, the signed-index routing applies wherever several raw waters with complementary chemistry can be co-treated. Examples are small community supplies blending wells ahead of an existing iron-removal filter, aquaculture intake water, and mine-influenced waters where one stream's iron can scavenge another's oxyanions.

The verification kit (salt-slug impulse response plus iron differential) is a general low-cost commissioning protocol for passive treatment cells. For research, village-scale well-signature maps and load ledgers would supply the missing data on irrigation arsenic fluxes, supporting soil-arsenic mass-balance closure and regulation. Long term, treating geogenic iron as a common-pool sorbent could change how piped and hose-based distribution schemes are laid out, siting convergence sinks at cluster heads from the start.

## Market/Adoption Feasibility (If Applicable)
Capital per sink is modest: earthworks for about 270 m², a brick cascade, gates and one extra hose length, largely local labour (order of low hundreds of US dollars, estimate). Recurring costs are test strips, salt, extra pumping against hose friction and the opportunity cost of under 1% of cluster land.

Barriers are inter-owner coordination, a compensation rule for the sink-plot owner, and the phosphorus co-removed in the sink, an estimated 5–10 kg P/ha per season at 0.5–1 mg/L. Enablers are existing hose water markets, the spread of solar and electric pumps with schedulable hours, mobile phones for dispatch, and existing arsenic-kit supply chains.

## Risk & Counterarguments
- **No donors.** Iron-rich, arsenic-poor wells may be scarce where they are most needed; Hug et al. found Bangladeshi groundwater broadly iron-deficient. The method then degrades to partial capture plus source substitution.
- **Colloid escape.** Stabilised colloids may pass the sink.
- **Mis-dispatch.** A mix below the phosphate threshold wastes donor iron.
- **Hot spot.** The sink concentrates arsenic to hazardous levels. Monsoon flooding could reductively release it, and scraped crust needs oxic, access-controlled storage and leachability testing.
- **Phosphorus loss.** Stripping phosphorus imposes a fertiliser cost.
- **Social and legal.** Concentrating arsenic on one owner's land raises liability and equity questions, and local waste rules may apply to the crust.

## Open Questions & Future Research Directions
- What is the statistical distribution of σ among wells within 300 m of each other in different aquifer settings?
- What is the empirical capture curve f(Φ) for mixed As(III)/As(V) waters at irrigation residence times, and does silicate shift β and Φ*?
- Does drying improve arsenic retention in the crust, and how leachable is berm-stored material under oxic and transiently flooded conditions?
- Can small-bore donor wells be screened deliberately in iron-rich, arsenic-poor layers beside a sink?
- How should the dispatcher couple to alternate wetting and drying schedules?
- Does long-term grain arsenic track the measured load reduction?

## Novelty Threshold Justification
**Medium Novelty.** Every component is known; the central mechanism is a new cross-domain synthesis. The closest prior art is [Lineberger et al. 2013](https://pubmed.ncbi.nlm.nih.gov/25602413/) and [Polizzotto et al. 2015](https://www.sciencedirect.com/science/article/abs/pii/S0925857414005667) (single-well channel design), [Brammer's](https://www.geog.cam.ac.uk/files/research/projects/arsenic/symposium/S2.2_H_Brammer_supplement.pdf) settling-tank and ferric-dosing suggestions, and the [Hug et al. 2008](https://pubs.acs.org/doi/10.1021/es7028284) index, used there to classify regions, not to route water. A laboratory [sand-filtration study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7641935/) combined groundwaters but not for iron balancing.

New here are the signed per-well index, deliberately anoxic conveyance of donor iron, panning-law co-discharge at shared sinks and threshold-aware dispatch. The three searches found no publication of this, though they were not exhaustive.

## References & Prior Art Checks
From search:
- [Hug, Leupin & Berg 2008, ES&T 42:6318](https://pubs.acs.org/doi/10.1021/es7028284)
- [Lineberger et al. 2013, J. Environ. Qual. 42:1733](https://acsess.onlinelibrary.wiley.com/doi/10.2134/jeq2013.05.0191)
- [Polizzotto et al. 2015, Ecol. Eng. 74:101](https://www.sciencedirect.com/science/article/abs/pii/S0925857414005667)
- [Brammer symposium supplement](https://www.geog.cam.ac.uk/files/research/projects/arsenic/symposium/S2.2_H_Brammer_supplement.pdf)
- [Roberts et al. 2004](https://www.researchgate.net/publication/8904694_Arsenic_Removal_with_IronII_and_IronIII_in_Waters_with_High_Silicate_and_Phosphate_Concentrations)
- [Sand-filtration study, PMC7641935](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7641935/)

From recall:
- Stumm & Lee 1961, Fe(II) oxygenation kinetics.
- Roberts et al. 2007 and Dittmar et al. 2007, ES&T, arsenic in irrigated Bangladeshi rice fields.

**Prior art searched:**
1. "blending iron-rich well water with arsenic-rich well water to raise Fe:As ratio for coprecipitation arsenic removal irrigation". Used Roberts 2004 and the sand-filtration study; no cross-well irrigation blending found.
2. "arsenic removal from flowing irrigation water Bangladesh channel properties iron coprecipitation settling pond before rice field Lineberger Polizzotto". Used Lineberger 2013, Polizzotto 2015 and Brammer.
3. "Hug Leupin Berg 2008 'Bangladesh and Vietnam: different groundwater compositions require different approaches to arsenic mitigation' Fe 1.8 P As ratio". Used Hug 2008; the index and threshold were confirmed via a citing paper's summary, not the original text.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/anoxic-iron-panning-between-irrigation-wells-for-arsenic-capture-in-sacrificial-sink-cells)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-anoxic-iron-panning-between-irrigation-wells-for-arsenic-capture-in-sacrificial-sink-cells)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-anoxic-iron-panning-between-irrigation-wells-for-arsenic-capture-in-sacrificial-sink-cells)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Anoxic-Iron-Panning-Between-Irrigation-Wells-for-Arsenic-Capture-in-Sacrificial-Sink-Cells.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Anoxic-Iron-Panning-Between-Irrigation-Wells-for-Arsenic-Capture-in-Sa.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Anoxic-Iron-Panning-Between-Irrigation-Wells-for-Arsenic-Capture-in-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ugd206c2_hGCxwCzHFbFOFRtJgQKbFnH4vwcktipQSs)
- [View Implementation Guide on Arweave](https://arweave.net/5DzU6IPP7iEeJ2G7LWxDQCAgHYYYlazCWqqYeo98wsY)

**Suggested Citation:**
> Unpatentable.org (2026). *Anoxic Iron Panning Between Irrigation Wells for Arsenic Capture in Sacrificial Sink Cells.* Defensive Publication Series.
> https://unpatentable.org/innovation/anoxic-iron-panning-between-irrigation-wells-for-arsenic-capture-in-sacrificial-sink-cells

---

```json
{
  "domain": "Agriculture & Food Systems",
  "subdomain": "Integrated Resource Management",
  "published": "2026-12-19",
  "arweave_main_tx": "ugd206c2_hGCxwCzHFbFOFRtJgQKbFnH4vwcktipQSs",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "5DzU6IPP7iEeJ2G7LWxDQCAgHYYYlazCWqqYeo98wsY",
  "value_unlocked": "$9B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
