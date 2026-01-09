# 🇵🇱 Polish Academic Discipline Analysis

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Library](https://img.shields.io/badge/Library-Mlxtend%20%7C%20Pandas-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

> **Data Mining Project:** Uncovering hidden associations between scientific disciplines in Polish universities using the Apriori algorithm.

## 📌 Overview
This project analyzes the structure of higher education in Poland based on evaluation data (2017-2020) from the **RADON (POL-on)** system. 

Using **Association Rule Mining**, we processed profiles of 137 universities to identify probability links between disciplines, moving beyond simple statistics to reveal the underlying "genetic code" of academic institutions.

## 📂 Data & Methodology
* **Source:** Polish Ministry of Science Public API ([RADON](https://radon.nauka.gov.pl/opendata/polon/evaluations)).
* **Dataset:** 137 multi-disciplinary institutions, 47 unique disciplines.
* **Algorithm:** Apriori (via `mlxtend` library).
* **Metrics:**
    * **Support:** Frequency of the combination in the dataset.
    * **Lift:** Strength of the association (Lift > 1.0 implies positive correlation).

---

## 📊 Key Findings

We applied two mining strategies: finding the "Academic Core" (typical universities) and "Niche Clusters" (specialized academies).

### 1. The "Academic Core"
*High Support (>15%) | Moderate Lift*

This strategy reveals the blueprint of a standard Polish university. The **Humanities** block shows absolute connectivity: if a university teaches History and Linguistics, the probability of it teaching Literature approaches 100%.

| Antecedents (If...) | Consequents (...Then) | Support | Lift | Insight |
| :--- | :--- | :--- | :--- | :--- |
| **Językoznawstwo + Historia** | **Literaturoznawstwo** | 0.168 | **5.48** | The fundamental Humanities triad. |
| **Inżynieria lądowa** | **Inżynieria mechaniczna** | 0.197 | 3.75 | The Polytechnic base (Civil & Mech. Eng). |
| **Pedagogika** | **Nauki prawne** | 0.292 | 2.41 | Social Sciences & Law link. |
| **Ekonomia i finanse** | **Zarządzanie** | 0.197 | 1.80 | Standard Business School profile. |

### 2. The "Niche Clusters"
*Low Support (~4-6%) | Ultra-High Lift (>6.0)*

By lowering the support threshold, the algorithm detected highly specialized clusters with extreme association strength.

#### 🚜 The Agricultural Monolith (Lift ~9.8)
The strongest link in the entire dataset. Veterinary Science, Zootechnics, and Agriculture are practically inseparable.

| Discipline A | Discipline B | Lift |
| :--- | :--- | :--- |
| **Weterynaria** (Vet) | **Zootechnika** | **9.79** |
| **Technologia żywności** (Food Tech) | **Weterynaria** | **9.79** |
| **Rolnictwo** (Agriculture) | **Zootechnika** | **8.56** |

#### 🏛️ Surprising Intersections
* **Archeologia + Informatyka (Lift 6.22):** High correlation between Archaeology and IT, suggesting a trend towards Digital Archaeology (GIS, 3D modeling).
* **Sztuka + Archeologia (Lift 6.09):** Strong link between Art Studies and Archaeology.

---

## 🚀 How to Run

### Requirements
```bash
pip install pandas requests mlxtend