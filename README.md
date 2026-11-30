# Climate Chain — Built for BUILD 2036 Hackathon

**Frontier 02: Climate & Clean Energy × Frontier 01: Applied AI & Agentic Intelligence**  
*Built for the **BUILD 2036 Hackathon** (Hybrid · Solo · Hack2skill, Nov 2026) — combining **Frontier 02 (Climate & Clean Energy)** and **Frontier 01 (Applied AI & Agentic Intelligence)**.*  
*Hackathon prototype; not certified, audited, or endorsed by Hack2skill or any third party.*

---

## 1. BUILD 2036 Alignment & Product Purpose

Climate Chain is an end-to-end, AI-enabled climate & clean-energy intelligence platform engineered for the **BUILD 2036 Hackathon**, uniting **Frontier 02 (Climate & Clean Energy)** with **Frontier 01 (Applied AI & Agentic Intelligence)**:

| BUILD 2036 Frontier | Focus & Tags | How Climate Chain Delivers It |
|---|---|---|
| **Frontier 02 — Climate & Clean Energy** *(Primary)* | `CleanTech` · `Grids` · `Decarbonization` | **Decentralized Clean Energy & Grid Intelligence:** 24/7 clean power matching (`HourSync`), device-hour green certificates (`WattCert`), 72-hour microgrid resilience lab (`Resilia`).<br>**Decarbonization & Emissions Integrity:** Methane plume prioritization (`MethaneMend`), VIIRS satellite gas flaring (`TorchSight`), Sentinel-2 forest biomass (`CarbonScope`), REDD+ baseline red-teaming (`SinkGuard`), double-issuance screening (`UniqueCredit`), credit-loop graph detection (`ImpactGraph`), spatial parcel retirement (`TonneTrail`).<br>**Water & Climate-Resilient Civic Systems:** Neighborhood water-safety tripwires (`TapAlert`), citizen freshwater monitoring (`BlueTrail`), civic waste-to-action (`DumpWatch`), stubble-fire prevention & baler routing (`AshAlert`), continuous air provenance (`AirPulse`), corporate Scope 3 ledgers (`SupplyTrail`), plot attestations (`ParcelSeal`). |
| **Frontier 01 — Applied AI & Agentic Intelligence** *(Combined)* | `Autonomous Agents` · `LLMs` · `Applied AI` | **Autonomous Mission Runtime & Supervisor:** Supervised background agent worker (`gateway/mission-worker.mjs`, `gateway/mission-supervisor.mjs`) executing durable DAG workflows (`gateway/mission-engine.mjs`) with lease recovery, human approval gates, and readiness traces.<br>**Encrypted Agent Memory & Dual MCP Servers:** Authenticated DPAPI / AES-256-GCM agent engineering memory vault (`gateway/agent-memory.mjs`, `gateway/memory-mcp.mjs`) + read-only live civic/environmental telemetry MCP server (`gateway/live-data-mcp.mjs`) for vertical AI copilots.<br>**Deterministic Reasoning & Trust Firewall:** Rule-based Evidence-to-Claim Trust Firewall (`gateway/trust-firewall.mjs`, `gateway/claim-sufficiency.mjs`, `gateway/plausibility.mjs`) preventing AI hallucinations and greenwashing before claims reach the ledger.<br>**Applied AI Retrieval & Research Acceleration:** Lexical BM25 workspace retrieval engine (`gateway/knowledge-index.mjs`), causal scenario simulation (`Causal Lab`), schema anomaly validation (`ClaimGuard AI`), and browser-native Data Refinery (`frontend/src/modules/refinery/refinery.ts`). |

18 native modules are re-implemented in `frontend/src/modules` from the source climate projects and run on bundled fixtures (`8 SIMULATED`, `6 RESEARCH`, `4 DEMO`) alongside 4 live civic connectors (`DumpWatch`, `AshAlert`, `TapAlert`, `AirPulse`) across four core climate pathways:
1. **Carbon Markets & Emissions Transparency**
2. **Renewable Energy & Energy Trading**
3. **Sustainable Supply Chains**
4. **Climate Data & Environmental Monitoring**

### Core Engineering Breakthroughs
We do not claim to have trained 18 separate domain foundation models from scratch or invented new climate laws. Rather, Climate Chain delivers six concrete engineering breakthroughs for **BUILD 2036 (Frontier 02 × Frontier 01)**:

1. **Evidence-to-Claim Trust Firewall (Frontier 01 Reasoning × Frontier 02 Integrity)**: A deterministic, rule-based verification policy engine evaluating environmental claims against four evidence tiers with zero-hallucination guarantees:
   - *Model-to-Observation Prohibition*: Modelled forecasts and simulated estimates are barred from masquerading as verified real-world observations.
   - *Model-to-Carbon Prohibition*: Simulated reductions are rejected by the Model-to-Carbon rule; no speculative tokenization exists in this build.
   - *Cryptographic Tamper & Collision Detection*: Duplicate protection compares a SHA-256 of `{domain, boundary label, period, activity}` and reused evidence digests within this registry, preventing double counting.
   - *Synthetic Regression & Adversarial v2 Suites*: 55-case v1 suite (`gateway/scripts/generate-adversarial-fixtures.mjs`, 27 TP / 28 TN / 0 FP / 0 FN by construction, ~0.1 ms/claim) plus 39-case v2 sufficiency & overlap suite (`gateway/benchmark-runner.mjs --v2`: 39/39).
2. **Autonomous 5-Step Mission Architecture (`Sense → Verify → Act → Finance → Prove`)**: Agent-supervised workflow unifying heterogeneous clean-energy, emissions, waste, fire, water, and air signals without fabricating combined totals.
3. **Local EVM Environmental Evidence Ledger**: Three unit-tested Solidity contracts (`19` Hardhat tests; no external audit) — `EvidenceAnchor.sol`, `EnvironmentalEvidenceRegistry.sol`, `ClimateClaimRegistry.sol` — running on a local Hardhat EVM or in-process serverless EDR engine (Chain ID `31337`, zero speculative tokenomics).
4. **Climate Intelligence Timeline (200 Years of Environmental Evidence)**: Explorer of 108 hand-keyed reference values (`1832–2026`); interpolated years are linear and labelled `INTERPOLATED`; pre-instrument years are shown as explicit data gaps (NOAA NCEI, NASA GISS, CSIRO/AAD Law Dome, NOAA Mauna Loa, IRENA).
5. **Framework-free Node.js Gateway (`3` runtime dependencies), Dual MCP & Encrypted Agent Memory**: Manages live civic adapters with `LIVE` vs `SIMULATED` provenance labels, Windows DPAPI / AES-256-GCM encrypted agent memory, MCP interfaces for AI copilots, and a high-contrast creamy-white UI (`#F5F3EE` / `#FFFEFA` / `#F0EDE6`) with light and dark themes.
6. **The Data Refinery — Applied Research Automation**: Browser-native deterministic data-cleaning pipeline turning messy agency CSV/JSON exports into analysis-ready datasets in seconds — ISO 8601 timestamp normalization, unit harmonization (`°F→°C`, `ppb→µg/m³`, `km/h→m/s`), deduplication, linear interior interpolation, and IQR (`1.5×`) outlier flagging (see Section 5d).

---

## 2. Unified Single-Folder Repository Architecture

Everything lives under one unified project root (`BUILD 2036/`):

```text
BUILD 2036/
|-- .env                      # Canonical runtime environment variables (local, gitignored)
|-- .env.example              # Documented environment template
|-- .gitattributes            # Line-ending protection for byte-hashed fixtures
|-- .gitignore                # Version control exclusions
|-- .vercelignore             # Vercel deployment exclusions
|-- package.json              # Top-level workspace script runner
|-- render.yaml               # Render deployment blueprint
|-- vercel.json               # Vercel serverless & static configuration
|-- start.ps1                 # Single supported Windows launcher
|-- README.md                 # Authoritative BUILD 2036 platform documentation
|-- INTEGRATION.md            # Five-step mission integration map & API boundaries
|-- SOLUTION.md               # Product intent, architecture & user flow
|
|-- api/                      # Vercel serverless API entrypoint (api/index.mjs)
|-- frontend/                 # React 19 + TypeScript + Vite Command Center (CesiumJS, Three.js)
|-- gateway/                  # Node.js API Gateway, Trust Firewall, Agent Memory & MCP Servers
|-- blockchain/               # Hardhat EVM smart contracts & test suite
|-- registry/                 # Canonical registries (projects.json, features.json, datasets.json)
|-- scripts/                  # Feature catalogue builder, Render launcher & browser audit
|-- data/
|   |-- climate-hourly/       # 91,872 hourly CAMS/ERA5 rows + NOAA/NASA reference series
|   |-- manifests/            # Archival and SHA-256 evidence manifests
|-- docs/                     # Engineering reports, benchmarks, threat model & feature audits
|-- projects/                 # Optional local-only folder (gitignored); 18 modules run on bundled fixtures
```

---

## 3. Installation & Prerequisites

- **Operating System**: Windows 10/11, macOS, or Linux.
- **Node.js**: Node.js 22 LTS or newer (`22.19+`, `23.8+`, or `24.6+` for `--use-system-ca`; verified on `v24.14.0`).
- **Package Manager**: npm 10+ (bundled with Node.js).

### Install, Test & Build Commands
From the `BUILD 2036` root folder:

```powershell
# 1. Install dependencies (first time only)
npm --prefix blockchain ci
npm --prefix gateway ci
npm --prefix frontend ci

# 2. Run test suites across all subsystems
npm run test:blockchain
npm run test:gateway
npm run test:frontend

# 3. Build production frontend assets
npm run build
```

---

## 4. Environment Configuration (`.env`)

The platform uses **one canonical root `.env`**. No secret credentials or private keys are committed. Copy `.env.example` to `.env` if custom values are needed; safe local defaults are pre-configured:

```ini
# Gateway Port & Host
PORT=8080
CLIMATE_CHAIN_PORT=8080
HOST=127.0.0.1

# Local Hardhat Proof-Chain (Loopback RPC, Chain ID 31337)
CLIMATE_CHAIN_RPC_URL=http://127.0.0.1:18545
EVM_RPC_URL=http://127.0.0.1:18545
CHAIN_ID=31337

# Frontend Configuration
VITE_API_BASE=http://127.0.0.1:8080
VITE_CESIUM_ION_TOKEN=

# Live Civic Connectors
JUNKSNAP_API_URL=https://junksnap.coehemang.dev
CLEARSKY_API_URL=https://clearsky.akkki.tech
TEESRI_SHIKAYAT_API_URL=https://eirioqqhvtvve3aw5xhpje2wju0jztrl.lambda-url.ap-south-1.on.aws
VAYU_API_URL=https://vayu.thevayuproject.org
PLUME_API_URL=https://plume.kaavin.dev
```

---

## 5. Single Supported Startup Entrypoint

Start the local EVM proof-chain, deploy smart contracts, build the frontend, and launch the supervised autonomous worker + gateway in one command:

```powershell
.\start.ps1
```

Access the platform at **`http://127.0.0.1:8080`**. Press `Ctrl + C` in PowerShell to cleanly terminate the gateway, worker, and local EVM node.

---

## 5a. Frontier 01 Agentic & MCP Layer (`Autonomous Agents · LLMs · Applied AI`)

Climate Chain combines deterministic climate verification with agentic infrastructure designed for external AI copilots and autonomous mission execution:

- **Supervised Autonomous Mission Engine**: `gateway/mission-supervisor.mjs` supervises `gateway/mission-worker.mjs` and `gateway/mission-engine.mjs` to execute multi-stage climate workflows (`Sense → Verify → Act → Finance → Prove`) with lease recovery, capped backoff restarts, idempotency, and human-in-the-loop approval gates.
- **Encrypted Agent Engineering Memory (`gateway/agent-memory.mjs` & `gateway/memory-mcp.mjs`)**: Stores scoped agent memories encrypted via Windows DPAPI (or AES-256-GCM with `CLIMATE_CHAIN_MEMORY_KEY` on Linux/macOS), exposes integrity-checked retrieval traces, and serves MCP resources (`climate-chain://memory/rules`, `climate-chain://memory/active`).
- **Live Data MCP Server (`gateway/live-data-mcp.mjs`)**: Exposes read-only environmental telemetry tools (`LIVE` / `SIMULATED` tagged) to external coding or reasoning agents without allowing LLM hallucinations to bypass verification.
- **Zero-Hallucination Claim Boundary**: AI assistants retrieve context and propose missions, while acceptance of environmental claims is decided strictly by the deterministic Trust Firewall (Section 7).

