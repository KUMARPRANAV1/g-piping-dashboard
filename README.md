# AG Piping Front Analysis Dashboard

A single-page web dashboard for above-ground (AG) piping work-front analysis: front available vs hold, hold reasons, fabrication and erection progress, and the workable front balance by subcontractor.

## How to use

1. Open the website.
2. Click **Choose Excel file** (or drag and drop) and select your `AG_PIPING_FRONT_ANALYSIS_DASHBOARD.xlsx`.
3. The dashboard detects the sheet, the header row and the columns. If any column is wrong, open **Sheet & column mapping** and correct it.
4. Use the filters (Unit, Area, Subcontractor, Status, Hold reason, Search) and switch between **Inch-dia** and **ISO count**.
5. Export the filtered rows to CSV or Excel, or print or save the page as a PDF.

The Excel file is read **only in your browser**. Nothing is uploaded to any server.

## Columns it understands

| Field | Example header names |
|---|---|
| Unit / Plant | Unit, Plant, Unit No, Facility. Also found from values: OSBL-1, OSBL-2, PVC-1, VCM-1, GCU |
| Area / CWA | CWA, Area, Zone, Sub Area |
| Subcontractor | Agency, Contractor, Subcon |
| Line number | Line No, Line Number |
| ISO number | ISO No, Isometric No, Drawing |
| Size | Size, NPS |
| Scope inch-dia | Total ID, Total Inch Dia, Scope ID |
| Front available inch-dia | Front Available ID, Front ID |
| Fabricated inch-dia | Fabricated ID, Fab ID |
| Erected inch-dia | Erected ID, Erection ID |
| Front status | Status, Front Status |
| Hold reason | Hold Reason, Constraint, Remarks |

If your sheet uses other names, map them by hand. The **Custom analysis** section can group by any column.

## Hosting on GitHub Pages

Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**. The site will be live at `https://<username>.github.io/<repo-name>/`.
