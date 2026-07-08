# SpendWise – Smart Expense Tracker

> A modern, responsive personal finance tracker built with HTML, CSS, and JavaScript. Developed as a Software Configuration Management (SCM) mini-project demonstrating Git version control, branching strategies, and collaborative workflows.

---

## Project Overview

SpendWise is a browser-based expense tracking application that allows users to:
- Add income and expense transactions
- Categorize spending (Food, Transport, Entertainment, etc.)
- View real-time balance, income, and expense summaries
- Filter transactions by type
- Visualize spending with a live bar chart
- Persist data across sessions using LocalStorage

---

## Tech Stack

| Technology | Purpose |
|-----------|---------|
| HTML5 | Page structure and layout |
| CSS3 | Styling, animations, responsive design |
| JavaScript (Vanilla) | Logic, DOM manipulation, LocalStorage |
| Git | Version control |
| GitHub | Remote repository hosting |

---

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge)
- Git installed on your system
- A code editor (VS Code recommended)

### Installation & Running

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/spendwise.git

# 2. Navigate into the project folder
cd spendwise

# 3. Open in browser
# Option A: Double-click index.html
# Option B: Use VS Code Live Server extension
# Option C: Run a simple HTTP server
python -m http.server 8080
# Then visit: http://localhost:8080
```

---

## Project Structure

```
spendwise/
├── index.html          # Main application file (HTML + CSS + JS)
├── README.md           # Project documentation
└── .gitignore          # Files to ignore in Git
```

---

## Git Branching Strategy

This project follows a structured branching model:

```
main
├── feature/ui-design       → Base HTML structure and dark theme UI
├── feature/add-transaction → Add/delete transaction logic
├── feature/summary-cards   → Balance, income, expense summary
├── feature/filtering       → Filter chips (All/Income/Expense)
└── feature/chart           → Spending overview bar chart
```

### Branch Commands Used

```bash
# Create and switch to a new branch
git checkout -b feature/ui-design

# View all branches
git branch -a

# Merge a feature branch into main
git checkout main
git merge feature/ui-design

# Delete a merged branch
git branch -d feature/ui-design
```

---

## Commit History & Messages

This project uses conventional commit messages:

| Prefix | Meaning |
|--------|---------|
| `feat:` | New feature added |
| `fix:` | Bug fix |
| `style:` | CSS/visual changes only |
| `refactor:` | Code restructuring |
| `docs:` | Documentation updates |
| `chore:` | Misc tasks (e.g., .gitignore) |

### Sample Commit Log

```
feat: add transaction delete functionality
feat: implement filter chips (all/income/expense)
feat: add spending overview bar chart
feat: add toast notifications for user feedback
fix: correct balance calculation on delete
style: improve dark theme color palette
docs: write README with setup instructions
chore: add .gitignore for project
feat: initial project structure and HTML layout
```

---

## Features

-  **Dark Mode UI** – Modern dark theme with purple accent
-  **Income & Expense Tracking** – Toggle between types
-  **Category System** – 10 predefined emoji categories
-  **Real-Time Summary** – Balance, income, expense totals
-  **Filter Transactions** – View all, income, or expenses only
-  **Spending Chart** – Visual bar comparison of income vs expenses
-  **Data Persistence** – Data saved in browser LocalStorage
-  **Toast Notifications** – User feedback on actions
-  **Responsive Design** – Works on mobile and desktop
-  **Smooth Animations** – Transitions and entry animations

---

## Version History

| Version | Description |
|---------|-------------|
| v1.0.0 | Initial release – basic expense tracking |
| v0.3.0 | Added chart and filter functionality |
| v0.2.0 | Added summary cards and LocalStorage |
| v0.1.0 | Base UI layout and form |

---

##  Author

**[Your Name]**  
Roll No: [Your Roll Number]  
Branch: [Your Branch]  
Institution: [Your College Name]

---

##  License

This project is for educational purposes – SCM Mini Project submission.

---

##  Acknowledgements

- Google Fonts (Syne, DM Sans)
- Inspired by modern fintech UI design patterns
