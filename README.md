# Williamsburg regional energy model

Graph and data snapshot generated on 14 December 2026 for Williamsburg and the surrounding region. This is a public-data screening model, not a validated operating grid. Electrical distances are modeled scenarios; customer connections and transformer parameters include explicit assumptions.

## View the graph

Download or clone this repository and open `graph.html` in a browser. Its interactive graph and pair selector are self-contained. For a static preview, open [graph.svg](graph.svg).

## Files

| File | Contents |
| --- | --- |
| [graph.html](graph.html) | Interactive graph and distance explorer |
| [graph.svg](graph.svg) | Static geographic graph |
| [assets.csv](assets.csv) | Facility attributes, sources, and assumed connections |
| [pair_distances.csv](pair_distances.csv) | Geographic distances and reference electrical-distance scenarios |
| [graph.json](graph.json), [graph.geojson](graph.geojson), [graph.graphml](graph.graphml) | Graph exports |
| [buses.csv](buses.csv), [branches.csv](branches.csv) | Reference buses and branches |
| [archival_graph.json](archival_graph.json) | Voltage-separated archival graph |
| [bus_distances.csv](bus_distances.csv) | Backbone distance comparisons |
| [straight_km_matrix.csv](straight_km_matrix.csv), [taxicab_km_matrix.csv](taxicab_km_matrix.csv), [electrical_reference_pu_matrix.csv](electrical_reference_pu_matrix.csv) | Site distance matrices |
| [summary.json](summary.json) | Counts, model parameters, and limitations |
| [provenance.json](provenance.json) | Source lineage and input hashes |
| [validation.json](validation.json), [artifact_checks.json](artifact_checks.json) | Validation reports from the original model build |
| [backbone_inputs.json](backbone_inputs.json), [facility_seed.json](facility_seed.json), [geocoding_candidates.json](geocoding_candidates.json), [eia860_extract.json](eia860_extract.json) | Cached inputs and source extracts |
| [excluded_features.csv](excluded_features.csv) | Features excluded from the reference graph |

## Snapshot scope

The original `inventory.md` and `inventory.json` files are intentionally omitted. Facility information remains in the graph and data exports. The graph's link to the omitted inventory has been removed.

This repository contains the exported data, not the parent project's model-building scripts. Paths in `provenance.json` retain their original `data/williamsburg/` prefix; the corresponding files are at this repository's root. Included validation reports describe the original model build.

The model covers 48 facility entries, 43 operating reference sites, and a reference graph of 137 nodes and 147 edges. Demand values and measured local impedances were not obtained. See `summary.json` for assumptions and limitations, and the source fields in the data files for attribution.
