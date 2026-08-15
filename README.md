
---

# StormAI

Real-time SWRCB regulatory data + AI orchestration for California stormwater compliance.

Query a site coordinate. Get back sediment risk, TMDL applicability, HRRW status, CGP site overlap, K/LS factors, and RUSLE2 calculations — all grounded on a 3D Cesium Earth globe with SWRCB layers (High Risk Receiving Waters, TMDL watersheds, active CGP sites, Basin Plan beneficial uses).

## What it does

- **Regulatory data integration:** Live queries to SWRCB K Factor MapServer, LS Factor MapServer, 303(d) database, TMDL watersheds, and active CGP site lists
- **RUSLE bare-ground calculation:** Sediment risk screening per CGP §XII.D.1 (Action_1)
- **3D visualization:** Cesium globe with interactive SWRCB regulatory layers
- **Live Map Editor:** Leaflet interface consolidating all SWRCB data layers in one place
- **Agentic orchestration:** Multi-turn conversation; StormAI reasons about permit applicability, data gaps, and next steps
- **Auditable output:** Every value sourced, every threshold cited, uncertainty preserved

## Current status

Built for QSD operational practice. Used daily to speed compliance research. Available for community use and collaboration.

- Platform: Replit (Node.js + TypeScript orchestrator, Supabase persistence)
- Data sources: Live (SWRCB MapServers, EPA LEW, NOAA, USGS)
- 3D globe: Cesium.js on Replit
- Agent: Claude Sonnet 4.5 with agentic orchestration

## Getting started

See `SETUP.md` for deployment instructions (Replit, local WSL, or Azure).

## Controlling sources

All determinations cite CGP Order WQ 2022-0057-DWQ (effective Sept 1, 2023):
- Sediment risk: §XII.D.1, Attachment D.1
- Receiving-water risk: §XII.D.2, Attachment D.1
- TMDL implementation: Attachment H
- Pre-QPE inspection: Attachment D, §III.C

## Examples

See `/screenshots/` for live demonstrations:
- SWRCB regulatory layers on 3D globe
- Sediment risk determination (RUSLE workflow)
- K/LS factor retrieval with source provenance
- StormAI explaining permit requirements

## Limitations

This tool is for QSD compliance research and site analysis. It does **not**:
- Replace QSD professional judgment
- Approve SWPPP designs
- Certify compliance
- Substitute for direct permit review
- Handle Lake Tahoe, tribal permits, or individual NPDES coverage

QSD review is required for all determinations.

## License

MIT

## Contributing

Issues and PRs welcome. Please cite the controlling permit section when proposing changes.

---

