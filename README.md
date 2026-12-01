# Projet RH – Power BI HR Dashboard

An HR analytics report built in **Power BI Desktop** on a dataset of 311 fictional employees.
It covers headcount, turnover, absenteeism, gender split and salaries by department.

## Report pages

### 1. Vue d'ensemble (Overview)
- KPI cards: total headcount, active employees, turnover rate, average salary, average absences
- Average salary by department
- Gender split (donut chart)
- Reasons for leaving
- Slicers: department and gender

### 2. Absentéisme & Performance
- KPI cards: average absences, average late days (last 30 days), average satisfaction, % women
- Average absences by department
- Turnover rate by department
- Average absences by performance score
- Headcount by recruitment source

## Key figures

| Headcount | Active | Turnover | Avg. salary | Avg. absences |
|---|---|---|---|---|
| 311 | 207 | 33.4 % | $69,021 | 10.2 |

## DAX measures

```DAX
Effectif Total       = COUNTROWS(HRDataset_v14)
Employés Actifs      = CALCULATE([Effectif Total], HRDataset_v14[Termd] = 0)
Départs              = CALCULATE([Effectif Total], HRDataset_v14[Termd] = 1)
Taux de Turnover     = DIVIDE([Départs], [Effectif Total])
Salaire Moyen        = AVERAGE(HRDataset_v14[Salary])
Absences Moyennes    = AVERAGE(HRDataset_v14[Absences])
% Femmes             = DIVIDE(CALCULATE([Effectif Total], HRDataset_v14[Sex] = "F"), [Effectif Total])
Retards Moyens (30j) = AVERAGE(HRDataset_v14[DaysLateLast30])
Satisfaction Moyenne = AVERAGE(HRDataset_v14[EmpSatisfaction])
```

## Data preparation (Power Query)
- Trimmed trailing spaces in text columns (for example `"M "` → `"M"` and `"Production       "` → `"Production"`)
- Parsed US-format dates (`M/d/yyyy`) with the `en-US` locale
- Converted empty termination dates to `null` (employees still active)

## How to open
1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).
2. Clone this repository.
3. Open `Projet_RH.pbip`.
4. If you cloned somewhere other than `C:\power-bI\Projet_RH`, go to **Home → Transform data → Edit parameters**
   and set **DataFolder** to the full path of this repo's `data\` folder, ending with a backslash.
5. Click **Refresh**.

The project uses the Power BI Project format (`.pbip`), so the report and the model are stored as text files
(PBIR JSON and TMDL) that can be versioned with Git.

## Dataset
[Human Resources Data Set](https://www.kaggle.com/datasets/rhuebner/human-resources-data-set) by Dr. Rich Huebner and Dr. Carla Patalano, on Kaggle.
The data is fictional. See the Kaggle page for license terms.
