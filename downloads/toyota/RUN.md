# Reproduce the analysis

1. Extract this archive.
2. Open a terminal in the extracted directory.
3. Run `python -m pip install -r requirements.txt`. Python 3.11+ is recommended.
4. Run `jupyter notebook`, open `analysis.ipynb`, choose Restart Kernel and Run All.

The supplied CSV is used locally; no new scraping is necessary. The original PDF report is unchanged. The portfolio notebook was executed with the attached snapshot.
The collection example is non-executing documentation. Malformed fields are excluded from comparisons, the reference year is fixed at 2026, and the predictive section reproduces the report’s Random Forest benchmark instead of using price-derived inputs. The original dashboard is unchanged.
