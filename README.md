# PYTHON PROGRAMMING INTERNSHIP – CODSOFT
## Module 1 | CLI Application Suite
### Developed by: Sumit Dey Sarkar

---

## 📌 Project Overview

This repository contains five structured command-line Python applications developed as part of the CODSOFT Python Programming Internship (Module 1).

The objective of this project was to design, implement, and evaluate interactive CLI-based systems using core Python programming principles including:

- Control flow management
- Data structure utilization
- Modular logic construction
- Input validation and exception handling
- Basic algorithmic efficiency analysis
- Professional project structuring

All applications were developed and tested on **Kali Linux using Python 3 and JupyterLab** within an isolated virtual environment.

---

## 🏗 Repository Structure
Python_Internship_Codsoft_M1/
│
├── CODE/
│ ├── TASK_1_TO-DO LIST.ipynb
│ ├── TASK_2_CALCULATOR.ipynb
│ ├── TASK_3_PASSWORD GENERATOR.ipynb
│ ├── TASK_4_ROCK PAPER SCISSORS.ipynb
│ └── TASK _5_CONTACT BOOK.ipynb
│
└── REPORT AND DOCUMENTATION/
├── Task1_TodoList_Technical_Analysis.txt
├── Task2_Calculator_Technical_Analysis.txt
├── Task3_PasswordGenerator_Technical_Analysis.txt
├── Task4_RockPaperScissors_Technical_Analysis.txt
└── Task5_ContactBook_Technical_Analysis.txt
|____Final Report.docx
|___Readme.md


The structure ensures separation of:

- Implementation layer
- Analytical documentation
- Technical evaluation

This aligns with professional software development standards.

---

## 🧠 Applications Included

### 1️⃣ To-Do List Application
A dynamic task management CLI system enabling:
- Task creation
- Task visualization
- Task deletion
- Menu-driven interaction

**Core Concepts Used:**
- Python lists
- Iterative control structures
- Conditional routing
- Exception handling

Time Complexity:
- Add Task → O(1)
- Delete Task → O(n)

---

### 2️⃣ Calculator
A structured arithmetic computation engine supporting:
- Addition
- Subtraction
- Multiplication
- Division (with zero-check validation)

**Security Design Decision:**
No use of `eval()` to prevent arbitrary code execution vulnerabilities.

Time Complexity: O(1)

---

### 3️⃣ Password Generator
A randomized password generation module using:
- `random` module
- `string` character pools

Features:
- Custom length input
- Alphanumeric + special character support

Complexity:
O(n) where n = password length

Note: Uses Mersenne Twister PRNG. For cryptographic applications, `secrets` module is recommended.

---

### 4️⃣ Rock-Paper-Scissors Game
A probabilistic turn-based game engine with:
- Random computer decision
- Outcome evaluation logic
- Replay loop system

Probability Distribution:
Uniform (1/3 per option)

Time Complexity per round: O(1)

---

### 5️⃣ Contact Book
A dictionary-based contact management system allowing:
- Add contact
- View contacts
- Search contact
- Delete contact

Data Model:
Nested dictionary structure

Lookup Complexity:
Average O(1) due to hash-based indexing.

---

## ⚙️ Technology Stack

- OS: Kali Linux
- Language: Python 3.x
- Environment: JupyterLab
- Version Control: Git
- Data Structures: List, Dictionary
- Modules Used: random, string

---

## 🔍 Technical Characteristics

| Feature | Implementation |
|----------|---------------|
| Architecture | Procedural |
| Execution Mode | CLI-based |
| Storage Model | Volatile (In-memory) |
| Error Handling | Basic exception handling |
| Security Level | Prototype-grade |
| Scalability | Limited (No persistence layer) |

---

## 📈 Learning Outcomes

This project strengthened competencies in:

- Logical problem-solving
- Data structure application
- Algorithmic reasoning
- Structured program design
- Professional repository management
- Documentation engineering

---

## 🚀 Future Enhancements

- Refactor to Object-Oriented Programming
- Implement persistent storage (JSON / SQLite)
- Add GUI using Tkinter
- Implement input validation using Regex
- Improve security using `secrets` module
- Deploy as executable packages

---

## ▶️ Execution Instructions

1. Activate virtual environment (if applicable):
source venv/bin/activate

2. Launch JupyterLab:
jupyter lab


3. Open respective notebook and execute cells sequentially.

---

## 📌 Academic Integrity

This repository was developed as part of the CODSOFT Python Programming Internship. All code implementation and technical documentation were structured to reflect professional software development standards.

---

## 📜 License

This project is developed for academic and internship purposes.

---

## 👨‍💻 Author

**Sumit Dey Sarkar**  
Python Developer | AI & ML Enthusiast  
Kali Linux Environment | Structured CLI Systems  

---
