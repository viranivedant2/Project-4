<div align="center">

# 📊 Data Analyzer & Transformer Program

### ✨ *An Interactive, Menu-Driven Python Utility for 1D & 2D Array Manipulation and Statistical Analysis* ✨

<br/>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white) ![CLI App](https://img.shields.io/badge/Interface-CLI-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white) ![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge) ![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

</div>

---

## 📖 About Project

The **Data Analyzer and Transformer Program** is a command-line Python application built to help users effortlessly input, analyze, filter, and sort numerical datasets. Whether you are working with simple **1D lists** or nested **2D arrays**, the program automatically flattens and processes the data using core Python concepts—including **recursion**, **lambda functions**, **built-in aggregate functions**, and **variable-length arguments (`*args` & `**kwargs`)**.

---

## 🖼️ Output Image

> 💡 *Replace the placeholder path below with a screenshot of your actual terminal output.*

<div align="center"> <img src="./screenshots/output.png" alt="Program Output" width="750" /> </div>

---

## 🚀 Features

| \# | Feature | Description |
| :---: | :--- | :--- |
| **1** | 🔢 **Flexible Data Input** | Enter data as a space-separated **1D array** or dynamically build a **2D array** by specifying rows and columns. |
| **2** | 📈 **Data Summary** | Instantly view total element count, minimum, maximum, sum, and average using Python built-in functions. |
| **3** | 🔁 **Recursive Factorial** | Calculate the factorial of any positive integer using a clean recursive function (`fact()`). |
| **4** | 🎯 **Threshold Filtering** | Keep only values meeting a custom threshold using `filter()` paired with an inline `lambda` function. |
| **5** | 🔃 **Dataset Sorting** | Arrange your dataset in either **ascending** or **descending** order. |
| **6** | 📊 **Dataset Statistics** | Computes and returns multiple statistical values together, formatted and displayed via `**kwargs`. |
| **7** | 💬 **Interactive CLI Menu** | Continuous menu loop with built-in docstrings (`__doc__`) displayed for every selected option. |

---

## 🛠️ Technologies Used

<div align="left">

![Python Badge](https://img.shields.io/badge/Language-Python_3.x-3776AB?style=flat-square&logo=python&logoColor=white) ![Recursion](https://img.shields.io/badge/Concept-Recursion-FF6F00?style=flat-square) ![Lambda](https://img.shields.io/badge/Concept-Lambda_Functions-9C27B0?style=flat-square) ![Args Kwargs](https://img.shields.io/badge/Concept-*args_%26_**kwargs-009688?style=flat-square) ![Built-ins](https://img.shields.io/badge/Tools-Built--in_Functions-2196F3?style=flat-square)

</div>

* **Language:** Python 3.x
* **Core Concepts & Built-in Tools:**
  * 🔁 **Recursion:** `fact()`
  * ⚡ **Anonymous & Higher-Order Functions:** `lambda`, `filter()`, `map()`
  * 📦 **Arbitrary Arguments:** `*args` (`display_data_summary`) and `**kwargs` (`kwarg`)
  * 🧮 **Built-in Aggregate Functions:** `len()`, `min()`, `max()`, `sum()`, `round()`
  * 📝 **Documentation Strings:** `__doc__`

---

## ▶️ How to Run

### 1️⃣ Check Python Installation

In PowerShell or Command Prompt, check that Python 3.x is available:

```powershell
python --version
```

### 2️⃣ Open the Project Folder

Open a terminal in the folder containing `main.py`.

### 3️⃣ Execute the Program

Run the program with Python:

```powershell
python .\main.py
```

On Windows, the `py` launcher may not be installed. If `py` is not recognized, use the `python` command above instead. If `python` is also not recognized, select an installed interpreter in VS Code, then run it by its executable path in PowerShell:

```powershell
& "<path-to-python.exe>" .\main.py
```

Replace `<path-to-python.exe>` with the path to the interpreter selected in VS Code.

### 4️⃣ Explore the Menu

Enter a choice from **`1` to `7`** to interact with each feature!

---

## 📁 Project Structure

```text
data-analyzer-transformer/
│
├── 🐍 main.py              # Main Python script containing all program logic
├── 📄 README.md            # Colorful project documentation
└── 📂 screenshots/
    └── 🖼️ output.png       # Terminal output screenshot (add your image here)
```

---

## 🎉 Conclusion

The **Data Analyzer and Transformer Program** is a vibrant, hands-on demonstration of fundamental Python programming techniques. By combining modular functions, recursion, lambda expressions, and interactive user input, it serves as both a practical CLI utility and an excellent learning reference for core Python concepts.

<div align="center">

### ⭐ *If you found this project helpful, don't forget to give it a star!* ⭐

</div>