---

## 5b. Global Pollution Atlas (`195` Countries, Zero API Key)

Sidebar → **Global Pollution Atlas**. A 3D globe with AQI-coloured markers per country (sampled at capitals), ranking tables, and an anywhere-on-Earth air-quality inspector:

- **Click any marker or globe coordinate** to inspect US AQI, PM2.5 / PM10 / NO₂ / O₃ / SO₂ / CO, WHO 24-hour guideline exceedance multiples (`15 µg/m³`), and **surrounding polluted area** across a 5 × 5 grid (~200 × 220 km).
- **Data**: Copernicus CAMS atmospheric model via the keyless Open-Meteo Air Quality API (`GET /api/v1/world/air/countries`, `GET /api/v1/world/air/point?lat=&lng=`), always explicitly labelled `MODELLED`.

---

## 5c. Serverless In-Process EVM (Vercel & Render Ready)

A serverless function cannot keep a persistent blockchain daemon running, so on Vercel (`api/index.mjs`, `vercel.json`) the gateway runs an **in-process EVM** (Hardhat EDR, Chain ID `31337`) replayed from a hash-linked signed-transaction journal (`GET /api/v1/chain/journal`), backed by private Vercel Blob (`BLOB_READ_WRITE_TOKEN`) or local files, with HMAC-derived keys (`CLIMATE_CHAIN_SIGNER_SEED`) and read-only public JSON-RPC (`POST /api/v1/chain/rpc`). Locally (`.\start.ps1`) and on Render (`render.yaml`, `scripts/render-start.mjs`), the full Hardhat node is used unless `CLIMATE_CHAIN_CHAIN=in-process` is set.

- **Contracts**: `blockchain/scripts/export-artifacts.js` exports `gateway/chain-artifacts.json` (ABI, bytecode, and `.sol` SHA-256 hashes), validated on every gateway test run.

---

## 5d. Data Refinery — Applied AI & Research Automation

Paste any CSV (comma, semicolon, tab) or JSON array into **Data Refinery** (sidebar → *Research Tools → Data Refinery*) for deterministic, browser-local dataset preparation (`frontend/src/modules/refinery/refinery.ts`, 12 unit tests):

- ISO 8601 timestamp normalization (auto-detecting `MM/DD/YYYY` vs `DD/MM/YYYY` and merging date + time columns)
- Unit harmonization (°F/K → °C, kPa/atm/inHg/mmHg → hPa, ppb/ppt → µg/m³, km/h/mph/knots → m/s, inches → mm)
- Canonical column mapping (`timestamp`, `temperature_c`, `pm25_ugm3`, `no2_ugm3`, `wind_ms`, …)
- Exact duplicate removal + conflicting timestamp flagging
- Linear interpolation for interior numeric gaps (leaving edge gaps missing) and `1.5× IQR` outlier flagging
- Downloadable cleaned CSV with a **SHA-256 provenance digest**

---

## 6. Climate Datasets & 200-Year Provenance Catalog

Registry of 8 reference datasets ([`registry/datasets.json`](registry/datasets.json)), embedding 108 hand-keyed anchor values (35 temperature, 30 CO₂, 27 CH₄, 16 renewable share) with linear interpolation labelled `INTERPOLATED` and explicit pre-instrument data gaps:

