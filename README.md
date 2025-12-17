# A/B Testing for Product Feature Impact Analysis

## 📌 Project Overview
This project evaluates the impact of a new product feature on user engagement using **A/B Testing** and statistical hypothesis testing.  
The goal is to determine whether the new feature leads to a **statistically significant improvement in Click Through Rate (CTR)**.

This project demonstrates an **end-to-end Data Science workflow**: data simulation, analysis, visualization, statistical testing, and business insights.

---

## 🎯 Objective
- Compare user engagement between **Control (A)** and **Test (B)** groups
- Measure the impact of a new feature using CTR
- Validate results using statistical significance testing
- Provide actionable business insights for product rollout

---

## 📊 Dataset
The dataset is **simulated** to resemble real-world product usage data.

**Total users:** 15,000  

### Features:
| Column | Description |
|------|------------|
| `user_id` | Unique user identifier |
| `group` | A = Control, B = Test |
| `device` | Mobile / Desktop |
| `country` | USA, India, UK, Germany |
| `clicked` | 1 = Clicked, 0 = Not clicked |

Clicks are generated probabilistically based on:
- A/B group
- Device type

---

## 🛠️ Tools & Technologies
- **Python**
- **Pandas, NumPy** – Data manipulation
- **Matplotlib, Seaborn** – Data visualization
- **Statsmodels** – Z-test for hypothesis testing
- **Jupyter Notebook**
- **(Optional)** Streamlit for interactive dashboard

---

## 📈 Methodology
1. Simulated realistic user interaction data
2. Calculated CTR for control and test groups
3. Visualized CTR differences using bar charts
4. Performed **Z-test for proportions** to test statistical significance
5. Conducted **segment analysis** by:
   - Device (Mobile vs Desktop)
   - Country
6. Calculated **effect size** to quantify business impact

---

## ✅ Results & Insights
- Test group (B) shows a **higher CTR** compared to control group (A)
- Z-test confirms the difference is **statistically significant (p < 0.05)**
- Mobile users exhibit higher engagement than Desktop users
- Certain countries show stronger feature adoption

📌 **Business Insight:**  
The feature should be rolled out to high-performing segments first (Mobile users and high-engagement regions).

---

## ▶️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/kanika49/ab-testing-product-feature-impact
