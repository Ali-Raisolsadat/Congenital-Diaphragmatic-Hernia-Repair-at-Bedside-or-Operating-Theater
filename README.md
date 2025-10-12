## Congenital diaphragmatic hernia repair at the bedside or operating theater? One institute's experience in the northeast of Iran

**Authors**: Ali Khakshour<sup>[1]</sup>, Jamshid Yousefi<sup>[2]</sup>, Ali Raisolsadat<sup>[3]</sup>, Hamed Bayzii<sup>[2]</sup>, Seyed Mohammad Ali Raisolsadat<sup>[4*]</sup>

1. Clinical Research Development Unit, Akbar Hospital, Faculty of Medicine, Mashhad University of Medical Sciences, Mashhad, Iran
2. Department of Pediatrics, M.M.S.C., Islamic Azad University, Mashhad, Iran
3. MMATH in Computational Mathematics, Centre of Computational Mathematics, University of Waterloo, Canada
4. Clinical Research Development Unit, Akbar Hospital, Faculty of Medicine, Mashhad University of Medical Sciences, Mashhad, Iran
   
**Corrresponding Author**: Seyed Mohammad Ali Raisolsadat

**Contact Information**: 
- Cellphone Number: +98-9151158808     
- Telephone number: +98-513-2229094           
- Fax: +98-513-2250048
- Email: raisolsadat@iaumshms.ac.ir
- Postal Address: Arya Hospital, Golestan St., Mashhad. Iran. 


---

## Project Overview

This repository contains a script that:
- Computes descriptive statistics (mean, standard deviation) for each group and variable.
- Performs independent t-tests (Welch's) and Mann-Whitney U tests to assess statistical significance.

The script produces the following output CSV files:
- **SiO2_Test_Results.csv** – Contains summary statistics and significance tests for SpO2 measurements at multiple clinical time points (after birth, pre-operation, post-operation) for OR and Bedside groups.
- **vent_temp_stability_Test_Results.csv** – Contains descriptive statistics and test results for ventilatory parameters, body temperature changes, operation time, and the number of days in the NICU until patient stability for both groups.
- **stays_feeding_days_Test_Results.csv** – Summarizes post-operative outcomes, including hospital stay duration and time to start oral feeding, with statistical comparisons between OR and Bedside groups.
- **PO2_PCo2_Test_Results.csv** – Provides mean ± SD and statistical test results for arterial blood gas measurements (PO2 and PCO2) between OR and Bedside neonates.

---

## Abstract

**Background**: Neonates with congenital diaphragmatic hernia (CDH), transferring critically ill and unstable patients to and from the operating room carries substantial risk and may contribute to morbidity. This study aimed to evaluate the feasibility, advantages, disadvantages, and short-term outcomes of performing CDH repair within the Neonatal Intensive Care Unit (NICU) instead of the Operating Room (OR).

**Methods**: All neonates diagnosed with CDH were evaluated with all aspects, underwent repair at the bedside in the NICU. Outcomes (2020– 2024) were compared with those who underwent CDH repair in the OR during the three years preceding the program’s implementation (2017–2020).

**Results**: During the six-year study period, 16 neonates with CDH underwent surgical repair: 9 in the OR (2017–2020) and 7 in the NICU (2020–2024). There were no significant differences between demographic characteristics of the two groups and other criteria. Finally, we found significant differences in perioperative body temperature changes and total operative time (including transfer and stabilization time), favoring the NICU group.

**Conclusion**: Bedside surgical repair of CDH in the NICU is both feasible and safe. This approach is particularly beneficial for unstable, critically ill neonates who are at high risk during transport to the OR. With appropriate preparation of a dedicated procedural area and adherence to sterile technique, performing major surgical procedures like CDH repair in the NICU does not increase the risk of infection, may also reduce complications related to patient transfer. 
Keywords: Congenital Diaphragmatic Hernia, Repair, NICU

---

## Prerequisites

- Python 3.8 or higher  
- Recommended environment: [Anaconda](https://www.anaconda.com/) or [venv](https://docs.python.org/3/library/venv.html)

### Install Dependencies

```bash
Required Python Libraries
- numpy
- pandas
- scipy
- tabulate
- IPython.display
```

### How to Run

1. Download or clone this repository
2. Open the Jupyter notebook
3. The notebook will load the dataset, perform the analysis, and generate visualizations.
Results and figures are saved in the results/ folder.

Alternatively, you can download the notebook file (CDH_analysis.ipynb) directly from GitHub and run it locally using Jupyter Notebook or JupyterLab.

