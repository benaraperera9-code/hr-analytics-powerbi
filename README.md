<a id="top"></a>
<h1 align="center">👥 HR Analytics Dashboard: Workforce, Salary & Training Insights</h1>

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge) ![DAX](https://img.shields.io/badge/DAX-333333?style=for-the-badge) ![Group project](https://img.shields.io/badge/Group%20project-lightgrey?style=for-the-badge)

<i>Power BI dashboard exploring employee information, salary trends (2021–2025), training activity and workforce attrition.</i>

[🎥 Video walkthrough](#video) • [📌 Overview](#overview) • [🔄 How I worked](#process) • [📊 Key findings](#findings) • [🖼️ Screenshots](#screenshots) • [📁 Files](#files)

</div>

![HR overview](images/01-hr-overview.jpg)

---

<a id="video"></a>

## 🎥 Video walkthrough

**⚡ Quick preview** (plays automatically)

![Dashboard preview](images/00-preview.gif)

**▶️ Full walkthrough** (press play)



https://github.com/user-attachments/assets/01a02037-0cf7-4a55-ae50-55c0ff2847d7



---

<a id="overview"></a>

## 📌 Overview

HR teams need to understand **who works where, how pay is changing, whether training is reaching people, and why employees leave**.

<table>
<tr><td>🗂️ <b>Data</b></td><td>HR Analytics dataset: three tables (attrition, salary history and training) with a dataset description</td></tr>
<tr><td>🛠️ <b>Tools</b></td><td>Power BI, DAX</td></tr>
<tr><td>👤 <b>Type</b></td><td>Group project, NSBM Green University</td></tr>
</table>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="process"></a>

## 🔄 How I worked

```mermaid
flowchart LR
    S0["📥 3 HR tables"]
    S1["🔗 Data model"]
    S2["🧮 DAX KPIs"]
    S3["📊 4 report pages"]
    S4["🌳 Decomposition tree"]
    S5["💡 Insights"]
    S0 --> S1 --> S2 --> S3 --> S4 --> S5
```

👇 **Click each step to see the details**

<details>
<summary><b>🧑‍💼 Page 1: HR overview</b></summary>
<br>

- Employees by **department, gender, education field and job role**
- KPIs: employee records, **attrition rate** and total attrition
- Workforce by department and job role, and annual salary trends by department

</details>

<details>
<summary><b>💵 Page 2: Salary analysis</b></summary>
<br>

- Average salary by department
- Salary trends **2021–2025**
- Salary distribution across job roles
- Department-wise salary comparison over time

</details>

<details>
<summary><b>🎓 Page 3: Training & performance</b></summary>
<br>

- Training participation by type (technical, soft skills, business, compliance)
- Completion status by training category
- Training expenditure by department

</details>

<details>
<summary><b>🚪 Page 4: Employee attrition</b></summary>
<br>

- Attrition by **department, job role and gender** (decomposition tree)
- Employees by **work-life balance**
- Attrition by **overtime** status

</details>

<details>
<summary><b>🖱️ Interactivity</b></summary>
<br>

Slicers, custom **tooltips**, page navigation and a **Decomposition Tree** for exploring attrition drivers

</details>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="findings"></a>

## 📊 Key findings

<table align="center"><tr><td align="center"><b>30K</b><br><sub>Employee records</sub></td><td align="center"><b>16.48%</b><br><sub>Attrition rate</sub></td><td align="center"><b>2K</b><br><sub>Total attrition</sub></td><td align="center"><b>18.1K</b><br><sub>Training participations</sub></td></tr></table>

| | Area | Finding |
|---|---|---|
| 🏢 | Workforce | **Research & Development** is the largest department, followed by Sales |
| 🚪 | Attrition | The attrition rate is **16.48%**, about one in six employees |
| 💵 | Salary | Average annual salary rises steadily from **2021 to 2025** (about $79K in 2021) |
| 🎓 | Training | R&D has by far the **highest training spend**; Human Resources the lowest |

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="screenshots"></a>

## 🖼️ Screenshots

👇 **Click a title to show or hide each screenshot**

<details open>
<summary><b>📸 HR overview</b></summary>
<br>

![HR overview](images/01-hr-overview.jpg)

</details>

<details open>
<summary><b>📸 Salary analysis</b></summary>
<br>

![Salary analysis](images/02-salary-analysis.jpg)

</details>

<details>
<summary><b>📸 Training and performance</b></summary>
<br>

![Training and performance](images/03-training-performance.jpg)

</details>

<details>
<summary><b>📸 Employee attrition</b></summary>
<br>

![Employee attrition](images/04-attrition.jpg)

</details>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="files"></a>

## 📁 Files

| File | What it is |
|---|---|
| `data/HR_Dataset.zip` | Attrition, salary history and training tables, plus the dataset description |
| `.pbix` | ⬇️ Upload the Power BI file here when you have it (or delete this row) |

<p align="right"><a href="#top">⬆️ Back to top</a></p>

---

<p align="center">
  <b>Benara Perera</b> · Business Analytics undergraduate, NSBM Green University<br>
  <a href="https://www.linkedin.com/in/benara-perera-06a13433a/">LinkedIn</a> •
  <a href="https://benaraperera9-code.github.io">Portfolio</a> •
  <a href="https://github.com/benaraperera9-code">More projects</a>
</p>
