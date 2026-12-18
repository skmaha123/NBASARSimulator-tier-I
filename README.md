# NBA SAR Tier-I Score Simulator (UG Engineering)

An interactive estimator of a programme's NBA SAR score out of 1000, following the Tier-I format (GAPC v4.0, PO1–PO11).

- All 9 criteria and their sub-criteria.
- Formula-based items are calculated from raw data: 4.1–4.6, 5.1–5.5, 6.1.2.2, 6.1.5, 6.2.4–6.2.6 and 9.1. The other items are self-assessed marks.
- Live total, Y/C/W/D grade per criterion, an indicative accreditation outcome and a "where marks are lost" list.
- Upload an Excel file, change any value, and download your version as Excel.

## Files
- `index.html`: the simulator.
- `NBA_SAR_TierI_Sample_Input.xlsx`: a sample input file for an illustrative programme. Participants fill the yellow cells and upload it.

## Publish on GitHub Pages
1. Create a new public repository, e.g. `nba-sar-simulator`.
2. Upload `index.html`, `NBA_SAR_TierI_Sample_Input.xlsx`, `README.md` and `.nojekyll`.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`. Click **Save**.
4. Share `https://<your-username>.github.io/nba-sar-simulator/`.

The Excel reader (SheetJS) loads from cdnjs, so the page needs an internet connection.

## Note
This is a practice estimate. NBA evaluators award the final marks, and NBA's eligibility conditions also apply.