| Dataset Identifier | Variable | Official Agency & Source | Records upstream (not stored here) | Temporal Span | Data Classification |
|---|---|---|---|:---:|---|
| `noaa-ghcn-gistemp-v4` | Surface Temp Anomaly (°C) | NOAA NCEI / NASA GISS | 1,761 | 1880–2026 | Hand-keyed reference values (interpolated where marked) |
| `law-dome-noaa-co2-combined` | Atmospheric CO₂ (ppm) | CSIRO/AAD Law Dome & NOAA Mauna Loa | 195 | 1832–2026 | Hand-keyed reference values (interpolated where marked) |
| `law-dome-noaa-ch4-combined` | Atmospheric CH₄ (ppb) | CSIRO/AAD Law Dome & NOAA GML | 186 | 1841–2026 | Hand-keyed reference values (interpolated where marked) |
| `permian-carbonmapper-ch4-plumes` | CH₄ Plume Flux (kg/hr) | Carbon Mapper / NASA JPL AVIRIS | 10,098 (60-plume sample shipped) | 2020–2024 | Calibrated Remote Sensing |
| `cpcb-india-naaqi-stations` | PM2.5 & AQI (μg/m³) | Central Pollution Control Board (CPCB), India | 83,940 (none stored here) | 2015–2026 | Observed Station Data |
| `irena-global-renewable-share` | Renewable Generation (%) | IRENA / Energy Institute | 62 | 1965–2026 | Hand-keyed reference values (interpolated where marked) |
| `redd-nature-comms-swinfield` | Deforestation Counterfactuals | Swinfield et al., Nature Comms (2026) | 1,240 (none stored here) | 2008–2024 | Research Benchmark (Zenodo) |
| `viirs-nightfire-niger-delta` | Flaring Radiant Heat (MW) | NOAA EOG / NASA VIIRS | 18,250 (675 detections over 6 days stored here) | 2020–2026 | Calibrated Satellite Pass |

### Hourly Dataset: `91,872` City-Hours (`data/climate-hourly/`)
`data/climate-hourly/` stores **91,872 hourly rows** across six cities (`Delhi`, `Chennai`, `Jodhpur`, `Chandigarh`, `Midland TX`, `Port Harcourt`; `2024-11-01` to `2026-07-31`), served at `GET /api/v1/history/hourly` with `cams_*` (Copernicus CAMS model) and `era5_*` (ECMWF ERA5 reanalysis) provenance preserved. Rebuild with `node gateway/scripts/fetch-climate-hourly.mjs`.

---

## 7. Evidence-to-Claim Trust Firewall & Benchmarks

The **Evidence-to-Claim Trust Firewall** (`gateway/trust-firewall.mjs`) enforces eight deterministic verification rules across four evidence tiers:

```text
[ Incoming Environmental Claim ]
              ↓
  CANONICAL_HASH_INTEGRITY
  SOURCE_PROVENANCE_AUTHENTICITY
  EVIDENCE_BASIS_COMPATIBILITY
  TEMPORAL_CONSISTENCY_AND_FRESHNESS
  GEOGRAPHIC_SCOPE_CONSISTENCY
  DUPLICATE_SCOPE_EXCLUSIVITY
  CONTRADICTORY_EVIDENCE_RECONCILIATION
  UNCERTAINTY_AND_SUFFICIENCY_BOUNDING
              ↓
[ ACCEPTED (eligible for local EVM anchoring) ] or [ Rejected with Audit Trace ]
```

- **v2 Sufficiency Profiles** (`gateway/claim-sufficiency.mjs`): `methane-response`, `livestock-traceability`, and `air-quality` checks (fail closed on unknown types).
- **Overlap-Safe Exclusivity**: Rejects intersecting place/period duplicates and re-wrapped evidence via normalized content fingerprints.
- **Statistical Plausibility** (`gateway/plausibility.mjs`): Quantile envelope trained on 91,872 city-hours (`0.24%` false alarm rate on 22,032 held-out test hours; routes outliers to human review without silent rejection).
- **Opt-In Enforcement Gate** (`CLIMATE_CHAIN_FIREWALL_ENFORCE=1`): Refuses unverified submissions with `HTTP 409`.

See [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md) for documented scope boundaries. Reproduce benchmarks:

```powershell
cd gateway
node --test tests/*.test.mjs
node benchmark-runner.mjs --v2
node scripts/evaluate-plausibility.mjs
node scripts/demo-trust-firewall.mjs
```

---

## 8. Smart Contracts on Local EVM

Deployed on local Hardhat EVM (`http://127.0.0.1:18545`, Chain ID `31337`):
- `EvidenceAnchor.sol`: Gas-efficient SHA-256 manifest commitment with collision prevention.
- `EnvironmentalEvidenceRegistry.sol`: Append-only evidence lifecycle registry linking corrections to parent records.
- `ClimateClaimRegistry.sol`: Locked geographic-temporal scope claiming, community challenge workflows, and unconflicted adjudication with zero token minting surface.

---

## 9. 18 Specialist Modules Across Clean Energy, Decarbonization, Supply Chains & Monitoring

