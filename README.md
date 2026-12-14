# Williamsburg regional energy model

Updated graph and data snapshot for Williamsburg and the surrounding region, with **48 facility entries and 1,128 pair predictions**. Coordinates give taxicab distances in feet; the supplied logarithmic theorem gives electrical distances in ohms. The editable example resistance is **cₑ = 0.00012192 Ω/ft**. Reference date: 14 December 2026.

The graph now includes a delivered-energy calculator. Its results are illustrative resistive scenarios. Independent local resistance observations are still needed to test the theorem against the actual grid.

## View the graph

**[Open the interactive graph and energy calculator](https://nixhah.github.io/williamsburg/)** directly in your browser. No download is needed.

For offline use, download or clone this repository and open [graph.html](graph.html) in a browser. The graph and calculator are self-contained. For a static preview, open [graph.svg](graph.svg).

Choose two facilities, click two regional map points, or edit their coordinates. Adjust cₑ, sending voltage, real power, power factor and duration. The calculator shows physical distance, predicted resistance, current, losses, received power, received energy and percentage delivered. Optional map layers show all pair connections and archived network context.

**Export pairs with current cₑ** and **Export weighted graph** recalculate all inventory edges using the current resistance setting. **Export this transfer** saves the selected/custom points, operating inputs and result. Browser edits do not overwrite repository files.

## Files

| File | Contents |
| --- | --- |
| [graph.html](graph.html) | Interactive graph, theorem predictions and delivered-energy calculator |
| [graph.svg](graph.svg) | Static map with archived network context and an example taxicab separation |
| [assets.csv](assets.csv) | Facility attributes, sources, and assumed connections |
| [theorem_predictions.csv](theorem_predictions.csv) | All 1,128 pairs: straight/taxicab feet, east/north components, theorem ohms and validity flags |
| [theorem_graph.json](theorem_graph.json) | Complete weighted comparison graph: 48 nodes and 1,128 predicted-distance edges |
| [taxicab_ft_matrix.csv](taxicab_ft_matrix.csv), [electrical_theorem_ohm_matrix.csv](electrical_theorem_ohm_matrix.csv) | Taxicab distance in feet and theorem resistance in ohms, as square matrices |
| [theorem_settings.json](theorem_settings.json) | Default resistance and operating inputs used for this snapshot |
| [pair_distances.csv](pair_distances.csv) | Expanded pair table, including earlier assumed reactance scenarios |
| [graph.json](graph.json), [graph.geojson](graph.geojson), [graph.graphml](graph.graphml) | Earlier assumed network exports, distinct from the theorem comparison graph |
| [buses.csv](buses.csv), [branches.csv](branches.csv) | Reference buses and branches |
| [archival_graph.json](archival_graph.json) | Voltage-separated archival graph |
| [bus_distances.csv](bus_distances.csv) | Backbone distance comparisons |
| [straight_km_matrix.csv](straight_km_matrix.csv), [taxicab_km_matrix.csv](taxicab_km_matrix.csv), [electrical_reference_pu_matrix.csv](electrical_reference_pu_matrix.csv) | Site distance matrices |
| [summary.json](summary.json) | Counts, model parameters, and limitations |
| [provenance.json](provenance.json) | Source lineage and input hashes |
| [theorem_checks.json](theorem_checks.json), [artifact_checks.json](artifact_checks.json) | Implementation and browser checks from the model build |
| [validation.json](validation.json) | Numerical consistency checks for the earlier assumed reactance graph |
| [backbone_inputs.json](backbone_inputs.json), [facility_seed.json](facility_seed.json), [geocoding_candidates.json](geocoding_candidates.json), [eia860_extract.json](eia860_extract.json) | Cached inputs and source extracts |
| [excluded_features.csv](excluded_features.csv) | Features excluded from the reference graph |

## Method

WGS84 latitude/longitude is projected onto a local east/north tangent plane centered at longitude −76.675°, latitude 37.30°. Projected kilometres are converted with **1 km = 1000 / 0.3048 feet**. Taxicab distance is the sum of the absolute east/west and north/south separations on these fixed axes. It is not a mapped wire route.

The theorem is applied exactly, using the natural logarithm:

```text
d = |Δeast_ft| + |Δnorth_ft|
R ≈ [ln(1.107 × d / 300) + 1.44] / [π × (1/300)] × cₑ
```

Here d is in feet, cₑ in Ω/ft, and R in Ω. The constants 1.107, 300 and 1.44 are unchanged. No additional routing factor or voltage-base conversion is applied. The default cₑ is equivalent to 0.4 Ω/km; it is an editable example, not a measured local conductor value.

Coincident points use R = 0 by identity, since ln(0) is undefined. Nonpositive predictions for distinct points are flagged as outside the physical domain and cannot feed the energy calculator. Positive predictions at scaled separation 1.107d/300 < 5 receive a short-separation caution. The approximation's uniform-grid and interior-point assumptions have not been established for Williamsburg.

The theorem graph is a comparison graph: its edges represent predicted effective pair distances, not individual wires. Feeding those weights into another circuit Laplacian would introduce fictitious parallel paths. The archived network's earlier per-unit reactance scenarios remain separate and are never used as resistance for Joule losses.

## Energy delivered

Resistance alone does not determine the delivered percentage. The calculator assumes an **isolated, balanced three-phase resistive equivalent**, with the theorem's R treated as resistance per phase at the selected voltage. Inputs describe the sending end: line-to-line RMS voltage, real power, power factor and constant operating duration.

With voltage in volts and power in watts:

```text
I = P_sent / (√3 × V_line-to-line × power_factor)
P_loss = 3 × I² × R
P_received = P_sent − P_loss
Energy delivered (%) = 100 × P_received / P_sent
Energy received = P_received × duration
```

The balanced three-phase power and resistive-loss relations are documented in [ABB's Electrical Installation Handbook, Annex E, printed p. 236](https://library.e.abb.com/public/11db6655d251f310c1256e9000373092/1SDC010001D0202.pdf#page=240). See also [OpenStax on I²R heating](https://openstax.org/books/university-physics-volume-2/pages/9-5-electrical-energy-and-power).

For **Surry → William & Mary**, the model gives **41,088.67 ft** taxicab distance and **0.075226 Ω** at the example cₑ. At the default **230 kV, 100 MW, power factor 1, and 1 hour**, it estimates **99.9858% delivered**, or **99.9857795 MWh** from 100 MWh sent.

These settings do not represent measured facility demand, dispatch or service voltage. The calculation estimates Joule loss only; it does not trace a generator's energy through the actual multi-injection AC grid, establish connectivity, or check voltage regulation, line ratings, transformer losses or reactive branch impedance. Zero transfer has an undefined percentage. Invalid inputs and losses exceeding sending power are rejected rather than clipped.

## Checks and snapshot scope

The model's checks cover coordinate/feet arithmetic and theorem predictions for every pair, analytic reference cases, energy conservation, voltage/power scaling, invalid inputs, Python/JavaScript agreement, projection round trips, graph/matrix consistency, browser selections/custom points/exports, and an offline rebuild. Passing these checks verifies implementation consistency, not empirical agreement with Williamsburg resistance measurements.

The original `inventory.md` and `inventory.json` files are intentionally omitted. Facility information remains in the graph and data exports. The graph's link to the omitted inventory has been removed.

This repository contains the exported data, not the parent project's model-building scripts. Paths in `provenance.json` retain their original `data/williamsburg/` prefix; the corresponding files are at this repository's root. Included check reports describe the parent model build; public export checks are recorded separately in `artifact_checks.json`.

The screening inventory covers 48 facility entries, including 43 operating reference sites (36 users and 7 producers) and five labeled context sites. All 1,128 geographic pairs receive theorem predictions. The earlier assumed network has 137 nodes and 147 edges. Demand values and measured local resistances were not obtained. See [summary.json](summary.json) for assumptions and limitations, and the source fields in the data files for attribution.
