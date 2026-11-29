# Password Strength Checker

A Flask web application that analyzes password strength in real time, estimating how long it would take to crack and offering specific feedback to help users create stronger passwords.

## Features

- **Real-time analysis** — strength updates instantly as you type
- **Strength scoring** — passwords are rated Very Weak, Weak, Moderate, Strong, or Very Strong
- **Crack-time estimation** — calculates an approximate brute-force crack time based on character set and length
- **Actionable feedback** — specific suggestions for improving a weak password (add uppercase, numbers, special characters, etc.)
- **Common password detection** — flags passwords found in common password lists
- **Repeated character detection** — flags passwords with repeated character patterns

## Technologies Used

- Python 3
- Flask (backend web framework)
- HTML5 / CSS3
- Vanilla JavaScript (fetch API for real-time requests)

## Installation

1. Clone this repository:
```bash
   git clone https://github.com/SpenceOU/password-strength-checker.git
   cd password-strength-checker
```

2. Install Flask:
```bash
   pip3 install flask
```

3. Run the application:
```bash
   python3 app.py
```

4. Open your browser and navigate to: