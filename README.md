# Sales Analytics Dashboard

This repository contains a complete, ready-to-upload project to GitHub:
- Sample sales dataset (`data/sales_data.csv`)
- A Streamlit dashboard app (`app/streamlit_app.py`) with interactive visualizations
- Supporting modules in `src/` for data processing and plotting
- Two example PNG visualizations under `assets/`
- `requirements.txt` for easy installation

## How to run locally

1. (Optional) Create and activate a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
.venv\Scripts\activate    # Windows
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the Streamlit app:
```bash
streamlit run app/streamlit_app.py
```

This app reads `data/sales_data.csv` and provides filters and interactive charts.

## Project structure

```
sales-analytics-dashboard/
├── app/
│   └── streamlit_app.py
├── data/
│   └── sales_data.csv
├── src/
│   ├── data_processing.py
│   └── visualization.py
├── assets/
│   ├── revenue_over_time.png
│   └── revenue_by_region.png
├── requirements.txt
└── README.md
```

## Notes

- The sample dataset is synthetic and intended for demo and learning purposes.
- The Streamlit app uses Plotly for interactive charts and Matplotlib PNGs for static examples.
