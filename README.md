# Strategic Analytics for EV Charging Infrastructure in Ireland

**Module:** Strategic Thinking (Higher Diploma in Data Analytics for Business)  
**Institution:** CCT College Dublin  
**Lecturer:** Taufique Ahmed (`tahmed1986`)  
**Author:** Sujita Singh (sba26094)  
**Current phase:** CA2 – Data Understanding and Data Preparation (CRISP-DM)

## Project overview
This project estimates where public EV charging is under most pressure across the 26 counties of Ireland and prepares the data for a forecasting model in Semester 2.

## Data sources
All sources are open data (CC BY 4.0).

| Table | Content | Use |
|---|---|---|
| [TTM02](https://data.cso.ie/table/TTM02) | Licensed vehicles by county, month and fuel | EV stock and growth |
| [PCIEV03](https://data.cso.ie/table/PCIEV03) | Public and fast charging points by county | Charging supply |
| [ESB EV charging network](https://data.gov.ie/dataset/esb-ev-public-charging-network) | Site coordinates and power | Spatial analysis |
| [SAP2022T6T1CTY](https://data.cso.ie/table/SAP2022T6T1CTY) | Households by type of accommodation | Apartment share |
| [THA18](https://data.cso.ie/table/THA18) | Average km per private car | Demand estimate |
| [RAA02](https://data.cso.ie/table/RAA02) | Disposable income per person | Adoption analysis |
| [TEA30](https://data.cso.ie/table/TEA30), [PCIEV01](https://data.cso.ie/table/PCIEV01) | EU member-state figures | National context only |

**Change from CA1:** TEA30 and PCIEV01 do not contain county data, so TTM02 and PCIEV03 replaced them.

## Files
| File | Content |
|---|---|
| `sba26094_CA2_Strategic_Thinking_Report.docx` | CA2 report |
| `sba26094_CA2_EV_Charging_EDA.ipynb` | Cleaning, EDA, statistics, feature engineering and validation design |
| `EV_Raw_Data.xlsx` | Raw extracts, with a README sheet listing sources and dates |
| `EV_County_Features.csv` | Output: one row per county (26 rows) |
| `EV_County_Month_Panel.csv` | Output: one row per county and month (598 rows) |

## How to run
1. Put `EV_Raw_Data.xlsx` in the same folder as the notebook.
2. Open the notebook from Anaconda Navigator (Jupyter Notebook or JupyterLab).
3. Choose **Kernel > Restart & Run All**. No extra packages are needed.
