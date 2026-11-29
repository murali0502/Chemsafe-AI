<div align="center">

<img src="docs/media/chemsafe-banner.svg" alt="Chemsafe AI — chemical evidence with a source trail" width="100%" />

# Chemsafe AI

**A traceable chemical flammability evidence explorer and assessment prototype.**

Search chemical records by name or CAS number, verify identity, review source-linked labels and manufacturer Safety Data Sheets (SDS), and export an assessment.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Dataset](https://img.shields.io/badge/SafeChem-32%2C211_records-14B8A6)
![Status](https://img.shields.io/badge/Status-Research_prototype-64748B)

[Features](#features) · [Walkthrough](#visual-walkthrough) · [Architecture](#architecture) · [Model evaluation](#model-evaluation) · [Run locally](#run-locally)

</div>

> [!IMPORTANT]
> **Research prototype, not a safety certification tool.** Recorded dataset labels and experimental model outputs are **not** a substitute for the current Safety Data Sheet of the exact product. Always consult qualified safety guidance.

## At a glance

| Area | Implementation |
| --- | --- |
| Data | 32,211 SafeChem records from a pinned dataset revision |
| Search | Chemical name, IUPAC name and CAS with check-digit validation |
| Evidence | Recorded liquid and solid flammability labels, source revision and product-specific SDS links |
| ML | Two scikit-learn Random Forest classifiers evaluated against a majority-class baseline |
| Exports | Downloadable PDF and CSV assessments |
| Interface | Static HTML, CSS and JavaScript with in-browser jsPDF reports |
| Deployment | Local-first. The historical Netlify deployment is being retired; this README does **not** advertise a live service. |

## Visual walkthrough

<img src="docs/media/workflow-animated.svg" alt="Workflow from search to CAS validation, SDS review, and export; moving indicators are decorative" width="100%" />

**Actual application walkthrough (60 seconds):** [Watch the recorded demo](site/walkthrough.mp4). It demonstrates a rejected CAS check digit, manufacturer product lookup, source verification, PDF export, and model evaluation.

The illustrations below explain the system; the **video is the actual interface**, not a generated or mock screenshot.

| Step | Try it locally | Expected behavior |
| --- | --- | --- |
| 1. Validate | `64-17-6` | Rejects an invalid CAS check digit |
| 2. Find | `64-17-5` or `ethanol` | Finds the ETHYL ALCOHOL source record |
| 3. Confirm SDS | Product code `A409-4` | Finds a Fisher Scientific ethanol SDS entry |
| 4. Export | Confirm the exact product and source | Downloads an assessment containing source information |
| 5. Evaluate | Open **Model results** | Shows test metrics, baselines and confusion matrices |

## Features

### 01 — Identify the right substance

- Search by **common name**, **IUPAC name**, or **CAS number**.
- Validate CAS check digits and require exact CAS matches.
- When source records sharing a CAS number disagree, require the user to choose which evidence record to use.

### 02 — Review traceable evidence

- Display the dataset revision and **recorded** flammability labels.
- Search the curated manufacturer SDS catalog using a manufacturer, product name or product code.
- Link the **specific selected product** to its manufacturer SDS rather than treating all products with the same substance name as equivalent.

### 03 — Export an assessment

- Download PDF/CSV with the chosen source record, recorded labels and manufacturer document link when available.
- Generate PDF files directly in the browser using jsPDF.
- Keep citations and source identity visible for follow-up verification.

### 04 — Explore the dataset and models

- Filter records by chemical, dataset split and recorded hazard label.
- Export matching dataset results as CSV.
- Compare models with a majority-class baseline and inspect class counts, confusion matrices and split identifier overlap.

## Architecture

<img src="docs/media/architecture.svg" alt="Pinned SafeChem revision flows through Python validation and random forest evaluation to a static browser catalog, SDS review and PDF/CSV reports" width="100%" />

**Build-time:** `prepare_data.py` validates the pinned SafeChem data; `train_model.py` trains and evaluates models; `build_netlify.py` produces a static local bundle in `netlify-dist/` (legacy script name retained for compatibility).

**Run-time:** The browser loads the generated catalog, performs interactive lookups and exports reports. No Python service is needed for the static version. A separate Streamlit implementation remains available in `app.py`.

### Repository map

```text
Chemsafe-AI/
├── app.py                     # Streamlit alternative
├── prepare_data.py            # SafeChem dataset preparation
├── safechem_data.py           # Dataset revision and CAS helpers
├── train_model.py             # Random forests and evaluation
├── build_netlify.py           # Legacy-named local static bundle generator
├── sds_catalog.json           # Curated manufacturer SDS links
├── site/                      # Browser app, case study and walkthrough video
│   ├── index.html
│   ├── app.js
│   ├── report.js
│   └── walkthrough.mp4
├── docs/media/                # README illustrations and animated flow
├── scripts/                   # SDS-link checks and Chromium smoke test
└── .github/workflows/         # Automated release checks (no deploy hook)
```

## Model evaluation

These values are the **previously documented results** on the SafeChem test split, not a new independent benchmark.

| Model | Positive labels found | Positive recall | Balanced accuracy | Assessment policy |
| --- | ---: | ---: | ---: | --- |
| Flammable liquids RF | 232 / 340 | 68.2% | 82.8% | Experimental, opt-in |
| Flammable solids RF | 0 / 29 | 0.0% | 50.0% | **Predictions withheld** |

**Why this matters:** Accuracy alone can hide failure on a minority hazard class. The solids classifier missed every recorded positive in this evaluation, so Chemsafe does not present its predictions as assessment evidence. Test metrics measure agreement with dataset labels, **not real-world chemical safety**.

Training uses molecular descriptors including molecular weight, exact mass, XLogP, TPSA and hydrogen-bond counts. Preprocessing includes median imputation; test results and class counts are generated by `train_model.py`.

## Run locally

**Prerequisites:** Python 3.11 and Node.js with npm.

### Static browser version

```bash
git clone https://github.com/murali0502/Chemsafe-AI.git
cd Chemsafe-AI

npm ci
python -m pip install -r requirements.txt
python prepare_data.py
python train_model.py
python build_netlify.py
python -m http.server 8000 --directory netlify-dist
```

Open **http://localhost:8000**.

> The generated `netlify-dist/` directory is simply a local static bundle despite its legacy name. Running these commands does not publish anything to Netlify.

### Streamlit alternative

After preparing data and training the models:

```bash
python -m streamlit run app.py
```

### Quality checks

```bash
python scripts/check_sds_links.py
npx playwright install chromium
# With the local static server running:
CHEMSAFE_TEST_URL=http://localhost:8000/ node scripts/smoke.cjs
```

On Windows PowerShell, set the smoke-test URL with `$env:CHEMSAFE_TEST_URL = "http://localhost:8000/"` and then run `node scripts/smoke.cjs`.

## Dataset and SDS provenance

- **SafeChem:** [Pinned revision](https://huggingface.co/datasets/Anonymous-07/SafeChem/tree/43fa095c6020ad0a34f2c34301e83b29aa11ce05) by Anonymous-07, distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Manufacturer SDS catalog:** `sds_catalog.json` includes a small public starter set of official Fisher Scientific PDF links. A product code, manufacturer and revision date help users confirm which document is relevant.
- Before using a Safety Data Sheet operationally, confirm its product identity, link availability and current revision with the manufacturer.

## Project decisions and limitations

1. **Identity before prediction:** reject invalid CAS numbers and expose disagreements between source records.
2. **Traceability over a black-box safety label:** carry record and SDS provenance into exported results.
3. **Evaluate before displaying ML:** withhold solids predictions because the positive class was not detected in the test split.
4. **Reproducible local demonstration:** keep the build and smoke-test workflow available without relying on a hosted demo.
5. **Explicit limitations:** this prototype is not a regulated hazard-classification or workplace-safety decision system.

## Portfolio demonstration

For a quick technical review, watch [the recorded product walkthrough](site/walkthrough.mp4), inspect [the browser UI](site/index.html) and [the model training code](train_model.py), then run the smoke test locally.

**Chemsafe AI is an engineering case study in data validation, provenance-aware UI design, ML evaluation and browser-based reporting.**
