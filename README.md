# COVID-19 Healthcare Capacity & Epidemiological Dashboard (CCS3133)

**Course:** CCS3133 Information Visualisation (Semester 1, Year 3)  
**Authors:** Abdulkarem Abubakar Ajogal (AIU24102323) & Htet Htet Nweni Kyaw (AIU24102182)  
**Live Interactive Dashboard:** https://info-vis-project-dvvoqrl9m6trhhktbhytll.streamlit.app/  
**GitHub Repository:** https://github.com/Abdulkarem-04/info-vis-project

## Project Files Included
* `app.py`: Interactive Streamlit web dashboard containing all 6 Plotly visualizations, 4 navigation tabs, 4 KPI cards, and 3 reactive sidebar filters.
* `owdc19.ipynb`: End-to-end Jupyter Notebook covering the Asian Data Sparsity Audit, pre-processing, precision imputation, IQR outlier validation, EDA, and visualization prototyping.
* `covid_cleaned.csv`: Final cleaned and aligned dataset (3,660 balanced records across Israel, Japan, Malaysia, and South Korea from 2020-09-01 to 2023-03-04).
* `requirements.txt`: Required Python libraries (`streamlit`, `pandas`, `plotly`).

*Note on Raw Dataset:* The original raw Our World in Data CSV (`owid-covid-data.csv`, 91.89 MB) is omitted from this archive due to email attachment size limits and is accessible via Kaggle (linked in the submitted report). All notebook cell outputs are preserved inside `owdc19.ipynb`, and `app.py` runs directly off the included `covid_cleaned.csv`.

## Quick Start: Running the Dashboard Locally
1. Extract all files into the same folder and open a terminal inside that folder.
2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch the interactive dashboard:
   ```bash
   streamlit run app.py
   ```
*(Alternatively, the live deployed version can be explored immediately without local setup at the Streamlit Cloud link above.)*
