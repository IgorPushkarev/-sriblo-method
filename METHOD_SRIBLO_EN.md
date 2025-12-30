# SRIBLO - The Ruzhytskyi Method

## System of Ranking Integrated Multi-factor Logical Evaluations

**Version 1.0 | December 30, 2025**

---

## 1. PURPOSE OF THE METHOD

The SRIBLO Method (System of Ranking Integrated Multi-factor Logical Evaluations) is designed for comprehensive evaluation and ranking of ceramic bricks, concrete blocks, and other construction materials based on multi-factor analysis of technical, economic, and operational characteristics to optimize procurement decisions in the construction industry.

The method enables objective comparison of diverse materials and suppliers, reducing subjectivity in decision-making and improving procurement efficiency.

---

## 2. CORE PRINCIPLES

### 2.1. Multi-factor Approach

Evaluation is conducted across a minimum of 15-20 parameters grouped into 4-6 main categories. This ensures comprehensive material analysis and accounts for all critical decision-making aspects.

### 2.2. Weighting Coefficients

Each parameter is assigned a weighting coefficient (from 0.1 to 1.0) depending on its criticality for a specific project. This allows the method to be adapted to specific requirements and priorities.

### 2.3. Parameter Normalization

All parameters are converted to a unified scale (0-100 points) to enable aggregation. This ensures correct comparison of heterogeneous characteristics.

### 2.4. Dynamic Adjustment

The system provides for score adjustments based on historical operational data and claims. The method is continuously improved based on accumulated experience.

---

## 3. EVALUATION STRUCTURE

### Category A: Physical-Mechanical Properties (weight 0.30)

- A1. Compressive strength (M50-M300)
- A2. Frost resistance (F25-F100)
- A3. Water absorption (%)
- A4. Thermal conductivity (W/m·°C)
- A5. Density (kg/m³)

### Category B: Economic Indicators (weight 0.25)

- B1. Unit cost
- B2. Transportation cost
- B3. Volume purchase discounts
- B4. Payment terms (deferred payment)
- B5. Seasonal price fluctuations

### Category C: Supplier Reliability (weight 0.20)

- C1. Market experience
- C2. Number of delivery failures (over 3 years)
- C3. Quality certificates availability
- C4. Customer reviews
- C5. Geographic proximity of production

### Category D: Technological Characteristics (weight 0.15)

- D1. Dimensional accuracy
- D2. Batch homogeneity
- D3. Installation convenience
- D4. Mortar compatibility

### Category E: Environmental Factors (weight 0.10)

- E1. Radioactivity
- E2. Harmful substance content
- E3. Recyclability potential

---

## 4. CALCULATION ALGORITHM

### Step 1: Primary Data Collection

All necessary data for each parameter is collected from technical documentation, certificates, commercial proposals, and other sources.

### Step 2: Parameter Normalization

```
Normalized value = (Actual - Minimum) / (Maximum - Minimum) × 100
```

Where Minimum and Maximum are determined among all options being compared.

### Step 3: Category Score Calculation

```
Category score = Σ(Parameter_i × Parameter_weight_i) / Σ(Parameter_weight_i)
```

Weighted average of all parameters within a single category.

### Step 4: Overall Index Calculation

```
SRIBLO Index = Σ(Category_score_j × Category_weight_j)
```

Final weighted score of all categories.

### Step 5: Rank Assignment

| Score | Rank | Interpretation |
|-------|------|----------------|
| 85-100 | A | Recommended for procurement |
| 70-84 | B | Acceptable with adjustments |
| 50-69 | C | Requires additional verification |
| <50 | D | Not recommended |

---

## 5. ADJUSTMENT FACTORS

### 5.1. Historical Coefficient (Kh)

Accounts for previous experience with the supplier:

```
Kh = 1 + (Number of successful deliveries - Number of problems) / 100
```

Values can range from 0.5 (many problems) to 1.5 (excellent collaboration history).

### 5.2. Urgency Coefficient (Ku)

For urgent needs, the weight of availability and delivery speed parameters increases:

```
Ku = 1.0 (standard mode) to 1.5 (critical urgency)
```

### 5.3. Volume Coefficient (Kv)

For large procurement volumes, priorities shift:

```
Kv = log10(Volume_m³) / 2
```

Larger volumes give greater weight to economic factors.

---

## 6. APPLICATION RESULT

Final score according to the SRIBLO Method:

```
SI_final = SI × Kh × Ku × Kv
```

The result contains three components:

1. Numerical value (0-150 points) - quantitative assessment
2. Quality category (A/B/C/D) - qualitative classification
3. Text recommendation - specific actions for decision-making

---

## 7. APPLICATION EXAMPLE

### Evaluation of standard brick M100 F50:

| Parameter | Value | Norm. | Weight | Score |
|-----------|-------|-------|--------|-------|
| Strength | M100 | 60 | 0.35 | 21.0 |
| Frost resistance | F50 | 50 | 0.25 | 12.5 |
| Price | 8.5 UAH | 75 | 0.40 | 30.0 |
| **CATEGORY A** | | | | **63.5** |

*(Similar calculations are performed for categories B, C, D, E)*

### Final Result:

- **Overall Index:** 72.3 (Rank B)
- **Recommendation:** Acceptable for procurement subject to verification of quality certificates and clarification of delivery terms

---

## 8. LIMITATIONS AND DISCLAIMERS

- The method does not account for force majeure circumstances that may affect deliveries
- Requires regular updating of weighting coefficients according to market conditions
- The result is a recommendation for decision-making, not a directive
- Applicable exclusively to ceramic bricks and concrete blocks of standard dimensions
- Requires availability of reliable source data for all parameters
- Does not replace professional expertise but complements it with quantitative analysis

---

## CONCLUSION

The SRIBLO Method provides a systematic, objective, and reproducible approach to evaluating construction materials. Its application enables optimization of procurement processes, risk reduction, and improved decision-making quality based on comprehensive analysis of technical, economic, and organizational factors.

---

**© 2025 Ruzhytskyi Ihor Hennadiiovych. All rights reserved.**

**Version:** 1.0  
**Date:** December 30, 2025  
**Location:** Kyiv, Ukraine

Use of the method without written permission from the author is prohibited.
