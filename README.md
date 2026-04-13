# 🧮 Python Calculator with History

A simple command-line calculator built using Python. This project performs basic arithmetic operations and keeps track of previous calculations using a history feature.

---

## 📌 Features

* ➕ Addition
* ➖ Subtraction
* ✖️ Multiplication
* ➗ Division
* 🔼 Power
* 🔁 Remainder
* ♻️ Reset option (`$`)
* ❌ Terminate program (`#`)
* 📜 View calculation history (`?`)

---

## 🛠️ Technologies Used

* Python 3
* Command Line Interface (CLI)

---

## 🚀 How to Run the Project

1. Clone the repository:

```
git clone https://github.com/giharan/calculator-project.git
```

2. Navigate to the project folder:

```
cd calculator-project
```

3. Run the program:

```
python calculator.py
```

---

## 🧠 How It Works

1. The program displays a menu of operations.
2. User selects an operation (+, -, *, /, ^, %, ?, $, #).
3. User inputs two numbers.
4. The result is calculated and displayed.
5. Each calculation is saved in history.
6. Use `?` to view past calculations.

---

## 🖥️ Example

```
Enter choice(+,-,*,/,^,%,#,$,?): +
Enter first number: 2
Enter second number: 4
2.0 + 4.0 = 6.0
```

---

## 📜 History Feature

```
?
2.0 + 4.0 = 6.0
5.0 / 0.0 = None
```

If no calculations are available:

```
No past calculations to show
```

---

## ⚠️ Error Handling

* Invalid number input
* Division by zero
* Unrecognized operations

---

## 📁 Project Structure

```
calculator-project/
│
├── calculator.py
└── README.md
```

---

## 💡 Future Improvements

* Add Graphical User Interface (GUI)
* Store history in a file
* Add more advanced mathematical functions

---

## 👤 Author

*Gihara Nishadi

---

## ⭐ Acknowledgment

This project was developed as part of a programming assignment to practice Python fundamentals and problem-solving skills.

---
