# Global-Nuclear-Energy-Analysis
Global nuclear Energy trends analysis (1965-2025) using Advanced Excel.
Project Dashboard
![Dashboard Screenshot](Screenshot%202026-06-04%20151918.png)
##  Data Cleaning & Preparation

The raw dataset was fully cleaned and validated before visualization:

* **Formatting:** Converted GDP figures from scientific notation (`E+15`) to standard integers.
* **Missing Data:** Replaced all empty cells and corrupted text placeholders (`'qq'`) with `0`.
* **Data Audit:** Used `=COUNTBLANK()` to verify zero remaining blanks and confirmed **no duplicate rows** exist.
* **Logic Check:** Verified timeline constraints (**1965–2025**) and ensured no percentage share exceeded $100\%$.

---

## Methodology & Dashboard

* **Backend:** Built structured Pivot Tables on a separate `Pivot_Tables` sheet to aggregate total nuclear electricity by **Country** and **Year**.
* **Frontend:** Designed a clean, presentation-ready `Dashboard` with a consistent green theme, removing gridlines for a modern corporate look.
