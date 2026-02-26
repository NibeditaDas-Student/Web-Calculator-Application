# 🧮 Web Calculator Application

## 📌 Project Overview

The **Web Calculator Application** is a simple and responsive browser-based calculator built using **HTML, CSS, and JavaScript**. It performs basic arithmetic operations with an interactive and user-friendly interface.

This project demonstrates front-end development concepts including DOM manipulation, event handling, grid layout, and basic error handling in JavaScript.

---

## 🚀 Features

* ➕ Addition
* ➖ Subtraction
* ✖️ Multiplication
* ➗ Division
* 📊 Percentage (%)
* 🧹 Clear (C) button
* ⌫ Delete (DEL) last character
* 🟠 Styled Equals (=) button
* ⚠️ Error handling for invalid expressions

---

## 🛠️ Technologies Used

* **HTML5** – Structure of the calculator 
* **CSS3** – Styling and responsive layout 
* **JavaScript (Vanilla JS)** – Functional logic and calculations 

---

## 📂 Project Structure

```
Calculator/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

---

## ⚙️ How It Works

### 1️⃣ User Input

* Numbers and operators are appended to the display using:

  ```javascript
  appendValue(value)
  ```

### 2️⃣ Clear Display

* Clears the entire input:

  ```javascript
  clearDisplay()
  ```

### 3️⃣ Delete Last Character

* Removes the last entered character:

  ```javascript
  deleteLast()
  ```

### 4️⃣ Calculation

* Evaluates the mathematical expression using:

  ```javascript
  eval(display.value)
  ```
* If the expression is invalid, it displays `"ERROR"`.

---

## ▶️ How to Run the Project

1. Download or clone the project folder.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox).
3. Start performing calculations.

No installation or additional setup required.

---

## 🎨 UI Design Highlights

* Dark-themed background
* Grid-based button layout
* Responsive button spacing
* Highlighted equals button
* Centered calculator using Flexbox

---

## 👩‍💻 Author

**Nibedita Das**

---

## 📄 License

This project is created for educational and learning purposes.
You are free to modify and enhance it for academic use.

---
