# L&T Energy Fabrication Planning Admin Panel

A static admin panel prototype for the Fabrication Load & Cutting Sequence Planning Application described in the BRD. It covers:

- Cubicle Block → TOP/BOTTOM → Merged Unit → Assembly Unit/Girder → Plate hierarchy visibility.
- Steel plate and grade availability, including procurement shortfall indicators.
- Load, cut, merge, and final join sequence planning views.
- IoT plate-load sequence verification events and manual override visibility.
- Role-based administration concepts for yard, cutting, QA/QC, sourcing, erection, planning, and system administrator users.

## Run locally

```bash
python3 -m http.server 4173
```

Then open <http://localhost:4173>.
