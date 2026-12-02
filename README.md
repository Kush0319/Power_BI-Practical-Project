
# 🎓 Student Performance Dashboard

<p align="center">
  <strong>An interactive Power BI dashboard for exploring student academic performance, attendance, and behaviour.</strong>
</p>

<p align="center">
  <img src="Outputs/Academic%20View.png" alt="Academic View" width="900">
</p>

## 📌 Project Overview

The **Student Performance Dashboard** is a Power BI practical-exam project that brings student, attendance, scores, and behaviour data into one report.

It provides two main report views — **Academic View** and **Behavioral View** — with summary metrics, charts, student-level tables, and interactive filters.

## ✨ Dashboard Highlights

### 📚 1. Academic View

- Displays total students, attendance percentage, average score, and overall score percentage.
- Compares average scores across different subjects.
- Shows performance trends across terms.
- Includes a student-wise score table.
- Provides filters for class, section, subject, and term.

<p align="center">
  <img src="Outputs/Academic%20View.png" alt="Academic Dashboard" width="900">
</p>

### 🧠 2. Behavioral View

- Displays student and attendance statistics.
- Visualizes behaviour counts by type and class.
- Shows average scores across terms.
- Displays attendance distribution by gender.
- Includes student absence records and reasons.
- Provides interactive filters.

<p align="center">
  <img src="Outputs/Behavioral%20View.png" alt="Behavioral Dashboard" width="900">
</p>

### 💡 3. Student Tooltip

The dashboard includes a custom report tooltip displaying additional information:

- Attendance percentage
- Behaviour count per type
- Average score per subject

<p align="center">
  <img src="Outputs/Tooltip_Student.png" alt="Student Tooltip" width="420">
</p>

## 📂 Project Contents

| File / Folder | Description |
|---|---|
| `Dashboard-Practical.pbix` | Power BI dashboard |
| `Datasets/Attendance.xlsx` | Student attendance records |
| `Datasets/Behavior.xlsx` | Student behaviour records |
| `Datasets/Scores.xlsx` | Student examination scores |
| `Datasets/Students.xlsx` | Student information |
| `Assets/` | Dashboard icons and visual assets |
| `Outputs/` | Dashboard screenshots |

## 📊 Data Sources

The project uses four Excel datasets:

**1. Students**
- StudentID
- Name
- Gender
- Class
- Section

**2. Attendance**
- StudentID
- Date
- Status
- Reason

**3. Scores**
- StudentID
- Subject
- ExamType
- Score
- MaxScore
- Term

**4. Behavior**
- StudentID
- Date
- BehaviorType
- Notes

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Microsoft Excel
- Data Visualization
- Interactive Dashboards

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `Dashboard-Practical.pbix`.
4. If required, reconnect the Excel datasets from the `Datasets` folder.
5. Refresh the data.
6. Explore the Academic and Behavioral dashboard views.

## 🎯 Project Objective

The main objective of this project is to transform student-related datasets into meaningful visual insights.

It helps explore academic performance, attendance patterns, and student behaviour through an interactive Power BI dashboard.

---

<p align="center">
  Made with 📊 Microsoft Power BI
</p>
