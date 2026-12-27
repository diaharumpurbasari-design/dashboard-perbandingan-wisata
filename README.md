# Dashboard Perbandingan Pariwisata — Desa Wae Rebo vs Taman Nasional Komodo

An interactive **Python & Streamlit** data analytics dashboard comparing tourist reviews, spatial mapping, network relationships, and key discussion themes between **Desa Wae Rebo** and **Taman Nasional Komodo** (East Nusa Tenggara, Indonesia).

## Key Features

- **Interactive Comparison Dashboard**: Multi-section sidebar navigation with clean metrics, charts, and comparative visual insights.
- **Interactive Maps (`Folium` + `streamlit-folium`)**: Geographic visualization of tourism destinations.
- **Rich Visual Analytics (`Plotly`, `Matplotlib`, `Seaborn`)**: Interactive comparison charts and statistical breakdowns.
- **Text & Network Exploration (`WordCloud`, `NetworkX`, `Scikit-Learn`)**: Keyword clouds and co-occurrence network visualizations derived from structured analytics data (`dashboard_data.json`).

## Tech Stack

- **Framework**: Streamlit
- **Data & ML**: Pandas, NumPy, Scikit-Learn
- **Visualization & Maps**: Plotly, Folium, Matplotlib, Seaborn, WordCloud, NetworkX

## Project Structure

```text
dashboard-perbandingan-wisata/
├── .streamlit/config.toml     # Custom Streamlit theme configuration
├── app.py                     # Main interactive Streamlit dashboard app
├── dashboard_data.json        # Precomputed tourism analytics dataset
├── requirements.txt           # Python dependencies
└── .gitignore
```

## Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

---
Developed by **Dia Harum Purbasari** · Universitas Budi Luhur
