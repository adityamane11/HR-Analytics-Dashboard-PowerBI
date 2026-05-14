# 👥 HR Analytics Dashboard — Nexaura Technologies Pvt. Ltd.

![Dashboard Preview](hr_dashboard.png)

## 🏢 Company Scenario
**Company:** Nexaura Technologies Pvt. Ltd. (Fictional Indian IT Company)  
**Industry:** Information Technology  
**Employees:** 200 across 8 departments and 7 cities  
**Data Period:** FY 2024–25  

---

## 📌 Project Overview
Built a complete HR Analytics Dashboard using Power BI and Excel 
to analyze employee attrition, salary distribution, gender diversity, 
and performance ratings for a mid-size Indian IT company.

---

## 🎯 Problem Statement
The HR team at Nexaura Technologies needed answers to:
- Which department has the highest attrition?
- Are high performers getting paid fairly?
- What is the gender diversity ratio across departments?
- Why are employees leaving the company?
- Which experience level gets promoted the most?

---

## 💡 Key Insights Discovered
| Insight | Finding |
|---------|---------|
| 🚨 Highest Attrition | HR Department — 55% |
| 💰 Highest Paid Dept | Product Management — ₹2.2M avg |
| 👥 Gender Ratio | 62% Male · 38% Female |
| ⭐ Performance | 48.5% Meet Expectations |
| 📍 Largest Office | Noida — 40 employees |
| 🚪 Top Exit Reason | Better Opportunity |
| 📊 Exit Type | 37 Voluntary · 30 Involuntary |

---

## 📊 Visualizations Built
| Visual | Type | Data Used |
|--------|------|-----------|
| Attrition Rate by Department | Bar Chart | Department Summary |
| Gender Diversity | Donut Chart | Employee Master |
| Salary by Department | Column Chart | Salary & Compensation |
| Performance Rating | Pie Chart | Performance Reviews |
| Exit Reason Analysis | Pie Chart | Attrition & Exit |
| KPI Score vs Salary | Scatter Plot | Performance + Salary |
| Promotion Rate by Experience | Bar Chart | Performance Reviews |
| City-wise Headcount | Bar Chart | Employee Master |

---

## 🛠️ Tools & Technologies
| Tool | Purpose |
|------|---------|
| Microsoft Excel | Data preparation & structuring |
| Power BI Desktop | Dashboard & visualization |
| DAX | Custom measures (Promotion Rate) |
| Data Modeling | Relational table connections |

---

## 📁 Dataset Structure
| Sheet | Records | Description |
|-------|---------|-------------|
| Employee Master | 200 rows | Emp ID, Name, Dept, Location, DOJ |
| Salary & Compensation | 200 rows | Base salary, HRA, Bonus, CTC |
| Attrition & Exit | ~50 rows | Exit date, reason, tenure |
| Performance Reviews | 200 rows | Rating, KPI score, promotions |
| Department Summary | 8 rows | Attrition rate, avg salary, KPI |

---

## 🔧 How to Use This Project
1. Download `Nexaura_HR_Analytics.xlsx`
2. Open Power BI Desktop
3. Click **Get Data → Excel Workbook**
4. Load all 5 sheets
5. Open `HR_Dashboard.pbix` to view the dashboard

---

## 📈 DAX Measure Used
```dax
Promotion Rate = 
DIVIDE(
  CALCULATE(
    COUNTROWS('Performance Reviews'),
    'Performance Reviews'[Promotions] = 1
  ),
  COUNTROWS('Performance Reviews')
) * 100
```

---

## 🗂️ Files in This Repository
| File | Description |
|------|-------------|
| `Nexaura_HR_Analytics.xlsx` | Complete HR dataset (5 sheets) |
| `HR_Dashboard.pbix` | Power BI dashboard file |
| `hr_dashboard.png` | Dashboard screenshot |
| `README.md` | Project documentation |

---

## 👨‍💻 About Me
**Aditya Mane** — BCA Final Year Student  
📍 Latur, Maharashtra  
🎯 Aspiring Data Analyst  

[![LinkedIn](www.linkedin.com/in/aditya-mane-b6b99231a)
[![GitHub](https://github.com/adityamane11))

---

## 🔗 Other Projects
| Project | Description | Link |
|---------|-------------|------|
| Sales Dashboard | ₹24M sales analysis across 5 regions | [View →](https://github.com/aditya-mane-data/Sales-Performance-Dashboard) |
| HR Dashboard | 200 employee HR analytics | Current Repo |

---

*⭐ If you found this project helpful, please give it a star!*
