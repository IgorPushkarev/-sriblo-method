# SRIBLO (SRIBLO)

## System of Ranking Integrated Multi-factor Logical Evaluations

**The Ruzhytskyi Method**

---

## 📋 General Information

- **Version:** 1.0
- **Development Date:** December 30, 2025
- **Author:** Ruzhytskyi Ihor Hennadiiovych
- **Development Location:** Kyiv, Ukraine

---

## 🎯 Purpose

The SRIBLO Method is designed for comprehensive evaluation and ranking of objects based on multi-factor analysis of technical, economic, and operational characteristics.

The method enables objective comparison of diverse objects, reducing subjectivity in decision-making and improving the efficiency of selecting optimal options.

---

## 🔑 Key Principles

1. **Multi-factor Approach** - evaluation across 15-20 parameters
2. **Weighting Coefficients** - adaptation to specific requirements
3. **Parameter Normalization** - unified 0-100 point scale
4. **Dynamic Adjustment** - continuous improvement based on experience

---

## 📊 Evaluation Structure

The method includes 5 main evaluation categories:

- **Category A** - Technical characteristics (weight 0.30)
- **Category B** - Economic indicators (weight 0.25)
- **Category C** - Supplier reliability (weight 0.20)
- **Category D** - Technological parameters (weight 0.15)
- **Category E** - Environmental factors (weight 0.10)

---

## 🧮 Calculation Algorithm

```
Step 1: Primary data collection
Step 2: Parameter normalization
        Normalized value = (Actual - Minimum) / (Maximum - Minimum) × 100

Step 3: Category score calculation
        Category score = Σ(Parameter_i × Parameter_weight_i) / Σ(Parameter_weight_i)

Step 4: Overall index calculation
        SRIBLO Index = Σ(Category_score_j × Category_weight_j)

Step 5: Rank assignment (A/B/C/D)
```

---

## 📈 Adjustment Factors

- **Kh** - Historical coefficient (accounting for previous experience)
- **Ku** - Urgency coefficient (speed priority)
- **Kv** - Volume coefficient (scale impact)

**Final score:**
```
SI_final = SI × Kh × Ku × Kv
```

---

## 🎖️ Ranking System

| Score | Rank | Interpretation |
|-------|------|----------------|
| 85-100 | A | Recommended |
| 70-84 | B | Acceptable with adjustments |
| 50-69 | C | Requires additional verification |
| <50 | D | Not recommended |

---

## 📄 Documentation

Full method documentation is available in:
- [METHOD_SRIBLO_EN.md](METHOD_SRIBLO_EN.md) - English version
- [METHOD_SRIBLO.md](METHOD_SRIBLO.md) - Ukrainian version

---

## ⚖️ License and Copyright

**© 2025 Ruzhytskyi Ihor Hennadiiovych. All rights reserved.**

This method is protected by copyright. Any use, copying, modification, or distribution without written permission from the author is prohibited.

Details: [LICENSE](LICENSE)

---

## 📧 Contact

For licensing, collaboration, or method usage inquiries:

**Ruzhytskyi Ihor Hennadiiovych**  
Kyiv, Ukraine

---

## 🔐 Intellectual Property Protection

This repository was created to protect intellectual property and establish the method's creation date through Git timestamp. Any subsequent attempts to appropriate the methodology must demonstrate independent creation and an earlier timestamp.

---

**Version:** 1.0  
**First commit date:** 2025-12-30  
**Status:** Active development and copyright protection

---

## 🌐 Language Versions

- [English](README_EN.md) - This document
- [Українська](README.md) - Ukrainian version