All 18 modules are integrated into `frontend/src/modules` across four domain pathways supporting **BUILD 2036 Frontier 02 (Climate & Clean Energy)** + **Frontier 01 (Applied AI & Agentic Intelligence)**:
- **Renewable Energy & Grids (`Frontier 02`)**: HourSync (`hourmatch` — 24/7 clean power matching), WattCert (`gridproof` — device-hour certificates), Resilia (`grounded` — 72-hour microgrid resilience lab).
- **Carbon Markets & Decarbonization (`Frontier 02`)**: SinkGuard (`carbonshield` — REDD+ additionality), CarbonScope (`carbonlens` — Sentinel-2 biomass), UniqueCredit (`carbontwin` — double-issuance Merkle screening), ImpactGraph (`ecograph` — credit-loop graph detection), TonneTrail (`carbontrace` — spatial parcel retirements).
- **Sustainable Supply Chains (`Frontier 02`)**: AshAlert (`clearsky` — stubble-fire prevention & baler routing), DumpWatch (`junksnap` — civic waste-to-action), SupplyTrail (`rantai-3c` — corporate Scope 3 ledger).
- **Environmental Monitoring & Applied AI (`Frontier 02 × Frontier 01`)**: AirPulse (`the-vayu-project` — provenance-backed air quality), TapAlert (`teesri-shikayat` — water-safety tripwires), MethaneMend (`PLUME` — Permian Basin CH₄ plumes), TorchSight (`flarewatch` — VIIRS gas flaring), BlueTrail (`AquaQuest` — freshwater science), ClaimGuard AI (`ClimateProof-AI` — dataset schema anomaly validator), ParcelSeal (`plotlock` — stubble plot attestations).

---

## 10. Automated Tests & Build Verification

Run tests and build directly from the `BUILD 2036` root:

```powershell
npm run test:blockchain   # 19 Hardhat smart-contract tests
npm run test:gateway      # Gateway, Trust Firewall, MCP, Memory, Mission & History suites
npm run test:frontend     # 78 Vitest suites (558 tests)
npm run build             # TypeScript typecheck + Vite production bundle
```

*(Note: `project-registry.test.mjs` and the `projects/` assertion in `knowledge-index.test.mjs` require the optional local-only `projects/` folder which is excluded from version control.)*

---

## 11. Third-Party Provenance & Citations

- **REDD+ Benchmark**: Swinfield, T., et al. (2026), *Nature Communications*, 17, 2145. DOI: `10.1038/s41467-026-71552-3` (Zenodo: `10.5281/zenodo.15745712`).
- **Methane Observations**: Carbon Mapper / NASA JPL Permian Basin campaign (60-plume sample shipped).
- **Surface Temperature**: NOAA NCEI / NASA GISS GISTEMP v4 (Lenssen et al., 2019).
- **Atmospheric CO₂ & CH₄**: CSIRO/AAD Law Dome Ice Cores & NOAA GML (Tans & Keeling, 2026).
- Full attribution directory: [`docs/THIRD_PARTY_PROVENANCE.md`](docs/THIRD_PARTY_PROVENANCE.md).

---

## 12. BUILD 2036 Demo Walkthrough (5 Minutes)

1. Run `.\start.ps1` and open `http://127.0.0.1:8080`.
2. **Command Center (`Frontier 02`)**: Inspect live civic feeds (`AirPulse`, `AshAlert`, `TapAlert`, `DumpWatch`) with `LIVE` vs `SIMULATED` provenance tags, plus 24/7 clean-power and grid modules (`HourSync`, `WattCert`, `Resilia`).
3. **Engineering Memory & Autonomous Mission Studio (`Frontier 01`)**: Create a place-based mission, inspect autonomous worker readiness traces, encrypted DPAPI/AES-256-GCM memory records, and MCP copilot exports.
4. **Data Refinery & 200-Year Timeline (`Frontier 01 × Frontier 02`)**: Clean raw climate CSVs in the browser or scrub back to 1850 to verify explicit data gaps and 2024 NOAA evidence manifests.
5. **Climate Integrity Lab (`Frontier 01 Trust Firewall × Frontier 02 Proof`)**: Run the 55-case adversarial benchmark and anchor a verified evidence receipt to the local Hardhat EVM.
