# Cleveland Museum of Art - Analysis Run Log

- Date: 2026-12-19T23:24:48.574359+01:00
- Status: SUCCESS
- Python version: 3.14.6
- Pandas version: 3.0.3
- Input dataset: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\data\cleaned_data.csv
- Cleaning log: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\documentation\cleaning_run_log.md
- Cleaning summary: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\cleaning_summary.csv
- Output folder: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables
- Elapsed time: 6.01 seconds

## Methodological decisions

- All artwork records are included.
- Original cultural categories are preserved.
- Combined cultural labels are not split.
- Percentages use all artwork records as the denominator.
- Empty and whitespace-only metadata count as missing.
- Recorded terms such as Unknown are preserved.
- Non-missing metadata is not necessarily accurate.
- Negative numeric years are interpreted as BCE.
- Year zero requires manual review.
- Historical periods use broad analytical year ranges.
- Date ranges crossing periods are counted separately.
- Missing, incomplete and invalid dates are reported.
- Textual uncertainty detection uses selected keywords.
- Single numeric years do not guarantee historical certainty.
- No metadata is invented or modified.
- No flagged records are removed.
- No network requests are used.

## Limitations

- Museum collection patterns reflect acquisition, cataloguing and digitisation practices.
- Collection patterns do not represent global art history.
- Historical period boundaries are analytical choices.
- Metadata completeness does not establish accuracy.
- Some uncertainty may not be detected by keywords.
- Licence and cultural sensitivity require human review.
- The complete dataset is loaded into memory.
- Rounded percentages may not sum to exactly 100%.

## Processing results

```text

PRELIMINARY TESTS
Small example tests: PASSED

============================================================
STEP 1: Load and validate cleaned dataset
============================================================
FOUND: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\data\cleaned_data.csv
FOUND: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\documentation\cleaning_run_log.md
FOUND: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\cleaning_summary.csv
Cleaning log status: SUCCESS
Input SHA-256: c8f19f24faf4752dda65f9c1bc1dab0aeb746e86a0dba0f8449531429c14fc88
Loading complete cleaned dataset...
Required metadata fields: FOUND
Total records: 68,835 - VERIFIED
Total columns: 49 - VERIFIED
Exact duplicate occurrences: 0 - VERIFIED
Missing metadata cells: 1,300,934 - VERIFIED
LIMITATION: Previous cleaning log does not contain a cleaned-file fingerprint. Cleaning status and summary counts were verified, but exact file identity cannot be independently established.
First 1,000 record loading test: PASSED
id: missing=0, duplicates=0
accession_number: missing=0, duplicates=0

First five artwork records:

============================================================
STEP 2: Analyse artwork types and departments
============================================================
Recorded artwork types: 66
Recorded departments: 20

TOP 10 ARTWORK TYPES

TOP 10 DEPARTMENTS
Category totals: VERIFIED

============================================================
STEP 3: Analyse cultural categories
============================================================
Recorded cultural categories: 4,797

TOP 15 RECORDED CULTURAL CATEGORIES
Original cultural labels are preserved.
Combined cultural labels are counted as recorded categories and are not split.
Cultural category totals: VERIFIED

============================================================
STEP 4: Analyse creation dates
============================================================

HISTORICAL PERIOD DISTRIBUTION

DATE QUALITY SUMMARY
Range or uncertain date: 31,060
Single numeric year: 30,312
Cross-period date range: 7,333
Incomplete date range: 123
Year zero - review required: 7
Date records requiring review: 130
Date analysis record accounting: PASSED

============================================================
STEP 5: Evaluate metadata completeness
============================================================
Total metadata cells: 3,372,915
Missing metadata cells: 1,300,934
Non-missing metadata cells: 2,071,981
Overall metadata completeness: 61.43%

METADATA COMPLETENESS BY FIELD
Metadata cell accounting: PASSED

============================================================
STEP 6: Verify analysis results
============================================================
Artwork types: 68,835 records - PASSED
Departments: 68,835 records - PASSED
Cultural categories: 68,835 records - PASSED
Historical dates: 68,835 records - PASSED
First 1,000 records - type: PASSED
First 1,000 records - department: PASSED
First 1,000 records - culture: PASSED
First 1,000 date consistency checks: PASSED
First 1,000 missing-value checks: PASSED
Input dataset integrity: PASSED
All artwork records accounted for.
No records removed or modified.

============================================================
STEP 7: Save analysis results
============================================================
artwork_type_analysis.csv: validation PASSED
department_analysis.csv: validation PASSED
culture_analysis.csv: validation PASSED
date_analysis.csv: validation PASSED
metadata_completeness.csv: validation PASSED
SAVED: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\artwork_type_analysis.csv
SAVED: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\department_analysis.csv
SAVED: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\culture_analysis.csv
SAVED: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\date_analysis.csv
SAVED: C:\Users\MD AL AMIN\Documents\GitHub\Cleveland-Museum-of-Art-Project\results\tables\metadata_completeness.csv
Analysis tables generated: 5

FINAL ANALYSIS SUMMARY
Artwork records analysed: 68,835
Metadata fields analysed: 49
Analysis tables generated: 5
Original cleaned dataset: UNCHANGED
Final input SHA-256: c8f19f24faf4752dda65f9c1bc1dab0aeb746e86a0dba0f8449531429c14fc88

Run status: SUCCESS
Total elapsed time: 6.01 seconds
```