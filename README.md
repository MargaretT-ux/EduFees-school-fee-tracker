[main.py](https://github.com/user-attachments/files/30369472/main.py)
# EduFees 💰 — School Fee Tracker. 

A command-line Python tool that helps school administrators and teachers in African schools track student fee payments, generate collection reports, and manage outstanding balances — simply and without internet.

Built by [Thato Lepelesana](https://github.com/MargaretT-ux) — EdTech developer from Lesotho 🇱🇸, building practical tools for African schools.

---

## 🎯 Problem This Solves

Many schools across Lesotho and Africa track fee payments using paper registers or basic spreadsheets. Records get lost, balances are miscalculated, and parents receive no receipts. EduFees replaces this with a simple, reliable, offline system any school administrator can use.

---

## ✨ Features

- 👤 **Enrol students** — name, grade, guardian, phone, and annual fee
- 💳 **Record payments** — by term, payment method, with auto-generated receipt number
- 📋 **View all students** — with paid amount and outstanding balance at a glance
- 🔍 **Search students** — by name or ID, with full payment history
- 📊 **Fee collection report** — summary of fully paid, partial, and unpaid students
- 💾 **Data saved automatically** — stored in a local JSON file, no database needed
- 📶 **Fully offline** — works without internet on any computer

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3 | Core application logic |
| JSON | Lightweight local data storage |
| datetime | Receipt generation and timestamps |
| os | Cross-platform terminal support |

No external libraries required — runs on pure Python.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.6 or higher installed

### Installation

```bash
# Clone the repository
git clone https://github.com/MargaretT-ux/edufees-tracker.git

# Navigate into the project
cd edufees-tracker

# Run the app
python main.py
```

---

## 📸 Menu Overview

```
──────────────────────────────────────────────────
  🎓 EduFees — Main Menu
  School Fee Tracker · Lesotho 🇱🇸
──────────────────────────────────────────────────

  STUDENTS
  [1] Add new student
  [2] View all students
  [3] Search student

  PAYMENTS
  [4] Record payment
  [5] View payment history

  REPORTS
  [6] Fee collection report

  [0] Exit
```

---

## 📊 Sample Report Output

```
  📊 SUMMARY
──────────────────────────────────────────────────
  Total students:      25
  Fully paid:          14 ✅
  Partial payment:      7 ⚠️
  Not paid:             4 ❌

  Total expected:      LSL 62,500
  Total collected:     LSL 41,200
  Outstanding:         LSL 21,300
  Collection rate:     65.9%
```

---

## 🗺️ Roadmap

- [ ] Export report to CSV for printing
- [ ] SMS notification to guardian on payment
- [ ] Multi-school support
- [ ] Annual fee reminder system
- [ ] Graphical dashboard version using Tkinter

---

## 🌍 Why This Matters

School fee management is a critical but often overlooked part of running African schools. Lost records mean lost revenue for schools that are already under-resourced. EduFees gives administrators a reliable, free, simple tool that works on any computer — even without internet.

> *"The simplest tools, done well, solve the biggest problems."*

---

## 👩‍💻 About the Developer

**Thato Lepelesana** is an EdTech developer and CS student based in Maseru, Lesotho. She builds practical tools for African schools and learners — across mobile, web, and desktop platforms.

- GitHub: [@MargaretT-ux](https://github.com/MargaretT-ux)
- Focus: EdTech · Python · React Native · African Education

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

*If this helped a school keep better records, give it a ⭐ on GitHub!*

