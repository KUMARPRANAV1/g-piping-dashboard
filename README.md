# AG Piping Front Analysis Dashboard

A single-page web dashboard for above-ground (AG) piping work-front analysis: front available vs hold, hold reasons, fabrication and erection progress, and the workable front balance by subcontractor.

## Who can upload

- **Viewers** (anyone with the link) see the dashboard with the latest published data. They get no upload option.
- **Admins** (only people with write access to this GitHub repo) click **🔒 Admin login** at the bottom of the page, paste their GitHub token, load the Excel and click **⬆ Publish to website**. The data is saved to `data.json` in this repo, and everyone sees it within 1–2 minutes.

To allow exactly 2 people: the repo owner plus **one collaborator** (Settings → Collaborators → Add people). Nobody else can publish.

### Admin token (one time per admin)
GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token →
Repository access: *Only select repositories* → `g-piping-dashboard` → Permissions → Repository → **Contents: Read and write** → Generate.

## How to use (admin)

1. Open the website and log in as admin.
2. Click **Choose Excel file** and select `AG_PIPING_FRONT_ANALYSIS_DASHBOARD.xlsx`.
3. The sheet, header row and columns are detected automatically. Fix anything wrong under **Sheet & column mapping**.
4. Click **Publish to website**.

> ⚠ `data.json` sits in the repo. If the repo is **public**, anyone on the internet can read that data.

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
