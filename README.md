# Lead Intelligence Agent — Proof of Concept

A small Streamlit dashboard that scores life-science professional profiles using title-keyword matches related to toxicology, safety, hepatic research, in-vitro work and 3D models.

> **Maturity:** Proof of concept. The current scoring is a simple keyword-count heuristic, not a predictive model or autonomous enrichment agent. The dashboard also appends illustrative sample rows, so sample output must not be treated as verified real-world leads.

## Current functionality

- Loads a CSV from `data/linkedin_input.csv`.
- Checks that the input contains a `title` column.
- Scores titles using a fixed keyword list.
- Maps the score to a simple priority label.
- Exports the resulting table as CSV.
- Adds illustrative demo rows to demonstrate the interface.

## Input data

The expected CSV is `data/linkedin_input.csv`. The current implementation reads the `title` and `linkedin_url` columns and displays the available data. Use only data you are authorised to process; do not commit private personal data or scraped contact information.

## Local setup

```bash
git clone https://github.com/sravan-jetangula/lead-intelligence-agent.git
cd lead-intelligence-agent

python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Open http://localhost:8501.

## Limitations

- Keyword count is not a calibrated lead-conversion probability.
- The current source code does not implement PubMed API enrichment or funding-data integration despite earlier high-level descriptions.
- Sample rows are illustrative and must be separated from actual input data before using this as a business workflow.
- No verified hosted deployment or UI screenshots are currently included.

## Author

Sravan Kumar Jetangula
