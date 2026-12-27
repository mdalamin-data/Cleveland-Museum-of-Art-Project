# Cleveland Museum of Art – Computational Cultural Heritage

## Project Overview

This academic project explores the Cleveland Museum of Art Open Access collection using computational thinking, AI-assisted Python programming, metadata analysis and data visualisation.

- **Author:** MD AL AMIN
- **University:** TU Darmstadt
- **Course:** Computational Thinking for Cultural Heritage in the Age of AI
- **Pathways:** 2 and 3
- **Presentation:** 20 January 2027

## Research Question

How can computational thinking and AI-assisted methods help us identify collection patterns and evaluate metadata quality in digital cultural heritage collections?

## Research Objectives

- Inspect the structure and quality of museum collection metadata.
- Identify patterns in artwork types, departments, cultural categories and historical periods.
- Evaluate metadata completeness and potential data-quality issues.
- Apply AI-assisted computational methods with human supervision.
- Develop data visualisations and critically evaluate their results.

## Data Source and Licence

- **Institution:** Cleveland Museum of Art
- **Dataset:** [Open Access Collection](https://github.com/ClevelandMuseumArt/openaccess)
- **Licence:** [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
- **Artwork records:** 68,835
- **Metadata fields:** 49

Artwork-specific rights and third-party materials must be checked separately. The original collection metadata is preserved throughout the analytical workflow.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- JupyterLab
- Anaconda
- ChatGPT
- GitHub and GitHub Desktop

## Project Workflow

1. Dataset inspection
2. Human verification
3. Data cleaning
4. Computational analysis
5. Data visualisation
6. Evaluation and reflection
7. Final project presentation

## Repository Structure

| Folder | Description |
|---|---|
| `data/` | Dataset inspection results and associated tables |
| `notebooks/` | Python computational workflows |
| `documentation/` | Computational methods, AI usage and run logs |
| `results/charts/` | Data visualisations |
| `results/tables/` | Computational analysis results |
| `LICENSE/` | Dataset licence and data rights documentation |

## Key Research Findings

| Indicator | Result |
|---|---:|
| Artwork records | 68,835 |
| Metadata fields | 49 |
| Exact duplicate records | 0 |
| Overall metadata completeness | 61.43% |
| Missing metadata cells | 38.57% |
| Records flagged for human review | 1,195 |
| Most frequent artwork type | Print (20,240) |
| Largest museum department | Prints (21,119) |
| Distinct recorded cultural labels | 4,797 |
| Most frequent cultural label | America (18,557) |
| Largest analytical year group | 1900–1999 (25,797) |

The results demonstrate how computational methods can reveal collection patterns and identify metadata gaps. However, these patterns describe the museum's recorded collection rather than global artistic or cultural production.

## Data Visualisations

### Artwork Types

![Artwork Types](results/charts/artwork_types.png)

### Cultural Categories

![Cultural Categories](results/charts/cultural_categories.png)

### Museum Department Distribution

![Museum Departments](results/charts/departments.png)

### Historical Periods and Date Uncertainty

![Historical Periods](results/charts/historical_periods.png)

### Metadata Completeness

![Metadata Completeness](results/charts/metadata_completeness.png)

## AI Use and Human Contribution

ChatGPT assisted with structured prompting, Python code generation, debugging, computational analysis and documentation.

Human responsibilities included:

- Defining the research question and objectives.
- Selecting the dataset and analytical methods.
- Reviewing AI-generated code.
- Approving data-cleaning decisions.
- Evaluating computational outputs.
- Interpreting findings within their cultural heritage context.

AI-generated outputs are not treated as independently authoritative.

## Verification and Quality Assurance

The workflow incorporates checks for:

- Dataset structure and record counts.
- Duplicate records.
- Missing metadata.
- Inconsistent or uncertain values.
- Potentially sensitive cultural information.
- Consistency between analysis tables and visualisations.

The cleaning summary confirms that the number of records, fields and missing metadata cells remained unchanged.

Flagged records represent potential cases requiring human review, rather than confirmed errors.

## Reproducibility

To reproduce the analysis:

1. Clone this GitHub repository.
2. Download the original dataset from the Cleveland Museum of Art Open Access repository.
3. Install Python, Pandas, Matplotlib and JupyterLab.
4. Update the dataset file paths in the notebooks.
5. Execute the notebooks in the following order:

   - `01_dataset_inspection.ipynb`
   - `02_data_cleaning.ipynb`
   - `03_computational_analysis.ipynb`
   - `04_data_visualisation.ipynb`

6. Review the generated tables, charts and run logs.

Results may differ if a newer version of the museum dataset is used.

## Ethics and Limitations

This project recognises the following limitations:

- Missing and incomplete metadata.
- Institutional collection and cataloguing bias.
- Uncertain historical dates.
- Differences in cultural classification.
- Potential errors in AI-generated code.
- Copyright and cultural sensitivity considerations.

Original cultural labels and uncertain dates are preserved to avoid introducing unsupported historical interpretations.

## Future Improvements

- Extend manual verification of flagged records.
- Improve the evaluation of missing and optional metadata fields.
- Explore culturally responsible metadata standardisation.
- Develop additional interactive visualisations.
- Improve workflow reproducibility and AI process documentation.

## Conclusion

Computational thinking and AI-assisted methods provide valuable opportunities for exploring digital cultural heritage collections.

Nevertheless, reliable interpretation requires transparent computational workflows, human verification, critical evaluation and awareness of cultural and ethical limitations.

## Acknowledgements

The Cleveland Museum of Art is acknowledged for providing its Open Access collection metadata.

This independent academic project was developed at TU Darmstadt.