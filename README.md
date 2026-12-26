# Baseline Clinical Dementia Rating and Subsequent Cognitive Performance in Older Adults

**A longitudinal study using OASIS-2**

## Overview
This project examines whether **baseline Clinical Dementia Rating (CDR)** predicts
**next-visit MMSE** in older adults, after adjusting for age and baseline MMSE.
Cohort: **n = 149** subjects from the OASIS-2 dataset.

## Key Findings

| Analysis | Result |
|---|---|
| Pearson correlation (CDR_base vs MMSE_fu) | r = −0.671, p = 8.15e-21 |
| Spearman correlation | ρ = −0.671, p = 7.22e-21 |
| Partial correlation (adjusted) | r = −0.269, p = 0.0009 |
| Adjusted OLS: CDR_base | β = −2.56 (95% CI −4.07 to −1.06), p = 0.001 |
| Adjusted OLS: MMSE_base | β = 0.81 (95% CI 0.65 to 0.98), p < 0.001 |
| Adjusted OLS: Age_base | β = 0.007, p = 0.777 (NS) |
| Model fit | R² = 0.667, Adj. R² = 0.660, F = 96.91, p = 1.80e-34 |
| Multicollinearity | VIF < 2 for all predictors |

**Interpretation:** Higher baseline CDR (greater impairment) is associated with
lower follow-up MMSE, independent of age and baseline MMSE. Baseline CDR
remains a significant predictor after adjustment.

## Repository Contents

| File | Description |
|---|---|
| `cdr_mmse_analysis.ipynb` | Full analysis notebook (data cleaning, stats, regression, diagnostics) |
| `T07_Final_Data_Science_Research_Report.pdf` | Written research report |
| `T07_Final_Presentation_CDR_Cognitive_Performance.pptx` | Presentation slides |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Git ignore rules |

## How to Run

```bash
# 1. Clone
git clone https://github.com/AYAZALI912/Baseline-Clinical-Dementia-Rating-and-Subsequent-Cognitive-Performance-in-Older-Adults.git
cd Baseline-Clinical-Dementia-Rating-and-Subsequent-Cognitive-Performance-in-Older-Adults

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch notebook
jupyter notebook cdr_mmse_analysis.ipynb
