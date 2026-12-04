# A Comparative Review of Two Research Papers on Numerical Methods for Ordinary Differential Equations

**Author:** Maleeha Zaheer
**University:** Government College Women University Faisalabad
**Program:** BS Mathematics
**Date:** October 2026

## About this project

Many ordinary differential equations (ODEs) cannot be solved exactly, so numerical methods are used to find approximate solutions. This project is a comparative review of two published research papers on this topic:

1. *A comparative exploration on different numerical methods for solving ordinary differential equations* (Arefin, Gain, Karim, and Hossain, 2020)
2. *Comparison of the selected methods used for solving the ordinary differential equations and their systems* (Hetmaniok and Pleszczyński, 2022)

The two papers are compared on the same criteria: methods, test problems, step size, error measure, software, main findings and limitations.

## What is in this repository

| File | Description |
| --- | --- |
| `ODE_Comparative_Review_Two_Papers.docx` | The full review article (Word) |
| `ODE_Comparative_Review_Two_Papers.pdf` | The same article as a PDF |
| `ODE_Excel_Check.xlsx` | An MS Excel check of Example 1 from the first paper, with step sizes h = 0.2, 0.1, 0.05 and 0.025 |

## Main points

- The first paper shows that RK4 is the most accurate of Euler, Modified Euler and RK4, but it uses only one step size and two simple problems.
- The second paper shows that the Differential Transformation Method (DTM) can solve problems that RK4 cannot be applied to directly, but it reports errors mainly in graphs.
- The Excel check repeats Example 1 of the first paper with several step sizes. It matches the values printed in the paper, and it shows the orders of the methods (about 1, 2 and 4) and that RK4 is the most accurate for the same amount of work.

## How to use the Excel file

Each sheet (Step 0.2, Step 0.1, Step 0.05, Step 0.025) solves the problem with Euler, Modified Euler (Heun) and RK4 using Excel formulas. The Summary sheet shows the maximum errors and the observed orders. The step size h is the only input (blue cell), so the sheet recalculates if it is changed.

## Notes

- This is an individual project.
- An AI assistant (Claude) helped with writing and organizing the article and with building the Excel workbook. The author checked the calculations.
- The two original papers are not included here because they are copyrighted. Please use the paper names above to find them.
