# 🧮 Python Calculator

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-555555)

A lightweight, command-line calculator built with **Python**. It takes two integer inputs and performs one of four basic arithmetic operations through a simple text-based menu.

## ✨ Features

- ➕ **Addition** — add two numbers
- ➖ **Subtraction** — subtract the second number from the first
- ✖️ **Multiplication** — multiply two numbers
- ➗ **Division** — divide the first number by the second
- 🖥️ **Interactive CLI** — enter two integers and choose an operation
- ⚠️ **Basic input-error handling** — shows an error message when an exception occurs

## 🛠️ Tech Stack

- **Language:** Python 3.10+
- **Interface:** Command-line / terminal
- **Dependencies:** Python standard library only; no extra packages are required

## 🚀 Getting Started

### Prerequisites

Install **Python 3.10 or later**, then confirm it is available:

```bash
python --version
```

### Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/Sankethks27/Calculator.git
cd Calculator
```

### Run the Calculator

```bash
python main.py
```

On systems where Python 3 is invoked as `python3`, run `python3 main.py` instead.

## 💻 Example Usage

```text
Enter the first number: 12
Enter the second number: 4
What kind of operation do you want to perform.
Press + for addition
Press - for subtraction
Press * for multiplication
press / for division
Enter Operation: /
The result is: 3.0
```

### Supported Operations

| Operator | Operation | Example | Output |
| :---: | --- | --- | --- |
| `+` | Addition | `12 + 4` | `16` |
| `-` | Subtraction | `12 - 4` | `8` |
| `*` | Multiplication | `12 * 4` | `48` |
| `/` | Division | `12 / 4` | `3.0` |

> **Note:** The calculator currently accepts integers only. Division by zero and invalid numeric input are caught by a general exception handler, which displays `Enter a valid value of a and b`.

## 📁 Project Structure

```text
Calculator/
├── main.py       # Calculator program
└── README.md     # Project documentation
```

## ⚙️ How It Works

1. Enter the first integer.
2. Enter the second integer.
3. Select an operator: `+`, `-`, `*`, or `/`.
4. View the calculated result in the terminal.

## 🔮 Possible Future Enhancements

- Support decimal numbers
- Add a loop to perform multiple calculations without restarting
- Show clearer messages for invalid operators and division by zero
- Add automated tests

## 👤 Author

**Sankethks27**  
GitHub: [@Sankethks27](https://github.com/Sankethks27)

---

⭐ If you find this project useful, consider starring the [repository](https://github.com/Sankethks27/Calculator).

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
