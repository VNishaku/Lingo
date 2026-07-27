# DEA Efficiency Analysis for Colleges

## Project Overview
This project applies Data Envelopment Analysis (DEA) to evaluate the academic and operational efficiency of 10 colleges (decision-making units, or DMUs). The analysis uses a CCR output-oriented multiplier model to assess how effectively each college converts inputs into outputs.

## Objective
The goal is to identify which colleges are operating efficiently, which are close to the efficiency frontier, and which need targeted improvement.

## Data Description
### Inputs
- Input_Faculty: Total number of faculty members
- Input_Budget: Annual financial allocation (in ₹ units)
- Input_Staff: Administrative and support staff count

### Outputs
- Output_GradRate: Graduation rate
- Output_Research: Research productivity index
- Output_Placement: Placement rate within 6 months
- Output_StudentSat: Average student satisfaction score
- Output_IndustryTie: Industry partnership score

### Dataset Summary
The dataset is stored in [DEA_College_Data.csv](DEA_College_Data.csv) and contains 10 colleges with 3 inputs and 5 outputs.

## Methodology
A CCR output-oriented DEA model was used with constant returns to scale (CRS). For each college, the model maximizes the efficiency score while satisfying input and output constraints.

## Key Findings
- 7 out of 10 colleges are fully efficient.
- 2 colleges are marginally inefficient.
- 1 college is clearly below the frontier and needs improvement.
- Placement, research, and graduation rate are the strongest output drivers.
- Faculty and staff management are the most influential inputs.

## Results Summary
| College | Efficiency Score | Status |
|---|---:|---|
| C1 | 1.0000 | Efficient |
| C2 | 0.9886 | Marginally inefficient |
| C3 | 1.0000 | Efficient |
| C4 | 1.0000 | Efficient |
| C5 | 1.0000 | Efficient |
| C6 | 1.0000 | Efficient |
| C7 | 1.0000 | Efficient |
| C8 | 0.9932 | Marginally inefficient |
| C9 | 1.0000 | Efficient |
| C10 | 0.9693 | Inefficient |

## Interpretation
The efficient colleges can serve as benchmarks for others. The colleges near the frontier mainly need targeted improvements in placement performance, industry partnerships, and student support. The least efficient college would benefit from a structured improvement plan focused on graduation outcomes, placement success, and staff optimization.

## Project Files
- [README.md](README.md): Project summary and instructions
- [DEA_College_Data.csv](DEA_College_Data.csv): Source dataset
- Lingo1.lg4 to Lingo10.lg4: LINGO model files for the 10 colleges


## Notes
This README is intended to give a concise overview of the DEA project. The full analysis and interpretation can be expanded further in a formal report or presentation.

