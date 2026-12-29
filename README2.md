<div align="center">

![Student Performance Prediction System](banner.gif)

# 🎓 Student Performance Prediction System

### Predict marks early. Support students before results day.

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python&logoColor=white)
![AI](https://img.shields.io/badge/AI-Machine%20Learning-purple?style=for-the-badge)
![Data Science](https://img.shields.io/badge/Data%20Science-Pandas%20%7C%20NumPy-green?style=for-the-badge)
![Internship](https://img.shields.io/badge/Interncircle-AI%20%26%20Data%20Science-orange?style=for-the-badge)

**Internship:** Interncircle — AI & Data Science  
**Student:** Vishnu Prasaadh V

</div>

---

## 🔐 Demo Login IDs

Only these User IDs can login. Clicking a demo button on the login page
fills the ID and password automatically (easy login).

### 👨‍🎓 Student Login
| User ID | Password | Student |
|---|---|---|
| `STU001` | `stu123` | Vishnu Prasaadh |
| `STU002` | `stu123` | Priya Sharma |
| `STU003` | `stu123` | Karthik Raj |

### 👩‍🏫 Teacher Login
| User ID | Password | Teacher |
|---|---|---|
| `TCH001` | `tch123` | Prof. Meena R. |
| `TCH002` | `tch123` | Prof. Arjun D. |

**Student** can enter details and predict their own final score.
**Teacher** can predict one student or upload `students.csv` to predict
the whole class with risk levels and class statistics.
CSV columns: `name,study_hours,attendance,previous_score,sleep_hours,assignments`

## 🌐 Run the Web App
Open `index.html` in a browser, or enable **GitHub Pages**
(Settings → Pages → Deploy from branch → main) after uploading to GitHub.

---

## 🌟 About the Project

Teachers usually find struggling students only **after** results come out.
This project predicts a student's final score **before the exam**, using:

| Input | Why it matters |
|---|---|
| 📚 Study hours | More study, better understanding |
| 🏫 Attendance % | Regular students miss fewer concepts |
| 📝 Previous marks | Past performance shows the base level |
| ✅ Assignments % | Practice improves exam writing |
| 😴 Sleep hours | Rest improves memory and focus |

The model then gives a **predicted score** and a **risk level**:

- 🟢 **Low risk** — score 70+
- 🟡 **Medium risk** — score 50–69
- 🔴 **High risk** — score below 50, needs support early

---

## 📊 Results

| Metric | Value |
|---|---:|
| Students in dataset | 500 |
| R² score | **0.752** |
| MAE (average error) | **4.18 marks** |
| RMSE | 5.23 marks |

### Study Hours vs Final Score
![Study Hours vs Final Score](study_hours_vs_score.png)

### Actual vs Predicted Score
![Actual vs Predicted Score](actual_vs_predicted.png)

---

## 🛠️ Tools Used

- **Python** — main language
- **Pandas & NumPy** — data handling
- **Matplotlib** — charts and graphs
- **Scikit-learn** — Random Forest model (NumPy linear regression fallback)

---

## 🔄 How It Works

```text
Student data  →  Clean data  →  Charts & analysis
      →  Train model (80%)  →  Test model (20%)
      →  Predicted score + Risk level
```

---

## ▶️ How to Run

```bash
pip install pandas numpy matplotlib scikit-learn
python main.py
```

---

## 📁 Project Files

| File | Description |
|---|---|
| `main.py` | Complete project code |
| `student_data.csv` | Dataset of 500 students |
| `banner.gif` | Animated 3D bubble banner |
| `index.html` | Web app: student & teacher login, prediction, CSV upload |
| `students.csv` | Sample class file for teacher upload |
| `make_banner.py` | Code that creates the animated banner |
| `study_hours_vs_score.png` | Analysis chart |
| `actual_vs_predicted.png` | Model result chart |
| `README.md` | Project details |

---

## 💡 Conclusion

Previous marks and study hours affect the final score the most.
With an average error of only **4.18 marks**, this system can help
teachers identify high-risk students early and support them in time.

<div align="center">

### ⭐ If you like this project, give it a star!

Made with ❤️ by **Vishnu Prasaadh V**

</div>
