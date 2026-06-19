# 🔓 Logic-Based Box Opening Simulator

**A combinatorial analysis of conditions under which three magical boxes (Albert, Betty, Charlie) open simultaneously.**

This Jupyter Notebook systematically explores all possible boolean conditions (64 combinations) to determine when three distinct boxes—each governed by unique logical rules—unlock together. Perfect for logic puzzles, constraint satisfaction problems, or introductory discrete mathematics.

---

## 📖 Overview

### **Goal**
Determine the exact environmental conditions under which **Albert’s, Betty’s, and Charlie’s boxes** all open at the same time using exhaustive combinatorial logic.

### **Problem Solved**
- **Albert’s Box**: Opens only if there is a **full moon** **AND** **bright stars**.
- **Betty’s Box**: Opens if the **sun is hidden** **OR** there is a **gentle wind**.
- **Charlie’s Box**: Opens if **either the first key or the second key** is present.

The notebook generates all 64 possible combinations of these 6 boolean conditions (2⁶) and identifies the subset where all three boxes unlock simultaneously.

### **Approach**
1. **Define logical rules** for each box as Python functions.
2. **Generate a truth table** covering all possible input combinations.
3. **Apply rules** to each row using `pandas.DataFrame.apply()`.
4. **Filter** to find rows where all three boxes open (`True`).
5. **Display results** in a clean, readable format.

---

## 🗂️ Notebook Structure

| Code Cell | Description |
|---------|-------------|
| **1** | Imports `pandas` and defines the three box-opening logic functions (`albert_box_conditions`, `betty_box_conditions`, `charlie_box_conditions`). |
| **2** | Generates all 64 combinations of 6 boolean inputs using list comprehension (full moon, bright stars, sun hidden, gentle wind, first key, second key). |
| **3** | Creates a `pandas.DataFrame` named `BOX` from the combinations, with descriptive column names. |
| **4** | Applies each box’s logic function to the DataFrame using `lambda` and `apply()`, adding three new columns: `Albert`, `Betty`, `Charlie`. |
| **5** | Converts boolean results to strings (`'True'`, `'False'`) for cleaner display. |
| **6** | Configures pandas to display all columns and renders the full truth table. |
| **7** | Filters the DataFrame to find rows where all three boxes open (`'True'` in all three columns). |
| **8** | Prints the final result: conditions under which all boxes open together. |

---

## 🔬 Key Techniques & Libraries

| Category | Tools & Methods Used |
|--------|----------------------|
| **Core Library** | `pandas` – Data manipulation and truth table generation |
| **Data Structures** | `DataFrame` – Tabular representation of all combinations |
| **Logic Operations** | Boolean algebra (`and`, `or`, `not`) |
| **Combinatorics** | Exhaustive enumeration via nested list comprehension (2⁶ = 64 rows) |
| **Data Transformation** | `apply()`, `lambda`, `astype(str)` |
| **Filtering** | Boolean indexing with `.eq('True').all(axis=1)` |
| **Display Control** | `pd.set_option('display.max_columns', None)` |

---

## 🚀 How to Run

### **Prerequisites**
- Python 3.8+
- Jupyter Notebook or JupyterLab

### **Step-by-Step Instructions**

1. **Clone or download the notebook**:
   ```bash
   git clone https://github.com/your-repo/MiniProject_1_Omar_Darwish.git
   cd MiniProject_1_Omar_Darwish
   ```

2. **Install dependencies**:
   ```bash
   pip install pandas jupyter
   ```

3. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

4. **Open the notebook**:
   Navigate to `MiniProject_1_Omar_Darwish.ipynb` in the Jupyter interface and open it.

5. **Run all cells**:
   Click **Kernel → Restart & Run All** to execute the entire notebook.

6. **View results**:
   The final output will display the exact conditions under which all three boxes open.

---

## 📊 Results / Insights

### **Key Findings**
- **Total combinations evaluated**: 64 (2⁶)
- **Successful unlocks**: **8** scenarios where all three boxes open simultaneously.

### **Sample Output (Conditions for All Boxes Open)**
| Full Moon | Bright Stars | Sun Hidden | Gentle Wind | First Key | Second Key |
|-----------|--------------|------------|-------------|-----------|------------|
| True      | True         | True       | True        | True      | False      |
| True      | True         | True       | True        | False     | True       |
| True      | True         | True       | False       | True      | False      |
| True      | True         | True       | False       | False     | True       |
| ... (4 more rows) |

### **Interpretation**
All successful scenarios require:
- **Albert’s condition**: `Full Moon = True` **AND** `Bright Stars = True`
- **Betty’s condition**: Either `Sun Hidden = True` **OR** `Gentle Wind = True` (or both)
- **Charlie’s condition**: At least one key (`First Key` or `Second Key`) must be `True`

> 💡 **Insight**: The most permissive condition is Charlie’s (only one key needed), while Albert’s is the most restrictive (both moon and stars required).

---

## 💡 Possible Extensions

| Idea | Description |
|------|-------------|
| **🔍 Visualization** | Use `matplotlib` or `seaborn` to plot the distribution of open/closed states across conditions. |
| **🧠 Interactive Widgets** | Add `ipywidgets` sliders to let users toggle conditions and see real-time results. |
| **📈 Scalability** | Extend to more boxes or more complex logic (e.g., XOR, NAND) using `sympy` for symbolic logic. |
| **🤖 Automated Testing** | Write unit tests with `pytest` to verify logic functions. |
| **🌐 Web App** | Convert the logic into a Flask/Dash app where users input conditions and see results. |
| **📚 Educational Tool** | Add markdown explanations of boolean logic, truth tables, and De Morgan’s laws. |
| **🔗 Integration** | Connect to a real-world sensor system (e.g., IoT) where environmental data triggers box logic. |

---

## 📊 Contributors

### Omar Hany Darwish

- **GitHub**: [OmarHanyDarwish](https://github.com/OmarDarwish483)
- **LinkedIn**: [Omar Hany Darwish](https://www.linkedin.com/in/omardrwish/)
- **Email**: darwishomar158@gmail.com