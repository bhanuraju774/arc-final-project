# Python Software Maintainability — Extracted Research Data

## Source
C. W. Mukunga, J. G. Ndia, and G. M. Wambugu, “A Metrics-Based Model for
Estimating the Maintenance Effort of Python Software,” International Journal
of Software Engineering & Applications, vol. 14, no. 3, 2023.
DOI: https://doi.org/10.5121/ijsea.2023.14302

Full text:
https://repository.mut.ac.ke/handle/123456789/6403

## Contents
`mukunga_2023_python_program_metrics.csv` contains the 20-program summary
values transcribed from Table 4 of the source article.

## Columns
- `program_id`: program number in the source table.
- `system_size_metric`: source paper's system-size metric.
- `system_complexity_metric`: source paper's system-complexity metric.
- `subjective_maintainability_rating_mean`: mean subjective rating reported.
- `model_estimated_maintenance_effort`: model effort estimate reported.

## Statistics reported by the source paper
The paper reports Spearman rank correlations with subject maintainability ratings:
- Size metric: rho = 0.646, p = 0.002.
- Complexity metric: rho = 0.667, p = 0.001.
- Model maintenance effort: rho = 0.610, p = 0.004.

The article says 40 subjects rated 20 Python programs. This file contains the
20 program-level summary rows, not the individual responses from 40 subjects
or the original source code.

## Provenance and limitations
This is a secondary transcription of published summary data, not a new
dataset collected by the student. Cite the original article when using it.
The source's system-size metric is based on counts of code blocks across
classes; it is NOT lines of code and should not be relabeled as LOC or as a
direct measure of individual Python module size. The reported correlations
are associations, not evidence of causation. Check the transcription against
the original Table 4 PDF before submission.
