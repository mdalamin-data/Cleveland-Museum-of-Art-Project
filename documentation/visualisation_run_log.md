# Cleveland Museum of Art - Visualisation Run Log

- Date: 2026-12-19T23:35:01.526467+01:00
- Status: SUCCESS
- Python: 3.14.6
- Pandas: 3.0.3
- Matplotlib: 3.11.0
- Input folder: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables
- Output folder: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\charts
- Analysis log: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\documentation\analysis_run_log.md
- Resolution: 300 DPI
- Elapsed time: 9.66 seconds

## Visualisation decisions

- Horizontal bar chart for artwork types.
- Doughnut chart for departments.
- Lollipop chart for cultural categories.
- Stacked column chart for creation dates.
- Heatmap for metadata completeness.
- Top 10 artwork types and top 15 cultural categories.
- Seven largest departments displayed individually.
- Remaining recorded categories grouped transparently.
- Missing metadata reported separately.
- All artwork records accounted for.
- Original metadata labels preserved.

## Limitations

- Collection patterns do not represent global art history.
- Metadata completeness does not establish accuracy.
- Date uncertainty categories follow Stage 04.
- Some date statuses are grouped for visual readability.
- Historical year groups have unequal durations.
- Percentages may differ slightly due to rounding.
- Input tables are checked for consistency, not independently reconstructed from the cleaned dataset.
- Human review of charts remains necessary.

## Input files

- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\artwork_type_analysis.csv
- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\department_analysis.csv
- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\culture_analysis.csv
- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\date_analysis.csv
- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\metadata_completeness.csv

## Output files

- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\charts\artwork_types.png
- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\charts\departments.png
- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\charts\cultural_categories.png
- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\charts\historical_periods.png
- C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\charts\metadata_completeness.png

## Processing results

```text
type: other recorded=3, missing=2
Preliminary grouping tests: PASSED

============================================================
STEP 1: Load and validate analysis tables
============================================================
FOUND: artwork_type_analysis.csv
FOUND: department_analysis.csv
FOUND: culture_analysis.csv
FOUND: date_analysis.csv
FOUND: metadata_completeness.csv
FOUND: analysis_run_log.md
Analysis status: SUCCESS
types: 68,835 records - VERIFIED
departments: 68,835 records - VERIFIED
cultures: 68,835 records - VERIFIED
dates: 68,835 records - VERIFIED
Total artwork records: 68,835
Input validation: PASSED

============================================================
STEP 2: Artwork type distribution
============================================================
type: other recorded=12,270, missing=0
SAVED: artwork_types.png | 3574 x 2396 pixels | 300 DPI

============================================================
STEP 3: Museum department distribution
============================================================
department: other recorded=13,119, missing=0
SAVED: departments.png | 3650 x 2361 pixels | 300 DPI

============================================================
STEP 4: Recorded cultural categories
============================================================
culture: other recorded=27,803, missing=0
SAVED: cultural_categories.png | 3871 x 3109 pixels | 300 DPI

============================================================
STEP 5: Historical periods and date uncertainty
============================================================
SAVED: historical_periods.png | 4174 x 2396 pixels | 300 DPI

============================================================
STEP 6: Metadata completeness
============================================================
Overall metadata completeness: 61.43%
Metadata fields visualised: 49
SAVED: metadata_completeness.png | 2680 x 5114 pixels | 300 DPI

============================================================
STEP 7: Verify visualisation outputs
============================================================
Image verified: artwork_types.png
Image verified: departments.png
Image verified: cultural_categories.png
Image verified: historical_periods.png
Image verified: metadata_completeness.png
Input unchanged: artwork_type_analysis.csv
Input unchanged: department_analysis.csv
Input unchanged: culture_analysis.csv
Input unchanged: date_analysis.csv
Input unchanged: metadata_completeness.csv
Input unchanged: analysis_run_log.md
Chart validation: PASSED
Input file integrity: PASSED
Five visualisations generated successfully.

FINAL SUMMARY
Run status: SUCCESS
Charts generated: 5
Elapsed time: 9.66 seconds
```