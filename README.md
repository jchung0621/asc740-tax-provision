# ASC 740 Corporate Tax Provision Model

A fully-linked, six-sheet Excel model simulating a corporate income tax provision under ASC 740 (FASB Codification) and ASU 2023-09 disclosure requirements, built on a hypothetical technology company (TechCorp Industries Inc.) with $125M in FY2024 pretax income.

---

## Overview

ASC 740 governs how public and private companies account for income taxes in their GAAP financial statements. The provision consists of two components — current tax expense (taxes owed today) and deferred tax expense (future tax consequences of timing differences) — and must be reconciled from the statutory federal rate to the actual effective rate in the financial statement footnotes.

This model replicates the core workpapers a Big 4 tax associate builds every quarter.

## Model Structure

| Sheet | Description |
|-------|-------------|
| Cover | Model overview, color coding legend, key assumptions summary |
| Assumptions | All hardcoded inputs — pretax income, tax rates, temporary and permanent differences |
| Current Tax | Taxable income computation → gross federal tax → credits → net current expense |
| Deferred Tax | Deferred tax assets and liabilities, tax-effected at the combined rate |
| Rate Reconciliation | ASU 2023-09 ETR bridge from 21% statutory to actual effective rate |
| Tax Provision Summary | Total provision roll-up, key metrics, and draft ASC 740 footnote disclosure |

## Key Model Features

**Current tax computation**
- Pretax book income adjusted for temporary and permanent differences to arrive at federal taxable income
- NOL carryforward utilization schedule
- R&D tax credit (IRC §41) reducing current federal tax
- Separate federal (21%) and state (6% blended) current tax computation

**Deferred tax schedule**
- 4 deferred tax assets: warranty reserve accrual, stock-based compensation (exercise-date deduction), §174 R&D capitalization (5-year amortization), NOL carryforward
- 2 deferred tax liabilities: MACRS accelerated depreciation vs. straight-line book depreciation, deferred subscription revenue
- All positions tax-effected at the combined 27% statutory rate

**Rate reconciliation (ASU 2023-09)**
- Bridges 21.0% federal statutory rate to actual effective rate
- Separately quantifies: state taxes, R&D credits, §162(m) executive compensation limit, tax-exempt interest, stock-based compensation excess deductions, meals & entertainment disallowance
- Both dollar and percentage columns for each fiscal year

**Three-year model (FY2022–FY2024)**
- All sheets linked dynamically — change an assumption on Sheet 2 and every downstream calculation updates automatically
- Year-over-year change column on the summary sheet

## Color Coding (Industry Standard)

| Color | Meaning |
|-------|---------|
| Blue text | Hardcoded inputs — cells you can change |
| Black text | Formulas and calculations — do not override |
| Green text | Cross-sheet links pulling from other tabs |
| Amber background | Key assumptions requiring review |
| Red text | Deferred tax liabilities and items reducing tax |

## Sample Output — FY2024

| Metric | Value |
|--------|-------|
| Pretax book income | $125,000,000 |
| Federal taxable income | ~$131,850,000 |
| Current federal tax expense | ~$25,889,000 |
| Current state tax expense | ~$7,911,000 |
| Net deferred tax expense | ~$3,650,000 |
| Total income tax provision | ~$37,450,000 |
| Effective tax rate | ~29.9% |
| Federal statutory rate | 21.0% |

## Tax Concepts Demonstrated

- Book-tax temporary differences and their reversal patterns
- MACRS accelerated depreciation creating deferred tax liabilities (ties to depreciation optimization project)
- §174 R&D capitalization (mandatory post-TCJA 2017) creating deferred tax assets
- §162(m) $1M executive compensation deduction limitation
- IRC §41 R&D tax credit mechanics
- ASU 2023-09 effective tax rate reconciliation format (effective for public companies FY2025)
- ASC 740 footnote disclosure drafting

## Regulatory References

| Reference | Description |
|-----------|-------------|
| ASC 740 | FASB Codification — Income Taxes |
| ASU 2023-09 | Updated ETR reconciliation disclosure requirements |
| IRC §11 | Federal corporate income tax rate (21%) |
| IRC §41 | Research and development tax credit |
| IRC §162(m) | Executive compensation deduction limitation ($1M cap) |
| IRC §174 | R&D capitalization and amortization (post-TCJA) |
| IRC §382 | NOL carryforward limitations |

## Usage

Download `ASC740_Tax_Provision_Model_JasonChung.xlsx` and open in Microsoft Excel or Google Sheets. All inputs are on the **Assumptions** sheet in blue. Changing any blue cell will flow through all six sheets automatically.

---

Built by Jason Chung · UCLA Statistics & Data Science  
*For educational purposes. Based on a hypothetical company. Not tax advice.*
