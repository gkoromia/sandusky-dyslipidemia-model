---
layout: default
title: "PREVENT Calculator"
seo_title: "AHA PREVENT Risk Calculator: 10- and 30-Year ASCVD and CVD Risk"
description: "About the AHA PREVENT equations for 10-year and 30-year cardiovascular risk: required inputs and the risk categories used in the 2026 ACC/AHA guideline."
parent: Tools
nav_order: 3
version: "1.1.0"
last_updated: "2026-12-20"
---

# AHA PREVENT Risk Calculator

The Sandusky Dyslipidemia Model uses the official American Heart Association (AHA) PREVENT calculator for estimating 10-year and 30-year risk. Lipid-lowering decisions use the atherosclerotic cardiovascular disease estimate (PREVENT-ASCVD); blood pressure decisions use the total cardiovascular disease estimate (PREVENT-CVD).

{: .note }
> **Citation:** Khan SS, Matsushita K, Sang Y, et al. Development and validation of the American Heart Association's PREVENT equations. *Circulation*. 2024;149(6):e430–e449.

<div style="text-align: center; margin: 40px 0;">
  <a href="https://professional.heart.org/en/guidelines-and-statements/prevent-calculator" target="_blank" rel="noopener noreferrer"
     style="display: inline-block; padding: 16px 48px; font-size: 1.15em; font-weight: bold; background: #264653; color: white; border-radius: 8px; text-decoration: none;">
    Open AHA PREVENT Calculator →
  </a>
  <p style="margin-top: 12px; font-size: 0.9em; color: #555;">Opens on the American Heart Association website</p>
</div>

## About the PREVENT Equations

The PREVENT (Predicting Risk of CVD EVENTs) equations were developed and validated by the American Heart Association and published in *Circulation* (2024). They replace the older Pooled Cohort Equations (PCE) as the preferred risk estimation tool in the **2026 ACC/AHA/Multisociety Guidelines on the Management of Dyslipidemia**.

Key features of the PREVENT equations:

- Provides separate 10-year and 30-year estimates for **ASCVD** (PREVENT-ASCVD), **total CVD**, which adds heart failure (PREVENT-CVD), and **heart failure** (PREVENT-HF)
- Incorporates **eGFR** and **BMI** as predictors — better accounting for CKD and obesity
- Validated in diverse U.S. populations
- Does **not** require race/ethnicity as an input (unlike the PCE)

## Required Inputs

| Input | Range |
|:------|:------|
| Age | 30–79 years |
| Sex | Male / Female |
| Systolic blood pressure (mm Hg) | — |
| Total cholesterol (mg/dL) | — |
| HDL-C (mg/dL) | — |
| eGFR (mL/min/1.73 m²) | — |
| BMI (kg/m²) | — |
| Current smoker | Yes / No |
| Diabetes | Yes / No |
| On antihypertensive medication | Yes / No |
| On statin | Yes / No |

**Optional:** HbA1c (if diabetic), urine albumin-to-creatinine ratio (UACR)

## Risk Categories (2026 ACC/AHA Guidelines)

| 10-Year PREVENT-ASCVD Risk | Category | Implication |
|:-----------------------|:---------|:------------|
| < 3% | **Low** | Lifestyle modification; lipid-lowering therapy may be considered if LDL-C is 160 to 189 mg/dL or 30-year PREVENT-ASCVD risk is 10% or higher |
| 3% to < 5% | **Borderline** | Evaluate risk enhancers; shared decision-making for statin therapy |
| 5% to < 10% | **Intermediate** | Moderate-to-high intensity statin indicated; evaluate risk enhancers |
| ≥ 10% | **High** | High-intensity statin; aggressive lipid lowering |

These categories apply to adults aged 30 to 79 years without known ASCVD or subclinical atherosclerosis and with LDL-C of 70 to 189 mg/dL [3]. In adults aged 30 to 59 years with 10-year PREVENT-ASCVD risk below 3%, estimating 30-year risk is reasonable. A low estimate should not delay action in some patients; see [04 — Risk Stratification, Section 3.4]({% link clinical/04-risk-stratification.md %}#34-when-a-low-estimate-must-not-delay-action).

{: .warning }
> The PREVENT calculator estimates **population-level** risk. Final risk category assignment at The Sandusky Dyslipidemia Model integrates the PREVENT score with risk enhancers, ApoB, Lp(a), and CAC scoring per [04 — Risk Stratification]({% link clinical/04-risk-stratification.md %}).

## References

1. Khan SS, Matsushita K, Sang Y, et al. Development and validation of the American Heart Association's PREVENT equations. *Circulation*. 2024;149(6):e430–e449.
2. 2026 ACC/AHA/Multisociety Guideline on the Management of Dyslipidemia. *J Am Coll Cardiol*. 2026.
3. Khera A, Johnson HM, Shaw LJ, et al. 2026 ACC/AHA/AAFP/AANP/ACCP/ACOG/AMA/ASPC/PCNA Guideline on the Primary Prevention of Cardiovascular Disease. *J Am Coll Cardiol*. 2026;88(23S1):e3873–e3972. doi:10.1016/j.jacc.2026.08.038.
